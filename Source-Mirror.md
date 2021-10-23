# Source Mirror Source  ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg) ![MacOS](https://streamfx.xaymar.com/assets/platforms/platform-macos.svg) ![Stable](https://streamfx.xaymar.com/assets/states/state-stable.svg)
Create a clone of any source or scene and filter both video and audio again! This source allows you to create duplicates with their own filters that have a near-zero impact on performance. Audio is slightly delayed due to how libOBS works, you can expect audio to be `(1 / SampleRate) * 1024 seconds` behind.

<details><summary>Version Information</summary>

| Status     | Version |
|------------|---------|
| Added      | 0.4     |
| Unstable   | N/A     |
| Stable     | N/A     |
| Deprecated | N/A     |
| Removed    | N/A     |

</details>

## Media
[![Source Mirror used to filter a video device again](https://cdn.xaymar.com/private/2020-05-10/2020-05-10T17-17-13_obs64_NormalGoldenrodBilby-thumbnail.jpg)](https://cdn.xaymar.com/private/2020-05-10/2020-05-10T17-17-13_obs64_NormalGoldenrodBilby.jpg)

## Options
### Source
Select the source or scene to clone.

### Enable Audio
Enables audio mirroring, which allows you to filter audio again.

### Audio Layout
Overrides the audio layout that is used for the output. Note that the audio layout usually is correctly detected, as libOBS mixes everything to the configured audio layout even if it is mono or multi-channel.