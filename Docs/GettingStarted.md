# Getting started

[Back to README](../README.md)

## Prebuilt editor

Successful pushes to `main` and manual CI runs on `main` upload experimental Windows and Linux Shipping packages, retained for 30 days. Open [CI](https://github.com/Solessfir/Herta/actions/workflows/ci.yml), select a successful run, and download the `CI-Herta-...-Shipping-<commit>` artifact for your platform. GitHub requires signing in to download workflow artifacts.

Unzip the downloaded artifact, then extract its inner Windows `.zip` or Linux `.tar.gz` into a writable directory. Keep the complete folder structure. Launch `Binaries/windows/x86_64/Shipping/Herta.exe` or `Binaries/linux/x86_64/Shipping/Herta` inside the extracted package.

A Vulkan-capable GPU, driver, and system Vulkan loader are required. Windows Shipping statically links the CRT, so no separate MSVC runtime DLLs are needed. Linux packages need libstdc++ from GCC 14 or newer, OpenSSL 3, and the X11/Wayland libraries, which an up-to-date Arch Linux desktop provides; [Linux](#linux) lists the packages, including the Vulkan driver. Neither Git, Visual Studio, the Vulkan SDK, nor Setup is required to run the package. Blender remains optional for `.blend` import.

These are experimental editor builds, not releases. To build the standalone game, see [Game runtime](Game.md). Save level edits with Ctrl+S; changes are not saved automatically on exit.

After building Shipping locally, create the same archives with `powershell.exe -NoProfile -ExecutionPolicy Bypass -File Scripts/Windows/PackageEditor.ps1` on Windows or `./Scripts/Linux/PackageEditor.sh` on Linux. Archives are written to `Intermediate/Packages`; Linux packaging does not require PowerShell.

## Clone and setup

```sh
git clone https://github.com/Solessfir/Herta.git
```

Setup initializes Git submodules and downloads pinned project-local Premake and Vulkan SDK installations under ignored `External/Premake` and `SDK`. Versions, download URLs, and SHA-256 hashes are recorded in [Dependencies.lock](../Config/Dependencies.lock). Normal project generation and builds do not access the network. A Vulkan-capable driver and production loader remain platform requirements; updating the SDK does not update the GPU driver.

Building `Herta` also builds its workers and cooks its shaders using the SDK's Slang compiler. Keep the generated `Shaders` directory beside the editor executable.

## Windows

Requirements are Git and Visual Studio with Desktop development with C++. Setup prefers Visual Studio 2026 with `v145`, then automatically falls back to Visual Studio 2022 with `v143`.

From a normal terminal:

```bat
Setup.bat
GenerateProjectFiles.bat
```

Project generation uses the same detected toolchain and writes `Herta.slnx` or `Herta.sln` at the repository root. Supporting Visual Studio project files remain under `Intermediate\ProjectFiles`.

Windows project generation pauses on errors when run interactively. Automation remains non-blocking when `CI` or `HERTA_NO_PAUSE` is defined.

Pass a version explicitly when fallback is not wanted:

```bat
Setup.bat -VisualStudioVersion 2026
GenerateProjectFiles.bat vs2026

Setup.bat -VisualStudioVersion 2022
GenerateProjectFiles.bat vs2022
```

From a matching Visual Studio Developer Command Prompt:

```bat
MSBuild Herta.slnx /m /t:HertaTests,HertaEditorCmd,Herta /p:Configuration=Development /p:Platform=x64
Binaries\windows\x86_64\Development\HertaTests.exe
Binaries\windows\x86_64\Development\HertaTests.exe --test-suite-exclude=Slow
Binaries\windows\x86_64\Development\HertaEditorCmd.exe --json help
Binaries\windows\x86_64\Development\Herta.exe
```

Use `Herta.sln` when Setup selected the fallback toolchain. `--test-suite-exclude=Slow` skips the tests that launch Blender or compile many shaders, about 15 seconds instead of a minute, for quick iteration.

From PowerShell 7+ in the repository root, build and launch the editor without an IDE using the installed MSBuild path:

```powershell
& "C:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools\MSBuild\Current\Bin\MSBuild.exe" Herta.slnx /m /t:Herta /p:Configuration=Development /p:Platform=x64 && .\Binaries\windows\x86_64\Development\Herta.exe
```

Adjust the MSBuild path for your Visual Studio installation. `&&` launches the editor only if the build succeeds; Windows PowerShell 5.1 does not support it. Replace `Development` with `Debug` in both paths and arguments to enable debug builds and validation.

To verify both Windows compilers locally, add **C++ Clang tools for Windows** and **MSBuild support for LLVM (clang-cl)** to the same Visual Studio installation, then run:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File Scripts/Windows/VerifyWindowsCompilers.ps1
```

The script regenerates projects, builds the solution with ClangCL and MSVC at the same time, and runs `HertaTests` after each successful build: the fast suite for ClangCL, and the fast and Slow suites for MSVC as separate concurrent processes. ClangCL uses its own workspace from `GenerateProjectFiles.bat vs2026 --clangcl` under `Intermediate/ProjectFiles/vs2026-ClangCL`, with `-ClangCL` output folders such as `Binaries/windows/x86_64/Development-ClangCL`, so both compilers build incrementally. Pass `-Rebuild` for clean builds. Build and test logs are saved under `Intermediate/CompilerVerification`. It uses Setup's detected Visual Studio toolchain without downloading anything. Pass `-Configuration Debug` or `-Configuration Shipping` to check another configuration; the default is `Development`.

## Linux

Setup validates Git, Make, `sha256sum`, `tar`, curl or wget, Linux X11 and Wayland development packages, OpenSSL's `libcrypto` development package, and a C++23 compiler and standard library providing `<expected>` and `<print>`. GCC 14 or newer is required when using libstdc++.

On Arch Linux and derivatives such as CachyOS, install the compiler, window-system, and Vulkan packages with:

```bash
sudo pacman -Syu --needed git make gcc coreutils tar curl pkgconf libx11 libxrandr libxinerama libxcursor libxi wayland libxkbcommon openssl vulkan-icd-loader vulkan-validation-layers
```

Install the Vulkan driver for your GPU if it is missing: `nvidia-utils` for NVIDIA, `vulkan-radeon` for AMD, or `vulkan-intel` for Intel.

Then set up, build, test, and run from the repository root:

```bash
./Setup.sh
./GenerateProjectFiles.sh
make --directory=Intermediate/ProjectFiles/gmake --jobs=2 config=development HertaTests HertaEditorCmd Herta
./Binaries/linux/x86_64/Development/HertaTests
./Binaries/linux/x86_64/Development/HertaEditorCmd --json help
./Binaries/linux/x86_64/Development/Herta
```

## Configurations and validation

Generated Visual Studio launch settings provide the project-local Vulkan SDK tools and validation-layer paths. Select **Herta** in Rider and use the solution configuration dropdown to choose Debug, Debug-ASan, Development, or Shipping. Project generation does not create Rider-specific run profiles.

Debug and Debug-ASan enable Vulkan and NVRHI validation by default. Development disables validation by default; add `--validation` to the launch arguments (including Rider EzArgs) to enable it. Shipping keeps validation disabled. Renderer regression tests require validation in non-Shipping builds. When requested validation layers are unavailable, normal launches report the downgrade and continue; renderer regression tests fail instead.

## Cleanup

`Cleanup.bat` and `Cleanup.sh` remove all Herta-managed generated state, including build output, generated projects, caches, saved data, test results, IDE state, downloaded Premake binaries, and local SDKs. Run Setup again before generating projects after a full cleanup.

```bat
Cleanup.bat
```

```bash
./Cleanup.sh
```
