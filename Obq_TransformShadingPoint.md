### Class ###

Texture [Passthrough &gt; Modify &gt; Shader Globals]

### Output ###

Color RGBA

### Synopsis ###

`Obq_TransformShadingPoint` is a passthrough node that transforms the shading point. This is particiularly useful when you want to move VDB simulations coming from Houdini.

### Usage ###

Use as the node that connects into the material node (surface or volume port).

<hr/>

## Passthrough ##

### Shader <em>[passthrough]</em> ###

The input for your shading branch.

<hr/>

## Coordinates ##

### Space <em>[coordinates]</em> ###

The space coordinates for this modification :

<ul>
<li>Object</li>
<li>World</li>
</ul>

<hr/>

## Transforms ##

Use the buttons to link or set to objects transform.

### Transform mode <em>[mode]</em> ###

Options are :

<ul>
<li>SRT</li>
<li>Matrix</li>
</ul>

### Invert <em>[invert]</em> ###

This inverts the transforms.

### Rotation Order <em>[rotationOrder]</em> ###

This is the rotation order needed for the SRT mode.

### Scale <em>[scale]</em> ###

### Rotation <em>[rotation]</em> ###

### Translation <em>[translation]</em> ###

### Transforms <em>[transforms]</em> ###

The matrix.

