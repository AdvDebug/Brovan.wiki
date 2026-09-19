# Build
Building Brovan is pretty straight-forward, but there's some things to keep in mind, this is why i decided to make this wiki.

## Requirements

* .NET 8 SDK or up (.NET 9 or up if you want to build BrovanGUI)
* x64 runtime environment
* CMake (for building Unicorn from source)
* C++ compiler (MSVC on Windows, GCC/Clang on Linux)

## Unicorn and CFG with Windows

As some might know, Unicorn as of now doesn't support Control Flow Guard and that is because of how the TCG JIT works. The reason i'm mentioning this at all is because the .NET compiler doesn't support controlling the linker directly, so CFG cannot be disabled during compilation unless we use some post-build tricks, for now the project config uses a custom code task to clear the CF bit, it also checks if it is enabled at runtime and restarts the process with that mitigation in a disabled state, so even if the code task failed during compilation for some reason you are still good.

## Dependencies

As of now, Brovan uses the following libraries:

| Library | Purpose | Notes |
|---------|---------|-------|
| [Iced](https://github.com/icedland/iced) | Disassembling | Restored automatically via NuGet |
| [Unicorn](https://github.com/unicorn-engine/unicorn) | CPU emulation | Downloaded and compiled automatically from source when you try to build Brovan |
