# Userland

Paths are under `Userland/` unless they start with another component.

| Directory | Contents |
|---|---|
| `Source/` | Init (`Userland.c`), system-call wrappers, linker script, `AppCommon.mk` |
| `API/Source/` | Headers and libraries for applications |
| `API/Environment/` | Shared environment profiles for Linux programs |
| `Application/` | One directory per application |
| `RootFS/etc/` | Initial `/etc` |

## From init to the desktop

1. **Init** starts the DHCP client, shows the welcome screen and starts
   `com.ImplusOS.loginui`.
2. **loginui** asks for a new account if there is none, otherwise for a
   password. It writes the session files and starts the window manager and the
   notification service.
3. **Init** starts the programs in `/Userland/autostart.list`. The build writes
   that file from `AUTOSTART=`.

### Accounts and sessions

| Path | Contents |
|---|---|
| `/home/.users.db` | Accounts, with salted password hashes |
| `/home/<name>/` | Home directory |
| `/run/session.user`, `.uid`, `.home` | Who is signed in |
| `/run/user/<uid>/` | Runtime directory |
| `/var/System/autologin`, or `autologin.conf` in loginui's `Resource/` | Automatic sign-in; off as shipped |

`API/Source/Session.h` reads the session. Launchers of Linux programs use it to
set the uid, `HOME` and `XDG_RUNTIME_DIR`.

## Window manager

`Application/com.ImplusOS.windowmanager/`:

| Directory | Contents |
|---|---|
| `Core/` | Main loop, state, display |
| `Compositor/` | Drawing with the CPU, or with the GPU through virgl; damage tracking; wallpaper |
| `IPC/` | Requests from applications |
| `UI/` | Desktop, taskbar, Start menu, notifications, Wi-Fi panel |
| `Linux/` | Desktop entries |
| `Animation/`, `Decoration/`, `Font/`, `Input/`, `SceneGraph/`, `Theme/` | As named |

Applications draw into a shared-memory buffer and tell the window manager when
it changes. Messages are defined in `API/Source/WM_Protocol.h`; use the
functions in `Window.h`. **loginui compiles several of the window manager's
source files**, so check both after changing the renderer, fonts, icons or
theme.

### Start menu

The Start menu lists desktop entries from these directories. An entry in an
earlier directory replaces one with the same file name in a later one:

1. `/var/System/applications`
2. `Resource/Applications/` of the window manager
3. `/usr/local/share/applications`
4. `/usr/share/applications`

Two keys are our own: `X-ImplusOS-Linux=true` gives the entry a "Linux" label,
for launchers that start a Linux program, and `X-ImplusOS-Geometry=800x480`
sets the window size.

## Applications

| Application | Purpose |
|---|---|
| `com.ImplusOS.windowmanager`, `loginui`, `sysnotif`, `dhcpclient` | System |
| `com.ImplusOS.filemanager`, `com.ImplusOS.taskmanager` | Native desktop applications |
| `com.ImplusOS.waylandcompositor` | Wayland server in a window |
| `com.ImplusOS.linuxapp` | Starts any Linux X11 program in a window |
| `com.ImplusOS.gtk3demo` | Starts GTK 3 programs on Wayland |
| `Terminal`, `BusyBox`, `FastFetch`, `Doom`, `Chromium`, `FireFox`, `Discord`, `Wine` | Launchers for Linux programs |
| `XdgOpen` | Opens files and links for Linux programs |
| `Translator` | Runs programs for the other CPU ([Compatibility Layers](Compat_Layers.md)) |

### Writing a native application

Create `Application/<name>/` with a `Makefile`; the one in
`com.ImplusOS.filemanager` is a good model. The build finds the directory by
itself. A file named `.nobuild` keeps it out.

Applications are static, freestanding ELF files with the entry point `_start`:

```c
#include <stddef.h>

#include "UI.h"

static void paint(ui_widget_t *w, ui_canvas_t *c)
{
    (void)w;
    (void)c;
}

void _start(void)
{
    ui_app_t *app = ui_create(640u, 400u, "Example");
    (void)ui_canvas(app->root, paint, NULL, NULL);
    ui_run();
}
```

- `UI.h` has windows, widgets, layout and modal dialogs. Take colours, font
  sizes and corner radii from `Theme.h`.
- Add a `.desktop` file to the window manager's `Resource/Applications/` to put
  the program in the Start menu.
- A new `.c` file in `API/Source/` must be added in two places: the top-level
  `Makefile` and `Source/AppCommon.mk`.

### Adding a Linux program

A desktop entry is often enough, because `com.ImplusOS.linuxapp` can start any
X11 program. Write a launcher only for extra work, such as preparing a profile
directory. Put environment variables in a profile, not in code.

**Environment profiles** are files of `NAME=value` lines. `API/Environment/` has
the shared ones, and an application may add `Environment/<program>.env`. They
are installed in `/etc/ImplusOS/linux-env/` and read by `LinuxEnv.c`.

## C library

`libc/I_libc/` is a small C library with a POSIX layer: files, sockets, memory,
strings, math, `stdio`, `iconv` and name lookup. The CPU-specific part is in
`Source/src/sys/<arch>/`. It is only for native programs; Linux programs use
Debian's glibc.

`Library/Source/` (crypto, Unicode, UUIDs) is compiled into native programs and
into the kernel, so it must not depend on either.
