### Class ###

Texture [Generator]

### Output ###

Color RGB

### Synopsis ###

`Obq_SpectrumColor` will generate a color based on a spectral power distribution (SPD) file or strings.

### Usage ###

Make sure the wavelength units and colorspace information are good.

<hr/>

## Settings ##

### Mode <em>[mode]</em> ###

The darktree file you want to load.

<table borders="0" cellpadding=0 cellspacing=0 width=700>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="30"><span class="enumElem">String</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">A string with wavelengths and their associated intensities in a second string.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="30"><span class="enumElem">File</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">An SPD file.</td></tr>
</table>

<hr/>

## SPD (Spectral Power Distribution) ##

### Filename <em>[filename]</em> ###

The darktree file you want to load.

### Lambda <em>[lambdasStr]</em> ###

The string containing the sampled wavelengths.

### Intensities <em>[intensitiesStr]</em> ###

The string containing the sampled intensities.

### Wavelength Units <em>[lambdaUnits]</em> ###

The wavelength units.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="110"><span class="enumElem">Nanometers (nm)</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">[ 360nm-830nm ].</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="110"><span class="enumElem">Micrometers (um)</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">[ 0.360um-0.830um ].</td></tr>
</table>

**Warning:** It is important to have the proper units in order to get the proper result.

<hr/>

## Colorspace ##

### XYZ to RGB Matrix Units <em>[xyz2rgb]</em> ###

The primaries and illuminant used for the SPD.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="220"><span class="enumElem">sRGB Illuminant E</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">sRGB primaries with illuminant E.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="220"><span class="enumElem">sRGB Ill. D65 <- Ill. E (Bradford)</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">A Bradford chromatic adapted matrix from illuminant E to D65 using sRGB primaries.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="220"><span class="enumElem">sRGB Illuminant D65</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">sRGB primaries with illuminant D65.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="220"><span class="enumElem">XYZ</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Don't convert from CIE XYZ to RGB. This is used when you need more options for colorspace in conjonction the Obq_ColorspaceConverter node.</td></tr>
</table>

### Gamma <em>[gamma]</em> ###

The gamma used by the SPD.

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="30"><span class="enumElem">Linear</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Linear gamma.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="30"><span class="enumElem">sRGB</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">sRGB gamma.</td></tr>
</table>
