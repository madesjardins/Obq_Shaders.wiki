### Class ###

Texture [Passthrough &gt; Message &gt; Store]

### Output ###

Color RGBA

### Synopsis ###

Instead of outputting the value attach to a key in the message bank like `Obq_MessageGet*`, this node is a passthrough node that stores that particular value in an AOV.

### Usage ###

Use an `Obq_MessageSet*` as a passthrough to attach a value to a key, pass it downstream and use an `Obq_MessageGet*` to fetch it. You can also use a `Obq_MessageStore*` to fetch and store that value in a AOV, this is useful for saving reflection matte.

![Synopsis image](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/doc/help_files/images/Obq_MessageStoreFlt_01.jpg)

Fig.1 : In this example, we wanted to isolate the pixels on the ground influenced by the lizard, for glossy reflexion only.

<hr/>

### Passthrough <em>[passthrough]</em> ###

The passthrough port for the shader.

### Key <em>[key]</em> ###

The key (string).

### Store In <em>[AOVName]</em> ###

The AOV in which to store the value.

### Store value after passthrough evaluation <em>[setAfter]</em> ###

Instead of storing the value before evaluation, this allows to store it after, which is the proper way of doing things here.

### Default Value <em>[defaultValue]</em> ###

If the key doesn't exist, use this default value.

