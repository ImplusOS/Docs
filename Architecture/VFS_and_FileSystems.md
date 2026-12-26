# VFS and Filesystems

`Kernel/Source/Core/VFS/VFS.c` sends each operation to a mounted filesystem.
It knows mount prefixes and kinds of media, never the name of a filesystem.

## Mounts

| Path | Filesystem | Storage |
|---|---|---|
| `/` | FAT32, or ISO9660 or UDF when booted from a disc | Boot medium |
| `/mnt/<name>` | ext2/3/4 | Every ext volume found on any disk |
| `/tmp`, `/run`, `/var`, `/dev/shm` | tmpfs | RAM |
| `/etc` | tmpfs over the boot medium's `/etc` | Changes are lost at reboot |
| `/dev` | DevFS | Devices |
| `/proc`, `/sys` | ProcFS, SysFS | Generated |

The table has 16 entries. Pseudo-filesystems are listed in `VFS_Pseudo.c`.

### How a path finds its filesystem

1. The mount with the longest matching prefix is asked first.
2. If it does not have the file, the default filesystem and the other root
   mounts are asked. So a mount does not hide the boot medium's files under the
   same path.
3. With several root candidates, optical media is the default if present, then
   disks.

`/etc` is an **overlay** mount: new files go to tmpfs and hide the ones on the
medium, and listing the directory merges both. That is how the DHCP client
replaces `resolv.conf` without writing to the disk.

## Filesystem modules

A filesystem is a driver module of class `DEVICE_TYPE_FILESYSTEM` whose
`driver_api` is an `fs_module_ops_t` (`Include/Kernel/Interfaces/FS_ModuleOps.h`).
`Drivers/Module/FS_VFS_Bridge.c` finds every such module and mounts it. A new
filesystem needs no change to the kernel.

| Field | Notes |
|---|---|
| `handle_size` | The bridge allocates this much for each open file |
| `mount_prefix` | `NULL` makes it a candidate for `/` |
| `media_kind` | `OPTICAL` or `DISK`; decides the default filesystem |
| `write_at` | `NULL` marks the filesystem read-only |
| `probe_media` | Recognizes the volume when looking for the boot partition |
| `find_file` | Returns an ID for the file. Two open files with the same ID are the same file |
| `release_id` | For filesystems whose IDs must stay reserved while a file is open |
| `rename`, `symlink`, `get_times`, `set_mode`, `get_space`, ... | Optional |

File sizes and offsets are 32-bit, so a file can be at most 4 GiB.

## FAT32

The root filesystem, read and write (`Drivers/FileSystem/FAT32/`). FAT32 lacks
several things that Linux programs expect:

| Missing | What the driver or kernel does |
|---|---|
| Symbolic links | Stores them as small "XSym" files |
| Permissions, owners | Reports files as executable (0755); `chmod` has no effect |
| Stable file IDs | Keeps an ID for an open file through a rename or delete |
| Case-sensitive names | Finds names regardless of case, and keeps the case they were created with |

Programs that keep a socket directory or check a file mode under `/home` need
another place. Wine uses `/run/user/<uid>` for this reason.

## ext2, ext3, ext4

`Drivers/FileSystem/ExtFS/` looks at every partition of every disk and mounts up
to 8 volumes, each at `/mnt/<label>`, or `/mnt/disk<N>p<M>` if it has no usable
label. The journal is replayed at mount.

- **Refused**: volumes with incompatible features the driver does not know.
- **Read-only**: volumes with features it can read but not maintain (for
  example encryption, case folding, `bigalloc`, quotas), volumes marked as
  having errors, and volumes whose journal could not be replayed.

The kernel log says why. To try it, pass `QEMU_DATA_DISK=<raw image>`.

## tmpfs

Small files are in the kernel heap; larger ones use separate pages and grow
without being copied. Modes, links and times are kept, which is why programs
that need them can run from `/tmp`. Limits: 16384 files, paths of 256 bytes.

## DevFS

`null`, `zero`, `full`, `random`, `urandom`, `tty`, `ptmx`, `pts/`, `kmsg`,
`applog`, `dri/card0`, `dri/renderD128`, `input/event0`, `input/event1`,
`snd/controlC0`, `snd/pcmC0D0p`.

## Consistency

- **Caches.** The VFS reports every write, truncation, deletion and rename to
  the shared file cache through `vfs_set_content_watch()`. Code that changes a
  file without going through the VFS must call `vfs_note_content_changed()`.
- **Shared mappings.** Reads and writes of a file with writable `MAP_SHARED`
  mappings go through the mapped pages (`vfs_set_mapped_files()`).
- **Lookups.** `vfs_find_file()` allocates a handle. Release it with
  `vfs_release_lookup()` if the file was only looked at, or `vfs_close_file()`
  if it was opened.
- **Times.** When a filesystem stores none, the boot time is reported, so times
  never change by themselves.
- **Locks.** `fcntl` and `flock` locks are in `Core/Syscall/FileLock.c`.
