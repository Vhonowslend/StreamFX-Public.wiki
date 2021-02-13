The StreamFX project supports two main ways of compiling on most platforms: Standalone and Bundled. Standalone is used to generate shippable packages, while Bundled is used to further develop the plugin and OBS Studio itself. Please note that Standalone building is a luxury, and not guaranteed to work - if it is broken, you're on your own.

# Bundled with OBS Studio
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
3. Configure the OBS Studio build again.
4. Done.

If you're using the scripts meant for continuous integration, you may have to do [some additional changes](https://discord.com/channels/348973006581923840/374636084883095554/805715150345732096). The instructions here are primarily intended for building using CMake directly, but may work for other methods as well.

# Standalone
The standalone build method is mainly used for distributable builds, and should be considered a luxury. It is not guaranteed to work or produce functioning output, and if it is broken you should opt for the primary build method instead.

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
2. Configure the project with CMake-GUI:
	1. Click "Browse Source" and select the directory you cloned StreamFX to.
	2. Click "Browse Build" and select the directory you cloned StreamFX to.
	3. Append `/build` to the binary directory field.
	4. Click "Configure", and in the new window click Finish.
	5. Find the entry called `Qt5_DIR` and adjust it to the where `Qt5Config.cmake` is, like so: `<qt-5.15.2-dir>/lib/cmake/Qt5`.
		Example: `C:/SDKs/Qt/5.15.2/msvc2019_64/lib/cmake/Qt5`
	6. Click "Configure" again.
3. Generate project files for use in Visual Studio:	
	1. Click "Generate" to generate project files.
	2. Click "Open Project" and Visual Studio should open.

### Packaging
1. Adjust certain CMake parameters:
    - The install path `CMAKE_INSTALL_PREFIX` should point at an empty directory.
	- The packaging path `PACKAGE_PREFIX` should point at an _existing_ empty directory, this will contain the bundles.
	- Optionally, `STRUCTURE_UNIFIED` can be enabled to generate a package for the unified plugin packaging format.
2. Build the 'INSTALL' target.
3. Build the 'PACKAGE_7Z' or 'PACKAGE_ZIP' target.
4. Optionally, you can now let InnoSetup run the installer.iss file in the build directory.

## Linux (Debian, Ubuntu, ...)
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

## MacOS
Currently not yet supported
