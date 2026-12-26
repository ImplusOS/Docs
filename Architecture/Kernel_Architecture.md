# Kernel Architecture

One ELF64 image (`Kernel_Main.ELF`) with loadable driver modules. All paths
below are under `Kernel/Source/`.

## CPU abstraction

| Interface | Purpose |
|---|---|
| `Include/Interfaces/ArchOps.h` | `arch_ops_t`: CPU tables, interrupts, timer choice, entering user mode, reserving low memory windows |
| `Include/Interfaces/HAL_CPU.h`, `HAL_IO.h`, `UART_HAL.h`, `Timer_HAL.h` | CPU registers, port I/O, early serial, timers |
| `Include/Interfaces/MMIO.h` | Device register access |
| `Arch/$ARCH/MMU/Paging.h` | Page tables; both CPUs provide the same functions |

| | x86_64 | arm64 |
|---|---|---|
| System call | `syscall`/`sysretq` | `svc #0` |
| Interrupt controller | IOAPIC and LAPIC | GICv2 or GICv3 |
| Timer | LAPIC | Generic Timer |
| Starting other CPUs | AP trampoline | PSCI |
| Early serial | COM1 (0x3F8) | PL011 (0x09000000) |
| Address space | One PML4 per process | One TTBR0 table per process; the kernel image is in TTBR1 |

**On arm64, use the `mmio_*` functions for every device register.** HVF cannot
emulate the load and store forms a compiler may choose for a plain `volatile`
access.

## Processes and threads

`Core/Process/`. Every thread takes a slot in one table of 1024
(`OS_CONFIG_PROCESS_MAX_COUNT`), and its pid is its slot number.

- **Scheduler** (`ProcessScheduler.c`): round robin at 250 Hz. It takes a
  real-time task first, then one that has just been woken, then any other.
  Only slots up to the highest one in use are scanned.
- **States**: `READY`, `RUNNING`, `BLOCKED`, `ZOMBIE`, `DEAD`, `INIT`.
- **fork** is copy-on-write (`KERNEL_COW_FORK`).
- **exec and spawn** go through `Core/ELF/ELF_Loader.c`, which also decides the
  process's ABI. A program for the other CPU is started under the translator
  ([Compatibility Layers](Compat_Layers.md)).
- **Capabilities**: a mask (`PROCESS_CAP_*`) for serial, process, file, memory,
  input, signal, IPC, network and display. Processes get all of them by
  default.

### Blocking

A system call cannot sleep half way and carry on. A blocking call parks the
thread and is **run again from the start** when it wakes. So:

- Check first, then change state. Work done before parking happens twice.
- A call that has moved part of its data must record the progress, as
  `write()` on a pipe does.
- A timeout is stored as a deadline, not as a remaining time.

Waiters use `Core/Syscall/Poll_Wait.c` (poll, epoll and per-pipe channels),
`Syscall_Futex.c` or `Core/Sync/WaitQueue.c`. Read the wait generation
*before* checking the condition, or a wake-up between the two is lost.

## System calls

Numbers are in `Core/Syscall/Syscall.h` and dispatch is in
`Syscall_Dispatch.c`.

| | Number | Arguments | Result |
|---|---|---|---|
| x86_64 | `rax` | `rdi rsi rdx r10 r8 r9` | `rax` |
| arm64 | `x8` | `x0`–`x5` | `x0` |

| Range | Group |
|---|---|
| 1–12 | Serial, processes, threads |
| 23–47 | Files, memory, input, signals, IPC |
| 48–61 | Display, window service |
| 100–109, 138 | TCP and UDP |
| 110–127 | Process information, launch arguments, boot profile |
| 130–145 | Sockets (140 is the wall clock) |
| 150–196 | Memory protection, epoll, clocks, futex, clone, signals, shared memory, fork, exec |
| 200–219 | System information, DRM, evdev, raw disks, boot font |
| 220–236 | AF_UNIX, audio, CPU usage, priority |
| 250–254, 260–261 | Shutdown, memory totals, debug information |
| 262–284 | Wi-Fi, kernel log, shared-memory descriptors, spawn with environment, disk and GPU usage, file information, network configuration |

Errors are negative `os_status_t` values (`Include/Kernel/Status.h`), chosen to
equal negative errno values.

### Adding a system call

1. Add the number to `Syscall.h` and the case to `Syscall_Dispatch.c`.
2. Copy every user pointer with `Core/Usercopy`
   ([rules](Memory_and_Hardening.md#user-pointers)).
3. Add the wrapper to `Userland/Source/Syscalls.c` and the declaration to the
   right header in `Userland/API/Source/`.
4. Linux programs do not see native calls. If they need the feature, add it to
   `Compat/Linux/`.

## File descriptors

Native programs and Linux programs share one kernel table, split into ranges:

| Numbers | Use |
|---|---|
| 0–511 | Files of native programs |
| 512–767, 0x9000 and up | Internet sockets (1024 in total) |
| 768–1023, 0x8000 and up | AF_UNIX sockets (1024 in total) |
| 1024–8191 | Files of Linux programs |

A Linux program never sees these numbers. `Compat/Linux/Linux_FdTable.c` gives
each one its own table starting at 0. When a Linux program passes a file to a
native one, the file is duplicated into the native range.

## IPC

- **Messages** (`IPC/IPC.c`): a queue of 128 messages of up to 256 bytes per
  process. The window manager protocol uses it.
- **AF_UNIX sockets** (`IPC/UnixSocket.c`): streams, datagrams and descriptor
  passing. The Linux netlink socket is built on the same table.
- **Shared memory** (`Core/Memory/SharedMemory.c`): window buffers and Linux
  memfds.

## Graphics, sound, terminals

- `Core/DRM/DRM_Kms.c` provides `/dev/dri/card0` and `renderD128` to Linux
  programs. `DRM_Client.c` serves native ones. Driver-specific commands go to
  the display module's `gpu_drm_ioctl`.
- `Core/Sound/ALSA.c` provides `/dev/snd`. It needs an audio driver with the
  `stream_*` functions.
- `Core/TTY/Pty.c` provides pseudo-terminals.

## Time

The wall clock starts from the firmware's time in `BOOT_INFO` and moves to an
RTC module's time if one loads. The kernel log line
`[clock] wall clock from ...` says which was used.

## Configuration

`Include/Kernel/Config.h`. Override a value with
`EXTRA_KERNEL_CFLAGS=-DNAME=value`.

| Macro | Default |
|---|---|
| `OS_CONFIG_PROCESS_MAX_COUNT` | 1024 |
| `OS_CONFIG_FILE_MAX_FD` | 8192 |
| `OS_CONFIG_FILE_MAX_DIR_HANDLE` | 192 |
| `OS_CONFIG_SMP_MAX_CPUS`, `OS_CONFIG_SMP_ENABLED` | 16, 1 |
| `OS_CONFIG_DRIVER_MODULE_MAX_COUNT` | 64 |
| `OS_CONFIG_KPTI`, `OS_CONFIG_KPTI_PCID` | 1 (automatic), 0 |
| `KERNEL_COW_FORK` | 1 |
| `OS_CONFIG_BOOT_FADE`, `OS_CONFIG_BOOT_FADE_MS` | 1, 420 |
| `OS_CONFIG_LOG_FILE_MAX_BYTES` | 512 KiB, then `Kernel.log.old` |
| `OS_CONFIG_LINUX_I386_WINDOW_BASE`, `_SIZE` | 0x08000000, 256 MiB |
| `OS_CONFIG_ARM64_USER_HIGH_WINDOW_MB`, `_4G_WINDOW_MB` | 1024, 256 |
| `OS_CONFIG_ARM64_USER_WINDOW_MIN_RAM_MB` | 6144 |
| `OS_CONFIG_NET_IPV4_ADDR`, `_MASK`, `_GATEWAY` | 10.0.2.15, /24, 10.0.2.2 (until DHCP answers) |
| `OS_CONFIG_TRANSLATOR_DIR` | `/Userland/Translator` |

## Debugging

| Source | Contents |
|---|---|
| Serial port | Kernel log, `[app]` launch lines, panics |
| `/Kernel.log`, `/Kernel.log.old` | The same, on the boot disk |
| `/dev/kmsg`, `/dev/applog` | Kernel log and launch log, for programs |
| `/proc/memdebug`, `/proc/taskdebug` | Reading them prints a memory or task report on the serial port |
| `Core/Debug/FlightRec.c` | Record of recent events; off unless built with `-DFLIGHT_REC=1` |
