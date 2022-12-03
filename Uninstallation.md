Sometimes the situation just calls for a removal of something, and it appears this time it's StreamFX. This page will attempt to walk you through the steps required to uninstall StreamFX on each supported platform.

# Official Releases

## ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) Windows
### System (All Users) and Current User
0. Close all instances of OBS Studio.
1. Open the Settings app.
2. In the Settings app, open `Apps`.
3. Find StreamFX and click `Uninstall`, then click `Uninstall`.
4. Follow through with the Uninstaller.
5. Done.

### Portable (v0.12.0 Alpha 134 and newer)
0. Close all instances of OBS Studio.
1. Locate your portable installation.
2. Run the StreamFX uninstaller (one of the `unins###.exe` files) located inside it.
3. Follow through with the Uninstaller.
4. Done.

## ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg) Linux (Debian, Ubuntu, ...)
0. Close all instances of OBS Studio.
1. Delete the `StreamFX` directory you extracted to `~/.config/obs-studio/`.
2. Done.

## ![MacOS](https://streamfx.xaymar.com/assets/platforms/platform-macos.svg) MacOS
0. Close all instances of OBS Studio.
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
