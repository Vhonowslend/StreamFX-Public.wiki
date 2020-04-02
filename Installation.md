There are several ways to install the plugin, each one more difficult than the previous one.

# Conflicting Software
To ensure that you will not run into problems, make sure to disable or remove the following software before attempting an install.

## Windows:
* OBS Studio running in 32-bit: No longer supported since about mid to late 2019.
* Norton Antivirus: Known to cause problems with .exe and .zip installs by randomly removing or replacing files.
* Avira: Known to cause problems with .exe installs by randomly deleting files that were just installed.
* Avast: See Avira.

# Platform Requirements:
For the plugin to work correctly, the following software or packages must be installed on the system:

## Windows:
* Windows 10 64-bit or Windows 7 64-bit (with all updates).
* [Open Broadcaster Software Studio](https://obsproject.com/) Version 24.0.3 or newer.
* [Microsoft Visual C++ 2019 Redistributables](https://aka.ms/vs/16/release/vc_redist.x64.exe) for x86_64/x64/64-bit.

## Linux:
* Ubuntu 18.04 or any other Linux distribution that OBS Studio supports.
* [Open Broadcaster Software Studio](https://obsproject.com/) Version 24.0.3 or newer.
* libstdc++ that is compatible with C++17 for your distribution of Linux.

## Mac:
* Not supported at the current time.

# Installation Methods
## Using the Installer (Windows only)
StreamFX (for OBS Studio) ships with an .exe installer that will automatically search for an installed OBS Studio (not a portable OBS Studio) and will install the plugin correctly there. Launch OBS Studio and all the new sources, transitions and filters are now available to you.

## Using the Zip and 7Z Archives (Windows only)
These archives have their content structure exactly identical to the one required by a Windows OBS Studio installation. Extract them to the place you installed OBS Studio to (usually C:\Program Files (x86)\obs-studio) and then launch OBS Studio. You should now find the new encoders available in Output Mode Advanced.

## Building together with OBS Studio (All platforms)
1. Follow the [OBS Studio compiling guide for the platform](https://obsproject.com/wiki/install-instructions).
2. Clone StreamFX (for OBS Studio) to `<obs source code>/plugins/StreamFX` (should have a CMakeLists.txt at `<obs source code>/plugin/StreamFX/CMakeLists.txt`).
3. Add `add_subdirectory(StreamFX)` to `<obs source code>/plugins/CMakeLists.txt`.
4. Build OBS Studio.

# Releases & Downloads
All downloads for the plugin are located [here](https://github.com/Xaymar/obs-StreamFX/releases). Click on the release you want and then download the installation binary that you want to use.