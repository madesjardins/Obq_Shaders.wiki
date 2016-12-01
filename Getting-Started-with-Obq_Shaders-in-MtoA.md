Here is a guide to help artists install and use the Obq_Shaders with Maya and MtoA.

**Note:** The MtoA port of the shaders are still a work in progress so some rendering features might not fully match what is accessible in SItoA.

## Obq_Shader Installation ##

**Step 1.** Get the latest files by downloading a zipped copy of the Obq_Shaders from GitHub:

[https://github.com/madesjardins/Obq_Shaders/releases](https://github.com/madesjardins/Obq_Shaders/releases)

***

**Step 2.**  Install the shader resources:

**On Windows:**

Install the [Microsoft Visual C++ 2010 redistributable package (x64)](http://www.microsoft.com/en-us/download/details.aspx?id=14632) if you don't already have it on your system.

Copy the contents of the "`Obq_Shaders\maya\metadata\`" folder into:

    C:\solidangle\mtoadeploy\<Maya Version>\shaders\

Copy the contents of the "`Obq_Shaders\maya\ae\`" folder into:

    C:\solidangle\mtoadeploy\<Maya Version>\scripts\mtoa\ui\ae\

Copy the contents of the "`Obq_Shaders\maya\icons\`" folder into:

    C:\solidangle\mtoadeploy\<Maya Version>\icons\

Copy the contents of the "`Obq_Shaders\maya\attrPresets\`" folder into:

    C:\Users\<User Account>\Documents\maya\<Maya Version>\presets\attrPresets\

Copy the .dll shaders from inside the "`Obq_Shaders\bin\<Arnold Version>\`" folder into:

    C:\solidangle\mtoadeploy\<Maya Version>\shaders\

**Optional Windows Step: How to use `Obq_Simbiont`**

Copy the `Obq_Shaders\bin\dte\dte_2600_64.dll` (DarkTree library) to either `C:\Windows\` or another [Windows] arbitrary directory (AD). If you chose the AD method, you'll need to append this AD to the PATH environment variable. 

For example, you can add: `set PATH=%PATH%;\\serverX\dte_folder` in the .bat that launches Maya (without the quotes). You will also need copy the `\bin\dte\dte_components` folder somewhere and change the path on line 30 of the `Obq_SimbiontTemplate.py` (the `componentLibsPath` parameters).

If you don't own a copy of DarkTree, you can download some DarkTree files here:  
[http://www.darksim.com/html/downloads.html](http://www.darksim.com/html/downloads.html)

**On macOS:**

Copy the contents of the "`Obq_Shaders/maya/metadata/`" folder into:

    /Applications/solidangle/mtoa/<Maya Version>/shaders/

Copy the contents of the "`Obq_Shaders/maya/ae/`" folder into:

    /Applications/solidangle/mtoa/<Maya Version>/scripts/mtoa/ui/ae/

Copy the contents of the "`Obq_Shaders/maya/icons/`" folder into:

    /Applications/solidangle/mtoa/<Maya Version>/icons/

Copy the contents of the "`Obq_Shaders/maya/attrPresets/`" folder into:

    ~/Library/Preferences/Autodesk/maya/<Maya Version>/presets/attrPresets

Copy the .dylib shaders from inside the "`Obq_Shaders/bin/<Arnold Version>/`" folder into:

    /Applications/solidangle/mtoa/<Maya Version>/shaders/

**On Linux:**

Copy the contents of the "`Obq_Shaders/maya/metadata/`" folder into:

    /opt/solidangle/mtoa/<Maya Version>/shaders/

Copy the contents of the "`Obq_Shaders/maya/ae/`" folder into:

    /opt/solidangle/mtoa/<Maya Version>/scripts/mtoa/ui/ae/

Copy the contents of the "`Obq_Shaders/maya/icons/`" folder into:

    /opt/solidangle/mtoa/<Maya Version>/icons/

Copy the contents of the "`Obq_Shaders/maya/attrPresets/`" folder into:

    /home/<User Account>/maya/<Maya Version>/presets/attrPresets/

Copy the .so shaders from inside the "`Obq_Shaders/bin/<Arnold Version>/`" folder into:

    /opt/solidangle/mtoa/<Maya Version>/shaders/

***

**Step 3.**  Add the Arnold bin folder to your system environment `$PATH` (macOS/Linux) or `%PATH%` (Windows) variable.

Having Arnold's kick program in your PATH variable will allow you to render Arnold `.ass` scene exports from MtoA using the `kick.exe` program from the terminal. This set up also makes it easier to use the MtoA provided Arnold standalone program from inside a render farm controller program.

**On Windows:**

    %PATH%=C:\solidangle\mtoadeploy\<Maya Version>\bin

**On macOS:**

    $PATH=/Applications/solidangle/mtoa/<Maya Version>/bin

**On Linux:**

    $PATH=/opt/solidangle/mtoa/<Maya Version>/bin

**Step 4.**  Add the MtoA shaders folder to an `ARNOLD_PLUGIN_PATH` environment variable so the shader libraries can be located correctly:

**On Windows:**

    %ARNOLD_PLUGIN_PATH%=C:\solidangle\mtoadeploy\<Maya Version>\shaders

**On macOS:**

    $ARNOLD_PLUGIN_PATH=/Applications/solidangle/mtoa/<Maya Version>/shaders

**On Linux:**

    $ARNOLD_PLUGIN_PATH=/opt/solidangle/mtoa/<Maya Version>/

***

**Step 5.**  Check that Arnold is licensed and active by opening a command prompt window and typing `kick -licensecheck`. This will let you see if Arnold Standalone,which comes with C4DtoA is set up and installed correctly.

***

**Step 6.**  Restart Maya.


## OBQ Shaders in Maya ##

The easiest way to check if MtoA has loaded the Oblique shaders is by opening up Maya's `Create Node` window and clicking on the Arnold render node section on the left side of the window. If the OBQ shaders are visible in the list and they have a custom "OBQ" icon, then the shaders were installed correctly.

![OBQ Shaders in the Maya Create Node Window](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/maya/docs/images/create_node_window.png)

If MtoA has a problem loading the OBQ shaders you can check the Maya "Script Editor" window, and the "Output" window for more details.

## Version History ##

### 2016-11-25 Changes ###

- **[ACH]** Updated the Maya install notes.
- **[ACH]** the online GitHub Wiki pages were added.

### 2015-05-18 Changes ###

- **[ACH]** Added a metadata file and an ae template for the new **Obq_KettleUVStereoLens** lens shader that is under development for panoramic stereo rendering with the camera rays derived from an input mesh.

### 2015-04-22 Changes ###

- **[ACH]** Updated the metadata file and the ae template for the Obq_StereoLens, and Obq_AngularCamera shaders in MtoA.
- **[ACH]** Added a Obq_LensDistortion metadata file.
- **[ACH]** Fixed the Obq lens shader GUI loading issues.

### 2015-03-01 Changes ###

- **[ACH]** Updated the metadata file and the ae template for the Obq_StereoLens shader in MtoA.

### 2015-03-01 Changes ###

- **[ACH]** Updated the metadata files to add a Houdini "OBQ Shaders" category, and improved the Houdini GUI labeling.

### 2015-01-26 Changes ###

- **[ACH]** Updated the metadata file to add a the attribute "is_perspective" to the lens shaders. This should help fix the Arnold "Not a perspective camera, cannot use view-dependent subdivision" error.	[https://trac.solidangle.com/mtoa/ticket/1646#comment:9](https://trac.solidangle.com/mtoa/ticket/1646#comment:9)

### 2014-12-02 Changes ###

- **[ACH]** Added a Maya attrPresets folder and ported the 42 `Obq_Fresnel` material presets from the `Obq_Fresnel.spdl` file into the Maya attribute editor "Presets" menu format.

### 2014-11-30 Changes ###

- **[ACH]** Updated the metadata file to add the new v303 shaders and fix indentation
- **[ACH]** Updated Obq Help links in ae template files  
- **[ACH]** Added new Maya Node IDs to Metadata files:
	- Obq_MessageSetFlt
	- Obq_MessageStoreFlt
	- Obq_SetAlpha
	- Obq_SpectrumColor
	- Obq_TransformShadingPoint
- **[ACH]** Created a new `Obq_ColorspaceConverter` ae template file  
- **[ACH]** Created a new `Obq_MessageSetFlt` ae template file  
- **[ACH]** Created a new `Obq_MessageStoreFlt` ae template file  
- **[ACH]** Renamed ae template file `Obq_MessageFltTemplate.py` to `Obq_MessageGetFltTemplate.py`
- **[ACH]** Updated `Obq_MessageGetFltTemplate.py` and mtd to change `message` attribute to `key`.
- **[ACH]** Updated `Obq_RandomColorTemplate.py` and mtd to add the `XtoA` attribute.
- **[ACH]** Updated `Obq_OpacityTemplate.py` and mtd to add the modified attributes.
- **[ACH]** Updated `Obq_FresnelTemplate.py` and mtd to add the modified attributes.

### 2014-10-19 Changes ###

- **[ACH]** Added ae templates for the following shaders:

	- Obq_CameraProjectionSpace
	- Obq_Color
	- Obq_Etching
	- Obq_Fresnel
	- Obq_MessageFlt
	- Obq_Opacity
	- Obq_RandomID
	- Obq_RayDepth

### 2014-09-11 Changes ###

- **[ACH]** Added the default shader settings to the Maya .mtd metadata file.
- **[ACH]** Added Obq_Simbiont ae template file.
- **[ACH]** Added OBQ_IESLightFilter ae template file.

### 2014-09-10 Changes ###

- **[ACH]** Added Maya files for:
	- Obq_Atmosphere
	- Obq_Bend4Stereo
	- Obq_ChangeRange
	- Obq_Environment
	- Obq_RandomColor
- **[ACH]** Updated the Obq_ToonSimple ae template

### 2014-09-08 Changes ###

- **[ACH]** Added custom Maya OBQ icons.
- **[ACH]** Renamed metadata file to match current shader DLL.

## Known Issues ##

### Obq_RandomColor ###

  With Strip Model Name and Strip Frame Number enabled and the new XtoA Software attribute set to MtoA I get the following error in Maya and MtoA Kick.exe:
  ```[Obq_RandomColor] : Couldn't find the frame number separator. Name is : pSphereShape22 and separator is .MtoA.```

### Obq_MeasuredMaterial ###

- Adding an Obq_MeasuredMaterial node to a Maya scene causes a crash. This might be caused by MtoA trying to render a preview swatch.

### Obq_ColorspaceConverterTemplate.py ###

- The ColorspaceIn and ColorspaceOut GUI elements haven't been implemented yet.

### Obq_StereoLens ###

The shader needs to be customized to work with Maya/MtoA's camera naming system.

## OBQ Lens Shaders ##

Also the current MtoA release's registerTranslatorUI function won't allow a 3rd party lens shader to be associated as both a "camera" and a "stereoRigCamera" object. This means that lens shaders won't be able to be added to the center camera view in a Maya stereo camera rig.

## Missing AE Template Files ##

Several of the Obq shader's lack ae template files. The following ae template files need to be created:

- Obq_RGBComEmit
- Obq_RGBComLightFilter
- Obq_Hair
- Obq_UVRemapLensDistortion