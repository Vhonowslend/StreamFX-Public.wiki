# Building
The StreamFX project natively supports two modes of building, Standalone and Bundled with OBS Studio. These build modes allow for different methods of developing and building StreamFX, and each have their own weaknesses and strength. For new developers, it is recommended to build in Bundled mode.

## Building: Standalone
The Standalone build method is intended for isolated debugging and development, as well as building clean releases of StreamFX untainted from other development files and environments. This method of building is considered [a luxury addition](https://github.com/Xaymar/obs-StreamFX/issues/411) and may stop working at any moment without warning. 

### 1. Install Prerequisites / Dependencies:
- Full non-experimental C++17 support
- [CMake](https://cmake.org/)
- [Git](https://git-scm.com/)

##### Additional Dependencies on Windows
- [Visual Studio](https://visualstudio.microsoft.com/vs/) 2019 (or newer)
- *Optional:* [LLVM](https://releases.llvm.org/)
  Used by clang-format and clang-tidy integration with ENABLE_CLANG.
- *Optional:* [InnoSetup](https://jrsoftware.org/isinfo.php)
  Used for packaging installers.

##### Additional Dependencies on Linux
- [Qt](https://www.qt.io/)
    - Qt5 is required for OBS Studio <28.0
    - Qt6 is required for OBS Studio >=28.0
- [FFmpeg](https://ffmpeg.org/)
- *Either:*
    - GCC 10 (or newer)
    - LLVM + Clang 14 (or newer)

##### Additional Dependencies on MacOS
* MacOS 10.15 (or newer)
* Xcode 11.x (or newer)

### 2. Clone the Project
Clone the project with your git tool of choice, including all submodules, into a directory of your choice. If your tool of choice is git directly, the command to do this is: `git clone --recursive https://github.com/Xaymar/obs-StreamFX.git streamfx`

### 3. Configure with CMake



### 4. Generate with CMake


### 5. Open the Project and code!


### Compiling
1. Clone the repository with submodules:
  `git clone --recursive https://github.com/Xaymar/obs-StreamFX.git streamfx`
2. Start configuring the project.
    - In `cmake`, use `-H` to point it at the source and `-B` to point it at the build directory.
    - In `cmake-gui`, click "Browse Source" and "Browse Build" to select source and build directory respectively, and then click Configure.
3. Configure for Qt5:
    - `cmake`: Add `-DQt5_DIR="path to qt5"`, where "path to qt5" is replaced by the actual path.
    - `cmake-gui`: Adjust the `Qt5_DIR` option to point at Qt5.
    - **The path must point at where `Qt5Config.cmake` is.**
4. Generate project makefiles:
    - `cmake`: Run the configure command with all new options added.
    - `cmake-gui`: Click the Generate button.
5. Build the project:
    - `cmake`: Run the `--build` command, which should take care of everything.
    - `cmake-gui`: Use your favourite IDE of choice.

## Linux - Debian, Ubuntu, and similar


### Compiling
1. Clone the repository with submodules:
  `git clone --recursive https://github.com/Xaymar/obs-StreamFX.git streamfx`
2. Install the necessary prerequisites
    ```
    sudo apt install \
      build-essential checkinstall git pkg-config \
      cmake ninja-build \
      libavcodec-dev libavdevice-dev libavfilter-dev libavformat-dev libavutil-dev libswresample-dev libswscale-dev \
      libqt5x11extras5-dev libqt5svg5-dev 
    ```
    - Don't forget to also install either GCC 9 (or newer) or Clang 9 (or newer).
3. Start configuring the project.
    - In `cmake`, use `-H` to point it at the source and `-B` to point it at the build directory.
    - In `cmake-gui`, click "Browse Source" and "Browse Build" to select source and build directory respectively, and then click Configure.
4. Generate project makefiles:
    - `cmake`: Run the configure command with all new options added.
    - `cmake-gui`: Click the Generate button.
5. Build the project:
    - `cmake`: Run the `--build` command, which should take care of everything.
    - `cmake-gui`: Use your favourite IDE of choice.

## MacOS
### Prerequisites / Dependencies

### Compiling
1. Clone the repository with submodules:
  `git clone --recursive https://github.com/Xaymar/obs-StreamFX.git streamfx`
2. Install Qt5:
    - You can either install it via Homebrew: `brew install qt5`
    - Or download prebuilt Qt5 binaries from [the OBS Project](https://github.com/obsproject/obs-deps/releases/latest).
3. Start configuring the project.
    - In `cmake`, use `-S` to point it at the source and `-B` to point it at the build directory.
    - In `cmake-gui`, click "Browse Source" and "Browse Build" to select source and build directory respectively, and then click Configure.
4. Configure for Qt5:
    - `cmake`: Add `-DQt5_DIR="path to qt5"`, where "path to qt5" is replaced by the actual path.
    - `cmake-gui`: Adjust the `Qt5_DIR` option to point at Qt5.
    - **The path must point at where `Qt5Config.cmake` is.**
5. Generate project makefiles:
    - `cmake`: Run the configure command with all new options added.
    - `cmake-gui`: Click the Generate button.
6. Build the project:
    - `cmake`: Run the `--build` command, which should take care of everything.
    - `cmake-gui`: Use your favourite IDE of choice.

## Building: Bundled
Bundled builds are used for further development of the plugin on any platform, as with these it is possible to immediately test the changes without any complicated test setups.

1. [Prepare OBS Studio for building on your platform.](https://obsproject.com/wiki/install-instructions)
    - **MacOS:** Set the CMake property `CMAKE_OSX_DEPLOYMENT_TARGET` to `10.15` to enable full C++17 support in Xcode.
2. Add StreamFX to the OBS Studio project:
    1. Navigate to either of these directories:
         - **With UI:** `<obs studio source>/UI/frontend-plugins`
         - **Without UI:** `<obs studio source>/plugins`
    2. Open a `git` enabled shell (git-bash on windows).
    3. Run `git submodule add 'https://github.com/Xaymar/obs-StreamFX.git' streamfx`.
    4. Run `git submodule update --init --recursive`.
    5. Append the line `add_subdirectory(streamfx)` to the `CMakeLists.txt` file in the same directory.
3. Configure the OBS Studio build again using CMake.
4. Done. StreamFX is now part of the build.

If you're using the scripts meant for continuous integration, you may have to do [some additional changes](https://discord.com/channels/348973006581923840/374636084883095554/805715150345732096). The instructions here are primarily intended for building using CMake directly, but may work for other methods as well.

## Available CMake Options
The StreamFX project is extremely configurable and allows you to create tailored versions just for your own experience. Note that many options will be prefixed by `StreamFX_` if the build is detected to be of the Bundled variety in order to avoid collisions.

### Generic
- `GIT`
    Path to the `git` binary on your system, for use with features that require git during configuration and generation.
- `VERSION`
    The version to use for generating files as one of: `A`, `A.B`, `A.B.C`, `A.B.C-gEEEEEEEE`, `A.B.C.D`, `A.B.C.D-gEEEEEEEE`. Leave blank to automatically detect with git.
- `ENABLE_CODESIGN`
    Enable code signing integration on supported platforms.
- `ENABLE_CLANG`
    Enable integration of `clang-format` and `clang-tidy`

### Auto-Dependencies
The StreamFX project will attempt to automatically fulfill some of its dependencies with known good versions. These options are only available in Standalone mode.

- `AOM_DOWNLOAD`
    Should the AOM AV1 dependency be downloaded automatically?
- `AOM_DOWNLOAD_URL`
    If AOM_DOWNLOAD is true, should contain the URL from which the binary should be downloaded. If left empty, will use the default URL.
- `AOM_DOWNLOAD_HASH`
    If AOM_DOWNLOAD is true, and AOM_DOWNLOAD_URL is not empty, should contain a SHA256 hash of the downloaded file.
- `AOM_PATH`
    If AOM_DOWNLOAD is false, should specify the exact path to AOM AV1.
- `OBS_DOWNLOAD`
    Should the libOBS dependency be downloaded automatically?
- `OBS_DOWNLOAD_URL`
    If OBS_DOWNLOAD is true, should contain the URL from which the binary should be downloaded. If left empty, will use the default URL.
- `OBS_DOWNLOAD_HASH`
    If OBS_DOWNLOAD is true, and OBS_DOWNLOAD_URL is not empty, should contain a SHA256 hash of the downloaded file.
- `OBS_PATH`
    If OBS_DOWNLOAD is false, should specify the exact path to libOBS.
- `OBSDEPS_DOWNLOAD`
    Should the obs-deps dependency be downloaded automatically?
- `OBSDEPS_DOWNLOAD_URL`
    If OBSDEPS_DOWNLOAD is true, should contain the URL from which the binary should be downloaded. If left empty, will use the default URL.
- `OBSDEPS_DOWNLOAD_HASH`
    If OBSDEPS_DOWNLOAD is true, and OBSDEPS_DOWNLOAD_URL is not empty, should contain a SHA256 hash of the downloaded file.
- `OBSDEPS_PATH`
    If OBSDEPS_DOWNLOAD is false, should specify the exact path to obs-deps.
- `QT_DOWNLOAD`
    Should the Qtdependency be downloaded automatically?
- `QT_DOWNLOAD_URL`
    If QT_DOWNLOAD is true, should contain the URL from which the binary should be downloaded. If left empty, will use the default URL.
- `QT_DOWNLOAD_HASH`
    If QT_DOWNLOAD is true, and QT_DOWNLOAD_URL is not empty, should contain a SHA256 hash of the downloaded file.
- `QT_PATH`
    If QT_DOWNLOAD is false, should specify the exact path to Qt.

### Compiling
- `ENABLE_FASTMATH`
    Enable fast math optimizations if the compiler supports them. This trades precision for performance, and is usually good enough anyway.
- `ENABLE_LTO`
    Enable link time optimization for faster binaries in exchange for longer build times.
- `ENABLE_PROFILING`
    Enable CPU and GPU profiling code, this option reduces performance drastically.
- `TARGET_*`
    Specify which architecture target the generated binaries will use.

### Features
- `ENABLE_ENCODER_AOM_AV1`
    Enable the AOM-AV1 encoder feature.
- `ENABLE_ENCODER_FFMPEG`
    Enable the FFmpeg encoder feature.
- `ENABLE_ENCODER_FFMPEG_AMF`
    Enable the AMF provider for the FFmpeg encoder feature.
- `ENABLE_ENCODER_FFMPEG_DNXHR`
    Enable the DNxHR provider for the FFmpeg encoder feature.
- `ENABLE_ENCODER_FFMPEG_NVENC`
    Enable the NVENC provider for the FFmpeg encoder feature.
- `ENABLE_ENCODER_FFMPEG_PRORES`
    Enable the ProRes provider for the FFmpeg encoder feature.
- `ENABLE_FILTER_AUTOFRAMING`
    Enable the Auto-Framing filter feature.
- `ENABLE_FILTER_AUTOFRAMING_NVIDIA`
    Enable the NVIDIA provider for the Auto-Framing filter feature.
- `ENABLE_FILTER_BLUR`
    Enable the Blur filter feature.
- `ENABLE_FILTER_COLOR_GRADE`
    Enable the Color Grading filter feature.
- `ENABLE_FILTER_DENOISING`
    Enable the Denoising filter feature.
- `ENABLE_FILTER_DENOISING_NVIDIA`
    Enable the NVIDIA provider for the Denoising filter feature.
- `ENABLE_FILTER_DYNAMIC_MASK`
    Enable the Dynamic Mask filter feature.
- `ENABLE_FILTER_SDF_EFFECTS`
    Enable the SDF Effects filter feature.
- `ENABLE_FILTER_SHADER`
    Enable the Shader filter feature.
- `ENABLE_FILTER_TRANSFORM`
    Enable the 3D Transform filter feature.
- `ENABLE_FILTER_UPSCALING`
    Enable the Upscaling filter feature.
- `ENABLE_FILTER_UPSCALING_NVIDIA`
    Enable the NVIDIA provider for the Upscaling filter feature.
- `ENABLE_FILTER_VIRTUAL_GREENSCREEN`
    Enable the Virtual Greenscreen filter feature.
- `ENABLE_FILTER_VIRTUAL_GREENSCREEN_NVIDIA`
    Enable the NVIDIA provider for the Virtual Greenscreen filter feature.
- `ENABLE_SOURCE_MIRROR`
    Enable the Source Mirror source feature.
- `ENABLE_SOURCE_SHADER`
    Enable the Shader source feature.
- `ENABLE_TRANSITION_SHADER`
    Enable the Shader transition feature.
- `ENABLE_FRONTEND`
    Enable the OBS Studio front-end integration.
- `ENABLE_UPDATER`
    Enable the Auto-Updater integration, works much better if ENABLE_FRONTEND is also enabled.

### Installing
These options are only available in Standalone mode.

- `CMAKE_INSTALL_PREFIX`
    The path in which installed content should be placed when building the `install` target.
- `STRUCTURE_PACKAGEMANAGER`
    If enabled will install files in a layout compatible with package managers.
- `STRUCTURE_UNIFIED`
    Enable to install files in a layout compatible with an OBS Studio plugin manager.

### Packaging
These options are only available in Standalone mode.

- `PACKAGE_NAME`
    The name of the packaged archive, excluding the prefix, suffix and extension.
- `PACKAGE_PREFIX`
    The path in which the packages should be placed.
- `PACKAGE_SUFFIX`
    The suffix to attach to the name, before the file extension. If left blank will attach the current version string to the package.
- `STRUCTURE_UNIFIED`
    Enable to replace the PACKAGE_ZIP target with a target that generates a single `.obs` file instead.