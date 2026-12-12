# Compatibility Layers — ImplusOS

*Last reviewed: 2026-11-18 (three Linux ABIs: x86_64, i386, AArch64 -- see §6;
programs for the other CPU run under the translator -- see §7).
The userland POSIX layer lives in libc, `libc/I_libc/Source/src/posix.c`.*

## 1. Two different things are both called "compat" in this codebase

It is easy to conflate these — they solve different problems at different
layers:

| | `Kernel/Source/Compat/` | `libc/I_libc/Source/src/posix.c` |
|---|---|---|
| **Runs in** | Ring 0 (kernel) | Ring 3 (linked into each process) |
| **Translates** | A foreign **syscall-number ABI** (which syscall number means what, how arguments are packed) into calls against ImplusOS's real kernel subsystems | ImplusOS's **native syscall API** into POSIX libc entry points (`open`, `read`, `fork`, `socket`, `pthread_*`, ...) |
| **Chosen by** | `ELF_Loader.c` detecting `EI_OSABI == ELFOSABI_LINUX` in the binary being executed, once, at `exec()` time | Whatever the linked userland binary was compiled against |
| **Example** | `Kernel/Source/Compat/Linux/Syscall_LinuxCompat.c` — Linux's `SYS_read`/`SYS_openat`/... numbers | `libc/I_libc/Source/src/posix.c` — `open()` calling `file_open()` |

A Linux-ABI binary running on ImplusOS uses **only** the left column: its own
libc already speaks raw Linux syscall numbers, so ImplusOS intercepts those
numbers directly in the kernel. A native ImplusOS binary linked against a
POSIX-flavored libc uses **only** the right column: its libc calls ImplusOS's
own native syscalls, which never go through `Kernel/Source/Compat/` at all. The two
layers do not call each other and do not need to agree on anything.

This document covers `Kernel/Source/Compat/` only.

## 2. Why a registry instead of a hardcoded `if`

Before this refactor, `Syscall_Dispatch.c`'s SYSCALL entry point had:

```c
extern uint64_t linux_syscall_dispatch(uint64_t, uint64_t, ...);
if (process_get_current_abi_mode() == PROCESS_ABI_LINUX) {
    request_switch |= linux_syscall_dispatch(saved_rsp, num, arg1, ...);
    goto pre_schedule;
}
```

— meaning the one general-purpose syscall dispatcher had to know Linux exists
by name, forward-declare its entry point ad hoc, and would need a second
hardcoded `if` for every future compat layer. `Kernel/Source/Compat/compat_registry.c`
replaces this with a small lookup table `Syscall_Dispatch.c` queries generically:

```c
const compat_layer_t *compat = compat_registry_find(process_get_current_abi_mode());
if (compat != NULL) {
    request_switch |= (int)compat->dispatch(saved_rsp, num, arg1, arg2, arg3, arg4, arg5, arg6);
    goto pre_schedule;
}
```

`Syscall_Dispatch.c` now contains zero Linux-specific identifiers.

## 3. The pieces

```
Kernel/Source/Compat/
├── compat_types.h      -- process_abi_t, compat_dispatch_fn_t, compat_layer_t
├── compat_registry.h/.c -- compat_registry_{init,register,find}()
└── Linux/
    ├── Syscall_LinuxCompat.h  -- linux_syscall_dispatch(), linux_compat_layer_register()
    ├── Syscall_LinuxCompat.c  -- the Linux implementation (x86_64 numbering)
    ├── Linux_CompatCore.h     -- linux_syscall_core(): the entry the other ABIs use
    ├── Linux_FrontEnd.h       -- helpers shared by the two front ends below
    ├── i386/Syscall_LinuxI386.c   -- Linux i386 front end (x86_64 kernel)
    └── arm64/Syscall_LinuxArm64.c -- Linux AArch64 front end (arm64 kernel)
```

```c
/* Kernel/Source/Compat/compat_types.h */
typedef uint8_t process_abi_t;

typedef uint64_t (*compat_dispatch_fn_t)(uint64_t saved_rsp, uint64_t num,
                                         uint64_t arg1, uint64_t arg2,
                                         uint64_t arg3, uint64_t arg4,
                                         uint64_t arg5, uint64_t arg6);

typedef struct {
    process_abi_t abi;
    const char *name;
    compat_dispatch_fn_t dispatch;
} compat_layer_t;
```

A layer registers a `static const compat_layer_t` describing itself:

```c
/* Kernel/Source/Compat/Linux/Syscall_LinuxCompat.c */
static const compat_layer_t g_linux_compat_layer = {
    .abi = PROCESS_ABI_LINUX,
    .name = "Linux",
    .dispatch = linux_syscall_dispatch,
};

void linux_compat_layer_register(void)
{
    (void)compat_registry_register(&g_linux_compat_layer);
}
```

and something calls that registration function once, early in boot —
`Kernel/Source/Core/syscall/Syscall_Init.c`'s `syscall_init()`:

```c
void syscall_init(void) {
    syscall_init_per_cpu();
    compat_registry_init();
    linux_compat_layer_register();
}
```

## 4. Adding a new compat layer

1. Create `Kernel/Source/Compat/<Name>/` with your syscall table, following
   `Kernel/Source/Compat/Linux/Syscall_LinuxCompat.c`'s shape (it can be as large or
   as small as the ABI needs — the registry doesn't care about size, only
   about the `compat_dispatch_fn_t` signature).
2. Give `Kernel/Source/Core/process/ProcessScheduler.h` a new `PROCESS_ABI_<NAME>`
   value (a plain `uint8_t` constant, matching the existing
   `PROCESS_ABI_IMPLUS`/`PROCESS_ABI_LINUX`).
3. Teach `ELF_Loader.c` to detect the new ABI at `exec()` time (however that
   ABI identifies itself in its own ELF headers — `EI_OSABI` is what Linux
   uses, but this is not universal).
4. Export a `static const compat_layer_t` and a `<name>_compat_layer_
   register()` function, same shape as step 3's Linux example above.
5. Call it from `Syscall_Init.c`'s `syscall_init()`, next to
   `linux_compat_layer_register()`.

`Syscall_Dispatch.c` needs **no changes** for any of this — that is the entire
point of the registry.

## 5. Design decisions worth knowing

- **`compat_dispatch_fn_t`'s signature matches the one real implementation,
  not an idealized generic shape.** It takes `saved_rsp` (the raw saved user
  register frame) plus a syscall number and 6 arguments, because that is
  exactly what `linux_syscall_dispatch()` already needed — a different future
  ABI with a genuinely different argument-passing convention may need this
  typedef extended, and that is fine; there is no value in speculatively
  generalizing it further today.
- **`process_abi_t` is deliberately *not* wired into
  `ProcessScheduler.h`.** That header's `PROCESS_ABI_IMPLUS`/`PROCESS_ABI_LINUX`
  remain plain `#define`s over a bare `uint8_t`, unchanged — the process/
  scheduler subsystem is referenced far too pervasively across the kernel to
  safely introduce a new named type into it as a side effect of this phase.
  `compat_types.h`'s `process_abi_t` is `Kernel/Compat`'s own typed view of
  the same value space; the underlying values are identical, so this is a
  documentation/API-clarity distinction, not a runtime one.
- **The registry has a fixed cap of 4 layers** (`COMPAT_REGISTRY_MAX` in
  `compat_registry.c`) and re-registering the same ABI value replaces rather
  than duplicates the entry — a deliberate, simple design matching this
  kernel's other small fixed-size tables (see `Docs/Others/
  TODO_OS_Refactor.md` 7. item 1's audit of similar tables) rather than a
  dynamically-growable list, since the number of syscall-ABI compat layers a
  hobby OS realistically ships is small and known well ahead of time.

## 6. The three Linux ABIs

| ABI | `abi_mode` | Kernel | Trap | Numbering | Data model |
|---|---|---|---|---|---|
| Linux x86_64 | `PROCESS_ABI_LINUX` (1) | x86_64 | `syscall` | x86_64 table | LP64 |
| Linux i386 | `PROCESS_ABI_LINUX_I386` (2) | x86_64 | `int $0x80` | i386 table | ILP32 |
| Linux AArch64 | `PROCESS_ABI_LINUX_ARM64` (3) | arm64 | `svc #0` | asm-generic table | LP64 |

`PROCESS_ABI_IS_LINUX()` (Core/process/ProcessManager.h) is "is this a Linux
program at all" -- the fd table, /proc, the pty layer and the pipe/file code
ask that, not which ABI.

**Which ABI a program gets** is decided by `ELF_Loader.c` at `exec()`:
`ELFCLASS32`/`EM_386` is Linux i386; an `ELFCLASS64` image with
`EI_OSABI == ELFOSABI_LINUX`, or with a non-zero entry below the native code
base `0x4000000000`, is Linux x86_64 on the x86_64 kernel and Linux AArch64 on
the arm64 kernel. A `PT_INTERP` must be of the same ABI as the program.

### 6.1 One implementation, two front ends

`Syscall_LinuxCompat.c` implements Linux once, in the x86_64 numbering and
structure layouts. The i386 and AArch64 layers are front ends: they translate
a call into its x86_64 form, call `linux_syscall_core()`, and translate the
result back. Structures whose layout differs are rebuilt in scratch space just
below the caller's stack pointer (neither ABI has a red zone, and a restarted
call rebuilds it), where the shared code reads and writes it as it would the
program's own buffer. `linux_syscall_core()` leaves the result in a
`linux_call_t` rather than in the caller's registers, and when a blocking call
has to be re-executed it re-arms the caller's *own* syscall number (EAX for
i386, x8 for AArch64) and steps the PC back over the trap instruction (2 bytes
for `int $0x80`, 4 for `svc`).

What the front ends translate:

- **AArch64**: renumbering; `struct stat` (fstat/newfstatat); the four `O_*`
  flags whose values differ (`O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`,
  `O_LARGEFILE`, in `openat`, `openat2`, `fcntl(F_GETFL/F_SETFL)`); `clone`'s
  argument order (tls before child_tid); `PROT_BTI`/`PROT_MTE` (ignored).
  `struct epoll_event` needs nothing: the kernel's own epoll uses the natural
  16-byte layout when built for arm64 (Core/syscall/Syscall_Epoll.h). `rseq`
  returns ENOSYS (the preemption fixup exists only on x86_64).
- **i386**: every structure with a `long`, a pointer or a 32-bit `time_t`
  (timespec/timeval/itimer*, stat/stat64/statfs/statfs64, rusage, sysinfo,
  sigaction, stack_t, iovec, msghdr and its control messages, flock/flock64,
  rlimit, siginfo, linux_dirent, tms), 64-bit arguments split over two
  registers (`_llseek`, `pread64`, `ftruncate64`, `fallocate`, `fadvise64*`,
  `mmap2`'s page offset), the multiplexed `socketcall` and `ipc` (shared
  memory only), the 16-bit uid calls, old `sigaction`/`signal`/`sigprocmask`,
  `select`, `getdents`, and `set_thread_area`/`get_thread_area`. `int`
  arguments that may be negative (descriptors, pids, timeouts, offsets) are
  sign-extended per call. The `*_time64` calls map onto the x86_64 ones
  unchanged.

### 6.2 What is ABI-specific outside Compat/

- **Thread creation**: both front ends create `CLONE_THREAD` threads with
  `process_create_thread_clone()`, which starts the child from a copy of the
  caller's whole register frame (AArch64 glibc keeps the thread function in
  x10/x11 across the `svc`; i386 glibc pops it off the new stack after
  `int $0x80`). Everything that is not a thread goes through the shared
  `clone()`/`fork()`.
- **Signals** (Core/process/ProcessManager_Create.c): i386 `sigframe` and
  `rt_sigframe` (with the 624-byte `_fpstate_32` FXSAVE image) and the AArch64
  `rt_sigframe` (with an `fpsimd_context` record and a frame record), both at
  scheduling boundaries and for synchronous faults; `sigreturn`/`rt_sigreturn`
  for both. Neither ABI has a vDSO here, so a process gets a read-only page of
  return trampolines (`USER32_SIGPAGE`, `USER_ARM64_SIGPAGE`) used when the
  handler has no `SA_RESTORER` -- AArch64 glibc never passes one.
- **Initial stack**: 32-bit argv/envp/auxv words for i386 (with
  `AT_PLATFORM=i686`); `AT_HWCAP = FP|ASIMD` for AArch64.
- **uname**: `machine` is `x86_64`, `i686` or `aarch64` after the program's
  ABI.

### 6.3 Linux i386 on the x86_64 kernel

A 32-bit program runs in compatibility mode with the GDT's 32-bit user code
segment (0x1B); the user data segment has D/B set so it serves as a 32-bit
stack segment. `int $0x80` has a DPL-3 interrupt gate whose stub
(`isr_int80`, Arch/x86_64/cpu/Syscall_Entry.asm) builds the same register
frame as `syscall_entry`, at the same place, and passes EBX..EBP as the six
arguments. All exits back to user mode take the code/stack selectors from
per-CPU state set on every switch (`syscall_set_user_segments()`), and a
32-bit task always leaves through IRETQ, with DS/ES loaded and its ECX handed
back. A trap that does not match the task's ABI (`int $0x80` from a 64-bit
task, `syscall` from a 32-bit one) gets ENOSYS.

**TLS**: `set_thread_area()` descriptors live per thread
(`process_t.compat_tls`) and are copied into GDT entries 12-14 of whichever
CPU runs the thread; the thread's FS/GS selectors are saved when it leaves the
CPU and reloaded (GS through a SWAPGS pair) when it comes back.

**Address space**: a 32-bit program can only address the low 4 GiB, which the
x86_64 kernel identity-maps into every address space. A window of it
(`OS_CONFIG_LINUX_I386_WINDOW_BASE/SIZE`, default 0x08000000 + 256 MiB, which
covers the classic non-PIE link address 0x08048000) has its physical frames
withheld at boot, and an i386 process's page tables have the window's identity
entries removed (`paging_prepare_compat32_window()`), leaving a hole the
process fills demand-zero. Everything the process maps lives inside it
(`USER32_*` in Core/process/ProcessManager.h): the image and brk, a
page-granular reusable mmap area, the small bump heap, ld.so, the stack and the
trampoline page. The reservation costs the window's size in RAM and is skipped
-- with i386 programs then refused by the loader -- when the window is not free
RAM at boot; `OS_CONFIG_LINUX_I386_WINDOW_SIZE=0` turns it off. Multiarch
library paths are in `OS_CONFIG_LINUX_RUNTIME_LIB_PATH_I386`; the image does
not ship an i386 runtime.

### 6.4 Linux AArch64 on the arm64 kernel

AArch64 programs use the same address-space layout as x86_64 Linux programs
(PIE and ld.so are relocated to `USER_CODE_BASE`). Below the user windows the
arm64 TTBR0 tables are the kernel's own and shared, so a fixed-address
(ET_EXEC) program linked low -- the AArch64 default of 0x400000 -- is refused
by the loader; build such programs as PIE or static-PIE. Multiarch library
paths are in `OS_CONFIG_LINUX_RUNTIME_LIB_PATH_ARM64`; the image does not ship
an AArch64 runtime.

The address space of a Linux process on the arm64 kernel (the x86_64
programs run by the translator, section 7, live in it too):

- `[256 GiB, 288 GiB)` code, heap and stack windows; above them, up to
  512 GiB, the window `SYSCALL_GET_DISPLAY_FRAMEBUFFER` maps the display
  framebuffer into (`USER_DISPLAY_FB_BASE`/`USER_DISPLAY_FB_LIMIT`; every
  L1 slot from 256 GiB to 512 GiB is the process's own); and from 1 TiB the
  mmap arena. The kernel places mappings in `[1 TiB, 16 TiB)`
  (`USER_MMAP_BASE`/`USER_MMAP_LIMIT`); `MAP_FIXED`/`MAP_FIXED_NOREPLACE`
  are accepted, demand-zero, up to 128 TiB (`USER_MMAP_FIXED_LIMIT`), the
  47-bit range x86_64 programs assume. Wine probes for free space downward
  from `0x7fffffff0000` one 64 KiB step at a time and used to spend hours
  in refused `mmap()` calls before reaching 16 TiB.
- Below 256 GiB everything is the kernel's identity map, shared by
  every process: fixed mappings there fail, except in the low *shadow
  windows* (`paging_is_user_shadow_window()`):
  - `[0x70000000, 0x80000000)`, whose RAM is withheld at boot: Wine's
    `KUSER_SHARED_DATA` at `0x7ffe0000` and its low reservations;
  - `[0x10000, 0x08000000)` (`PAGING_WIN_EXE_BASE`/`_LIMIT`), which is
    flash and MMIO on QEMU `virt`, not RAM: where a Windows executable
    without relocations is placed (0x400000) and where WoW64 puts 32-bit
    heaps and stacks;
  - the part of QEMU `virt`'s 32-bit PCIe MMIO aperture
    `[0x10000000, 0x3eff0000)` that no BAR can reach
    (`g_paging_win_hole_base`/`_limit`, set by
    `arm64_user_windows_after_pci()` in `Arch/arm64/mmu/UserWindows.c`
    -- `arch_ops_t.user_windows_after_pci`, called by `kernel_main.c`
    after the PCI scan; it reads the BAR registers and
    bounds each BAR by its alignment instead of sizing it). Under EDK2 the
    32-bit BARs sit at the bottom, so this is
    `[0x11000000, 0x3eff0000)`, about 736 MiB with no RAM behind it. Before
    it, a 32-bit Windows program had 384 MiB in all, the top 256 MiB shared
    with Wine's 32-bit DLLs. Steam's bootstrapper buffers each package it
    downloads in one allocation, failed to get ~100 MB contiguous, and
    called `TerminateProcess(1)`;
  - RAM in `[0x80000000, 0x100000000)` withheld at boot
    (`g_paging_win_high_base`/`_limit`): the longest free run there, in
    16 MiB steps, up to `OS_CONFIG_ARM64_WOW64_HIGH_WINDOW_MB` (1 GiB),
    and only on a machine with at least
    `OS_CONFIG_ARM64_WOW64_HIGH_WINDOW_MIN_RAM_MB` (6 GiB) of RAM. It is
    usable only by 32-bit programs marked large address aware (Wine keeps
    the others below 2 GiB), and it costs its size in RAM whether Wine runs
    or not. Without it a 32-bit program had about 1.1 GiB in three pieces,
    where 64-bit Windows gives it 4 GiB. Steam's client update (the second
    stage, after the bootstrapper restarts itself) asks for one 331 MiB block
    on top of what it already holds. The request failed, and Steam started
    `steamerrorreporter.exe` and lost its worker threads. In the log this
    shows as `try_map_free_area mmap() error ... range 0x100000000-...`
    followed by `allocate_virtual_memory out of memory`. The address is
    above 4 GiB because Wine's upward walk through its last free range only
    checks the end of that range, not the 32-bit limit. The probe it makes
    at 4 GiB is the one the kernel refuses with `ENOMEM` (below);
  - RAM from exactly 4 GiB, `OS_CONFIG_ARM64_WIN64_4G_WINDOW_MB` (256 MiB),
    withheld at boot on the same terms. It is for 64-bit programs: Wine looks
    for some of their memory upward from 4 GiB, its per-thread kernel stacks
    and a 64-bit image whose preferred base is taken. Without the window
    that search stopped at once, and Wine fell back on its 32 MiB reserved
    area at 128 TiB. The translator then keeps that area from Wine, which
    moves the heap of a high-entropy-ASLR program back below 8 TiB (§7.4).

  A process may map its own pages there. The tables on the way are made
  private to it first (`shadow_unshare_path()` in
  `Arch/arm64/mmu/Paging_Main.c`), and the kernel's shared tables are never
  written. Inside a window an entry is the process's own when its frame is not its
  address (`shadow_desc_is_process()`): the identity entry maps a VA to
  itself, and no frame a process is given can equal its address there. The
  access bits cannot tell them apart, since a `PROT_NONE` page is EL1-only
  exactly like an identity entry. Judging by them made `mprotect()` skip such
  a page: Wine's re-protection of a committed page never reached the
  entry, and SteamSetup.exe faulted on memory Wine had made writable. The
  same test decides what `munmap()`, a mapping over the entry and process
  teardown free. Demand-paged file mappings (FileMap) ask
  `paging_is_user_range_mapped()` there instead of a translation, because
  the identity entry always translates.

  An anonymous `MAP_FIXED` mapping there is reserved, not committed
  (`paging_reserve_shadow_range()`): each page's entry becomes a marker
  that is not a descriptor (`ARM64_PTE_SHADOW_RESERVED`, or `_NOACCESS` for
  `PROT_NONE`). The demand-zero fault fills an accessible one, a `PROT_NONE`
  one faults to the program (Wine's guard pages), and `mprotect()` only
  switches the marker. `MAP_FIXED_NOREPLACE` takes a marked page as
  occupied, `munmap()` turns it back into the identity entry, and `fork()`
  passes it on. A system call may use an accessible marked page as a buffer
  (`process_user_range_absent_file_backed()`); Wine `pread()`s PE sections
  into memory it has just mapped. The windows used to be committed page by
  page at `mmap()`, and Wine reserves all of each one `PROT_NONE` when it
  starts. That cost every 64-bit Wine process the windows' size in RAM,
  about 128 MiB each, and would have been 860 MiB with the PCIe window.
- A refused `MAP_FIXED_NOREPLACE` (an address in the identity map) reports
  `EEXIST` below 4 GiB and `ENOMEM` above. Wine reads `EEXIST` as "taken,
  try the next 64 KiB" (`try_map_free_area()`); below 4 GiB the identity
  map and the shadow windows interleave, and that walk is how Wine reaches
  the next window. Above 4 GiB nothing can be had before the user windows
  at 256 GiB. A native 64-bit image whose preferred base (0x180000000) is
  taken was searched for from 4 GiB up, about four million refused calls,
  seconds at the start of every 64-bit Wine process. With `ENOMEM` Wine
  gives the gap up at once and goes on after its next view.
- That next view is usually in the mmap arena (1 TiB up), so the arena
  keeps fixed mappings apart from what `mmap(NULL)` hands out
  (`process_user_arena_fixed()`). Below the bump cursor the arena has been
  given out already, often to reservations nothing has touched, which the
  page tables cannot tell from free space, so `MAP_FIXED_NOREPLACE` there
  gets `ENOMEM`. A fixed mapping at or above the cursor moves the cursor
  past itself, so `mmap(NULL)` can never hand out the same range. Without
  that, a first attempt at `ENOMEM` ended with two of Wine's views
  overlapping (`create_view: Assertion 'view->protect & VPROT_SYSTEM'
  failed`) and `services.exe` dead during prefix creation.
- `fork()` is copy-on-write, as on x86_64: both sides map the frame
  read-only with a software bit, and the first write copies it (or, for the
  last owner, just takes write access back).
- A process's memory is freed when it exits, not when its parent reaps it:
  once its last thread has left the CPUs, its tables go on a deferred queue
  that frees them when no CPU runs on them any more (per-CPU TTBR0 tracking,
  `paging_space_active_on_any_cpu()`). A zombie nobody waited for used to
  keep its whole address space.
- In the mmap arena and the user windows, `PROT_NONE` is not enforced on
  pages never touched: they are filled with zeroes on first access whatever
  the protection was, so guard pages (glibc's thread stacks, Wine's 64-bit
  ones) only work once committed. In the shadow windows it is enforced
  (the `_NOACCESS` marker above).

### 6.5 Not provided (any ABI unless noted)

vDSO; `modify_ldt`; robust futex lists and `rseq` for i386; `rseq` for
AArch64; i386 `shmctl` other than `IPC_RMID`; i386 `sendmmsg`/`recvmmsg`,
`timer_create`, `preadv2`/`pwritev2`; AArch64 ET_EXEC images below
0x4000000000; ioctls whose argument structures contain pointers or `long`s are
passed to the shared code unconverted for i386.

### 6.6 Network interfaces: SIOCGIF* and NETLINK_ROUTE

Linux programs see at most two interfaces (`Compat/Linux/Linux_NetIf.c`):

| Index | Name | Type | Address |
|---|---|---|---|
| 1 | `lo` | `ARPHRD_LOOPBACK`, up | 127.0.0.1/8, scope host |
| 2 | `eth0` (once the NIC driver is up) | `ARPHRD_ETHER`, the NIC's MAC; running once it has an address | the stack's IPv4 address and mask (DHCP or the static default) |

Programs ask in two ways, and both are answered:

- **`SIOCGIF*` ioctls on any socket.** `SIOCGIFNAME`, `SIOCGIFINDEX`,
  `SIOCGIFFLAGS`, `SIOCGIFMTU`, `SIOCGIFTXQLEN`, `SIOCGIFHWADDR`,
  `SIOCGIFADDR`, `SIOCGIFNETMASK`, `SIOCGIFBRDADDR` and `SIOCGIFCONF`, the
  last with the i386 `ifconf`/`ifreq` layout for i386 programs. Wireless
  (`SIOCGIW*`) and ethtool requests fail, so programs treat `eth0` as wired.
- **`socket(AF_NETLINK, SOCK_RAW|SOCK_DGRAM, NETLINK_ROUTE)`**: the
  `RTM_GETLINK` and `RTM_GETADDR` dumps (IPv4 only), a single `RTM_GETLINK`
  by index, and an empty dump for any other `RTM_GET*`. Other requests get
  `NLMSG_ERROR` `-EOPNOTSUPP`. There are no change notifications: a socket
  bound to multicast groups simply never receives anything. Other netlink
  protocols (`NETLINK_KOBJECT_UEVENT`, ...) still fail with
  `EPROTONOSUPPORT`.
- **`/proc/net/route`** (and `/proc/self/net/route`): the IPv4 main table in
  Linux's text form, with `eth0`'s default route through the gateway and
  its subnet route. ProcFS asks the Linux layer for `/proc/net/*` through
  `procfs_set_net_hook()`; the only other file there is `/proc/net/tcp`
  (the IPv4 TCP connections, `tcp_format_proc_net()`). Wine's
  `nsiproxy.sys` reads this file for `GetIpForwardTable()` and
  `GetBestRoute()`, so without it Windows programs saw an empty route
  table.

The netlink socket is an entry of the AF_UNIX table
(`unix_socket_create_netlink()` in `IPC/UnixSocket.c`): a datagram endpoint
connected to itself. Blocking receives, `poll`/`epoll`, `fork` and `close`
therefore need nothing of their own. Every way of sending (`write`, `send`,
`sendto`, `sendmsg`) reaches the one place AF_UNIX queues a message. For a
netlink socket that place hands the bytes to the request handler, which
queues the answer back on the same socket. `recvmsg` reports the kernel
(`sockaddr_nl`, pid 0) as the sender and sets `MSG_TRUNC` for a reply that
did not fit. glibc's netlink reader requires both: it reads `nl_pid` from
`msg_name` whether or not the kernel wrote it.

Why this exists: glibc's `if_nameindex()` and `getifaddrs()` work only
through NETLINK_ROUTE, with no fallback. Wine's `nsiproxy.sys` walks the
result of `if_nameindex()` without checking it for NULL, so it faulted while
holding its interface-list lock, and every later interface query (iphlpapi,
WinHTTP's proxy autodetection) deadlocked. Steam's bootstrapper then never
sent its first request and reported "Steam needs to be online to update".

### 6.7 Blocking writes to a pipe are never short

A pipe holds 64 KiB, and the kernel cannot sleep in the middle of a syscall
and resume it: a blocking call waits by being restarted. For a `write` or
`writev` that has already moved part of its data, a restart would send that
part again. So the progress is kept in the thread's record
(`lx_write_key`/`lx_write_done`, `linux_pipe_write_all()`). The restarted
call, recognised by its number and arguments, carries on from there and
returns the whole count. Errors after a partial write (`EPIPE`) report the
bytes that went through, as Linux does. Non-blocking pipes still take short
writes.

Wine needs this: its server requests are a single `writev` on a pipe, and
anything short is a protocol error ("wine client error: partial write"), so
the thread is killed and the request never completed. nsiproxy's answer to an interface
query is about 120 KB.

A pipe's slot in the kernel's pipe table is chosen and claimed under the
file-table lock, the lock that also frees it (`syscall_file_pipe()` in
`Core/syscall/Syscall_File.c`). It used to be picked with no lock and
marked in use only after both descriptors existed, so two `pipe()` calls at
the same moment could share one slot. When one process then closed its
ends, the slot was freed under the other's open descriptors, and every read
and write on them failed with `EIO`. Two `explorer.exe` starting together
during prefix creation hit this about once in eight boots ("wine client
error: wakeup read: Input/output error"), and the session never got a
desktop.

### 6.8 Timed waits keep their deadline

A wait cannot sleep inside the kernel either: `poll`, `ppoll`, `select`,
`pselect6` and `epoll_wait` park for one slice (4 ms, backing off to 32 ms
while nothing happens) and then return or restart. A finite timeout is a
per-thread deadline (`lx_wait_remaining_ms()`), keyed by the call and its
arguments. A restart that is not due yet goes round again, and only the
call that finds the deadline passed reports the timeout. A signal still
ends the wait with `EINTR` (`lx_is_signal_interruptible_wait()`).

`select` and `pselect6` used to return 0 after the first slice. That
reads as "timeout expired", and `select(0, NULL, NULL, NULL, &tv)` is how
Wine sleeps: `NtDelayExecution()` takes a 0 for "slept". So every
`Sleep(n)` of a Windows program ended after 4-32 ms. Steam's bootstrapper
paces its download thread with `Sleep(250)` and posts the UI thread a
message each time round. The UI thread fell behind that flood and never got
back to its network loop, so the update stalled under a window that was
never repainted. A NULL timeout still returns 0 after a slice (a wakeup
the caller retries): restarting it in-kernel hung Xorg's input setup
(`TODO_Doom_Xorg_MethodA.md` M23).

A thread blocked in `read()` or `write()` on a pipe parks on that pipe's
own wait channel (`poll_wait_park_chan()`, `kernel_pipe_t.rchan`/`wchan`),
and only that pipe's writes and drains wake it. `poll_wait_notify()` wakes
every thread parked anywhere, so a blocked pipe reader used to be woken by
every pipe write and socket event in the system, re-run its read and park
again. Every idle Wine thread waits like that, on its server wakeup pipe.
With a Wine session's ~40 idle threads, each took 2-3 million wakeups and
up to 100 s of CPU in a quarter of an hour, and together they held four of
six CPUs. Steam's update went from ~0.17 to ~1 MB/s, and prefix creation
up to the installer's first window from 220 to 150 s. A drain notifies
globally only when the pipe was full, the one state a parked POLLOUT poller
can be waiting on. Writes still notify globally, for poll/epoll/select
readers.

### 6.9 `epoll` and `poll` sets of any size

An epoll instance's interest list grows on demand, from 32 to 8192 entries
(`Core/syscall/Syscall_Epoll.c`), and `poll`/`ppoll` take as many descriptors
as a process can have (4096). Both are scanned in batches of 64, so neither
holds its lock, or needs a kernel buffer, for the whole set.

The old limits were 192 and 256. wineserver watches one request pipe per
Windows thread and runs all of Wine on one thread. When `epoll_ctl()` refuses
a descriptor it gives up epoll for good and calls `poll()` with all of them;
past 256 that failed with `EINVAL` at once, and wineserver spun on it. The
Steam client has about 900. Every Windows program then stands still, each
thread blocked in `read` on its wineserver reply pipe, while one CPU is busy.

### 6.10 `MAP_SHARED` of a file on a disk

All writable shared mappings of one file, in any process, map the same
physical pages (`Core/memory/SharedFile.c`). A store through one is seen
through the others at once, `read()` on any descriptor sees it, and
`write()` and `ftruncate()` show up in the mappings: the VFS asks for those
pages on every read and write of a file that has them
(`vfs_set_mapped_files()`, `Core/vfs/VFS.h`). Changed pages go back to the
file on `msync()`, when a mapping goes away -- `munmap`, `MAP_FIXED` on top of
it, exec, exit, a killing signal -- and with the last one at the latest. Which
pages changed is found by comparing each with a hash of what the file holds.
(tmpfs files and memfds had shared pages already, `vfs_driver_t::share_map`.)

Before, such a mapping was a private copy made by `mmap()` and written back
by `munmap()` alone. Wine puts named sections of files in the user's profile
on it, and gives up a view in its reserved address space with a `PROT_NONE`
`MAP_FIXED` mapping instead of `munmap()`. So WinINet's cache index
(`index.dat`) was all zeros for every program but the one that created it,
and stayed so on the disk. The next program to open it tried to rebuild it,
could not delete what another had open, and called itself again until its
stack ran out: Steam's updater, 16 seconds into the first start.

Along with it:
- `munmap()` and `MAP_FIXED` over part of a fixed shared mapping take that
  part and leave the rest (`shared_memory_unmap_range()`,
  `shared_memory_replace_range()`). The old record used to survive a
  `MAP_FIXED`, and a later `munmap()` nearby unmapped the whole of it, along
  with whatever had been mapped there since.
- An object may be mapped any number of times (32 before).
- An open file on a disk knows its size when another descriptor changed it,
  and the 4 KiB read cache of a descriptor is dropped when the file was
  written through another one (`vfs_content_generation()`).

Different from Linux: after `fork()` the child has copies of the pages, and
a read-only `MAP_SHARED` mapping joins only when a writable one exists
already; otherwise it is a snapshot (small ones) or demand-paged (FileMap).

### 6.11 File locks

`fcntl(F_SETLK, F_SETLKW, F_GETLK)`, their `F_OFD_` twins and `flock()` are
real locks (`Core/syscall/FileLock.c`), with Linux's rules:

| | Belongs to | Gone when |
|---|---|---|
| record lock | the process | it closes *any* descriptor of the file, or ends |
| OFD lock, `flock()` | the open file description | its last descriptor or mapping goes |

Record locks of both kinds exclude each other, `flock()` is apart, a forked
child has none of its parent's record locks, and unlocking the middle of a
range leaves two. A waiter looks again every 10 ms. Different from Linux: there
is no deadlock detection (`EDEADLK`), a signal handler does not end the wait
with `EINTR` (the call is made again, as if by `SA_RESTART`), and locks on
things without a file behind them (pipes, memfds, directories) are granted as
before.

Until 2026-12-12 every lock was granted to everybody, and that lost data.
wineserver holds a record lock on `<server dir>/lock` for as long as it lives:
the next one starts only when the last has written the registry back. Without
it, a program started in the seconds after another one had ended got a new
wineserver that read the registry as of the old one's last periodic save (every
30 s), and later saved that over the complete one. On a first start of Steam
the installer's session follows wineboot's closely enough; now and then
everything wineboot had registered after that save was missing -- 3290 keys,
the 32-bit crypto providers among them, so that Steam's updater could not do
HTTPS ("Steam needs to be online to update", `http error 0` in
`logs/bootstrap_log.txt`).

### 6.12 AF_UNIX connections waiting to be accepted

`connect()` makes the server's end of the connection itself and puts it in
the listener's backlog, as on Linux (`unix_socket_connect()`,
`IPC/UnixSocket.c`). `accept()` hands out the one that has waited longest.
What a client writes, and the descriptors it sends, before it is accepted are
in that end's own ring; a client that leaves early is accepted all the same,
hung up behind its bytes; and when the listener closes, the waiting clients
see a hangup. A connection counts as an arrival on the listener for
edge-triggered epoll. Different from Linux: the `listen()` backlog size is not
enforced, so `connect()` never waits.

Until 2026-12-12 there was no server's end before `accept()`, so clients wrote
into the one ring of the listener, and `accept()` moved all of it to the
connection it made. Of two X clients connecting at the same moment, the first
accepted got both setup requests. The second waited for an answer that never
came, and the X server took its 12 bytes for the start of a request of the
first one, which then lost its next real request and waited too. Wine starts
two `explorer.exe` side by side while it creates a prefix; about one first
start in fourteen stood still there, with the machine idle.

## 7. Programs for the other CPU: the translator

A Linux ELF built for the CPU the kernel was **not** built for -- an x86_64
program on the arm64 kernel, an AArch64 program on the x86_64 kernel -- runs
under a user-mode CPU translator, the same arrangement as binfmt_misc +
qemu-user on Linux (or Rosetta 2 on macOS):

| Kernel | Foreign program | Translator on the image |
|---|---|---|
| arm64 | Linux x86_64 (`EM_X86_64`) | `/Userland/Translator/x86_64.ELF` |
| x86_64 | Linux AArch64 (`EM_AARCH64`) | `/Userland/Translator/aarch64.ELF` |

Source: `Userland/Application/Translator/` (README there for the internals).
i386 programs on the arm64 kernel are not handled.

### 7.1 What the kernel does

Only the dispatch, in `Core/process/ProcessManager_Create.c`
(`process_foreign_translator()`), for both `execve()` and the native spawn
path: when the target is an ELFCLASS64 file for the other CPU and
`OS_CONFIG_TRANSLATOR_DIR/<isa>.ELF` exists, the kernel loads the translator
instead, with

    argv = { <translator>, "-0", <argv[0]>, <program path>, <argv[1..]> }

(the qemu-user command line). The check comes after the `#!` step, so a
script whose interpreter is a foreign binary works as well. The process
keeps the *program's* name and exe path (`ps`, `/proc/<pid>/exe` -- a re-exec
of `/proc/self/exe` comes back through the same dispatch); the launch log
says `exec (translated)` / `spawn (translated)`. A spawned program gets the
library path of its own ISA in `LD_LIBRARY_PATH`
(`OS_CONFIG_LINUX_RUNTIME_LIB_PATH` for x86_64 programs,
`..._ARM64` for AArch64 ones). `OS_CONFIG_TRANSLATOR_DIR` set to `""`, or a
missing translator file, turns it off; the program then fails to load as
before.

To the kernel the translator is an ordinary Linux program of its own CPU
(static, `EI_OSABI = ELFOSABI_LINUX`, linked at `USER_CODE_BASE`), so
everything after the dispatch is the existing Linux ABI of that kernel
(§6): its system calls, signals, threads and faults. The one thing the
arm64 kernel provides for it besides: EL0 may clean and invalidate caches
by address and read `CTR_EL0` (`SCTLR_EL1.UCI`/`UCT`, set in
`Arch/arm64/mmu/Paging_Main.c` as Linux sets them), which the translator's
JIT needs to make the code it writes visible to instruction fetch.

### 7.2 What the translator does

- **Loading.** It maps the program and its `PT_INTERP` itself: one
  anonymous reservation per image, the whole pages of each segment mapped
  privately from the file over it (`MAP_FIXED`; the kernel's FileMap pages
  them in on first touch and, on arm64, shares them between processes),
  and the partial pages at segment ends copied in with `pread`, so
  overlapping segments and odd alignments need nothing more from the
  kernel. (Copying whole segments made every process exec'd from
  Chromium's binary hold its ~350 MB image.) It builds the initial stack and auxiliary vector for the
  guest (`AT_PLATFORM`, `AT_HWCAP` of the guest CPU, no `AT_SYSINFO_EHDR`:
  there is no vDSO) and starts the guest's dynamic linker. Guest and host
  share one address space: a guest pointer is a host pointer, so a system
  call whose arguments are plain memory is a renumbering at most.
- **CPU.** One emulator per guest ISA: x86_64 integer, x87, MMX, SSE, SSE2
  and SSE3 (CPUID reports exactly that, so ifunc-selecting code never picks
  an SSSE3+/AVX path); AArch64 ARMv8.0 integer, FP and Advanced SIMD
  (`AT_HWCAP = FP | ASIMD`; PAC/BTI hints execute as NOPs).
  x86_64 code on the arm64 kernel is compiled to AArch64 machine code by a
  JIT: guest registers in host registers, flags computed only where they
  are read (`cmp` + `jcc` becomes `cmp` + `b.cond`), most SSE as AdvSIMD,
  LOCKed instructions as exclusive load/store loops, translations chained
  to each other and to an inline indirect-branch table, and faults in
  generated code mapped back to the guest instruction and its exact
  register and flag state. AArch64 code on the x86_64 kernel runs through
  a per-thread cache of predecoded "uops" (a handler plus decoded operands)
  instead. In both, whatever has no native form runs through the
  instruction-at-a-time interpreter, which stays the reference
  implementation (`XL_NOBLOCKS=1` runs it alone, `XL_NOJIT=1` the uop
  engine for x86_64). A translation of code in a range mapped executable
  and not writable is trusted until that range is unmapped, remapped or
  made writable; any other is compared with guest memory before it runs,
  so code the guest rewrites (a JIT of its own) is retranslated. Where the two
  hosts' floating point differs from the guest's (NaN propagation, the
  sign of the default NaN, MIN/MAX of NaN and signed zeros, overflowing
  float-to-int conversion) the guest's behaviour is reproduced explicitly.
  The x86 guest's memory ordering is kept x86-like (TSO) with barriers once
  the process has a second thread.
- **System calls.** Guest calls are turned into the canonical form -- Linux
  x86_64 numbering and structure layouts, the choice §6.1 makes in the
  kernel -- and then into the host's own (identity on x86_64; on arm64 the
  calls the generic table dropped become their `*at`/`p*` successors, and
  `struct stat`, `struct epoll_event`, four `O_*` flags, `getdents` and
  `clone`'s argument order are converted). `seccomp`, `rseq`, `io_uring`
  and `modify_ldt` are refused: they would expose guest code or guest
  numbers to the host kernel.
- **Signals.** The guest's dispositions live in the translator. A host
  handler only queues a signal; the interpreter takes it at an instruction
  boundary and builds the guest's own `rt_sigframe` (x86_64 or AArch64
  layout, with its FP state), and the guest's `rt_sigreturn` restores from
  it. A blocking system call is made in a window the handler can bail out
  of with `EINTR`, after which the call is re-run or not according to the
  guest handler's `SA_RESTART`. The host's blocked mask mirrors the guest's
  (minus SIGSEGV/SIGBUS/SIGILL/SIGFPE/SIGTRAP, which must always reach the
  translator); a fault while touching guest memory becomes the guest's
  SIGSEGV on the faulting instruction.
- **Threads and processes.** `clone(CLONE_VM)` becomes a host thread with a
  copy of the caller's guest CPU state; fork is a host fork; vfork runs as a
  fork. `execve()` goes to the host kernel, which dispatches again.

### 7.3 The image

On x86_64 nothing changes: the bundled Linux runtime is x86_64. On arm64 the
same x86_64 runtime (`Vendor/LinuxRuntime`, `Build/x86_64/LinuxRuntime/stage`)
is now bundled too and runs under the translator -- `/bin/sh` (dash),
fastfetch, xterm, ... -- unless the image is built with
`LINUX_RUNTIME_TRANSLATED=0`. No AArch64 runtime is shipped on either
image.

### 7.4 Limits

- Speed: x86_64 programs on arm64 run a few times slower than native
  (a mixed benchmark and a dash loop: 25-30 times faster than the uop
  engine), compute-bound SSE code more slowly than integer code (XMM
  registers stay in memory). AArch64 programs on x86_64 have no JIT: the
  uop engine runs on the order of 10^8-10^9 guest instructions per second,
  roughly 25-50 times slower than native.
- x86_64: SSE3 is the newest extension (enough for Google Chrome's CPU
  check, not for its speed); no SSSE3, SSE4, AVX or BMI. x87 transcendental
  instructions (FSIN, FYL2X, ...) are computed in double precision.
  Fixed-address (non-PIE) programs linked below `0x4000000000` -- the static
  BusyBox, for one -- cannot be placed on the arm64 kernel, whose low page
  tables are shared.
- AArch64: no LSE atomics, SVE, CRC32 or crypto extensions (none are
  reported).
- `vfork()` is a fork; `posix_spawn()` therefore cannot report an `execve`
  failure through its shared-memory channel and reports success instead.
- 32-bit Windows programs under Wine (WoW64) run on the arm64 kernel only.
  Wine 10's 64-bit loader starts a PE32 in its "experimental wow64 mode" by
  itself. What that needs, and where each piece is:
  1. the i386 PE DLLs, from `libwine:i386` (`Vendor/LinuxRuntime/
     packages.wine32.lock`, staged into `.../wine/i386-windows`);
  2. 32-bit code: the translator's compatibility mode (`x86cpu_t.mode32`).
     It handles far transfers to and from CS 0x23 (`wow64cpu.dll`),
     `int $0x80` for `set_thread_area` (the 32-bit %fs, selector 0x63), and
     the opcodes 64-bit mode removed. 32-bit code is translated by the JIT
     into a cache of its own (`gthread_t.engine32`), with a 4-byte stack and
     addresses wrapping at 4 GiB; `XL_NOJIT32=1` runs it through the
     interpreter instead (Translator README, "32-bit code");
  3. low memory for executables without relocations (0x400000): the exe
     shadow window `[0x10000, 0x08000000)` (§6.4).

  The Steam installer (`SteamSetup.exe`, NSIS) installs Steam, and the
  32-bit `Steam.exe` bootstrapper validates the CDN's certificate (with
  the CRL fetches CryptoAPI makes through wininet) and downloads its
  336 MB update on an Apple-silicon host. Its fixes, in order:
  - `select()` keeps its timeout (§6.8). Before, the window stayed white
    and the download stopped.
  - The PCIe window (§6.4). Before, it ran out of 32-bit address space
    at 190 MB.
  - Native MMX in the translator's JIT (Translator README).
  - Per-pipe wait channels (§6.8). Before, every pipe write woke every
    blocked Wine thread.
  - A scheduler pick that scans only live process slots: one pass up to
    `g_process_slot_limit`, where it was three passes over all 1024
    slots of a 3.7 KB `process_t`, 60-90 us a context switch under the
    process table lock.

  Before the last two, Steam's main thread spent two thirds of its time
  waiting for wineserver replies. It never got round to two of the ~22
  connections it opens at once: the CDN's TLS answers sat unread until
  Steam's 60 s timeout ("failed after 0 bytes", then "Exhausted list of
  download hosts" and "Failed to load steamui.dll"). Now the whole update
  downloads in about 2.5 minutes, Steam extracts it, exits 42 and restarts
  into the client's own 240 MB update. Three more fixes got that through:
  - the high window (§6.4), for its 331 MiB allocation;
  - chunked tmpfs storage (VFS_and_FileSystems.md §10), for `libcef.dll`
    (~330 MB) in `/tmp/wine`.

  The 64-bit Steam client that the update installs then crashed in its
  first seconds, on a NULL+8 read in `rep movsq`:
  - It keeps lock-free list nodes as `(pointer << 21) | counter`, which
    allows 43 bits of address.
  - Its stack and the list were above 8 TiB, in Wine's top reserved area
    `[0x7ffffe000000, 0x7fffffff0000)`. Wine had served them from there
    because the program is built for high-entropy ASLR, and Wine gives up
    its low reserved areas for such a program.
  - The fix keeps that area from Wine (Translator README, "Address space
    for Windows programs"). That works only together with the 4 GiB
    window (§6.4), since the area had also been Wine's only place for what
    it searches for upward from 4 GiB.

  The client reaches its sign-in window ("Sign in to Steam", with the QR
  code from Valve's servers), which takes about a minute from the icon once
  it is installed; typing and the mouse work in it. It updates itself when
  there is something to update and otherwise logs `Nothing to do`. What that
  took, after the crash above, in the order it was found:
  - `read()`/`pread()` on a file return the whole count, up to Linux's
    0x7ffff000 bytes, where they used to stop short at the kernel's copy
    buffer.
  - A write to a page the program itself made read-only is its SIGSEGV
    again (`own_page` in `Arch/arm64/cpu/Exception.c`). The file-mapping
    fault path called it served, and the write was retried for ever. Wine
    does that on purpose while it relocates a DLL, with the loader lock
    held. An abort that keeps coming back at one instruction and page is
    reported on the serial line ("the same abort keeps coming back").
  - FAT32 gives an open file an identity that survives a rename and is not
    handed to another file meanwhile (VFS_and_FileSystems.md). The updater
    moves new files over mapped ones; cached pages of the old `steamui.dll`
    were then served for the new one.
  - `/proc/net/tcp` (§6.6).
  - 2048 pipes and 8192 descriptors system-wide, for 256 and 2048: each Wine
    thread has three pipe ends, and the client with its web helper runs
    several hundred threads.
  - Descriptor ranges of their own for Linux and native programs
    (`allocate_fd_locked()`, `Core/syscall/Syscall_File.c`). Linux programs
    took the lowest free global numbers, and native programs can use only
    those below 512: with Steam open and its ~1800 descriptors, the desktop
    could not start another program ("descriptor table full" on the serial
    line). Linux programs now get 1024 and up. A file that one passes to a
    native program (a `wl_shm` pool to the window manager) is duplicated into
    the native range on receipt.
  - A REX prefix that another prefix follows is ignored (Translator README).
  - `epoll` and `poll` sets of any size (§6.9).
  - `bind()` to port 0 picks the port at once, and packets for 127.0.0.1
    come back (Network_Stack.md §4.1, §5). The client's interface is web
    pages in `steamwebhelper.exe` that reach `steam.exe` through
    `ws://127.0.0.1:<port>/`. Without either it showed "Unexpected Transport
    Error".
  - Shared pages for `MAP_SHARED` of disk files (§6.10). The 32-bit updater
    crashed on its first start in a new prefix, over a WinINet cache index
    that read as zeros.
  - File locks (§6.11), for a registry that keeps its 32-bit half, and a
    backlog for AF_UNIX connections (§6.12), for a prefix creation that does
    not stand still.
  - Running out of memory ends a program, not the machine. Steam and two
    browsers do not fit in 8 GiB. The signal frame for a process was written
    with the process table locked, and when the copy-on-write copy of its
    stack page failed for want of a page, the kernel's own write faulted and
    the fault handler waited for that lock. `signal_prepare_user_range()`
    (`Core/process/ProcessManager_Create.c`) makes the pages present and
    private first; a process whose frame cannot be written is killed ("no
    signal frame" on the serial line).
  - Less memory: the kernel heap grows as it is needed
    (Kernel_Architecture.md §3.3) instead of taking an eighth of the machine
    at boot, and the translator keeps about half as much per translated block
    (its README). With Steam at its sign-in window, 2.0 GiB of 8 are free,
    where 0.9 GiB were; Chromium fits beside it.
  - FAT32 appends that do not slow down with the file, and ENOSPC and
    `statfs` for a disk that fills up (VFS_and_FileSystems.md §11).
  - Arial and the other families every Windows has, as the Liberation fonts
    (`Vendor/LinuxRuntime/stage-wine.sh`). While a web font loads, Blink
    asks DirectWrite for one of them as a last resort, and with none
    installed it drops the web font too: every label was blank.

  The web helper is started with `-no-cef-sandbox -cef-disable-gpu
  -cef-disable-gpu-compositing` (`Steam.program`). Chromium's sandbox cannot
  start its children under Wine, and there is no Direct3D device to use, so
  the interface is drawn in software. Games have the same limit: what needs
  Direct3D gets wined3d on llvmpipe, all of it translated.

  To look inside the interface, add `-cef-enable-debugging` to `Arguments=`
  and forward a host port to guest port 8080: that is Chromium's DevTools
  protocol. Its requests and console tell more than Wine's log.

  Steam is on the arm64 image by default (Start menu, ゲーム). The build
  fetches only Valve's installer (`Userland/Application/Wine/Makefile`,
  target `steam`; the URL has no version, so a changed file is staged
  with a warning) and cuts its icon out of it (`Tools/pe_icon.py`). The
  entry runs `Wine.ELF .../Programs/Steam/Steam.program`; that description
  names the installed program (`C:\Program Files (x86)\Steam\steam.exe`)
  and the installer (`SteamSetup.exe /S`). The launcher runs the installer
  first when the program is not in the user's prefix yet
  (`Wine/Start.c`). Two faults stopped that first install:
  - Debian's Wine keeps the name of wineserver's socket directory
    (`/tmp/wine-XXXXXX`) in `$WINEPREFIX/wineserver` and replaces that
    file whenever its mode is not 0400. With the prefix in a FAT32 home,
    which keeps no modes, every Wine process made a directory of its own
    and the client never found its server (`wine: chdir to
    /tmp/wine-.../server-...: No such file or directory`). Wine uses
    `/run/user/<uid>/wine` instead when `/run/user/<uid>` exists; the login
    screen now makes it, and the Wine launcher runs Wine as the session's
    uid (Userland_Specification.md, login screen).
  - Process ids were reused at once: a pid is its process-table slot, and
    the lowest free slot was handed out. wineserver watches a Windows
    process that has gone with `kill(pid, 0)` for about half a second
    (`process_sigkill()`) and then sends it SIGKILL. wineboot starts
    `winemenubuilder.exe` (disabled, gone in 25 ms) right before
    `services.exe`, which got its pid and, half a second later, the
    SIGKILL ("Unexpected termination of services.exe - exit code 1");
    without services the installer exits with 2. `find_free_slot()`
    (Core/process/ProcessManager_Create.c) now passes over a slot freed
    in the last 3 s while another one is free.

  Building the prefix in the FAT32 home took 12.5 minutes, because writing
  ran at under 2 MB/s. The cause was Linux `write()` going down in 512-byte
  pieces, plus a cluster-at-a-time file growth (VFS_and_FileSystems.md §11).
  That outlasted Wine's five-minute wait for wineboot, and once the prefix
  came out with its 32-bit half unfinished:
  - The `Wow64Install` rundll32 ran its DLL registrations but never got to
    AddReg, so the 32-bit `ProgramFilesDir` was left as shell32's
    unexpanded default, `%SystemDrive%\Program Files (x86)`.
  - NSIS offered that path as the install directory, with Install greyed
    out, and `/S` exited with 2.
  - `wineboot -u` repaired it.

  (A 32-bit half that stops short like this is also what the missing file
  locks of §6.11 left behind, and that may have been the cause here too.)

  With the writes fixed, the prefix takes about a minute, the installer a few
  seconds, and the first launch from the Start menu goes straight on to
  the update download (336 MB in about a minute). Should a prefix still come
  out like that, the launcher catches it: when the program is
  still missing after the installer has run, it runs `wineboot -u` and
  then the installer once more.

  On the x86_64 kernel nothing of this is done: the GDT has 0x23 and the TLS
  entries (§6.3), but a 64-bit process cannot `int $0x80`, and it can use
  only small windows of the low 4 GiB, where WoW64 puts every 32-bit image,
  heap and stack.
- What runs on arm64 (QEMU HVF, 8 GiB): Chromium headless (`--dump-dom`
  with JavaScript, about 10 s) and with its X11 window through XSession
  (first-run page drawn in about 50 s); Wine 10 (`wine64 cmd.exe /c echo`,
  the prefix created on the first start in about a minute; `winecfg`
  through XSession; PuTTY 0.85 from its Start-menu entry, which reaches
  GitHub's `login as:` prompt over SSH -- about 140 s for the first start of
  a boot, which builds the prefix, and about 70 s after that). Chromium's zygote and crashpad handlers outlive a
  browser that exits, keeping about 1 GiB and the profile's
  ProcessSingleton, so a second launch hands its URL to them and exits.
