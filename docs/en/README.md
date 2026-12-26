<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# c_macos

**The C library headers of macOS, for building C programs on another system**

[العربية](../../README.md) · **English**

</div>

Holds what a program with C in it needs to be built for macOS from any system: the headers of the C library and the kernel as Apple publishes them in its open sources, and the list of the names of the system library. Nothing in it is from the restricted part of Apple's development kit.

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add c_macos
```

It is enough for the package to be among the dependencies of a project: SultanC finds its files when it compiles C for this system, and a program imports nothing from it by name.

## Contents

| Folder | Contents |
|---|---|
| `include/` | Headers of the C library, the kernel, threads and blocks |
| `lib/libSystem.tbd` | Names of the system library on Intel and ARM64 |

## Notes

- Frameworks such as Cocoa and Metal are not open source and are not in the package: a program that uses them is built on a Mac.
- On a Mac itself SultanC uses the installed command line tools, and the package is not needed.

## License

[Apple Public Source License 2.0](../../LICENSE), and the [Apache License 2.0](../../LICENSE-APACHE) for the parts that name it.
