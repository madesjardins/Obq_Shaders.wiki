### Class ###

Light Filter

### Synopsis ###

A light filter used for changing saturation (no clamping) of light based on float message.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_LightSaturationFilter_01.jpg)

Fig.1 : Example of a bunny with a saturation controlling material resting on a grid with normal material.

### Usage ###

Plug an `Obq_LightSaturationFilter` into a filter port of a light and use an `Obq_MessageSetFlt` on specific materials to trigger a saturation change.

<hr/>

### Mode <em>[mode]</em> ###

Different modes :

<table>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="160"><span class="enumElem">Simple saturation modifier</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Change saturation value no matter what.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="160"><span class="enumElem">Use trigger message</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Use a specific value associated to a float message key to trigger a saturation change.</td></tr>
<tr><td width=15> </td><td width=20 valign="top" align="center">&bull;</td><td valign="top" align="left" width="160"><span class="enumElem">Use message as saturation</span></td><td valign="top" align="center" width = 10>:</td><td valign="top" align="justify">Use the value associated to a float message key as saturation.</td></tr>
</table>

### Key <em>[key]</em> ###

The key of the float message.

### Trigger Value <em>[triggerValue]</em> ###

When the value associated to the float message key is equal to this one, the new saturation will be the <em>Saturation</em> parameters.

### Saturation <em>[saturation]</em> ###

The saturation to use in case of a triggered saturation change.

### Default Saturation <em>[defaultSaturation]</em> ###

The default saturation value to use if no message is associated to <em>Key</em>.
