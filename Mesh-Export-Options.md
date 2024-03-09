# Bone Linkage
![image](https://user-images.githubusercontent.com/77519735/233798615-1aedb59b-c891-41d6-828b-0b06df3104b8.png)
## Why it matters
* In order for the model to properly animate in-game, bones need to appear in a certain order inside the `.nusktb`. The easiest way to get the correct bone order is to just copy the bone order from the vanilla `.nusktb` for the character and slot you are trying to replace.
## The options
### Order & Values
* This is the go-to for most cases, as most cases intend to re-use all bones in the skeleton as-is to ensure wifi safety.
### Order Only
* If you modified the positions of vanilla bones like moving a vanilla swing bone, selecting this option will ensure the skeleton still deforms in game. The values of the bones from the reference skel won't be copied over. This means your edits to vanilla bones will be preserved, but it also means extremely minor inaccuracies to vanilla bones can occur.
### No Link
* You probably never want to do this unless you know what you're doing and understand how to edit the bone order and the `update.prc` manually.

# Mesh Weights
![image](https://user-images.githubusercontent.com/77519735/233798925-87f3f3c0-159d-4417-9c44-da28d6b9b2a0.png)
## Why it matters
* Instead of having all thirty thousand vertices of a `Hat` mesh tell the game "I am controlled by the `Head` bone `100%`", the `Hat` mesh can just tell the game "I am controlled by the `Head` bone".
* This optimization only works if all vertices of the mesh belong to the same bone.
* This cuts file sizes down significantly.
* This improves framerate, as it's cheaper to deform the whole mesh at once rather than going vertex-by-vertex calculating its deform on each vertex.
* Vanilla smash uses this very frequently on fighters for weapon meshes or for expression meshes.
## Possible downsides
* May create slight shading issues. If you notice seams on your expression meshes, don't enable this.

## The options
### Optimize mesh weights by parenting to a bone where possible.
* Whenever a mesh can be optimized, it will be optimized. 
### Don't optimize mesh weights
* Leaves the weights alone, so this option doesn't do anything.