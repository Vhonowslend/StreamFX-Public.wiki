# ![StreamFX](https://raw.githubusercontent.com/Xaymar/obs-StreamFX/master/media/logo.png)
Bring your setup to the modern day with StreamFX! With several super fast filters, new ways to build your scenes, and new encoders you can now take your stream even further. Create cool new scenes with 3D effects, make something glow or have a shadow, or blur out content - the choice is yours!

[![CI](https://github.com/Xaymar/obs-StreamFX/workflows/CI/badge.svg)](https://github.com/Xaymar/obs-StreamFX/actions) [![Crowdin](https://badges.crowdin.net/obs-stream-effects/localized.svg)](https://crowdin.com/project/obs-stream-effects)  


## Support StreamFX on Patreon or GitHub Sponsors!
The StreamFX project is only possible through your support, either as a [translator](https://github.com/Xaymar/obs-StreamFX/issues/36) or as a Supporter on either Patreon or Github. Your support helps keep StreamFX free from Ads, even if it's just translating a few lines per month, or 1$ per month. If continuous support isn't your thing, maybe a one-time donation via [PayPal](https://paypal.me/xaymar) is?

[![Patreon](https://user-images.githubusercontent.com/437395/106462708-bd602980-6496-11eb-8f35-038577cf8fd7.jpg)](https://patreon.com/xaymar) [![button-github](https://user-images.githubusercontent.com/437395/106463119-48412400-6497-11eb-9934-baed8e0bdd73.png)](https://github.com/sponsors/xaymar)

## Features
### New Sources/Filters/Transitions
* ![Stable](https://streamfx.xaymar.com/assets/states/state-stable.svg) [3D Transform (Filter)](Filter-3D-Transform)  
  Transform any Source or Scene in 3D! *(Does not replace a true 3D scene! Use XSplit, vMix or other tools for that.)*
* ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg) [Auto-Framing (Filter)](Filter-Auto-Framing)  
  Automatically track and zoom to keep your face in the frame!
* ![Unstable](https://streamfx.xaymar.com/assets/states/state-unstable.svg) [Blur (Filter)](Filter-Blur)  
  Add a blur to any source to hide unwanted content or create stunning new effects!
* ![Stable](https://streamfx.xaymar.com/assets/states/state-stable.svg) [Color Grading (Filter)](Filter-Color-Grade)  
  Professional and fast real-time color grading, just like in your favourite Video Editing software!
* ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg) [Denoising (Filter)](Filter-Denoising)  
  Clear up noisy footage and give your Sources a higher quality look!
* ![Unstable](https://streamfx.xaymar.com/assets/states/state-unstable.svg) [Dynamic Mask (Filter)](Filter-Dynamic-Mask)  
  Perform advanced masking on any source with any other source!
* ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg) [Signed Distance Field Effects (Filter)](Filter-SDF-Effects)  
  Add inner and outer shadow, glow and outlines to any source or scene!
* ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg) [Shader (Source, Filter, Transition)](Source-Filter-Transition-Shader)  
  Use your own HLSL effect files as a source, filter or transition.
* ![Stable](https://streamfx.xaymar.com/assets/states/state-stable.svg) [Source Mirror (Source)](Source-Mirror)  
  Create a mirror of any source without any overhead, and filter both video and audio again.
* ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg) [Upscaling (Filter)](Filter-Upscaling)  
  Upscale any Source to any Resolution, to gain that extra bit of HD!
* ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg) [Virtual Greenscreen (Filter)](Filter-Virtual-Greenscreen)  
  No Greenscreen? No Problem! With this filter you can say good bye to the bulky green cloth.

### New Encoders
* ![Unstable](https://streamfx.xaymar.com/assets/states/state-unstable.svg) [AMD AMF H264 & H265 (via FFmpeg)](https://github.com/Xaymar/obs-StreamFX/wiki/Encoder-FFmpeg-AMF)  
  Zero-Copy H.264 (AVC) and H.265 (HEVC) encoders with far more customization options for your specific use case.
* ![Stable](https://streamfx.xaymar.com/assets/states/state-stable.svg) [Apple ProRes (via FFmpeg)](https://github.com/Xaymar/obs-StreamFX/wiki/Encoder-FFmpeg-Apple-ProRes)  
  Record in one of the best supported intermediate formats for video editors in OBS Studio! *(Requires a powerful CPU)*
* ![Experimental](https://streamfx.xaymar.com/assets/states/state-experimental.svg) [AV1 (via AOM)](https://github.com/Xaymar/obs-StreamFX/wiki/Encoder-AOM-AV1)  
  The future of video encoding is here with the software AV1 encoder from AOMedia! Drop to crazy low bitrates while maintaining watchable footage compared to H.264, H.265 and VP9.
* ![Stable](https://streamfx.xaymar.com/assets/states/state-stable.svg) [Avid DNxHR (via FFmpeg)](https://github.com/Xaymar/obs-StreamFX/wiki/Encoder-FFmpeg-Avid-DNxHR)  
  Record directly into a widely supported intermediate video codec for later editing!
* ![Unstable](https://streamfx.xaymar.com/assets/states/state-unstable.svg) [NVIDIA NVENC H264 & H265 (via FFmpeg)](https://github.com/Xaymar/obs-StreamFX/wiki/Encoder-FFmpeg-NVENC)  
  Zero-Copy H.264 (AVC) and H.265 (HEVC) encoders with far more customization options for your specific use case.

## Contributing
There's two ways you can directly contribute to the project. One is by [submitting translations into your language on Crowdin](https://crowdin.com/project/obs-stream-effects), and the other is [by contributing code to the project](https://github.com/Xaymar/obs-StreamFX/blob/master/CONTRIBUTING.md).