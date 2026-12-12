# Userland Specification — ImplusOS

*Last reviewed: 2026-08-29.*

## 1. Overview

The ImplusOS userland runs in Ring 3 (x86_64) / EL0 (arm64) with a separate
address space per process. All kernel services are accessed via architecture-specific
trap instructions (x86_64: `SYSCALL`; arm64: `SVC`). The init process
(`Userland.ELF`) spawns system and user applications.

## 2. Init Process (`Userland/Source/Userland.c`)

The init process is the first user-space process loaded by the kernel.

### Boot Sequence

1. Render the boot screen (framebuffer snapshot / gradient fill), load the
   system font, show the localized welcome text and boot count, fade in.
2. Spawn `com.ImplusOS.loginui` (the login screen, §6), which starts the
   window manager and `com.ImplusOS.sysnotif` once a user has signed in.
   Without the login screen in the image, init starts the window manager
   itself, polls `window_get_wm_pid()` until it registers, then spawns
   `com.ImplusOS.sysnotif`.
3. Free boot-time buffers and enter the idle loop (`sleep_ms()` forever).

`spawn_with_fallbacks()` tries a list of candidate ELF paths in order, so a
component can move without breaking init.

### Entry Point

User-space binaries use `_start()` as their entry point (no `main()`).
The linker script (`Userland.ld`) sets up the correct entry address.

## 3. Syscall API (`Userland/API/`)

The userland exposes typed C wrapper functions for each syscall category:

### API Headers

| Header | Category | Key Functions |
|---|---|---|
| `Serial.h` | Serial I/O | `serial_putchar()`, `serial_puts()` |
| `Process.h` | Process | `process_spawn()`, `process_yield()`, `process_exit()`, `process_get_current_pid()`, `process_waitpid()`, `process_getppid()`, `sleep_ms()`, `get_uptime_ms()` |
| `File.h` | File I/O | `file_open()`, `file_read()`, `file_write()`, `file_close()`, `file_seek()`, `file_mkdir()`, `file_opendir()`, `file_readdir()` |
| `Graphics.h` | Display | `get_display_width()`, `get_display_height()`, `draw_pixel()`, `draw_fill_rect()`, `draw_present()`, `get_framebuffer()` |
| `Input.h` | Input | `input_read_keyboard()`, `input_read_mouse()` |
| `Memory.h` | Memory | `user_malloc()`, `user_free()`, `user_memcpy()`, `user_memset()`, `user_mmap()` |
| `IPC.h` | IPC | `ipc_send()`, `ipc_receive()` |
| `Window.h` | Window Mgr | `window_register_service()`, `window_get_wm_pid()` |
| `Network.h` | Networking | `udp_send()`, `tcp_connect()`, `tcp_send()`, `tcp_recv()`, `tcp_close()` |
| `Socket.h` | Sockets | `socket_create()`, `socket_connect()`, `socket_bind()`, `socket_listen()`, `socket_accept()`, `socket_send()`, `socket_recv()`, `socket_get_info()`, `socket_set_option()`, `socket_get_option()`, `socket_shutdown()` |
| `Time.h` | Time | `get_rtc_time()`, `get_uptime_ms()`, `nanosleep()` |
| `Audio.h` | Audio | `audio_open()`, `audio_get_info()`, `audio_write()`, `audio_drain()`, `audio_close()` |
| `SystemInfo.h` | System Info | `get_cpu_info()`, `get_memory_info()`, `get_disk_info()`, `get_device_info()`, `get_graphics_info()`, `get_arch_info()`, `get_system_info()` |
| `KVM.h` | Virtualization | `kvm_open()`, `kvm_ioctl()`, `kvm_close()`, `kvm_mmap()` |
| `WiFi.h` | Wi-Fi | `wifi_scan_start()`, `wifi_get_scan_results()`, `wifi_connect()`, `wifi_disconnect()`, `wifi_get_status()` |
| `OSDebug.h` | Debug | `get_proc_debug_info()`, `get_os_debug_info()` (boot profiler, per-process stats) |
| `PnP.h` | Devices | Plug-and-play / device enumeration helpers |
| `Error.h` | Errors | `os_errno` definitions |
| `WM_Protocol.h` | WM Protocol | Window manager message definitions |

Helper libraries also live under `Userland/API/`: `FreeType.c/.h` (font
rendering), `UI.c/.h` (widget toolkit), `Theme.c/.h` (desktop theme),
`LinuxEnv.c/.h` (the environment of a Linux program) and `Session.c/.h`
(who is signed in and where their files are, §6 "Login Screen").

### Syscall Mechanism (x86_64)

All wrappers call through `Userland/Source/Syscalls.c` which dispatches to the
architecture-specific implementation in `libc/I_libc/Source/src/sys/$(ARCH)/hal_syscall.c`
(x86_64: `syscall` instruction; arm64: `SVC #0`). The x86_64 implementation:

```c
static inline uint64_t syscall6(uint64_t num, uint64_t a1, uint64_t a2,
                                 uint64_t a3, uint64_t a4, uint64_t a5) {
    uint64_t ret;
    __asm__ volatile(
        "mov %[a4], %%r10\n\t"
        "mov %[a5], %%r8\n\t"
        "syscall"
        : "=a"(ret)
        : "a"(num), "D"(a1), "S"(a2), "d"(a3),
          [a4]"r"(a4), [a5]"r"(a5)
        : "rcx", "r11", "r10", "r8", "memory"
    );
    return ret;
}
```

The arm64 variant uses `SVC #0` with the syscall number in register `X8` and
arguments in `X0`–`X5`. The arch-specific implementation lives in
`libc/I_libc/Source/src/sys/$(ARCH)/hal_syscall.c`.

## 4. POSIX Compatibility Layer (`libc/I_libc/Source/src/posix.c`)

A POSIX API mapping layer enabling portable C programs, part of libc and
statically linked into init and every application. Name lookup
(`getaddrinfo`, `gethostbyname`) is backed by the DNS stub resolver in
`libc/I_libc/Source/src/resolv.c`.

### Supported APIs

| Module | Functions | Notes |
|---|---|---|
| **File I/O** | `open`, `creat`, `read`, `write`, `close`, `lseek`, `pipe`, `dup`, `dup2`, `stat`, `fstat`, `mkdir`, `unlink`, `opendir`, `readdir`, `closedir` | O_CREAT, O_TRUNC, O_APPEND, O_RDWR, O_NONBLOCK |
| **Process** | `getpid`, `getppid`, `fork`, `execve`, `execv`, `execvp`, `waitpid`, `wait`, `kill`, `_exit` | `fork()` spawns fresh process (no memory sharing) |
| **Signal** | `signal`, `sigaction`, `sigprocmask`, `sigpending`, `raise`, `sigemptyset`, `sigfillset`, `sigaddset`, `sigdelset` | SA_RESETHAND, SA_NODEFER, full signal numbers 1–31 |
| **Threads** | `pthread_create`, `pthread_join`, `pthread_detach`, `pthread_self`, `pthread_cancel`, `pthread_once`, `pthread_mutex_*`, `pthread_cond_*`, `pthread_key_*` | Mutex types: NORMAL, ERRORCHECK, RECURSIVE. 64 TLS keys × 128 threads |
| **Networking** | `socket`, `bind`, `connect`, `listen`, `accept`, `send`, `recv`, `sendto`, `recvfrom`, `shutdown`, `setsockopt`, `getsockopt`, `htons/ntohs/htonl/ntohl`, `inet_aton/inet_addr/inet_ntoa` | AF_INET only, SOCK_STREAM + SOCK_DGRAM |
| **Time** | `clock_gettime`, `clock_getres`, `nanosleep`, `gettimeofday`, `time`, `gmtime_r`, `localtime_r`, `mktime`, `difftime` | CLOCK_MONOTONIC, CLOCK_REALTIME |
| **Memory** | `mmap`, `munmap`, `mprotect` | munmap/mprotect are no-ops |
| **I/O Mux** | `fcntl`, `ioctl`, `select`, `poll` | select/poll: sleep-based stub |

### errno Mapping

| Kernel Status | Value | POSIX errno |
|---|---|---|
| `OS_STATUS_NOT_FOUND` | -2 | `ENOENT` (2) |
| `OS_STATUS_IO_ERROR` | -5 | `EIO` (5) |
| `OS_STATUS_ACCESS_DENIED` | -13 | `EACCES` (13) |
| `OS_STATUS_FAULT` | -14 | `EFAULT` (14) |
| `OS_STATUS_INVALID_ARG` | -22 | `EINVAL` (22) |
| `OS_STATUS_LIMIT_REACHED` | -24 | `EMFILE` (24) |
| `OS_STATUS_NOT_SUPPORTED` | -95 | `ENOTSUP` (95) |
| `OS_STATUS_INTERNAL` | -255 | `EIO` (5) |

### Limitations

1. `fork()` spawns a fresh process — no copy-on-write or shared memory
2. `mmap()` is anonymous-only natively; file-backed mmap copies data
3. `munmap()` / `mprotect()` are no-ops
4. `select()` / `poll()` sleep-based stubs (all open FDs reported ready)
5. `kill()` supports self-signal only; cross-process returns ENOSYS
6. IPv4 only (no IPv6)

## 5. Application Structure

### Directory Convention

Applications follow reverse-domain naming (`com.ImplusOS.<appname>`) and each
lives directly under `Userland/Application/` with its own `Makefile`:

```
Userland/Application/
├── com.ImplusOS.windowmanager/   compositing window manager
│   ├── Makefile
│   ├── Core/  Compositor/  SceneGraph/  Decoration/  Animation/
│   ├── Input/  IPC/  Font/  Theme/  UI/  Linux/  Tests/  Tools/
│   └── Resource/{Background.png, Spatial/, Fonts/, Icons/, Themes/,
│                 Applications/*.desktop, Apps/{apps.list, desktop.icons}}
├── com.ImplusOS.linuxapp/        generic X11 host for a foreign Linux program
├── com.ImplusOS.sysnotif/        notification daemon
├── com.ImplusOS.filemanager/     ファイル: Explorer-style file manager (Tests/: host tests)
├── com.ImplusOS.taskmanager/     task manager (processes, CPU/memory/disk/GPU graphs)
└── BusyBox/                      BusyBox port (Resource/busybox binary)
```

### Build System

Each application `Makefile` is `include ../../AppCommon.mk`
(i.e. `Userland/Source/AppCommon.mk`), which provides the common objects (libc,
`Syscalls.c`, `Userland/API/*` helpers, `Library/` crypto/unicode).

### Application ELF Loading

1. App ELFs are staged onto the boot filesystem under `/Userland/…`.
2. Init spawns apps via `process_spawn(path)`.
3. The kernel loads the ELF and creates a process with a separate address space.
4. Entry point is `_start()` (not `main()`).

## 6. System Applications

### Window Manager (`com.ImplusOS.windowmanager`)

- Registers as the WM service via the `window_register_service()` syscall.
- Compositor with a scene graph, window decorations, animation, themes, a
  taskbar and a Start menu.
- Manages window stacking and focus; forwards keyboard/mouse events to the
  focused window over IPC.
- Renders via direct framebuffer access, or composites on the host GPU
  through virgl (`Compositor/WM_Gpu.c`) when the display has 3D.

#### Spatial wallpaper (`Compositor/WM_Spatial*.c`, `Tools/spatial_wallpaper.py`)

The desktop's take on iOS 26's spatial scenes: the wallpaper is cut into a
few depth layers that slide against each other as the pointer moves (the
pointer stands in for the phone's gyroscope, as the viewer's eye). Layers
nearer than the focus depth move against the pointer, farther ones with it;
the motion eases after the pointer (160 ms time constant) and comes to rest
on whole pixels, where the stacked layers are exactly the flat picture.

- **Layers are made on the host, at build time**, not in the guest:
  `Tools/spatial_wallpaper.py Resource/Background.png --out Resource/Spatial`
  estimates depth with Depth Anything V2 Small (onnxruntime; the model is
  downloaded once to `~/.cache/ImplusOS/`), splits it at the valleys of the
  depth histogram, snaps the masks to the picture's edges (guided filter),
  fills what each layer uncovers when it moves (local normalized
  convolution plus matching grain) and un-mixes the edge pixels so the
  layers at rest give the input back exactly. `--preview DIR` writes tilted
  frames and an orbit GIF. Needs `numpy pillow onnxruntime`.
- **`Resource/Spatial/scene.conf`** lists the layers (PNG, depth 0 = far ..
  1 = near, offset in the picture), the focus depth, the motion strength
  (fraction of the screen) and the source picture's size in bytes. Format:
  `Compositor/WM_SpatialScene.h`. The window manager uses the scene only if
  `Background.png` still has that size -- a scene cut from another
  wallpaper would show the other picture -- so regenerate the scene with
  the wallpaper. `/var/System/wm-spatial-off` keeps the wallpaper flat.
- **Fitting**: the picture is cover-fitted to the screen plus an overscan
  margin as wide as the farthest layer travels, so no edge ever comes into
  view; each layer is resampled once per screen size (premultiplied,
  bilinear) into a "plane".
- **GPU compositor**: one textured quad per plane at fractional offsets,
  then the desktop icons (the background texture holds only those). Moving
  costs no CPU raster; the frame is presented whole while the layers move.
- **CPU compositor**: the planes are re-stacked into the background buffer
  at whole-pixel offsets, and only the screen outside the largest opaque
  window is repainted (a maximized window leaves its margin). With the
  work area fully covered nothing is redrawn. If those frames average over
  45 ms, the layers go back to rest for the session (logged as
  `[WM spatial] the CPU compositor cannot keep up`). Measured at 1280x800:
  ~16 ms per frame on arm64 HVF, 20-30 ms on x86_64 TCG.
- The layers load in the idle-time work after start-up (one PNG per step);
  until then the flat wallpaper is drawn at the scene's zoom, so nothing
  jumps when they take over. Serial: `[WM spatial] on: N layers`.
- Host test: `Tests/WM_SpatialTest.c` (manifest, geometry, rest = picture,
  and the shipped scene against the shipped wallpaper).

#### Theme (`Userland/API/Source/Theme.[ch]`, `Theme/WM_Theme.c`)

The shell, the login screen and every application draw with one shared
palette, `theme_t`: a fixed set of light or dark neutrals (`bg`, `surface`,
`surface_alt`, `border`, `text`, `text_dim`, `danger`) plus one **accent**
colour and the two colours derived from it (`on_accent`, `accent_soft`).
`theme_init(&t, accent, dark)` builds it; `Theme.h` also fixes the font
sizes (`THEME_FONT_SMALL` 12 / `BODY` 14 / `LARGE` 16 / `TITLE` 22), the
corner radii and the hover / disabled opacities, and provides
`color_mix()` / `color_alpha()`.

Theme files hold `accent = #RRGGBB` and `mode = light|dark`; the window
manager's copy also has a `[Metrics]` section (title bar height, window
corner radius, shadow spread, taskbar height). The shipped
`Resource/Themes/Default.theme` is read first and `/var/System/shell.theme`,
if present, is applied on top of it -- by the window manager and by
`theme_load_desktop()` alike. There is no runtime theme switch: the shell
reads the theme once at startup, and applications when they start.

#### Applications and UI

First-party applications are built on **UI** (`Userland/API/Source/UI.[ch]`),
a small widget toolkit: one window per process (`ui_create()`, `ui_run()`),
row/column containers with flex `grow`, toolbar strips (`ui_bar()`), labels
(`ui_label()` / `ui_title()` / `ui_caption()`), buttons (text and/or icon;
`primary` for the accent-coloured one), single- and multi-line text fields,
lists of `{icon, text, subtext}` rows, and a canvas the app paints itself
(`ui_draw_*()`) for anything the stock widgets do not cover. Callbacks take
just the widget (`on_action` for click / activate / Enter, `on_change` for
edits); widget fields are public and set directly.

#### Application list (`Linux/WM_DesktopEntry.c`)

The Start menu and the desktop icons are built from **freedesktop.org desktop
entries**, the same `.desktop` files a Linux distribution uses. This is what
lets a program from the staged Debian runtime appear on the desktop without a
line of C being written for it.

Search directories, highest precedence first:

| Directory | Holds |
|---|---|
| `/var/System/applications` | the user's own entries and overrides (writable tmpfs) |
| `/Userland/com.ImplusOS.windowmanager/Resource/Applications` | the entries shipped with the image |
| `/usr/local/share/applications` | local additions |
| `/usr/share/applications` | whatever `Vendor/LinuxRuntime` staged from the Debian packages |

An entry is identified by its **desktop file ID** (its filename), and the
first directory that supplies that ID decides — including deciding to hide it
with `NoDisplay=true`. Shipping `Resource/Applications/debian-xterm.desktop`
therefore replaces the entry the `xterm` package installs, without touching
the packaged file.

Keys read: `Type` (only `Application` is offered), `Name`, `Comment`,
`GenericName`, their `[ja]` forms (preferred, matching the rest of the UI),
`Exec`, `TryExec`, `Icon`, `Categories`, `NoDisplay`, `Hidden`. `Exec` has its
field codes (`%f`, `%U`, …) stripped and a bare program name resolved against
`/usr/local/bin`, `/usr/bin`, `/bin`, `/usr/games`; an entry whose program is
not on the image is dropped, which is what keeps Debian's descriptions of
software this image does not ship out of the menu.

Two ImplusOS-specific keys:

| Key | Meaning |
|---|---|
| `X-ImplusOS-Linux=true` | what finally runs is a foreign glibc binary, even though `Exec` names a native launcher. Draws the "Linux" chip in the Start menu. |
| `X-ImplusOS-Geometry=WxH` | the window size the host launcher should ask for. |

`Icon` is resolved to a PNG under `/usr/share/icons/{hicolor,Adwaita}/<size>/apps`
or `/usr/share/pixmaps` (largest size first; SVG and XPM cannot be decoded), and
failing that against the standard freedesktop icon names — `utilities-terminal`,
`system-file-manager`, `accessories-text-editor`, … — which are drawn with the
shell's own vector iconography (`UI/WM_Icons.c`). A foreign program also gets
its executable's basename tried as an icon name, which is how Debian's xterm
ends up with the `xterm.png` its package ships even though its entry asks for
`mini.xterm` (an XPM).

Legacy fallbacks, used only when the scan finds nothing at all — that is, on a
damaged image: `Resource/Apps/apps.list`
(`Name|Path|Badge|Category|Comment|Argument`), then a small built-in table.

The desktop icons come from `/var/System/desktop.icons`, falling back to
`Resource/Apps/desktop.icons` (`Label|Path|Argument`, all but the path
optional). They fill top to bottom and wrap into further columns, and an icon
whose target matches a Start-menu entry is drawn with that entry's icon and
name.

`[wm] launcher: N app(s) from M desktop entr(y|ies), K running Linux binaries`
is logged to COM1 on every boot.

### Login Screen (`com.ImplusOS.loginui`)

- Started by init before anything else that has a screen. It draws to the
  framebuffer with the window manager's own code -- `WM_Raster.c`,
  `WM_Font.c` (FreeType), `WM_Icons.c` and `WM_Theme.c` are compiled in
  from the WM's tree, and `Assets.c` supplies the PNG loader they call --
  so it looks like the desktop: the wallpaper, a taskbar with the logo, a
  power button (再起動 / シャットダウン in a popup) and the clock, and one
  window with the WM's frame, shadow and title bar. Its insides follow the
  UI toolkit's metrics (36 px text boxes and buttons, 48 px list rows).
- It draws incrementally. The window's shadow is painted once into a
  wallpaper patch (`build_shade()`, again only when the window changes
  size), and each frame `refresh()` compares what the window, the taskbar
  and the power menu show with the previous frame and repaints and presents
  only those that changed, clipped to them (`draw_present_rects`). Before,
  every key, hover change and clock second repainted and presented the
  whole screen, and the shadow alone was about 90 % of that: 8-17 ms a
  frame on arm64 under HVF, many times that under TCG. A key now costs
  about 1.4 ms, a clock second 0.6 ms, a pointer move only its two squares.
- サインイン: the accounts in a list (Up/Down or click), a password box,
  サインイン and 新しいユーザー…. A wrong password locks the box for 2, 4,
  8, 16, then 32 s.
- ユーザーの作成: name, password and confirmation. With no account at all
  it is the only window, with no way to dismiss it -- a fresh system asks
  for a user before anything else starts. Names are 1-32 of `[a-z0-9_-]`
  starting with a letter or `_` (typed upper case becomes lower case), not
  a system account's (`root`, `nobody`, ... or any `/etc/passwd` entry
  outside 1000-59999), and unique without regard to case, as FAT32 is.
- The accounts are `/home/.users.db` on the boot disk, one
  `name:salt_hex:hash_hex` line each (PBKDF2-HMAC-SHA256, `Library/Crypto`),
  replaced whole through a `.new` file and a rename; a disk that cannot be
  written falls back to the per-boot `/var/System/users.db`. uid (and gid)
  = 1000 + the line's position; lines are only appended
  (`Accounts.c/.h`).
- Signing in makes `/home/<name>` with `Desktop`, `Documents`, `Downloads`,
  `Music`, `Pictures`, `Videos` and the XDG base directories (`.config`,
  `.cache`, `.local/share`, `.local/state`), writes
  `.config/user-dirs.dirs` once, rewrites `/etc/passwd` and `/etc/group`
  (the tmpfs layer of the `/etc` overlay: system entries kept, the image's
  placeholder `implus` replaced by the accounts), records the session in
  `/run/session.user`, `/run/session.uid` and `/run/session.home`, makes
  the runtime folder `/run/user/<uid>` (as systemd-logind does; found by
  uid, `XDG_RUNTIME_DIR` is not set), and starts the window manager and
  `com.ImplusOS.sysnotif`. It stays resident as the session leader.
  Processes keep root credentials; the launchers of Linux programs drop to
  the session's uid: Chromium, Discord and Firefox, which refuse root, and
  Wine, whose Debian build puts wineserver's socket folder in
  `/run/user/<uid>/wine`. Without that folder it uses a `/tmp/wine-XXXXXX`
  whose name it keeps in `$WINEPREFIX/wineserver` and believes only while
  that file's mode is 0400. FAT32 keeps no modes, so with the prefix in a
  FAT32 home every Wine process made a folder of its own, and the client
  never found its server (`wine: chdir to /tmp/wine-.../server-...: No such
  file or directory`).
- `Userland/API/Source/Session.h` is how the rest of the system finds the
  user: `session_get()`, `session_user_dir()` (a folder of the home, made
  on demand), and for Linux programs `linux_env_add_session()` (HOME, USER,
  LOGNAME, `XDG_{CONFIG,CACHE,DATA,STATE}_HOME`; `xsession_run_env()` adds
  it to every X11 client) and `session_profile_env()`, which keeps a
  program in `/tmp` for the boot when there is no session or the home
  cannot hold symlinks. So the data that used to be in `/tmp` --
  Chromium's profile (`~/.config/chromium`), Firefox's (`~/.mozilla`),
  Discord's install and login (`~/.config/discord`), the Wine prefix
  (`~/.wine`, `wine64.env` no longer sets `WINEPREFIX`) and downloads
  (`~/Downloads`) -- is now in the user's folder and survives a reboot.
- Unattended login (test rigs): `/var/System/autologin`, or the image's
  `Resource/autologin.conf`, whose first non-comment line is `name` (an
  existing account, no password) or `name:password` (made if missing). The
  shipped file is only comments.

### Linux Application Host (`com.ImplusOS.linuxapp`)

The generic host for a foreign X11 program: it creates a window, brings up (or
joins) Xorg with that window's backing store as the KMS scanout target, spawns
the program as an X client and pumps input into `/dev/input/event*` — all of
which is `Userland/API/Source/XSession.c`. It takes

```
[Title|][WxH|]/usr/bin/program --flags
```

as its launch argument, which is what the Start menu passes for an entry whose
`Exec` is not a native `.ELF`.

A session ends when the program has exited, none of its X windows remains,
and no other X client is connected. The last condition is checked with
X-Resource's `QueryClients` (`x11_count_other_clients()` in `X11Wire.c`).
The process tree cannot answer it for Wine: a GUI program's child
is double-forked into a session of its own (`setsid`). SteamSetup.exe starts
Steam.exe and exits before Steam.exe has a window, and without the check
Xorg was stopped under it. Wine's desktop process (explorer.exe) stays
connected while any Wine program runs. A leftover that holds a connection
and never shows a window ends the session after 5 minutes
(`xsession_t.windowless_max_ms`, `XSESSION_WINDOWLESS_MAX_MS` by default).
The Wine launcher lifts that limit. A Windows program may run in the
notification area with no window at all, as Steam does, and Steam's client
takes longer than that to show its first window on a first start. The
session ended under it. Whatever is still running in the program's
own session is then sent SIGTERM, and SIGKILL 2 s later: Chromium's zygote and
crash handlers, for example.

The launchers that remain program-specific are the ones that do something this
cannot: `Chromium` drops privileges to uid 1000 before spawning (its sandbox
refuses to start as root), `Doom` and `Terminal` predate this and keep their
own tuned command lines, and `com.ImplusOS.gtk3demo` runs a Wayland compositor
rather than an X server.

### Notification Daemon (`com.ImplusOS.sysnotif`)

- Spawned by init once the WM has registered.
- Displays system notifications / toasts through the WM.

### Task Manager (`com.ImplusOS.taskmanager`)

- A Windows-style task manager drawn on one UI.h canvas: プロセス (apps fold
  the processes they started under one row; CPU / memory / disk / GPU columns
  with totals and heat shading), パフォーマンス (60-second graphs for CPU,
  memory, every disk and the GPU), 起動の記録 (the kernel's boot phases) and
  詳細 (one row per process with PID, threads, priority, ABI). Right-click or
  Delete ends a task; priorities can be changed.
- Every number is a kernel counter differenced between two samples:
  `os_get_cpu_usage()`, `process_perf_info_t` (runtime, disk bytes, GPU 3D /
  copy time; threads are added to their `owner_pid`), `os_get_disk_stats()`
  (per-disk ops, bytes, latency, busy time -> "active time") and
  `os_get_gpu_usage()` (per-engine busy time -> the GPU is as busy as its
  busiest engine; presents; GPU buffer memory).
- The disk list is fetched only once the Performance page is open, because
  the first listing waits for the kernel's deferred transport probe; the
  Processes page's disk total reads `SYSTEM_DISK_STATS_ALL`, which does not.

### File Manager (`com.ImplusOS.filemanager`)

- ファイル, a file manager in the shape of Windows 11's File Explorer, drawn
  immediate-mode on one UI.h canvas like the task manager: navigation pane
  (ホーム = the signed-in user's folder, `/home/<user>` -- also the Linux
  programs' `$HOME` -- or `/tmp` without a session; ダウンロード =
  `<home>/Downloads`; Wine (C:) = `<home>/.wine/drive_c`, or
  `/tmp/.wine/drive_c` when the home cannot hold a Wine prefix; PC;
  `/Userland`; `/usr/bin`), breadcrumb address bar
  (Ctrl+L to type a path), per-folder search filter, details view with
  sortable columns (名前 / 更新日時 / 種類 / サイズ, folders first, natural
  order) or a large-icon view, a preview pane (text, PNG/JPEG/BMP/GIF/TGA,
  folder item counts, and a Windows program's CPU and installer type),
  context menus, a properties dialog, multiple selection and Explorer's
  shortcuts (F2, Delete, Ctrl+C/X/V/A, Ctrl+Shift+N, Alt+arrows, F5,
  type-ahead).
- Copy, move and delete run as a stack of small steps from `on_tick`
  (`FM_Jobs.c`), a few milliseconds per frame, so a large tree does not
  freeze the window. Folders are recursed in userland: tmpfs has no rmdir
  and no directory rename (its `unlink()` of a folder drops only the
  folder's node; its rename renames files), though FAT32 now has both. A
  folder rename is a move.
  The clipboard is `/run/com.ImplusOS.filemanager.clipboard` ("copy"/"cut"
  then one path per line), so every window shares it.
- Opening: a folder opens in place; `.exe`/`.com` run through
  `/Userland/Wine/Wine.ELF`, `.msi` as `msiexec.exe /i`, `.bat`/`.cmd` as
  `cmd.exe /c` (a path with a space is passed quoted -- the kernel keeps a
  `"quoted word"` together when it builds a Linux argv); a 32-bit PE asks
  first, since it runs through Wine's WoW64, slowly (Compat_Layers.md §7.4);
  `*.ELF` is spawned; any other ELF runs through `com.ImplusOS.linuxapp`;
  text and pictures go to the preview pane (there is no editor).
- Started with a path (that is what `/usr/bin/xdg-open` does for Chromium's
  "Show in folder" and for a download opened that is not a Windows
  program), it opens a folder as itself and a file's folder with the file
  selected. A writable folder is listed again every 1.5 s, so a finishing
  download appears on its own.
- Listing is readdir (name, folder flag, size) plus
  `file_get_info()` (SYSCALL_FILE_GET_INFO, see VFS_and_FileSystems.md §8)
  per entry -- never `file_stat()`, whose lookup allocates on the boot media.
- `make -C Userland/Application/com.ImplusOS.filemanager test ARCH=...`
  builds `Tests/FM_Test.c` against the host libc (paths, kinds, sizes,
  sorting, unique names, recursive copy / move / delete with the kernel's
  "no directory rename" rule emulated) and runs it.

### BusyBox (`Userland/Application/BusyBox/`)

- BusyBox port; `Resource/Applications/com.ImplusOS.busybox.desktop` points at
  `/Userland/BusyBox/BusyBox.ELF`. The `busybox` binary resource is gitignored
  and supplied at build time.

## 7. Utility Libraries

### DNS Resolver (`libc/I_libc/Source/src/resolv.c`)

DNS stub resolver behind `getaddrinfo()`/`gethostbyname()`: A queries over UDP
to the DHCP-leased server (10.0.2.3 when there is none), TCP retry on a
truncated answer, small per-process TTL cache. Applications use it only
through `<netdb.h>`.

### Shared crypto / Unicode (`Library/`)

`Library/Crypto`, `Library/Unicode`, `Library/Identifier` are compiled into
userland binaries (and the kernel) — TLS primitives, hashes, signatures,
CP932/UTF-8 conversion, UUIDs.

## 8. libc (`libc/I_libc/`)

Minimal freestanding C library providing:

| Header | Functions |
|---|---|
| `string.h` | `memcpy`, `memset`, `memmove`, `memcmp`, `strlen`, `strcmp`, `strncmp`, `strcpy`, `strncpy`, `strcat`, `strchr`, `strstr` |
| `stdlib.h` | `atoi`, `itoa`, `abs`, `strtol`, `strtoul` |
| `stdio.h` | `printf`, `sprintf`, `snprintf`, `putchar`, `puts` |
| `math.h` | Basic math functions |
| `errno.h` | `errno` variable |
| `assert.h` | `assert()` macro |

Additional POSIX-compatible headers:
- `unistd.h`, `fcntl.h`, `signal.h`, `time.h`, `pthread.h`
- `sys/socket.h`, `sys/stat.h`, `sys/mman.h`, `sys/types.h`, `sys/wait.h`
- `netinet/in.h`, `arpa/inet.h`
- `dirent.h`, `poll.h`

The architecture-specific trap sequence is in
`libc/I_libc/Source/src/sys/{x86_64,arm64}/hal_syscall.c`.

## 9. Linker Script (`Userland/Source/Userland.ld`)

The userland linker script is shared across architectures and sets:
- Entry point: `_start`
- Code base: `0x4000000000`
- Text, rodata, data, bss sections
- No standard library startup code
