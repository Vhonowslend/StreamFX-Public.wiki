# ![StreamFX](https://raw.githubusercontent.com/Xaymar/obs-StreamFX/master/media/logo.png)
Bring your setup to the modern day with StreamFX! With several super fast filters, new ways to build your scenes, and new encoders you can now take your stream even further. Create cool new scenes with 3D effects, make something glow or have a shadow, or blur out content - the choice is yours!
![StreamFX Logo](https://raw.githubusercontent.com/Xaymar/obs-StreamFX/master/media/logo.png)
# StreamFX 
StreamFX is a plugin to libOBS (OBS Studio, StreamElements OBS Live) that adds new sources, filters and transitions to give you the ability to drastically improve your stream and recording setup past what was possible in OBS Studio until now. Whether it is blurring out a region, moving something in 3D, or just writing your own shaders as a new transition, source or filter - StreamFX has it all.

[![CI](https://github.com/Xaymar/obs-StreamFX/workflows/CI/badge.svg)](https://github.com/Xaymar/obs-StreamFX/actions) [![Crowdin](https://badges.crowdin.net/obs-stream-effects/localized.svg)](https://crowdin.com/project/obs-stream-effects)

## Support the StreamFX project!
Like any other free project, StreamFX relies on donations to be continuously developed and stay free. If StreamFX helped you, consider helping the StreamFX project by making a one time donation via [PayPal](https://www.paypal.me/xaymar), or a continuous donation via [Patreon](https://www.patreon.com/Xaymar) or [Github Sponsors](https://github.com/sponsors/Xaymar)!

## Features
### New Sources, Filters and Transitions
* [3D Transform](Filter-3D-Transform)  
  Freely transform any source in 3D space.
* [Blur](Filter-Blur)  
  Blur out unwanted content or use it to highlight the foreground.
* [Color Grading](Filter-Color-Grading)  
  Video Editing like Color Grading in your OBS.
* [Displacement Map](Filter-Displacement-Map)  
  Simple pixel displacement with normal maps.
* [Dynamic Mask](Filter-Dynamic-Mask)  
  Mask any source with any other source.
* [NVIDIA Face Tracking](Filter-NVIDIA-Face-Tracking)  
  Keep your face in the frame without manually having to crop your camera.
* [SDF Effects](Filter-SDF-Effects)  
  Create Shadows, Glow, Outlines on translucent sources.
* [Shader](Source-Filter-Transition-Shader)  
  Use your own HLSL effect files as a source, filter or transition.
* [Source Mirror](Source-Mirror)  
  Create a mirror of any source without any overhead, and filter both video and audio again.

### New Encoders
* [NVIDIA NVENC H.264/AVC & H.265/HEVC (via FFmpeg)](https://github.com/Xaymar/obs-StreamFX/wiki/Encoder-FFmpeg-NVENC)  
  High quality zero-copy NVENC for both H.264 and H.265 encoding.

## Guides
* [Installing the Plugin](Installation)

## Contributing
There's two ways you can directly contribute to the project. One is by [submitting translations into your language on Crowdin](https://crowdin.com/project/obs-stream-effects), and the other is [by contributing code to the project](https://github.com/Xaymar/obs-StreamFX/blob/master/CONTRIBUTING.md).