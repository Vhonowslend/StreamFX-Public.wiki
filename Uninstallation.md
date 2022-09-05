Sometimes the situation just calls for a removal of something, and it appears this time it's StreamFX. This page will attempt to walk you through the steps required to uninstall StreamFX on each supported platform.

## ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) Windows
1. Press [Windows] or open the Start Menu.
2. Without pressing or clicking anywhere else, type the following: `Add or remove Programs`. 
3. In the window that opens up, click into the search field under `Apps & features`.
4. Without pressing or clicking anywhere else, type the following: `StreamFX`.
5. Click on the (hopefully) only remaining entry.
6. Click on `Uninstall`, and click `Uninstall` again.
7. In the Uninstaller, click `Yes` and finally `Ok`.
8. Done.

## ![MacOS](https://streamfx.xaymar.com/assets/platforms/platform-macos.svg) MacOS
1. Open a Terminal.
2. Depending on which version(s) of StreamFX you have installed, run one of the following commands:
    * v0.12.0a106 and older:  
        ```
        sudo pkgutil --forget com.xaymar.StreamFX
        rm -rf "/Library/Application Support/obs-studio/plugins/StreamFX"
        ```
    * v0.12.0a117 and newer:  
        ```
        sudo pkgutil --forget com.xaymar.StreamFX.obs
        sudo rm -f "/Library/Application Support/obs-studio/plugins/StreamFX.plugin"
        pkgutil --forget com.xaymar.StreamFX.obs
        rm -f "~/Library/Application Support/obs-studio/plugins/StreamFX.plugin"
        ```
3. Done.

## ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg) Linux (Debian, Ubuntu, ...)
1. Delete the `StreamFX` directory you extracted to `~/.config/obs-studio/`.
2. Done.
