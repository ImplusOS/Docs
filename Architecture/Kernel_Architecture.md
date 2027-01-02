# Kernel Architecture

One ELF64 image (`Kernel.elf`) with loadable driver modules. All paths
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
- **Priority**: a nice value from -20 to 19 scales a thread's time slice. A
  thread runs only on the CPUs in its affinity mask.
- **Identity**: user and group IDs, supplementary groups and umask are per
  process and are inherited.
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

Waiters use `Core/Syscall/Poll_Wait.c` (poll, epoll, `wait4()` and per-pipe channels),
`Syscall_Futex.c` or `Core/Sync/WaitQueue.c`. Read the wait generation
*before* checking the condition, or a wake-up between the two is lost.

Code that cannot be run again, such as a FUSE request, a fanotify question or a volume being
formatted, may sleep in place with `process_park_current()` and take a
`Core/Sync/SleepLock.c` lock. It must not hold a spinlock, and user memory must
never be touched while `g_process_table_lock` is held.

`linux_direct_call()` runs a Linux call from inside the kernel for a caller that
cannot be restarted. It sets the thread's "never blocks" mark, so a call that
would park answers `EAGAIN` instead.

### Kernel worker threads

`process_start_worker()` starts a thread of the current process that never runs
user code. It has the process's address space and descriptor table, so
`copy_to_user()` works in it. It takes no signals, does not keep the process
alive (`is_worker`), and ends when its function returns. It sleeps only in
place, with `process_park_current()`. io_uring is its only user today.

### Threads that have ended

A slot is free again as soon as its thread has ended. Nobody waits for a Linux
thread: the C library learns of its end from `CLONE_CHILD_CLEARTID`. A thread
must therefore be made with `thread_detached` set. If it is not, its slot stays
taken until the whole process ends, and a program that starts about a thousand
threads one after another gets no more.

### Signals

A signal is pending for one thread or for the process. Standard signals are
pending once; real-time signals queue with their data. `SIGSTOP` and the terminal
stop signals stop every thread of the process, `SIGCONT` resumes them, and the
parent sees both through `wait4()`.

**Descriptors for processes.** A pid is used again after a while, so a program
that keeps one can hit the wrong process. `Core/Process/ProcessHandle.c` gives a
process or thread a handle with its own serial number. The slot in the process
table holds one reference, and `reset_process_slot()` notes the exit status in
the handle and lets go of the slot. From then on the handle answers `ESRCH`, also
when the pid is in use again.

| State | `poll()` | Signals |
|---|---|---|
| Running | Nothing | Delivered |
| Ended, not collected | Readable | Accepted without effect |
| Collected | Readable and hung up | `ESRCH` |

`Compat/Linux/Linux_ProcessHandle.c` has the system calls: `pidfd_open()`,
`pidfd_send_signal()`, `pidfd_getfd()` and the `ioctl()` calls. `CLONE_PIDFD`,
`waitid(P_PIDFD)`, `setns()`, `SO_PEERPIDFD`, `SO_PASSPIDFD` and fanotify use the
same handles.

A process counts as ended when its teardown is complete, but its last thread
may still be on a processor for a moment. `process_wait_child()` then reports
`settling`, and the caller waits 1 ms, even with `WNOHANG`. Without that, a
parent woken by `SIGCHLD` or by the descriptor would find no child.

`execve()` keeps the signal mask, the signals that are ignored and the ones that
are pending. Caught signals go back to their default. `/proc/<pid>/status` shows the sets.

A signal that is ignored, or whose default is to do nothing, does not disturb a
blocked call. Otherwise the call ends with `EINTR`, or is run again if the
handler was installed with `SA_RESTART` and the call allows it.

A signal wakes a thread that sleeps. One that arrives after a call has looked for
signals but before the thread is asleep finds nothing to wake. So
`process_schedule_on_syscall()` looks once more, with the process table locked,
when a sleeping thread is about to leave the processor. Threads that sleep in
place with `process_park_current()` look for signals themselves.

### Tracing (`ptrace`)

`strace` and `gdb` work, for programs of the same CPU. The parts:

| File | Contents |
|---|---|
| `Core/Process/ProcessTrace.c` | Who traces whom, when a thread stops, and what the tracer is told |
| `Compat/Linux/Linux_Ptrace.c` | The Linux requests, `process_vm_readv()`, and the hooks around a system call |
| `Compat/Linux/Linux_Registers.c` | Register layouts, also used for core dumps |
| `Core/Process/ProcessMemory.c` | Reading and writing another address space |

- **Where a thread stops.** Always on the way back to user mode, inside signal
  delivery. A blocked system call holds no kernel state, so a stopped thread is
  only its saved registers. An event (system-call entry, `fork`, `exec`, exit) sets
  a `due` bit, and the bit becomes a stop at the next delivery.
- **System-call entry.** The call is rewound and the thread stops. When it goes on,
  the call starts from the registers as the tracer left them.
- **Faults.** For a traced thread the exception handler queues the signal and
  switches away at once, so the tracer sees the registers of the fault.
- **Single step.** x86_64 sets the trap flag in the saved flags. arm64 sets `SPSR.SS`
  and turns on `MDSCR_EL1.SS` only while that thread is on the processor.
- **Permission.** `process_may_inspect()`: the same user, or `CAP_SYS_PTRACE`. After
  `prctl(PR_SET_DUMPABLE, 0)` only the capability helps.
- **Writing.** A debugger may write to read-only code. The page is copied first, so
  a breakpoint never reaches the file or another process.

`/proc/<pid>/mem`, `auxv`, `status` (`TracerPid`, `t (tracing stop)`) and
`personality(ADDR_NO_RANDOMIZE)` exist for the same reason. Reads of `mem` go
around the read-ahead of files: they must be fresh, and the page after the wanted
one may not exist.

Hardware breakpoints and watchpoints are refused. On x86_64 a user who sets a debug
register can make `mov ss` followed by `syscall` raise a debug exception on the
first kernel instruction, where the stack and page tables are still the user's
(CVE-2018-8897). In `gdb`, use `set can-use-hw-watchpoints 0`; on arm64 it does so
by itself. i386 programs cannot be traced.

### Measuring (`perf_event_open`)

`Core/Perf/` counts and samples; `Compat/Linux/Linux_Perf.c` is the Linux call.
`PerfEvents.c` keeps the events and the hooks, `PerfRecords.c` writes records
into the ring that a program maps. The real `perf` tool works with it: `stat`,
`record` (also `-g`, `--call-graph dwarf` and `-a`), `report`, `script`.

- Only software events exist: the two clocks, page faults, switches,
  migrations, `dummy` and `bpf-output`. The processor's own counters are not
  offered (`ENOENT`), and `perf` then uses the clock by itself.
- An event hangs on a task slot or on a CPU. A thread or child inherits it when
  the program asked for that. The numbers of an ended child are added to the
  event it came from.
- The hooks in the scheduler, the fault handlers, `fork`, `exec` and `mmap`
  return at once while no event exists (`g_perf_watchers`).
- Samples come from the 250 Hz tick, so that is also the highest rate. A sample
  says how much time passed since the one before, so sums are right although
  single periods are longer than asked for.
- One lock protects everything. It is taken inside the process table lock,
  never the other way round. Memory is freed later, outside of it.
- A sample reads the user's stack while locks are held. `user_space_peek()`
  makes the fault handlers give up at once instead of loading the page.
- Waiting programs are woken by the next tick, not from inside the scheduler.
- Rules for rights are those of Linux with `perf_event_paranoid` 2: a normal
  user may watch only the user side of the own programs.

### Programs in the kernel (`bpf`)

`Core/Ebpf/` holds maps, programs and their helpers; `Compat/Linux/Linux_Bpf*.c`
is the Linux call. libbpf and `bpftool` work with it, and so do objects that
`clang -target bpf` made, with global variables, pinned maps and BTF.

**There is no verifier that follows values.** Linux proves at load time that a
program cannot touch wrong memory. That proof is thousands of lines, and an
error in it opens the kernel. Here a program never holds a real pointer:

- `EbpfProgram.c` checks codes, registers, jumps and helper numbers at load
  time. The messages use the words of Linux, because libbpf looks for some.
- What a program sees as a pointer is a number that `ebpf_look()` in `EbpfRun.c`
  translates at **every** access: stack, context, packet, map entry, ring
  buffer record. Everything else ends the program. A program that Linux
  refuses to load can therefore load here and stop at the wrong access; the
  serial log says so, and the result counts as 0 ("refuse").
- A run ends after 1,000,000 instructions, inside a timer interrupt after
  50,000. The same limit bounds loops and callbacks.

The price is speed: there is no compiler, only the interpreter.

| Program type | Where it runs |
|---|---|
| Socket filter | `SO_ATTACH_BPF` on raw and packet sockets, `BPF_PROG_TEST_RUN` |
| Perf event | When a sample is due (`PERF_EVENT_IOC_SET_BPF`, links); 0 drops the sample |
| cgroup device | Before a Linux program opens a device file |
| cgroup socket, address | `socket`, after `bind`; before `bind`, `connect` and `sendto` |

Maps: hash, array, their per-CPU and LRU forms, prefix tree, queue, stack,
program array, perf event array, stack traces, ring buffer. Values are
allocated when the map is made, so an entry never moves while a program holds
it. Loading programs needs `CAP_BPF` or `CAP_SYS_ADMIN` outside a user
namespace, as `unprivileged_bpf_disabled` says.

Objects are counted twice: every holder, and holders in user space
(`user_refs`). When the last of these goes, a program array lets go of its
programs; otherwise a program that calls itself through the array would never
be freed. A perf program runs under the perf lock with interrupts off, so
`ebpf_object_drop_later()` leaves freeing to the next `bpf` call, and
`perf_event_write_raw()` is told that the lock is held.

`/sys/fs/bpf` (`Core/VFS/BpfFS.c`) keeps pinned objects until restart.
Attachments of a cgroup go away with the cgroup.

Missing: kernel and user probes, trace points, XDP and traffic control, cgroup
packet programs, maps in maps, `bpf_iter`, CO-RE against the kernel (there is
no `/sys/kernel/btf/vmlinux`). Loading or attaching one of these fails; it is
not accepted silently.

### Core dumps

`Compat/Linux/Linux_CoreDump.c` writes `/var/crash/core.<name>.<pid>` when a signal
such as `SIGSEGV` or `SIGABRT` ends a 64-bit Linux program. The default limit is 0,
so nothing is written until `ulimit -c unlimited`.

- The file is written by the worker that tears the process down, outside every
  spinlock. The threads are off the processors and their slots are kept until then.
- It holds the registers of all threads and every page of private memory. Pages that
  still equal their file are left out, except those that begin an ELF file.
- It is made in `/var/crash/partial`, which only root can enter, gets mode 0600 and
  its owner there, and is then renamed. Nobody else can open it, even while it is
  being written. If the filesystem of `/var` cannot store owners (FAT32),
  `/var/crash` is kept in RAM and is lost at shutdown.
- A dump that would exceed the limit is deleted, not cut.

### Starting a program

- `exec` follows symbolic links for the program and for the interpreter of a
  `#!` line, and stays inside a `chroot`.
- A file that is neither an ELF file nor a script returns `ENOEXEC` before the
  old program is thrown away, so a shell can still read it as a script.
- Setuid and setgid bits are ignored.

`execveat()` starts a program from a descriptor. A program in a memfd has no path,
so `Core/VFS/MemfdFS.c` gives it one, `/.memfd/<number>`, and keeps the memory as
long as a process runs it. Only that process and root may open the path. The same
is done with a copy when a file was opened through a read-only mount that is gone
since: `/proc/self/exe` would otherwise lead to the writable original, and a
container could change the program that started it.

### Limits

`setrlimit()` values are stored and inherited. Only `RLIMIT_NOFILE` and `RLIMIT_CORE`
are enforced.

### Namespaces

`Core/Process/Namespace.c` keeps one `namespace_set_t` per process. A child
inherits it. `clone()`, `unshare()` and `setns()` change it.

| Namespace | What is separate |
|---|---|
| UTS | Host and domain name |
| IPC | System V shared memory: keys and ids. The segments go when the last process does |
| Network | A loopback of its own and nothing else, see `Network_Stack.md` |
| PID | Process numbers. `unshare()` moves only the children, as on Linux. Processes outside are neither listed in `/proc` nor reachable by number |
| Mount | The mount table, see `VFS_and_FileSystems.md` |
| Cgroup | The control group the process was in becomes `/` in `/proc/<pid>/cgroup` and for a new `cgroup2` mount |
| User | The process may call itself uid 0. Its real uid still decides about files. `uid_map` and `gid_map` take one line and change what the process sees |

Only root, or a process in its own user namespace that has `CAP_SYS_ADMIN`,
may make the others. The links in
`/proc/<pid>/ns/` give the numbers, and `setns()` takes an open one of them.

### Control groups

A control group (cgroup, version 2) is a set of processes with common limits.
Groups form a tree, seen as folders in `/sys/fs/cgroup`. A child process starts
in the group of its parent.

| File | Contents |
|---|---|
| `Core/Process/Cgroup.c` | The tree, who is in which group, number of processes, freezing, ending a whole group, CPU masks |
| `CgroupCpu.c` | CPU quota and weights |
| `CgroupMemory.c` | Whose memory it is, and what happens at a limit |
| `Core/VFS/CgroupFS.c`, `CgroupFiles.c` | The folders, and the table of control files with one function to show and one to store |

There can be 256 groups. The controllers are `cpuset`, `cpu`, `memory` and `pids`.

- **Membership** is `process_t.cgroup`. It is set in the four places that create
  a process or thread, with the process table lock held. `clone3()` with
  `CLONE_INTO_CGROUP` and `fork` ask `cgroup_admits_locked()` first, which is
  where `pids.max` counts.
- **Quota** (`cpu.max`). The time a thread ran is taken from its group and all
  groups above at each tick. A group with nothing left gets no CPU until its
  period ends. What it ran too long is taken from the next period, so the
  average is right although one run is measured in ticks of 4 ms.
- **Weights** (`cpu.weight`). Only when groups with different weights exist does
  the scheduler leave round robin: it takes the group that ran least for its
  weight. Within a group the threads take turns; without that the first in the
  table would always win.
- **Freezing** sets one more stop bit, `PROCESS_STOPPED_FREEZE`, next to those of
  signals and `ptrace`. `cgroup.events` says `frozen 1` when every thread has left
  its CPU. A frozen process that a debugger interrupts runs until its trace stop
  and is then frozen again.
- **Events.** Files such as `cgroup.events` wake `poll()` (`POLLPRI`) and inotify.
  `cgroup_refresh()` compares the state every few milliseconds. A group that fills
  and empties between two looks is still reported, because membership raises
  `event_seq` itself.
- **Moving a process** needs the right to write `cgroup.procs` in the target and in
  the nearest group above both. The rights are those of the process that opened
  the file, not of the one that writes.

For memory see [Memory and Hardening](Memory_and_Hardening.md).

Not supported: threaded groups (`cgroup.type` stays `domain`), the `io` controller,
pressure files, and version 1. All time is reported as user time.

### Capabilities

`Core/Process/Capability.c` follows the Linux rules for `setuid()`, `exec()`,
a new user namespace, the bounding set and the ambient set. They decide about:

- mounts, new namespaces and the host name (`CAP_SYS_ADMIN`);
- changing ids (`CAP_SETUID`, `CAP_SETGID`).

A process has a real, an effective, a saved and a file id for the user and the
group. `uid` and `gid` in `process_t` are the effective ones; `setfsuid()` and
`setfsgid()` change only `fsuid` and `fsgid`, which decide about files and follow
every change of the effective id. Servers like Samba check after each step that
the real id did not move. `access()` uses the file id, not the real id.

Everything else asks for the uid outside of user namespaces with `process_may_administer()` or
`process_access_uid()`. Never use `process_get_credentials()` for a decision:
in a user namespace a program chooses that uid itself.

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
| 262–295 | Wi-Fi, kernel log, shared-memory descriptors, spawn with environment, disk and GPU usage, file information and owner, network configuration, sound volume, spawn with standard descriptors, uid of an AF_UNIX peer, volumes, firewall, sleep, display power |
| 296–299 | Desktops: show one, the one shown, uid of a process, unmap the framebuffer |
| 300 | Serve a folder through an open `/dev/fuse` (`folder_serve()`) |
| 301 | Wait until something a `poll` could see has changed, at most 1 second |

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

`eventfd`, `timerfd`, `signalfd`, `inotify`, `fanotify` and `epoll` descriptors are files of
Linux programs too, and reads on them block. A read of 0 bytes from an
`inotify` descriptor also waits, and then answers `EINVAL`; programs in Go use
that to wait.

`syscall_file_kind()` names the kind of a descriptor that is not a plain file,
and gives a number for the object behind it. `fstat()` and `/proc/<pid>/fd` both
use it, so a pipe has the same number in both.

`epoll` refuses plain files and folders with `EPERM`, as they never become ready.
`poll()` accepts them.

An `epoll` entry belongs to a pair: the open file and the number it was added
under. A `dup()` of a descriptor is therefore a second entry. Both go when the
last descriptor for the file closes, as on Linux.

A Linux program never sees these numbers. `Compat/Linux/Linux_FdTable.c` gives
each one its own table starting at 0. When a Linux program passes a file to a
native one, the file is duplicated into the native range.

The kernel can keep a file open that no program number names:
`lxfd_hold()` adds a hold to a number and `lxfd_release_held()` drops it. The
file closes when the last number and the last hold are gone. io_uring holds the
files of waiting requests and its registered files this way.

The last close of a file runs under the file table's spinlock. A close hook must
not close other files there. io_uring only marks its ring as abandoned, and
`linux_uring_reap()` frees it after the lock is released.

An ordinary file is always ready in `poll`, for writing too, even when it was
opened read-only.

Native programs share one set of numbers, so `file_dup2()` cannot give a child
its own descriptor 0. To talk to a Linux program through pipes, start it with
`process_spawn_with_stdio()`, which fills entries 0 to 2 of the child's table.

### Pipes

`kernel_pipe_t` in `Core/Syscall/Syscall_File.c` serves `pipe()` and named pipes
(`mkfifo()`). A pipe holds 64 KiB; `F_SETPIPE_SZ` sets it from 4 KiB to 1 MiB. A
write of up to 4096 bytes is never mixed with another one.

A named pipe is a node in a filesystem that has no data of its own. The kernel
finds the pipe that belongs to an open node by its path, so all programs that
open the name share one pipe. It goes when the last one closes it.

`open()` of a named pipe waits until the other side is there. The call is run
again from the start after each wake-up, so what the thread has done so far is in
`g_pipe_openings`: its end is already counted, which is what lets the other side
go on. Any other system call of that thread first drops the entry
(`syscall_file_abandon_opening()`), which covers a signal that ended the wait. A
reader sees the end of the file only after a writer has been there.

Opening `/proc/self/fd/N`, `/dev/fd/N` or `/dev/stdin` of a pipe gives the end
that the flags ask for.

## IPC

- **Messages** (`IPC/IPC.c`): a queue of 128 messages of up to 256 bytes per
  process. The window manager protocol uses it.
- **AF_UNIX sockets** (`IPC/UnixSocket.c`): streams, datagrams and descriptor
  passing. The Linux netlink socket is built on the same table. `accept()` and
  `getpeername()` give the peer's address, with an empty path if it has none: Go
  treats an address of length 0 as an error and closes the listener.
  `MSG_PEEK` leaves the data in place, and with `MSG_TRUNC` the answer is the
  whole length of the message; `ip` measures netlink messages that way.
  Datagram and sequenced-packet sockets keep message boundaries: `write`,
  `writev` and `sendmsg` each send one message however many parts they gather,
  and one read takes one message. A message larger than the 32 KiB buffer gives
  `EMSGSIZE`. See "Local sockets" below.
- **Shared memory** (`Core/Memory/SharedMemory.c`): window buffers and Linux
  memfds.

### Desktops

`Core/Syscall/Syscall_Desktop.c` keeps one window manager for each uid and knows
which of them is shown. Only root chooses it, with `desktop_show()`.

| Who | May |
|---|---|
| The shown window manager | Read the keyboard and the mouse |
| Programs of the same uid as the shown window manager | Draw, map the framebuffer, own the scanout |
| Root | All of it; reads input only while no desktop is shown |
| Everybody else | None of it |

- `desktop_show()` answers with the pid of a process of another user that still
  maps the framebuffer. No desktop is shown until that process is gone or has
  unmapped it.
- Asking for the window manager gives the one of the caller's uid.
- Messages (`IPC/IPC.c`) go to processes of the same uid and to root. Root may
  send to everybody.

### Local sockets

A datagram socket needs no connection. `sendto()` names the receiver, each
message carries the sender's name, and `connect()` only sets a default receiver
that may be changed or removed. A receiver that is connected to another socket
refuses the message with `EPERM`. There is no end of file: a datagram socket whose
peer has gone just receives nothing more.

**Names.**

- For Linux programs `bind()` makes a socket node in the filesystem, and
  `connect()` and `sendto()` need write permission on it. The name is taken until
  the node is removed, so a second `bind()` gives `EADDRINUSE`. A rename moves the
  name with the node. A filesystem that cannot hold such a node, like FAT32,
  gets only the name inside the kernel.
- A node without a socket behind it answers `ECONNREFUSED`, a missing one
  `ENOENT`.
- Abstract names may contain any byte, also zero. The kernel table holds text, so
  `linux_encode_abstract()` stores such bytes with an escape character.
- Native programs keep the older rule: binding a name again replaces the socket.

**When a socket is writable.** `POLLOUT` is reported when a quarter of the buffer
is free, for messages half of it and a free message slot. With any free byte
counting as room, a sender with a larger message would wake, fail and poll again
without rest.

A message whose descriptors do not fit in the receiver's control buffer sets
`MSG_CTRUNC`, and the descriptors are closed.

## Graphics, sound, terminals

- `Core/DRM/DRM_Kms.c` provides `/dev/dri/card0` and `renderD128` to Linux
  programs. `DRM_Client.c` serves native ones. Driver-specific commands go to
  the display module's `gpu_drm_ioctl`.
- `Core/Sound/ALSA.c` provides `/dev/snd`. It needs an audio driver with the
  `stream_*` functions. It also holds the master volume, which applies to every
  program: the taskbar sets it with `SYSCALL_AUDIO_SET_VOLUME`, and Linux
  programs see it as the ALSA controls "Master Playback Volume" and "Switch".
- `Core/TTY/Pty.c` provides 32 pseudo-terminals. A terminal belongs to one
  session, as on Linux: only the leader of a session without a terminal can take
  a free one, `/dev/tty` is the terminal of the caller's session, and
  `TIOCGPGRP` on any other terminal answers `ENOTTY`. Without this rule a shell
  in a new session finds the terminal of its parent and stops itself with
  `SIGTTIN`.
- `Ctrl+C`, a new window size and a hangup go to every process in the foreground
  group. The group stays in front when its first process ends.

## Time

The wall clock starts from the firmware's time in `BOOT_INFO` and moves to an
RTC module's time if one loads. The kernel log line
`[clock] wall clock from ...` says which was used.

`Core/Process/ProcessTimers.c` has `setitimer`, `alarm` and `timer_create`. The
CPU-time clocks of a thread and a process count the time they really ran.

## Power

`Core/Power/PowerManager.c` is a kernel worker thread. It runs the work of the
[ACPI module](Driver_Module_Guide.md#power-acpi), keeps the last state of
batteries, temperatures and lid, and puts the computer to sleep.

- **Sleep** is suspend-to-idle: filesystems are written, every other thread is
  held (`PROCESS_STOPPED_SLEEP`), the display is switched off and the CPUs idle.
  Firmware sleep states (S3) are not used, so devices keep their state and it
  works the same on both CPUs. A key, the mouse, a button, the lid or the alarm
  in `/sys/class/rtc/rtc0/wakealarm` ends it.
- **The monotonic clock goes on during sleep.** Linux stops it. A program that
  waits for a time sees the time as passed when the computer wakes.
- **Events reach the desktop as keys** (`KEY_POWER`, `KEY_SLEEP`, `KEY_WAKEUP`,
  `KEY_LID_CLOSED`, `KEY_LID_OPENED`). The kernel decides nothing about them:
  what a button does is a setting of the user.
- **Heat is the exception.** Two readings in a row at the critical temperature
  turn the computer off, whatever the programs do.
- **Turning off** from the desktop sends `SIGTERM` to Linux programs and waits up
  to three seconds. Then the programs that serve a FUSE filesystem get theirs and
  up to 20 seconds, because they may still have to write to a disk. Linux's `reboot()` does not, because its caller has already
  done so. The firmware's method is tried first, then the kernel's own.
- There is no control of CPU frequency.

| File | Contents |
|---|---|
| `/sys/power/state`, `mem_sleep` | Write `mem` or `freeze` to sleep; returns after waking |
| `/sys/class/power_supply/*` | Batteries and mains, names and units as in Linux |
| `/sys/class/thermal/*` | Temperatures and trip points |
| `/sys/class/rtc/rtc0/wakealarm` | Alarm in seconds, `+N` from now |

Only uid 0 may write to them (`Core/VFS/SysPower.c`).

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
| `OS_CONFIG_VERBOSE_LOG`, `OS_CONFIG_LOG_ON_SCREEN` | 1, 1 (see [Detailed log](#detailed-log)) |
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
| `/Crash.log`, `/Crash.log.old` | Report of a kernel panic, see [Memory and Hardening](Memory_and_Hardening.md) |
| `/var/crash/core.*` | Core dumps of programs, see [Core dumps](#core-dumps) |
| `/dev/kmsg`, `/dev/applog` | Kernel log and launch log, for programs |
| `/proc/memdebug`, `/proc/taskdebug` | Reading them prints a memory or task report on the serial port |
| `Core/Debug/FlightRec.c` | Record of recent events; off unless built with `-DFLIGHT_REC=1` |

### Detailed log

`klog(tag, format, ...)` in `Debug/Log/KernelLog.h` writes one line with the time
since the start, for example:

```
[    0.726238] nvme: namespace 1: 131072 blocks of 512 bytes
```

Drivers reach it through `driver_log()`
([Driver Module Guide](Driver_Module_Guide.md#kernel-functions-a-module-can-use)).
`Debug/Log/BootReport.c` writes what the firmware, memory, processors and screens
look like.

- The time is 0 until the `timer` phase has finished.
- The lines go to the serial port, `/dev/kmsg`, `/Kernel.log` and, until the first
  program starts, the screen.
- `Debug/Printf/Printf.c` draws the screen. It starts after the `heap` phase, or in
  `display_init` if the firmware gave no framebuffer, and first shows what was
  logged before. When the screen is full the lower half moves up.
- `OS_CONFIG_LOG_ON_SCREEN=0` shows the logo, the spinner and the fade instead, and
  no text.
- `klog()` does not write to the file itself: a disk driver may call it while it
  holds the lock that writing needs. `serial_flush_log_file()` does that after each
  boot phase and after each check for new devices.
- A boot writes about 14 KiB. A real serial port at 115200 baud needs a little over
  a second for that. `-DOS_CONFIG_VERBOSE_LOG=0` in `EXTRA_KERNEL_CFLAGS` turns the
  lines off.
