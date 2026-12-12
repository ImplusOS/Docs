# ImplusOS Documentation

Architecture references, refactor notes, license texts, and demonstration
images for [ImplusOS](https://github.com/ImplusOS).

This repository is a component of **[ImplusOS](https://github.com/ImplusOS)**,
a hobby operating system with a monolithic kernel, loadable driver modules,
a minimal freestanding C library, and a small graphical userland. It is not
meant to be built in isolation -- it is consumed as a checkout alongside
ImplusOS's other component repositories (see `Docs` for the full
architecture and `ImplusOS/Makefile` for how the pieces are wired together).

## Layout

```
Docs/
├── Architecture/  subsystem reference documents
├── Others/        refactor plans, TODOs, GPU notes, release templates
├── Images/        documentation images
├── OSS_License/   third-party license texts
└── README.md      this file
```

See `Architecture/` for subsystem write-ups (kernel, VFS, network stack,
driver modules, boot sequence, ...) and `Others/` for in-progress TODOs.

## License

MIT, matching the parent [ImplusOS](https://github.com/ImplusOS/ImplusOS) project.
