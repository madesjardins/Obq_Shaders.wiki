### Class ###

Texture [Passthrough &gt; Modify &gt; Value ]

### Output ###

Scalar

### Synopsis ###

`Obq_ChangeRange` is an upgraded version of the Scalar Change Range. It lets you remap a scalar parameter expressed in an old min/max range to a new min/max range and adds a clamp, a bias and a gain.

### Usage ###

`Obq_ChangeRange` is used like the original Scalar Change Range.

<hr/>

### Input <em>[input]</em> ###

Specifies the scalar value to be remapped.

### Old Range Start <em>[oStart]</em> ###

Specifies the start of the current range of values.

### Old Range End <em>[oEnd]</em> ###

Specifies the end of the current range of values.

### New Range Start <em>[nStart]</em> ###

Specifies the start of the new range of values.

### New Range End <em>[nEnd]</em> ###

Specifies the end of the new range of values.

### Clamp <em>[clamp]</em> ###

If this option is on, it will clamp values out of range accordingly.

### Bias <em>[bias]</em> ###

Controls the contrast. Values below 0.5 create larger dark areas, values above 0.5 create larger light areas.

### Gain <em>[gain]</em> ###

Controls the brightness of the effect.
