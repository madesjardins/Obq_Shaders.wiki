### Class ###

Texture [Message &gt; Get]

### Output ###

Boolean/Color/Float/Integer/Vector

### Synopsis ###

Outputs a value attached to a key in the message bank.

![Usage](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_Toon_02.jpg)

Fig.1 : `Obq_Toon` writes the scalar input value the gradient should have into the message "OToon" and `Obq_MessageGetFlt` gets it.

**Note:** The `Obq_Toon` with the gradient workflow needs this particular shader.

### Usage ###

Simply connect this into the corresponding type port and write the key's name or choose a preset to fetch the associated value in that ShaderGlobals. If the key doesn't exist, the <em>Default Value</em> will be returned.

<hr/>

### Default Value <em>[defaultValue]</em> ###

If a key doesn't exist, this value will be output.

### Mode <em>[mode]</em> ###

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Custom</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">use a custom key.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="40"><span class="enumElem">Preset</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">use a predefined key from a list of presets.</td></tr>
</table>

### Preset <em>[preset]</em> ###

Available when you choose <em>Preset</em> mode, this is a list of predefined keys.

### Key <em>[key]</em> ###

The key (string).