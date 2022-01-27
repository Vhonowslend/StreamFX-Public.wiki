# Virtual Greenscreen (Filter) ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg)

**⚠ This feature is not available if none of the supported providers are available. ⚠**

<details><summary>Version Information</summary>

| Status     | Version |
|------------|---------|
| Added      | 0.11    |
| Unstable   | N/A     |
| Stable     | N/A     |
| Deprecated | N/A     |
| Removed    | N/A     |

</details>

## Guides
* [OBS Background Removal Filter WITHOUT A Green Screen!](https://www.youtube.com/watch?v=3UNhCrFXGZw) by nutty

## Settings

### NVIDIA® Greenscreen
#### Mode
- Performance: Sacrifice quality for speed.
- Quality: Sacrifice speed for quality.

### Advanced
#### Provider
Select which provided upscaler functionality should be used to scale up the footage. See further down for the available super resolution providers.

# Supported Providers
## NVIDIA® Greenscreen, powered by NVIDIA® Broadcast ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) 
Virtual Greenscreen created with state-of-the-art machine learning networks. Introduces roughly 2 frames of processing latency, so adjust your sync offset according to that. Requires a Tensor-capable GPU (Turing 2060 or higher, Ampere 3060 or higher), as well as the latest [NVIDIA Video Effects SDK Redistributable](https://www.nvidia.com/broadcast-sdk-resources/).