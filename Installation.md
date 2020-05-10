# Installing StreamFX into OBS Studio
There are two main ways to install pregenerated binaries, and two ways to compile the plugin yourself. This article goes over the former two, the latter two are explained in the build guide.

##  Windows
## Requirements
<table>
<tr>
<th></th>
<th colspan=2><img src="https://cdn.xaymar.com/icons/os-windows.svg" /> Windows</th>
<th colspan=2><img src="https://cdn.xaymar.com/icons/os-linux.svg" /> Linux</th>
<th colspan=2><img src="https://cdn.xaymar.com/icons/os-apple.svg" /> Mac</th>
</tr>
<tr>
<td></td>
<td>Minimum</td>
<td>Recommended</td>
<td>Minimum</td>
<td>Recommended</td>
<td>Minimum</td>
<td>Recommended</td>
</tr>
</table>



The plugin supports both portable and static installed versions of OBS Studio, though the former requires the use of the archive releases. First make sure you have all the requirements to run StreamFX installed, and have rebooted your system after installing the requirements.

# Requirements
## Windows
* Windows 10 1903 or newer.
* OBS Studio 64-Bit version 25.0 or newer.
* [Microsoft Visual C++ 2019 Redistributables](https://aka.ms/vs/16/release/vc_redist.x64.exe) for x86_64/x64/64-bit.

## Debian-based Linux
* OBS Studio 64-Bit version 25.0 or newer.
* All dependencies that OBS Studio requires (ffmpeg, x11, ...).
* Tested distros: Ubuntu 18.04, Ubuntu 19.10.

# Conflicting Software
To ensure that you will not run into problems, make sure to disable or remove the following software before attempting an install:

## Windows:
* AntiVirus (Norton, Avira, Avast): Sometimes prevents the installer from writing files, resulting in corrupt installations. Make sure that it is deactivated during the installation process.

# Installation
This guide is also available as a [video tutorial](https://www.youtube.com/watch?v=t5Wf2FybdMg) on YouTube. If you consider videos easier to follow, consider using the linked tutorial video instead.

## Installer (Windows)
The installer is the easiest way to install a static version of the plugin into a static OBS Studio install. Once you have it downloaded, launch the installer. You might now be greeted by the annoying Windows Defender SmartScreen warning, which just means that I didn't pay lots of money for an expensive code signing certificate, and you can pass through this screen by clicking "More info" and then "Run anyway".

The installer should now request for Administrator rights, which is necessary to add an uninstall entry, so allow it to elevate itself. Once you do that, the installer should open and show you the license agreement which is sort of important to read, but its a lot of legalese, and you've already agreed to this when you use OBS Studio. Accepting it will allow you to install the plugin.

Depending on if you already had an older plugin installed, the next screen is either a directory selection, or just the screen to start the install. On the directory selection screen you can adjust where the plugin is installed to, but by default it should automatically find where you've installed OBS Studio to, so just click Next. Finally click install, and the plugin should be installed.

## Archives (Windows, Linux)
The archives allow you to manually install the plugin to a static or portable OBS Studio installation, which are relatively common. Download either .7z or .zip archive and open it in your favorite software. The location to where the files should be extracted to is different for each operating system:

* Windows: `<obs studio directory>/` (usually `C:\Program Files\OBS Studio\`)
* Debian-based Linux: `<home>/.config/obs-studio/` (`~/.config/obs-studio/`)

If you've done things correctly, the next launch of OBS Studio should now have StreamFX installed.

## [Building from Source](https://github.com/Xaymar/obs-StreamFX/wiki/Building-From-Source)
As a final alternative to everything above, you can build the plugin from source. This allows you to build the plugin on platforms that I don't officially support, such as FreeBSD and Mac - although with some limitations. Click the link above to go to the guide for building.

# Releases & Downloads
All downloads for the plugin are located [here](https://github.com/Xaymar/obs-StreamFX/releases). Click on the release you want and then download the installation binary that you want to use.