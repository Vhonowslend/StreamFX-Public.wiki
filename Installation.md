# Installing StreamFX into OBS Studio
There are two main ways to install pregenerated binaries, and two ways to compile the plugin yourself. This article goes over the former two, the latter two are explained in the build guide. This guide is also available as a [video tutorial](https://www.youtube.com/watch?v=t5Wf2FybdMg) on YouTube, however the video guide is not a full guide for everything.

## Requirements
<table>
<tr>
<th></th>
<th colspan=3>Minimum</th>
<th colspan=3>Recommended</th>
</tr><tr>
<th></th>
<th><img src="https://cdn.xaymar.com/icons/os-windows.svg" /></th>
<th><img src="https://cdn.xaymar.com/icons/os-linux.svg" /></th>
<th><img src="https://cdn.xaymar.com/icons/os-apple.svg" /></th>
<th><img src="https://cdn.xaymar.com/icons/os-windows.svg" /></th>
<th><img src="https://cdn.xaymar.com/icons/os-linux.svg" /></th>
<th><img src="https://cdn.xaymar.com/icons/os-apple.svg" /></th>
</tr><tr>
<th>OS</th>
<td>Windows 7<br/>Windows 10 1903</td>
<td>Ubuntu 18.04<br/>(or equivalent Distro)</td>
<td>Latest</td>
<td>Windows 10 1903<br/>Windows 10 2004</td>
<td>Ubuntu 20.044<br/>(or equivalent Distro)</td>
<td>Latest</td>
</tr><tr>
<th>CPU</th>
<td colspan=3>AMD Ryzen 3 Dual-Core<br/>Intel 7th Gen Quad-Core</td>
<td colspan=3>AMD Ryzen 5 Quad-Core<br/>Intel 9th Gen Hexa-Core</td>
</tr><tr>
<th>GPU</th>
<td colspan=6>DirectX 11 or OpenGL 4 capable GPU with more than 4GB VRAM.</td>
</tr><tr>
<th>RAM</th>
<td colspan=3>8GB free</td>
<td colspan=3>16GB free</td>
</tr><tr>
<th>Disk Space</th>
<td colspan=6>Around 20MB free.</td>
</tr><tr>
<th>OBS Studio</th>
<td colspan=6>Always the newest 64-bit version.</td>
</tr><tr>
<th>Other</th>
<td><a href="https://aka.ms/vs/16/release/vc_redist.x64.exe">MSVC 2019 Redist</a></td>
<td>Qt5<br/>ffmpeg<br/>OpenGL</td>
<td>-</td>
<td><a href="https://aka.ms/vs/16/release/vc_redist.x64.exe">MSVC 2019 Redist</a></td>
<td>Qt5<br/>ffmpeg<br/>OpenGL</td>
<td>-</td>
</tr>
</table>

### Conflicts
* Windows Defender: Due to the binaries not being signed, Windows Defender warns about running them. You can bypass this warning by clicking "More Info" and then "Run anyway".
* Norton/Avira/Avast AntiVirus: May not like the use of InnoSetup and prevents writing files, resulting in corrupted installations. Please ensure that you temporarily disable your AntiVirus or whitelist the installer file.

## Via Installer ![Windows](https://cdn.xaymar.com/icons/os-windows.svg)

## Via Packages ![Windows](https://cdn.xaymar.com/icons/os-windows.svg)![Linux](https://cdn.xaymar.com/icons/os-linux.svg)

## From Source
[Please visit this page for the guide.](https://github.com/Xaymar/obs-StreamFX/wiki/Building-From-Source)



# Installation
 If you consider videos easier to follow, consider using the linked tutorial video instead.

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