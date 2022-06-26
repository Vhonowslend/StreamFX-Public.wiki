# Building
The StreamFX project natively supports two modes of building, Standalone and Bundled with OBS Studio, each with their own strengths and weaknesses. For beginner developers, it is recommended to start with a Bundled build and eventually progress to Standalone later on. This guide also assumes that you already have the minimum CMake knowledge required to configure and generate a project. 

## Building: Standalone
The Standalone build method is intended for isolated debugging and development, as well as building clean releases of StreamFX untainted from other development files and environments. This method of building is considered [a luxury addition](https://github.com/Xaymar/obs-StreamFX/issues/411) and may stop working at any moment without warning. 

### Install Prerequisites / Dependencies:
##### Windows
- [CMake](https://cmake.org/)
- [Git](https://git-scm.com/)
- [Visual Studio](https://visualstudio.microsoft.com/vs/) 2019 (or newer)
- *Optional:* [LLVM](https://releases.llvm.org/)  
  Used by clang-format and clang-tidy integration with ENABLE_CLANG.
- *Optional:* [InnoSetup](https://jrsoftware.org/isinfo.php)  
  Used for packaging installers and not required for anything else.

##### Linux
- Essential Build Tools  
  **Debian / Ubuntu:** `sudo apt install build-essential checkinstall pkg-config` 
- *Either:*
    - GCC 10 (or newer)  
      **Debian / Ubuntu:** `sudo apt install gcc-10`
    - LLVM + Clang 14 (or newer)  
      **Debian / Ubuntu:** `bash -c "$(wget -O - https://apt.llvm.org/llvm.sh)" all 14`
- [CMake](https://cmake.org/)  
  **Debian / Ubuntu:** `sudo apt install cmake`
- [Git](https://git-scm.com/)  
  **Debian / Ubuntu:** `sudo apt install git`
- [Qt](https://www.qt.io/)
    - Qt5 (StreamFX <0.12, OBS Studio <28.0)  
      **Debian / Ubuntu:** `sudo apt install qtbase5-dev qtbase5-private-dev libqt5svg5-dev`
    - Qt6 (StreamFX >=0.12, OBS Studio >28.0)  
      **Debian / Ubuntu:** `sudo apt install qt6-base-dev qt6-base-private-dev libqt6svg6-dev`
- [FFmpeg](https://ffmpeg.org/)  
  **Debian / Ubuntu**: `sudo apt install libavcodec-dev libavdevice-dev libavfilter-dev libavformat-dev libavutil-dev libswresample-dev libswscale-dev`
- [CURL](https://curl.se/)
  **Debian / Ubuntu:** `sudo apt install libcurl4-openssl-dev` 

##### MacOS
- MacOS 10.15 (or newer)
- Xcode 11.x (or newer)
- [CMake](https://cmake.org/)
- [Git](https://git-scm.com/)

### Clone the Project
Clone the project with your git tool of choice, including all submodules, into a directory of your choice. If your tool of choice is git directly, the command to do this is: `git clone --recursive https://github.com/Xaymar/obs-StreamFX.git streamfx`

### Configure & Generate Makefiles
1. Open CMake (cmake-gui) and wait for it to open.
2. Click the "Browse Source..." button and select the directory you just cloned the project into.
3. Click the "Browse Build..." button, create a new "build" directory in the cloned project directory, and select it.
4. Click "Configure", select the Generator, Platform and Toolset, then wait for it to finish.
    - The Auto-Dependency system may automatically download up-to-date required dependencies which can take multiple minutes. If an error occurs during this, simply click "Configure" again.
    - If the Auto-Dependency system is unwanted, consider taking a look at [Available CMake Options](#available-cmake-options) for more information.
5. Click "Generate" and wait for it to finish.
6. If an IDE Generator was used, the "Open Project" button will be available to open the project in the IDE of choice.

### Compiling with CMake
If you used an IDE Generator, you can use your IDE to build the entire project and even debug it with some additional configuration. If you did not use an IDE Generator, you will have to make do with the `cmake --build` command line interface. Refer to the CMake documentation for additional help on using CMake if you chose a higher difficulty setting.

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
The StreamFX project will attempt to automatically fulfill some of its dependencies with known good versions.

- `AOM_DOWNLOAD`  
  Should the AOM AV1 dependency be downloaded automatically?
- `AOM_DOWNLOAD_URL`  
  If AOM_DOWNLOAD is true, should contain the URL from which the binary should be downloaded. If left empty, will use the default URL.
- `AOM_DOWNLOAD_HASH`  
  If AOM_DOWNLOAD is true, and AOM_DOWNLOAD_URL is not empty, should contain a SHA256 hash of the downloaded file.
- `AOM_PATH`  
  If AOM_DOWNLOAD is false, should specify the exact path to AOM AV1.
- `OBS_DOWNLOAD`  
  Should the libOBS dependency be downloaded automatically? (This option is only available in Standalone mode.)
- `OBS_DOWNLOAD_URL`  
  If OBS_DOWNLOAD is true, should contain the URL from which the binary should be downloaded. If left empty, will use the default URL. (This option is only available in Standalone mode.)
- `OBS_DOWNLOAD_HASH`  
  If OBS_DOWNLOAD is true, and OBS_DOWNLOAD_URL is not empty, should contain a SHA256 hash of the downloaded file. (This option is only available in Standalone mode.)
- `OBS_PATH`  
  If OBS_DOWNLOAD is false, should specify the exact path to libOBS. (This option is only available in Standalone mode.)
- `OBSDEPS_DOWNLOAD`  
  Should the obs-deps dependency be downloaded automatically? (This option is only available in Standalone mode.)
- `OBSDEPS_DOWNLOAD_URL`  
  If OBSDEPS_DOWNLOAD is true, should contain the URL from which the binary should be downloaded. If left empty, will use the default URL. (This option is only available in Standalone mode.)
- `OBSDEPS_DOWNLOAD_HASH`  
  If OBSDEPS_DOWNLOAD is true, and OBSDEPS_DOWNLOAD_URL is not empty, should contain a SHA256 hash of the downloaded file. (This option is only available in Standalone mode.)
- `OBSDEPS_PATH`  
  If OBSDEPS_DOWNLOAD is false, should specify the exact path to obs-deps. (This option is only available in Standalone mode.)
- `QT_DOWNLOAD`  
  Should the Qtdependency be downloaded automatically? (This option is only available in Standalone mode.)
- `QT_DOWNLOAD_URL`  
  If QT_DOWNLOAD is true, should contain the URL from which the binary should be downloaded. If left empty, will use the default URL. (This option is only available in Standalone mode.)
- `QT_DOWNLOAD_HASH`  
  If QT_DOWNLOAD is true, and QT_DOWNLOAD_URL is not empty, should contain a SHA256 hash of the downloaded file. (This option is only available in Standalone mode.)
- `QT_PATH`  
  If QT_DOWNLOAD is false, should specify the exact path to Qt. (This option is only available in Standalone mode.)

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