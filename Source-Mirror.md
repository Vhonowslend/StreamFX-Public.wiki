> [!WARNING]
> # ⚠️ StreamFX is NOT abandoned or defunct! ⚠️
> **Development continues.** StreamFX has moved to a paid-only release. This wiki only describes the older free version.
>
> **➡️ [Get the current release](https://www.patreon.com/collection/119635?view=expanded) ⬅️**

---

# Source Mirror Source
Clone any Source or Scene and apply completely new and different filters to both audio and video again - without touching the original! **Note:** Audio may be delayed by as much as `(1 / SampleRate) * 1024` due to how Audio capturing works.

⚠️ **Attention:** As of version 1.0.0 Beta 678 all Source Mirrors are automatically migrated to the [new Spout/Sink system](Source-Filter-Spout-Sink)

![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg) ![MacOS](https://streamfx.xaymar.com/assets/platforms/platform-macos.svg)

<details><summary>Version Information</summary>

| Status       | Version |
|--------------|---------|
| 🔴Added      | 0.4     |
| 🟠Unstable   | 0.7     |
| 🟢Stable     | 0.8     |
| ⚠️Deprecated | 0.12     |
| ❌Removed    | 1.0b678     |

</details>

## Options
### Source
Select the source or scene to clone.

### Enable Audio
Enables audio mirroring, which allows you to filter audio again.

### Audio Layout
Overrides the audio layout that is used for the output. Note that the audio layout usually is correctly detected, as libOBS mixes everything to the configured audio layout even if it is mono or multi-channel.