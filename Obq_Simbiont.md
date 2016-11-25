### Class ###

Texture [Generator]

### Output ###

Color RGBA

### Synopsis ###

`Obq_Simbiont` is a fractal generator node that read DarkTree files.

**Note:** Check the installation guide of the documentation to properly install the needed library.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Simbiont_01.jpg)

Fig.1 : A simple DarkTree file with displacement workflow. Use Elevation as Alpha output and a picker to select it and plug into the displacement port.

### Usage ###

Browse for a [DarkTree file](http://www.darksim.com/html/downloads.html). Select the type of output for RGB and Alpha. Adjust the options and tweaks <em>et voill&agrave;</em>.

<hr/>

## DarkTree ##

### Darktree file <em>[filename]</em> ###

The darktree file you want to load.

**Note:** You can change the default browsing directory on line #660 of the `Obq_Simbiont.spdl`.

### DarkTree component libs Path <em>[componentLibsPath]</em> ###

This is the path to the DarkTree Engine "dte_components" libraries. If this path is incorrect, you will see red Xs as the resulting texture.

**Note:** This path is define on line #30 of the `Obq_Simbiont.spdl`.

### Preserve tweaks on load <em>[preserveTweaksOnLoad]</em> ###

This doesn't reload tweaks when `filename_OnChange()` is called. This can be useful for scripting purpose.

<hr/>

## Output ##

### RGB <em>[evaluateRGB]</em> ###

A choice of output for the RGB channels :

<ul>
<li>Black</li>
<li>Color [default]</li>
<li>Percent</li>
<li>Elevation [displacement or bump]</li>
<li>Diffuse level</li>
<li>%enumItem</li>
<li>Luminosity</li>
<li>Specular Level</li>
<li>Specular Func</li>
<li>Specular Color</li>
<li>Glossiness</li>
<li>MetalLevel</li>
<li>Anisotropy</li>
<li>Aniso Dir</li>
<li>Reflectivity</li>
<li>Environement</li>
<li>Transparency</li>
<li>Refraction</li>
<li>Clear Coat Level</li>
<li>Clear Coat Glossiness</li>
<li>Clear Coar Thickness</li>
<li>Clear Coat Smoothness</li>
<li>Bump [Normal map]</li>
<li>Alpha</li>
</ul>

### Grayscale <em>[outRRR]</em> ###

Copies the red channel into blue and green for grayscale values.

### Alpha <em>[evaluateAlpha]</em> ###

A choice of output for the alpha channels, the choices are the same as RGB parameter.

<hr/>

## Bump ##

### Sample Size <em>[sampleSize]</em> ###

A rough indication of the diameter of the point/pixel being sampled.  This is used when evaluating bump.

### Bump Scale <em>[bumpScale]</em> ###

A bump height scaling factor.  This is used when evaluating bump.

<hr/>

## Camera ##

### Camera Near <em>[cameraNear]</em> ###

Some darktree files have effects based on a normalized value of how far is the camera.

**Note:** Use the near and far to give the range for the effect.

### Camera Far <em>[cameraFar]</em> ###

Same as the above.

<hr/>

## Others ##

### Continuous Rep <em>[continuousRep]</em> ###

A 0.0 to 1.0 normalized value used for function evaluation. `DTE_EVAL_DIFFUSE_FUNC` and `DTE_EVAL_SPECULAR_FUNC` are where this value is often used when evaluating a texture. If you need additional information on using the specular and diffuse functions, please contact DarkSim support.

### Region Rep <em>[regionRep]</em> ###

A random integer value used to indicate different regional areas of the texture. Patterned components within DarkTree, Bricks for example, set this value for linked child components. Control components use this value to generate random colors and values. A potential use for this value would be a custom designed texture that requires regional information to be passed into the texture from the renderer.

<hr/>

## Animation ##

### Time <em>[frameNumber]</em> ###

Can be seen as a current frame number for an animated texture. This is a floating point value and need not be an integral frame.  Please note that this will have an effect only on DarkTrees that use the Time component.

<hr/>

## Coordinates ##

### Coordinates System <em>[coordinatesSystem]</em> ###

Coordinates system used for evaluation :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Object Space</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Does not change with transforms or deformation.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">World Space</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Changes with transforms or deformation.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">UV Space</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Active UV set.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Camera Space</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Camera projection.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Raster Space</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Pixel space.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Custom</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">A custom vector input (customCoordinates parameter).</td></tr>
</table>

### Custom Coordinates <em>[customCoordinates]</em> ###

A custom coordinates input. This is most often used to connect a node such as a "Projection Lookup".

<hr/>

## Transform ##

### Scale <em>[coordinateScale]</em> ###

This is a global scaling factor.

**Note:** If you want to scale down the fractal, you have to scale up this parameter.

<hr/>

## Acceleration ##

### Tweak at the global scope <em>[globalTweaksOnly]</em> ###

Tweaks are perform with the given value for all the object. This is good when you don't need to drive tweaks with textures. Otherwise, it should be off.

<hr/>

## Tweak Actions ##
These buttons allows you the save, load and reset tweaks with a simple text file.

<hr/>

## Tweaks # ##
Tweaks allow someone to change certain values of the DarkTree file on the fly.

**Note:** A given DarkTree file may contain any number of macro controls, or Tweaks. These tweaks are evaluated at runtime and can be modified with textures in Softimage. There is a maximum of 16 tweaks in this implementation. The tweaks are automatically loaded by a python script when the filename is change. Only the proper input choice will be displayed.

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="30"><span class="enumElem">Enable</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Enable this tweak.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="30"><span class="enumElem">Name</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">The name of the tweak.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="30"><span class="enumElem">Color</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">A color input for the tweak. Used only for color driven tweaks.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="30"><span class="enumElem">Float</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">A scalar input for the tweak. If the tweak is of boolean nature, x >0 => true. If the tweak requires an integer, the scalar will be rounded.</td></tr>
</table>
