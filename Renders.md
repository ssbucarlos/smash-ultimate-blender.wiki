## Converting Textures
Blender isn't able to read .nutexb files from Smash Ultimate. Drag the .nutexb files from the model folder onto the [Ultimate Tex](https://github.com/ScanMountGoat/ultimate_tex/releases) window, check "Save in Same Folder", select the PNG export option, and click export. A message will appear in the bottom when the export is complete.

## Importing the model into Blender 
Now that the textures are in a format that Blender can read, import the model into Blender using the Model Importer tab of the Smash Ultimate Blender addon. If this is a custom model, you likely already have a Blender scene set up that you can use. The model can also be exported and imported into a new Blender scene to avoid accidentally changing the original Blender file. Clicking the viewport shading icon should show the model with textures applied. If the textures are still pink, make sure the textures were exported to the same folder as the model in the .png format in the first step.

## Posing the Model
After importing the model and textures, it's time to start posing the model for the final render.

## Lighting and Rendering
Renders can be done using either Cycles or Eevee in Blender. Cycles using path tracing to realistically calculate light rays bouncing around the scene. This approach to lighting is physically based and intuitive to use but requires a fairly powerful computer to render in a reasonable amount of time. Eevee uses the GPU to quickly render the scene. Eevee uses lighting and rendering techniques from modern videogames and can produce results similar to Cycles in a fraction of the render time. The techniques in Eevee give a lot of control over the final look of the render but may require more tweaking than Cycles if you want a realistic look.

### Cycles

### Eevee