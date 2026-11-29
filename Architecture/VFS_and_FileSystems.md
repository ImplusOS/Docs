# VFS and Filesystems — ImplusOS

*Last reviewed: 2026-08-29 (post phase P2 of `Docs/Others/TODO_OS_Refactor.md`;
re-verified against `Kernel/Core/vfs/VFS.c` and `Kernel/Drivers/FileSystem/`).*

## 1. Overview

`Kernel/Core/vfs/VFS.c` is a thin, name-independent dispatch layer over a set of
mounted `vfs_driver_t` vtables. It does not know that FAT32, ISO9660, or exFAT
exist — it only knows about **prefixes** (path routing) and **media kinds**
(default-filesystem selection). Every real filesystem's code lives entirely
outside `VFS.c`, in `Kernel/Drivers/FileSystem/<Name>/`.

```
┌─────────────────────────────────────────────────────────────────┐
│  Syscall_File.c (open/read/write/...)                            │
└───────────────────────────┬───────────────────────────────────────┘
                             │ vfs_find_file() / vfs_read_at() / ...
┌───────────────────────────▼───────────────────────────────────────┐
│  Core/vfs/VFS.c                                                   │
│    g_vfs_drivers[16]  -- mounted vfs_driver_t table                │
│    vfs_resolve_candidates() -- longest-prefix-match + default-fs   │
└─────┬───────────────┬───────────────┬───────────────┬─────────────┘
      │ prefix=""     │ prefix=""     │ prefix="/dev"  │ prefix="/proc"
┌─────▼─────┐   ┌──────▼──────┐  ┌─────▼─────┐  ┌───────▼───────┐
│ FAT32     │   │ ISO9660     │  │ DevFS     │  │ ProcFS        │
│ VFS_Bridge│   │ VFS_Bridge  │  │ (pseudo)  │  │ (pseudo)      │
└─────┬─────┘   └──────┬──────┘  └───────────┘  └───────────────┘
      │ driver_manager_find()  │ driver_manager_find()
┌─────▼─────┐   ┌──────▼──────┐
│FAT32_Main │   │ISO9660_Main │   (loadable driver modules, .ELF)
│(driver_   │   │             │
│ module_   │   │             │
│ init())   │   │             │
└───────────┘   └─────────────┘
```

## 2. `vfs_driver_t` — the contract every filesystem implements

Defined in `Kernel/include/kernel/interfaces/vfs_types.h`:

```c
typedef enum {
    VFS_MEDIA_KIND_UNKNOWN = 0,
    VFS_MEDIA_KIND_OPTICAL,   /* read-only optical media (ISO9660) */
    VFS_MEDIA_KIND_DISK,      /* writable fixed/removable disk (FAT32, exFAT) */
    VFS_MEDIA_KIND_PSEUDO,    /* DevFS/TmpFS/ProcFS/EtcFS */
} vfs_media_kind_t;

typedef struct vfs_driver {
    const char *fs_type;      /* informational / vfs_set_default_fs(name) lookup only */
    const char *prefix;       /* mount point, "" for the catch-all root */
    vfs_media_kind_t media_kind;
    bool (*find_file)(const char *path, vfs_file_t *out_file);
    bool (*read_file)(vfs_file_t *file, uint8_t *buffer);
    bool (*write_file)(vfs_file_t *file, const uint8_t *buffer);
    bool (*read_at)(vfs_file_t *file, uint32_t offset, uint8_t *buffer, uint32_t size);
    bool (*write_at)(vfs_file_t *file, uint32_t offset, const uint8_t *buffer, uint32_t size);
    bool (*truncate)(vfs_file_t *file, uint32_t new_size);
    uint32_t (*get_file_size)(vfs_file_t *file);
    bool (*creat)(const char *path);
    bool (*mkdir)(const char *path);
    int32_t (*opendir)(const char *path);
    int32_t (*readdir)(int32_t handle, vfs_dirent_t *out_entry);
    int32_t (*closedir)(int32_t handle);
    bool (*close_file)(vfs_file_t *file);
    bool (*unlink)(const char *path);
    void (*list_root)(void);
    void (*set_case_sensitive)(bool enabled);   /* optional, may be NULL */
    bool (*get_case_sensitive)(void);           /* optional, may be NULL */
} vfs_driver_t;
```

A read-only filesystem (ISO9660, exFAT) simply sets `write_file`/`write_at`/
`truncate`/`creat`/`mkdir`/`unlink` to functions that return `false`
unconditionally — `VFS.c` never special-cases "read-only filesystems", it just
calls through the vtable and gets `false` back like any other failure.

## 3. Why `media_kind`, not `fs_type` string comparison

Before this refactor, `vfs_mount()` had a hardcoded
`if (strcmp(driver->fs_type, "iso9660") == 0)` to decide the boot-time default
filesystem — meaning `VFS.c` had to know ISO9660 existed by name. That is gone.
Boot-time default selection now goes through:

```c
bool vfs_set_default_fs_by_kind(vfs_media_kind_t kind);
```

which scans mounted drivers for the first one whose `media_kind` matches. See
`Kernel/Core/kernel_main.c`'s `all_fs_initialize()`:

```c
if (fat_ok)   vfs_mount("", fat32_vfs_get_driver());
if (exfat_ok) vfs_mount("", exfat_vfs_get_driver());
if (iso_ok)   vfs_mount("", iso9660_vfs_get_driver());

/* Optical media wins when present (LiveCD/installer boot); otherwise the
 * first mounted VFS_MEDIA_KIND_DISK driver (FAT32, since it's mounted
 * first above) is the default. */
if (iso_ok) {
    vfs_set_default_fs_by_kind(VFS_MEDIA_KIND_OPTICAL);
} else if (fat_ok || exfat_ok) {
    vfs_set_default_fs_by_kind(VFS_MEDIA_KIND_DISK);
}
```

`vfs_set_default_fs(const char *fs_type)` (the name-based version) still
exists for callers that already have a specific driver name in hand (a
POSIX-style `mount(2)`), but it never drives *internal* VFS policy anymore.

## 4. Path resolution: `vfs_resolve_candidates()`

`vfs_find_file`/`vfs_creat`/`vfs_mkdir`/`vfs_opendir`/`vfs_unlink` all used to
duplicate the same "longest matching mount-point prefix, then fall back to the
default filesystem" logic five times. It is now one shared helper:

```c
static int vfs_resolve_candidates(const char *path,
                                  const vfs_driver_t *out[VFS_MAX_CANDIDATES]);
```

which every one of those five functions calls, then just loops over the
returned candidate list trying each driver in order until one succeeds. This
also means a future filesystem operation only has to be written once against
`vfs_resolve_candidates()`, not copy-pasted a sixth time.

## 5. The Client/Server split is gone — writing a new filesystem driver

Before this refactor, adding a filesystem meant three files: the driver
implementation, a `*_Client.c` proxy (driver-module lookup), and a
`*_VFS_Adapter.c` (type conversion to `vfs_file_t`). That is now two:

1. **The driver itself**, `Kernel/Drivers/FileSystem/<Name>/<Name>_Main.c` —
   a normal loadable driver module (see `Docs/Architecture/
   Driver_Module_Guide.md`), exporting `driver_module_init()` and its own
   native file-handle type (e.g. `exFAT_FILE`).
2. **A `*_VFS_Bridge.c/.h`** in `Kernel/Drivers/Module/` — looks the driver
   module up once via `driver_manager_find(DEVICE_TYPE_FILESYSTEM, "...")`,
   lazily calls its `init()`, and converts between the driver's native
   handle type and `vfs_file_t`. This is the file that actually implements
   `vfs_driver_t` and that `kernel_main.c` mounts.

### Worked example: the smallest possible read-only bridge

This is the shape every bridge follows (trimmed from
`Kernel/Drivers/Module/exFAT_VFS_Bridge.c` — see that file for the complete,
buildable version with all fields wired up):

```c
#include "MyFS_VFS_Bridge.h"
#include "Drivers/FileSystem/MyFS/MyFS_Main.h"
#include "Drivers/Module/DriverBinary.h"
#include "Drivers/Module/DriverManager.h"
#include <stdlib.h>

static const myfs_driver_t *g_myfs_driver = NULL;
static uint8_t g_myfs_initialized = 0;

static bool myfs_ensure_initialized(void)
{
    const device_t *device =
        driver_manager_find(DEVICE_TYPE_FILESYSTEM, "MyFS_Driver.ELF");
    const myfs_driver_t *driver = device ? (const myfs_driver_t *)device->ops : NULL;
    if (!driver) { g_myfs_driver = NULL; g_myfs_initialized = 0; return false; }
    if (g_myfs_driver != driver) { g_myfs_driver = driver; g_myfs_initialized = 0; }
    if (g_myfs_initialized) return true;
    if (!g_myfs_driver->init || !g_myfs_driver->init()) return false;
    g_myfs_initialized = 1;
    return true;
}

bool myfs_init(void) { return myfs_ensure_initialized(); }

static bool myfs_vfs_find_file(const char *path, vfs_file_t *out_file)
{
    if (!myfs_ensure_initialized()) return false;
    MYFS_FILE *f = (MYFS_FILE *)malloc(sizeof(MYFS_FILE));
    if (!f) return false;
    if (!g_myfs_driver->find_file(path, f)) { free(f); return false; }
    out_file->internal_id = (uint64_t)f;
    out_file->size = f->size;
    out_file->driver_data = f;
    return true;
}

/* ... read_file/read_at/get_file_size/close_file the same shape;
 * write_file/write_at/truncate/creat/mkdir/unlink return false for a
 * read-only filesystem, exactly like ISO9660_VFS_Bridge.c/exFAT_VFS_
 * Bridge.c ... */

static const vfs_driver_t g_myfs_vfs_driver = {
    .fs_type = "myfs",
    .prefix = NULL,
    .media_kind = VFS_MEDIA_KIND_DISK,
    .find_file = myfs_vfs_find_file,
    /* ... */
};

const vfs_driver_t *myfs_vfs_get_driver(void) { return &g_myfs_vfs_driver; }
```

Then in `kernel_main.c`'s `all_fs_initialize()`:

```c
bool myfs_ok = myfs_init();
if (myfs_ok) vfs_mount("", myfs_vfs_get_driver());
```

That is the entire integration surface — `VFS.c` itself never needs to change.

## 6. exFAT — read-only implementation notes

`Kernel/Drivers/FileSystem/exFAT/exFAT_Main.c` implements the exFAT format
per the Microsoft "exFAT File System Specification" (2019-08-28), **read-only**
for now (`write_file`/`write_at`/`creat`/`mkdir`/`unlink`/`truncate` all return
`false`; see `Docs/Others/TODO_OS_Refactor.md` 6.3 for the staged-rollout
rationale). Key structural differences from FAT32:

- **Directory entries are 3-part sets**, not single 32-byte records: a
  `0x85` File Directory Entry, followed by exactly one `0xC0` Stream
  Extension (first cluster, size, the `NoFatChain` flag), followed by one or
  more `0xC1` File Name Entries (15 UTF-16LE characters each). See
  `exfat_scan_next()`.
- **`NoFatChain` optimization**: when a stream's data is contiguous, the
  formatter may skip maintaining its FAT chain entries entirely and just set
  a flag; `exfat_cursor_read_entry()`/`exfat_cluster_at_index()` branch on
  this to either walk the FAT (`exfat_fat_get_next_cluster()`) or compute the
  next cluster as `first_cluster + index` directly (O(1), no FAT reads at
  all).
- **No `.`/`..` entries** — unlike FAT12/16/32, exFAT directories never
  contain dot-entries, so `readdir()` needs no special-case filtering for
  them.
- Allocation Bitmap (`0x81`) and Up-case Table (`0x82`) entries exist in the
  spec but are not read by this implementation — they are only needed for
  free-space allocation (irrelevant to a read-only driver) and
  locale-correct case folding (this driver does plain ASCII
  case-insensitive comparison instead, consistent with how the rest of
  ImplusOS's path handling works).

## 7. VFS handle/mount table limits

| Table | Location | Size | Overflow behavior |
|---|---|---|---|
| Mounted filesystems | `VFS.c`'s `g_vfs_drivers[16]` | 16 | `vfs_mount()` returns `false` and logs via `debug_printf` |
| Open directory handles | `VFS.c`'s `g_vfs_directory_handles[32]` | 32 | `vfs_opendir()` returns `-1` (closes the underlying driver handle first) |

As of this refactor, 4 filesystems (FAT32, exFAT, ISO9660, plus whichever
pseudo-filesystems are mounted: DevFS, TmpFS, ProcFS, EtcFS) use 7–8 of the 16
mount slots at boot, leaving headroom for a POSIX-style runtime `mount(2)`.

## 8. File timestamps

Until 2026-11 no filesystem kept times: the Linux layer filled `st_atime`,
`st_mtime` and `st_ctime` with the current time for every node, so every file
looked modified each time it was looked at. Wine compares `wine.inf`'s mtime
with the one it stored in its prefix and re-ran the whole prefix update (about
two minutes) on every start; caches keyed on mtimes (fontconfig, GTK's icon
cache) never validated.

Times are now asked of the filesystem through two optional hooks
(`Kernel/include/kernel/interfaces/vfs_times.h` has the types):

```c
bool (*get_times)(const char *path, vfs_file_t *file, vfs_times_t *out);
bool (*set_times)(const char *path, vfs_file_t *file,
                  const vfs_timespec_t *atime, const vfs_timespec_t *mtime);
```

`file`, when given, is a file `find_file()` returned (stat of a path that is a
file, or fstat); otherwise `path` names any node, directories and symlinks
included. `vfs_times_t` holds atime, mtime, ctime and, when
`VFS_TIMES_HAS_BTIME` is set, a creation time (statx `STATX_BTIME`).
`vfs_get_times()` always answers: with the **boot time** when no filesystem
records times for the node. That is the right answer for generated content
(`/proc`, `/sys`, `/dev`) and for objects with no file behind them (sockets,
pipes, memfds), and it never moves.

| Filesystem | Where the times come from |
|---|---|
| tmpfs (`/tmp`, `/run`, `/var`, `/dev/shm`) | kept per slot, as Linux's tmpfs keeps them on an inode: creating a node sets all four; a write or truncate sets mtime+ctime; chmod and unlinking an open file set ctime; adding or removing a name sets the directory's mtime+ctime; the first read after a change sets atime (relatime). The four mount roots keep theirs in a small table. A directory that exists only because something was created under it has no times (boot time) until `utimensat()` records it. |
| UDF (the LiveCD) | the File Entry's access / modification / attribute times; an Extended File Entry adds the creation time |
| ISO9660 (fallback for the LiveCD) | the directory record's recording date, for all three; the root's comes from the PVD |
| FAT32 | the directory entry: write time (mtime = ctime), access date, creation time. The driver stamps them on create, on every content change (at most one extra entry write per 2 s FAT step per open file), and on the parent directory's entry when a name is added or removed. Stored as UTC. Needs `driver_api_timer_t.realtime_ns` (driver API 2.4). |
| EtcFS | boot time; `resolv.conf`'s mtime is the moment the nameserver it names last changed, which is how glibc's resolver notices a new DHCP lease |

`set_times` is implemented by tmpfs and FAT32. `utimensat(2)` (and futimens,
and the i386 `utime`/`utimes`/`futimesat` the front end forwards to it)
honours `UTIME_NOW`/`UTIME_OMIT`, returns `ENOENT` for a missing path and
`EROFS` for a node on media that cannot store times. `rename()`, which the VFS
implements as copy + unlink, and `link()`, a copy, carry the source's atime and
mtime over to the new name.

Filesystem modules see the same pair as `fs_module_ops_t::get_times` /
`::set_times` (a `void *handle` in place of the `vfs_file_t`);
`FS_VFS_Bridge.c` routes them.

Native programs read them with `file_get_info(path, &info, want)`
(SYSCALL_FILE_GET_INFO, 281; `Userland/API/Source/File.h`): the four times,
the stored permission bits, a symlink's target and, with
`FILE_INFO_WANT_WRITABLE`, whether a directory takes new files
(`vfs_dir_is_writable()`). It asks `vfs_get_times()` by path and never has a
filesystem look the node up as a file, so unlike the native `file_stat()` --
and the Linux `stat()`, see the note below -- it allocates nothing on UDF,
ISO9660, FAT32 or EtcFS. The file manager calls it once per directory entry.

The native `file_dirent_t` (`file_readdir()`) is the kernel's
`vfs_dirent_t` byte for byte: `name[256]`, `is_dir`, `size`. It used to be a
FAT-style record whose `attributes` byte the kernel never wrote, so callers
that tested `attributes & 0x10` for "directory" -- the libc's `readdir()`
`d_type` among them -- read whatever their stack held.

Known leak, not fixed: the Linux `stat()` path (`linux_fill_stat_for_path()`)
and the native `file_stat()` call `vfs_find_file()` and never close what it
returns. On the filesystem modules the bridge allocates an `fs_open_t` plus a
handle per lookup (about 3 KiB for UDF; EtcFS 4 KiB). Closing it blindly is
not a fix: tmpfs `close_file` decrements an open count that a lookup never
incremented.

## 9. Permission bits

Modes are stored only where a filesystem keeps them: tmpfs, per slot. Two
optional hooks carry them:

```c
bool    (*set_mode)(const char *path, uint32_t mode);
int32_t (*get_mode)(const char *path, vfs_file_t *file);
```

The VFS create hooks take no mode, so `open(O_CREAT)`, `mkdir()` and
`chmod()` apply theirs with `set_mode()` once the node exists. `get_mode()`
answers for an open file (`file`, which `fstat()` has) or a path; `-1` means
"no mode stored here", and the caller then picks a default.
`vfs_get_mode(path)` and `vfs_get_file_mode(file)` are the two entry points.

| Asked through | Stored mode | Default when none is stored |
|---|---|---|
| `stat()` of a file | `vfs_get_mode(path)` | 0644 |
| `fstat()` of a file | `vfs_get_file_mode(&vf)` | 0644 when the descriptor or the filesystem can write, else 0444 |
| `stat()` / `fstat()` of a directory | `vfs_get_mode(path)` | 0755 |

`fstat()` used to take a file's mode from how the **descriptor** was opened
(`writable ? 0644 : 0444`). That broke every `DeleteFile()` under Wine.
wineserver opens a file read-only to delete it (`FILE_DELETE_ON_CLOSE`),
`fstat()`s the descriptor, and refuses with `STATUS_CANNOT_DELETE` when no
write bit is set. The resulting `ERROR_ACCESS_DENIED` is what NSIS
installers report as "Can't initialize plug-ins directory": their `$PLUGINSDIR`
is a `GetTempFileName()` file, deleted and then recreated as a directory.

No umask is applied: `umask()` reports 022 and stores nothing, so a node
gets exactly the mode its creator asked for.

## 10. tmpfs file storage

tmpfs (`Core/vfs/TmpFS.c`; `/tmp`, `/run`, `/var`, `/dev/shm`) keeps each
file's bytes in one of two places:

- **The kernel heap**, for files under 64 KiB (`TMPFS_PAGE_BACKED_MIN`).
- **A table of 64 KiB page runs** (`TMPFS_CHUNK`) for larger files. A file
  that crosses 64 KiB moves from the heap into its first chunk.

Growing a file allocates more chunks and copies nothing. A file mapped
`MAP_SHARED` moves into a shared-memory object instead (`tmpfs_share_mapping()`)
and back into chunks when a write grows it past the object.

Large files used to be one physically contiguous run, grown by a quarter
with a copy each time. Growing a file meant finding a free run 1.25 times
its size while the old run was still held. Once free memory was fragmented,
no file in `/tmp` could pass about 230 MB, and a `dd` there failed with an
I/O error. Steam's update could not write `libcef.dll` (about 330 MB) into
the Wine prefix in `/tmp/wine`, and stopped with "Failed to unzip item".

Closing the last open fd still gives back the growth slack: whole chunks
past the file's size are freed (`tmpfs_trim_locked()`).

`Core/vfs/Tests/run.sh` builds the real `TmpFS.c` on the host, against
stand-ins in `Tests/stub/`. It mirrors random writes in a plain buffer and
compares after every step. The operations include writes across chunk
boundaries and past the end, truncates, last closes, `MAP_SHARED` moves and
an allocation that fails part-way. It finally checks that no page run is
still allocated after every file is unlinked.
