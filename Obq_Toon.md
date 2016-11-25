### Class ###

Material

### Output ###

Color RGB

### Synopsis ###

A toon shader with a lot of options. A dot product for each component (`diffuse = NdotL`, `highlight = NdotH` and `rimlight = NdotV`) is calculated to determine the shading and then remapped according to some rules. You can, for example, remap the shading with a gradient node or a gradient in an image. This way, you can create specific toon looks and funky highlights.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_01.jpg)

Fig.1 : A simple toon example.

### Usage ###

For a classic toon look, use it exactly like the Mental Ray toon shader with the coverage and softness parameters. If you want to remap using a gradient, you must use the <em>Gradient</em> node from the <em>Mixers - Processing</em> group and use an <em>Obq_MessageFlt</em> node with <em>Obq_Toon</em> preset as <em>input</em>. The port is only accessible via the render tree.

![Usage](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_02.jpg)

Fig.2 : `Obq_Toon` using a gradient to remap diffuse and an image to remap highlight.

**Note:** Alpha values of images and gradients are not used, you should fade to back towards U=0.

<hr/>

## Globals ##

### Ambient Color <em>[ambient_color]</em> ###

This is a simple constant.

### Ambient Scale <em>[ambient_scale]</em> ###

Let's you adjust the Ambient mix.

### Multiply by scene ambience <em>[ambient_multAmbience]</em> ###

When checked, this multiplies the ambient color by the scene ambience.

### No Internal Ambient <em>[ambient_noInternal]</em> ###

With a non-opaque object, check this to disable the ambient contribution of back-facing polygons. See <em>opacity</em> for example.

### Opacity Color <em>[opacity]</em> ###

This is the opacity of the shader.

**Note:** Use the <em>No Internal</em> component parameters to activate or deactivate contribution of back-facing polygons.

![Opacity and no internal](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_07.jpg)

Fig.3 : Left is an opaque sphere, in the middle a semi-opaque sphere and right, semi-opaque sphere with all <em>_noInternal</em> checked.

### Compositing <em>[global_compMode]</em> ###

This tells the shader how to composite ambient, diffuse, highlight and rimlight results together in that order.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Add</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">this will add all the results.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Over</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">this will mix the results one by one using the rule : out = A + (1-A.alpha)*out, where A.alpha is the channel with the greatest value.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Max</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">for each channel, the greatest value of the components will be used.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Screen</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">for each channel, out = A + out - A*out for values of A and out [0,1], else the greatest value between the two.</td></tr>
</table>

![global_compMode](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_05.jpg)

Fig.4 : A sphere with grey diffuse, reddish highlight and bluish rimlight. From left to right: <em>Add</em>, <em>Over</em>, <em>Max</em> and <em>Screen</em> mode. There is no apparent highlight on the third sphere because the red channel of the diffuse is higher than the red channel of the highlight.

### Loop Mode <em>[global_loopMode]</em> ###

This allows the user to evaluate the shading+remap either at each light samples or after all the lights were sampled. This is useful to change the look of multiple lights setups.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="105"><span class="enumElem">Add all values</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">this is what you would expect normally, the shading+remap is calculated for each light sample and then added.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="105"><span class="enumElem">Use sum for value</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">The sum of the samples will be use to calculate shading+remap.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="105"><span class="enumElem">Use max for value</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">The single greatest value of the samples will be use to calculate shading+remap.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="105"><span class="enumElem">Remap value</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">This is a little bit like the second option; shading is calculated at each sample, but remapped only at the end.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="105"><span class="enumElem">Remap inputs</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">This is like <em>Remap value</em> but instead of using built-in shading, it uses the <em>_shaderInput</em> port as value. Only diffuse and highlight ports are available.</td></tr>
</table>

![global_loopMode](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_06.jpg)

Fig.5 : Sphere and ground lit by 3 lights of intensities 0.5, 0.75 and 1. From left to right : <em>Add all values</em>, <em>Use sum for value</em>, <em>Use max for value</em> and <em>Remap value</em>. From top to bottom, Global Loop Light Mode : <em>Add</em>, <em>Add (Clamped)</em>, <em>Maximum</em> and <em>Multiply</em>.

**Note:** When using <em>Remap inputs</em>, remap parameters <em>Coverage</em>, <em>Softness</em> and <em>Exponent</em> are still activated, so you should have them equal 1.

### Lights <em>[global_loopLightMode]</em> ###

Enabled when using options 2 or 3 from the previous parameter. This tells the shader what to do with the light samples.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Add</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">add all the light samples.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Add (Clamped)</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">add all the light samples but clamp to one.</span></td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Maximum</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">use the single greatest light sample.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Multiply</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">multiply them all together.</td></tr>
</table>

### Remap <em>[global_remapMode]</em> ###

Enabled when using one of the two remap loop modes. This tells the shader what to do with the input shaders.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="110"><span class="enumElem">Use Average</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">use the average RGB intensities of the input as dot.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="110"><span class="enumElem">Use Luminance</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">use the luminance of the input as dot using the equation : 
Luminance = 0.2126*R + 0.7152*G + 0.0722*B.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="110"><span class="enumElem">Use Each Channel</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">calculates the dot for each channel and remaps them.</td></tr>
</table>

**Note:** Only diffuse and highlight ports are available and evaluation is done only if a shader is plugged into the port as optimization.

![Remap Inputs](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_10.jpg)

Fig.6 : From left to right : input standard, <em>Use Average</em>, <em>Use Luminance</em> and <em>Use Each Channel</em>. From top to buttom, multiplied by normalized input color : unchecked and checked.

### Multiply by Normalized Input Color <em>[global_remapMultByColor]</em> ###

When checked, this multiplies the result by the HSV color of the input using V=1.

**Note:** This is only enabled with the two remap loop modes in <em>Use Average</em> or <em>Use Luminance</em> remap modes.

### Multiply by Light Color <em>[global_multByLightColor]</em> ###

When checked, this multiplies all light samples by the light color.

**Note:** In theory, this should always be checked. If it's off, you wont have any shadows.

### Clamp Before Compositing <em>[global_clamp]</em> ###

When checked, this clamps the values of the accumulated results before compositing a new component.

**Note:** This helps solidify colors.

### Check To Render Map Image (Use diffuse) <em>[output_imageOnUV]</em> ###

With this checked, you can render map the gradient or the remapped image of the <em>Diffuse</em> tab. Simply create a grid, assign the material of the object with the desired gradient, for example, add planar XZ texture projection, enable this option and do a render map using Kettle Bake.

**Note:** Once this is done, you should add 2 pixels to the left of the image with the same value as the previously first pixel and do the same to the right with the last pixel.

<hr/>

## Diffuse/Highlight/Rimlight ##

The diffuse component uses the N dot L of the Lambertian model, the highlight component uses the N dot H of the Blinn-Phong model and the rimlight uses the N dot V to to determine shading. Once this shading is calculated, it is remapped with respect to the <em>Mode</em>.

### Color <em>[_color]</em> ###

This is the color of the diffuse component.

### Scale <em>[_scale]</em> ###

This is the scale of the diffuse component.

### Exponent <em>[highlight_exponent]</em> ###

The bigger the exponent, the smaller the highlight.

### Coverage <em>[_coverage]</em> ###

This will somewhat scale down the span of the lit portion of the object.

![Coverage](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_03.jpg)

Fig.7 : Different values of `Coverage = {1.0, 0.5, 0.25, 0.0}`.

**Note:** `dot = 1-(1-dot)/coverage`

### Softness <em>[_softness]</em> ###

This will somewhat push highest values down. Use a value of 0 for a classic toon look.

![Softness](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_04.jpg)

Fig.8 : Different values of `Softness = {1.0, 0.5, 0.25, 0.0}`.

**Note:** `dot = dot/softness`. When used for highlight, if you put 0 here you should use a <em>Coverage of less than 1,</em>

### No Internal <em>[_noInternal]</em> ###

This will deactivate contribution of back-facing polygons.

### Linearize Dot Product <em>[_linearDot]</em> ###

This will linearize the resulting dot product : `dot= 1-acos(dot)/(pi/2)`.

![Softness](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_08.jpg)

Fig.9 : Left is not linearized, while right is. The stripes on the right image all have a similar thickness instead of being blown in the green and crunched in the red.

### Mode <em>[_mode]</em> ###

This will tell how to remap the dot product. <em>Coverage</em> and <em>Softness</em> are used on all of the modes.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="50"><span class="enumElem">Parameters</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Remap is done according to <em>Coverage</em>, <em>Softness</em> and <em>Exponent</em> only.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="50"><span class="enumElem">Image</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the shading will be remapped using its value as the U of an image.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="50"><span class="enumElem">Gradient</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the shading will be remapped using its value as the input value of a <em>Gradient</em> node.</td></tr>
</table>

**Note:** You must use the <em>Gradient</em> node from the <em>Mixers - Processing</em> group and use as input the <em>Obq_MessageFlt</em> node using the <em>Obq_Toon</em> preset. The port is only accessible via the render tree.

### Use Auto Remap <em>[_autoRemap]</em> ###

This will calculate the proper left-right remap based on resolution. Basically, it puts the left border at `-2/width` and right at `1+2/width` to ensure there will be no artefacts.

**Note:** When creating image gradients, add 2 pixels to the left of the image with the same value as the previously first pixel and do the same to the right with the last pixel.

### Remap Left Value <em>[_imageRemapLeft]</em> ###

This is the U value for the left border of the image.

**Note:** Remap is done after <em>Bias</em> and <em>Gain</em>.

**Warning:** Using 0 for left and 1 for right will cause artefacts.

### Remap Right Value <em>[_imageRemapRight]</em> ###

This is the U value for the left border of the image.

### Remap Bias <em>[_imageRemapBias]</em> ###

This bias will be applied to the U value before accessing the image.

### Remap Gain <em>[_imageRemapGain]</em> ###

This gain will be applied to the U value before accessing the image.

<hr/>

## AOVs ##

You can also render all components in seperate AOVs.

**Note:** If a recently created AOV doesn't show in the list, close the shader UI and reopen it.

### Create/Set default AOVs with prefix ###

Pressing this button will set the AOVs' names, or create them if they do not exist, using the prefix and the default names rule.

### Contour AOV ###

This can help you do contours in compositing by edge detecting its channels.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="80"><span class="enumElem">Red</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Depth.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="80"><span class="enumElem">Green</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Polygon ID.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="80"><span class="enumElem">Blue</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Object ID.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="80"><span class="enumElem">Alpha</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Incidence.</td></tr>
</table>

**Note:** Object IDs start at 1 in order to have the background equal 0.

### Set Alpha to Over Alpha <em>[putAlphaInFb]</em> ###

When checked, an RGBA AOV will have an alpha equal to the alpha used for compositing in over mode.

### Normalize Object ID in Contour <em>[normalizeObjectID]</em> ###

When checked, the object IDs used for the blue channel in the contour AOV will be normalized.
