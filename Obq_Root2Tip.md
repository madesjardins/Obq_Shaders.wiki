### Class ###

Texture [Generator]

### Output ###

Color RGB

### Synopsis ###

`Obq_Root2Tip` is a texture node that outputs the interpolated color between root and tip based on the position of the shading point on a hair strand.

### Usage ###

Use this node in the color input of the `Obq_Hair` shader to have the colors vary along the hair.

<hr/>

### Root <em>[root]</em> ###

The color at the root of an hair strand.

### Tip <em>[tip]</em> ###

The color at the tip of an hair strand.

### Interpolation <em>[mode]</em> ###

The type of interpolation :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="30"><span class="enumElem">Linear</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Linear interpolation.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="30"><span class="enumElem">Hermite</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Cubic interpolation.</td></tr>
</table>
