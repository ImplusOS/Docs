# Compatibility Layers

ImplusOS runs unmodified Linux programs. Three parts make that work:

1. the kernel implements Linux system calls (`Kernel/Source/Compat/`)
2. a user-mode translator runs programs built for the other CPU
   (`Userland/Application/Translator/`)
3. the image carries a Debian userland (`Vendor/LinuxRuntime/`)

## What runs where

| Program | On x86_64 | On arm64 |
|---|---|---|
| Linux x86_64 | Directly | Translator (JIT) |
| Linux AArch64 | Translator | Directly |
| Linux i386 | Directly | No |
| Windows x86_64 and 32-bit x86 | Wine | Wine under the translator |

## How a program gets its ABI

The ELF loader (`Core/ELF/ELF_Loader.c`) looks at the program and sets the
process's `abi_mode`: `IMPLUS`, `LINUX`, `LINUX_I386` or `LINUX_ARM64`.
`Compat/CompatRegistry.c` holds one layer for each foreign ABI, and system calls
go to the layer of the calling process. A layer is a `compat_layer_t`
(`CompatTypes.h`).

If the program is a 64-bit ELF for the other CPU, `process_foreign_translator()`
loads `/Userland/Translator/x86_64.ELF` or `aarch64.ELF` in its place and gives
it the program to run.

## The Linux layer

| File in `Compat/Linux/` | Contents |
|---|---|
| `Syscall_LinuxCompat.c` | The shared implementation, in x86_64 numbers and structures. Built for both CPUs |
| `x86_64/Syscall_Linux_x86_64.c` | What only x86_64 needs: the entry from `syscall`, register frame access, thread creation, `arch_prctl` |
| `arm64/Syscall_Linux_arm64.c` | Converts AArch64 calls and structures; register frame access on arm64 |
| `i386/Syscall_Linux_i386.c` | Converts `int 0x80` calls and 32-bit structures |
| `Linux_FdTable.c` | Per-process descriptor numbers |
| `Linux_Uring*.c` | io_uring: the ring, its requests, the operations, and what is registered |
| `Linux_NetIf.c` | Interface queries and netlink |
| `SysvShm.c` | System V shared memory |

Each directory holds one front end. It fills in a `linux_call_t`, calls
`linux_syscall_core()`, and writes the result to the register frame unless the
core asked for a restart. The core touches the frame only through the
`linux_frame_*` functions in `Linux_CompatCore.h`, which the x86_64 directory
implements for x86_64 kernels (i386 included) and the arm64 directory for arm64.

A memfd may be open several times. `dup()` shares the position; opening
`/proc/self/fd/<n>` or `/proc/self/exe` gives a new one (`kernel_memfd_t` is the open
file, `memfd_content_t` the memory).

A path like `/proc/self/fd/<n>` stands for the open file itself in `stat`,
`chmod`, `chown`, `utimensat`, `truncate`, `access`, `statfs`, `linkat` and
`inotify_add_watch`, also for a file that has been deleted. `lstat` shows the
link. Servers use this to work on a file they hold open with `O_PATH`.

Container programs work: `crun` has been run on x86_64 with its own PID, network,
IPC, UTS, cgroup and mount namespaces and limits for memory, CPU and processes.
`crun` for arm64 as its authors build it does not start, because arm64 runs only
position-independent programs. The network of a container is a loopback.

`uname` reports release `6.1.0-implus`.

- Extended attributes are not stored. Reading one returns `ENODATA` and setting
  one `EOPNOTSUPP`, which programs treat as "not supported here".
- Inode numbers are made unique per mount before a program sees them
  (`linux_public_ino`).
- `/dev/ptmx`: `TIOCGPTPEER` returns a number from the caller's own table.

### io_uring

The feature set is that of Linux 6.1: operations up to `SENDMSG_ZC`.

- **Rings** are shared memory that the program maps through the ring's
  descriptor.
- **Submitting.** `io_uring_enter()` runs each request at once. A request that
  would block goes on the ring's `waiting` list. One worker thread per ring
  ("iou-wrk") polls that list, runs requests marked `ASYNC`, and serves the
  timers. It starts when it is first needed and ends after two idle seconds.
  With `SQPOLL` it also takes the submissions and stays.
- **Lists.** Only the worker takes requests off `waiting` and the timer list. A
  cancel marks the request and wakes the worker.
- **Delayed requests** outlive the call that made them. Addresses, message
  headers and vectors are copied first (`uring_stabilize()`), as on Linux; the
  data buffers are not.
- **`DRAIN` inside a chain** makes the first request of the chain wait, and the
  next chain too.
- **Provided buffers.** A buffer is picked before the attempt, and goes back when
  there was nothing to read. Asking first whether the file is ready would wait
  for ever on a device that cannot be polled.

Different from Linux:

| What | Here |
|---|---|
| Another process uses the ring (after `fork`) | `EPERM`; with `SQPOLL` it may still wake and wait |
| `SQPOLL` idle time | Sleeps after a short spin and sets `NEED_WAKEUP`; `sq_thread_idle` is not used |
| `DEFER_TASKRUN` | Completions may appear before the program asks for them |
| Poll requests | Report the state the worker sees; data that arrives and is read before it looks gives no completion. The list is scanned, so thousands of waiting polls are slow |
| `IOPOLL` | The ring is made; reads and writes answer `EOPNOTSUPP`, as on a filesystem without polled I/O |
| Zero-copy sends | The data is copied; the notification says so when asked |
| Two rings that hold each other through sent descriptors | Not freed until the processes end |
| `SPLICE`, `TEE`, `URING_CMD`, `NO_MMAP`, resource tags, `REGISTER_RING_FDS`, personalities | Refused with an error |
| i386 programs and x86_64 programs under the translator | `ENOSYS` |

### Adding or fixing a Linux system call

1. Implement it once in `Syscall_LinuxCompat.c`.
2. Map it in the arm64 and i386 files. Structures that differ between CPUs
   (`stat`, `epoll_event`, signal frames) are converted there.
3. Keep Linux's exact semantics, including errno values and partial results.
   Programs test them. Return an error for a flag you do not support; ignoring
   it causes failures that are much harder to trace.
4. Remember that a blocking call is run again from the start
   ([Kernel Architecture](Kernel_Architecture.md#blocking)).
   Record what has been done before parking, and return a partial count instead
   of an error once some data has moved.
5. Fix the cause in the kernel. Do not add a case for one program.

The translator passes most guest system calls through to this layer, so a fix
reaches translated programs as well.

## The translator

One program with two guests (`Source/guest/x86_64/`, `Source/guest/aarch64/`).
It runs in user mode as an ordinary Linux process.

| Guest | Method |
|---|---|
| x86_64 on arm64 | JIT to AArch64 code, interpreter for the rest |
| AArch64 on x86_64 | Decoded blocks, interpreted |

- **Guest CPU level.** x86_64 programs see a CPU with SSE3 and SSSE3, plus
  AES-NI and PCLMULQDQ if the host has the instructions. SSE4.1, SSE4.2 and AVX
  are absent. A program that uses them without checking CPUID stops with an
  illegal instruction.
- **Memory order.** x86 orders memory accesses more strictly than ARM, so the
  JIT uses acquire and release instructions once a program has several threads.
- **32-bit code** is supported for Wine's WoW64 mode, not for i386 ELF files.

### Diagnostics

Set these in the program's environment:

| Variable | Effect |
|---|---|
| `XL_NOJIT=1` | Interpreter only. If this cures a fault, suspect the JIT |
| `XL_NOJIT32=1` | No JIT for 32-bit code |
| `XL_NOBLOCKS=1` | No decoded-block cache |
| `XL_NOSSSE3=1` | Hides SSSE3 and AES |
| `XL_STRACE=1` | Logs system calls |
| `XL_FAULT_LOG=1` | Logs guest faults |

## The Linux runtime

`Vendor/LinuxRuntime/` turns Debian packages into the `/usr`, `/lib64` and `/etc`
files on the image: glibc, X.Org, GTK 3, Mesa, ALSA, Wine, fonts, certificates
and the names of network services (`/etc/services`, `/etc/protocols`).

| File | Purpose |
|---|---|
| `packages.seed.txt` | Packages wanted |
| `packages.lock` | Exact versions and hashes, from a dated Debian snapshot |
| `packages.wine32.lock`, `packages.certs.lock`, `packages.mozc.lock`, `packages.locale.lock`, `packages.storage.lock` | The same for packages `resolve.sh` does not look for. These are written by hand |
| `resolve.sh` | Recomputes the lock from the seeds and the programs in the tree |
| `fetch.sh` | Downloads and checks the packages |
| `stage*.sh` | Unpack them into the staging directory |

The stage is x86_64. arm64 images carry the same files and run them under the
translator. `LINUX_RUNTIME_TRANSLATED=0` leaves them out.

Package files are shipped unchanged. Settings that differ on ImplusOS belong in
environment profiles, `Userland/RootFS/etc` or our own desktop entries.

## Graphics and sound

- **X11**: each X program started from the desktop gets its own Xorg server,
  whose screen is shown in a window (`Userland/API/Source/XSession.c`).
- **Wayland**: `com.ImplusOS.waylandcompositor` serves Wayland programs. Its
  coordinates are the clients' units; `to_panel()` and `from_panel()` convert to
  pixels. Clients draw at the next whole scale, and the compositor scales the
  picture down for the steps between.
- **3D**: Mesa uses `/dev/dri` with virgl when QEMU provides it, and llvmpipe
  otherwise.
- **Sound**: ALSA programs use `/dev/snd`.
