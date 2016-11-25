
### Class ###

Texture [Passthrough &gt; Modify &gt; Shader Globals]

### Output ###

Color RGBA

### Synopsis ###

`Obq_Bend4Stereo` is a passthrough node that changes the ray direction for camera rays. Used with stereo cameras, this allows the shading of the two cameras to be calculated from a single one.

### Usage ###

Use the `Obq_Bend4Stereo` on all materials as a passthrough right before the "Surface" port of the material node or the "camera" port of a "`ray_switch`" node.

![Usage image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Bend4Stereo_01.jpg)

Fig.1: In this stereo frame, the magenta and green in the highlights represent disparities between the render with and without bending.

<hr/>

## Bend Mode ##

### Bend Mode <em>[bendMode]</em> ###

How to bend :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="110"><span class="enumElem">Don't bend</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">leave ray direction as-is.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="110"><span class="enumElem">Bend from left</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">both cameras will be calculated as if coming from the left camera.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="110"><span class="enumElem">Bend from right</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">both cameras will be calculated as if coming from the right camera.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="110"><span class="enumElem">Bend from center</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">both cameras will be calculated as if coming from the center camera.</td></tr>
</table>

<hr/>

## Cameras ##

### Center <em>[centerCamera]</em> ###

The center camera.

### Left <em>[leftCamera]</em> ###

The left camera.

### Right <em>[rightCamera]</em> ###

The right camera.

### CameraStatus <em>[cameraStatus]</em> ###

This shows the validity of the cameras.
