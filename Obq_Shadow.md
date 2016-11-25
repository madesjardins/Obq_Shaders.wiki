### Class ###

Material

### Output ###

Color RGB

### Synopsis ###

A shadow catcher shader capable of generating the colored shadows of image based lighting. Ideal for CG integration in live action, a few options are there to specify which objects were already casting shadows in the plate.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Shadow_01.jpg)

Fig.1 : In this example, a CG T-Rex is added to a live action scene in which a perforated box was resting a table. Additionnal shadows of the T-Rex are needed on both the box and the table, but one must be careful not the add shadows of the T-Rex where the box stops the light from hitting the T-Rex. From left to right : the scene, shadows of the T-Rex when lit with a downward distant light in ratio mode, shadows of the T-Rex when lit with an HDR plugged into a skydome in "Shadow Ratio" mode and then in "Shadow Difference" mode.

### Usage ###

A new pass should be created for this:

<ul>
<li>First, create a partition with all the CG objects (T-Rex) and another one with all the objects that were in the plate ( box and table in this example).</li>
<li>On both partitions, add an Arnold_Parameters property (and/or override) and <b>uncheck the opaque parameter</b>.</li>
<li>Then, on the CG partition, use an override to disable "Primary Ray Visibility".</li>
<li>On both partitions, you need to override the surface port of the materials with Obq_Shadow nodes. The one on the CG partition must have its "Trace Type" set to "Caster" and the one on the plate objects must be set to "Receiver". Use either the "Shadow Ratio" mode to multiply the plate or the "Shadow Difference" mode as mask in a grade node in Nuke.</li>
</ul>

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Shadow_02.jpg)

<hr/>

### Mode <em>[mode]</em> ###

The different modes for the shader output.

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="130"><span class="enumElem">Diffuse Shadowed</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Objects are shaded with a simple diffuse shader with shadows.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="130"><span class="enumElem">Diffuse Unshadowed</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Objects are shaded with a simple diffuse shader without shadows.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="130"><span class="enumElem">Shadow Ratio</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">The ratio between the shadowed and unshadowed shading. Multiply your plate with the result.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="130"><span class="enumElem">Shadow Difference</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">The difference between the shadowed and unshadowed shading. Use as mask in a grade node and offset negatively.</td></tr>
</table>

### Trace Type <em>[traceType]</em> ###

Determine whether the object should receive and/or cast shadows.

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="130"><span class="enumElem">Receiver</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">This object only receives shadows. Settings for objects in the plate.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="130"><span class="enumElem">Caster</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">This object only casts shadows. Settings for CG objects not in the plate. Usually, you want to have this object invisible to camera rays.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="130"><span class="enumElem">Caster and Receiver</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">This object casts and receives shadows. Not very useful, but who knows...</td></tr>
</table>

### Opacity <em>[opacity]</em> ###

Additional settings for opacity.

### Shadows on unlit faces <em>[shadowsOnUnlit]</em> ###

Treats unlit polygons as shadowed. For example, the lower hemisphere of a sphere lit from above will be considered as shadowed.

