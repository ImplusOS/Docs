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
| `/run/session.<uid>.user`, `.home` | One pair for each signed-in user |
| `/run/session.current` | Uid of the user on the screen, for programs that run as root |
| `/run/user/<uid>/` | Runtime directory |
| `/var/System/autologin`, or `autologin.conf` in loginui's `Resource/` | Automatic sign-in; off as shipped |

A deleted user leaves the line `~:-:-` in `.users.db`. The uid is 1000 plus the
line number, so removing the line would give the files of one user to another.

`API/Source/Session.h` reads the session of the caller's uid. Launchers of Linux
programs use it to set the uid, `HOME` and `XDG_RUNTIME_DIR`.

loginui runs as root. The window manager lowers itself to the signed-in user
before it does anything else, so everything started from the desktop runs as
that user. What a user may not do directly goes through loginui, which listens
on `/run/session.broker` while somebody is signed in (`API/Source/Broker.h`,
`com.ImplusOS.loginui/BrokerServer.c`):

| Request | Needs the user's password |
|---|---|
| Check the password (lock screen), change it, remove another user | Yes |
| Format or erase a disk, add or remove a partition | Yes |
| Go back to a snapshot, delete one | Yes |
| Switch the firewall, open or close a port, share the connection, switch remote login or file sharing | Yes |
| Add a user, save the machine's settings, set the clock | No |
| Switch to the sign-in screen without signing out | No |
| Connect or eject a volume, make a snapshot, open an encrypted one with its passphrase | No |
| Change the passphrase of a disk, let the TPM open the system disk | No, the passphrase |

The kernel tells loginui the uid of the caller. After three wrong passwords it
makes that user wait. Volumes that are connected belong to the user on the
screen. A user who is signed in cannot be removed. Only loginui can read `.users.db`; other programs get the
list of users from `/etc/passwd` with `accounts_list()`.

Formatting, checking or unlocking a volume and going back to a snapshot take long. loginui then answers when the job is
done, and the application waits without blocking with `broker_begin_storage()`
and `broker_poll_storage()`.

Signing out sends every process of that user a terminate signal and shows
loginui again. loginui then starts itself once more as that user with the
argument `clean <uid>`, which empties the shared folders (`/tmp`, `/dev/shm`,
`/var/tmp`, `/run/lock`). Because it has only the rights of that user, the files
of the others stay.

### Several users at once

Up to eight users can be signed in; one of them is on the screen. "Switch user"
in the Start menu and on the lock screen shows loginui, and the programs of the
first user go on running. `com.ImplusOS.loginui/Desks.c` keeps the list. Signing
in again as the same user returns to the running desktop.

Every user has a window manager of their own. The kernel decides which one may
use the screen and the input devices
([rules](Kernel_Architecture.md#desktops)). A switch goes like this:

1. The window manager closes its menus, lets go of the GPU scanout, unmaps the
   framebuffer (`Core/WM_Away.c`) and asks loginui to switch. From then on it
   draws nothing, but still answers its applications.
2. loginui takes the screen. If another process still maps the framebuffer, the
   kernel names it, and loginui ends it.
3. After the password, loginui lets go of the screen and shows the window
   manager of that user, which draws everything again.

A window manager that did not let go could watch what the next user does, so
step 2 does not trust it.

- Shutting down while somebody else is signed in asks for a second click,
  because it ends that user's programs.
- Sound of a user in the background goes on playing.
- The kernel knows only the process that mapped the framebuffer, not a child
  that inherited the mapping.

### Remote login

Settings → Network switches it. The state is the file `/home/.remote-login`,
which only root can create. `com.ImplusOS.loginui/RemoteLogin.c` starts
`dropbear` at boot, when it is switched on and after each sign-out, and opens
port 22 in the firewall.

- Only public keys are accepted, from `~/.ssh/authorized_keys`. Passwords and
  root are refused.
- The host key is made at the first connection, in `/etc/dropbear/`.
- Signing out at the desktop also ends the remote sessions of the same user that
  began while the desktop session was running.

### File sharing

Settings → Network shares the user's own home folder over SMB. The server is
Samba's `smbd`; `com.ImplusOS.loginui/FileShare.c` starts it like the SSH server
and opens port 445 while at least one user shares.

- **Its own password.** SMB needs a hash (MD4) that is as good as the password
  itself and quick to guess from. `.users.db` holds only slow, salted hashes, so
  the login password must not be kept in the other form too. The user chooses a
  second password; Settings refuses one that equals the login password.
- `/home/.file-share/private` holds the hashes and the server's state; only root
  can enter it. `/home/.file-share/users` has an empty file for each user who
  shares. Removing a user removes both.
- loginui writes `smb.conf` before each start, so changes to it are lost.
- Only SMB 3 is accepted, always signed, and encrypted if the client can.
  Guests are refused, and nobody can open another user's folder.
- The computer does not announce itself. The other side opens the address that
  Settings shows, `smb://<address>/<user>`.
- `/usr/libexec/samba` holds the helpers that answer the question which shares
  there are. Printing is off.

### Settings

`API/Source/Settings.h` reads and writes them. Files are `name=value` lines.

| File | Settings |
|---|---|
| `/home/.implusos.conf` | `keyboard`, `timezone`, `display`, `scale`, `language`. The sign-in screen uses them |
| `~/.config/implusos/desktop.conf` | The same, plus `mode`, `volume`, `muted`, `ime`, `wallpaper`, `lock_after_minutes`, `display_off_minutes`, `power_button` (`off`, `sleep`, `nothing`), `reduce_motion`. Replaces the machine's values |

A program that changes a setting saves the file and calls
`settings_announce()`. The window manager reads the file again and sends
`WM_SETTINGS_CHANGED` to every application.

- **Scale** is a percentage from 100 to 300. Applications keep using the same
  units; `UI.c` converts them to pixels when it draws and converts mouse
  positions back. The window manager wraps its pixel sizes in `WM_PX()`
  (`Theme/WM_Scale.h`). Linux programs follow a change while they run:
  `XSettings.c` publishes `Xft/DPI` to X programs (Firefox, Chromium, GTK), and
  the Wayland compositor announces a new output scale. A program that reads only
  `Xft.dpi` changes at its next start.
- **Language** is Japanese or English. Japanese is the text in the source, and
  `TR("...")` looks up the English text in `API/Source/Language.c`. Text without
  an entry stays Japanese. A static table cannot call `TR()`, so translate it
  where it is used. Linux programs get `LANGUAGE`.
- **Time zones** are POSIX rules in `TimeZone.c`, passed to Linux programs as
  `TZ`.

## Window manager

`Application/com.ImplusOS.windowmanager/`:

| Directory | Contents |
|---|---|
| `Core/` | Main loop, state, display |
| `Compositor/` | Drawing with the CPU, or with the GPU through virgl; damage tracking; wallpaper |
| `IPC/` | Requests from applications |
| `UI/` | Desktop, taskbar, Start menu, context menus, notifications, Wi-Fi, volume and input panels |
| `IME/` | Japanese input: composition and candidate window |
| `Lock/` | Lock screen |
| `Shot/` | Screenshots |
| `Linux/` | Desktop entries |
| `Animation/`, `Decoration/`, `Font/`, `Input/`, `SceneGraph/`, `Theme/` | As named |

Colours, type, spacing, component behaviour and wording follow the design
language in [`Design/DesignLanguage.md`](../Design/DesignLanguage.md) (in
Japanese). Its values are in `API/Source/Theme.h`.

Applications draw into a shared-memory buffer and tell the window manager when
it changes. Messages are defined in `API/Source/WM_Protocol.h`; use the
functions in `Window.h`. **loginui compiles several of the window manager's
source files**, so check both after changing the renderer, fonts, icons or
theme.

A program that maps the screen with `sys_get_display_framebuffer()` must step
from line to line with `get_display_stride()`, not with the width. On real
machines, and often with a legacy BIOS, a line in memory is longer than the
picture (for example 1408 pixels for a width of 1366); using the width slants the
whole picture. QEMU has lines of the exact width, so the fault does not show
there. In the kernel the same value is `display_stride()`.

When the scale or the resolution changes, the window manager moves and shrinks
windows that no longer fit, and corrects the next size an application asks for.

### Desktop

The desktop shows the applications of `desktop.icons`, the contents of
`~/Desktop` and the trash.

| File | Task |
|---|---|
| `UI/WM_DesktopItems.c` | What is on the desktop and in which cell |
| `UI/WM_Desktop.c` | Drawing, selection, dragging, renaming, keys |
| `UI/WM_Menu.c` | The context menu that all parts of the shell use |
| `UI/WM_ShellMenu.c` | Menus of windows, the taskbar and Start menu entries |
| `SceneGraph/WM_Arrange.c` | Window halves, maximising, showing the desktop |

- **Layout.** `~/.config/implusos/desktop.layout` has lines of the form
  `hide|key`, `add|key` and `at|column|row|key`. The key is `app:` with path and
  argument, `file:` with a name, or `trash`. Until the user moves something, no
  `at` lines are written and the icons fill the columns in order. After that all
  positions are kept. An item without a cell, or whose cell is not on the screen
  any more, gets the first free one.
- **Changes from outside** are found by listing `~/Desktop` every two seconds,
  and more often just after the desktop itself has started a task.
- **Trash and paste run in the file manager**, started without a window by
  `--trash=` and `--paste=` (`API/Source/FileTasks.h`). The window manager must
  not block on a long copy, and there is one implementation of the trash. The
  file manager reports only failures.
- **Drawing.** The icons are the lowest layer of the scene. With the GPU they
  are part of the background texture, and only the changed rectangle is sent.

### Sleep, power button, battery

`Core/WM_Power.c`. Closing the lid, the sleep key and "Sleep" in the Start menu
lock the screen, draw the lock screen and then call `system_sleep()`. The order
matters: what is on the screen when the computer falls asleep is what appears
first when it wakes. Users without a password are not locked.

The power button turns the computer off unless the setting says otherwise,
because a virtual machine's host presses it to shut the guest down. The sign-in
screen handles the same keys.

With a battery, the taskbar shows its charge (the mean of several batteries)
and warns once at 10 %. `API/Source/Power.h` reads it from `/sys`.

### Shortcuts

| Keys | Action |
|---|---|
| Meta | Start menu |
| Meta+E, Meta+I, Meta+L | Files, settings, lock |
| Meta+D | Show the desktop, and bring the windows back |
| Meta+←/→, Meta+↑/↓ | Window to the left or right half; maximise, step down |
| Meta+Ctrl+←/→ | Other desktop; with Shift, take the window along |
| Print, Meta+Shift+S | Screenshot of the screen, of an area. Saved in `~/Pictures` |
| Meta and +, -, 0 | Magnify the screen, shrink, back to normal |
| Hankaku/Zenkaku, Alt+` | Japanese input on or off |

While the desktop has the focus: arrows, Enter, F2 (rename), F5, Delete (trash),
Ctrl+A/C/X/V, the menu key and Esc. Clicking the wallpaper gives it the focus.

The magnifier keeps the point under the pointer in place, so mouse positions
need no conversion.

### Japanese input

The window manager takes the keys, and draws the composition and the candidates
next to the text cursor that the application reports with
`window_set_text_cursor()`. `com.ImplusOS.inputmethod` turns them into requests
for Mozc's `mozc_emacs_helper`, which is a Linux program and does only the
conversion. Finished text arrives in the application as a text message, not as
key presses. X11 and Wayland programs get it through `XSession.c` and the
Wayland compositor.

### Clipboard

Native programs use `API/Source/Clipboard.h`, which keeps the contents in the
session's runtime directory. They are a text, a PNG picture, or both: Firefox
gives the address together with a copied picture. `XClipboard.c` and the Wayland
compositor copy them to and from Linux programs, up to 32 MiB each. Other formats
(HTML, JPEG, files) stay between the Linux programs of one display server.

Drag and drop works between Wayland programs. The Wayland compositor passes the
types, the chosen action and the data pipe between the two and draws the picture
of the source under the pointer. Nothing is dragged between Wayland, X11 and
native windows. Every Wayland client counts the objects the server makes for it
from `0xFF000000` without gaps, so offers are numbered per client; a gap ends
the client with "Invalid argument".

A screenshot is copied too. In the file manager, pasting a picture makes a file.
The list of copied files is kept apart (`files.clipboard`) and only the file
manager knows it; whichever came last, files or picture, replaces the other.

### Sticky keys

`Input/WM_StickyKeys.c` sits between the keyboard and the rest of the window
manager. When Ctrl, Shift, Alt or Meta is tapped, it holds back the release until
the next key or click, so every program, X11 and Wayland ones too, sees an
ordinary key combination. A second tap keeps the key until a third; for Meta the
second tap opens the start menu. A key that is held shows in a pill above the
taskbar. The login screen does not have this.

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
| `com.ImplusOS.filemanager`, `com.ImplusOS.taskmanager`, `com.ImplusOS.settings` | Native desktop applications |
| `com.ImplusOS.inputmethod` | Connects the window manager to Mozc |
| `com.ImplusOS.waylandcompositor` | Wayland server in a window |
| `com.ImplusOS.linuxapp` | Starts any Linux X11 program in a window |
| `com.ImplusOS.gtk3demo` | Starts GTK 3 programs on Wayland |
| `Terminal`, `BusyBox`, `FastFetch`, `Doom`, `Chromium`, `FireFox`, `Discord`, `Wine` | Launchers for Linux programs |
| `XdgOpen` | Opens files and links for Linux programs |
| `Translator` | Runs programs for the other CPU ([Compatibility Layers](Compat_Layers.md)) |

### File manager

- Deleted items go to `~/.local/share/Trash`, in the freedesktop.org layout.
  Shift+Delete deletes for good, after a question.
- The last 16 operations can be undone.
- ZIP files are made and read by a second process, started with
  `--archive <request file>`. A damaged file cannot take the window down with
  it. Names may be UTF-8 or Shift_JIS. ZIP64 and encryption are refused.
- Volumes are listed at the left and connected through the broker.
- "Connect to a server" mounts a folder at `/run/user/<uid>/net/<name>`.
  `FM_Remote.c` checks the address and starts `/usr/bin/remote-tool`
  (`Vendor/LinuxRuntime/remote-tool.sh`) as the user. The password goes through a
  pipe, never through an argument or the environment.
  - `sftp://` runs `sshfs`. The key of a new server is stored in
    `~/.ssh/known_hosts` without asking; a changed key is refused.
  - `smb://` runs `smbnetfs`, which shows the whole server. It hides errors at
    the top of a share, so the tool first mounts once with a log and reads the
    server's answer there; a wrong password must not look like an empty folder.
    `net/.smb/<name>/` holds the settings while connected. The file with the
    password exists only until the second mount is ready. `folder` in it names
    the folder to open. The port is always 445, and names are looked up only
    with DNS.
  - `nfs://[uid[.gid]@]host[:port]/export` starts our own [NFS client](#nfs)
    instead of the tool. It is connected when the folder appears in
    `/proc/mounts`; if the program ends first, its log says why.
- An encrypted folder is a `gocryptfs` directory: contents and names are
  encrypted, sizes and the number of files are not. Any folder with a
  `gocryptfs.conf` asks for the password when opened and is mounted under
  `net/` like a server, by the same tool; `net/.vault/<name>` holds its origin.
  The eject button locks it.
- Items on an encrypted disk, in an encrypted folder or on a server are deleted
  for good, after a question. The trash is in the home folder, so moving them there would leave a
  readable copy outside.
- Native applications do not follow symbolic links, so a connected folder must
  be a mount and not a link.
- "アドレスからダウンロード…" saves a file from an `https://` or `http://`
  address. Like ZIP, it runs in a second process, so a slow or hostile server
  cannot stop the window.

### NFS

`com.ImplusOS.nfs` is a native NFS version 3 client that serves the folder
through `/dev/fuse`. There is no NFS code in the kernel, and the usual user-space
clients need libraries we would otherwise not ship.

- It takes one launch argument with six lines: host, port, uid, gid, path and
  target. Native programs cannot be given open files, so a failure is written to
  `<target>.log`. The program stays until the folder is unmounted.
- The port mapper is asked for the ports, and 2049 is used if it does not answer.
- NFS 3 trusts the uid the client sends. Files are shown with the numbers from
  the server, except that the given uid and gid appear as the user's own. The
  request comes from a port below 1024, as servers ask by default.
- Writes are sent as `UNSTABLE` and kept, up to 4 MiB, until a `COMMIT` at flush
  or close. If the server was restarted in between, its verifier has changed and
  they are sent again.
- A deleted file that is still open is renamed to `.nfs…` and removed at close.
- Folder listings are cached for 3 seconds, so changes by others may show late.
- While a server does not answer, a request is repeated with the same number for
  one minute. Then the program gets an error.
- Not there: NFS 4, Kerberos, file locks, IPv6.

### HTTPS for native programs

`API/Source/Http.h` fetches an address, `API/Source/Tls.h` puts TLS 1.2 or 1.3 on
a connected socket. Both are linked only into programs that ask for them: add
`$(TLS_OBJS)` and `$(TLS_LIBS)` from `AppCommon.mk` as the file manager does.

- The server's certificate and name are always checked against
  `/etc/ssl/certs/ca-certificates.crt`. There is no switch to turn this off. A
  wrong clock therefore makes every connection fail.
- A redirect from `https` to `http` is refused, and so is an answer that ends
  before its announced length or without the closing message of TLS.
- Random numbers come from the kernel (`getrandom`).
- Only IPv4 works, because the C library has no IPv6 sockets.
- The library is not set up for threads. Use it from one thread per process.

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

- `UI.h` has windows, widgets, layout, modal dialogs and the drawing of buttons,
  input fields and menus. Take colours, font sizes, spacing and corner radii from
  `Theme.h`; when to use which is in the
  [design language](../Design/DesignLanguage.md).
- `TextFace.c` draws all text with FreeType from
  `Resource/Fonts/NotoSansJP-Variable.ttf` of the window manager, in the weights
  300, 400, 500 and 600. If that file is missing it uses the Regular font of the
  boot manager, without weights. The boot manager, the recovery environment and
  init read only the Regular font, because they use `stb_truetype`, which
  ignores variations and would show the thinnest weight. Linux programs get both.
- `FileKind.c` decides the kind, name and colour of a file for the file manager,
  the desktop and `XdgOpen`.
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

`poll()`, `select()`, `connect()`, `send()` and `recv()` wait with system call 301
and look again when it returns, instead of sleeping for fixed times.

`Library/Source/` (crypto, Unicode, UUIDs) is compiled into native programs and
into the kernel, so it must not depend on either.
