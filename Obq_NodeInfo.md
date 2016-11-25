### Class ###

Texture [Passthrough &gt; Print]

### Output ###

Color RGBA

### Synopsis ###

`Obq_NodeInfo` prints all the parameters and metadata of the current, another, the universe options or the render camera node.

### Usage ###

Simply use the node as a passthrough in a material and select <em>Warnings + info</em> as verbosity level of render options.

<hr/>

### Passthrough <em>[passthrough]</em> ###

Passthrough port, whatever comes in, comes out intact.

### Mode <em>[mode]</em> ###

What node to inspect :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="105"><span class="enumElem">This Node</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">The Obq_NodeInfo</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="105"><span class="enumElem">Other Node</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">A specific object in the scene, use the <em>Node Name</em> parameter to write full name.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="105"><span class="enumElem">Universe Options</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">The Arnold Universe Options node.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="105"><span class="enumElem">Render Camera</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">The current camera used to render.</td></tr>
</table>

### Node Name <em>[node_name]</em> ###

The full name (including model) of the object you want to inspect.

