# Video Super Resolution (Filter) ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg)
TODO

<details><summary>Version Information</summary>

**Added:** 0.11  
**Deprecated:** Never  
**Removed:** Never  

</details>

## Guides

## Settings

### Advanced
#### Provider
Select which provided upscaler functionality should be used to scale up the footage. See further down for the available super resolution providers.

## Supported Providers
### NVIDIA Video Super-Resolution, powered by NVIDIA Broadcast ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) 
The Super-Resolution effect from the NVIDIA Maxine SDKs, which requires a Tensor capable GPU (such as Turing or Ampere), and the latest [NVIDIA Video Effects SDK Redistributable](https://www.nvidia.com/en-gb/geforce/broadcasting/broadcast-sdk/resources/). It has the following options:

#### Strength
How strongly should the effect be applied? Stronger effects require cleaner, less noisy inputs to look good, while lower values may not look quite as good with a high quality input.

#### Scale
The scale of the output in percent, with high values also limiting the maximum input size that can be upscaled. If the input size exceeds the maximum input size, it will be resampled with linear sampling, which may reduce upscaling quality. High scale values may require a lot of VRAM and GPU time.
