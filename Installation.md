> [!WARNING]
> # ⚠️ StreamFX is NOT abandoned or defunct! ⚠️
> **Development continues.** StreamFX has moved to a paid-only release. This wiki only describes the older free version.
>
> **➡️ [Get the current release](https://www.patreon.com/collection/119635?view=expanded) ⬅️**

---

# Installation Guide
Please make sure you have read and understand the [About StreamFX and FAQ](https://github.com/Xaymar/obs-StreamFX/wiki/About-StreamFX#is-streamfx-free) page.

## Windows
⚠️ The System-wide installation method is deprecated and will be removed in a future update! Please uninstall StreamFX and switch to User-only installation instead. ⚠️

1. Close all open or hidden instances of OBS Studio including third-party forks (Streamlabs, Streamelements, etc.).
2. Download and run the Installer with "Windows" in the name.
    * We do not sign our binaries which may result in a "malicious binary" warning from Mozilla Firefox. This warning can be safely ignored if you downloaded StreamFX from [official sources](https://www.patreon.com/collection/119635).
    * Microsoft SmartScreen may warn you that the file is unsigned and as such can't be verified. This warning can be bypassed by clicking `More info` and then `Run anyway`.
    * Windows Defender may warn you about a Security Warning, with a similar reason as above. This can be bypassed by clicking `Run`.
3. The Installer will now ask you if you wish to install for just you (User-only) or all users (System-wide).
    * User-only: Allows installation as User-only and Portable, and will not require Administrator rights for installing, uninstalling or updating StreamFX.
    * ~~System-wide: Allows installation as System-wide and Portable to restricted locations, but will require Administrator rights for installing, uninstalling or updating StreamFX.~~
    * This selection will eventually go away and default to User-only unless it is ran as Administrator.
4. Read and then agree to the License Terms.
5. Select which Installation Mode you wish to use. See 3 for an explanation.
    * ~~System-wide: StreamFX will be available to any user on this System, as long as they are using a compatible OBS Studio version. Updating and uninstalling will require Administrator rights.~~
    * User-only: StreamFX will only be available to you and other users will need to install StreamFX as well. Updating and uninstalling will not require Administrator rights.
    * Portable: StreamFX will be extracted for Portable usage of OBS Studio. Updating and uninstalling may require Administrator rights depending on your choice in step 3.
6. This page differs depending on the choice in step 5:
    - **Portable:** Select the directory to which StreamFX will be extracted.
    - **System-wide and User-only**: Select if and where the Start Menu entries will be placed.
7. Click `Install` to continue the installation.
8. Click `Finish` to be done.
9. Done. You can now launch OBS Studio and StreamFX should be available.

#### Known Conflicting Software
* Windows Defender: Due to the binaries not being signed, Windows Defender warns about running them. You can bypass this warning by clicking "More Info" and then "Run anyway".
* Norton/Avira/Avast AntiVirus: May not like the use of InnoSetup and prevents writing files, resulting in corrupted installations. Please ensure that you temporarily disable your AntiVirus or whitelist the installer file.
* A System-wide install will conflict with a User-only install, while both will conflict with a Portable installation. You can only pick one!

## Linux (Ubuntu-like)
1. Close all open or hidden instances of OBS Studio including third-party forks (Streamlabs, Streamelements, etc.).
2. Download the archive with "Ubuntu" in the name and select which compiler it should have been built with:
    - **GCC**: Allows for debugging and tracing but sacrifices some performance and space for it. If anything goes wrong, OBS Studio will display the "OBS has crashed" dialog.
    - **Clang**: Higher performance and compatibility by sacrificing debugging and tracing for it. If anything goes wrong, OBS Studio will simply disappear with a SEGFAULT.
3. Extract the archive to `~/.config/obs-studio/`.
    - We do not support Flatpak due to its unusual restrictions which disallows or restricts core functionality with no way to adjust it.
4. Done. You can now launch OBS Studio and StreamFX should be available.

## MacOS
1. Close all open or hidden instances of OBS Studio including third-party forks (Streamlabs, Streamelements, etc.).
2. Download the `.pkg` Installer with "Mac" in the name.
    * We do not sign our binaries which may result in a "malicious binary" warning. This warning can be safely ignored if you downloaded StreamFX from [official sources](https://www.patreon.com/collection/119635).
3. Run the installer by Option-Clicking (Right Click) on the `.pkg` file and selecting _Open_.
    * A dialog will open because of this and you are required to press "Open" to continue with installation.
4. Follow the *Package Installer* until it asks for _Installation Type_.
5. On the _Installation Type_ page you need to click _Change Install Location..._ and select _Install for me only_ then click _Continue_.
    * If the *Package Installer* asks for permission to access your files you can safely decline it as System-wide installs aren't supported.
6. Click _Install_ to continue with installation.
7. Finish the installation by clicking _Close_.
8. Done. You can now launch OBS Studio and StreamFX should be available.