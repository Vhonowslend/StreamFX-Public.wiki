# NVIDIA NVENC (via FFmpeg)
With the new NVIDIA NVENC integration through FFmpeg you can achieve greater recording and stream quality, at no extra expense. Since it simply uses the FFmpeg integration and exposes it to OBS Studio, including all the necessary zero-copy logic, you can switch your stream over, set some parameters, and get started with a higher quality stream right now!

## Settings
*This encoder shares some settings between all other FFmpeg based encoders. Please take a look at [this document](#) to learn more about them.*

#### Preset
Changes the default values for all encoder settings except for a few FFmpeg settings like Bitrate. The default value for fields varies between `-1` or an actual `Default` entry. This can be used as a good baseline to create customized configurations on, as most of the time the `High Quality` preset performs well enough for streaming, while the `High Performance` preset is great for Constant Quantization Parameter (CQP) recording.

### H264
Settings exclusive to H.264/AVC encoding.

#### Profile
The profile determines which features in the codec are supposed to be enabled, with each higher option requiring additional encoder work. While the `Baseline` profile has the widest support compared to `Main` or `High`, most devices released within the last 5-10 years should have no issues with `High`.

Generally it is recommended to either pick `Main` if you're targeting devices around the iPhone 3 timespan, and `High` if you're targeting devices within the last 7.5 years. If the platform offers transcoding, you can freely choose the `High` profile, with some exceptions (such as Mixer and WebRTX based platforms).

#### Level
Level determines the maximum macroblocks per second, which limits the resolution and framerate, while also affecting some other things like the maximum number of B-Frames. Ideally this should be left at Automatic, or set to any value equal to or above `4.2`. Note that higher values, especially `5.1` and above require much more recent devices.

### H265
Settings exclusive to H.265/HEVC encoding.

#### Profile
The profile determines which features of the codec are available and enabled, while also affecting other restrictions. The `Main` profile is capable of 8-bit, `Main 10-bit` is capable of 10-bit, and `Range Extended` is capable of more than 10-bit. Any of these profiles are capable of 4:2:0, 4:2:2 and 4:4:4, however the [support depends on the installed hardware](https://developer.nvidia.com/video-encode-decode-gpu-support-matrix). 

#### Tier
Bitrate limitations are controlled with the Tier and Level setting. The `Main` tier is usually meant for network streaming, while the `High` tier is more aimed towards intermediate storage.

#### Level
Just like in H264/AVC, the Level determines the maximum macroblocks and the maximum bitrate as well. This affects the maximum possible resolution and quality at any given level. Unlike H264/AVC however, the support for Levels, Tiers and Profiles depends on the power of the target device instead of the age. This setting is best left at `Automatic`, as the encoder knows what the ideal setting is for the given resolution, framerate, profile, tier and bitrate.

### Rate Control Options
Settings that control the final quality and size.

#### Mode
NVIDIAs NVENC offers several different options for bitrate control, such as `CBR`, `VBR`, `CQP` and `CQ`. Each mode has different targets, which have to be taken into account when selecting the mode to use:

* **Constant Quantization Parameter** (CQP) is used for indistinguishable or lossless recording. It produces constant compression output, based on the values set in the Quantization Parameters, with lower values being large while also being higher quality.
* **Constant Bitrate** (CBR) is used for streaming on older protocols where a relatively constant and controllable packet size matters a lot. CBR uses the Buffer Size and Bitrate Limits to achieve its goal. There is also a **High Quality** variant of this which enables additional options by default.
* **Variable Bitrate** (VBR) is used for local archiving as well as for modern streaming protocols. It can save space when there isn't much to encode, which pushing out high quality content when it matters. VBR uses the Buffer Size, Bitrate Limits and Quantization Parameters to achieve its goal. This also comes with a **High Quality** variant that enables additional options by default.
* **Constant Quality** (CQ) is, like the name implies, a constant quality encoding method with the option of having an upper bitrate limit. This mode could be considered similar to x264s CRF, and achieves comparable quality. It is enabled by setting the `Mode` to any of the VBR options, setting `Buffer Size` and `Target Bitrate` to 0, while setting the `Target Quality` to a value between 0 and 100.

#### Two Pass
Enables or disables the second pass, which allows for some higher quality but more costly encoding features that rely on CUDA resources and cut more into the game's framerate. In most optimized games keeping this enabled should not cause any significant change, while drastically increasing the quality of the encoded content.

##### Look Ahead
The number of frames to "look ahead", achieved by increasing the encoding delay by N frames. Setting this to 0 disables look ahead, which also disables both 'Adaptive I/B-Frames' options automatically. Values above N (N=8 on Maxwell/Pascal, N=24 on Turing) do not increase quality as much as values up to that point.

#### Adaptive I-Frames
Adaptively insert I-Frames instead of P- or B-Frames when the use of such a frame would increase quality. Similar to x264s scenecut option, and seems to work fine for streaming services like Twitch and YouTube.

#### Adaptive B-Frames
Adaptively insert B-Frames instead of P-Frames when the use of such a frame would increase quality.

#### Buffer Size
Defines the ideal upper boundary for the bitrate over twice the Keyframe Interval duration.

### Limits
#### Target Bitrate
Ideal target bitrate to achieve, if possible.

#### Maximum Bitrate
Ideal maximum bitrate to achieve in VBR or CQ mode.

#### Target Quality

### Quantization Parameters

#### Minimum/Maximum QP

#### I/P/B-Frame QP






# ==== Things past here have not been updated ====


### Two Pass
Enables a second pass over the video footage that adjust the compression values in a frame to produce better quality. Works together with Look Ahead to drastically improve quality on Pascal and Turing hardware. This option uses the CUDA part of the GPU for processing, so a high value costs an equal amount of GPU usage.

### Look Ahead
Specifies the number of frames to look at before encoding to make better compression decisions in VBR and CBR mode. This is similar to 2 pass encoding in x264 and x265, and will get very close to the best possible bitrate for a specific scene. This option uses the CUDA part of the GPU for processing, so a high value costs an equal amount of GPU usage. On Turing hardware this option also allows for better decision making on multiple reference frames, which can lead to drastically improved quality rivalling x264 medium and closing in on x264 slow in some games.

### Adaptive I-Frames (aka scenecut, no-scenecut)
Enables insertion of I-Frames at scenecuts which improve compression efficiency over P-Frames that would require more data. This may not be compatible with streaming and defaults to disabled for this reason. Only effective if Look Ahead is set to a value other than 0.

### Adaptive B-Frames
Enables insertion of B-Frames instead of P-Frames where B-Frames were detected to be more efficient. This can lead to massive improvement in compressed footage quality, but not all players can work well with this. Look Ahead must be set to at least 2 times the number of B-Frames for this to produce better quality, otherwise it might reduce quality or not do anything.

### Buffer Size
Specifies the buffer size used for bitrate constrained compression modes over the keyframe interval. It is best set to be (Keyframe Interval in Seconds * Bitrate Target), so with a Keyframe Interval of 2 seconds and a Bitrate Target of 6000 it should be set to 12000. In case you're streaming with very limited internet, you might achieve better results with a buffer size of exactly the Bitrate Target, at the cost of quality.

## Bitrate Limits
Specifies the Target, Minimum and Maximum bitrate in bitrate-constrained rate control modes.

## Quality Limits
Specifies the Target, Minimum and Maximum quality in quality-constrained rate control modes.

## Quantization PArameters
Specifies the Quanization Parameter for I-, P- and B-Frames. In VBR mode specifies the initial I-, P- and B-Frame Quantization Parameter instead.

## Adaptive Quantization
### Spatial Adaptive Quantization
Enables Spatial Adaptive Quantization which works on the same frame and may improve compression at the cost of overall clarity.

#### Spatial Adaptive Quantization Strength
Controls how aggressive Spatial Adaptive Quantization is. Values closer to 1 are less aggressive while values closer to 15 are super aggressive. 

### Temporal Adaptive Quantization
Enables Temporal Adaptive Quantization which works over multiple frames and may improve clarity at the cost of some GPU usage. 

## Other Options
### Maximum B-Frames
Specifies the maximum number of B-Frames to be used while encoding. B-Frames are P-Frames which can look at a frame that is in drawn after them but decoded earlier to improve compression. 

**Note:** If Adaptive B-Frames is disabled this may specify the exact number of B-Frames and is not treated as an up-to value, which may drastically reduce quality instead.  
**Note:** Only Turing NVENC and newer have support for B-Frames in H.265/HEVC, setting the value to anything but 0 on earlier hardware will make the encoder fail to start.

### B-Frame Reference Mode
Defines the way B-Frames are referenced. This option is partially broken and best left at 'Only (# of B-Frames)/2 will be used for references' as the other value doesn't work at all.

### Zero Latency
Removes reordering delay.

### Weighted Prediction
Enables weighted prediction for encoding, but can't be used together with B-Frames. Theorethically improves quality, but does so less than B-Frames do.

### Non-reference P-Frames
Allows for creation of P-Frames that can't or aren't referenced by any other frame in order to improve compression. May have a negative impact on performance and quality.