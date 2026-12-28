# ImplusOS Documentation

Architecture references and third-party license texts for
[ImplusOS](https://github.com/ImplusOS/ImplusOS). This repository is checked
out as the `Docs` submodule of the main repository; paths in the documents are
relative to the root of that repository.

## Architecture

Start with the overview, then read the document for the part you are changing.

| Document | Covers |
|---|---|
| [Overview](Architecture/Overview.md) | The components, how they fit together, where the code is |
| [Build and Images](Architecture/Build_and_Images.md) | Toolchain, make targets and variables, image layout, running in QEMU |
| [Boot Sequence](Architecture/Boot_Sequence.md) | Firmware to login screen: UEFI and BIOS paths, `BOOT_INFO`, the kernel's 20 boot phases |
| [Kernel Architecture](Architecture/Kernel_Architecture.md) | Arch abstraction, processes, scheduling, system calls, IPC, configuration |
| [Memory and Hardening](Architecture/Memory_and_Hardening.md) | Address-space layout, allocators, KASLR, W^X, KPTI, user-copy rules |
| [Driver Module Guide](Architecture/Driver_Module_Guide.md) | Loadable modules: ABI, matching, load order, writing a new driver |
| [VFS and Filesystems](Architecture/VFS_and_FileSystems.md) | Mounts, path resolution, the module interface, each filesystem |
| [Network Stack](Architecture/Network_Stack.md) | Protocol layers, polling, loopback, sockets, DHCP and DNS |
| [Compatibility Layers](Architecture/Compat_Layers.md) | Linux system-call ABIs, the x86_64/AArch64 translator, the Linux runtime |
| [Userland](Architecture/Userland.md) | Init, sessions, window manager, UI toolkit, applications, libc |

## Design

| Document | Covers |
|---|---|
| [デザイン言語](Design/DesignLanguage.md) | Colours, type, spacing, components, desktop behaviour and wording (in Japanese) |

## Licenses

[`OSS_License/LICENSE`](OSS_License/LICENSE) lists the third-party software
ImplusOS includes; the full texts are in `OSS_License/LICENSEFILE/`. The
documentation itself is under the MIT license ([`LICENSE`](LICENSE)).

## Keeping the documents true

- Describe what the code does now. History belongs in the commit log.
- The source tree carries no comments, so the reason behind a non-obvious
  design belongs here.
- Change the document in the same piece of work as the code it describes.
