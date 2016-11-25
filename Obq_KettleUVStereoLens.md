### Class ###

Lens

### Synopsis ###

A camera lens shader using the CKettleBaker class of Jules Stevenson that sends rays from a UV coordinate on a mesh to the same UV coordinate on a different mesh in mono or stereo. It's an enhanced combination of Obq_StereoLens and Kettle_Bake.

**Note:** This shader can also be used for baking (render mapping) textures using multiple UV sets.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_KettleUVStereoLens_01.jpg)

Fig.1 : Not, it's not a mutilated animal, it's a Stanford bunny rendered with an inward cylindrical stereo camera centered but not collapsed on its face.

### Usage ###

Follow these steps for full stereo features :

<ul>
<li>Create the origin mesh with UVs and freeze modeling/transforms.</li>
<li>Add an Arnold visibility property on the origin mesh and uncheck everything.</li>
<li>Duplicate origin mesh, rename properly, change scale/shape and freeze modeling/transforms.</li>
<li>Create origin camera of aspect ratio = 1, near clipping plane = 0.001, with an Arnold camera option property set to custom and put Obq_KettleUVStereoLens on it.</li>
<li>Pose constraint the origin mesh on the origin camera.</li>
<li>Pose constraint the target mesh on origin camera or on a different camera if both meshes move separately.</li>
<li>Alternatively, you can pose constraint cameras on meshes instead.</li>
<li>Open the Obq_KettleUVStereoLens UI on the origin camera, click on "Pick Origin and Target Polymeshes" button and do so.</li>
<li>Select desired view mode and stereo parameters (including desired final target resolution of a mono frame).</li>
<li>Select origin camera as pass render camera.</li>
<li>Once rendered, copy paste the Nuke Crop info into Nuke to split the image into left-right images.</li>
</ul>

For baking/render mapping, simply use the object mesh as origin mesh in <em>Bake</em> view mode and no Arnold visibility property. Make sure the Epsilon parameter in the Advanced tab is bigger than near clipping plane of origin camera.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_KettleUVStereoLens_03.jpg)

Fig.2 : Bake mode example, the camera is constrained to the origin mesh, which is the bunny.

<hr/>

## Rendered View ##

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_KettleUVStereoLens_02.jpg)

Fig.3 : Converged on target mesh stereo view mode.

### View Mode <em>[view_mode]</em> ###

The view mode used :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Center</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Mono view centered on UV of origin mesh and in direction of same UV of target mesh.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Left</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Left mono view of stereo pair.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Right</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Right mono view of stereo pair.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Stereo &lt;Side-by-Side&gt;</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Side-by-side stereo view.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Stereo &lt;over-under&gt;</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Stacked stereo view.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Bake</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">View mode used for baking/render mapping textures, centered on UV of origin mesh but offset of an epsilon in the normal direction and looking in the inverted normal direction.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="120"><span class="enumElem">Normal</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Like the <em>Bake</em> mode, but looking in the normal direction.</td></tr>
</table>

<hr/>

## Polymeshes ##

### Origin Polymesh <em>[origin_polymesh]</em> ###

The polymesh used for camera ray origin.

**Warning:** The origin mesh must be constrained to a camera or a camera must be constrained to it.

### Origin UV Set <em>[uv_set_origin]</em> ###

The UV set used on origin polymesh.

### Target Polymesh <em>[target_polymesh]</em> ###

The polymesh used for camera ray direction.

**Note:** You don't have to supply a target mesh in <em>Bake</em> nor in <em>Normal</em> view mode.

**Warning:** The target mesh must be constrained to a camera or a camera must be constrained to it.

### Target UV Set <em>[uv_set_target]</em> ###

The UV set used on target polymesh.

### Status <em>[polymeshes_status]</em> ###

Information on validity of meshes.

<hr/>

## Stereo Settings ##

### Stereo Type <em>[stereo_type]</em> ###

<table
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="70"><span class="enumElem">Parallel</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Both left and right eye rays will be parallel to the line between the UV coordinate on the origin mesh and the same UV coordinate on the target mesh.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="70"><span class="enumElem">Converged</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Left and right rays will converge at a point define by the zero parallax mode.</td></tr>
</table>

### Interaxial Separation <em>[interaxial_separation]</em> ###

The distance in 3D units between the left and the right ray origin.

### Zero Parallax Mode <em>[zero_parallax_mode]</em> ###

Where the converging rays will intersect each other.

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="100"><span class="enumElem">Use Target Mesh</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Left and right eye rays will converged on the UV coordinate on the target mesh.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="100"><span class="enumElem">Distance</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Left and right eye rays will converge at a distance given by the zero parallax distance from the UV coordinate on the origin mesh.</td></tr>
</table>

### Zero Parallax Distance / Focus Distance <em>[zero_parallax_distance]</em> ###

The distance in 3D units where the left and right eye rays converge.

**Note:** This is also used for the focus distance when using depth of field.

<hr/>

## Automatic Overscan ##

Automatic overscan counters the blended lines of pixels by rendering just a few pixels wider.

### Filter Size <em>[filter_size]</em> ###

The width of the filter in the render options &gt; Sampling &gt; Pixel Filtering &gt; Width.

**Note:** Because of filtering, the lines of pixels immediately next to the left-right border are blended, the floor(filter_width/2) lines in fact. To correct this, an automatic overscan mode was created. Make sure the render width and height are correct. Copy-paste the left/right crop text in Nuke to create the adequate crop nodes.

<hr/>

## Target Resolution ##

### Width <em>[target_resolution_x]</em> ###

The final width in pixels you want each left/right frame to have.

### Height <em>[target_resolution_y]</em> ###

The final height in pixels you want each left/right frame to have.

<hr/>

## Render Resolution ##

### Width <em>[render_resolution_x]</em> ###

The width in pixels needed to give the target width once cropped because of blended pixels.

### Height <em>[render_resolution_y]</em> ###

The height in pixels needed to give the target height once cropped because of blended pixels.

### Automatic update of pass output resolution <em>[update_pass_resolution]</em> ###

Checking this will enable the update of the resolution automatically in the pass options.

<hr/>

## Nuke Info ##

Copy-paste the text to create the proper crop nodes in Nuke.

<hr/>

## Render Region ##

### Render Region Only <em>[use_render_region]</em> ###

Allow the render of only a region of UVs.

### Render Region Only <em>[crop_to_region]</em> ###

If on, the size of the rendered image will be cropped around this region. If off, pixels will be black outside region.

### Lower Bound UV <em>[regionU0, regionV0]</em> ###

The bottom-left corner of the UV region to render.

### Higher Bound UV <em>[regionU1, regionV1]</em> ###

The top-right corner of the UV region to render.

<hr/>

## Acceleration ##

### Grid Size <em>[grid_size]</em> ###

The acceleration grid's resolution used to store UV-vertex information.

<hr/>

## Other ##

### Epsilon <em>[interaxial_epsilon]</em> ###

The epsilon used for calculating left/right directions and the surface offset in <em>Bake</em> view mode.

<hr/>

## Depth of Field ##

### Enable <em>[use_dof]</em> ###

Enable the depth of field.

**Note:** If you enable this here, you don't need to enable it in the Render Options.

**Note:** The result is not exactly the same as Arnold's default DoF, but it's very similar.

### Size <em>[aperture_size_]</em> ###

This size controls the amount of blur (size of the iris).

### Aspect Ratio <em>[aperture_aspect_ratio_]</em> ###

The aspect ratio of the lens. Values smaller than 1 will give an horizontal elongated oval vand values greater than 1 will give a vertical elongated oval.

### Polygonal Aperture <em>[use_polygonal_aperture]</em> ###

The shape of the iris is polygonal instead of circular.

### Blades <em>[aperture_blades_]</em> ###

The number of blades the iris has. For example, using 5 blades will give a pentagon shaped iris.

### Blade Curvature <em>[aperture_blade_curvature_]</em> ###

A value representing how sharp is the shape of the iris. A value of 1 will give a perfect circle. A value of 0 will give a sharp shape. Values smaller than 0, will tend to give a star shape iris.

![Blade curvature](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_bokeh_04.jpg)

Fig.4 : Blade curvature of 1, 0, -1, -2 and -3.

### Rotation <em>[aperture_rotation_]</em> ###

The rotation in degrees of the shape of the iris.

<hr/>

## Bokeh Quality ##

The bokeh "quality" look can be altered using a bias and gain parameters. This effectively changes the distribution of the rays.

**Note:** These parameters will eventually be replaced by better sampling functions and image based bokeh.

### Invert <em>[bokeh_invert]</em> ###

Invert the output of the bias/gain operation.

### Bias <em>[bokeh_bias]</em> ###

Bias control of the bokeh.

### Gain <em>[bokeh_gain]</em> ###

Gain control of the bokeh.

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Poor bokeh</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">(invert, bias, gain)  values around (false, 0.7, 0.2 ).</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Neutral bokeh</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">(invert, bias, gain)  = (false, 0.5, 0.5 ).</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="90"><span class="enumElem">Good bokeh</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">(invert, bias, gain) values around (true, 0.33, 0.685 ).</td></tr>
</table>

![Bokeh looks2](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_bokeh_03.jpg)

Fig.5 : Poor, Neutral and Good bokeh.
