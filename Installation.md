There are several ways to install the plugin, each one more difficult than the previous one.

# Conflicting Software
To ensure that you will not run into problems, make sure to disable or remove the following software before attempting an install.

## Windows:
* Norton Antivirus: Known to cause problems with .exe and .zip installs by randomly removing or replacing files.
* Avira: Known to cause problems with .exe installs by randomly deleting files that were just installed.
* Avast: See Avira.

# Prerequisites
The plugin requires various other things to be installed first:

## Windows
* Windows 10 or Windows 7 with all updates
* OBS Studio 24.0.3 or newer
* [Microsoft Visual C++ 2019 Redistributables for x86_64/x64](https://aka.ms/vs/16/release/vc_redist.x64.exe) 

# Using the Installer (Windows only)
OBS Stream Effects ships with an .exe installer that will automatically search for an installed OBS Studio (not a portable OBS Studio) and will install the plugin correctly there. Launch OBS Studio and all the new sources, transitions and filters are now available to you.

# Using the Zip and 7Z Archives (Windows only)
These archives have their content structure exactly identical to the one required by a Windows OBS Studio installation. Extract them to the place you installed OBS Studio to (usually C:\Program Files (x86)\obs-studio) and then launch OBS Studio. You should now find the new encoders available in Output Mode Advanced.

# Building together with OBS Studio (All platforms)
1. Follow the [OBS Studio compiling guide for the platform](https://obsproject.com/wiki/install-instructions).
2. Clone obs-stream-effects to `<obs source code>/plugins/obs-stream-effects` (should have a CMakeLists.txt at `<obs source code>/plugin/obs-stream-effects/CMakeLists.txt`).
3. Add `add_subdirectory(obs-stream-effects)` to `<obs source code>/plugins/CMakeLists.txt`.
4. Build OBS Studio.

