The StreamFX project supports two main ways of compiling on most platforms: Standalone and Bundled. Standalone is used to generate shippable packages, while Bundled is used to further develop the plugin and OBS Studio itself. Please note that Standalone building is a luxury, and not guaranteed to work - if it is broken, you're on your own.

# Bundled with OBS Studio
Bundled builds are used for further development of the plugin on any platform, as with these it is possible to immediately test the changes without any complicated test setups.

1. [Prepare OBS Studio for building on your platform.](https://obsproject.com/wiki/install-instructions)
    - **MacOS:** Set the CMake property `CMAKE_OSX_DEPLOYMENT_TARGET` to `10.15` to enable full C++17 support in Xcode.
2. Add StreamFX to the OBS Studio project:
    1. Navigate to either of these directories:
         **With UI:** `<obs studio source>/UI/frontend-plugins`
         **Without UI:** `<obs studio source>/plugins`
    2. Open a `git` enabled shell (git-bash on windows).
    3. Run `git submodule add 'https://github.com/Xaymar/obs-StreamFX.git' streamfx`.
    4. Append the line `add_subdirectory(streamfx)` to the `CMakeLists.txt` file in the same directory.
3. Configure the OBS Studio build again.
4. Done.

If you're using the scripts meant for continuous integration, you may have to do [some additional changes](https://discord.com/channels/348973006581923840/374636084883095554/805715150345732096). The instructions here are primarily intended for building using CMake directly, but may work for other methods as well.

# Standalone
## Windows
### Prerequisites
* CMake
* Visual Studio 2019 or later
* Optional: Git for Windows
* Optional: InnoSetup (only for Packaging)

### Compiling
1. Download or clone the source code repository.

### Packaging


## Linux (Generic)
### Prerequisites
* CMake
* GCC or Clang
* Optional: git

### Compiling
1. Download or clone the source code repository.

### Packaging

## MacOS
### Prerequisites
* CMake
* Xcode
* Optional: git

### Compiling
1. Download or clone the source code repository.

### Packaging


















# Build As Standalone
The Standalone build method is used to generate distributable packages and is generally inferior to the other build method. However it can be used in extreme cases, and debugging is technically possible but very limited as a lot of context information for OBS Studio will be missing. Remember to clear the build directory often and start the configuration process from scratch, especially when there is a libOBS upgrade.

## Windows
### Extra Requirements

### Steps
1. Open a `git` enabled shell (like git-bash).
2. Clone StreamFX into a directory of your choice using `git clone 'https://github.com/Xaymar/obs-StreamFX.git' .` and wait for it to complete. 
3. Clone all submodules with `git submodule update --init --recursive`.
4. Configure the project using CMake: `cmake -H. -B"build/flux" -G"Visual Studio 16 2019" -A"x64" -T"host=x64" -DOBS_DOWNLOAD=ON -DCMAKE_PACKAGE_NAME=StreamFX -DCMAKE_PACKAGE_PREFIX="build/package" -DCMAKE_INSTALL_PREFIX="build/distrib"`
5. Finally, build the project with `cmake --build "build/flux" --config RelWithDebInfo --target INSTALL`. If you did everything correctly, you should now have installable binaries in `build/install` and can continue with packaging.

### Packaging
There are three methods of packaging: 7Z archives, Zip archives and an automated installer. The first two can be directly created from within CMake, while the last one requires InnoSetup to be installed and must be manually compiled.

* 7Z archive: `cmake --build "build/flux" --config RelWithDebInfo --target PACKAGE_7Z`
* ZIP archive: `cmake --build "build/flux" --config RelWithDebInfo --target PACKAGE_ZIP`
* Installer: Open `build/flux/installer.iss` and hit compile.

## Linux (Debian, Ubuntu and comparable distros)
### Extra Requirements
* Ninja or make
* Depending on the target platform:
    * GCC 8 or Clang 8 on Ubuntu 18.04
    * GCC 9 or Clang 9 on Ubuntu 20.04, Debian Experimental
    * GCC 10 or Clang 10 on Debian Sid/Unstable

### Steps
1. Open a Terminal/Shell.
2. `sudo apt install build-essential checkinstall cmake git pkg-config libavcodec-dev libavdevice-dev libavfilter-dev libavformat-dev libavutil-dev libqt5x11extras5-dev libswresample-dev libswscale-dev libqt5svg5-dev ninja-build`
3. Depending on which distro you are using:
    * Ubuntu 18.04: `sudo apt install gcc-8 g++-8`
    * Ubuntu 20.04, Debian Experimental: `sudo apt install gcc-9 g++-9`
    * Debian Unstable: `sudo apt install gcc-10 g++-10`
3. Clone StreamFX into a directory of your choice using `git clone --recursive 'https://github.com/Xaymar/obs-StreamFX.git' .` and wait for it to complete. 
4. Configure the project using CMake, depending which distro you are using:
    * Ubuntu 18.04:
 `cmake -H. -B"build/flux" -G"Ninja" 
-DOBS_DOWNLOAD=ON -DCMAKE_PACKAGE_NAME=StreamFX -DCMAKE_PACKAGE_PREFIX="build/package" -DCMAKE_INSTALL_PREFIX="build/distrib" -DCMAKE_CXX_COMPILER=g++-8 -DCMAKE_C_COMPILER=gcc-8`
    * Ubuntu 20.04, Debian Experimental:
 `cmake -H. -B"build/flux" -G"Ninja" 
-DOBS_DOWNLOAD=ON -DCMAKE_PACKAGE_NAME=StreamFX -DCMAKE_PACKAGE_PREFIX="build/package" -DCMAKE_INSTALL_PREFIX="build/distrib" -DCMAKE_CXX_COMPILER=g++-9 -DCMAKE_C_COMPILER=gcc-9`
    * Debian Unstable:
 `cmake -H. -B"build/flux" -G"Ninja" 
-DOBS_DOWNLOAD=ON -DCMAKE_PACKAGE_NAME=StreamFX -DCMAKE_PACKAGE_PREFIX="build/package" -DCMAKE_INSTALL_PREFIX="build/distrib" -DCMAKE_CXX_COMPILER=g++-10 -DCMAKE_C_COMPILER=gcc-10`
5. Finally, build the project with `cmake --build "build/flux" --config RelWithDebInfo --target install`. If you did everything correctly, you should now have installable binaries in `build/distrib` and can continue with packaging.

### Packaging
There are two methods of packaging: 7Z archives and Zip archives.

* 7Z archive: `cmake --build "build/flux" --config RelWithDebInfo --target PACKAGE_7Z`
* ZIP archive: `cmake --build "build/flux" --config RelWithDebInfo --target PACKAGE_ZIP`

# CMake Script Options
    * `-DOBS_DOWNLOAD=ON` allows the project configuration step to download the necessary libOBS binaries. This is only done once, which is why you either have to clear the cache or adjust the OBS_DOWNLOAD_VERSION and OBS_DEPENDENCIES_VERSION manually.
    * `-DCMAKE_PACKAGE_NAME=StreamFX` specifies the packaging name to use for zip, 7z and the installer.
    * `-DCMAKE_PACKAGE_PREFIX="build/package"` specifies the location for generated archives.
    * `-DCMAKE_INSTALL_PREFIX="build/distrib"` specifies the location for installable binaries. This should always be a unique directory if you intend to create installable packages, as everything in the directory will be in the package.