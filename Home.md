Welcome to the Smash Ultimate Blender wiki! This page gives a brief overview of the main UI elements and features. For more in depth topics and troubleshooting guides, see the other pages.

## Model Importer
### Importing Models
Make sure the "Ultimate" tab is open in the viewport. Under the "Model Importer" section click "Browse for the model folder" and select the folder containing the model files like model.numshb, model.nusktb, and model.numdlb. The UI should now show the selected files. Click "Import Model" to load the files into the viewport.

## Model Exporter
Click "Armature" and select an armature to export. The exporter will try and generate the model files from this armature and any meshes parented to it. Any objects not parented to the armature will be ignored.

It's recommended to click "Select Vanilla Nusktb" and select the in game model.nusktb file being replaced. This ensures the bone order matches up with the existing model and doesn't cause any animation issues. For example, a mod designed to go over Captain Falcon's c03 costume would select "fighter/captain/model/body/c03/model.nusktb" as the reference nusktb. 

After selecting the armature and optionally choosing a reference nusktb file, export the files by clicking "Export Model Files to a Folder". This brings up a folder selector for where to export the files.

The exporter has a number of different options. This can usually just be left at their defaults. If a file is failing to export, disabling it in the export settings can usually allow exporting the other files to succeed. It's recommended to disable exporting any files that don't need to be modified since Blender won't perfectly preserve all the data on export. For example, don't export the .NUSKTB if only the geometry is changed.

| File | Description | 
| --- | --- |
| .NUMDLB | Assigns materials to meshes. |
| .NUMSHB | The geometry and vertex weights. |
| .NUMSHEXB | Additional mesh data for bounding spheres and rendering flags. Leaving this checked may override important flags and cause rendering issues in game. This is mostly an issue for stage models |
| .NUSKTB | The model's skeleton. Uncheck this option for imports that don't need to edit any bones. This avoids animation issues in game |
| .NUMATB | The model's materials. |
| .NUHLPB | The helper bone constraints. This is required for the Exo Skel method. Uncheck this option for imports that don't need to edit any bones. |

## Material Reimporter

## Magic Exo Skel Maker
The exo skeleton technique combines a custom skeleton with an existing Smash skeleton using helper bones. For a mostly up to date tutorial, see https://gamebanana.com/tuts/14706
