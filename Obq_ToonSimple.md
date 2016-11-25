### Class ###

Material

### Output ###

Color RGB

### Synopsis ###

A simple toon shader based on `Obq_Toon`. A dot product for each component (`diffuse = NdotL`, `highlight = NdotH` and `rimlight = NdotV`) is calculated to determine the shading and then remapped according to some rules.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_01.jpg)

Fig.1 : A simple toon example.

### Usage ###

For a classic toon look, use it exactly like the Mental Ray toon shader with the coverage and softness parameters.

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

Fig.2 : Left is an opaque sphere, in the middle a semi-opaque sphere and right, semi-opaque sphere with all <em>_noInternal</em> checked.

### Compositing <em>[global_compMode]</em> ###

This tells the shader how to composite ambient, diffuse, highlight and rimlight results together in that order.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Add</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">this will add all the results.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Over</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">this will mix the results one by one using the rule : out = A + (1-A.alpha)*out, where A.alpha is the channel with the greatest value.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Max</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">for each channel, the greatest value of the components will be used.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Screen</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">for each channel, out = A + out - A*out for values of A and out [0,1], else the greatest value between the two.</td></tr>
</table>

![global_compMode](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_05.jpg)

Fig.3 : A sphere with grey diffuse, reddish highlight and bluish rimlight. From left to right: <em>Add</em>, <em>Over</em>, <em>Max</em> and <em>Screen</em> mode. There is no apparent highlight on the third sphere because the red channel of the diffuse is higher than the red channel of the highlight.

### Multiply by Light Color <em>[global_multByLightColor]</em> ###

When checked, this multiplies all light samples by the light color.

**Note:** In theory, this should always be checked. If it's off, you wont have any shadows.

### Clamp Before Compositing <em>[global_clamp]</em> ###

When checked, this clamps the values of the accumulated results before compositing a new component.

**Note:** This helps solidify colors.

<hr/>

## Diffuse/Highlight/Rimlight ##

The diffuse component uses the N dot L of the Lambertian model, the highlight component uses the N dot H of the Blinn-Phong model and the rimlight uses the N dot V to to determine shading. Once this shading is calculated, it is remapped with respect to the <em>Coverage</em>, <em>Softness</em> and <em>Exponent</em> parameters.

### Color <em>[_color]</em> ###

This is the color of the diffuse component.

### Scale <em>[_scale]</em> ###

This is the scale of the diffuse component.

### Exponent <em>[highlight_exponent]</em> ###

The bigger the exponent, the smaller the highlight.

### Coverage <em>[_coverage]</em> ###

This will somewhat scale down the span of the lit portion of the object.

![Coverage](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_03.jpg)

Fig.4 : Different values of  `Coverage = {1.0, 0.5, 0.25, 0.0}`.

**Note:** `dot = 1-(1-dot)/coverage`

### Softness <em>[_softness]</em> ###

This will somewhat push highest values down. Use a value of 0 for a classic toon look.

![Softness](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_04.jpg)

Fig.5 : Different values of `Softness = {1.0, 0.5, 0.25, 0.0}`.

**Note:** `dot = dot/softness`. When used for highlight, if you put 0 here you should use a <em>Coverage of less than 1,</em>

### No Internal <em>[_noInternal]</em> ###

This will deactivate contribution of back-facing polygons.

<hr/>

## AOVs ##
You can also render all components in seperate AOVs.

**Note:** If a recently created AOV doesn't show in the list, close the shader UI and reopen it.

### Create/Set default AOVs with prefix ###

Pressing this button will set the AOVs' names, or create them if they do not exist, using the prefix and the default names rule.

### Contour AOV ###

This can help you do contours in compositing by edge detecting its channels.

<table borders="0" cellpadding=0 cellspacing=0 width=700>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Red</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Depth.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Green</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Polygon ID.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Blue</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Object ID.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Alpha</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Incidence.</td></tr>
</table>

**Note:** Object IDs start at 1 in order to have the background equal 0.

### Set Alpha to Over Alpha <em>[putAlphaInFb]</em> ###

When checked, an RGBA AOV will have an alpha equal to the alpha used for compositing in over mode.

### Normalize Object ID in Contour <em>[normalizeObjectID]</em> ###

When checked, the object IDs used for the blue channel in the contour AOV will be normalized.

