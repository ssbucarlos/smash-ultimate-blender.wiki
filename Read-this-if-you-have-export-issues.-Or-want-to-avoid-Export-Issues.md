## GENERAL
* All Transforms need to be applied to armatures

* Make sure you can correctly preview your materials + textures. (Convert the .NUTEXB to .PNG if you haven't already, more info in the readme)

* If you want to separate or delete parts of existing meshes, the 'clean' way to do so is by selecting by face, then separate or delete. (For deletion, select the faces, and press X, and in the delete menu select 'Faces'. Dont select 'Only Faces'.) 

* Also make sure you are in face selection mode to select faces! (see pic below)

* ![Face selection mode](https://imgur.com/uuxxe57.png) 

* Make sure you don't have degenerate / unclean / problematic meshes. (Zero vertex meshes, meshes with missing face, meshes with loose edges, etc)

* Some vanilla meshes may import into blender with loose vertices! If you run into an error on export of the vanilla mesh, in edit mode go to Mesh -> Clean Up -> Delete Loose

* PIKACHU - Aside from the many potential crash reasons, if the meshes normals break randomly for no apparent reason, try to see if it's using a RENORMAL material, and switch to a version of the material without RENORMAL in the name.

## Mod files crash game but can open in Blender or SSBH Editor without issue.
#### List of Potential Reasons
1. Not all VIS meshes replaced. (Known issue for replacing richter's whip, needs all vis meshes replaced)
2. Pikachu - Not all meshes replaced, meshes incorrect order (unfixable currently, use SSBH Editor to fix), applied a 'RENORMAL' material to custom mesh. 
3. 0-weight vertex groups.
* Example mesh with 0-weights that crashed the game (thanks devory!)-
* __![](https://i.imgur.com/2lrGC9r.png)__
* First Clean Mesh Weights then Limit Total Weights
* Clean Weights -
* ![](https://i.imgur.com/sW2BbNT.png)
* ![](https://i.imgur.com/CiQsor4.png)
* Limit Totals -
* ![](https://i.imgur.com/ojuwocp.png)
4. The Vanilla model does not have a `.numshexb`, so don't export and include the `model.numshexb` with the model files.
* Examples includes
* Wolf Blaster
