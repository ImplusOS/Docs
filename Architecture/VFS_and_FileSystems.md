# VFS and Filesystems

`Kernel/Source/Core/VFS/VFS.c` sends each operation to a mounted filesystem.
It knows mount prefixes and kinds of media, never the name of a filesystem.

## Mounts

| Path | Filesystem | Storage |
|---|---|---|
| `/` | FAT32, or ISO9660 or UDF when booted from a disc | Boot medium |
| `/mnt/<name>` | ext2/3/4, exFAT, FAT12/16/32 | Every volume found on any disk, see [Volumes](#volumes) |
| `/tmp`, `/run`, `/dev/shm` | tmpfs | RAM |
| `/etc`, `/var` | Part of `/` | Boot medium. `/var/run` and `/var/lock` lead to `/run` |
| `/etc`, `/var` when `/` is read-only | tmpfs; `/etc` lies over the medium's | Changes are lost at reboot |
| `/dev` | DevFS | Devices, and disks as `/dev/disk<N>` and `/dev/disk<N>p<M>` |
| `/proc`, `/sys` | ProcFS, SysFS | Generated |

The table has 16 entries. Pseudo-filesystems are listed in `VFS_Pseudo.c`.

### How a path finds its filesystem

1. The mount with the longest matching prefix is asked first.
2. If it does not have the file, the default filesystem and the other root
   mounts are asked. So a mount does not hide the boot medium's files under the
   same path.
3. With several root candidates, optical media is the default if present, then
   disks.

Booted from a disc, `/etc` is an **overlay** mount: new files go to tmpfs and
hide the ones on the
medium, and listing the directory merges both. That is how the DHCP client
replaces `resolv.conf` without writing to the disk.

### Mounts made by programs

`mount`, `umount2` and `pivot_root` do not touch the table above. They change a
list of path aliases (`Core/VFS/MountTable.c`): a target, and the path that is
really used. `vfs_locate()` in `VFS.c` translates a path once, after cleaning it
and before looking for a filesystem. Code that receives a path from a program
and does not go through a public VFS function must call `mount_translate()`.

| Type | What the target shows |
|---|---|
| A block device | The volume, mounted at `/mnt/<name>` if it was not |
| `bind`, with or without `MS_REC` | The source path |
| `tmpfs` | A new folder in `/run/.mounts`, removed by `umount` |
| `proc`, `sysfs`, `devtmpfs`, `devpts` | The one the system has |
| `cgroup2` | The control groups, from the root of the caller's cgroup namespace |
| `fuse`, `fuse.<name>`, `fuseblk` | A folder served by a program, see [FUSE](#fuse) |

- The system list is changed by root only. A process gets its own copy with
  `CLONE_NEWNS`, and children inherit it. Inside a user namespace a process may
  change its own copy, but cannot mount a block device.
- In a new user namespace the entries taken over are locked: they cannot be
  unmounted, moved or made writable, and a plain bind of a folder above one is
  refused. Otherwise a sandboxed program could take away the empty folder that
  hides `/home`. `devtmpfs` cannot be mounted there.
- Permissions are checked along the path the program sees. A bind mount
  therefore checks once, when it is made, that its source may be reached.
- An open file or folder also keeps its real path. When the list changes,
  `mount_express()` finds where that place is visible now. `/proc/<pid>/fd/<n>`
  shows a file covered by a mount by the name it was opened with.
- `/proc/<pid>/fd/<n>` works as a mount target and in the middle of a path, and
  `/proc/<pid>/exe` can be opened.
- `openat2()` honours `RESOLVE_IN_ROOT`, `BENEATH`, `NO_SYMLINKS`, `NO_MAGICLINKS` and
  `NO_XDEV`. The lookup is done step by step in `linux_walk_step()`. `RESOLVE_CACHED`
  always returns `EAGAIN`.
- `..` in the root folder of a process leads onto a mount that covers this folder
  (`mount_find_over()`). Container programs use it to reach what they have just
  mounted.
- After `pivot_root()` the lists in `/proc` show only the process's own mounts.
- `mount_translate()` must run once per path. Pass the path the program sees to
  `vfs_*` functions and the translated one only to helpers that do not
  translate, such as `devfs_path_rdev()`. After `pivot_root()` a second
  translation gives a wrong path.
- The kernel's own folders in `/run/.mounts` are made and removed with
  `process_use_real_paths()`. When the last process with a list is gone,
  `linux_mount_collect()` removes the folders that nobody else uses.
- A read-only entry refuses writes in `VFS_Access.c`, so it holds for programs
  and not for the kernel itself.
- Mount propagation flags are accepted and do nothing: a private copy never
  receives later changes of the system list.
- A list has 64 entries.
- Each entry has its own device number in `stat()`, so programs that stop at a
  filesystem boundary work.
- A folder opened before something was mounted on it leads to the new mount if it
  has no other visible name. On Linux it stays below.
- Open files keep a mount busy. A process whose current folder is on it does not.

### FUSE

`Core/VFS/Fuse/` lets a program serve a filesystem through `/dev/fuse`. The
mounted tree is `/.fuse/<n>`, and the target is an alias of it.

- A user may mount only on a folder they own, at most 8 at a time, without
  `allow_other`. Nobody else sees into such a mount, root included, so cleaning
  up as root cannot reach files on the other side. Only the owner and root may
  unmount it.
- When the program ends, its mounts disappear and waiting calls get `ENOTCONN`.
- Requests wait inside the kernel instead of being run again, because a request
  that was sent may already have changed something.
- A native program serves a folder with `folder_serve(device, target, source)`
  after opening `/dev/fuse`. It speaks the same protocol as a Linux program. The
  NFS client is the example, see [Userland](Userland.md#nfs).

## Volumes

`Core/VFS/Volume.c` finds the partitions of every disk: GPT, MBR with logical
partitions, or a filesystem without a table. It asks each filesystem module that
has `volumes` operations whether it knows the content. Known volumes are mounted
at `/mnt/<name>` the first time something looks at `/mnt`. The name is the label,
made unique, or `disk<N>p<M>`.

| Flag | Meaning |
|---|---|
| `SYSTEM` | On the partition the system runs from. Cannot be unmounted or formatted |
| `EFI` | An EFI system partition. Not mounted by itself |
| `CAN_MOUNT` | A module knows the filesystem |
| `FOREIGN` | A Linux program is needed to mount it |

- **Unmounting** fails with `EBUSY` while a file or folder on the volume is open.
  A volume the user has ejected stays ejected until it is mounted by hand.
- **Block nodes.** `/dev/disk<N>p<M>` belongs to root (0600). Opening one for
  writing is refused while a mounted volume overlaps it, and mounting is refused
  while a writer has it open (`EBUSY`). The raw disk system calls follow the same
  rule.
- **Owners.** FAT and exFAT store none, so loginui gives such volumes to the
  signed-in user, within a second of mounting (`storage_give_volumes()`).
- **Read-only volumes** answer `EROFS` to every change (`vfs_refusal()`).
- **System calls.** `SYSCALL_VOLUME_LIST` is open to everybody.
  `SYSCALL_VOLUME_CONTROL` is for root, so applications ask loginui through the
  [broker](Userland.md): connecting and ejecting need no password, formatting and
  changing partitions do. The partition table is written by
  `com.ImplusOS.loginui/DiskTable.c`, not by the kernel. It changes GPT only and
  refuses a table whose checksums are wrong.

### LVM and RAID

Some disks are only pieces of a larger one. `VolumeLvm.c` reads the metadata of
Linux LVM (with `LvmText.c` for the text and `LvmDisk.c` for the disk layout),
`VolumeRaid.c` that of Linux software RAID (`mdadm`). For each
logical volume or array they describe a new disk to `Platform/IO/MappedDisk.c`:
a list of ranges on other disks. It gets the next number, `/dev/disk<N>`, and is
searched like a real one, so every filesystem and tool works on it. An array may
hold LVM; up to three layers are followed.

| Kind | Access |
|---|---|
| LVM, linear and striped, over several disks | Read and write |
| LVM, the origin of snapshots | Read and write, if all its snapshots can be kept up to date; otherwise read only |
| LVM snapshots | As the group says; ours are read only |
| LVM mirrors, RAID, thin and cache volumes | Not opened |
| RAID 0 and linear, format 1.x | Read and write |
| RAID 1, format 1.x | Read only, from the newest member. A crash between two writes would leave members that differ, and we do not keep the bitmap that repairs this |
| Other RAID levels, format 0.90, an array being reshaped | Not opened |

- Members are never mounted themselves, also when a filesystem starts at the
  first sector of a RAID 1 member. Writing to one mirror only would damage the
  array.
- A volume group that is exported, shared between machines or missing a disk is
  not opened. One that belongs to another machine (`system_id`) is read only.
- The checksums of the metadata are checked, and the copy with the highest
  sequence number is used.
- A member cannot be written through its block node while anything on top of it is
  mounted, and the other way round.

### Snapshots

A snapshot keeps an earlier state of a logical volume. The format is that of
Linux, so both systems can make, read and delete each other's snapshots.

- **How it works.** `Platform/IO/SnapshotStore.c` handles the store of a snapshot
  (dm-snapshot, persistent, version 1). Before the first write to a chunk of the
  volume, its old content goes to the store of every snapshot, then the table of
  the store is written, and only then the volume. A crash in between loses
  nothing. Later writes to the same chunk cost nothing extra.
- **Out of room.** A store that is full makes its snapshot useless, as in Linux
  (`VOLUME_FLAG_SPOILED`). The volume itself is not affected. A new store takes a
  fifth of the volume, at least 128 MiB, or what is left; below 16 MiB the answer
  is `ENOSPC`.
- **Making and deleting** (`LvmChange.c`) writes a new version of the group's
  metadata: first the text, then the header that points to it, on every disk of
  the group. Groups with a missing disk or parts we do not know are refused.
- **Going back** (`VOLUME_CONTROL_SNAPSHOT_RESTORE`) copies the kept chunks over
  the volume. The snapshot stays, and so do the others, because these are normal
  writes. Repeating an interrupted run finishes the work. The volume list stays
  usable meanwhile; both volumes answer `EBUSY`.
- The volume must be unmounted for all three. Otherwise the snapshot would hold a
  filesystem in the middle of a change.
- Snapshots are not mounted by themselves. Their volume name is that of the
  snapshot, not the label, because all of them have the same label.
- `VOLUME_CONTROL_MAKE_GROUP` turns a partition into a group with one volume and
  keeps some of the space free for snapshots. "ext4 with snapshots" in the
  settings uses it with 20 percent.
- An ordinary partition cannot have snapshots: there is no place for the store.

### Encrypted disks (LUKS, BitLocker)

An opened encrypted volume is a mapped disk as well, with a key.
`MappedDisk.c` encrypts and decrypts in `mapped_disk_io()`, so filesystems, LVM
inside the volume and the tools below need nothing special.

- **Format.** LUKS1 and LUKS2 with `aes-xts-plain64`, 128 or 256 bits, and units
  of 512 to 4096 bytes. Other ciphers, integrity tags, several segments and a
  re-encryption that has not finished are refused by `volume-tool`, not guessed.
- **Who does what.** The kernel knows neither the header nor the passphrase.
  loginui runs `volume-tool unlock`, which lets `cryptsetup` find the volume key,
  and gives the key to `VOLUME_CONTROL_UNLOCK`. Passphrase and key go through
  pipes only, never through an argument, the environment, a file or the log.
- **Closing.** `VOLUME_CONTROL_LOCK` takes the encrypted volume or any volume
  inside it, refuses while something inside is mounted (`EBUSY`), and wipes the
  key once the last read or write has finished. Ejecting the last volume inside
  closes the disk. `VOLUME_CONTROL_ENCLOSING` answers which encrypted volume
  another one lies in.
- **AES.** `Core/Crypto/DiskCipher.c` holds the modes, `AES.c` the table version, `Arch/*/CPU/AES.c` the CPU's
  instructions. These save and restore the few vector registers they use, because
  the kernel is built without them. A CPU without AES instructions uses a table,
  which is 60 to 90 times slower and could leak the key through cache timing to a
  program on the same machine.
- A write smaller than the encryption unit reads the unit first. Such writes to
  one disk take turns.
- The key stays in kernel memory while the disk is open, also behind the lock
  screen.
- `VOLUME_FLAG_ENCRYPTED` marks volumes inside. The file manager deletes their
  files for good, because the trash is outside.

**BitLocker.** Volumes of Windows 7 and later and "BitLocker To Go" sticks open
with the passphrase or the 48-digit recovery key, and can be written.
`VolumeEncrypted.c` recognises them before the filesystem modules do, because a
"To Go" stick looks like FAT32. It turns the key structure into ranges:

- Everything stays at its place, except the first sectors. These are kept
  elsewhere (`start_offset`), because the start of the disk holds the BitLocker
  header.
- That copy and the three metadata areas (`hidden_offset`) read as zeros. A write
  to them fails; it would destroy the volume.
- Encryption units are numbered by their place on the disk
  (`VOLUME_KEY_BY_PLACE`), so the moved sectors use the number of the place where
  they are kept.
- **Modes**: AES-XTS, AES-CBC, and AES-CBC with the diffuser of Windows 7 (called
  "elephant" in Linux), 128 or 256 bits, units of 512 or 4096 bytes.
- `volume-tool` refuses a volume that is only partly encrypted or decrypted, one
  whose protection is suspended, and the "encrypt on write" kind. A volume that
  opens only with a TPM needs its recovery key here. Key files (`.BEK`) and smart
  cards are not supported, and we cannot create BitLocker volumes.

"Encrypted ext4" in the settings is LUKS2 with the defaults of `cryptsetup`. The
key derivation then takes up to 1 GiB of memory, or half of what the machine
has; a computer with less cannot open the disk.

**The system disk.** The installer can encrypt it. Then there is no Debian
runtime yet when the disk has to be opened, so init and the installer use our
own reader, `Userland/API/Source/Luks.c`. It knows LUKS2 with
`aes-xts-plain64`, Argon2 and PBKDF2 with SHA-256, and creates headers that
`cryptsetup` opens. It changes a header only if it understands all of it.
`Boot_Sequence.md` describes the start.

- `VOLUME_CONTROL_MAKE_ROOT` makes an opened FAT32 volume the root.
  `SystemRoot.c` closes the log files, points `disk_read()` and `disk_write()` at
  the new disk, starts the FAT32 module again, drops cached content and opens the
  logs there. It works once per boot, only while no file is open on the old root,
  and returns to the old root if the new one cannot be read.
- Only the start partition stays readable for others: the loader, the kernel, the
  drivers and init. Nobody can read it for secrets, but somebody with the disk in
  their hands can replace it, unless secure boot is on.
- "Passphrase…" in the settings goes through loginui (`DiskKeys.c`): it adds the
  new passphrase, opens the disk with it as a test, and only then removes the old
  one.

### Volumes the kernel has no driver for

`VolumeForeign.c` recognises NTFS, Btrfs, XFS, APFS, HFS+ and F2FS by their
signatures. loginui runs `/usr/bin/volume-tool`
(`Vendor/LinuxRuntime/volume-tool.sh`), which mounts them through FUSE with
programs from Debian and with `lklfuse`.

| | Read | Write | Format | Check |
|---|---|---|---|---|
| ext2/3/4 | Kernel | Kernel | `mke2fs` | `e2fsck` |
| exFAT, FAT | Kernel | Kernel | Kernel | `fsck.exfat`, `fsck.fat` |
| NTFS | `ntfs-3g` | `ntfs-3g` | `mkntfs` | `ntfsfix` |
| Btrfs | `lklfuse` | `lklfuse` | - | `btrfs check`, without repair |
| XFS | `lklfuse` | `lklfuse` | - | - |
| HFS+, F2FS | `grub-mount` | - | - | - |
| APFS | `fsapfsmount` | - | - | - |

XFS cannot be checked: `xfs_repair` needs a larger sparse file in memory than
tmpfs allows.

`lklfuse` is the filesystem code of Linux 6.6 as an ordinary program (Linux
Kernel Library). Debian has no package with Btrfs in it, so
`packages.storage.lock` names the NixOS build, and `unpack-nar.py` takes the one
file out of it. Its interpreter path does not exist here; `volume-tool` starts it
through `ld-linux-x86-64.so.2`.

- `lklfuse` reports success before it has mounted anything. `volume-tool` looks
  for the mount instead. If writing is impossible, it mounts read-only, and if
  Linux 6.6 does not know the format, it tries `grub-mount`.
- XFS volumes made with the defaults of very new tools (parent pointers, exchange
  range, metadata directories) are refused by both. Btrfs volumes of several
  disks are not supported either.
- `default_permissions` is needed: the program runs as root and would let every
  user do everything.
- Linux keeps written data in the memory of that process for a while. Ejecting
  waits until it has ended, and turning the computer off ends the programs that
  serve filesystems last (`Kernel_Architecture.md`).
- APFS stays read-only. The only free code that writes it calls itself
  experimental and warns of damage to the volume.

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
| `get_owner`, `set_owner` | For filesystems that store owners (driver API 2.9) |
| `volumes` | Makes it a filesystem for data volumes: `probe`, `mount`, `unmount`, `format` |
| `rename`, `symlink`, `get_times`, `set_mode`, `get_space`, ... | Optional |

File sizes and offsets are 64-bit. Each driver states its largest file in
`max_file_size`; 0 means the limit of the VFS, 16 TiB, which is what a 32-bit
page number in the page cache can reach. The VFS refuses writes beyond the limit
before the driver sees them, and Linux programs get `EFBIG`.

| Filesystem | Largest file |
|---|---|
| ext4, UDF, exFAT | 16 TiB |
| FAT32, ISO 9660, tmpfs | 4 GiB |

A writable shared mapping (`MAP_SHARED`) reaches only the first 4 GiB of a file.
The ZIP functions of the file manager refuse files and archives over 4 GiB.

### Named pipes and entry types

`vfs_create_special()` makes a node that is neither a file nor a folder. It calls
the driver's `creat_excl()` with `NULL` for the file and the type in the upper
bits of the mode. A driver that has such nodes returns the type bits from
`get_mode()`, and `vfs_special_type()` reads them there. tmpfs and ext support
this. FAT32, exFAT and FUSE answer `EPERM`, as Linux does for FAT.

`mknod()` makes named pipes, plain files and sockets. Device nodes are refused
with `EPERM`: the kernel does not look up drivers by number.

`readdir` fills `type` and `id` in `vfs_dirent_t` (since driver API 4.1). They
become `d_type` and `d_ino`, which must agree with `stat()`; `find` and Python
rely on it. A driver that leaves them 0 gets a number made from the path and the
type "file" or "folder". In `/dev` the kernel asks for each entry instead.

### Paths with `..`

For a Linux program `a/..` is the parent of the folder that `a` leads to, and an
error if `a` does not exist or is a file. `linux_resolve_parents()` walks such a
path part by part. Inside a changed root (`chroot()`) and in native programs `..`
only removes the part before it.

## FAT32

The root filesystem, read and write (`Drivers/FileSystem/FAT32/`). FAT32 lacks
several things that Linux programs expect:

| Missing | What the driver or kernel does |
|---|---|
| Symbolic links | Stores them as small "XSym" files |
| Permissions | Reports files as executable (0755, or 0700 in a home folder); `chmod` has no effect |
| Owners | Root gives whole folders to a user, see [Users and permissions](Memory_and_Hardening.md#users-and-permissions). `chown` to anyone else fails with `EPERM` |
| UTF-8 names | Long names are stored as UTF-16. Names written by older versions, one byte per unit, are still read |
| Stable file IDs | Keeps an ID for an open file through a rename or delete |
| Case-sensitive names | Finds names regardless of case, and keeps the case they were created with |

The driver remembers where a name is in its directory, and which names do not
exist (`g_name_cache`), because a lookup otherwise reads the whole directory.
Sizes and times are not remembered; they are read from the entry each time. Code
that adds or removes a directory entry must call `fat32_directory_changed()`.

Programs that keep a socket directory or check a file mode under `/home` need
another place. Wine uses `/run/user/<uid>` for this reason.

## exFAT and FAT on data volumes

`Drivers/FileSystem/FatVolume/` reads and writes exFAT, FAT12, FAT16 and FAT32
on volumes other than the boot medium, and formats them. It is separate from the
root FAT32 driver, which carries the workarounds listed above. A data volume has
no owners or modes, so every user may read and write it, and symbolic links are
refused with `EPERM`. Extending a file writes zeros into the new part.

## ext2, ext3, ext4

`Drivers/FileSystem/ExtFS/` mounts up to 8 volumes. The journal is replayed at
mount.

- **Refused**: volumes with incompatible features the driver does not know.
- **Read-only**: volumes with features it can read but not maintain (for
  example encryption, case folding, `bigalloc`, quotas), volumes marked as
  having errors, and volumes whose journal could not be replayed.

The kernel log says why. To try it, pass `QEMU_DATA_DISK=<raw image>`.

## tmpfs

Small files are in the kernel heap; larger ones use separate pages and grow
without being copied. Modes, links and times are kept, which is why programs
that need them can run from `/tmp`. Hard links work. `/tmp` and `/dev/shm` are
open to everybody (01777); loginui empties them when a session ends. Limits: 16384 files, paths of 256 bytes.

## Files with changing contents

A driver with the media kind `VFS_MEDIA_KIND_LIVE` produces a file's text at each
read from position 0, so a program can keep the file open and read it again. The
size in `stat()` is 0. When the object is gone, `VFS_SIZE_GONE` makes reads and
writes return `ENODEV`. `cgroup2` uses this.

At most 512 folders can be open at once in the system (`FILE_MAX_DIR_HANDLE_CONFIG`).

## DevFS

`null`, `zero`, `full`, `random`, `urandom`, `tty`, `console`, `ptmx`, `pts/`, `kmsg`,
`applog`, `dri/card0`, `dri/renderD128`, `input/event0`, `input/event1`,
`snd/controlC0`, `snd/pcmC0D0p`, `fuse`, `tpm0` if there is a TPM, and one block node for each disk and
partition. `/sys/block` describes the same disks.

`stdin`, `stdout`, `stderr` and `fd` are links into `/proc/self/fd`. Shells need
them for `<(command)`.

Every node has an owner and a mode, and `VFS_Access.c` enforces them. Disks
belong to root with mode 0600. A terminal in `/dev/pts` belongs to whoever opened
it, and `chown` and `chmod` on it work. `/dev/tty` opens only for a process that
has a controlling terminal.
`/dev/console` is the serial log; X servers write their log to it.

`dev_read` and `dev_write` get a kernel buffer, like `read_at` and `write_at`.
The system call copies to and from the program. `dev_ioctl` gets the argument of
the program unchanged and copies by itself.

## fanotify and file handles

`Core/VFS/Fanotify.c` holds the groups, marks and events.
`Compat/Linux/Linux_Fanotify.c` checks the arguments and writes the Linux
records.

**What a mark names.** Paths are compared after `mount_translate()`, so a mark
also sees accesses through a bind mount or from a container.

| Mark | Compared with |
|---|---|
| File or folder | Its real path. The mark follows a rename and goes with the file |
| Mount | `vfs_mount_id()`, the number in `/proc/self/mountinfo` |
| Filesystem | `vfs_device_number()`, also the `f_fsid` of `statfs()` |

A mounted path has a number from 1001 up that is never used again. A filesystem
that is part of the system uses its device number. A new mount namespace gives
its copies new numbers, so a mount mark does not reach into it.

**Events with a descriptor.** An event keeps the path, not the file. The file is
opened when the program reads the event, with
`syscall_file_open_quietly()`: it asks nobody and raises no events, and neither
does the use of that descriptor. If the file is gone by then, the event is
dropped. Linux still hands it out.

**Permission events.** `fanotify_ask()` waits in place until every group has
answered, "before content" groups first. It must be called without a spinlock.
The places are: opening a file or folder, reading from one, and starting a
program (`syscall_file_ask_to_run()`, also for the interpreter of a script, the
dynamic loader and native programs). A refusal is `EPERM`. When the group
closes, waiting programs go on. A waiting program can be killed. A refused
dynamic loader ends the program, because its old image is already gone.

**File handles.** `FileHandle.c` gives a path a 64-bit number for
`name_to_handle_at()`, `open_by_handle_at()` and the ids in fanotify events. The
table follows renames and forgets deleted files (`ESTALE`). It holds 65536
paths and drops the one that was used longest ago. Handles do not survive a
restart.

**Differences from Linux.** Two hard links to one file are two objects. A started
program reports its close event at once, not when it ends. There are no mount
events, no filesystem error events and no audit records: these flags answer
`EINVAL`. Limits: 256 groups, 128 for one user, 65536 marks and 16384 queued
events for a group.

## Consistency

- **Caches.** `vfs_read_at()` reads through the shared file cache, and
  `vfs_read_at_direct()` goes past it. The VFS reports every write, truncation,
  deletion and rename to the cache through `vfs_set_content_watch()`. A write
  drops only the pages it touched. Code that changes a
  file without going through the VFS must call `vfs_note_content_changed()`.
- **`readdir`** of a driver returns 1 with an entry, 0 at the end and a negative
  value on an error.
- **Shared mappings.** Reads and writes of a file with writable `MAP_SHARED`
  mappings go through the mapped pages (`vfs_set_mapped_files()`).
- **Lookups.** `vfs_find_file()` allocates a handle. Release it with
  `vfs_release_lookup()` if the file was only looked at, or `vfs_close_file()`
  if it was opened.
- **Times.** When a filesystem stores none, the boot time is reported, so times
  never change by themselves.
- **Change events.** `FsNotify.c` implements `inotify`. The VFS and tmpfs report
  opens, writes, renames and deletions by path to `fsnotify_emit*()`, and
  `fsnotify_active()` makes that free when nobody watches. Limits: 256 instances,
  8192 watches, 16384 queued events. The same calls feed fanotify, see
  [below](#fanotify-and-file-handles).
- **Sparse files.** `SEEK_DATA` and `SEEK_HOLE` work; a filesystem that does not
  record holes reports one block of data up to the end.
- **Names of open files.** `/proc/<pid>/fd/<n>` gives the real path, with
  ` (deleted)` when it is gone.
- **Modes without storage.** FAT32 keeps no owners or modes. loginui assigns them
  to whole trees with `vfs_assign_tree()`: a home folder is 0700. `stat` and
  `fstat` report the same values. `chmod` on one file is not kept.
- **Locks.** `fcntl` and `flock` locks are in `Core/Syscall/FileLock.c`.
