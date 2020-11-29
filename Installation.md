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
<td>Ubuntu 18.04<br/>Ubuntu 19.10<br/>(or equivalent Distro)</td>
<td>Latest</td>
<td>Windows 10 1909<br/>Windows 10 2004</td>
<td>Ubuntu 20.04<br/>(or equivalent Distro)</td>
<td>Latest</td>
</tr><tr>
<th>CPU</th>
<td colspan=3>AMD Ryzen 1000 Series Hexa-Core<br/>Intel 7th Gen Hexa-Core</td>
<td colspan=3>AMD Ryzen 3000 Series Quad-Core<br/>AMD Ryzen 5000 Series Dual Core<br/>Intel 9th Gen Quad-Core<br/>Intel 10th Gen Dual-Core</td>
</tr><tr>
<th>GPU</th>
<td colspan=6>DirectX 11 or OpenGL 4 capable GPU with 4GB or more VRAM.</td>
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

*The above numbers show the minimum necessary to run OBS Studio, the plugin(s) and a game at the same time. For multiple PC systems, the minimum requirements are enough to run stable.*

#### Conflicts
* Windows Defender: Due to the binaries not being signed, Windows Defender warns about running them. You can bypass this warning by clicking "More Info" and then "Run anyway".
* Norton/Avira/Avast AntiVirus: May not like the use of InnoSetup and prevents writing files, resulting in corrupted installations. Please ensure that you temporarily disable your AntiVirus or whitelist the installer file.

## Installer ![Windows](https://cdn.xaymar.com/icons/os-windows.svg)
The installer makes running the plugin easy: [download it from the latest release](https://github.com/Xaymar/obs-StreamFX/releases/latest) and just run it.

On a fresh install it will ask you to accept the GPLv2 license, and then ask where your OBS Studio is located. Usually this is automatically detected if you also used the OBS Studio installer. There might be a message box about directories already existing, which you can safely ignore as that is expected. Now it should install, and if you meet all of the requirements the plugin should load on the next OBS Studio launch!

If you already had StreamFX installed, the installer will skip the directory selection, uninstall the old plugin, and install the new one, performing a full upgrade in place. Note that you will have to close OBS Studio during the update, or you will be in a corrupted state. Once you open up OBS Studio again it should be on the version you chose to upgrade to.

## Archives ![Windows](https://cdn.xaymar.com/icons/os-windows.svg)![Linux](https://cdn.xaymar.com/icons/os-linux.svg)
The Zip and 7Z archives allow for easy portable installs, and technically even allow for a plugin manager to easily load plugins from arbitraty directories. Download the [latest archives from the releases page](https://github.com/Xaymar/obs-StreamFX/releases/latest) and extract it as shown in the next steps.

### ![Windows](https://cdn.xaymar.com/icons/os-windows.svg) Windows
Extract the archives to the directory you installed or extracted OBS Studio to (usually `C:\Program Files\obs-studio`) and then launch OBS Studio. If you meet all of the requirements, the plugin should now load.

### ![Linux](https://cdn.xaymar.com/icons/os-linux.svg) Linux 
Extract the archives to `~/.config/obs-studio/` and then launch OBS Studio. If you meet all of the requirements, the plugin should now load.

## From Source ![Windows](https://cdn.xaymar.com/icons/os-windows.svg)![Linux](https://cdn.xaymar.com/icons/os-linux.svg)![Mac](https://cdn.xaymar.com/icons/os-apple.svg)
[Please visit this page for the guide.](https://github.com/Xaymar/obs-StreamFX/wiki/Building-From-Source)