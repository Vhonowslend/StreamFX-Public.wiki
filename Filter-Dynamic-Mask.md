> [!WARNING]
> # ⚠️ StreamFX is NOT abandoned or defunct! ⚠️
> **Development continues.** StreamFX has moved to a paid-only release. This wiki only describes the older free version.
>
> **➡️ [Get the current release](https://www.patreon.com/collection/119635?view=expanded) ⬅️**

---

# Dynamic Mask (Filter) 🟢
Dynamic Mask allows to mask any Source or Scene with any other Source or Scene, enabling very complex and stunning effects. Use Red, Green, Blue and Alpha channels separately to create multiple blended sources, or just use it as a live updateable mask for your webcam.

<details><summary>Version Information</summary>

| Status       | Version |
|--------------|---------|
| 🔴Added      | 0.7     |
| 🟠Unstable   | 0.9     |
| 🟢Stable     | 0.12    |
| ⚠️Deprecated | N/A     |
| ❌Removed    | N/A     |

- 0.12.0a151: sRGB and basic HDR support

</details>

## How it works
The calculation used to generate the mask is relatively simple Matrix math. It takes the given configuration options and the input mask source, then calculates a mask out of them. Then it uses a simple multiply operation to generate the final color. The full code for the operation is below:

```
mask[R] = (base[R] + value[R][R] * source[R] + value[R][G] * source[G] + value[R][B] * source[B] + value[R] * source[A]) * multiplier[R]
mask[G] = (base[G] + value[G][R] * source[R] + value[G][G] * source[G] + value[G][B] * source[B] + value[G] * source[A]) * multiplier[G]
mask[B] = (base[B] + value[B][R] * source[R] + value[B][G] * source[G] + value[B][B] * source[B] + value[B] * source[A]) * multiplier[B]
mask[A] = (base[A] + value[A][R] * source[R] + value[A][G] * source[G] + value[A][B] * source[B] + value[A] * source[A]) * multiplier[A]
color = color * mask
```

In the above matrix math, the *Base Value* of any Channel is described as `base[#]`. This is then added to the Red/Green/Blue/Alpha *Input Value* of the Channel multiplied by the *Input Source* for the given channel. That step is repeated for all four channels, and then multiplied by the Multiplier for the given channel. Finally the mask is multiplied with the actual Source the filter was applied to, resulting in the masking effect.


## Options
### Input Source
Which source should be used as the input for the mask? If left blank, will use the source itself instead.

### Base Value
The base value to which everything else is added to.

### <Channel> Input Value
The input value from channel <Channel> of the input source.

### Multiplier
The final multiplier after all channels have been added to the base value.