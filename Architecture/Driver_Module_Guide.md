# Driver Module Guide

Drivers are position-independent ELF shared objects that the kernel loads.
They do not link against the kernel: each receives a table of kernel functions
and returns a description of itself. Paths are under `Kernel/Source/Drivers/`.

```
driver_module_init(const driver_binary_t *kernel_api)
        └─► returns const driver_module_descriptor_t *   (NULL: not usable here)
```

The ABI is in `Module/DriverBinary.h`, version 4.8. The major version changes
when existing modules stop working, the minor version when something is added.

## Resident code

`Module/` is compiled into the kernel:

| File | Role |
|---|---|
| `DriverModule.c` | Loads modules, orders them, provides `driver_binary_t` |
| `BusRegistry.c`, `DriverDB.c` | Match devices to modules, load modules on demand |
| `DeviceRegistry.c`, `DriverManager.c` | List of active drivers, found by class or name |
| `BlockManager.c`, `DisplayManager.c`, `NicManager.c`, `InputManager.c`, `AudioManager.c` | One manager for each class |
| `DriverSelect.c` | Chooses the display driver |
| `FS_VFS_Bridge.c` | Mounts filesystem modules |
| `InterruptManager.c` | Interrupts and MSI-X for modules |
| `PlatformBuiltinDrivers.c`, `NetworkBuiltinDrivers.c` | Register built-in parts (ACPI, timer, protocols) in the same list |

## Modules

| Module | Class | Priority |
|---|---|---|
| `Serial_Driver` | Serial | 5 |
| `PCI_Driver` | PCI | 10 |
| `IOMMU_Driver` | IOMMU | 12 |
| `VirtIO_Driver` (GPU) | Display | 20 |
| `USB_Driver` (OHCI, UHCI, EHCI, XHCI, HID, mass storage) | USB | 30 |
| `VirtIOBlk_Driver`, `NVMe_Driver`, `AHCI_Driver`, `ATA_Driver` | Block | 40, 41, 42, 43 |
| `PS2_Driver` | Input | 40 |
| `I2CHID_Driver` (touchpads of laptops) | Input | 41 |
| `VirtIOSound_Driver`, `HDA_Driver`, `AC97_Driver` | Audio | 43, 44, 45 |
| `VirtIONet_Driver` | NIC | 50 |
| `WiFi_Driver` (PCI, experimental), `AIC8800_Driver` (USB, on demand) | NIC | 55 |
| `IntelGen9_Display_Driver` | Display | 60 |
| `ImplusOS_Generic_Display_Driver` | Display | 90 |
| `UDF_Driver`, `FAT32_Driver`, `ISO9660_Driver`, `ExtFS_Driver`, `FatVolume_Driver` | Filesystem | 99, 100, 100, 110, 111 |
| `CMOS_RTC_Driver` | RTC | 100 |
| `ACPI_Driver` | Power | 120 |
| `TPM_Driver` | TPM | 130 |

## How a module is started

1. **Preloaded.** The boot manager loads every module in `/Kernel/Driver/`, at
   most 32. The kernel cannot read a disk without them.
2. **Prepared.** The kernel maps each module, calls `driver_module_init()` and
   checks the descriptor's magic and version.
3. **Activated** in order of `load_priority`, lowest first, after the modules
   named in `deps`. Boot-critical classes start in phase 9, NIC and audio in
   phase 18 ([Boot Sequence](Boot_Sequence.md#4-kernel-phases)).

`driver_module_init()` should only save the kernel table, check that what it
needs is there, and return the descriptor. Return `NULL` if the module cannot
work on this machine, as `CMOS_RTC_Driver` does on arm64. Every module is built
for both CPUs.

A display driver is chosen by trying each one in priority order: the first whose
`probe()` and `init()` succeed is used. The generic framebuffer driver has the
highest number because it always works.

### Modules loaded on demand

For devices that are rarely present:

1. List the module in `Manifest/OnDemand.txt`. The build puts it in
   `/Kernel/Driver/OnDemand/`, which the boot manager does not read.
2. Map its device IDs to it in `Manifest/DriverDB.txt`:
   `usb:vid=A69C=AIC8800_Driver.elf`, optionally with `,pid=....`
3. Give the descriptor `bus_matches` and a `probe()`.

When a bus reports a device, `BusRegistry` first offers it to loaded modules
whose `bus_matches` fit. If none takes it, it looks in the database, loads the
module and offers the device again. Devices found before the filesystem is
mounted are remembered and retried.

## Writing a driver

Create `Drivers/<Class>/<Name>/` with a `Makefile`:

```make
DRIVER_NAME := Example_Driver

include ../../Module.mk
```

The build finds the directory by itself, compiles every `.c` file in it and
produces `Example_Driver.elf`. A small block driver has this shape:

```c
#include "Drivers/Module/DriverBinary.h"

static const driver_binary_t *g_api;

static const driver_storage_t g_storage = {
    .name = "Example",
    .priority = 50u,
    .init = example_init,
    .is_ready = example_is_ready,
    .get_device_count = example_device_count,
    .get_info = example_get_info,
    .read_blocks = example_read,
    .write_blocks = example_write,
    .flush = example_flush,
};

static void example_shutdown(void)
{
    g_api = NULL;
}

static const driver_module_descriptor_t g_module = {
    .magic = DRIVER_DESCRIPTOR_MAGIC,
    .version = DRIVER_DESCRIPTOR_VERSION,
    .kind = DEVICE_TYPE_BLOCK,
    .load_priority = 46u,
    .deps = { "PCI_Driver.elf", NULL },
    .driver_api = &g_storage,
    .shutdown = example_shutdown,
};

const driver_module_descriptor_t *driver_module_init(const driver_binary_t *api)
{
    if (api == NULL || api->version_major != DRIVER_API_VERSION_MAJOR ||
        api->pci.get_device == NULL || api->dma_alloc == NULL) {
        return NULL;
    }
    g_api = api;
    return &g_module;
}
```

`driver_api` points to the structure for the class: `driver_storage_t`,
`driver_display_t`, `driver_nic_t`, `driver_input_t`, `driver_audio_t`,
`driver_serial_t`, `driver_rtc_t`, or `fs_module_ops_t` for a filesystem.

**Network drivers** serve every card they find with one module. `card_count()`
says how many (leave it out for one), and most functions take the number of the
card. `set_rx_callback()` gives the callback and `first_card`, the number the
manager has given to the driver's first card: pass `first_card` + own number
with each frame.

### Power (ACPI)

`Power/ACPI/` runs the firmware's own programs (AML) with the uACPI interpreter
from `Vendor/Library/uacpi`, compiled into the module. A computer without ACPI,
or without this module, works as before; only the functions below are missing.

| File | Role |
|---|---|
| `ACPI_Driver.c` | Start, `driver_power_t` |
| `Host.c`, `Firmware.h` | What uACPI needs from us: memory, locks, interrupts, a work queue |
| `EmbeddedController.c` | The small controller many laptops keep battery and lid behind |
| `EventDevice.c` | Generic event device: events without the PC's fixed registers, as on arm64 |
| `I2cDevices.c` | HID devices on I2C: switches them on and says where they are |
| `Buttons.c`, `Supplies.c`, `ThermalZones.c` | Power and sleep button, lid; batteries and mains; temperatures |

- **AML may wait, interrupt handlers may not.** A handler only puts work in the
  queue and calls `power_work_ready()`. The kernel's power thread calls
  `run_work()`, so all AML after the start runs in that one thread.
- **`connect_line()`** gives an interrupt that is not PCI's to a handler. The
  line starts masked. `legacy_line()` translates an old ISA number, because the
  firmware may have moved it.

### Keyboards and touchpads of laptops

The keyboard of nearly every laptop is a PS/2 keyboard. The touchpad is on I2C in
newer ones and on PS/2 in older ones.

| Folder | Role |
|---|---|
| `Input/PS2/` | `Controller.c` the two ports, `Keyboard.c`, `Pointer.c` mice, `Synaptics.c` Synaptics touchpads |
| `Input/I2CHID/` | `Bus.c` the DesignWare I2C controller of Intel and AMD processors, `Device.c` the HID over I2C protocol, `ReportDescription.c` what the reports of a device mean |
| `Input/Touch/` | `Touchpad.c` turns fingers into pointer movement, clicks and scrolling; both modules compile it in |

**PS/2.**

- **A byte belongs to the port its status bit names.** While the driver waits for
  the answer of the pointer, keys go on to the keyboard queue.
- **Ports are not tested and the controller does not test itself.** Some laptops
  answer wrongly or stop after it. A device is there if it takes a command.
- **A keyboard that does not answer is used anyway**, as soon as a key arrives.
- **A pointer plugged in later** announces itself with `AA 00`. Nothing is sent to
  an empty port, because that would disturb the keyboard.
- Touchpads by other makers than Synaptics work as the mouse they pretend to be:
  pointer and buttons, and whatever scrolling their firmware does itself.

**I2C.** The ACPI driver finds devices with the ID `PNP0C50`, switches on their power
and passes on the address, the controller and its bus timing
(`service.i2c_hid_device()`). The module has a worker that starts the device, asks
it for finger reports and then reads them.

- **It asks, it does not wait for interrupts.** The interrupt of a touchpad goes
  through a GPIO controller that differs with every processor generation. A device
  without news answers with length 0. It is asked about 120 times a second while
  touched and about 50 times a second otherwise.
- **Without known timing the clock of the controller is assumed to be the fastest
  one made.** The bus is then slower than possible, never too fast.
- Not supported: touchscreens, keyboards on I2C, I2C controllers that are not
  DesignWare (arm64 laptops), and AMD's controllers shared with the security
  processor (`AMDI0019`).

**Gestures.** All lengths are in micrometres, so they feel the same on every pad.

| Gesture | Result |
|---|---|
| One finger | Pointer, faster the faster the finger |
| Two fingers up or down | Scrolling; the content follows the fingers |
| Tap with one, two or three fingers | Left, right or middle button |
| Tap, then touch again and move | Drag |
| Press with one, two or three fingers | Left, right or middle button |
| Press in the lower right corner | Right button, on pads without buttons of their own |

Changes of the buttons are at least 32 ms apart, because the window manager reads
all waiting events at once and looks only at the last state of the buttons.
Events carry `DRIVER_MOUSE_FLAG_TOUCHPAD`. `InputManager.c` drops them for 0.3 s
after a key, except for modifier keys, so that the palm does not move the pointer.

### TPM

`Security/TPM/` moves commands to a TPM 2.0 and answers back (`driver_tpm_t`). The
ACPI table `TPM2` says how to reach it: `TIS.c` for the register interface of
separate chips, `CRB.c` for the command buffer of TPMs inside the processor or
firmware. On arm64 the address comes from the ACPI device `MSFT0101`. Start
methods that call an ACPI function (2 and 8) are not supported.

### IOMMU

`Security/IOMMU/` drives the unit between the devices and the memory
(`driver_iommu_t`). It starts right after PCI, before any driver that lets a
device read memory. What it protects is described in
[Memory and Hardening](Memory_and_Hardening.md#devices-and-memory-iommu).

| File | Role |
|---|---|
| `IOMMU_Driver.c` | Finds the unit, common helpers |
| `PageTable.c` | The page table; each unit gives the format of its entries |
| `IntelVTd.c` | Intel VT-d, ACPI table `DMAR` |
| `AmdVi.c` | AMD-Vi, ACPI table `IVRS` |
| `ArmSMMU.c` | Arm SMMUv3, ACPI table `IORT` |

A second-level stream table of the SMMU must start at a multiple of its own size;
the unit ignores the low bits of its address (`iommu_aligned_pages()`).

### USB transfers

`Bus/USB/Bounce.c` copies data for the OHCI, UHCI and EHCI drivers into DMA
memory, splits long transfers and keeps the data toggle of each endpoint. A
controller's `*_bulk_part()` sends one part:

| Controller | Largest part | Reason |
|---|---|---|
| EHCI | 16 KiB | One descriptor has five pages |
| OHCI | 2 KiB | QEMU stops the controller after 33 packets of one endpoint in a frame |
| UHCI | 16 packets | Fits in one frame |

**EHCI.** A PC often has two EHCI controllers, each with its own sockets. The
driver starts up to four and numbers their ports one after the other, so port 8
can be the second port of the second controller. It remembers which controller
each USB address belongs to.

- A port that does not become enabled after two resets has a full- or low-speed
  device. It is given to the companion controller (UHCI or OHCI), and the log
  says so. Without companions, the log says "it cannot be reset".
- After a reset ends, the port register is not written until the port is
  enabled. Writing back a 0 in the enable bit would turn the port off.
- A controller with 64-bit addresses, as in real PCs, uses queue heads of 68 bytes
  and transfer descriptors of 52 bytes. QEMU's controller has only 32-bit
  addresses and never touches the extra fields, so a wrong size shows only on
  real hardware.
- The controller writes to a queue head while it is in the list. The driver
  starts a transfer by filling the inactive descriptor at the end of the queue,
  and changes a queue head only after `queue_reset()` has taken it out of the list.
- The packet size of endpoint 0 is 64 for every high-speed device. With a smaller
  value a real controller stops at the first long packet (babble, bit 4 of the
  descriptor); QEMU does not check it. `-trace usb_ehci_qh_fields` prints the size
  that each queue head has.
- An interrupt transfer stays in the queue until the device has something to
  say. Cancelling it after a short wait loses key presses.

**When a device does not answer.** A new device listens at address 0. If it
does not take an address, its port is turned off, because a second device at
address 0 on the same controller would answer at the same time and fail too. The
log line before "the device does not take an address" has the controller's own
state: `setup` and `end` (on EHCI `first` and `last`, for any failed transfer, at
most 12 per controller) are descriptors, `queue` is the queue head. Low-speed devices are marked with "slow".

**OHCI and UHCI.** QEMU does not check these rules; real hardware does:

- Every transfer to a low-speed device carries the low-speed bit
  (`usb_device_is_slow()`).
- The first read of a device is 8 bytes, because its packet size is not known yet.
  UHCI needs one descriptor for each packet.
- The OHCI port register has a different meaning for writing. Bit 9 reads as "low
  speed" and turns the port's power off when written, so a value that was read is
  never written back.
- The keyboard's interrupt transfers have a queue of their own, apart from disks.

Full- and low-speed devices behind a high-speed hub need split transactions,
which the EHCI driver does not have. OHCI, UHCI and xHCI start only the first
controller of their kind.

### Kernel functions a module can use

| Group in `driver_binary_t` | Contents |
|---|---|
| `timer` | Sleep (also works with interrupts off, then it spins), ticks, monotonic and real time |
| `mem` | Heap, DMA memory, `virt_to_phys`, `memcpy`, `memset` |
| `hw` | PCI configuration, device memory (`map_mmio_range`, write-combining variant) |
| `pci` | Device list, BARs, capabilities, bus mastering, MSI-X, interrupts |
| `event` | Wait for an interrupt handler with a timeout |
| `disk` | Raw sectors by disk number, for filesystems |
| `fs` | Read files, for example firmware |
| `bus` | Report devices found on a bus |
| `platform` (4.2) | ACPI root table, other ACPI tables and the memory of an ACPI device (4.3), interrupt lines that are not PCI, waiting inside the driver's own thread, power events, large memory for devices (4.4), `frames_waiting()` for network cards (4.5), `random_bytes()` for keys (4.6) |
| `hal`, `io`, `system`, `dbg` | CPU operations, port I/O, CPU count, serial log |
| `log` (4.7) | One line in the detailed log, see below |
| `service` (4.8) | A thread for the module, asked for in `init()` and started at the end of the boot; HID devices on I2C |

The ungrouped fields repeat some of these for older modules.

**Message interrupts.** `pci.enable_msix()` works on both CPUs: through the local
APIC on x86_64, and through the GICv2m frame that the ACPI interrupt table names
on arm64. A machine with only an ITS has no such frame. The call then returns -1,
so a driver must also work without interrupts.

**Log lines.** Write with the `driver_log()` macro. It does nothing on a kernel
older than 4.7:

```c
driver_log(g_api, "nvme", "namespace %u: %llu blocks of %u bytes", id, blocks, size);
```

The kernel adds the time and the line end. Say what was found and, for every way
`init` can fail, why it failed. Failures that are tried again must be logged once
or a limited number of times. The call is safe while the driver holds its own locks.
Programs can read the log through `/dev/kmsg`, so do not write kernel addresses,
serial numbers, keys or network names; addresses of device registers are fine.

### Rules

- **Everything goes through the table.** An undefined symbol makes the module
  fail to load.
- **A device may only use memory made for devices**: `dma_alloc()`,
  `dma_alloc_ex()`, or `platform.device_pages()` for large buffers such as a
  framebuffer. Do not give it the address of heap memory or of a caller's buffer;
  an IOMMU stops the access.
- **Switch bus mastering on through the table** (`pci.enable_bus_master()` or
  `pci_write_config()`), even if the firmware has already done it. This is what
  lets the device through the IOMMU. Reset the device first if you can: the
  firmware may have left it running.
- **Test for `NULL`** before using a function added in a later minor version.
- **Use `Interfaces/MMIO.h`** for device registers. Plain `volatile` accesses
  can crash under HVF on arm64.
- **Give devices physical addresses**, from `dma_alloc()` or `virt_to_phys()`.
- **Sizes**: a module file may be 2 MiB and its memory image 4 MiB. Put larger
  data in `Drivers/Firmware/<Name>/` and read it with `fs`.
- **Limits**: 32 preloaded modules, 64 loaded in all.
- **Data volumes**: a filesystem module that fills in `fs_volume_ops_t` (`probe`,
  `mount`, `unmount`, `format`) is offered every partition
  ([Volumes](VFS_and_FileSystems.md#volumes)).
- **Offsets are 64-bit** since API 3.0. State the largest file in
  `max_file_size`.
- **Adding to the ABI**: append to the structure and raise the minor version.
  Rebuild every module if you change the layout.
