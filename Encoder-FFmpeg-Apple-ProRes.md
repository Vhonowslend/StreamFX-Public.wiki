> [!WARNING]
> # ⚠️ StreamFX is NOT abandoned or defunct! ⚠️
> **Development continues.** StreamFX has moved to a paid-only release. This wiki only describes the older free version.
>
> **➡️ [Get the current release](https://www.patreon.com/collection/119635?view=expanded) ⬅️**

---

# Apple ProRes (via FFmpeg) 🟢![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg) ![MacOS](https://streamfx.xaymar.com/assets/platforms/platform-macos.svg)
Apple ProRes is a high quality intermediate codec used for insanely fast editing performance, at the cost of extreme CPU, Memory and Disk requirements compared to other codecs. The implemenation here is derived from reverse engineered work, which many claim to be inferior, but that has yet to actually be proven with proper data and comparison.

<details><summary>Version Information</summary>

| Status       | Version |
|--------------|---------|
| 🔴Added      | 0.8     |
| 🟠Unstable   | 0.9     |
| 🟢Stable     | 0.10     |
| ⚠️Deprecated | N/A     |
| ❌Removed    | N/A     |

</details>

## Settings
*This encoder shares some settings between all other FFmpeg based encoders. Please take a look at [this document](Encoder-FFmpeg) to learn more about them.*

#### Profile
The profile/preset at which to encode ProRes footage at. Depending on the FFmpeg version, the following may be available:

* **422 Proxy (APCO)**: YUV 4:2:2 Subsampling
* **422 Lite/LT (APCS)**: YUV 4:2:2 Subsampling
* **422 Standard (APCN)**: YUV 4:2:2 Subsampling
* **422 High Quality/HQ (APCH)**: YUV 4:2:2 Subsampling
* **4444 High Quality/HQ (AP4H)**: YUVA 4:4:4:4 Subsampling
* **4444 Extreme Quality/XQ (AP4X)**: YUVA 4:4:4:4 Subsampling