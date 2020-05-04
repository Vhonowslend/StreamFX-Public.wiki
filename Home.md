# About StreamFX
StreamFX is a plugin for OBS Studio that enables a user to enter the modern era of video production. It brings new Sources, Filters, Transitions and even Encoders for day-to-day use in your video production setup. The project is funded through [Patreon (every donation helps)](https://www.patreon.com/Xaymar) and PayPal (see Sponsor button).

## Features
### New Sources
#### Shader
Tired of the predefined effects? Just write your own HLSL shader and load it straight into OBS Studio! The new Shader source allows for all kinds of new effects, and the only limit is your imagination and skill.

#### Source Mirror
Clone any source and apply filters to both video and audio again! This is an alternative to Scenes and Source Groups which allows for built-in rescaling and various other things.

### New Filters
#### Blur
Hide important information that shouldn't be easily accessible with just a single filter! The Blur filter offers many different ways to blur depending on what your quality target is. Note that blurring is always a non-destructive process and the source data can be recovered if the attacker is skilled enough.

#### Color Grade
Professional Color Grading without the use of LUTs, right in OBS Studio! Whether you need to deal with a crappy Webcam, or have to increase the brightness of a game for viewers, this source can do it all. Control Shadow/Midtone/Highlight Tint, Gamma, Color Correction, Lift, Gain and Offset - all in one easy to use and very fast to render source.

#### Displacement Mapping
Move pixels around using a Normal Map! This source is rather simple, but allows for powerful effects if you can generate the Normal map you want. 

#### Dynamic Mask
Need to go advanced? Then Dynamic Mask is for you! It allows you to mask any source with any other source (including scenes), and gives you full control over what is what. You could even have an animated mask that uses R, G and B channels for three different Dynamic Masks. Your imagination is your limit here.

#### Signed Distance Field Effects
If it's outer or inner shadows, outer or inner glow, or even outline, SDF Effects can do it all! This effect dynamically generated a Signed Distance Field from dynamic video feeds such as your greenscreened Webcam to figure out where it should place the shadow, glow and outline. Just keep in mind that Signed Distance Field require a transparent pixel to work, and will not draw outside of the bounds of the original source.

#### 3D Transform
Tired of plain 2D? Why not go with 3D then! This filter allows you to transform any source in 3D space, without any complex math or shader work required.

### New Encoders
#### FFmpeg Encoders
Use any and all FFmpeg supported video and audio encoders right in standard OBS Studio! If you need more control over what is actually being encoded, and what settings are used for the encode, then this is the encoder for you. All FFmpeg options are exposed, and you can even specify overrides in the Custom Settings area which are applied as is. Don't restrict yourself to simple and often awful preset, go your own way and find what works for you.

# Guides
Using the plugin may be difficult, so here are some guides to get you started with things:

* [Installing the Plugin](Installation)