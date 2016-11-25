
### Class ###

Material

### Output ###

Color RGBA

### Synopsis ###

A shader made for planetary atmosphere, but can also be used as a simple ray marcher.

**Warning:** This shader was created before Arnold went volume, so I suggest you go with the volume_collector.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Atmosphere_01.jpg)

Fig.1 : A planet's atmosphere.

### Usage ###
This is a surface shader (surface port of a material), not a volume shader. You have to put an Arnold Parameter property on the shaded object and uncheck "Opaque".

![Usage image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Atmosphere_02.jpg)

Fig.2 : A cube in fractal smoky sphere.

<hr/>

## Volume ##

### Diffuse Color <em>[colorKd]</em> ###

The diffuse color of media.

### Enable 3D color texture <em>[use3dKd]</em> ###

Enables the evaluation of a 3D texture and not just the surface texture for diffuse color.

### Absorption Coefficient <em>[absorption]</em> ###

The absorption coefficient of the media.

### Enable 3D absorption function <em>[use3dAbsorption]</em> ###

Enables the evaluation of a 3D texture and not just the surface texture for absorption.

### Asymmetry <em>[asymmetry]</em> ###

Asymmetry of the phase function, negative value correspond to back-scattering, 0 is isotropic and positive correspond to forward-scattering.

<hr/>

## Radius Falloff ##

This option was designed for spherical objects like planets. Samples closer to the edge of the sphere absorb less.

### Mode <em>[radiusFalloffMode]</em> ###

The different modes and ways to get center :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="213"><span class="enumElem">Don't use Radius Falloff</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">should be selected for simple ray marching mode.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="213"><span class="enumElem">Get center from object matrix</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">use the matrix of the object to find center.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="213"><span class="enumElem">Get center from object center vector</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">use the object center vector in the "Geo" tab as center coordinates.</td></tr>
</table>

**Note:** In order for the matrix mode to work, you must use the user option "preserve_scene_data true".

### Start <em>[falloffStart]</em> ###

Radius ratio at which the falloff start.

### Speed <em>[falloffExponent]</em> ###

Exponent that modifies the rate of the falloff.

<hr/>

## Silhouette Falloff ##

### Enable <em>[useBiasGainDot]</em> ###

Enables a silhouette falloff similar to an incidence camera/surface node.

### Bias <em>[biasDot]</em> ###

Controls the contrast. Values below 0.5 create larger dark areas, values above 0.5 create larger light areas.

### Gain <em>[gainDot]</em> ###

Controls the brightness of the effect.

<hr/>

## Geometric Information ##

### Object center <em>[objectCenter]</em> ###

Center of the sphere. Used for "Get center from object center vector" radius falloff mode.

<hr/>

## Ray Marching ##

### Size <em>[stepSize]</em> ###

Size of each steps in the ray marching process in units. It is important to scale the steps based on the scale of the scene. The bigger the steps, the faster the render.

### Jitter ratio <em>[stepJitter]</em> ###

Random step size ratio modification to prevent artifacts.

### Enable maximum ray length <em>[useMaximumRayLength]</em> ###

Enables a maximum ray length after which the march stops and return accumulated color.

### Maximum ray length <em>[maximumRayLength]</em> ###

Maximum ray length.

<hr/>

## Final Opacity Modification (Bias-Gain) ##

### Enable <em>[useBiasGain]</em> ###

Enables a bias and gain operation on the final opacity.

### Bias <em>[bias]</em> ###

Controls the contrast. Values below 0.5 create larger dark areas, values above 0.5 create larger light areas.

### Gain <em>[gain]</em> ###

<hr/>

## Advanced Options ##

### Non-opaque hit compensation <em>[compensateForCloudOpacity]</em> ###

When a non-opaque object is hit during the ray marching process, a compensation must be done :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="145"><span class="enumElem">Never</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">don't compensate.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="145"><span class="enumElem">By dropping max opacity</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the maximum opacity is lowered by that object's opacity.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="145"><span class="enumElem">By raising total opacity</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">raises the accumulated opacity so far by that object's opacity [default].</td></tr>
</table>

### Color/Opactiy compensation <em>[divideColorByOpacity]</em> ###

Because there will be a double alpha multiplication effect if left as-is for values lower than 1, a compensation must be done, a sort of unpremult operation.

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="100"><span class="enumElem">Never</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">don't compensate.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="100"><span class="enumElem">Before Bias-Gain</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">unpremult before bias and gain operations [default].</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="100"><span class="enumElem">After Bias-Gain</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">unpremult after bias and gain operations.</td></tr>
</table>

### Enable for reflection/glossy and refraction rays <em>[secondaryTypesToo]</em> ###

The ray marching will also occur for reflection and refraction rays and not only camera rays.
