# Overview

ImplusOS is a hobby operating system for **x86_64** and **arm64** (AArch64). It
has a monolithic kernel with loadable driver modules, its own C library and
desktop, and a Linux system-call layer that lets it run unmodified Linux
programs such as Chromium, Firefox and Wine.

## The system at a glance

```
┌───────────────────────────────────────────────────────────────────┐
│ Userland (ring 3 / EL0)                                           │
│                                                                   │
│  Native programs                    Linux programs                │
│  init, loginui, windowmanager,      Xorg, xterm, Chromium,        │
│  filemanager, taskmanager, ...      Firefox, Wine, ...            │
│  API (UI, Theme, XSession) + I_libc glibc runtime from Debian     │
│                                     └ Translator when the program │
│                                       is for the other CPU        │
├──────────── native system calls ─────────── Linux system calls ───┤
│ Kernel (ring 0 / EL1)                                             │
│                                                                   │
│  Core/Syscall  ◄──────────────────  Compat/Linux (x86_64, i386,   │
│                                                   arm64)          │
│  Process · Memory · VFS · IPC · Network · DRM · Sound · TTY       │
│                                                                   │
│  Drivers/Module: module loader, registries, per-class managers    │
│    └ *.elf modules: PCI USB block display input NIC audio FS RTC  │
│                                                                   │
│  Arch/x86_64 | Arch/arm64 behind arch_ops_t and the HAL headers   │
├───────────────────────────────────────────────────────────────────┤
│ BootManager  ◄  BootLoader  ◄  UEFI (both) or legacy BIOS (x86_64)│
└───────────────────────────────────────────────────────────────────┘
```

## Repository layout

The main repository holds the build system. Most components are git submodules
with their own repositories under <https://github.com/ImplusOS>.

| Path | Submodule | Contents |
|---|---|---|
| `BootLoader/` | yes | First stage: UEFI applications for each CPU, BIOS stage 1 and 2 |
| `BootManager/` | yes | Second stage: loads the kernel and drivers, picks the KASLR base |
| `Kernel/` | yes | The kernel and every driver module |
| `Library/` | yes | Crypto, Unicode and UUID code, compiled into both kernel and userland |
| `libc/I_libc/` | yes | Freestanding C library with a POSIX layer |
| `Userland/` | yes | Init, applications, root filesystem seed files |
| `Userland/API/` | nested | System-call wrappers, UI toolkit, theme, X11 session host |
| `RecoveryEnvironment/` | yes | The installer that runs from the install media |
| `Docs/` | yes | These documents and the license texts |
| `Vendor/Library/freetype/` | yes | FreeType |
| `Vendor/Library/mbedtls/` | yes | Mbed TLS, pinned to a release of the 4.1 LTS branch; has submodules of its own |
| `Vendor/Library/mbedtls-config/` | no | Which parts of Mbed TLS are built |
| `Vendor/Library/mbedtls-generated/` | no | Files Mbed TLS generates for a release, and `update.sh` that fetches them |
| `Vendor/Library/uacpi/` | yes | uACPI, the interpreter for the firmware's ACPI programs |
| `Vendor/Header/` | no | `stb_image.h`, `stb_truetype.h` |
| `Vendor/LinuxRuntime/` | no | Locked list of Debian packages and the scripts that stage them |
| `Tools/fat_image.sh` | no | Builds and verifies boot images with `sgdisk`, `mkfs.fat` and mtools |
| `Makefile` | no | Top-level build |
| `Build/`, `Image/` | ignored | Build output, finished images |

Source code is under a `Source/` directory in each component.

### Inside the kernel

| `Kernel/Source/...` | Contents |
|---|---|
| `Core/Kernel.c` | `kernel_main()` and the boot phases |
| `Core/` | ELF loader, processes, system calls, VFS, memory sharing, DRM, ALSA, TTY, sync, disk encryption |
| `Arch/{x86_64,arm64}/` | CPU tables, exceptions, MMU, SMP, timers, linker scripts |
| `Compat/` | Foreign system-call ABIs |
| `MemoryManagement/` | Page allocator, kernel heap, DMA memory, kernel image addresses |
| `Drivers/` | Driver modules, and in `Module/` the resident code that loads and uses them |
| `Network/`, `IPC/` | TCP/IP; message queues and AF_UNIX sockets |
| `Platform/` | ACPI, interrupt controllers, block I/O and cache, HPET |
| `Boot/`, `Debug/` | Boot spinner and animation; serial, printf, panic |
| `Config/Arch.mk` | Compiler and linker flags for each CPU |
| `Include/Kernel/Config.h` | Compile-time configuration |

## Design rules

These explain most of the structure.

1. **One source tree for both CPUs.** Shared code reaches the CPU through
   `arch_ops_t` and the headers in `Include/Interfaces/`.
2. **No policy in the kernel.** Code for a particular application, service or
   device goes in userland, a driver module or the arch layer. DHCP is a
   userland program, the PC clock chip is a module, and the virtio-gpu DRM
   commands are in the virtio-gpu driver.
3. **One Linux implementation.** `Compat/Linux/Syscall_LinuxCompat.c`
   implements Linux in the x86_64 numbering. The `X64` front end passes calls
   straight to it; the i386 and arm64 ones translate into it.
4. **Programs are listed by desktop entries.** The Start menu is built from
   freedesktop.org `.desktop` files, both ours and those in Debian packages.
5. **The boot disk is an ordinary FAT32 disk.** The image is a GPT disk with
   one EFI System Partition that is also the writable root filesystem.

## Supported hardware

QEMU is the reference machine. Both CPUs boot to the desktop there.

| Class | Drivers |
|---|---|
| Bus | PCI; USB through OHCI, UHCI, EHCI and XHCI |
| Storage | AHCI, NVMe, ATA, VirtIO block, USB mass storage |
| Display | VirtIO GPU (2D, and 3D through virgl), Intel Gen9, UEFI/VBE framebuffer |
| Input | PS/2 keyboards, mice and Synaptics touchpads, I2C touchpads, USB HID |
| Network | VirtIO net, AIC8800 USB Wi-Fi, an experimental PCI Wi-Fi module |
| Audio | Intel HDA, AC97, VirtIO sound |
| Filesystems | FAT32 (read/write), ext2/3/4 (under `/mnt`), ISO9660 and UDF (read-only) |
| Clock | CMOS RTC; otherwise the time the firmware reported |
