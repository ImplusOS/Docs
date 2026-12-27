# Boot Sequence

```
UEFI firmware ─► BOOTAA64.EFI / BOOTX64.EFI ─► BOOTMANAGER.EFI ─┐
                                                                ├─► kernel ─► init ─► login screen
BIOS (x86_64) ─► Stage1 ─► Stage2 ─► BootManager_BIOS ──────────┘
```

## 1. UEFI path

**Loader** (`BootLoader/Source/{arm64,x86_64}/UEFI/Loader.c`). It collects the
SMBIOS strings, the ACPI RSDP, the firmware's boot logo (BGRT) and the boot
partition, and installs them as a UEFI configuration table
(`BOOTLOADER_HANDOFF`, `BootManager/Source/Handoff.h`). Then it starts
`BOOTMANAGER.EFI`, looking first on its own volume, then on other volumes.

**Boot manager** (`BootManager/Source/UEFI/BootManager_UEFI.c`):

1. Clears the screen and draws the logo and a line with the machine's name.
2. Loads the font; the kernel and init use the same copy.
3. Works out the boot partition and which controller it is on.
4. Loads `/Kernel/Kernel_Main.ELF` at a random address
   ([Memory and Hardening](Memory_and_Hardening.md#kaslr)).
5. Loads every `.ELF` file in `/Kernel/Driver/`, at most 32
   (`MAX_LOADED_FILES`). `OnDemand/` is not read here.
6. Reads the firmware clock, calls `ExitBootServices()` and enters the kernel.
   On arm64 it first drops from EL2 to EL1 if needed
   (`AArch64Trampoline.c`).

## 2. BIOS path (x86_64)

| Stage | Location on disk | Work |
|---|---|---|
| Stage 1 (`Stage1.asm`) | MBR | Loads stage 2 |
| Stage 2 (`Stage2_Entry.asm`, `Lowlevel.asm`, `BIOSLoader.c`) | sector 34, 64 sectors | Memory map, video mode, protected mode, disk reads through int 13h |
| Boot manager (`BootManager/Source/BIOS/`) | from sector 98 | Reads FAT32, loads the kernel and drivers, builds page tables, enters long mode |

Boot errors on this path go to COM1 only. The sector numbers appear in three
places that must change together: `Stage2_Constants.inc`, `BIOS_Handoff.h` and
`Tools/fat_image.py`.

int 13h does not say which controller a disk is on, so `BootDriveType` is
`UNKNOWN` and the kernel looks for the disk that has the boot partition.

## 3. `BOOT_INFO`

Both paths pass the kernel one packed structure. It is declared twice, in
`BootManager/Source/BootInfo.h` and `Kernel/Source/Include/Kernel/BootInfo.h`,
and the two must match. **Update the kernel and the boot manager on an image
together**; a mismatched pair hangs or halts.

| Fields | Contents |
|---|---|
| `MemoryMap*` | UEFI memory map (built from E820 on BIOS) |
| `FrameBuffer*`, `*Resolution`, `PixelsPerScanLine` | Screen |
| `PartitionStartLBA`, `BootDriveType`, `BootStorage*` | Boot disk, with its PCI address and port when known |
| `AcpiRsdp*` | ACPI tables |
| `LoadedFiles[]`, `LoadedFileCount` | Preloaded driver modules |
| `FontData*` | System font |
| `Kaslr*`, `Kernel{Slide,VirtBase,PhysBase}` | Where the kernel is |
| `BootWallClock` | Time read from the firmware |

## 4. Kernel phases

The entry point is `kernel_main()` in `Kernel/Source/Core/Kernel.c` on x86_64.
On arm64 it is `arm64_kernel_entry` in `Arch/arm64/CPU/KernelEntry.S`, which
turns on the MMU first. `kernel_main()` sets up serial output, copies
`BOOT_INFO` and moves to its own stack.
`kernel_main_after_stack_switch()` then runs these phases:

| # | Phase | Work |
|---|---|---|
| 0 | `cpu_tables` | GDT and IDT, or exception vectors |
| 1 | `pmm` | Physical page allocator from the memory map |
| 2 | `paging` | Kernel page tables; maps the framebuffer again |
| 3 | `heap` | Kernel heap, page reference counts |
| 4 | `acpi_interrupts` | ACPI; IOAPIC and LAPIC, or GIC |
| 5 | `timer` | System timer |
| 6 | `syscall` | System-call entry, compatibility layers |
| 7 | `smp` | Other CPUs |
| 8 | `driver_module_load` | Registers the preloaded modules |
| 9 | `driver_module_critical` | Starts serial, PCI, block, USB, display, input, filesystem and RTC modules |
| 10 | `input_init` | Keyboard and mouse |
| 11 | `disk_io_init` | Finds the boot disk; panics if there is none |
| 12 | `fs_init` | Mounts filesystems; panics if none mounts |
| 13 | `display_init` | Chooses the display driver, redraws the logo |
| 14 | `process_manager` | Process table |
| 15 | `kernel_services` | IPC, file descriptors |
| 16 | `boot_handoff_anim` | Fades the boot screen out (`OS_CONFIG_BOOT_FADE`) |
| 17 | `userland_elf` | Loads `/Userland/Userland.ELF` |
| 18 | `driver_module_deferred` | Retries unclaimed devices, starts NIC and audio modules |
| 19 | `audio_network_init` | Audio, network stack |

Then the kernel enters user mode. The order carries dependencies: modules can
be read from disk only after phase 12, which is why devices without a preloaded
driver are remembered and retried in phase 18.

Each phase is timed. Native programs read the times with
`SYSCALL_GET_BOOT_PROFILE_ENTRY`, and the task manager shows them. From phase 12
on the serial log is also written to `/Kernel.log`.

## 5. Init

`Userland/Source/Userland.c` starts the DHCP client, shows the welcome screen,
starts `com.ImplusOS.loginui`, then starts whatever is listed in
`/Userland/autostart.list`. If the login screen is missing it starts the window
manager itself. See [Userland](Userland.md).

### An encrypted system disk

```
sector 2048   start partition, 512 MiB, FAT32: loader, boot manager, kernel, drivers, init
              /BootManager/encrypted.conf:  luks=<UUID>  keymap=<us|jis>
the rest      LUKS2 partition: the complete FAT32 system, with the same files again
```

The boot loader needs no support for encryption: it starts the kernel and init
from the start partition as always. Init (`DiskUnlock.c`) finds
`encrypted.conf`, looks for the LUKS partition with that UUID, asks for the
passphrase, opens the partition and makes the volume inside the root. Everything
after that, from the DHCP client on, comes from the encrypted system. F2 changes
the keyboard layout, because the passphrase is typed before any settings can be
read. If the partition is missing, init waits for it and looks again.

The kernel, the drivers and init exist twice. A change to them has to go to both
places; the ones in the start partition are used.

## When the boot stops

| Symptom | Look at |
|---|---|
| Hangs at the logo with no serial output | Kernel and `BOOTMANAGER.EFI` from different builds |
| "Disk Protocol initialization failed" | Storage module missing from `/Kernel/Driver/`, or a controller with no driver |
| "Userland ELF not found or unreadable" | The boot partition mounted, but `/Userland/Userland.ELF` is missing |
| Panic with addresses | Symbolize them ([Memory and Hardening](Memory_and_Hardening.md#reading-a-panic)) |
