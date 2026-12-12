# VFS and Filesystems — ImplusOS

*Last reviewed: 2026-08-29 (post phase P2 of `Docs/Others/TODO_OS_Refactor.md`;
re-verified against `Kernel/Source/Core/vfs/VFS.c` and `Kernel/Source/Drivers/FileSystem/`).*

## 1. Overview

`Kernel/Source/Core/vfs/VFS.c` is a thin, name-independent dispatch layer over a set of
mounted `vfs_driver_t` vtables. It does not know that FAT32, ISO9660, or exFAT
exist — it only knows about **prefixes** (path routing) and **media kinds**
(default-filesystem selection). Every real filesystem's code lives entirely
outside `VFS.c`, in `Kernel/Source/Drivers/FileSystem/<Name>/`.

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

Defined in `Kernel/Source/include/kernel/interfaces/vfs_types.h`:

```c
typedef enum {
    VFS_MEDIA_KIND_UNKNOWN = 0,
    VFS_MEDIA_KIND_OPTICAL,   /* read-only optical media (ISO9660) */
    VFS_MEDIA_KIND_DISK,      /* writable fixed/removable disk (FAT32, exFAT) */
    VFS_MEDIA_KIND_PSEUDO,    /* DevFS/TmpFS/ProcFS/SysFS */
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
`Kernel/Source/Core/kernel_main.c`'s `all_fs_initialize()`:

```c
if (fat_ok)   vfs_mount("", fat32_vfs_get_driver());
if (exfat_ok) vfs_mount("", exfat_vfs_get_driver());
if (iso_ok)   vfs_mount("", iso9660_vfs_get_driver());

/* Optical media wins when present (an ISO9660/UDF disc); otherwise the
 * first mounted VFS_MEDIA_KIND_DISK driver (FAT32, since it's mounted
 * first above) is the default -- which is how the LiveCD and the install
 * media boot, both being FAT32 disk images (§11). */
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

The prefix-mounted driver is tried first but is not the only candidate: the
default filesystem and the catch-alls follow, so a pseudo filesystem mounted
at a prefix cannot hide the boot medium's files under that prefix.

**Overlay mounts.** `vfs_mount_overlay(prefix, driver)` mounts a writable
layer over what the medium already has there. `/etc` is one: tmpfs
(`VFS_Pseudo.c`) over `Userland/RootFS/etc` and the Linux runtime's `/etc` on
the medium. Lookups fall through as for any prefix mount; files created at
run time (the DHCP client's `resolv.conf`, `hosts`) land in tmpfs and shadow
the medium's copies; and `vfs_opendir()` of a directory both layers have
lists it through every layer, top to bottom (`VFS_DIR_LAYERS_MAX` 4), skipping
a name an upper layer already gave (asked with its `get_mode`). The kernel
generates no `/etc` file -- EtcFS, which synthesised `hosts` and `resolv.conf`
from the static address and the kernel DHCP client, is gone.

## 5. The Client/Server split is gone — writing a new filesystem driver

Before this refactor, adding a filesystem meant three files: the driver
implementation, a `*_Client.c` proxy (driver-module lookup), and a
`*_VFS_Adapter.c` (type conversion to `vfs_file_t`). That is now two:

1. **The driver itself**, `Kernel/Source/Drivers/FileSystem/<Name>/<Name>_Main.c` —
   a normal loadable driver module (see `Docs/Architecture/
   Driver_Module_Guide.md`), exporting `driver_module_init()` and its own
   native file-handle type (e.g. `exFAT_FILE`).
2. **A `*_VFS_Bridge.c/.h`** in `Kernel/Source/Drivers/Module/` — looks the driver
   module up once via `driver_manager_find(DEVICE_TYPE_FILESYSTEM, "...")`,
   lazily calls its `init()`, and converts between the driver's native
   handle type and `vfs_file_t`. This is the file that actually implements
   `vfs_driver_t` and that `kernel_main.c` mounts.

### Worked example: the smallest possible read-only bridge

This is the shape every bridge follows (trimmed from
`Kernel/Source/Drivers/Module/exFAT_VFS_Bridge.c` — see that file for the complete,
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

`Kernel/Source/Drivers/FileSystem/exFAT/exFAT_Main.c` implements the exFAT format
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

As of 2026-12, the filesystem modules that load (one catch-all mount each:
UDF, ISO9660, FAT32, exFAT when built) and the pseudo-filesystem mounts (SysFS
`/sys`, DevFS `/dev`, tmpfs at `/dev/shm`, `/tmp`, `/run`, `/var` and `/etc`,
ProcFS `/proc`) use 11–12 of the 16 mount slots at boot, leaving headroom for a POSIX-style runtime `mount(2)`.

## 8. File timestamps

Until 2026-11 no filesystem kept times: the Linux layer filled `st_atime`,
`st_mtime` and `st_ctime` with the current time for every node, so every file
looked modified each time it was looked at. Wine compares `wine.inf`'s mtime
with the one it stored in its prefix and re-ran the whole prefix update (about
two minutes) on every start; caches keyed on mtimes (fontconfig, GTK's icon
cache) never validated.

Times are now asked of the filesystem through two optional hooks
(`Kernel/Source/include/kernel/interfaces/vfs_times.h` has the types):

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
| tmpfs (`/tmp`, `/run`, `/var`, `/dev/shm`, the `/etc` overlay) | kept per slot, as Linux's tmpfs keeps them on an inode: creating a node sets all four; a write or truncate sets mtime+ctime; chmod and unlinking an open file set ctime; adding or removing a name sets the directory's mtime+ctime; the first read after a change sets atime (relatime). The four mount roots keep theirs in a small table. A directory that exists only because something was created under it has no times (boot time) until `utimensat()` records it. |
| UDF (optical discs) | the File Entry's access / modification / attribute times; an Extended File Entry adds the creation time |
| ISO9660 (optical discs) | the directory record's recording date, for all three; the root's comes from the PVD |
| FAT32 | the directory entry: write time (mtime = ctime), access date, creation time. The driver stamps them on create, on every content change (at most one extra entry write per 2 s FAT step per open file), and on the parent directory's entry when a name is added or removed. Stored as UTC. Needs `driver_api_timer_t.realtime_ns` (driver API 2.4). |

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
ISO9660 or FAT32. The file manager calls it once per directory entry.

The native `file_dirent_t` (`file_readdir()`) is the kernel's
`vfs_dirent_t` byte for byte: `name[256]`, `is_dir`, `size`. It used to be a
FAT-style record whose `attributes` byte the kernel never wrote, so callers
that tested `attributes & 0x10` for "directory" -- the libc's `readdir()`
`d_type` among them -- read whatever their stack held.

Known leak, not fixed: the Linux `stat()` path (`linux_fill_stat_for_path()`)
and the native `file_stat()` call `vfs_find_file()` and never close what it
returns. On the filesystem modules the bridge allocates an `fs_open_t` plus a
handle per lookup (about 3 KiB for UDF). Closing it blindly is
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
| `stat()` of a file | `vfs_get_mode(path)` | 0755 on disks and discs (FAT32, exFAT, ISO9660, UDF), 0644 elsewhere |
| `fstat()` of a file | `vfs_get_file_mode(&vf)` | the same, without the write bits when neither the descriptor nor the filesystem can write |
| `stat()` / `fstat()` of a directory | `vfs_get_mode(path)` | 0755 |

`fstat()` used to take a file's mode from how the **descriptor** was opened
(`writable ? 0644 : 0444`). That broke every `DeleteFile()` under Wine.
wineserver opens a file read-only to delete it (`FILE_DELETE_ON_CLOSE`),
`fstat()`s the descriptor, and refuses with `STATUS_CANNOT_DELETE` when no
write bit is set. The resulting `ERROR_ACCESS_DENIED` is what NSIS
installers report as "Can't initialize plug-ins directory": their `$PLUGINSDIR`
is a `GetTempFileName()` file, deleted and then recreated as a directory.

Everything on FAT32 being executable is what Linux's vfat does too. The
users' folders are there, and a `chmod()` there changes nothing, so a program
that installs another one and looks for its x bit -- Discord's launcher --
would not start it.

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

## 11. The boot medium is FAT32

The LiveCD and the install media (`make image_livecd` / `make image`) are
GPT disk images, `Image/ImplusOS-$(ARCH)-{LiveCD,InstallMedia}.img`, with one
FAT32 EFI System Partition at LBA 2048 that holds the whole tree: the UEFI
loader in `EFI/BOOT/`, the kernel, the drivers, the userland and the Linux
runtime. `Tools/fat_image.py build` makes them with mtools (`mformat`, then
one `mcopy` of the staged tree, so every file is one contiguous run) and
`Tools/fat_image.py verify` (`make verify_image`) checks the GPT, the FAT,
every directory and every cluster chain. They replaced ISO9660 + UDF
bridge ISOs; there is no El Torito catalog and no BIOS boot code, so the
images boot through UEFI only. The ISO9660 and UDF drivers stay, for discs.

The firmware finds the loader through its own FAT driver, the boot manager
reads the kernel and modules through `EFI_SIMPLE_FILE_SYSTEM_PROTOCOL` and
passes the ESP's start in `BOOT_INFO.PartitionStartLBA`, and the kernel
mounts the same partition with the FAT32 module as the writable root (the
DISK branch of the default-root choice, as on an installed disk). What
follows from the root being FAT32 instead of read-only optical media:

- **Names keep their case.** VFAT stores a valid 8.3 name whose base and
  extension are each all lower case (`bin`, `libglx.so`) as a bare short
  entry and records the case in the NT flags (entry byte 12: 0x08 base,
  0x10 extension); mtools does so for every such name. The driver applies
  the flags when it reads a name and sets them when it creates one; a name
  with mixed case in either part (`Makefile`, `ReadMe.TXT`) gets long-name
  slots. Lookups stay case-insensitive. (Directory listings of long names
  used to come back empty: `_fat32_readdir()` cleared the assembled long
  name before copying it out.) Long names are read as ASCII, so the image
  tool refuses non-ASCII names rather than writing names the kernel would
  garble.
- **Reads cost O(1) FAT lookups.** `fat32_read_at()` used to walk the
  cluster chain from the first cluster on every call. A `FAT32_FILE` now
  remembers the contiguous prefix of its chain (`run_clusters`) and where
  the last read ended (`hint_index`/`hint_cluster`); a FAT sector read to
  confirm one link confirms every following link it covers. All of it is
  dropped when the driver's chain generation moves, which happens when a
  link in an existing chain changes or a cluster is freed.
- **Writes go down in large pieces.** Writing to the disk ran at under
  2 MB/s, and a Wine prefix (several hundred MiB of DLLs) took over ten
  minutes to create. Two things multiplied the disk writes. The Linux
  compat layer's `write()` copied the data in through a 512-byte stack
  chunk and called `syscall_file_write()` once per chunk; `pwrite`,
  `writev` and the native write did the same with 4 KiB. On FAT32 each
  512-byte piece is a read-modify-write of a whole 4 KiB cluster. The data
  is now copied into a pool of 64 KiB bounce buffers
  (`syscall_io_bounce_get()`, `Core/syscall/Syscall_File.c`), falling back
  to the stack chunk only when all 16 are in use. The copy still happens
  before any filesystem or block lock is taken, so a fault on the user
  buffer cannot come back into the filesystem through a file-backed mapping
  while those locks are held. The driver also grew a file one cluster at a
  time: mark it EOC in each FAT, zero it, store FSInfo, link the old last
  cluster in each FAT, which is six synchronous writes per 4 KiB, after a
  walk of the whole chain to find its end.
  `fat32_ensure_cluster_count()` now takes runs of free clusters and
  writes each FAT sector a run touches once per FAT copy. It zeroes a run
  in multi-cluster writes, and skips clusters the pending write covers
  whole. It stores FSInfo once per call and finds the end of the chain
  through the handle's position cache. A write that fails after growing
  the file takes the growth back, so clusters that were never zeroed are
  not left in the file. `dd` of 200 MB into `/home` under HVF went from
  1.8 MB/s to about 150 MB/s.
- **What a write costs does not depend on how long the file is.** Growing a
  file left the handle's position at the new last cluster, while the write
  starts some clusters before it, so every append of more than one cluster
  walked the chain from the first one: 5 MB/s at 2 GiB, and falling. The
  position now stays where the write starts, writes learn the contiguous
  prefix (`run_clusters`) as reads do, and a chain is freed a FAT sector at a
  time instead of four disk accesses per cluster. Filling an 8 GiB volume runs
  at about 145 MB/s from the first file to the last byte. Reads also no
  longer mark a handle up to date while the position the write path keeps is
  from before another handle's truncate; such a write could go into a cluster
  that had since been given to another file.
- **Free space is known.** `get_space` (`fs_module_ops_t`, `vfs_driver_t`;
  FAT32, ext and tmpfs have it) gives a volume's size and free bytes, on
  FAT32 from FSInfo's count, which every allocation keeps current, or counted
  from the FAT when a volume comes without one. `statfs(2)` reports it for
  the filesystem that holds the path (it used to report free memory for
  every path), and a write or a truncate that fails while less is free than
  it needed is ENOSPC, not EIO. `f_type` stays tmpfs's everywhere, because
  Wine tells Windows programs the name and some of them refuse to install on
  FAT. The last two clusters of a volume are used now; the allocator stopped
  short of them.
- **How much there is.** `IMAGE_FREE_MB` (Makefile) is what the build leaves
  free: 8 GiB on arm64, whose image has Steam (1.4 GiB of Wine prefix and
  1.7 GiB of Steam before the first game), 4 GiB on x86_64, whose image is
  meant to fit an 8 GB stick. The image file is sparse.
- **Mapped file pages are still shared between processes.** FileMap's page
  cache (§ "Shared page cache" in `Core/memory/FileMap.c`, arm64) used to
  take only OPTICAL files, because those cannot change. It takes DISK files
  too: the VFS reports every write, truncate, creat over an existing file,
  unlink and rename (`vfs_set_content_watch()`), and FileMap drops that
  file's cached pages and moves its generation, so a fault that read the
  old bytes does not enter them. Without this, an `unlink` and a new file
  given the same directory entry (FAT32's file id) would have been served
  the old file's pages.
- **Writable `MAP_SHARED` mappings share their pages too**, and are written
  back to the file (`Core/memory/SharedFile.c`; Compat_Layers.md §6.10).
  While a file is mapped that way its newest bytes are in those pages, so
  `vfs_read_at()`, `vfs_write_at()` and `vfs_truncate()` go through them
  (`vfs_mapped_files_t`); a filesystem module notices nothing of it.
- **The kernel log goes to `/Kernel.log` on the medium.** It is written
  from the in-RAM ring a chunk at a time, by one CPU at a time, when a line
  ends or 4 KiB are pending -- not one disk write per character -- and at
  `OS_CONFIG_LOG_FILE_MAX_BYTES` it moves to `/Kernel.log.old`. Under QEMU
  the image file is written; `QEMU_BOOT_SNAPSHOT=1` keeps it unchanged.
- **`mkdir` of an existing directory fails with EEXIST.** It used to be
  EIO, which a read-only root never exposed; Chromium's crashpad, creating
  `Crash Reports/new` in a writable profile, gave up on it and aborted the
  browser. A missing parent is ENOENT.
- **Symbolic links are "XSym" files.** FAT has no links, but the users'
  folders live on this disk (`/home/<user>`, see Userland_Specification
  §2), and what Linux programs keep there needs them: Chromium's and
  Electron's profile lock (`SingletonLock`/`SingletonSocket`/
  `SingletonCookie`) is three symlinks -- the browser exits ("Failed to
  create a ProcessSingleton") without them -- and a Wine prefix's drive
  letters (`dosdevices/c:`) are links. `fat32_symlink()` writes a link as
  the Minshall+French format Linux's CIFS client and macOS's SMB client
  use ("mfsymlinks"): a regular file of exactly 1067 bytes,
  `XSym\n<length, 4 digits>\n<md5 of the target, hex>\n<target>\n`, padded
  with spaces. `fat32_readlink()` reports a file as a link only when the
  size, the header, the length and the MD5 all agree, so an ordinary
  1067-byte file stays a file. The link is the file's directory entry: a
  rename or unlink acts on the link, as POSIX wants; following it is the
  Linux compat layer's job (it follows links under `/tmp`, `/run`, `/var`,
  `/dev/shm`, `/mnt` and `/home`), and `lstat` sees `S_IFLNK`. Names a
  link may have are FAT's (no `:` -- a Wine drive letter `c:` is stored
  under its long name like any other). Because the module now has
  `symlink`, `vfs_dir_takes_symlinks()` -- `file_get_info(...,
  FILE_INFO_WANT_LINKS)` -- answers yes on the boot disk, and the
  launchers keep profiles in the user's home (`session_profile_env()`,
  `Userland/API/Source/Session.h`).
- **rename and rmdir.** `fat32_rename()` moves a file or a directory to a
  new name and/or directory: it writes the new entry (keeping the old
  one's times and first cluster) before it removes the old one, replaces an
  existing file or empty directory at the destination (EISDIR / ENOTDIR /
  ENOTEMPTY otherwise, EINVAL for a directory moved into itself), points a
  moved directory's `..` at its new parent, and moves every open handle of
  the renamed entry with it (handles are kept in a list for that), so a
  file renamed while open -- Chromium's and Discord's way of replacing
  files -- keeps reading and writing the right entry. `unlink` removes an
  empty directory too (rmdir). `vfs_rename()` hands a rename only to the
  filesystem that owns both paths, so the catch-all root no longer claims a
  move from `/home` into `/tmp`.
- **Removed while open.** As on POSIX, a file that is unlinked, or
  replaced by a rename, while it is still open lives on until its last
  handle closes. Its directory entry goes at once, but its handles become
  orphans (`FAT32_FILE.orphan`): they keep reading, writing, growing and
  truncating the clusters, never write the old directory slot (a new file
  may already own it), and the last one frees the chain in
  `fat32_handle_release()`. Before this the chain was freed immediately, and
  a browser profile -- SQLite journals, LevelDB logs, `Preferences` saved by
  rename -- went on writing through those handles into clusters that had
  been given to other files: cross-linked system files, truncated chains,
  and a Chromium that crashed on the next boot. Several handles on one file
  also stay in step now: whatever one of them writes to the entry (size,
  first cluster) is copied to the others, so a second handle no longer
  allocates its own chain for a file another handle has just grown from
  empty. A chain position a handle learnt is dropped when the chain
  generation moves, before a truncate can start from it.
- **Identity.** FAT has no inode numbers, so a file is known by its
  directory slot (`st_ino`, and the key under which FileMap shares a file's
  mapped pages). Unchecked, that name moves: a rename gives an open file
  another one, and the file that takes the old slot gets the one it had.
  `FAT32_FILE.ident` keeps the number a file had when it was opened for as
  long as it is open, and a file that comes to a slot whose number is still
  in use gets a fresh one. When the last handle holding such a number
  closes, the driver says so (`fs_module_ops_t.release_id`) and the bridge
  reports it as changed (`vfs_note_content_changed()`), which drops pages
  cached under it. Before this, a program that replaced a mapped DLL by
  rename, as Steam's updater does, could be given the old file's pages.
- **Lookups are released.** Every `find_file()` through the module bridge
  allocates a handle, and on FAT32 that handle is on the open-handle list
  until it is released, so a probe that never gave its lookup back would
  keep a deleted file's clusters allocated forever. `stat`, `access`,
  `chdir`, `rmdir`, `symlink`, `link`, the native stat syscall, exec's
  script and existence probes and `vfs_creat_excl()` therefore end with
  `vfs_release_lookup()` -- the driver's optional `release_lookup` hook,
  which only the bridge and procfs (whose lookups allocate) provide.
  `vfs_close_file()` would not do: on devfs it releases the pty or DRM
  state of the real open the lookup shares a node with.
- `/var`, `/tmp`, `/run` and the `/etc` overlay stay tmpfs: per-boot state
  does not belong on the medium. What should last -- the accounts
  (`/home/.users.db`) and the users' folders -- lives under `/home` on the
  disk.

`Drivers/FileSystem/FAT32/Tests/run.sh` builds an image with
`Tools/fat_image.py` from a fixture tree and runs the real `FAT32_Main.c`
against it on the host. It checks listed name case and lookups, reads at
every kind of offset against the fixture, and the number of FAT reads a
sequential read takes. It also checks the case of names the driver creates,
reads of fragmented and truncated-then-regrown files through a handle with
stale positions, renames (files and directories, across directories, over
existing names, case-only, with handles open), XSym links (round trip,
damaged checksum, a 1067-byte file that is not a link) and open files
(unlinked or renamed over while open and then written, grown and truncated
while other files take free clusters; two handles on one file; `creat`
over an open file; a stale chain position after another handle's
truncate, with and without a read in between), the disk writes an append
costs (at most 10 per 64 KiB), the FAT reads an append and a write at any
offset cost in files of 20 MiB, in one run and split, and the writes a delete
costs, the free space reported against the FAT itself down to a full volume,
and zeros wherever a write past the end does not reach, on clusters a deleted
file left its bytes in. Last come `fat_image.py verify` and `fsck.fat -n`
on the image after the driver's writes.

## 12. ext2/3/4 volumes under `/mnt`

`Drivers/FileSystem/ExtFS` (`ExtFS_Driver.ELF`, preloaded like every module
under `Kernel/Driver/`) reads and writes ext2, ext3 and ext4 volumes on any
disk. It is a filesystem module like FAT32 (`fs_module_ops_t`), with one
difference: it sets `mount_prefix = "/mnt"`, so the bridge mounts it at
`/mnt` instead of the catch-all root, and it has no `probe_media`, so the
block layer never takes an ext volume for the boot medium. (The images
stage an empty `/mnt` directory so that `/` lists it.)

**Finding volumes.** The first path under `/mnt` makes the driver scan every
disk the kernel knows (`disk_get_info()` numbering, through the driver API
2.7 `disk` table: `disk_read_on()` / `disk_write_on()`, which go through the
block cache and the disk lock exactly as the boot disk's I/O does). Each
disk is tried whole, then through its partition table: GPT (behind a
protective MBR), or MBR primaries plus the logical partitions of an
extended partition (numbered from 5, as Linux does). Table LBAs are scaled
by the disk's logical sector size, so 4Kn disks work. A volume appears as
`/mnt/<label>` (characters other than letters, digits and `-_.` become `_`),
or `/mnt/disk<D>p<P>` (`disk<D>` for a whole-disk volume) when the label is
empty, unusable or already taken; at most 8 volumes. Listing `/mnt` lists
them. The scan runs once: the kernel's own disk list is fixed after its
first scan, so a disk attached later is not seen until the next boot.
The serial log has one line per volume and a summary:

```
[extfs] data: ext4, 262144 blocks of 1024 bytes, read-write, at /mnt/data
[extfs] 2 disk(s) scanned, 2 ext2/3/4 volume(s) under /mnt
```

**What is read.** Block sizes 1–64 KiB; 128-byte and larger inodes; block
maps (direct, single, double, triple indirect) and extent trees of any
depth (unwritten extents read as zeros); hashed directories (`dir_index`,
2 or 3 levels with `large_dir`, legacy / half-MD4 / TEA hashes, signed and
unsigned) with a linear fallback when an index is damaged; inline data
(`inline_data`, files and directories); `64bit`, `flex_bg`, `meta_bg`,
`uninit_bg`/`gdt_csum`, `huge_file`, timestamps with nanoseconds and the
extra epoch bits (to 2446); fast and slow symlinks. With `metadata_csum`
every superblock, group descriptor, inode, extent block, directory block
and bitmap checksum is verified (crc32c, `metadata_csum_seed` honoured).
A group whose bitmap fails its checksum is neither allocated from nor
freed into -- its blocks stay allocated, for e2fsck to give back -- rather
than have a fresh checksum written over the damage.

**Mount-time recovery.** A volume whose journal needs recovery (`RECOVER`)
has the JBD2 log replayed before anything else is read: descriptor, revoke
and commit blocks; v1/v2/v3 tags, 32- or 64-bit block numbers; escaped
blocks; uncommitted transactions are ignored, revoked blocks are not
written back. Then the orphan list (`s_last_orphan`, chained through
`i_dtime`) is processed: files that were unlinked while open when the
machine went down are freed or truncated.

**What is written.** Creating, writing (sparse writes leave holes),
truncating, unlinking files; mkdir and rmdir; rename with Linux semantics
(over an existing file or empty directory, across directories, `..`
fixed up, EINVAL for a directory into itself); symlinks; chmod; utimensat.
New files get extents on extent volumes and block maps on ext2/3; growing
directories are converted to hashed ones and their index blocks split as
Linux does. Allocation keeps each file's blocks together (goal = the block
after its last one) and keeps every count, bitmap, checksum and flag that
`e2fsck -f` checks. A file unlinked while it is open (`open()` → `open`
hook) stays readable and writable until the last close; it is on the
orphan list meanwhile, so a crash frees it at the next mount. New nodes
take their owner from the directory they are made in (the VFS has no
`chown`); xattr blocks (ACLs, SELinux labels) are kept, and released with
the inode.

What it does not do: new writes are not journaled (a journal is replayed
but never written), so the first write clears the superblock's clean flag
and `sync(2)` / `syncfs(2)` / shutdown / reboot (`vfs_sync()`) sets it
again -- a volume left dirty by a crash is consistent up to the operation
in flight, and `e2fsck` will say what that left. `fsync(2)` writes nothing
extra: writes already go straight to the disk.

**Read-only cases.** The volume mounts read-only when the disk is
read-only, when it has incompatible features the driver reads but does not
write (encryption, casefold, `ea_inode`, MMP, ...), read-only-compatible
features it does not maintain (`bigalloc`, `quota`, `project`, `verity`,
`shared_blocks`, ...), the superblock's error flag is set, or the
superblock checksum does not match -- each with a log line saying why. An
incompatible feature the driver does not know at all (compression,
`dirdata`, a journal on a separate device) means it does not mount. Single
inodes refuse writes when they are inline, encrypted, verity, compressed,
immutable, `EA_INODE`, casefolded or flagged `HUGE_FILE`.

**VFS limits that show through.** Offsets and sizes in `vfs_read_at` /
`vfs_write_at` are 32-bit, so files are reachable up to 4 GiB (a larger file
reports 4 GiB - 1). There are no hard links (`link(2)` has no VFS hook; existing
ones read fine and unlinking keeps the count right), no `chown` and no
extended attributes.

**Kernel pieces added for it.** Driver API 2.7 (`driver_api_disk_t`:
`count`, `info`, `read`, `write` for any disk, in 512-byte units);
`fs_module_ops_t` gained `mount_prefix`, `open`, `symlink`, `readlink`,
`set_mode`, `get_mode`, `rename`, `creat_excl` and `sync` (the bridge fills
the matching `vfs_driver_t` hooks only when a module has them, so the VFS
still knows which filesystems take symlinks); `vfs_driver_t::sync` and
`vfs_sync()`; `vfs_set_default_fs_by_kind()` only picks catch-all mounts,
so a prefix-mounted disk filesystem never becomes the root; `/mnt` is one
of the Linux layer's symlink roots (`linux_path_may_hold_links()`), so
Linux programs follow links on ext volumes.

**Trying it in QEMU.** `make run_uefi_disk QEMU_DATA_DISK=data.img` attaches
a raw disk image beside the boot image (NVMe on arm64, where the virtio-blk
module drives only the boot disk; the second AHCI port on x86_64). Any of

```
mke2fs -t ext4 -L data data.img 1G           # or -t ext2 / ext3, or a
                                              # partitioned disk image
```

shows up as `/mnt/data`.

**Host tests.** `Drivers/FileSystem/ExtFS/Tests/run.sh` (needs e2fsprogs)
compiles the driver with the kernel's warning flags and ASan/UBSan against
image files, makes volumes with `mke2fs -d` from a fixture tree -- ext2,
ext3 and ext4; 1, 2 and 4 KiB blocks; every hash; with and without
`metadata_csum`, `64bit`, `flex_bg`, `meta_bg`, `inline_data`, 128-byte
inodes; whole disks, GPT on a 4Kn disk, MBR with logical partitions -- and
checks each one by comparing the driver's view with the fixture, running a
write workout (sizes around block boundaries, holes, triple-indirect
blocks, fragmented files, a directory big enough for a two-level index,
renames, symlinks, unlink while open, times past 2038) and then requiring
`e2fsck -fn` to be clean and debugfs' `rdump` of the result to match what
the driver reads. It replays journals written by debugfs (committed,
revoked and uncommitted transactions) and compares the result with
e2fsck's own replay, "crashes" with an open unlinked file and checks the
next mount frees it, fills a volume to ENOSPC, mounts bigalloc and
read-only disks read-only, and leaves a group whose bitmap checksum is
wrong untouched while still deleting a file stored in it.
