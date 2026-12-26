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
| Fixed `mmap` on arm64 | up to `0x8000_0000_0000` (128 TiB) |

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

### Pages shared between processes

- **Copy-on-write**: `fork()` shares pages and counts references
  (`pmm_page_ref_*`).
- **File cache** (`Core/Memory/FileMap.c`): processes that map the same
  program or library file share its pages.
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

## Other measures

- The kernel is built with `-fstack-protector-strong`. The guard value is
  changed twice during boot (`Core/Hardening/StackProtector.c`).
- `Core/Random/Random.c` supplies random numbers.

## Known gaps

- SMAP and PAN are not enabled.
- `SYSCALL_RAW_BLOCK_WRITE` has no privilege check beyond the file capability,
  which every process has.
- Passwords protect sign-in, not files. Processes run as root unless a launcher
  lowers their uid, and FAT32 stores no owners or modes.
