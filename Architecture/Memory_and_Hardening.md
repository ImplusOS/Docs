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
| x86_64 | 0x00200000 – 0x00800000 | Programs linked at a fixed low address |
| x86_64 | 0x7FFE0000, 128 KiB | Wine |
| arm64 | 0x00010000 – 0x08000000 | Windows programs without relocations |
| arm64 | Free part of 0x10000000 – 0x3EFF0000 | 32-bit Windows programs, in unused PCI space |
| arm64 | 0x70000000 – 0x80000000 | Wine |
| arm64 | Up to 1 GiB below 4 GiB, and 256 MiB from 4 GiB | Wine; only with 6 GiB of RAM or more |

RAM in a window is not wasted. It goes to a pool from which only user pages are
allocated.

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
- `process_user_reserve()` records a range as fully accessible. Code that gives
  addresses to a program must use it, or call `vma_set()`.

To find mappings that are not recorded, build with
`EXTRA_KERNEL_CFLAGS=-DOS_CONFIG_VMA_STRICT=0`. The kernel then allows such
accesses and logs them as `[vma] no mapping`.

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
- **Shared memory** (`SharedMemory.c`): window buffers, memfds.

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

Look that up in `Build/$ARCH/Kernel/Kernel_Main.ELF.sym`, for example with
`aarch64-elf-addr2line -f -e` or `x86_64-elf-nm -n`. Use the file from the same
build as the running kernel.

### Crash reports

`kernel_panic()` draws the screen first and then writes `/Crash.log`: the
reason, the CPU, the program and the last 64 KiB of the kernel log
(`Debug/Panic/CrashLog.c`). The file is created at full size during boot, so
that a crash only overwrites it. The other CPUs keep running until the report is
written, or for 3 seconds, because one of them may hold a lock that the write
needs. If the crashed CPU itself holds such a lock, no report is saved.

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
`Kernel_Main.ELF.sym`. A CPU without SMAP or PAN runs without the guard.

## Other measures

- The kernel is built with `-fstack-protector-strong`. The guard value is
  changed twice during boot (`Core/Hardening/StackProtector.c`).
- `Core/Random/Random.c` supplies random numbers.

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

- Files are not encrypted. Whoever has the disk can read them.
- Programs of one user are not protected from each other, except where a browser
  uses its own sandbox.
