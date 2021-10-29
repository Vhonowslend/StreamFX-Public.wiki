# Auto-Framing (Filter) ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg)
Automatically frame your face, through the power of Machine Learning! This filter simulates what it's like to have a professional camera operator follow your every move on stage, never missing a beat. Get rid of your old manual cropping, and let modern technology handle what should be automatically happening.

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
All options related to Tracking and Tracking capabilities.

#### Mode
Tracking can be done in several modes, each with their own advantages and drawbacks. 

##### Solo
Ideal for creators which don't need to have more than a single person be in the video feed. This mode tracks only a single face, and depending on the Provider might improve stability of tracking drastically.

##### Group
If one is not enough, Group tracking combines many people into one frame with relatively high accuracy. Great for couch-coop with video feeds.

#### Frequency
How often Tracking should be performed (in seconds)? Lower values increase tracking precision, but also increase system usage.

### Motion Options
Motion related options.

#### Smoothing


#### Prediction

### Framing Options
Framing related options.

#### Stability

#### Padding
The padding for each tracked frame in `px` or `%`, with the latter being relative to the tracked frame size.

#### Offset
The offset for each tracked frame in `px` or `%`, with the latter being relative to the tracked frame size.

#### Aspect Ratio

### Advanced
#### Provider
Select which provided tracking functionality should be used to scale up the footage. See further down for the available tracking providers.

# Supported Providers
## NVIDIA® Face Tracking, powered by NVIDIA® Broadcast ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) 
Requires a Tensor-capable GPU (Turing 2060 or higher, Ampere 3060 or higher), as well as the latest [NVIDIA AR SDK Redistributable](https://www.nvidia.com/broadcast-sdk-resources/).