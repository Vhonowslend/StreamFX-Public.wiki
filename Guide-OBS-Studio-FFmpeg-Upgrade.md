# How to upgrade OBS Studio's FFmpeg
In order to support some of its features, OBS Studio opted to use an [older FFmpeg version with some patches](https://github.com/obsproject/FFmpeg/tree/n4.2.4-plus-srt-and-flv-fixes), built without many of the supported features. While this does mean a smaller installation size, it also means you are missing out on new features, fixes and improvements that come with newer versions and full builds of FFmpeg. But that doesn't restrict you from modifying your own OBS Studio towards the future!

## Windows ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg)




## Linux ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg)
While Linux is usually the complicated one, in this case its the easiest. OBS Studio links against the system-wide FFmpeg binaries, so simply update those to the latest version. Alternatively you can build FFmpeg with all its dependencies yourself and even enjoy some additional features that can't be distributed normally.

