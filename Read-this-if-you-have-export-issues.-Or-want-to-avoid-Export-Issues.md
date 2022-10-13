## GENERAL
* All Transforms need to be applied to armatures

* Make sure you can correctly preview your materials + textures. (Convert the .NUTEXB to .PNG if you haven't already, more info in the readme)

* If you want to separate or delete parts of existing meshes, the 'clean' way to do so is by selecting by face, then separate or delete. (For deletion, select the faces, and press X, and in the delete menu select 'Faces'. Dont select 'Only Faces'.) 

* Also make sure you are in face selection mode to select faces! (see pic below)

* ![Face selection mode](https://imgur.com/uuxxe57.png) 

* Make sure you don't have degenerate / unclean / problematic meshes. (Zero vertex meshes, meshes with missing face, meshes with loose edges, etc)

* Merging vanilla smash meshes will cause issues.

* Merging the vertices of vanilla smash meshes will cause issues.

* Some vanilla meshes may import into blender with loose vertices! If you run into an error on export of the vanilla mesh, in edit mode go to Mesh -> Clean Up -> Delete Loose

* PIKACHU - Aside from the many potential crash reasons, if the meshes normals break randomly for no apparent reason, try to see if it's using a RENORMAL material, and switch to a version of the material without RENORMAL in the name.

* UV's Outside of Range 0-1 cause export issues - Until fixed, in the meantime bring the uvs in-bounds.

## UV Export (more than one UV coord per vertex)
Blender stores UV maps per edge loop rather than per vertex like Smash Ultimate. The exporter handles this automatically on export by splitting the appropriate edges on a temporary mesh and transferring normals from the original mesh. This preserves smooth shading on the split edges. 

**The steps below are no longer required as of 6/4/2022. Make sure you're using the latest version if you have issues. Even if you follow the steps below, the exporter may still need to split some edges on export because UVs can be duplicated for reasons other than UV seams.**
<details>
  <summary>Manually Splitting UV Seams</summary>

* Common causes of this issue include merging vertices, or ripping UV faces away from their UV islands.
* Let's use our good friend the default cube to demonstrate and fix the issue.
* First image shows the 'one mesh vertex to multiple UV vertices' issue.
* ![Default Cube with the 'One mesh vertex to many UV vertices' issue](https://i.imgur.com/TJ2Euef.png)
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
</details>

## Mod files crash game but can open in Blender/SSBH Editor/StudioSB without issue.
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
