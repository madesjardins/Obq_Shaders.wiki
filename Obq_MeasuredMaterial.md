### Class ###

Material

### Output ###

Color RGB

### Synopsis ###

`Obq_MeasuredMaterial` is a shader that reads binary BRDF files (MERL database .binary or MaterialSketcher .mskbrdf).

**Warning:** This shader is in development right now and not all the parameters are active.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_MeasuredMaterial_01.jpg)

Fig.1 : In this example, the Stanford dragon is shaded using the MERL red metallic paint BRDF.

### Usage ###

Simply browse for a binary BRDF file and render.

<hr/>

## BRDF ##

### Filename <em>[filename]</em> ###

The binary BRDF filename, either MERL database or MaterialSketcher (not yet public) BRDF.

### Resolution <em>[resolution]</em> ###

The LUT resolution for that BRDF inside the shader.

<hr/>

## Direct ##

### Color <em>[direct_color]</em> ###

A direct color multiplier.

### Scale <em>[direct_scale]</em> ###

A direct scale factor.

### Use MIS (test) <em>[useMIS]</em> ###

Use multiple importance sampling for direct illumination.

<hr/>

## Inirect ##

### Color <em>[indirect_color]</em> ###

An indirect color multiplier.

### Scale <em>[indirect_scale]</em> ###

A indirect scale factor.

### Use MIS (test) <em>[useImportanceSampling]</em> ###

Use multiple importance sampling for indirect illumination.

### Samples <em>[samples]</em> ###

The square root of the number of samples to use for indirect illumination.

<hr/>

## Options ##

### Stop binary search when in range of <em>[binMaxDif]</em> ###

An optimization for the MIS and IS.

### Use jitters <em>[useJitters]</em> ###

Use a bit of randomness to break repeating patterns.

### Use half hints (test) <em>[useHalfs]</em> ###

Another optimization for the MIS and IS.

<hr/>

## AOVs ##

### Direct <em>[direct_AOV]</em> ###

The direct AOV.

### Indirect <em>[direct_AOV]</em> ###

The indirect AOV.
