# ![StreamFX Logo](https://raw.githubusercontent.com/Xaymar/obs-StreamFX/master/media/logo.png)
Bring your setup to the modern day with StreamFX! With several super fast filters, new ways to build your scenes, and new encoders you can now take your stream even further. Create cool new scenes with 3D effects, make something glow or have a shadow, or blur out content - the choice is yours!

[![CI](https://github.com/Xaymar/obs-StreamFX/workflows/CI/badge.svg)](https://github.com/Xaymar/obs-StreamFX/actions) [![Crowdin](https://badges.crowdin.net/obs-stream-effects/localized.svg)](https://crowdin.com/project/obs-stream-effects)

## Already enjoying the benefits of StreamFX? Then support it on Github Sponsors or Patreon!
The StreamFX project is only possible through your support, either as a [translator](https://github.com/Xaymar/obs-StreamFX/issues/36) or as a Supporter on either Patreon or Github. Your support helps keep StreamFX free from Ads, even if it's just translating a few lines per month, or 1$ per month. If continuous support isn't your thing, maybe a one-time donation via [PayPal](https://paypal.me/xaymar) is?

[![Patreon](https://user-images.githubusercontent.com/437395/106462708-bd602980-6496-11eb-8f35-038577cf8fd7.jpg)](https://patreon.com/xaymar) [![button-github](https://user-images.githubusercontent.com/437395/106463119-48412400-6497-11eb-9934-baed8e0bdd73.png)](https://github.com/sponsors/xaymar)

## Features
### New Sources/Filters/Transitions
* [3D Transform (Filter)](Filter-3D-Transform) ![Unstable](https://streamfx.xaymar.com/media/states/state-unstable.svg)  
  Transform any Source or Scene in 3D! *(Not a replacement for a true 3D scene, like in XSplit.)*
* [Blur (Filter)](Filter-Blur) ![Unstable](https://streamfx.xaymar.com/media/states/state-unstable.svg)  
  Add a blur to any source to hide unwanted content or create stunning new effects!
* [Color Grading (Filter)](Filter-Color-Grade) ![Stable](https://streamfx.xaymar.com/media/states/state-stable.svg)  
  Professional and fast real-time color grading, just like in your favourite Video Editing software!
* [Displacement Map (Filter)](Filter-Displacement-Map) ![Unstable](https://streamfx.xaymar.com/media/states/state-unstable.svg)  
  Per-pixel displacement with static normal maps.
* [Dynamic Mask (Filter)](Filter-Dynamic-Mask) ![Unstable](https://streamfx.xaymar.com/media/states/state-unstable.svg)  
  Perform advanced masking on any source with any other source!
* [NVIDIA Face Tracking](Filter-NVIDIA-Face-Tracking) ![Experimental](https://streamfx.xaymar.com/media/states/state-experimental.svg)  
  Automatically track and zoom to keep your face in the frame! *(Exclusive to NVIDIA RTX GPUs)*
* [SDF Effects](Filter-SDF-Effects) ![Experimental](https://streamfx.xaymar.com/media/states/state-experimental.svg)  
  Add inner and outer shadow, glow and outlines to any source or scene!
* [Shader](Source-Filter-Transition-Shader) ![Stable](https://streamfx.xaymar.com/media/states/state-stable.svg)  
  Use your own HLSL effect files as a source, filter or transition.
* [Source Mirror](Source-Mirror) ![Stable](https://streamfx.xaymar.com/media/states/state-stable.svg)  
  Create a mirror of any source without any overhead, and filter both video and audio again.

### New Encoders
* [AMD AMF H264 & H265 (via FFmpeg)](https://github.com/Xaymar/obs-StreamFX/wiki/Encoder-FFmpeg-AMF) ![Experimental](https://streamfx.xaymar.com/media/states/state-experimental.svg)  
  Zero-Copy H.264 (AVC) and H.265 (HEVC) encoders with far more customization options for your specific use case.
* [Apple ProRes (via FFmpeg)](https://github.com/Xaymar/obs-StreamFX/wiki/Encoder-Apple-ProRes) ![Stable](https://streamfx.xaymar.com/media/states/state-stable.svg)  
  Record in one of the best supported intermediate formats for video editors in OBS Studio! *(Requires a powerful CPU)*
* [NVIDIA NVENC H264 & H265 (via FFmpeg)](https://github.com/Xaymar/obs-StreamFX/wiki/Encoder-FFmpeg-NVENC) ![Stable](https://streamfx.xaymar.com/media/states/state-stable.svg)  
  Zero-Copy H.264 (AVC) and H.265 (HEVC) encoders with far more customization options for your specific use case.

## Support the StreamFX project!
Like any other free project, StreamFX relies on donations to be continuously developed and stay free. If StreamFX helped you, consider helping the StreamFX project by making a one time donation via [PayPal](https://www.paypal.me/xaymar), or a continuous donation via [Patreon](https://www.patreon.com/Xaymar) or [Github Sponsors](https://github.com/sponsors/Xaymar)!

## Contributing
There's two ways you can directly contribute to the project. One is by [submitting translations into your language on Crowdin](https://crowdin.com/project/obs-stream-effects), and the other is [by contributing code to the project](https://github.com/Xaymar/obs-StreamFX/blob/master/CONTRIBUTING.md).