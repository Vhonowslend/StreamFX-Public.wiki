> [!WARNING]
> # ⚠️ StreamFX is NOT abandoned or defunct! ⚠️
> **Development continues.** StreamFX has moved to a paid-only release. This wiki only describes the older free version.
>
> **➡️ [Get the current release](https://www.patreon.com/collection/119635?view=expanded) ⬅️**

---

# Upscaling (Filter) 🔴 ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg)
Supercharge your content with high quality upscaling with many different algorithms! Whether it's a cheap Camera, low res game content, old stream recordings or even Art, this filter can help you achieve that extra bit of High Definition in your scenes. 

**⚠ This feature is not available if none of the supported providers are available. ⚠**

<details><summary>Version Information</summary>

| Status       | Version |
|--------------|---------|
| 🔴Added      | 0.11    |
| 🟠Unstable   | N/A     |
| 🟢Stable     | N/A     |
| ⚠️Deprecated | N/A     |
| ❌Removed    | N/A     |

</details>

## Settings

### NVIDIA® Video Super-Resolution
#### Strength
How strongly should the effect be applied? Stronger effects require cleaner, less noisy inputs to look good, while lower values may not look quite as good with a high quality input.

#### Scale
The scale of the output in percent, with high values also limiting the maximum input size that can be upscaled. If the input size exceeds the maximum input size, it will be resampled with linear sampling, which may reduce upscaling quality. High scale values may require a lot of VRAM and GPU time.

### Advanced
#### Provider
Select which provided upscaler functionality should be used to scale up the footage. See further down for the available super resolution providers.

# Supported Providers
## NVIDIA® Video Super-Resolution, powered by NVIDIA® Broadcast ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) 
Enhance your video quality with AI! This provider can upscale content to 4K as well as remove encoding artifacts, so you can always get great quality regardless of the source. Requires a Tensor-capable GPU (Turing 2060 or higher, Ampere 3060 or higher), as well as the latest [NVIDIA Video Effects SDK Redistributable](https://www.nvidia.com/broadcast-sdk-resources/).