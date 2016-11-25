### Class ###

Texture [Getter]

### Output ###

Integer

### Synopsis ###

Obq_RayDepth outputs the total ray depth or ray depth for a particular type of ray.

### Usage ###

Simply use this node with a multi-switch or a scalar logic and a switch to branch depending on the current ray depth.

<hr/>

## RayType ##

### Ray Type <em>[type]</em> ###

Different ray types :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="35"><span class="enumElem">All</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Total ray depth.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="35"><span class="enumElem">Reflection</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Reflected only ray depth.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="35"><span class="enumElem">Refraction</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Refracted only ray depth.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="35"><span class="enumElem">Glossy</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Glossy reflected only ray depth.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="35"><span class="enumElem">Diffuse</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Diffused only ray depth.</td></tr>
</table>
