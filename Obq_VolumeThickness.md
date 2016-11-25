### Class ###

Material

### Output ###

Color RGBA

### Synopsis ###

`Obq_VolumeThickness` is a particle density shader ideal for rendering smoke or other volumes.

**Warning:** This depreciated shader was created before Arnold went volume.

### Usage ###

Use it like any other shader and get the particle color with modified alpha based on the age percentage. You could also plug a fractal to modify the radius of the particles and give it a little bit of variation.

**Note:** This is a surface shader (surface port), not a volume shader.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_VolumeThickness_01.jpg)

Fig.1 : A thick gray smoke emanates from the ground.

<hr/>

## Particle Color ##

### Diffuse <em>[colorIn]</em> ###

The diffuse color of the particle.

### Emission <em>[emissionColor]</em> ###

The diffuse color of the particle.

### Alpha Mode <em>[alphaMode]</em> ###

Which alpha parameter will be used for this particle. The alpha is a global modifier of thickness. A particle with an alpha of 0 will be completely transparent while an alpha of 1 will not modify the thickness parameters. Choices are :

<ul>
<li>Alpha parameter.</li>
<li>Diffuse alpha.</li>
<li>Emission alpha.</li>
<li>Max of diffuse and emission.</li>
</ul>

### Alpha <em>[alpha]</em> ###

The alpha paramter.

<hr/>

## Thickness Parameters ##

### Radius <em>[radius]</em> ###

In order to calculate the thickness of a particle, this shader makes the assumption that all particles are spherical and requires the radius instead of calculating the thickness with a ray. The opacity of that particle is then calculated using the thickness and the absorption coefficient.

**Note:** The formula for opacity used here is : `opacity = alpha*(1-e^(-absorption*2*radius* NdotR^exponent))`.

### Exponent <em>[exponent]</em> ###

To give a more beautiful opacity falloff, you can raise the exponent.

**Note:** An exponent of 0 will give a sharp look while an exponent of 4 will give a more fluffy look.

### Absorption Coefficient <em>[absorption]</em> ###

The higher the coefficient, the less transparent the particle will be.

### Accumulated Threshold <em>[accumulatedThicknessThreshold]</em> ###

Similar to the auto-transparency threshold, when this accumulated opacity is reached, it is considered as opaque.

<hr/>

## Auto-Transparency ##

### Mode Used <em>[autoTransparencyMode]</em> ###

**Warning:** This parameter is no longer used because this render options was removed in Arnold.

<hr/>

## Advanced Ray Options ##

### GI response <em>[diffuseMode]</em> ###

When a particle is hit with a GI ray, many options are available to approximate a particle contribution to GI and speed up the rendering.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Full</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the full particle shading will be calculated along the GI ray.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Full (Emission only)</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">only the emission color will be transmitted along the GI ray.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Direct*sqrt(opacity)</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the direct lighting+emission multiplied by the square root of the opacity of the first particle hit will be return.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Direct*opacity</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the direct lighting+emission multiplied by the opacity of the first particle hit will be return.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Direct</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the direct lighting+emission of the first particle hit will be return.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">None</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">particles don't contribute to GI of other object. Note that this is not the same as disabling the diffuse visibility of the point cloud.</td></tr>
</table>

### Double hemispherical GI Sampling <em>[doubleHemisphericalDiffuse]</em> ###

Shoots diffuse samples in both hemispheres.

### Direct illumination sampling distance <em>[lightPropagationDistance]</em> ###

Because particles are often near each other and illumination generally varies smoothly along a ray, using this option can speed up rendering by lowering the amount of time the direct lighting is calculated.This ensures that the direct lighting will only be called when there is at least X units between a point and the previously stored direct lighting sample point.

### Indirect illumination sampling distance <em>[lightPropagationDistanceDiffuse]</em> ###

Like the previous parameter but for GI rays.

<hr/>

## Shadows Options ##

### Occlusion modifier <em>[shadowModifier]</em> ###

Because using a low auto-transparency depth leads to darker shadows, you can counter the effect by lowering this value.

