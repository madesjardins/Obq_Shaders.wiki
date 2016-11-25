### Class ###

Material

### Output ###

Color RGB

### Synopsis ###

The `Obq_Hair` shader is a look-driven dual scattering hair shader implementation of Sadeghi et al. "An artist friendly hair shading system" using Ou et al. "ISHair: Importance Sampling for Hair Scattering". This shader can output up to 14 AOVs to help you adjust the scale of each component.

**Note:** `alHair`, from the [`alShaders` collection by Anders Langlands](http://anderslanglands.com/alshaders/index.html), implements the same papers and is more user friendly.

**Note:** We strongly suggest you read the paper [An artist friendly hair shading system](http://dl.acm.org/citation.cfm?id=1778793) if you want to learn more about this shader. The works of Marschner et al. "Light Scattering from Human Hair Fibers" and Zinke et al. "Dual Scattering Approximation for Fast Multiple Scattering in Hair" are also suggested.

**Warning:**At the moment, there is a disparity between some Windows and Linux renders. I hope to have the time to address this soon.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Hair_01.jpg)

Fig.1 : Images from the movie <em>"La belle et la b&ecirc;te"</em>. The face of the beast uses `Obq_Hair`.

### Usage ###

Simply use this shader in the surface port of your hair material. Because preprocessing certain values helps to optimize this shader, there are 2 different types of parameters : non-texturables (shown in the UI) and texturables (shown in the render tree node). The non-texturables will be used to precalculate data needed for the dual scattering and should be set to values representing the texturable ones. If nothing is connected to a texturable parameter port, its non-texturable value will be use. The scales of the 4 lobes (R, TT, TRT-G and G) should always sum to 1. The default values are good approximates using the values in the papers. There are no internal fresnel terms but you can use external fresnel nodes to drive the different scales.

**Note:** We suggest when doing the look development to output the 7 AOVs (using the <em>Merge direct and indirect</em> mode) of the components in order to figure out the various parameters and later use the MIS Mode <em>All lobes at once N times</em> with N=1, which merges the 4 lobes together but renders faster and with less noise. You can mix the 4 main lobes with the scattering lobes in compositing later.

**Warning:**If you want the dual scattering to work, you must add an Arnold Parameters property to your hair and uncheck opaque.

<hr/>

## BCSDF ##

(Bidirectional Curve Scattering Distribution Function)

### Use preprocessing parameters only <em>[use_pre_only]</em> ###

When this is checked, only non-texturable parameters for the BCSDF will be used, all plugged-in texturables are ignored.

**Note:** You should always set non-texturable lobe colors in a way that they represent the textured hair colors (average color) because they are used to precalculate certain data for dual scattering. If you change the textured hair colors, you need to adjust the non-texturable colors. You can simply check this option and render to verify instead of unplugging the nodes plugged in texturables.

<hr/>

## Primary Highlight (R lobe) ##
Each hair is represented as a dielectric cylinder. This lobe corresponds to the light reflected by the hair without being transmited (refracted) first.

### Color <em>[color_R]</em> ###

The color of the primary highlight. This is usually white because it represents the light that bounces off the hair without going through the hair.

### Scale <em>[scale_R]</em> ###

The scale of the primary highlight. Because the lobe functions are unit height (higest value is 1) we need to scale the lobes relatively between each other and have them sum to 1.

**Note:** Based on the papers, the R lobe should be approximately a third of the TT lobe, twice the TRT-G lobe and half the glints (g) lobe. Fresnel terms could be added for more realism.

### Shift(&deg;) <em>[alpha_R]</em> ###

The longitudinal shift in degrees towards the tip of the primary highlight. The hair is made up tilted scales and because of that, the highlight is shifted towards the root of the hair, which explains the negative value.

![Shift](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Hair_02.jpg)

Fig.2 : From left to right, shifts of : -7.5&deg;, 0&deg; and 7.5&deg;. The root of the hair is at the top of the image and the tip at the bottom.

**Note:** Based on the papers, values between -10&deg; and -5&deg; are those of normal human hair. This parameter is known as alpha_R. The TT and TRT lobes are tilted towards the tip of the hair and their values are : 
`alpha_TT = -alpha_R/2` and `alpha_TRT = -3*alpha_R/2`.

### Width(&deg;) <em>[beta_R]</em> ###

The longitudinal width in degrees of the lobe (standard deviation). This represent how fat is the highlight's lobe.

![Width](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Hair_03.jpg)

Fig.3 : From left to right, widths of : 7.5&deg;, 15&deg; and 3.75&deg;.

**Note:** Based on the papers, values between 5&deg; and 10&deg; are those of normal human hair. This parameter is known as beta_R. The TT and TRT lobes width can be derived from the beta_R value : `beta_TT = beta_R/2` and `beta_TRT = 2*beta_R`.

### Other shifts and widths based on primary HL <em>[normal_shifts_widths]</em> ###

When this is checked, longitudinal shifts and widths of TT and TRT lobes will be calculated using the relations shown in the notes above.

<hr/>

## Secondary Highlight (TRT lobe) ##

For a better control, the secondary highlight (TRT lobe) is divided in two subcomponents : the TRT-G (TRT minus G) lobe and the glints (G lobe). The secondary highlights represent light being first transmitted in the hair, then reflected inside the hair and transmitted back out. The glints are 2 symmetrical bright peaks and represent caustics.

### Color <em>[color_TRT]</em> ###

The color of the secondary highlight without the glints. This is actually the TRT-G lobe. This is usually more saturated than both R and TT lobes because the light has travelled longer inside the hair and has been absorbed more. This is totally independent from the color of glints.

### Scale <em>[scale_TRT]</em> ###

The scale of the secondary highlight without the glints.

### Shift(&deg;) <em>[alpha_TRT]</em> ###

The longitudinal shift in degrees towards the tip.

### Width(&deg;) <em>[beta_TRT]</em> ###

The longitudinal width in degrees of the lobe (standard deviation).

<hr/>

## Glints (G lobe) ##
The shift and the width parameters of the TRT component influences both the TRT-G and the glints, but the colors and scales are independent.

![Width](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Hair_04.jpg)

Fig.4 : From left to right, widths of TRT for glints : 15&deg; and 7.5&deg;.

### Color <em>[color_g]</em> ###

The color of the secondary highlight without the glints. This is actually the TRT-G lobe. This is usually more saturated than both R and TT lobes because the light has travelled longer inside the hair and has been absorbed more. This is totally independent from the color of glints.

### Scale <em>[scale_g]</em> ###

The scale of the secondary highlight without the glints.

### Azimuthal width(&deg;) <em>[gamma_g]</em> ###

The azimutal width in degrees. This represents how fat the glints are perpendicularly to the direction of the hair.

![Azimuthal width](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Hair_05.jpg)

Fig.5 : From left to right, azimuthal widths of glints : 17.5&deg; and 9&deg;.

### Half angle between peeks (&deg;) <em>[phi_g]</em> ###

The half angle between the glints. A higher value will seperate the 2 peeks and a smaller value will bring them closer.

![Half angle between peeks](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Hair_06.jpg)

Fig.6 : From left to right, half angle between peeks of glints : 37.5&deg; and 20&deg;.

<hr/>

## Rimlight (TT lobe) ##
The rimlight correspond to the light that is transmitted in the hair on one side and transmitted again on the other side, i.e. that goes through the hair. This is for an unshadowed hair, you need dual scattering or an opacity smaller than 1 to see the rimlight through more than one hair.

![Rimlight](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Hair_07.jpg)

Fig.7 : A backlit lump of hair (red light, no dual scattering).

### Color <em>[color_TT]</em> ###

The color of the rimlight. This is usually more saturated than R, but less than TRT lobes.

### Scale <em>[scale_TT]</em> ###

The scale of the rimlight.

### Shift(&deg;) <em>[alpha_TT]</em> ###

The longitudinal shift in degrees towards the tip.

### Width(&deg;) <em>[beta_TT]</em> ###

The longitudinal width in degrees of the lobe (standard deviation).

### Azimuthal Width(&deg;) <em>[gamma_TT]</em> ###

The azimuthal width in degrees of the lobe (standard deviation). This represent how fat the rimlight is perpendicularly to the direction of the hair.

<hr/>

## Dual Scattering (B.S. and F.S. lobes) ##

Dual scattering simulates light bounces inside the volume of hair.

![Dual Scattering](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Hair_08.jpg)

Fig.8 : A lump of hair lit from the front and the back. From left to right : single scattering, back scattering+forward scattering and final render.

### Single Scattering Mode <em>[singleScatteringMode]</em> ###

When checked, no scattering will be calculated.

<hr/>

## Back Scattering ##

Back scattering accounts for light that bounces of hairs and arrives at the shading point.

**Note:** Note that this is already colored in function of the BCSDF lobes.

### + Shift (&deg;)<em>[alpha_back]</em> ###

Additionnal longitudinal shift in degrees.

### + Width (&deg;)<em>[beta_back]</em> ###

Additionnal longitudinal width in degrees.

### Color Mult <em>[color_back]</em> ###

Multiplies the result by this color.

**Note:** This is normally white, but you can change this color to create a desired look.

### Scale <em>[scale_back]</em> ###

Scale of the back scattering lobe.

**Note:** This is normally 1, but you can change this color to add some sort of diffuse color inside the hair.

### Back scattering density <em>[d_b__pre, d_b]</em> ###

Density of hair.

**Note:** This is around 0.7 for human hair.

<hr/>

## Forward Scattering ##

Forward scattering accounts for light that goes through the hairs and arrives at the shading point.

### Color Mult <em>[color_forward]</em> ###

Multiplies the result by this color.

**Note:** This is normally white, but you can change this color to create a desired look.

### Scale <em>[scale_forward]</em> ###

Scale of the forward scattering lobe.

**Note:** This is normally 1, but you can change this color to add some sort of diffuse color inside the hair.

### Forward scattering density <em>[d_f__pre, d_f]</em> ###

Density of hair.

**Note:** This is around 0.7 for human hair.

<hr/>

## Direct Illumination ##

### Scale <em>[scale_direct]</em> ###

Scale of the direct illumination.

### Color Mult <em>[color_direct</em> ###

Multiplies the direct illumination result by this color.

### MIS Mode <em>[color_direct</em> ###

Mode of multiple importance sampling. Results using MIS will be less noisy.

<table borders="0" cellpadding=0 cellspacing=0 width=700>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="150"><span class="enumElem">No MIS</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Do not use MIS.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="150"><span class="enumElem">All lobes at once N times</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Does MIS considering all the lobes at once. This is the fastest MIS.
<font color="darkblue"><em>Note : The number of samples (N), should always be 1 in this case.</em></font>
<font color="darkred"><em>Warning : This will merge all four primary lobes results together.</em></font></td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="150"><span class="enumElem">Randomly select N lobes</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Does MIS by choosing a random lobe based on an energy function N times. Best way to do MIS and keep seperate lobes AOVs (using N = 1).</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="150"><span class="enumElem">Additional lobes according to samples</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Do MIS with each lobe N times according to the settings in sampling group. Useful when you have a lobe that is particularly noisy.
<font color="darkblue"><em>Note : The number of samples (N) for each lobe, should not be greater than 1.</em></font></td></tr>
</table>

<hr/>

## Indirect Illumination ##

### Samples <em>[samples]</em> ###

The square root of the number of samples that will be used for indirect lighting. Use 0 to disable indirect illumination.

**Note:** The samples are of type glossy.

### Use imporance sampling <em>[useImportanceSampling]</em> ###

Check this to use importance sampling for the indirect illumination.

**Note:** This should always be checked.

### Scale <em>[scale_indirect]</em> ###

Scale of the indirect illumination.

### Color Mult <em>[color_indirect]</em> ###

Multiplies the indirect illumination result by this color.

<hr/>

## Opacity ##

### Opacity <em>[opacity]</em> ###

The opacity of the hair.

### Unlink Self Opacity <em>[unlinkOpacity]</em> ###

You can separate the self opacity from the general opacity to either fake scattering in single scattering mode or affect the scattering intensity in dual scattering mode.

### Self Opacity <em>[shadow_opacity]</em> ###

The opacity of the hair for shadow rays. This is available if you check "Unlink Self Opacity".

### Intersection modifier (^) <em>[numGMS_modifier]</em> ###

This exponent modifies the number of hair intersections during the forward scattering computation (`num^modifier`) to allow light to go furter into the hair volume.

![Intersection modifier](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Hair_09.jpg)

Fig.9 : A cross section of a lump of hair lit from above. Values of modifier (exponent) from left to right : 1, 1/2, 1/4 and 1/8.

<hr/>

## Additionnal Options ##

### Self rays between different shaders <em>[checkShaderNameToo]</em> ###

To check if the rays are self rays during the forward scattering computation, we use a pointer to the shader to compare if the source of the ray is the same as the receiver. This works when using either a single hair object or multiple hair objects with the same material. If you want the forward scattering to be calculated among different hair object with different materials, you have to check this. This will have a small impact on the speed, but will allow this. The only requirement is that the hair shader nodes must contain "`Obq_Hair`". So "`Red_Obq_Hair`" and "`Obq_Hair_Blond`" will work, but not "`Obq_BlondHair`".

<hr/>

## RayType Optimization ##

To help things speed up, there is a ray switch inside the shader. The modes of computation depending on the ray types are :

<table borders="0" cellpadding=0 cellspacing=0 width=700>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="220"><span class="enumElem">color</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Use a constant color.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="220"><span class="enumElem">direct (No Dual Scattering)</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Use the shader in single scattering mode and only for direct lighting.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="220"><span class="enumElem">direct+indirect (No Dual Scattering)</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Use the shader in single scattering mode.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="220"><span class="enumElem">Same as Camera Ray</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Use the full direct+indirect illumination with dual scattering.
<font color="darkblue"><em>Note : Only available for reflected and refracted rays.</em></font></td></tr>
</table>

<hr/>

## AOVs ##

### Mode <em>[aov_mode]</em> ###

Fourteen (14) AOVs are available for this shader. To make things easier in terms of AOVs managing, you have a few modes available to you in order to merge certain lobes and illumination mode together.

**Note:** You can press the "Set Pass Hair Framebuffers" to set the proper framebuffers in the pass.

<hr/>

## Presets ##

"Default Settings" will reset all settings to default.

"Normalize scales to 1" will normalize the scales of the 4 primary lobes to 1.