# Dynamic Mask (Filter) ![Windows](https://streamfx.xaymar.com/assets/platforms/platform-windows.svg) ![Linux](https://streamfx.xaymar.com/assets/platforms/platform-linux.svg) ![MacOS](https://streamfx.xaymar.com/assets/platforms/platform-macos.svg) ![Unstable](https://streamfx.xaymar.com/assets/states/state-unstable.svg)
Dynamic Mask allows to mask any Source or Scene with any other Source or Scene, enabling very complex and stunning effects. Use Red, Green, Blue and Alpha channels separately to create multiple blended sources, or just use it as a live updateable mask for your webcam.

The calculation used to generate the mask is relatively simple Matrix math. It takes the given configuration options and the input mask source, then calculates a mask out of them. Then it uses a simple multiply operation to generate the final color. The full code for the operation is below:

```
mask[R] = (base[R] + value[R][R] * source[R] + value[R][G] * source[G] + value[R][B] * source[B] + value[R] * source[A]) * multiplier[R]
mask[G] = (base[G] + value[G][R] * source[R] + value[G][G] * source[G] + value[G][B] * source[B] + value[G] * source[A]) * multiplier[G]
mask[B] = (base[B] + value[B][R] * source[R] + value[B][G] * source[G] + value[B][B] * source[B] + value[B] * source[A]) * multiplier[B]
mask[A] = (base[A] + value[A][R] * source[R] + value[A][G] * source[G] + value[A][B] * source[B] + value[A] * source[A]) * multiplier[A]
color = color * mask
```

In the above matrix math, the *Base Value* of any Channel is described as `base[#]`. This is then added to the Red/Green/Blue/Alpha *Input Value* of the Channel multiplied by the *Input Source* for the given channel. That step is repeated for all four channels, and then multiplied by the Multiplier for the given channel. Finally the mask is multiplied with the actual Source the filter was applied to, resulting in the masking effect.

<details><summary>Version Information</summary>

| Status     | Version |
|------------|---------|
| Added      | 0.7     |
| Unstable   | N/A     |
| Stable     | N/A     |
| Deprecated | N/A     |
| Removed    | N/A     |

</details>

## Guides

## Examples
* [Smoke Effect v1](https://cdn.discordapp.com/attachments/736542683945762840/736587554069020782/2020-07-25_10-05-53.mp4) by SkeletonBow
* [Smoke Effect v2](https://cdn.discordapp.com/attachments/736542683945762840/737966502640353320/2020-07-29_05-32-44.mp4) by SkeletonBow

## Options
### Input Source
Which source should be used as the input for the mask? If left blank, will use the source itself instead.

### Base Value
The base value to which everything else is added to.

### <Channel> Input Value
The input value from channel <Channel> of the input source.

### Multiplier
The final multiplier after all channels have been added to the base value.