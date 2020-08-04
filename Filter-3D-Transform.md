# 3D Transform Filter ![Windows](https://cdn.xaymar.com/icons/os-windows.svg)![Linux](https://cdn.xaymar.com/icons/os-linux.svg)![Mac](https://cdn.xaymar.com/icons/os-apple.svg) ![Unstable](https://streamfx.xaymar.com/media/states/state-unstable.svg)
The '3D Transform' filter allows you to freely rotate, move, scale and shear a source in its own 3D coordinate system. Note that due to the way OBS Studio works it is not possible to have the 3D coordinate system match the one used to render the scene, that would require modification in OBS Studio itself.

## Media
[![Thumbnail](https://cdn.xaymar.com/private/2020-03-31/2020-03-31T15-51-56_obs64_GenerousRoyalblueKilldeer-thumbnail.jpg)](https://cdn.xaymar.com/private/2020-03-31/2020-03-31T15-51-56_obs64_GenerousRoyalblueKilldeer.jpg) [![Thumbnail](https://cdn.xaymar.com/private/2020-03-31/2020-03-31T16-16-50_obs64_VengefulVioletredFlee-thumbnail.jpg)](https://cdn.xaymar.com/private/2020-03-31/2020-03-31T16-16-50_obs64_VengefulVioletredFlee.jpg)

## Options
### Camera: Camera (Mode)
As with most 3D based things, you can choose from two modes: Orthographic and Perspective. Orthographic is mostly used for 2D rendering, while Perspective allows for things like Isometric views and fully 3D scenes. Pick the one that best fits your need.

### Camera: Field of View
The FOV slider is only available in Perspective mode, and can be used to further distort and scale the 3D scene used for the filter. By default it is set to 90 which will perfectly fit the input source.

### Position
The position in 3D space, relative to its own coordinate system. The position is not relative to the global coordinate system in libOBS due to several limitations which make this impossible.

### Rotation
The rotation in 3D space, relative to its own coordinate system.

### Scale
The scale in 2D space, relative to its transformed coordinate system.

### Shear
The shearing in 2D space, relative to its transformed coordinate system.

### Mipmapping
Enables mipmapping which helps reduce the aliasing effect on scaled up and scaled down versions of the source, such as when the source is rotated. This can drastically help improve output quality, at a massive render time cost due to dynamically regenerating mip maps each frame. It should be used sparingly and only on important sources, such as chat.