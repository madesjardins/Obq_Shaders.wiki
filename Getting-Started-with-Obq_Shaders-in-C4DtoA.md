Here is a step by step guide to help artists install and use the Obq_Shaders with Cinema4D and C4DtoA. 

**Note:** The C4DtoA port of the shaders are still a work in progress so some rendering features might not fully match what is accessible in SItoA or MtoA.

## Obq_Shader Installation ##

**Step 1.** Get the latest files by downloading a zipped copy of the Obq_Shaders from GitHub:

[https://github.com/madesjardins/Obq_Shaders/releases](https://github.com/madesjardins/Obq_Shaders/releases)

***

**Step 2.**  Install the shader resources:

**On Windows:**

Copy the "`Obq_Shaders\cinema4d\metadata\Obq_Shaders__Core__<Arnold Version>.mtd` file into:

    C:\Program Files\MAXON\CINEMA 4D <Cinema4D Version>\plugins\C4DtoA\shaders\

Copy the shader .dll file from `Obq_Shaders\bin\<Arnold Version>\Obq_Shaders__Core__<Arnold Version>.dll` to:

    C:\Program Files\MAXON\CINEMA 4D <Cinema4D Version>\plugins\C4DtoA\shaders\

Copy the all of files that are inside the `Obq_Shaders\cinema4d\res\description\` folder into:

    C:\Program Files\MAXON\CINEMA 4D <Cinema4D Version>\plugins\C4DtoA\res\description\

Copy all of the file that are inside the `Obq_Shaders\cinema4d\res\strings_us\description` folder into:

    C:\Program Files\MAXON\CINEMA 4D <Cinema4D Version>\plugins\C4DtoA\res\strings_us\description

**On macOS:**

Copy the "`Obq_Shaders/cinema4d/metadata/Obq_Shaders__Core__<Arnold Version>.mtd` file into:

    /Applications/MAXON/CINEMA 4D <Cinema4D Version>/plugins/C4DtoA/shaders/

Copy the shader .dylib file from `Obq_Shaders/bin/<Arnold Version>/Obq_Shaders__Core__<Arnold Version>.dylib` to:

    /Applications/MAXON/CINEMA 4D <Cinema4D Version>/plugins/C4DtoA/shaders/

Copy the all of files that are inside the `Obq_Shaders/cinema4d/res/description/` folder into:

    /Applications/MAXON/CINEMA 4D <Cinema4D Version>/plugins/C4DtoA/res/description/

Copy all of the file that are inside the `Obq_Shaders/cinema4d/res/strings_us/description` folder into:

    /Applications/MAXON/CINEMA 4D <Cinema4D Version>/plugins/C4DtoA/res/strings_us/description


***

**Step 3.**  Add the Arnold bin folder to your system environment `$PATH` (macOS) or `%PATH%` (Windows) variable:

**On Windows:**

    %PATH%=C:\Program Files\MAXON\CINEMA 4D <Cinema4D Version>\plugins\C4DtoA\arnold\bin

**On macOS:**

    $PATH=/Applications/MAXON/CINEMA 4D <Cinema4D Version>/plugins/C4DtoA/arnold/bin

Having Arnold's kick program in your PATH variable will allow you to render Arnold `.ass` scene exports from Cinema4D using the `kick.exe` program from the terminal. This set up also makes it easier to use the C4DtoA provided Arnold standalone program from inside a render farm controller program.

***

**Step 4.**  Add the C4DtoA shaders folder to an `ARNOLD_PLUGIN_PATH` environment variable so the shader libraries can be located correctly:

**On Windows:**

    %ARNOLD_PLUGIN_PATH%=C:\Program Files\MAXON\CINEMA 4D <Cinema4D Version>\plugins\C4DtoA\shaders

**On macOS:**

    $ARNOLD_PLUGIN_PATH=/Applications/MAXON/CINEMA 4D <Cinema4D Version>/plugins/C4DtoA/shaders
    
***

**Step 5.**  Check that Arnold is licensed and active by opening a command prompt window and typing `kick -licensecheck`. This will let you see if Arnold Standalone,which comes with C4DtoA is set up and installed correctly.

***

**Step 6.**  Restart Cinema4D.

## C4DtoA Arnold Shader Network Editor ##

Arnold surface materials are accessible in Cinema4D using the "Arnold Shader Network Editor" window. 

In the text field at the top left of the window (under the shader ball image) type in "OBQ" to see a list of all of the OBQ shaders.

![Arnold Shader Network Editor](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/cinema4d/docs/images/arnold-shader-network-editor.png)

## C4DtoA Arnold Lens Shaders ##

To use a C4DtoA lens shader you need to add a camera to the scene.

![Add a Camera](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/cinema4d/docs/images/add-a-camera.png)

The Cinema4D tag system is used to add Arnold lens shaders to a camera. You need to right click on the camera in the Cinema4D object view, and then add a **C4DtoA Tag > Arnold Parameters** entry from the popup contextual menu. 

![Add Tags](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/cinema4d/docs/images/add-arnold-c4dtoa-tags.png)

In the Arnold Tag section, select the "Camera" tab, and enable the "Custom Type" checkbox. The Camera options menu lets you choose the active lens shader that will be applied to the camera when a new Arnold C4DtoA rendering is done. Next we need to select one of the custom lens shaders from the list.

This is the current `Obq_AngularCamera` Shader UI in C4DtoA:

![Obq_AngularCamera](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/cinema4d/docs/images/Obq_AngularCamera.png)

This is the current `Obq_Lens_Distortion` Shader UI in C4DtoA:

![Obq_Lens_Distortion.png](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/cinema4d/docs/images/Obq_Lens_Distortion.png)

This is the current `Obq_StereoLens` Shader UI in C4DtoA:

![Obq_StereoLens.png](https://raw.githubusercontent.com/madesjardins/Obq_Shaders/master/cinema4d/docs/images/Obq_StereoLens.png)


