# General
* Make sure to check the 'Issues' tab as well to see if your issue is listed there. The rest of this page is gonna be for stuff that a github 'Issue' isn't well suited to track.
* Uninstalling is annoying (the readme has more info)

# Known Limitations
## Models
* Helper bones are not accurately represented

## Materials
* Textures 2,3,7,13 are not previewed.  
* Texture 9 (Baked Lighting Maps) are approximated. In particular the Alpha channel does not occlude direct lighting
* The direct-lighting manipulation used in skin materials (CV 31, "fake SSS", "Fake cel-shading") cannot be represented in blender.

## Animations
### Broken Scale (Missing Shear)
* Blender fundamentally cannot represent "shear" with its bone transforms.
* So, some vanilla anims (like alot of Sonic's) will appear broken!
* But, any anim you create from scratch in blender will be fine in-game. Only import of certain animations is broken.

# List of known Broken Stages/Models/Anims
* (Please report any you find)

# .NUMATB Import Issue
* Sometimes materials edited externally result in this error on import.
![image](https://user-images.githubusercontent.com/77519735/157769218-7883fdcf-1781-47af-8a6a-144107cfb563.png)
* To fix, take this version 12.0 of ssbh_lib_json.exe, and edit the .numatb's `"max_anisotropy": 0` entries to `"max_anisotropy": 1`
* [ssbh_lib_json_version_12_0.zip](https://github.com/ssbucarlos/smash-ultimate-blender/files/8227680/ssbh_lib_json.zip)
* Usage instructions for ssbh_lib_json [here](https://github.com/ultimate-research/ssbh_lib/tree/master/ssbh_lib_json#ssbh_lib_json)
