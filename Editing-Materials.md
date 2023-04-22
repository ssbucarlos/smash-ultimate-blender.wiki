# The Panel
![image](https://user-images.githubusercontent.com/77519735/233785429-c0e9e3a3-03d8-449d-b1c2-90c9f3e3ffc4.png)

## The Parameters
* SMG's [material parameter page](https://github.com/ScanMountGoat/Smush-Material-Research/blob/master/Material%20Parameters.md) has more info on the bools,floats,vectors,textures,samplers,blend_states,rasterizer_states

## Linked Materials
* The eye materials are special and they have extra materials in the .numatb that get used despite no mesh being directly assigned them.
* These extra materials will get exported automatically, and the names of the extra materials will show up in this sub-panel
* ![image](https://user-images.githubusercontent.com/77519735/233785785-3efe18dd-02f2-491e-beaf-fb5643dfbf79.png)
* ![image](https://user-images.githubusercontent.com/77519735/233785818-10e0a3e4-bdf4-4bfe-b2ff-fec200149039.png)

# Special Operators
* The special operators can be found in this menu 
* ![image](https://user-images.githubusercontent.com/77519735/233787349-20d9cca4-6688-4a71-97a3-6b768b8b2f96.png)
## Change Render Pass
* TODO
## Create New Material From Shader Label
* The shader label determines which shader actually gets used in game.
* Simply adding/removing material parameters isn't enough to get the changes into the game, the shader code needs to actually use the parameters.
* If you know of an existing shader that has the parameters you want, you can use this operator to load that shaders parameters.
* Existing parameters will be preserved, un-needed one will be removed, and the missing ones will be added and assigned default values.

# Converting blender materials
* If a blender material has not been converted yet, you will find this button.
![image](https://user-images.githubusercontent.com/77519735/233786347-92d6a899-fb7a-490e-b12a-843a57f1f89b.png)
* For convenience, the meshes using that material will have their UVs renamed and their vertex colors renamed.
* Vertex colors will also be scaled automatically.
## Limitations
### Mesh Alpha / Transparency
* The original mesh transparency behavior will be ignored. An opaque material will be created.
* However, 2 layer texture blending will still be preserved.
* Smash handles mesh transparency very differently than Blender, and as such mesh transparency behavior is best edited in [ssbh_editor](https://github.com/ScanMountGoat/ssbh_editor), as ssbh_editor offers real-time preview of the transparency behavior.

### NOR / PRM Textures (PBR Textures)
* Conversion will apply the default NOR and PRM textures.
* This is because smash NOR and PRM are formatted in a very specific way, please read the [NOR](https://scanmountgoat.github.io/Smush-Material-Research/textures/nor/) and [PRM](https://scanmountgoat.github.io/Smush-Material-Research/textures/prm/) pages for more info on how to convert your existing Normal Maps and PBR maps into a smash NOR or PRM texture.
## Compatible Blender Material Types
* If using nodes, the nodes must be directly linked to the material output to get detected!
1. No Nodes
2. Emission Node: 0, 1, or 2 mixed textures ; w/ or w/o vertex colors multiplying texture input.
3. Principled Node: 0, 1, or 2 mixed textures ; w/ or w/0 vertex colors multiplying texture input
4. Principled Node w/ emission: 0, 1, or 2 mixed textures ; w/ or w/0 vertex colors multiplying texture input
5. Principled Node w/ subsurface: 0, 1, or 2 mixed textures ; w/ or w/0 vertex colors multiplying texture input

# Dealing with duplicate names ( name , name.001 , etc.)
* The `.###` will get trimmed automatically for materials and texture names on export.
* However, in cases where both `name` and `name.001` are on the same model, the names cannot be trimmed anymore, as that would create two materials both called just `name`.
* The exporter will warn you when this is the case.


