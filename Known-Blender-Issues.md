# General
* Make sure to check the 'Issues' tab as well to see if ur issue is listed there. The rest of this page is gonna be for stuff that a github 'Issue' isn't well suited to track.

* Uninstalling is annoying (the readme has more info)

* Transforms need to be applied before exporting

* Need to Triangulate mesh before exporting

* Some vanilla meshes import correctly. Try doing a mesh cleanup in blender if unable to import->export a vanilla mesh.

# Known Limitations
* Textures 2,3,7,13 are not previewed.  
* Texture 9 (Baked Lighting Maps) are approximated. In particular the Alpha channel does not occlude direct lighting

# List of known Broken Stages/Models/Anims

# .NUMATB Import Issue
* Sometimes materials edited externally result in this error on import.
![image](https://user-images.githubusercontent.com/77519735/157769218-7883fdcf-1781-47af-8a6a-144107cfb563.png)
* To fix, take this version 12.0 of ssbh_lib_json.exe and edit the `"max_anisotropy": 0` entries to `"max_anisotropy": 1`
[ssbh_lib_json.zip](https://github.com/ssbucarlos/smash-ultimate-blender/files/8227680/ssbh_lib_json.zip)

