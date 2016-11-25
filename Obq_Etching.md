### Class ###

Material

### Output ###

Color RGB

### Synopsis ###

A shader that somewhat creates an etching look. The orientation of the lines are define by UVs or any vectorial coordinates (the first 2 coordinates of any vector will be used). The number of lines are defined by a frequency and the thickness of the lines are defined by the <em>shading input</em>, normally a shader like the standard or `Obq_Toon`.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Etching_01.jpg)

Fig.1 : In this example, the Stanford Buddha and the background had a standard plugged into the shading input of `Obq_Etching`. UVs were used as coordinates for the Buddha, while a camera projection coordinates was used for the background (see the <em>Usage</em> section). Left is the shading input and right is the output.

To better illustrate what this shader does, take a look at the following images.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Etching_03.jpg)

Fig.2 : A)Texture coordinates. B) Shading input (a simple gradient in this case) . C) A remapped sine wave is used along the V axis of the object, thus making lines along the U axis. The intensity of the shading corresponds to the position of a virtual plane intersecting the wave. If the intensity of the shading is greater than the value of the sine at that V coordinate, then the bright color is used, else it's the dark color. D) The final output.

### Usage ###

To work properly, `Obq_Etching` needs 2 external nodes for shading input and coordinates input. You should use a `ray_switch` in order to have `Obq_Etching` only evaluated by camera rays.

![Usage image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Etching_02.jpg)

Fig.3 : Typical render tree for `Obq_Etching`.

<hr/>

## Bright ##

![Bright section](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Etching_04.jpg)

Fig.4 : A sphere with a spherical projection as coordinates. Top row images are the input shading left and `Obq_Etching` result right ( using white as <em>bright color</em>, 1.0 as <em>bright point</em>, black as <em>dark color</em> and 0.0 as <em>black point</em>. The lower row, from left to right : using an orange <em>bright color</em>, using a <em>bright point</em> of 0.5, enabling <em>multiply by normalized input</em> color.

### Bright Color <em>[bright_color]</em> ###

This is the color used when the value of the shading input is over the sine wave.

### Bright Point <em>[bright_point]</em> ###

This corresponds to the maximum value of the sine wave, meaning that when the shading input color reaches this value or higher, the <em>bright color</em> will be used no matter where you are in the period.

### Multiply by normalized input <em>[multiply_bright_color]</em> ###

If enabled, the <em>bright color</em> is multiplied by the shading input's normalized color.

**Note:** To determine the shading input's normalized color, an RGB to HSV conversion is done, the V value is then set to 1.0 and an HSV to RGB conversion is done.

<hr/>

## Dark ##

![Dark section](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Etching_05.jpg)

Fig.5 : A sphere with a spherical projection as coordinates. Using the same input shading as figure 4, these images correspond, from left to right and top to bottom : grey <em>dark color</em>, grey <em>dark color</em> and 0.25 as <em>dark point</em>, enabling </em>multiply by normalized input</em> color, same as previous but using a white <em>normalized black color</em> instead of black.

### Dark Color <em>[dark_color]</em> ###

This is the color used when the value of the shading input is over the sine wave.

### Dark Point <em>[dark_point]</em> ###

This corresponds to the minimum value of the sine wave, meaning that when the shading input color reaches this value or lower, the dark color will be used no matter where you are in the period.

### Multiply by normalized input <em>[multiply_dark_color]</em> ###

If enabled, the <em>dark color</em> is multiplied by the shading input's normalized color.

### Normalized black color <em>[normalized_black_color]</em> ###

Because a pure black color can't be properly normalized using the previously explained workflow, another parameter must be used to set what color should be used in this case.

<hr/>

## Signal ##

### Frequency <em>[frequency]</em> ###

This is the number of period in the [0,1[ interval of UV.v values. A higher frequency means more lines and lower means less.

![Frequency](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Etching_06.jpg)

Fig.6 : Three (3) different frequency values, from left to right : 10, 50 and 100.

### Offset <em>[offset]</em> ###

This parameter offsets the period of the sine wave, which results in a translation of the lines.

![Offset](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Etching_07.jpg)

Fig.7 : A fractal is plugged into the <em>offset</em> port in order to bend the lines.

### Feather <em>[feather]</em> ###

This parameter somewhat blurs the edges.

![Feather](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Etching_08.jpg)

Fig.8 : Three (3) different feather values, from left to right : 0, 0.5 and 1.

### Use linear wave type <em>[use_linear_signal]</em> ###

Instead of using a sine wave, this allows the use of triangle wave.

<hr/>

## Auto Filtering ##

### Enable <em>[autoFiltering]</em> ###

High frequency patterns tend to create moir&eacute;s and other aliasing artefacts. Because of this, an auto-filtering option based on the UV screen space derivatives was implemented.

![Auto-Filtering](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Etching_09.jpg)

Fig.9 : From left to right : no auto-filtering, auto-filtering enable, auto-filtering level.

### Show advanced options <em>[autoFilteringAdvanced]</em> ###

Because the settings were set empirically, checking this will open the options for manual tweaking.

### Show auto-filter level <em>[autoFilteringOut]</em> ###

This debug mode will enable you to see how much filtering is done (see figure 9).

### Apply to <em>[autoFilteringMode]</em> ###

This paramters allows you to choose what auto-filtering drives.

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="100"><span class="enumElem">Feather</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the auto-filtering affects <em>feather</em> value.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="100"><span class="enumElem">Feather and Mix</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the auto-filtering affects <em>feather</em> and <em>mix</em> values.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="100"><span class="enumElem">Mix</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the auto-filtering affects <em>mix</em> value.</td></tr>
</table>

### Also affected by U <em>[autoFilteringU]</em> ###

Because the lines are stacked up in the V axis, filtering based on V derivatives is more important. Enabling this will also use the U derivatives to control the level of auto-filtering.

### Bias <em>[autoFilteringBias]</em> ###

Bias control of level of auto-filtering.

### Gain <em>[autoFilteringGain]</em> ###

Gain control of level of auto-filtering.

### Range based on Frequency <em>[autoFilteringAutoRange]</em> ###

This allows the auto-filtering level to adapt to the <em>frequency</em>. For the same values of derivatives, a low frequency won't need as much filtering as a high frequency.

<hr/>

## Dots ##

### Enable <em>[enable_dots]</em> ###

This option enables the use of dots in bright and dark values instead of lines.

![Dots](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Etching_10.jpg)

Fig.10 : Top row from left to right : without dots, with dots enable. Bottom row from left to right : progressive dots bright = 0.9 and dark = 0.1, progressive dots bright = 0.75 and dark = 0.25.

### Dots appear progressively <em>[progressive_dots]</em> ###

Enables the bright dots to appear progressively in the dark lines and vice-versa.

### Bright dots start (ratio) <em>[bright_dots_start]</em> ###

From this intensity and up, bright dots start to appear in dark lines. The ratio means that we consider 0 the <em>dark point</em> and 1, the <em>bright point</em>.

### Dark dots start (ratio) <em>[dark_dots_start]</em> ###

From this intensity and down, dark dots start to appear in bright lines. The ratio means that we consider 0 the <em>dark point</em> and 1, the <em>bright point</em>.

<hr/>

## Input ##

### Shading Input <em>[shading_input]</em> ###

This is the value that drives the thickness of the lines (ratio bright vs dark).

### Coordinates Input <em>[coordinates_input]</em> ###

This is the coordinates that drives the orientation of the lines. The lines are perpendicular to V axis in UV space (Y axis in XYZ).

**Note:** Only the first 2 coordinates (XY) of the vector will be used. If the dots are not enabled, than only Y is used.

### Use average RGB instead of luminance <em>[use_average_rgb]</em> ###

Normally, the shading input's luminance is used in order to make a scalar value out of the RGB. You can use the average intensities intead by enabling this.

### Mix <em>[mix]</em> ###

A linear interpolation mix between the etching result (0.0) and the shading input (1.0).

<hr/>

## AOVs ##

Two (2) AOVs are also available : a grayscale matte of the bright component and the <em>shading input</em>.
