# Build
Building Brovan is pretty straight-forward, but there's some things to keep in mind, this is why i decided to make this wiki.

## Requirements

* .NET 10 SDK or up
* x64 runtime environment
* CMake (for building Unicorn from source)
* C++ compiler (MSVC on Windows, GCC/Clang on Linux)

## Dependencies

As of now, Brovan uses the following libraries:

| Library | Purpose | Notes |
|---------|---------|-------|
| [Iced](https://github.com/icedland/iced) | Disassembling | Restored automatically via NuGet |
| [Unicorn](https://github.com/unicorn-engine/unicorn) | CPU emulation | Downloaded and compiled automatically from source when you try to build Brovan |
