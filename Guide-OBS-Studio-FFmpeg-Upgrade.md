# How to upgrade OBS Studio's FFmpeg
In order to support some of its features, OBS Studio opted to use an [older FFmpeg version with some patches](https://github.com/obsproject/FFmpeg/tree/n4.2.4-plus-srt-and-flv-fixes), built without many of the FFmpeg features. While this does mean a smaller installation size, it also means you are missing out on new features, fixes and improvements that come with newer versions and full builds of FFmpeg. But that doesn't restrict you from modifying your own OBS Studio towards the future!

### ⚠ This is a destructive process with potential harsh side effects! ⚠
Modifying core OBS Studio files without rebuilding OBS Studio entirely is a dangerous process that voids all support promises the authors of OBS Studio and StreamFX make. This process can only be reverted by reinstalling OBS Studio, and is as such not recommended for beginners who have no idea what this even does.

## Windows ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg)
### FFmpeg 4.4
0. Ensure OBS Studio has been closed first.
1. Locate where OBS Studio is installed, which by default is `C:\Program Files\obs-studio`.
2. In the OBS Studio installation directory, now enter `bin` and then `64bit`.
3. Verify that `avcodec-58.dll` exists in this directory, if so you can continue with step 4.
4. Download FFmpeg version 4.4 **shared GPLv3** from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) or [BtbN](https://github.com/BtbN/FFmpeg-Builds/releases).
5. From the archive, only extract `.dll` files into the directory you opened in step 2, and replace all matching files.
6. Now launch OBS Studio and enjoy the updated FFmpeg with all the "optional" components and features!

## Linux ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg)
While Linux is usually the complicated one, in this case its the easiest. OBS Studio links against the system-wide FFmpeg binaries, so simply update those to the latest version. Alternatively you can build FFmpeg with all its dependencies yourself and even enjoy some additional features that can't be distributed normally.