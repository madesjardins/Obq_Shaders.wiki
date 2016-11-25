### Class ###

Texture [Passthrough &gt; Opacity]

### Output ###

Color RGBA

### Synopsis ###

This is the equivalent of the Sprite Mental Ray shader that enables you to pierce geometry based on a texture.

### Usage ###

Normally, you would use the opacity parameter of the standard, to achieve the same effect, but this is a great shader when you have camera projection that doesn't need shading.

<hr/>

## Color ##

### Color <em>[color]</em> ###

This is the input port.

<hr/>

## Opacity ##

### Channel <em>[channel]</em> ###

What value is used for opacity :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="95"><span class="enumElem">Color : Alpha</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">uses the color parameter's alpha value.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="95"><span class="enumElem">Opacity : Red</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">uses the opacity (RGBA) parameter's red value.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="95"><span class="enumElem">Opacity : Green</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">uses the opacity (RGBA) parameter's green value.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="95"><span class="enumElem">Opacity : Blue</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">uses the opacity (RGBA) parameter's blue value.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="95"><span class="enumElem">Opacity : Alpha</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">uses the opacity (RGBA) parameter's alpha value.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="95"><span class="enumElem">Opacity : RGB</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">uses the opacity (RGBA) parameter's RGB value (Arnold's opacity is actually RGB).</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="95"><span class="enumElem">Opacity : Scalar</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">uses the opacity (scalar) parameter's value.</td></tr>
</table>

### Opacity (color) <em>[opacityRGBA]</em> ###

This is the color opacity input.

### Opacity (scalar) <em>[opacityScalar]</em> ###

This is the color opacity input.

### Use hard opacity <em>[hard]</em> ###

In hard mode, it's either fully opaque, if opacity > threshold, or fully transparent elsewise.

### Threshold <em>[threshold]</em> ###

The threshold beyond which the opacity is set to white.

### Invert <em>[invert]</em> ###

Invert the opacity.

