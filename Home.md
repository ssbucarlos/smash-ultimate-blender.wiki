Welcome to the Smash Ultimate Blender wiki! This page gives a brief overview of the main UI elements and features. For more in depth topics and troubleshooting guides, see the other pages.

## Model Importer
### Importing Models
Make sure the "Ultimate" tab is open in the viewport. Under the "Model Importer" section click "Browse for the model folder" and select the folder containing the model files like model.numshb, model.nusktb, and model.numdlb. The UI should now show the selected files. Click "Import Model" to load the files into the viewport.
### Imported Materials
1. Please convert the ultimate textures ( `.nutexb` ) to `.png` before importing. [ultimate_tex](https://github.com/ScanMountGoat/ultimate_tex)
2. The imported materials should be edited from the `Ultimate Material Data` panel, more info on the page: [Editing Materials](https://github.com/ssbucarlos/smash-ultimate-blender/wiki/Editing-Materials)

## Model Exporter
Click "Armature" and select an armature to export. The exporter will try and generate the model files from this armature and any meshes parented to it. Any objects not parented to the armature will be ignored.

For adding bones to an existing skeleton, click "Select Vanilla Nusktb" and select the original model.nusktb file. For example, a mod designed to go over Captain Falcon's c03 costume would select "model.nusktb" from the "fighter/captain/c03" folder as the reference nusktb. This preserves the order of the bones in the original skeleton to avoid animation issues in game. 

| Bone Linkage | Description |
| --- | --- |
| Order & Values | Preserve the order and transforms of bones in the vanilla .NUSKTB. Use this option if only new bones are added such as for EXO Skel mods or added swing bones. |
| Order Only | Preserves the order of bones in the vanilla .NUSKTB but uses the transforms from the armature. Use this option for skeletons with modified positions or scaling. |
| No Link | Recreates the .NUSKTB file using the data in the Blender armature. This is not recommended since the ordering of bones in the .NUSKTB matters for animations in game. |

If no changes were made to the armature in Blender, don't export the .NUSKTB or avoid including the exported .NUSKTB in the modded files. This avoids potential animation issues and reduces the likelihood of encountering desyncs online.

After selecting the armature and optionally choosing a reference nusktb file, export the files by clicking "Export Model Files to a Folder". This brings up a folder selector for where to export the files.

The exporter has a number of different options. These options can usually be left at their default values. If a file is failing to export, disabling it in the export settings can usually allow exporting the other files to succeed. It's recommended to disable exporting any files that don't need to be modified since Blender won't perfectly preserve all the data on export. For example, don't export the .NUSKTB if the skeleton is unchanged to avoid animation issues in game.

| File | Description | 
| --- | --- |
| .NUMDLB | Assigns materials to meshes. |
| .NUMSHB | The geometry and vertex weights. |
| .NUMSHEXB | Additional mesh data for bounding spheres and rendering flags. Leaving this checked may override important flags and cause rendering issues in game. This is mostly an issue for stage models |
| .NUSKTB | The model's skeleton. Uncheck this option for imports that don't need to edit any bones. This avoids animation issues in game |
| .NUMATB | The model's materials. |
| .NUHLPB | The helper bone constraints. This is required for the Exo Skel method. Uncheck this option for imports that don't need to edit any bones. |

### Exporting Errors
Smash Ultimate Blender validates all enabled file types before exporting. Warnings or errors appear as messages in the info log. Clicking on the error will open the log and display the most recent errors. Files that are disabled in the export settings won't be validated.

Warnings use a yellow hazard icon and indicate something wrong with the model will be automatically fixed on export like non triangulated faces or should be fixed in another application like improperly configured materials. The addon will still export a file even if it has warnings.

Errors use a red hazard icon and are serious problems with the model that prevent a file from being exported. These issues must be fixed within Blender before exporting can succeed. Examples include having more than 4 weights per vertex or a skeleton with too many bones. If a file generates errors on export but isn't needed, disable that file in the export settings.

### Exporting Custom Material
1. Fundamentally, materials are engine-dependent and as such blender materials cannot be exported "as-is".
2. The blender material can be converted before export, more info is available at: [Editing Materials](https://github.com/ssbucarlos/smash-ultimate-blender/wiki/Editing-Materials)
3. If the material is not converted before export, a default material will get assigned and the materials can be edited in [ssbh_editor](https://github.com/ScanMountGoat/ssbh_editor)

## Magic Exo Skel Maker
The exo skeleton technique combines a custom skeleton with an existing Smash skeleton using helper bones. For a mostly up to date tutorial, see https://gamebanana.com/tuts/14706

Select the armature from in game for the "Smash Armature" and the model import's armature for "Other Armature". Click "Rename Other Bones" to apply the prefix to each of the bone names for "Other Armature". Renaming the bones is important to avoid bone name collisions in the combined armature. Click "Make Bone Pairing List" to start matching up bones.

The bone pairing list shows the other bone on the left and the Smash bone on the right. Each bone with a Smash bone name selected in the pairing list will have a copy rotation constraint applied in the model.nuhlpb on export. Only pair as many bones as needed for the animations to look correct. Pairing too many bones will risk exceeding the limit of 511 bones for a skeleton in game.

Clicking "Auto Populate Bone List" will automatically pair all bones based on the prefix while preserving existing pairings. For example, "H_Exo_Hip" will be automatically paired with "Hip". This can save time when the Smash armature and other armature have the same bone names. Unneeded pairings should be removed to improve performance and avoid hitting the bone limit of 511.

Clicking "Update Bone Pairing List" will add entries for any new bones added to the other armature after building the bone list. The "Rebuild Bone List" option is similar but clears all the existing pairings.

After pairing, click "Make New Combined Skeleton" to create an armature containing the bones from both armatures and the constraints generated from the bone pairing list. For exporting, make sure to pair the meshes to the new combined armature and select the combined armature in the exporting section.

## Animation Importer
This tab allows for importing .NUANMB animations into Blender. Click an armature or camera in the scene and click "Import .NUANMB" to select a Smash Ultimate animation file and load it into the scene.

* NOTE: Imported Animations only work properly on models also imported with this plugin!
* In object mode, use the 'Ultimate' > 'Animation Importer' panel to import the `.nuanmb`
* The Visibility and Material data for the Animation will be stored in the Armature's data properties panel.
* ![image](https://user-images.githubusercontent.com/77519735/192162926-de97844e-6c28-4b41-9820-12f032f8fe8e.png)
* You can remove or refresh the visibility drivers on the meshes with this context menu
* ![image](https://user-images.githubusercontent.com/77519735/192162978-33393058-ff72-4e9b-ae9a-93be90a8afa8.png)
* After you are finished with your edits you can export to a `.nuanmb` via the 'Animation Exporter' panel. 

## Animation Exporter
Similar to importing, select an armature or camera with animation data and click "Export .NUANMB" to convert the animation to Smash Ultimate's animation format and save as a .NUANMB file.

## Material Reimporter
If unable to export a model due to the materials being incompatible with a new version of smush_blender, you can use this panel to re-import materials onto the model from the original .numatb. You would lose any changes u made to the materials however, but at least u will now be able to work with the materials again and export as usual.

## Attribute Renamer
Select one or more meshes in the scene and click "Rename Mesh Attributes". This renames the first UV map to "map1" and the first vertex color attribute to "colorSet1". This resolves most errors about incorrect attribute names that prevent exporting models from Blender.

## Misc

