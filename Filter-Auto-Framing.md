# Auto-Framing (Filter) ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg)
Perfectly frame your face without requiring manual cropping, through the power of Machine Learning! This filter simulates what it is like to have a professional camera operator follow your every move on stage, replacing the need to manually crop the video feed.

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

## Options

### Tracking Options

#### Mode

#### Frequency

### Motion Options

#### Smoothing

#### Prediction

### Framing Options

#### Stability

#### Padding

#### Offset

#### Aspect Ratio

### Advanced
#### Provider
Select which provided upscaler functionality should be used to scale up the footage. See further down for the available tracking providers.

# Supported Providers
## NVIDIA® Face Tracking, powered by NVIDIA® Broadcast ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) 
Requires a Tensor-capable GPU (Turing 2060 or higher, Ampere 3060 or higher), as well as the latest [NVIDIA AR SDK Redistributable](https://www.nvidia.com/broadcast-sdk-resources/).