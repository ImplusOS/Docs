# Memory and Hardening

Paths are under `Kernel/Source/`.

## Kernel addresses

| Region | Address |
|---|---|
| Kernel image (code, static data) | Random, in the top 512 GiB (`0xFFFFFF8000000000` and up) |
| Page allocator, heap, page tables | Identity mapped: the virtual address is the physical address |
| Second mapping of RAM (x86_64) | `0xFFFF808000000000`, used through `user_page_ptr()` |

> **A static object's address is not its physical address.** Convert it with
> `kernel_image_to_phys()` (`MemoryManagement/KernelImage.h`) before giving it
> to a page table entry, CR3, TTBR or a device. The function returns heap
> addresses unchanged, so it is safe on any kernel pointer.

## User address space

Both CPUs use the same layout for native and 64-bit Linux programs
(`Core/Process/ProcessManager.h`):

| Region | Range |
|---|---|
| Program | `0x40_0000_0000` – `0x40_8000_0000` |
| Heap | `0x41_0000_0000` – bottom of the stack |
| Stack | 32 MiB below `0x48_0000_0000` |
| Display framebuffer | from `0x48_0000_0000` |
| `mmap` | `0x100_0000_0000` – `0x1000_0000_0000` (1–16 TiB) |
| Fixed `mmap` | up to `0x8000_0000_0000` (128 TiB); on x86_64 without the last page |

The last page is left out on x86_64 because a `syscall` at its end would return
to a non-canonical address, and `sysret` then faults in the kernel. Wine looks
for free addresses from the top down, so a lower limit makes it hang.

Below 256 GiB a process shares the kernel's identity map, which user code
cannot access. Some programs need low addresses, so each CPU has windows there
(`Arch/$ARCH/MMU/UserWindows.c`):

| CPU | Window | For |
|---|---|---|
| x86_64 | 0x08000000, 256 MiB | Linux i386 programs |
| x86_64 | 0x00200000 – up to 0x08000000 | Programs linked at a fixed low address |
| x86_64 | 0x7FFE0000, 128 KiB | Wine |
| arm64 | 0x00010000 – 0x08000000 | Windows programs without relocations |
| arm64 | Free part of 0x10000000 – 0x3EFF0000 | 32-bit Windows programs, in unused PCI space |
| arm64 | 0x70000000 – 0x80000000 | Wine |
| arm64 | Up to 1 GiB below 4 GiB, and 256 MiB from 4 GiB | Wine; only with 6 GiB of RAM or more |

RAM in a window is not wasted. It goes to a pool from which only user pages are
allocated.

The x86_64 window for programs at a fixed address always reaches 0x00800000. The
part above it takes at most 1/16 of the RAM and ends before the first page the
kernel could use itself. Firmware boot memory is no obstacle, because it is
given back later and then joins the pool, and neither is ACPI NVS memory, which
the kernel never touches (OVMF puts some at 0x00800000). A program that does not
fit fails to start with "paging map failed" in the serial log.

Every start of a 64-bit program moves its regions by a random distance:

| Region | Up to | Which programs |
|---|---|---|
| Program, if it is position-independent | 1 GiB | Linux |
| ELF interpreter (`ld.so`) | 64 MiB | Linux |
| Heap (`brk`) | 1 GiB | All |
| Stack | 16 MiB | All |
| `mmap` cursor | 1 TiB, in steps of 2 MiB | All |

Native programs are not position-independent, so their code stays in place.
i386 programs keep a fixed layout, because their 256 MiB window is too small.

The `mmap` range is handed out upwards from a cursor (`user_mmap_cursor`). The
cursor does not look at the mapping table (below), so under the cursor it cannot
tell a free address from one that is reserved and not touched yet. It refuses
`MAP_FIXED_NOREPLACE` there with `EEXIST`, except inside a range the process has unmapped
(`user_mmap_holes`, up to 8 ranges of at least 1 MiB). Chromium needs this: it
reserves 16 GiB, frees it, and asks for an aligned 8 GiB inside it. When that
was refused, it repeated until the whole range was used up.
Addresses more than 64 GiB above the cursor are refused in the same way. Wine
finds the top of the address space with such calls and reads `EEXIST` as "exists
but in use", and any other error as "does not exist".

Reservations are often many GiB and almost empty. Code that walks a range must
skip missing page tables with `paging_unmapped_span_end()`, and flush the TLB
only if it changed an entry. A fixed mapping that cannot be filled on demand is
refused if it is larger than free memory.

## Allocators

| Allocator | API | Notes |
|---|---|---|
| Pages | `alloc_page()`, `alloc_contiguous_pages()` | Bitmap of 4 KiB pages |
| User pages | `alloc_user_page()` | Uses the window pool as well |
| Heap | `malloc()`, `free()`, `calloc()`, `realloc()` | Starts at 16 MiB and grows; limited to about an eighth of free RAM, 1 GiB at most |
| Secrets | `malloc_sensitive()`, `free_sensitive()` | Cleared when freed |
| Devices | `dma_alloc()`, `dma_alloc_ex()` | Contiguous, with alignment and address limits |

Memory the firmware used for boot services is reclaimed after the display
starts.

### Mapping table

Page tables only know pages that exist, and most pages are created when they are
first touched. `Core/Memory/Vma.c` records what a program asked for: for each
process, a sorted list of ranges with their protection. `/proc/<pid>/maps`
prints it.

- A page fault asks the table first. An address in the `mmap` range that is in
  no mapping, or an access that the protection does not allow, gives `SIGSEGV`
  (`EFAULT` inside a system call). A new page gets the recorded protection.
- `mprotect`, `mlock`, `msync` and `mincore` return `ENOMEM` for a range with a
  gap. `mincore` reports the pages that exist.
- `munmap` removes the range from the table **before** the pages, and
  `mprotect` changes the table **before** the page tables. A fault that runs at
  the same time therefore ends with the new state.
- Program, heap and stack addresses are recorded only after an `mprotect`.
  Faults there are not refused by the table.
- An entry can name the file it shows (`VmaFile.c`: path, device, inode and
  offset, counted by reference). The parts of the program file and of the
  dynamic linker are kept in a second, small list (`vma_add_image()`), because
  the first one decides about faults and must not contain them. Debuggers and
  `perf` find the program files through these names.
- `process_user_reserve()` records a range as fully accessible. Code that gives
  addresses to a program must use it, or call `vma_set()`.

To find mappings that are not recorded, build with
`EXTRA_KERNEL_CFLAGS=-DOS_CONFIG_VMA_STRICT=0`. The kernel then allows such
accesses and logs them as `[vma] no mapping`.

### Memory near a processor (NUMA)

Machines with several processors have memory that is near one of them and
farther from the others. `Platform/ACPI/NumaTables.c` reads which memory and
which CPU belong to which node (SRAT) and how far the nodes are apart (SLIT).
With fewer than two nodes everything below is off: `numa_is_active()` is false
and allocation takes the old path.

- `Core/Memory/Numa.c` chooses the node: the one of the running CPU, or what a
  policy says. It tries the wanted nodes first, then the nodes the control
  group allows, then any node, each time nearest first.
- `memory_take_on_node()` takes the page. Each range of a node has its own
  search mark, so a full node costs nothing to skip.
- `alloc_user_page()` needs the address of the page, because a policy can
  belong to an area. Areas from `mmap` keep it in their `vma_t`; heap, stack
  and program image have a short list per process.
- `Core/Memory/NumaMove.c` moves pages with the same visitor that makes
  contiguous memory. Pages of `MAP_SHARED` areas stay where they are.
- The scheduler lets a program wait for a CPU of the node it last ran on, but
  passes it over at most eight times.

Only memory of programs is placed. The heap of the kernel, page tables and
memory from `alloc_page()` come from the lowest free addresses, which are on
the first node. `brk` allocates at once, so a policy set after it needs
`MPOL_MF_MOVE`. `MPOL_BIND` prefers another node over stopping the program when
its nodes are full; Linux would run its out-of-memory killer.

At most 8 nodes are used. `mbind`, `set_mempolicy`, `get_mempolicy`,
`migrate_pages`, `move_pages`, `set_mempolicy_home_node`, `cpuset.mems`,
`/proc/<pid>/numa_maps` and `/sys/devices/system/node` work as in Linux 6.1;
the 32-bit front end has no `move_pages`. To try it, start QEMU with two
`-numa node` options and run `numactl -H`.

### Pages shared between processes

- **Copy-on-write**: `fork()` shares pages and counts references
  (`pmm_page_ref_*`).
- **Shared memory** (`Core/Memory/SharedMemory.c`): a Linux child process maps
  the same `MAP_SHARED` pages as its parent. Anonymous shared memory gets its
  pages on the first touch; one mapping is limited to 4 GiB.
- **File cache** (`Core/Memory/FileMap.c`): processes that map the same
  program or library file share its pages. `read()` uses the same pages, with up
  to 256 KiB of read-ahead for sequential reads. This matters for Wine, which
  cannot map a DLL whose sections are not page-aligned in the file and reads it
  into every process instead (`libcef.dll` is 220 MiB). Pages nobody maps are
  dropped, least recently used first, when less than an eighth of RAM is free or
  an allocation fails. `/proc/meminfo` counts them as available.
- **Shared file mappings** (`SharedFile.c`): writable `MAP_SHARED` mappings of
  one file use the same pages. `read()` and `write()` see them.
- **Shared memory** (`SharedMemory.c`): window buffers, memfds, mapped tmpfs
  files. The object grows with the file and keeps its pages, so a mapping made
  before the file grew shows the new contents too. Samba's databases depend on
  this. A tmpfs mapping may reach 64 MiB past the end of the file.

## Swap

`Core/Memory/Swap.c` keeps pages that have not been used for a while as
compressed data in RAM. Nothing is written to a disk: the images are small, and
the user's files are not encrypted. A page of zeros takes no space at all.

**What is stored.** A small LZ4-like compressor makes one or two parts of each
page, together at most 3072 bytes. Parts live in pool pages that are cut into
chunks of one of 12 sizes. A page that does not shrink enough stays where it is
and its entry is marked, so that it is not tried again until it is used.

**The page table entry** of a stored page is not present. It keeps the
protection bits, has the software bit `SWAPPED`, and holds the slot number where
the frame was. x86_64 stores the number inverted, so that a processor with the
L1TF fault finds no real address there. `fork` copies the entry and counts the
slot once more; `munmap` gives the slot back.

**Which page goes.** A hand goes round each address space. It clears the
*accessed* bit of a page the first time and takes the page the second time. On
arm64 the kernel sets that bit itself in the access-flag fault. Only pages with
one owner are taken. File pages from the page cache that no process maps are
dropped before anything is compressed. A page of the cache that a process maps
but has not used for a round loses its mapping, so the cache can drop it; the
next use reads the file again.

**When it does not help.** A pass that frees almost nothing is followed by a
pause of four times its own length (5 ms to 1 s). Without the pause, a program
full of data that cannot be compressed would search all its page tables again
for each page it touches.

**The reserve.** Compressing a page needs a place for the result, and when the
RAM is full there is none. The swap therefore keeps 64 frames of its own. It uses
them only when the allocator is empty, and refills them from the pages it has just
evicted. `swap_store()` tells `SWAP_NONE` (the page does not compress, so leave it
alone) from `SWAP_NO_ROOM` (end this pass, free what it gained, and go on). If the
two were mixed up, a short lack of frames would mark ordinary pages as
incompressible.

**When.** Eviction starts when fewer pages are free than 1/32 of the RAM (4 MiB
to 64 MiB).

| Function | Called from | May take pages of |
|---|---|---|
| `swap_balance()` | Entry of a system call, a page fault from user mode | Everyone |
| `swap_make_room()` | Calls that will need much memory at once, such as `read` | Everyone |
| `swap_rescue()` | A page fault inside the kernel | Other processes |

A page may only be taken while no processor uses the address space, because the
kernel follows user addresses without taking a lock. `process_swap_claim()`
finds a process whose threads are all off the processors and holds them there,
in the same way as `fork` does. If there is none, `process_swap_claim_own()`
stops the other threads of the caller. A processor that waits for the evictor
counts as stopped. An exited thread that nobody has joined does too.

`/proc/meminfo`, `/proc/swaps`, `/proc/vmstat` and `VmSwap` in
`/proc/<pid>/status` show the numbers. Limits:

- Pages that parent and child still share after `fork` stay in RAM.
- Memory shared through `memfd`, a shared file mapping or DRM stays in RAM.
- A program with threads that compute all the time is stopped for a moment for
  each batch of 64 pages.

### Contiguous memory

The kernel needs some blocks that are contiguous in physical memory: stacks of
128 KiB, heap growth, and screen buffers of several MiB. After hours of use there
is free memory but no free block of that size.

- **Keeping the two kinds apart.** `alloc_page()` and `alloc_contiguous_pages()`
  search from the bottom of the RAM. `alloc_movable_pages()` searches from the
  top; the page cache and `alloc_user_page()` use it. It returns the longest run
  it finds near the top instead of failing. Use it only for frames that
  `swap_visit_movable()` can reach.
- **Compaction.** `memory_compact_alloc()` in `Core/Memory/Compact.c` picks the
  block that needs the fewest copies and moves the pages in it: private pages,
  pages shared after `fork`, page-cache pages, and pages of compressed data. Each
  mapping of a shared page is changed in the same walk. The block is given up if
  one page is still held by something the walk does not know. That page is
  avoided in the next try, up to 6 tries.
- Compaction holds the same claim as eviction, so nobody uses an address space
  while its pages move.

The kernel heap, kernel stacks and DRM buffers use it when the normal
allocation fails. `compact_stall`, `compact_fail` and `compact_success` in
`/proc/vmstat` count the calls.

### Memory of control groups

`CgroupMemory.c` keeps a two-byte tag for each page frame: the group that pays for
it, and whether it is shared. The tags are in blocks that are allocated when a
frame of the block is first charged. A page belongs to the group that first
touched it, and stays there when the process moves, as on Linux.

- `alloc_user_page()` charges a frame, `alloc_user_frame()` does not. A frame is
  uncharged in `release_page_locked()` when its last user is gone, and
  `cgroup_move_frame()` takes the tag along when memory is compacted.
- Compressed pages count for `memory.swap.current` with their compressed size and
  no longer for `memory.current`.
- Above `memory.high` pages of the group are compressed. At `memory.max` the same is
  tried first; then one process of the group is ended, or all with
  `memory.oom.group`. A process with `oom_score_adj` -1000 is left alone.
- `memory.min` and `memory.low` keep a group's pages from being compressed for others.
- This runs at the entry of a system call and in page faults, next to
  `swap_balance()`.

Differences from Linux: file cache, page tables, socket buffers and other kernel
memory are not charged. `memory.high` does not slow a process down. `memory.peak`
cannot be reset.

### When memory runs out

If a page fault from user mode finds no page, and enough eviction passes to go
round all of the RAM three times free less than half a batch,
`process_free_memory_by_kill()` ends one process with `SIGKILL`. It takes the
one with the most private and compressed memory, never PID 1. The faulting
process tries again until the memory is back. If the victim is not gone after 3
seconds, the next one is chosen.

Some RAM can hold only pages of programs, because it lies at addresses that are
also windows for old executables (`UserWindows.c`). The kernel cannot use it for
page tables or its heap. Memory therefore counts as short already when the rest
is nearly used up (`pages_for_everyone()` in `Swap.c`), and then only pages
outside these windows are compressed.

Two cases must not end a process:

- Another CPU has freed memory between the failed allocation and this call. The
  fault is tried again, for up to 500 ms at the same address.
- A process that has already ended still holds its pages, because they are given
  back in pieces (`teardown_pending`). The call waits for that, up to 3 seconds.

`/proc/<pid>/oom_score_adj` (-1000 to 1000) moves the choice as in Linux: each
point counts as 1/1000 of the RAM, and -1000 protects the process. Children
inherit it. Lowering it needs `CAP_SYS_RESOURCE`. Chromium uses it so that a tab
ends before the browser. `/proc/<pid>/oom_score` shows the result.

A page fault inside the kernel cannot wait for that, because the kernel may hold
a lock. The system call returns `EFAULT` or `ENOMEM` instead.

## KASLR

The boot manager loads the image at a random 2 MiB-aligned address, and at an
independent random physical address. `BootManager/Source/Core/KASLR_RNG.c`
gathers the randomness, and `Core/ELFLoader.c` applies the relocations. On
x86_64 the image must stay below 4 GiB of physical memory, because other CPUs
load CR3 in 32-bit mode.

The heap and the identity map are not randomized.

### Reading a panic

The panic log prints `kernel base`. For an address inside the kernel:

```
link address = address - kernel base + 0xFFFFFFFF80000000
```

Look that up in `Build/$ARCH/Kernel/Kernel.elf.sym`, for example with
`aarch64-elf-addr2line -f -e` or `x86_64-elf-nm -n`. Use the file from the same
build as the running kernel.

### Crash reports

`kernel_panic()` does not draw a screen of its own. It writes the reason and the
kernel base to the log. While the kernel starts, the log is on the screen, so the
reason is too; later the screen keeps its last picture.

Then it saves `/Crash.log`: the reason, the CPU, the program and the last 64 KiB
of the kernel log (`Debug/Panic/CrashLog.c`). The file is created at full size
during boot, so that a crash only overwrites it. The other CPUs keep running until
the report is written, or for 3 seconds, because one of them may hold a lock that
the write needs. If the crashed CPU itself holds such a lock, no report is saved.

The next boot renames a report to `/Crash.log.old` and says so in the log.

### Watchdog

Each CPU counts its timer interrupts and once a second looks at the count of the
next CPU (`Core/Hardening/Watchdog.c`). If a CPU takes no interrupts for 10
seconds the log says so, and after 30 seconds the kernel panics
(`OS_CONFIG_WATCHDOG_REPORT_SECONDS`, `OS_CONFIG_WATCHDOG_PANIC_SECONDS`; 0
turns the panic off). It counts interrupts and not time, so pausing a virtual
machine does not trigger it. It does not see a kernel loop that leaves
interrupts on, and does nothing with one CPU.

## Page permissions

- **W^X**: kernel code is read-only, and data and heap are not executable. The
  same holds for each segment of a driver module.
- **Read-only pages bind the kernel too.** x86_64 runs with `CR0.WP` set, so a
  kernel write to a read-only or copy-on-write user page faults.
- **SMEP** is on when the CPU has it.

## KPTI

Kernel page-table isolation gives user mode tables with only the entry code and
data mapped. `OS_CONFIG_KPTI`:

| Value | Meaning |
|---|---|
| 0 | Off |
| 1 (default) | On for CPUs that need it. On x86_64: Intel CPUs that do not report `RDCL_NO`. On arm64: CPUs that do not report CSV3 and are not on the list of unaffected Cortex cores |
| 2 | Always on |

Code and data used before the switch to the kernel's tables must be in the
entry sections (`.entry.text`, `.bss.entry`). A mistake there shows only with
KPTI on, so test entry-path changes with
`EXTRA_KERNEL_CFLAGS=-DOS_CONFIG_KPTI=2`. `OS_CONFIG_KPTI_PCID` is off because
that path has not been tested.

## User pointers

Never dereference a user pointer. Use `Core/Usercopy/Usercopy.h`:

| Function | Returns |
|---|---|
| `copy_from_user()`, `copy_to_user()` | The number of bytes *not* copied; 0 is success |
| `copy_user_cstring_s()` | Copies a string with a size limit |

They check the range, and turn a fault during the copy into an error. A direct
access that faults kills the process, possibly while it holds a kernel lock.
Copy a structure once and check the copy; the program can change the original
at any time.

`user_space_read()` and `user_space_write()` check no range. They are for code
that has switched to the address space of another process and checked the range
itself, such as the code that builds signal frames and first stacks.

The CPU enforces this rule, with SMAP on x86_64 and PAN on arm64. Only the copy
routine opens user memory, and every kernel entry closes it again. Another
access is not serviced, and the process is ended. `OS_CONFIG_USER_GUARD`
selects the mode:

| Value | Effect |
|---|---|
| 0 | Off |
| 1 | Allow the access, and log `[guard] direct user access` once per place |
| 2 | Refuse the access (default) |

After adding a system call or a driver, build once with
`EXTRA_KERNEL_CFLAGS=-DOS_CONFIG_USER_GUARD=1`, use the feature and look for
`[guard]` in the log. `link=` and `caller=` are addresses in
`Kernel.elf.sym`. A CPU without SMAP or PAN runs without the guard.

## Devices and memory (IOMMU)

A device can read and write memory without the CPU. An IOMMU checks these
accesses. If the computer has one that we support (Intel VT-d, AMD-Vi, Arm
SMMUv3), `Core/Hardening/Iommu.c` uses it from the moment the PCI driver runs:

- **Which devices.** Every device is blocked. A device is let through when its
  driver switches bus mastering on. Devices behind an old PCI bridge appear under
  the number of the bridge, so that number is let through too.
- **Which memory.** Only memory made for devices: the DMA pool
  (`DMA_Memory.c`), `device_pages_alloc()` for framebuffers and graphics buffers,
  and what the firmware reserves for its own devices. Memory from
  `device_pages_alloc()` is taken away again before it is freed.
- Addresses do not change: the device uses the physical address.
- The unit's own tables are not in memory that devices can reach.

The serial log says `[iommu] on: ` and the kind. A stopped access is reported
once a second at most, up to 32 lines:
`[iommu] stopped device 00:05.0 reading from 0x1861b000`. This is nearly always a
driver that uses ordinary memory.

Limits: all devices share one table, so one device can reach the buffers of
another. Interrupts sent by devices are not checked. The time between the
firmware and the PCI driver is not covered. Without an IOMMU nothing changes.

To test, start QEMU with one of these. VirtIO devices only take part with
`iommu_platform=on,disable-legacy=on`.

| Unit | Options |
|---|---|
| Intel | `-machine q35 -device intel-iommu` |
| AMD | `-machine q35 -device amd-iommu,dma-remap=on` |
| Arm | `-machine virt,iommu=smmuv3` |

## Other measures

- The kernel is built with `-fstack-protector-strong`. The guard value is
  changed twice during boot (`Core/Hardening/StackProtector.c`).
- `Core/Random/Random.c` supplies random numbers.
- With Secure Boot on, the kernel starts only listed modules and init
  ([Boot Sequence](Boot_Sequence.md#files-that-may-be-loaded)).
- `Core/Hardening/TPM.c` owns the TPM. `/dev/tpm0` can be opened by one program at
  a time, only by root. A command is written in one piece, and its answer must be
  read before the next. There is no resource manager (`/dev/tpmrm0`).

## Users and permissions

Every process has a uid, and the kernel checks it (`Core/VFS/VFS_Access.c`).
`vfs_may()` answers for reading, writing and executing, `vfs_may_change_entry()`
for creating, deleting and renaming, `vfs_may_change_node()` for modes and times.
Each needs search permission on every folder above. The system calls ask before
they act, so a new one that takes a path must ask too. Uid 0 passes.

Owners and modes come from the filesystem if it stores them (tmpfs, ext). For
FAT32, root gives whole folders to a user with `file_set_owner()`; everything
else on it is `root`, 0755. These rules are in memory, so loginui sets them at
every start. They ignore case, because FAT32 does.

- A process that enters a user namespace may call itself uid 0.
  `process_access_uid()` is its real one; use that for decisions.
- A signal needs the same uid (`process_may_signal()`).
- Raw disk access, owners, the clock and the network address are for root only
  (`syscall_root_action()` in `Syscall_Dispatch.c`).
- `Core/Hardening/Audit.c` writes a line that starts with `[audit]` to the
  serial log for each refusal, at most 40 in 10 seconds. Look there first when a
  program fails for a user.

`/dev`, `/proc` and `/sys` are not checked. A signed-in user can read
`/dev/input`, use the display, and shut the computer down.

## System-call filters

A Linux program can limit its own system calls with `seccomp()` or
`prctl(PR_SET_SECCOMP)`. `Core/Hardening/Seccomp.c` checks and runs the filter
programs with `ClassicBpf.c`; `Compat/Linux/Linux_Seccomp.c` is the Linux interface.
The check is made before the front end translates the call, so a filter sees
the number and the arguments of the program's own CPU.

- Filters form a chain. Every filter runs and the strictest answer counts, so a
  later filter cannot give back what an earlier one took.
- `fork`, `clone` and `exec` keep the chain. Threads share it by reference.
  `SECCOMP_FILTER_FLAG_TSYNC` gives it to all threads, or names the thread
  whose own filters prevent that.
- Without uid 0, a process must set `PR_SET_NO_NEW_PRIVS` first.
- A killed process gets a line in the audit log with the number of the call.
  Trapped calls are not logged: Chromium uses traps to repair calls.
- `SECCOMP_RET_TRACE` and `SECCOMP_RET_USER_NOTIF` answer `ENOSYS`. There is no
  tracer, and `SECCOMP_GET_ACTION_AVAIL` says so.
- The translator refuses `seccomp` for the programs it runs. A filter for the
  guest's CPU would judge the translator's own system calls.

## Sandbox

`sandbox [options] program` (`Vendor/LinuxRuntime/sandbox.sh`) runs a Linux
program with `bubblewrap` in namespaces of its own. It sees the system
read-only, an empty home folder and no other processes. It has no network
unless `--network` is given.

| Option | Gives |
|---|---|
| `--network` | The network of the system |
| `--window` | The Wayland and X11 sockets and `/dev/dri` |
| `--see DIR`, `--share DIR` | One folder, read-only or writable |
| `--keep NAME` | A home folder that stays, `~/.sandbox/NAME` |

With `--window` an X11 program can watch the other X11 windows; that is how X11
works. Nothing is started in a sandbox unless the user asks for it.

## Known gaps

- Files are not encrypted unless the disk was encrypted at installation.
- Secure Boot covers the kernel, its modules and init. A root user can still
  change applications.
- Programs of one user are not protected from each other, except where a browser
  uses its own sandbox.
