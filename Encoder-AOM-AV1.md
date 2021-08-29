# AV1 (via AOM) ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg) ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg)

<details><summary>Version Information</summary>

**Added:** 0.11  
**Deprecated:** Never  
**Removed:** Never  

</details>

## Guides

## Settings

### Presets

#### Usage
The intended usage of the encoder, with each option having its own benefits and drawbacks:

- **Good Quality**: Favor quality over low encoding time, which might make real time encoding impossible.
- **Real Time**: Favor low encoding time over quality, which might result in much worse video quality.
- **All Intra-Frame**: Encode Intra-Frames only, also known as Intra-only encoding.

#### CPU Usage
Target CPU usage which the encoder should attempt to reach, with higher CPU usage being linked to higher quality encoding. Note that going too high might end up in extreme amounts of encoding lag and skipped frames.

