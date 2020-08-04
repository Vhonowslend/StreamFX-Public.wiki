# Dynamic Mask (Filter) ![Windows](https://cdn.xaymar.com/icons/os-windows.svg)![Linux](https://cdn.xaymar.com/icons/os-linux.svg)![Mac](https://cdn.xaymar.com/icons/os-apple.svg) ![Unstable](https://streamfx.xaymar.com/media/states/state-unstable.svg)
Dynamic Mask allows to mask any Source or Scene with any other Source or Scene, enabling very complex and stunning effects. Use Red, Green, Blue and Alpha channels separately to create multiple blended sources, or just use it as a live updateable mask for your webcam.

The calculation used to generate the mask is relatively simple Matrix math. It takes the given configuration options and the input mask source, then calculates a mask out of them. Then it uses a simple multiply operation to generate the final color. The full code for the operation is below:

```
mask[R] = (base[R] + value[R][R] * source[R] + value[R][G] * source[G] + value[R][B] * source[B] + value[R] * source[A]) * multiplier[R]
mask[G] = (base[G] + value[G][R] * source[R] + value[G][G] * source[G] + value[G][B] * source[B] + value[G] * source[A]) * multiplier[G]
mask[B] = (base[B] + value[B][R] * source[R] + value[B][G] * source[G] + value[B][B] * source[B] + value[B] * source[A]) * multiplier[B]
mask[A] = (base[A] + value[A][R] * source[R] + value[A][G] * source[G] + value[A][B] * source[B] + value[A] * source[A]) * multiplier[A]
color = color * mask
```

## Media
[![Dynamic Mask used to simulate Multiply blending creating a Glow](https://cdn.xaymar.com/private/2020-04-23/2020-04-23T09-30-09_obs64_TrivialStudiousTenrec-thumbnail.jpg)](https://cdn.xaymar.com/private/2020-04-23/2020-04-23T09-30-09_obs64_TrivialStudiousTenrec.png)

## Options
### Input Source
Which source should be used as the input for the mask? If left blank, will use the source itself instead.

### Base Value
The base value to which everything else is added to.

### <Channel> Input Value
The input value from channel <Channel> of the input source.

### Multiplier
The final multiplier after all channels have been added to the base value.