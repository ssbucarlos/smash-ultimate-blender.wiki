## GENERAL
* All Transforms need to be applied to meshes + armature

* Make sure you can correctly preview your materials + textures. (Convert the .NUTEXB to .PNG if you haven't already, more info in the readme)

* All meshes must be triangulated. PRO TIP: If you want to modify an existing mesh, if you added any new vertices/edges/faces, make sure you triangulate before you split the mesh!

* If you want to separate or delete parts of existing meshes, the 'clean' way to do so is by selecting by face, then separate or delete. (For deletion, select the faces, and press X, and in the delete menu select 'Faces'. Dont select 'Only Faces'.) 

*  Also make sure you are in face selection mode to select faces! (see pic below)

* ![Face selection mode](https://imgur.com/uuxxe57.png) 

* Make sure you dont have degenerate / unclean / problematic meshes. (Zero vertex meshes, meshes with missing face, meshes with loose edges, etc)

* Merging vanilla smash meshes will cause issues.

* Merging the vertices of vanilla smash meshes will cause issues.

* Some vanilla meshes may import into blender with loose vertices! If you run into an error on export of the vanilla mesh, in edit mode go to Mesh -> Clean Up -> Delete Loose

* PIKACHU - Aside from the many potential crash reasons, if the meshes normals break randomly for no apparent reason, try to see if its using a RENORMAL material, and switch to the version of the material with RENORMAL in the name.

## UV Export (more than one UV coord per vertex)
Smash Ultimate and Blender use different methods to store the vertex data. If exporting displays an error that says that the UV map for a mesh has more than one UV coord per vertex, the mesh will need to be split at the appropriate edges to ensure each vertex has only one UV coord. The exporter can apply this step automatically to a temporary mesh in most cases. If you still encounter issues, you will need to split additional edges following the steps below.

* So currently, if one mesh vertex corresponds to multiple UV vertices, the UVs will be broken on export, since only one UV vertex will be exported per mesh vertex!
* Also make sure that the mesh is triangulated! 
* Common causes of this issue include merging vertices, or ripping UV faces away from their UV islands.
* Lets use our good friend the default cube to demonstrate and fix the issue.
* First image shows the 'one mesh vertex to multiple UV vertices' issue, along with the 'not triangulated issue'. The second image shows the export results.
* ![Default Cube with the 'One mesh vertex to many UV vertices' issue](https://i.imgur.com/TJ2Euef.png)
* ![Exported & Reimported](https://i.imgur.com/XFx4B0x.png)
* First, Triangulate the mesh. Make sure all faces are selected before you triangulate.
* ![](https://i.imgur.com/Or8GB44.png)
* Then, mark seams from islands. Make sure all the UV vertices are selected before you do this.
* ![](https://i.imgur.com/GTugaFc.png)
* Then, select all the seam edges on the mesh. You should see some red edges on the mesh now, these are the marked 'Seams'. To easily select them all, first select one 'Seam' edge, and then 'Select Similar -> Seam'
* ![](https://i.imgur.com/TTCi784.png)
* Then, go to 'Mesh -> Split -> Faces by Edges'.
* ![](https://i.imgur.com/azXs4a2.png)
* If done properly the vertex count will increase. It should now match the number of UV vertices. In this picture, the vertex that before corresponded to 3 UV vertices now only corresponds to 1.
![](https://i.imgur.com/c6tmRcX.png) 
* The final re-imported cube with UVs preserved
![](https://i.imgur.com/FwNDrWd.png)

## Mod files crash game but can open in Blender/Crossmod/StudioSB without issue.
#### List of Potential Reasons
1. Not all VIS meshes replaced. (Known issue for replacing richter's whip, needs all vis meshes replaced)
2. Pikachu - Not all meshes replaced, meshes incorrect order (unfixable currently, use studioSB to fix), applied a 'RENORMAL' material to custom mesh. 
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
