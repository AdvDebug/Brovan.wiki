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
| [Mesa](https://gitlab.freedesktop.org/mesa/mesa) (zink) | OpenGL | Optional, downloaded and compiled by `build.ps1` |
| [clvk](https://github.com/kpet/clvk) | OpenCL | Optional, downloaded and compiled by `build.ps1` together with clspv and LLVM |

## OpenGL and OpenCL

These are optional, Brovan works fine without them, OpenGL programs just fall back to the software OpenGL 1.1 and OpenCL won't find a GPU. The CI already builds them and puts them in every build, so you only need this if you want to build them yourself, and only on Windows.

You'll need Visual Studio with the x64 and x86 C++ tools, Python 3.14 and git. Build Brovan first, then run:

```powershell
.\Brovan.Graphics\guest-drivers\build.ps1
```

It downloads everything it needs and copies the drivers into your Brovan builds. You can pass `-Driver zink` or `-Driver clvk` to build only OpenGL or OpenCL, and `-Arch amd64` or `-Arch x86` for only one architecture.

OpenGL takes around 10 minutes. OpenCL takes a lot longer, almost an hour per architecture, and needs about 12 GB of disk because it builds LLVM. If your drive is low on space, make `Brovan.Graphics\guest-drivers\obj` a junction to another drive before building, like i do. The OpenCL build also makes a small `C:\bgd-...` link, because LLVM's paths are too long for Windows.

On Linux you can take them from the CI build, or copy the `bin` folder from a Windows build into `Brovan.Graphics/guest-drivers/bin` and run `sh Brovan.Graphics/guest-drivers/deploy.sh`.