
### Class ###

Texture [Passtrough &gt; Modify &gt; Value]

### Output ###

Color RGBA

### Synopsis ###

Obq_ColorspaceConverter is a colorspace conversion node.

### Usage ###

Plug in the input a color from a certain colorspace and chose in what colorspace this color should be output. You can use the combo boxes and load buttons for quick presets.

<hr/>

## Input ##

### Color <em>[color]</em> ###

The input color.

### Primaries <em>[csPrimariesIn]</em> ###

The primaries of the input colorspace.

### Gamma <em>[csGammaIn]</em> ###

The gamma of the input colorspace.

### Illuminant <em>[csIlluminantIn]</em> ###

The illuminant of the input colorspace.

<hr/>

## Output ##

### Primaries <em>[csPrimariesIn]</em> ###

The primaries of the output colorspace.

### Gamma <em>[csGammaIn]</em> ###

The gamma of the output colorspace.

### Illuminant <em>[csIlluminantIn]</em> ###

The illuminant of the output colorspace.

<hr/>

## Options ##

### Switch In and Out <em>[switchInOut]</em> ###

Switches the input and output colorspaces.

### Use Bradford chromatic adapation matrix <em>[useBradford]</em> ###

This creates a better chromatic adaptated colorspace conversion matrix.

### Clamp <em>[clamp]</em> ###

Clamp values between [0,1].
