> [!WARNING]
> # ⚠️ StreamFX is NOT abandoned or defunct! ⚠️
> **Development continues.** StreamFX has moved to a paid-only release. This wiki only describes the older free version.
>
> **➡️ [Get the current release](https://www.patreon.com/collection/119635?view=expanded) ⬅️**

---

# Denoising Filter 🔴 ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg)
Tired of noisy output from your Camera? Then look no further than this filter! It reduces noise while leaving most of the details in tact, perfect for your no-light streams, IRL walks or any other kind of noisy footage.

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
### NVIDIA® Denoising
#### Strength
How strong should the denoising effect be? Weaker effects preserve texture more, while stronger effects may turn a rough surface into a perfectly smooth one. 

### Advanced
#### Provider
Select which provided denoising functionality should be used to clean up the footage. See further down for the available denoising providers.

## Supported Providers
### NVIDIA® Denoising, powered by NVIDIA® Broadcast ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) 
Requires a Tensor capable GPU, such as Turing or Ampere. Only available when the correct [NVIDIA Video Effects SDK Redistributable](https://www.nvidia.com/en-gb/geforce/broadcasting/broadcast-sdk/resources/) is installed.

- Turing (RTX 20xx) Redistributables: https://international.download.nvidia.com/Windows/broadcast/sdk/VFX/nvidia_video_effects_sdk_installer_v0.7.2_turing.exe
- Ampere (RTX 30xx) Redistributables: https://international.download.nvidia.com/Windows/broadcast/sdk/VFX/nvidia_video_effects_sdk_installer_v0.7.2_ampere.exe
- Ada (RTX 40xx) Redistributables: https://international.download.nvidia.com/Windows/broadcast/sdk/VFX/nvidia_video_effects_sdk_installer_v0.7.2_ada.exe
