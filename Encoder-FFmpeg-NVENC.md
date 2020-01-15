# NVidia NVENC with FFmpeg Encoders
The NVidia NVENC integration in FFmpeg is powerful, yet simple to use. All the settings that you usually need to specify on the command line have an easy to remember user interface that does not get in the way of the most important person: you, the user, and the owner of the device. After all, what is worse than not knowing what your device is doing?

# Getting Started
The first step to using the encoder is to select it as an encoder. You will find both H.264/AVC and H.265/HEVC exposed to you in the Advanced Output Mode, and once you've selected which one you'd like to use, it is time to configure it.

# Encoder Options
## Preset
Just like the name implies, this applies a preset that is only applied of settings are left to their default value. Some settings may have a "Default" entry, others may have a value of -1 or 0 to imply a default setting, and some might not allow a default value at all and must be specified at all times.

## Rate Control Options
These settings control how the encoder deals with the actual encoding, such as bitrate, quantizer and other things.

### Mode
Nvidia NVENC offers multiple modes of encoding, some of which are not widely known or used. This is a basic overview of them:

* Constant Quantization Parameter (CQP): Fixed quality with no compression other than the value specified as the QP. This is the best setting for recordings that are going to be used for editing later.
* Variable Bitrate (VBR): Uses Target and Maximum bitrate to control output, usually best for home-network streaming. Also available in High Quality (VBR_HQ) which performs extra work.
* Constant Bitrate (CBR): Uses Target Bitrate to achieve a fixed bitrate at the cost of quality and compression. Also available in High Quality (CBR_HQ) which performs extra work.
* Low Delay High Quality Constant Bitrate (CBR_LQ_HQ): Constant Bitrate with Lookahead, Two-Pass, B-Frames and other features constrained or disabled to achieve a very low latency down to less than a single frame. Depending on the footage and settings, this can achieve quality similar to CBR or CBR_HQ.

#### Alternative Modes that do not appear in the selection:
* Target Quality: Encode to reach a certain quality while compressing areas that don't need a low compression factor to look the same. Similar to x264/x265 CRF mode. To use this you have to set:
    * Rate Control Mode to Variable Bitrate or High Quality Variable Bitrate (latter is preferred),
    * Bitrate Target to 0,
    * Bitrate Maximum to 0,
    * Quality Target to non-zero.

### Two Pass
Enables a second pass over the video footage that adjust the compression values in a frame to produce better quality. Works together with Look Ahead to drastically improve quality on Pascal and Turing hardware. This option uses the CUDA part of the GPU for processing, so a high value costs an equal amount of GPU usage.

### Look Ahead
Specifies the number of frames to look at before encoding to make better compression decisions in VBR and CBR mode. This is similar to 2 pass encoding in x264 and x265, and will get very close to the best possible bitrate for a specific scene. This option uses the CUDA part of the GPU for processing, so a high value costs an equal amount of GPU usage. On Turing hardware this option also allows for better decision making on multiple reference frames, which can lead to drastically improved quality rivalling x264 medium and closing in on x264 slow in some games.

### Adaptive I-Frames (aka scenecut, no-scenecut)
Enables insertion of I-Frames at scenecuts which improve compression efficiency over P-Frames that would require more data. This may not be compatible with streaming and defaults to disabled for this reason. Only effective if Look Ahead is set to a value other than 0.

### Adaptive B-Frames
Enables insertion of B-Frames instead of P-Frames where B-Frames were detected to be more efficient. This can lead to massive improvement in compressed footage quality, but not all players can work well with this. Look Ahead must be set to at least 2 times the number of B-Frames for this to produce better quality, otherwise it might reduce quality or not do anything.






