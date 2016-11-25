### Class ###

Texture [Passthrough &gt; Message &gt; Set]

### Output ###

Color RGBA

### Synopsis ###

Attaches a value to a key in the message bank. You can use the `Obq_Message` nodes to create reflection mattes, use different images, etc. depending on what object is hit first and stuff like that. These nodes are basically simplified version of Stefano's `sja_radio` shaders.

### Usage ###

Use an `Obq_MessageSet*` as a passthrough to attach a value to a key, pass it downstream and use an `Obq_MessageGet*` to fetch it. You can also use a `Obq_MessageStore*` to fetch and store that value in a AOV, this is useful for saving reflection matte.

<hr/>

### Passthrough <em>[passthrough]</em> ###

The passthrough port for the shader.

### Key <em>[key]</em> ###

The key (string).

### Value <em>[value]</em> ###

The value to attach to the key.

### Set value after passthrough evaluation <em>[setAfter]</em> ###

Instead of attaching the value before evaluation, attach it after.

### Restore value after if any <em>[restoreValue]</em> ###

Restore the value associated with the key to <em>Default restored value</em> after evaluation when <em>Set value after passthrough evaluation</em> is off.

### Default restored value <em>[defaultRestoredValue]</em> ###

Value restored.

