> [!WARNING]
> # ⚠️ StreamFX is NOT abandoned or defunct! ⚠️
> **Development continues.** StreamFX has moved to a paid-only release. This wiki only describes the older free version.
>
> **➡️ [Get the current release](https://www.patreon.com/collection/119635?view=expanded) ⬅️**

---

# Virtual Greenscreen (Filter) 🔴 ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg)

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

- Turing (RTX 20xx) Redistributables: https://international.download.nvidia.com/Windows/broadcast/sdk/VFX/nvidia_video_effects_sdk_installer_v0.7.2_turing.exe
- Ampere (RTX 30xx) Redistributables: https://international.download.nvidia.com/Windows/broadcast/sdk/VFX/nvidia_video_effects_sdk_installer_v0.7.2_ampere.exe
- Ada (RTX 40xx) Redistributables: https://international.download.nvidia.com/Windows/broadcast/sdk/VFX/nvidia_video_effects_sdk_installer_v0.7.2_ada.exe