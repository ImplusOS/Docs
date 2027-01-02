# Build and Images

The top-level `Makefile` builds everything and drives the components' own
Makefiles. Run it from the repository root.

## Getting the source

```bash
git clone --recurse-submodules https://github.com/ImplusOS/ImplusOS.git
```

`Userland/API` is a submodule inside the `Userland` submodule, so a checkout
without `--recurse-submodules` needs
`git submodule update --init --recursive`.

## Toolchain

| Tool | Used for |
|---|---|
| GNU Make 3.82 or later | The build. macOS ships 3.81, so use `gmake` from Homebrew |
| `aarch64-elf-gcc`, `x86_64-elf-gcc` and binutils | Kernel, drivers, userland |
| `nasm` | x86_64 assembly |
| EDK2 at `~/edk2` with BaseTools built; `clang` and `lld` | The UEFI programs. Change with `EDK2_DIR`, `EDK2_TOOLCHAIN` (`CLANGDWARF`), `EDK2_TARGET` (`RELEASE`) |
| `gptfdisk` (`sgdisk`), `dosfstools` (`mkfs.fat`, `fsck.fat`), `mtools`, `python3` | Disk images (GPT, FAT32, copying files); `python3` also writes the boot file list |
| `curl`, `shasum` or `sha256sum` | Fetching Debian packages and applications |
| QEMU | Running the images |

On macOS:

```bash
brew install make nasm mtools gptfdisk dosfstools llvm lld shared-mime-info \
  aarch64-elf-gcc aarch64-elf-binutils x86_64-elf-gcc x86_64-elf-binutils
git clone --recurse-submodules https://github.com/tianocore/edk2.git ~/edk2
make -C ~/edk2/BaseTools
```

Keep `llvm` and `lld` at matching versions. `shared-mime-info` provides
`update-mime-database`; without its output GTK programs cannot load icons.

## Targets

`ARCH` is `arm64` (the default) or `x86_64`. Pass it on every command.

| Target | Result |
|---|---|
| `all` | Boot programs, kernel, drivers, libraries, applications, init |
| `kernel` | `Build/$ARCH/Kernel/Kernel.elf`, and `.elf.sym` with symbols |
| `driver_build`, `driver_stage` | Driver modules; the second also copies them to the staging directory |
| `app_build` | Every `Userland/Application/*` with a Makefile and no `.nobuild` file |
| `vendor_libs` | FreeType and Mbed TLS |
| `linux_runtime_stage` | The Debian runtime under `Build/x86_64/LinuxRuntime/stage` |
| `edk2_bootloader`, `edk2_bootmanager` | The UEFI programs |
| `recovery_build` | The installer's init program |
| `signing_keys` | Your own Secure Boot keys in `Keys/`; see [Boot Sequence](Boot_Sequence.md#your-own-secure-boot-keys) |
| `image_livecd` | `Image/ImplusOS-$ARCH-LiveCD.img` |
| `image` | `Image/ImplusOS-$ARCH-InstallMedia.img` |
| `verify_image` | Checks the image's GPT and FAT32 |
| `run_uefi_disk`, `run_uefi_usb` | Boots the LiveCD image in QEMU as a disk or a USB stick |
| `run_bios_cdrom` | Boots it through SeaBIOS (x86_64 only) |
| `clean` | Deletes `Build/` **and `Image/`**, including data saved in an image |

## Variables

| Variable | Default | Effect |
|---|---|---|
| `IMAGE_REBUILD` | unset | `1` builds the image from scratch instead of updating it |
| `IMAGE_FREE_MB` | 30000 | Free space added to the built files; the file is sparse. A changed value also resizes an existing image |
| `LINUX_RUNTIME_TRANSLATED` | `1` | `0` leaves the x86_64 Linux runtime out of arm64 images |
| `STEAM` | `1` on arm64 | Whether Steam's installer is fetched and shipped |
| `AUTOSTART` | empty | Programs init starts at boot, for test images |
| `EXTRA_KERNEL_CFLAGS` | empty | For example `-DOS_CONFIG_KPTI=2` |
| `CI` | unset | `1` turns kernel warnings into errors |
| `QEMU_GPU` | see below | `virgl` gives the guest a 3D GPU |
| `QEMU_BOOT_IMAGE` | the LiveCD image | Image to boot |
| `QEMU_BOOT_SNAPSHOT` | `0` | `1` discards what the guest writes |
| `QEMU_DATA_DISK` | empty | A raw image attached as a second disk (NVMe on arm64, SATA on x86_64) |
| `QEMU_SMP`, `QEMU_ACCEL`, `QEMU_EXTRA` | 6, by host, empty | Passed to QEMU |

Make does not track flags. After changing `Kernel/Source/Config/Arch.mk` or
`EXTRA_KERNEL_CFLAGS`, delete `Build/$ARCH/Kernel` first.

Two slow steps run only when needed:

- The UEFI programs are built again when a file in `BootLoader`, `BootManager`,
  `Library/Source` or `Vendor/Header`, or the EDK2 checkout, is newer. If they
  start to include files from elsewhere, add the directory to `EDK2_SOURCES`.
  EDK2 then decides itself which files to compile. Its `CLANGDWARF` settings
  record the included headers only for RISC-V, so `BootManager.inf` sets
  `DEPS_FLAGS`. Without it a change in `BootInfo.h` leaves old object files with
  the old layout. Listing headers in `[Sources]` does not replace it.
  After changing `EDK2_TARGET` or `EDK2_TOOLCHAIN`, delete
  `Build/$ARCH/Loader` and `Build/$ARCH/BootManager`.
- The Debian runtime is staged again when its scripts, lock files, package cache
  or fonts, or the stage itself, differ from the last time
  (`Vendor/LinuxRuntime/stage-key.sh`). To force it, delete
  `Build/x86_64/LinuxRuntime/stage/.stage-key`.

Objects of `Userland/API/Source/` do not notice changed headers. After changing a
structure in one, delete the `.o` files under `Build/$ARCH/Userland` before
`app_build`, or applications disagree about its layout.

## Build output

| Path | Contents |
|---|---|
| `Build/$ARCH/Loader/BOOT{AA64,X64}.EFI` | UEFI loader |
| `Build/$ARCH/BootManager/BOOTMANAGER.EFI` | UEFI boot manager |
| `Build/x86_64/BIOS/*.BIN` | BIOS stage 1, stage 2 and boot manager |
| `Build/Modules/$ARCH/<name>/<name>.elf` | Driver modules |
| `Build/$ARCH/Userland/<app>/` | Each application and its resources |
| `Build/$ARCH/IMAGE_ROOT/` | The tree the last image was made from |
| `Build/$ARCH/InstallPayload/` | What the installer writes |

### Mbed TLS

The Git repository of Mbed TLS lacks eight files that its scripts generate with
Python packages we do not want to need. `Vendor/Library/mbedtls-generated/`
holds them, taken from the release archive. To move to another release, check it
out in the submodule with its own submodules, then run
`Vendor/Library/mbedtls-generated/update.sh VERSION SHA256`. The build stops if
the two versions differ. Follow the 4.1 LTS branch for security fixes; it is
maintained until March 2029.

### uACPI

`Vendor/Library/uacpi` has no build of its own. The Makefile of
`Kernel/Source/Drivers/Power/ACPI` compiles its sources into the module, without
our extra warnings. It is pinned to a release.

## The boot image

`Tools/fat_image.sh` makes a GPT disk with one FAT32 EFI System Partition at
sector 2048, with ordinary tools only: `sgdisk` writes the GPT, `mkfs.fat`
formats the partition in place (`--offset`), and mtools copies the files. It
needs no root access and no loop devices. On Linux, install the `gptfdisk`,
`dosfstools` and `mtools` packages.

The files are copied with mtools. mtools 4.0.49 sometimes stores a long name
with `+` and similar characters replaced by `_`, for the same input, so the
script renames such entries back with `mren` afterwards. The check at the end
(`sgdisk -v`, `fsck.fat`, and a listing comparison with the tree) fails the
build if a file is missing or the layout is off.

An image has thousands of files and may be tens of gigabytes, so the script
starts no process per file and never copies the partition. `fsck.fat` cannot
start at an offset; it gets a copy-on-write clone of the image whose sector 0 is
the FAT boot sector, with the sectors before the partition counted as reserved.
The clone is next to the image and is deleted afterwards. On a filesystem without
clones it is a real copy for that time.

To write an image to a USB stick, `dd` it over the device as usual, then run
`sgdisk -e` on the device. The backup GPT sits at the end of the image file;
on a stick larger than the image it is no longer on the last sector, and some
firmware rejects a GPT in that state and does not offer the stick for boot at
all. `sgdisk -e` moves the backup header and table to the end of the stick:

```bash
dd if=Image/ImplusOS-$ARCH-LiveCD.img of=/dev/rdiskN bs=4m conv=fsync  # macOS; adjust per OS
sgdisk -e /dev/rdiskN
```

```
/EFI/BOOT/        BOOTAA64.EFI or BOOTX64.EFI, BOOTMANAGER.EFI
/BootManager/     Boot logo and font
/Kernel/          Kernel.elf, Manifest.efi (files that may be loaded)
/EFI/Keys/        Secure Boot keys, if the image is signed
/Kernel/Driver/   Modules loaded at every boot, DriverDB.txt, Firmware/
/Kernel/Driver/OnDemand/   Modules loaded when their device appears
/Userland/        Userland.elf (init) and one directory per application
/bin/ /etc/ /usr/ /lib64/  Shell, configuration, Linux runtime
/home/            Created by the running system
```

- **The image is the system's writable root.** Accounts, files in `/home` and
  `/Kernel.log` are stored in it. Do not share an image that has been used:
  it may hold personal data and logins.
- **An existing image is updated in place.** Only changed files are copied, and
  files that left the tree are removed. User data stays.
- **Changing `IMAGE_FREE_MB` resizes an existing image** at the next build, and
  the files in it stay. It gets the size that a new image would get: the built
  files plus `IMAGE_FREE_MB`. Files of the user take their space from that, so an
  image in use has less free. The setting is stored in `.implusos-manifest`, so
  the size changes only when the setting does.
  The FAT is in front of the data and has to grow too, so the image is copied to
  a new file, which needs the space of the old image on the host for a moment.
  Clusters keep their numbers. The old file is replaced only if `fsck.fat` finds
  the same files and clusters in the new one. An image does not shrink while
  files are stored in the part that would be cut off; the build says so and goes
  on. The build stops if a program such as QEMU has the image open.
- **Do not replace the kernel, a module or init by hand** in a signed image. The
  list would not match. Build the image again.
- **FAT32 limits apply.** The tool refuses names that differ only by case,
  non-ASCII names and files of 4 GiB or more.
- **x86_64 images also boot from a legacy BIOS.** The boot code is stored
  between the GPT and the partition.

### Tools for other filesystems and SSH

`Vendor/LinuxRuntime/stage-storage.sh` adds the packages in
`packages.storage.lock` to the runtime: `ntfs-3g`, `e2fsprogs`, `grub-mount`,
`fsapfsmount`, `btrfs-progs`, `xfsprogs`, `sshfs`, `smbnetfs`, `gocryptfs`,
`cryptsetup`, the OpenSSH client,
`dropbear`, `bubblewrap`, the server part of Samba and `lklfuse` (from NixOS; the host needs `zstd`), with our scripts `volume-tool`, `remote-tool` and
`sandbox`.

### LiveCD and install media

The LiveCD holds the complete system. The install media holds the kernel, the
drivers and the installer (`RecoveryEnvironment/`).

The installer makes a new GPT and writes `/Recovery/ImplusOS-install.img`, which
is a FAT32 volume, into the system partition. `Fat32Image.c` makes the file
tables larger on the way, so the volume fills the partition. Installed x86_64
disks start with UEFI and with a legacy BIOS: the boot code is copied from the
install media.

The installer asks whether to encrypt the disk. `Boot_Sequence.md` shows the
layout this gives. Everything on the chosen disk is lost in both cases.

- The install image must be smaller than 4 GiB, because it is a file on FAT32.
- On arm64 the install image leaves out `/usr` and `/lib64`, so the installed
  system has no Linux runtime. The LiveCD has it.

## External programs

Large third-party programs are not in the repository.

| Program | Where it comes from |
|---|---|
| Debian packages | Fetched by `Vendor/LinuxRuntime/fetch.sh` from the versions in `packages.lock` |
| PuTTY, Steam installer | Fetched by `Userland/Application/Wine/Makefile` during the build |
| Firefox, Discord | `make -C Userland/Application/FireFox fetch`, `make -C Userland/Application/Discord fetch` |
| Chromium | Put an x86_64 Linux build in `Userland/Application/Chromium/Resource/` |
| BusyBox | Put a static binary at `Userland/Application/BusyBox/Resource/busybox` |
| Doom | `Userland/Application/Doom/Resource/`; the build tries to fetch the shareware WAD |

If Firefox, Chromium or Doom changes, run
`make -C Vendor/LinuxRuntime resolve` to recompute the libraries they need.

## Running in QEMU

```bash
gmake image_livecd ARCH=arm64
gmake run_uefi_disk ARCH=arm64
```

The machine has 8 GiB of RAM, USB input, VirtIO networking and HDA audio. The
kernel log goes to the terminal.

- **arm64 on macOS** needs a QEMU with virgl. The Makefile takes its firmware
  from `/opt/homebrew/opt/qemu-virgl` (the `qemu-virgl` formula of a
  third-party tap, such as `milesbuckton/qemu-virgl`). It runs under HVF.
- **x86_64** uses `OVMF_CODE_4M.fd` in the repository root if it is there, and
  Homebrew's EDK2 firmware otherwise. On an Apple silicon Mac it is emulated
  and slow. The macOS QEMU build used for it (the startergo tap's `qemu`) needs
  symbols such as `virgl_renderer_create_handle_for_scanout` from
  `libvirglrenderer` that the milesbuckton tap's `virglrenderer` — the one
  `qemu-virgl` pulls in — does not have. With that library installed the
  emulator aborts at startup with a dyld "Symbol not found" error, before any
  window opens. Install the startergo tap's `virglrenderer` instead
  (`brew uninstall virglrenderer && brew install
  startergo/virglrenderer/virglrenderer`); it also provides every symbol
  `qemu-virgl` needs, so arm64 keeps working.
- **Linux hosts** use KVM, which needs a guest of the host's own CPU type.
  Override `QEMU_ACCEL` for the other one.
