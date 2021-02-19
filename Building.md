The StreamFX project supports two main ways of compiling on most platforms: Standalone and Bundled. Standalone is used to generate shippable packages, while Bundled is used to further develop the plugin and OBS Studio itself. Please note that Standalone building is a luxury, and not guaranteed to work - if it is broken, you're on your own.

# Building: Bundled with OBS Studio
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

# Building: Standalone
As an additional option for building the plugin, it can be built in a "Standalone" way which requires no additional build steps from other projects like OBS Studio. This option is mainly used by Continuous Integration, and should be considered a complete luxury - if it does not work on your system, please use the primary way to develop and build StreamFX instead.

## Windows
### Prerequisites / Dependencies
- [Visual Studio 2019 (or later)](https://visualstudio.microsoft.com/vs/)
- [CMake](https://cmake.org/)
- [Git](https://git-scm.com/download/win)
- [Qt 5.15.2](https://www.qt.io/)
- Optional: [LLVM](https://releases.llvm.org/)
- Optional: [InnoSetup](https://jrsoftware.org/isinfo.php)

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
### Prerequisites / Dependencies
- GCC or Clang/LLVM
- [CMake](https://cmake.org/)
- Git
- [Qt 5.15.2](https://www.qt.io/)
- FFmpeg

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
* MacOS 10.15 or newer
* Xcode 11.x or newer
* CMake
* Optional: Homebrew
* Optional: Qt5
* Optional: FFmpeg

### Compiling
1. Clone the repository with submodules:
  `git clone --recursive https://github.com/Xaymar/obs-StreamFX.git streamfx`
2. Install Qt5:
    - You can either install it via Homebrew: `brew install qt5`
    - Or download prebuilt Qt5 binaries from [the OBS Project](https://github.com/obsproject/obs-deps/releases/latest).
3. Start configuring the project.
    - In `cmake`, use `-H` to point it at the source and `-B` to point it at the build directory.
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

# All CMake options provided or relevant to StreamFX
Options will be prefixed by `StreamFX_` when building as a sub-project of another CMake project, please keep this in mind.

### All Build Modes:

- `VERSION`: The version to embed into the binary with the format `([0-9]+)\.([0-9]+)\.([0-9]+)(|[a-z]{1,1}[0-9]+)(|-[0-9]+)-(|-[a-fA-F0-9]{8,8})`. This is normally automatically detected from Git, if Git is available.
- `ENABLE_ENCODER_FFMPEG`: Enable FFmpeg encoder integration.
- `ENABLE_ENCODER_FFMPEG_AMF`: Enable AMF handler for FFmpeg encoder integration.
- `ENABLE_ENCODER_FFMPEG_NVENC`: Enable NVENC handler for FFmpeg encoder integration.
- `ENABLE_ENCODER_FFMPEG_PRORES`: Enable ProRES handler for FFmpeg encoder integration.
- `ENABLE_FILTER_BLUR`: Enable Blur filter.
- `ENABLE_FILTER_COLOR_GRADE`: Enable Color Grade filter.
- `ENABLE_FILTER_DISPLACEMENT`: Enable Displacement filter.
- `ENABLE_FILTER_DYNAMIC_MASK`: Enable Dynamic Mask filter.
- `ENABLE_FILTER_NVIDIA_FACE_TRACKING`: Enable NVIDIA Face Tracking filter.
- `ENABLE_FILTER_SHADER`: Enable Shader filter.
- `ENABLE_FILTER_SDF_EFFECTS`: Enable Signed Distance Field Effects filter.
- `ENABLE_SOURCE_MIRROR`: Enable Mirror source.
- `ENABLE_SOURCE_SHADER`: Enable Shader source.
- `ENABLE_TRANSITION_SHADER`: Enable Shader transition.
- `ENABLE_FRONTEND`: Enable OBS Front-End integration.
- `ENABLE_UPDATER`: Enable Updater code (works better with ENABLE_FRONTEND).
- `ENABLE_CLANG`: Enable additional Clang targets.
- `ENABLE_PROFILING`: Enable CPU and GPU profiling code, this option reduces performance drastically.

### Standalone only:

- `STRUCTURE_UNIFIED`: Adjust the installation format to [match the pending RFC #35](https://github.com/obsproject/rfcs/pull/35).
- `STRUCTURE_PACKAGEMANAGER`: Adjusts the installation format to be similar to that of a system-wide installation on Linux (Ubuntu, Debian).
- `PACKAGE_PREFIX`: Path to where the packaged archives should be stored. This option may not exist once CPack is adopted.
- `PACKAGE_NAME`: Name of the package file.
- `PACKAGE_SUFFIX`: Suffix of the package file, automatically detected.

### Pending rewrite:
The following options require additional work to be complete, and often just break entirely for no actual reason. Fun times ahead (that was sarcasm in case you can't tell).

- `DOWNLOAD_OBS_VERSION`
- `DOWNLOAD_OBS_HASH_32`
- `DOWNLOAD_OBS_HASH_64`
- `DOWNLOAD_OBSDEPS_VERSION`
- `DOWNLOAD_OBSDEPS_HASH`
- `DOWNLOAD_QT`
- `DOWNLOAD_QT_VERSION`
- `DOWNLOAD_QT_HASH`
