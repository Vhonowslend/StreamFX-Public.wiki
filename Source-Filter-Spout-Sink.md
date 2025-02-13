# Spout/Sink (Source, Filter)
The Spout/Sink feature is a new way to clone resources (like audio, video, and textures) that enables new and exciting effects that were previously impossible. Unlike its predecessor Source Mirror it properly deduplicates resources, handles sRGB and HDR, can support recursion properly, and even has built-in delay functionality. Even raw video can now be duplicated properly, allowing for effect chains to split prior to them being turned into video textures.

It is also now possible to clone from anywhere in the filter chain due to each Spout being a filter - before, during or after is now your choice! No need to plan out complex filter chains where each branch is carefully selected, just split it whenever by adding a Spout filter in the right place.

**Notice:** As of v1.0.0 Beta 678, all Source Mirrors are automatically migrated to Spout/Sink behind the scenes, adding new filters where needed.

<details><summary>Version Information</summary>

| Status       | Version |
|--------------|---------|
| 🔴Added      | 1.0b557 |
| 🟠Unstable   | 1.0b596 |
| 🟢Stable     | 1.0b678 |
| ⚠️Deprecated | N/A     |
| ❌Removed    | N/A     |

</details>

#### Features
- Audio, Video Frame, and Video Texture cloning from anywhere in the filter chain.
- Built-in Delay option, removing the need for an additional filter on cloned resources.
- Out of the box support for sRGB rendering and HDR color.
- Detection and handling of recursion with automatic delay insertion to resolve the issue.
- Resource deduplication where possible, freeing up a significant chunk of CPU and GPU time and memory for complex effect chains.

#### Media
[![YouTube](https://img.youtube.com/vi/bYdmYnl_KL0/mqdefault.jpg)](https://www.youtube.com/watch?v=bYdmYnl_KL0)

## Components
### Consumer
#### Spout
#### Delay

### Producer
#### Identifier
#### Name

### Sink (Audio & Video Frame)
#### Settings
##### Audio Sink
See [Consumer](#Consumer).

##### Video Frame Sink
See [Consumer](#Consumer).

### Sink (Audio & Video Texture) [Source]
#### Settings
##### Audio Sink
See [Consumer](#Consumer).

##### Video Texture Sink
See [Consumer](#Consumer).

### Spout (Audio) [Filter]
#### Settings
See [Producer](#Producer).

### Spout (Video Frame) [Filter]
#### Settings
See [Producer](#Producer).

### Spout (Video Texture) [Filter]

#### Settings
See [Producer](#Producer).

