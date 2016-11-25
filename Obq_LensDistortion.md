### Class ###

Lens

### Synopsis ###

A camera lens shader that allows you to render images with lens distortion using PFTrack, Nuke and 3DEqualizer's distortion models (LDPK 1.8.1).

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_LensDistortion_01.jpg)

Fig.1 : Example of a checkerboard rendered with distortion.

**Warning:** Using SItoA 3.1.2 and up, you need to add an Arnold Camera Option property and select "Custom (lens shader)" as the camera type.

### Usage ###

Simply use as lens shader and set the distortion parameters. You can also add depth of field from within the shader UI.

<hr/>

### Lens Distortion Model <em>[distortionModel]</em> ###

The distortion model used :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="260"><span class="enumElem">PFBarrel</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">PFTrack's distortion model.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="260"><span class="enumElem">Nuke</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Nuke's distortion model.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="260"><span class="enumElem">3DE Classic LD Model</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Science-D-Visions LDPK (3DEqualizer).</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="260"><span class="enumElem">3DE4 Anamorphic, Degree 6</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify"></td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="260"><span class="enumElem">3DE4 Radial - Fisheye, Degree 8</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify"></td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="260"><span class="enumElem">3DE4 Radial - Standard, Degree 4</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">A depricated model.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="260"><span class="enumElem">3DE4 Radial - Decentered Cylindric, Degree 4</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify"></td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="260"><span class="enumElem">3DE4 Anamorphic Rotate Squeeze, Degree 4</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify"></td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="260"><span class="enumElem">None</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">No distortion.</td></tr>
</table>

### PFBarrel File <em>[pfbFile]</em> ###

Load a PFBarrel file.

<hr/>

## Distortion Coefficients ##

Depending on the distortion model, different distortion coefficients will be available.

<hr/>

## Camera Info ##

Depending on the distortion model, different options will be available.

**Note:** Using the "Link To Camera" button, some of those infos can be linked to the camera.

<hr/>

## Depth of Field ##

### Enable <em>[useDof]</em> ###

Enable the depth of field.

**Note:** If you enable this here, you don't need to enable it in the Render Options.

**Note:** The result is not exactly the same as Arnold's default DoF, but it's very similar.

### Distance <em>[focusDistance]</em> ###

The distance at which an object is in focus.

### Focus plane is a plane <em>[focusPlaneIsPlane]</em> ###

Wether or not the focus plane is actually a plane or curved plane (on by default).

### Size <em>[apertureSize]</em> ###

This size controls the amount of blur (size of the iris).

### Aspect Ratio <em>[apertureAspectRatio]</em> ###

The aspect ratio of the lens. Values smaller than 1 will give an horizontal elongated oval vand values greater than 1 will give a vertical elongated oval.

### Polygonal Aperture <em>[usePolygonalAperture]</em> ###

The shape of the iris is polygonal instead of circular.

### Blades <em>[apertureBlades]</em> ###

The number of blades the iris has. For example, using 5 blades will give a pentagon shaped iris.

### Blade Curvature <em>[apertureBladeCurvature]</em> ###

A value representing how sharp is the shape of the iris. A value of 1 will give a perfect circle. A value of 0 will give a sharp shape. Values smaller than 0, will tend to give a star shape iris.

![Blade curvature](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_bokeh_04.jpg)

Fig.2 : Blade curvature of 1, 0, -1, -2 and -3.

### Rotation <em>[apertureRotation]</em> ###

The rotation in degrees of the shape of the iris.

<hr/>

## Bokeh Quality ##
The bokeh "quality" look can be altered using a bias and gain parameters. This effectively changes the distribution of the rays.

**Note:** These parameters will eventually be replaced by better sampling functions and image based bokeh.

### Invert <em>[bokehInvert]</em> ###

Invert the output of the bias/gain operation.

### Bias <em>[bokehBias]</em> ###

Bias control of the bokeh.

### Gain <em>[bokehGain]</em> ###

Gain control of the bokeh.

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Poor bokeh</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">(invert, bias, gain)  values around (false, 0.7, 0.2 ).</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Neutral bokeh</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">(invert, bias, gain)  = (false, 0.5, 0.5 ).</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Good bokeh</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">(invert, bias, gain) values around (true, 0.33, 0.685 ).</td></tr>
</table>

![Bokeh looks2](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_bokeh_03.jpg)

Fig.3 : Poor, Neutral and Good bokeh.
