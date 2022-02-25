## [Please make sure that your System meets the minimum System Requirements!](https://github.com/Xaymar/obs-StreamFX/wiki/System-Requirements)
If you encounter Issues while your System does not meet the minimum System Requirements, we reserve the right to ignore you as you have also ignored our posted minimum System Requirements. Please do your utmost best to read the [Frequently Asked Questions](Frequently-Asked-Questions), as well as the [System Requirements](https://github.com/Xaymar/obs-StreamFX/wiki/System-Requirements)!

### Conflicting Software
* Windows Defender: Due to the binaries not being signed, Windows Defender warns about running them. You can bypass this warning by clicking "More Info" and then "Run anyway".
* Norton/Avira/Avast AntiVirus: May not like the use of InnoSetup and prevents writing files, resulting in corrupted installations. Please ensure that you temporarily disable your AntiVirus or whitelist the installer file.

## Automated Installation ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![MacOS](https://streamfx.xaymar.com/assets/platforms/platform-macos.svg)

### ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) Windows
1. Download the `.exe` Installer of the [latest Production](https://github.com/Xaymar/obs-StreamFX/releases/latest) or [Testing](https://github.com/Xaymar/obs-StreamFX/releases) release of your choice for Windows.
2. Double-Click the downloaded file to run the Installer.
    * If Microsoft SmartScreen is Enabled, you will encounter a pop-up titled "Windows protected your PC". This pop-up informs you that the executable you just downloaded is unsigned, and running it comes at no warranty from Microsoft. To continue past it, click `More info` and then `Run anyway`.
    * If Windows Defender is active, you might encounter another pop-up titled "Open File - Security Warning". This pop-up informs you that the executable you just tried to run is unsigned. To continue click `Run`.
3. You will now be asked if you wish to install StreamFX for "all users" (static installation) or "me only" (portable installation).
    * Static: If you installed OBS Studio using the official installer (.exe, .msi, ...) pick "all users", which will present you with the User Account Control dialog. This pop-up informs you that the executable you wanted to run requires Administrator rights to modify the System. The Installer requires Administrator rights due to the default location of plug-ins for OBS Studio being located in a protected directory. In order to continue, click `Yes`.
    * Portable: If you installed OBS Studio using an archive (.zip, .7z, ...), pick "me only". This will lock away the Static installation method later on.
4. Follow the remaining steps in the Installer.

### ![MacOS](https://streamfx.xaymar.com/assets/platforms/platform-macos.svg) MacOS
1. Download the `.pkg` Installer of the [latest Production](https://github.com/Xaymar/obs-StreamFX/releases/latest) or [Testing](https://github.com/Xaymar/obs-StreamFX/releases) release of your choice for MacOS.
2. Option-Click on the .pkg file, then select `Open With` and then select `Installer`. Don't double click it.
   * This will cause a window to appear, asking you to confirm that you want to trust this file. To continue with the guide, you have to select `Open`.
3. An Installer should now appear, which will guide you through the installation process.

## Manual Installation ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg)
The Zip and 7Z archives allow for easy portable installs, and technically even allow for a plugin manager to easily load plugins from arbitrary directories.
### ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg) Linux (Debian, Ubuntu, ...)
1. Download the [latest Production](https://github.com/Xaymar/obs-StreamFX/releases/latest) or [Testing](https://github.com/Xaymar/obs-StreamFX/releases) release of your choice for Linux.
2. Extract the archive to `~/.config/obs-studio/`. (If you installed OBS via flatpak the correct location is `~/.var/app/com.obsproject.Studio/config/obs-studio/`)
3. Done, you can now launch OBS Studio and StreamFX should load.

## [Building from Source](Building) ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg) ![MacOS](https://streamfx.xaymar.com/assets/platforms/platform-macos.svg)
If all other options failed, you can always attempt to build the project from source. While this option is much more difficult for beginners, it allows you to mess with many more things. Perhaps it is your entry into a world of wondering why the code doesn't compile despite it looking correct, and parsing cryptic errors and warnings.