### Class ###

Texture [Generator > Probe]

### Output ###

Scalar

### Synopsis ###

`Obq_Thickness` measures the thickness of a shading point in a chosen direction.

**Warning:** It is not affected by opacity cutouts.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Thickness_02.jpg)

Fig.1 : Guess what's in the box.

### Usage ###

Simply use `Obq_Thickness` as is, or you can use it to drive another parameter like a gradient.

![Usage image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Thickness_01.jpg)

Fig.2 : The thickness of smoke seen as a gradient.

<hr/>

## Direction ##

### Direction Mode <em>[dirMode]</em> ###

In which direction the thickness is calculated.

<ul>
<li>View Direction</li>
<li>Surface Normal Direction</li>
<li>Surface Front-Facing Normal Direction</li>
<li>Reflection Direction</li>
<li>Refraction Direction</li>
<li>Custom Direction</li>
</ul>

### Invert <em>[dirInverted]</em> ###

Invert the direction.

### Smooth <em>[dirSmooth]</em> ###

Without bump.

### Geometric <em>[dirGeometric]</em> ###

No geometry approximation discontinuity smoothing.

### IOR <em>[ior]</em> ###

Index of refraction.

<hr/>

## Thickness ##

### Thickness Mode <em>[thicknessMode]</em> ###

These are the are the 3 thickness modes :

<table borders="0" cellpadding=0 cellspacing=0>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="210"><span class="enumElem">Thickness of this object</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">only shows the thickness of the object that was intersectecs.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="210"><span class="enumElem">Count intersections</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">counts the number of intersections the ray has.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="210"><span class="enumElem">Accumulate distance inside volume</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">the sum of  ray lenghts spent inside volumes along the ray. It stops when the ray doesn't hit anything as usual or if it hits the back side of an object before its front side. Each time the ray hits a front side face, it increments a counter. Each time the ray hits a backface, it decrements the counter. If the counter reach -1, it stops. This is a nice way to stop the accumulation of lenghts.</td></tr>
</table>

### Multiply by NdotR <em>[multNdotR]</em> ###

Available for the "Count intersections" and "Accumulate distance inside volume" modes, this multiplies the distances by the absolute value of the dot product between the surface normal and the ray direction. When using spheres for particles, this is a nice way to give a sort of particle density look.

### Exponent <em>[NdotRExp]</em> ###

This is the exponent of the NdotR value.

### Consider thickness of intersecting volumes <em>[multiplyByDepth]</em> ###

Only available for the 3rd mode, this multiplies the current calculated ray lenght by the number of intersecting objects.

**Note:** For example, if a smaller sphere resides inside a sphere, the result will be the sum of 3 ray lenghts. The first one will be between the front entry point of the biggest sphere and the front entry point of the smallest sphere. The 2nd ray lenght calculated will be the one inside the smaller sphere and will be multiplied by 2, because we are actually inside 2 spheres now. The last one will be between the exit point of the smallest sphere and the exit point of the biggest sphere.

<hr/>

## Options ##

### Backface is <em>[backface]</em> ###

This is important when dealing with refraction and transparency.

<ul>
<li>Always 0.0.</li>
<li>Always 1.0.</li>
<li>Equal to Maximum Ray Length.</li>
<li>Considered normally.</li>
</ul>

**Note:** If this shader is used to drive the transparency, you want the backface to be "Always 1.0", otherwise, a second evaluation of the thickness will be evaluated for the refracted ray hitting the second surface. Another important note is the fact that if not considered normally, the values are not normalized even if a normalization has been asked, hence the "Always 1.0" in the previous situation.

### Intersect Others <em>[intersectOthers]</em> ###

Thickness considers other objects inside.

**Note:** See Maximum Ray Depth for a good example.

### No Hit means <em>[noHitMode]</em> ###

When a thickness ray doesn't hit anything, you either have the choice to consider the surface :

<ul>
<li>Infinitely thin.</li>
<li>Infinitely thick.</li>
</ul>

**Note:** With infinitely thick, you can represent an ocean, for example, with only a grid, you don't need a sea bed.

<hr/>

## Ray Settings ##

### Maximum Ray Depth <em>[maxRayDepth]</em> ###

Simply put, the maximum ray depth, is the maximum number of times a ray will intersect a surface and trace another ray. If 0 is chosen, it means there is no maximum depth and the ray will continue until it doesn't hit anything.

**Note:** In "Thickness of this object" mode, if you have 3 nested cubes [ a cube inside another cube inside another cube ]and uncheck "Intersect Others", when the eye-ray hits the biggest cube's surface, it will launch another ray to check the thickness. When this ray ( depth 1 ) hit the 2nd cube, it will figure it's not the same cube, so it will launch another ray from that intersection point and this ray will have a depth of 2, meaning that if you have a maximum ray depth of 1, you will stop before shooting that ray and see the shape of the 2nd cube in black (or white if Inverse normalize). Following the same logic, in order for this exemple to work, you'll need a maximum ray depth of 5.

### Maximum Ray Length <em>[maxRayLength]</em> ###

Maximum total lenght of thickness rays.

### Use Max Ray Length <em>[usemaxRayLength]</em> ###

Thickness rays shot by this shader will have a maximum total lenght after which it will consider that the ray didn't intersect anything.

<hr/>

## Output Settings ##

### Normalize Mode <em>[normalizeMode]</em> ###

Normalizes with maximum ray length [0,1] or invert the normalized result. If you don't normalize, the result will be the raw thickness in softimage units.

<ul>
<li>Don't normalize.</li>
<li>Normalize with max ray length.</li>
<li>Inverse normalize with max ray length.</li>
</ul>

**Note:** If you're driving the transparency of an object with this shader, you will want to choose "Inverse normalize ..." thicker pixels will be dark, thicker means less transparency and thinner will be light.

<hr/>

## Blur ##

### Sample Level <em>[sampleLevel]</em> ###

The square root of the number of samples taken to create blurred background effect.

**Note:** If this is set to 5, 25 rays will be shot.

### Clamp Sample Count <em>[useSampleCount]</em> ###

Check this and use the Max Sample Count to limit the number of environmenet samples taken.

### Max Sample Count <em>[sampleCount]</em> ###

The maximum number of samples taken from the environment.

**Note:** Sample Level isn't texturable because the random samples are generated at update time. Using this port, you can texture the maximum number of rays shot knowing that it can never be higher than the square of  the Sample Level value.

### Max Sample Count Multiplier <em>[sampleCountMultiplier]</em> ###

A simple multiplier used to raise an 8-bit picture value above 1.

**Note:** You can set this to 255 and texture with the absolute value of samples you want.

### Cone Angle <em>[coneAngle]</em> ###

The maximum cone angle in which the samples will be taken from. If set to 0, only 1 sample will be taken no matter the sample level.

**Note:** Shooting more rays will soften the noise.

### Gloss <em>[cosLobeGloss]</em> ###

This gloss translates into the cosine exponent of the cone distribution. This means that a value of 0 will produce a uniform distribution inside the cone while a higher value will give more of an elleptical shape distribution (Phong peaks). In other words, using a cone angle of 180 will give exactly a cos^n distribution.

**Note:** The equation used to transform gloss into exponent is : `Exponent = Gloss/(1-Gloss)^8`. A Gloss of 0.188 gives approximately an exponent of 1.

<hr/>

## Advanced Options ##

### Use safe directions <em>[dirSafe]</em> ###

When activated, reflected rays will use Arnold's `AiReflectSafe(...)` function that "makes sure the reflected vector doesn't penetrate below the geometric normal, which happens when the smooth (interpolated) normal points away from the viewing direction near silhouettes".

### Enter surface by (0.0001 units) <em>[enterSurface]</em> ###

When intersecting a polygon, the origin of the next ray shot from there will actually be translated along the backface normal by this `value * 0.0001`. Putting a negative value will translate along the front normal.

### Use geometric normal to limit cone angle <em>[useVdotNForMaxAngle]</em> ###

When this option is checked, the cone angle value will be scaled down to ensure no rays go through the own surface.

### Multiplys geometric limit by <em>[geometricLimitMultiplier]</em> ###

This enforce the previous option by further scaling down the cone.

<hr/>

## Custom Direction ##

### Custom Direction <em>[customDirection]</em> ###

A custom vector for direction purposes.
