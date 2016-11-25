### Class ###

Material [Passtrough]

### Output ###

Color RGBA

### Synopsis ###

`Obq_SurfaceEnvironement` is an upgraded version of sta_environment that you can use directly without using an environment port. This is usually mixed in the beauty or used with the AOV passthrough.

### Usage ###

`Obq_SurfaceEnvironement` is great for mix in an object material or passthrough with a shader and calculate the result in an AOV. You can also use this node to have a per object environment rotation using overrides.

![Usage image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Environment_01.jpg)

Fig.1 : In this example, we use the `Obq_Environment` of the pass shader to light the sphere, but we secretly render the reflections from the `Obq_SurfaceEnvironment` node and store it inside an AOV without affecting the main result.

<hr/>

## Pass Environment Shader ##

### Use The Pass Environment Shader <em>[usePassEnvShader]</em> ###

Sends a ray to the pass environment shader instead of using this shader's image.

**Note:** All transforms, roughness settings and intensity of this node will also be used for cumulative effects. It could be useful to have a per object rotation by overloading the transforms of this node, but using the pass environment's image.

### Ray Type <em>[rayTypeEnv]</em> ###

Sets the ray type of the ray sent to the pass environment shader. Available upon checking the above option.

**Note:** This is very useful if you have a ray type switch in your pass shader.

<hr/>

## Image ##

### Image <em>[tex]</em> ###

The image to use as texture.

### Use Alpha <em>[considerAlpha]</em> ###

Use the alpha channel of the image in the evaluation.

**Note:** This is off by default and unless you need it to drive an effect, it should remain off.

### Mapping Mode <em>[mapMode]</em> ###

How to map this texture on a virtual environment sphere :

<ul>
<li>Mirrored Ball</li>
<li>Angular Map</li>
<li>Lattitude-Longitude</li>
<li>Vertical Cross</li>
</ul>

### Flip U <em>[flipU]</em> ###

Flips the image horizontally.

### Flip V <em>[flipV]</em> ###

Flips the image vertically.

<hr/>

## Ray Options In Object Render Tree ##

### Direction <em>[onSurfaceMode]</em> ###

When using this shader in the environment port of an object's material, you can use different directions :

<ul>
<li>View Direction</li>
<li>View Direction (Inverted)</li>
<li>Surface Normal Direction</li>
<li>Surface Normal Direction (no bump)</li>
<li>Surface Normal Direction (Inverted)</li>
<li>Surface Normal Direction (no bump, Inverted)</li>
<li>Surface Normal Direction (Front-Facing)</li>
<li>Surface Normal Direction (Back-Facing)</li>
<li>Reflection Direction</li>
<li>Reflection Direction (no bump)</li>
<li>Refraction Direction</li>
<li>Refraction Direction (no bump)</li>
<li>Custom Direction [ port accessible in the "Ray Options"group in the render tree ]</li>
</ul>
**Note:** This option doesn't apply to pass shaders because the direction of ray that hits the background will be used.

### IOR <em>[ior]</em> ###

Available when Refraction Direction is used, IOR stands for Index Of Refraction.

### Custom Direction <em>[customDirection]</em> ###

This is the vector used as custom direction.

**Note:** It's only accessible via the port of the node's render tree layout.

<hr/>

## Intensity ##

### Intensity <em>[intensity]</em> ###

This is a basic value multiplier.

<hr/>

## Roughness ##

### Sample Level <em>[sampleLevel]</em> ###

The square root of the number of samples taken to create blurred background effect.

**Note:** If this is set to 5, for example, 25 rays will be shot.

### Cone Angle <em>[coneAngle]</em> ###

The maximum cone angle in which the samples will be taken from. If set to 0, only 1 sample will be taken no matter the sample level.

**Note:** Shooting more rays will soften the noise.

### Cos Lobe Gloss <em>[cosLobeGloss]</em> ###

This gloss translates into the cosine exponent of the cone distribution. This means that a value of 0 will produce a uniform distribution inside the cone while a higher value will give more of an elleptical shape distribution (Phong peaks). In other words, using a cone angle of 180 will give exactly a cos^n distribution.

**Note:** The equation used to transform gloss into exponent is : `Exponent = Gloss/(1-Gloss)^8`. Ex: A Gloss of 0.188 gives approximately an exponent of 1.

### Clamp Sample Count <em>[useSampleCount]</em> ###

Check this and use the Max Sample Count to limit the number of environmenet samples taken.

### Max Sample Count <em>[sampleCount]</em> ###

The maximum number of samples taken from the environment.

**Note:** Sample Level isn't texturable because the random samples are generated at update time. Using this port, you can texture the maximum number of rays shot knowing that it can never be higher than the square of  the Sample Level value.

### Max Sample Count Multiplier <em>[sampleCountMultiplier]</em> ###

A simple multiplier used to raise an 8-bit picture value above 1.

**Note:** You can set this to 255 and texture with the absolute value of samples you want.

<hr/>

## Transformation ##

### Use rotation at a global scope <em>[globalRotation]</em> ###

Checking this option will calculates the rotation matrix at update time. Meaning it'll be faster if you don't need per pixel rotations.

### Rotation <em>[rotation]</em> ###

Rotation angles in degrees around the principal axis.

<hr/>

## Render Channel ##

### Passthrough -&gt; Result only in AOV <em>[passthrough]</em> ###

This is a passthrough option if you want the result to be rendered only in the render channel.

### Passthrough Shader <em>[passthroughShader]</em> ###

Only visible as a port in the node's render tree layout, this is the value that will passthrough without being modified by the result of this shader. Only activated if the above boolean is set to "On".

### Render Channel <em>[renderChannel]</em> ###

The AOV in which you want to render the result.

