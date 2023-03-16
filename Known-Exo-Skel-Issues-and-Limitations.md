# General
* Smash has a 511 bone limit! Exceeding this limit will cause the game to crash. (A script is included at the bottom to make removing bones easier.)

* Please make sure to preview the exo skel animation in Blender first! Some issues such as floating chars, weapons not aligning, etc. can all be previewed in Blender before exporting to smash. Sometimes, the issues may be just a natural consequence of copying the rotations from the smash skeleton onto the custom skeleton.
* Blender won't always accurately preview what animations with helper bones will look like. [SSBH Editor](https://github.com/ScanMountGoat/ssbh_editor) has more accurate rendering of helper bones than Blender but is still a WIP.
* Also, please make sure you go through the general mesh issue trouble shooting (Removing Zero-Weights, mesh cleanup, normalizing weights, etc...).
* Also, please keep in mind that Helper bones only copy rotation from bones, as such using exo skeleton on bones that are supposed to translate (such as robins tome) will cause the exo bone to just rotate in place and not behave as one might have expected.

# Characters reported to not work with exo skel.
* Kirby

# Foot / Arm randomly spazzes out in certain animations
* To fix this, manually edit the .nuhlpb with ssbh_lib_json or SSBH Editor and change the 'unk_type' of the problematic bone from '1' to '2'.
* Current guess is that this changes the 'solver' being used 

# Bone Removal Script

***
```
'''
Adapted from https://blender.stackexchange.com/a/226914/132453
'''
import bpy

def transfer_weights(source, target, obj):
    source_group = obj.vertex_groups.get(source.name)
    if source_group is None:
        return
    source_i = source_group.index
    target_group = obj.vertex_groups.get(target.name)
    if target_group is None:
        target_group = obj.vertex_groups.new(name=target.name)
        
    for v in obj.data.vertices:
        for g in v.groups:
            if g.group == source_i:
                target_group.add((v.index,), g.weight, 'ADD')
    obj.vertex_groups.remove(source_group)
    

def remove_bone(source, target):
    for o in bpy.data.objects:
        transfer_weights(source, target, o)
    edit_bone = bpy.context.object.data.edit_bones.get(source.name)
    bpy.context.object.data.edit_bones.remove(edit_bone)


def find_parent_not_in_collection(bone, collection):
    if bone.parent in collection:
        return find_parent_not_in_collection(bone.parent, collection)
    else:
        return bone.parent

def main():
    selected_bones = [bone for bone in bpy.context.object.data.edit_bones if bone.select is True]
    for selected_bone in selected_bones:
        target = find_parent_not_in_collection(selected_bone, selected_bones)
        remove_bone(selected_bone, target)
        
main()
```
***

# Useless Bone Remover Script
```
'''
WARNING:
    Do not run on the Smash Skeleton!
    Certain Vanilla bones may be useless for animation but they are still used in smash!
    So, run this BEFORE you combine or merge the custom skeleton with the vanilla smash skeleton.
USAGE:
    1. Enter Edit Mode on the Armature
    2. Run Script
'''

import bpy

def main():
    arma = bpy.context.object
    mesh_children = [c for c in arma.children if c.type == 'MESH']
    
    
    used_group_names = set()
    
    for mesh in mesh_children:
        used_group_indices = set()
        for vertex in mesh.data.vertices:
            for group in vertex.groups:
                used_group_indices |= {group.group}
        for index in used_group_indices:
            used_group_names |= {mesh.vertex_groups[index].name}
    
    all_bone_names = {bone.name for bone in arma.data.bones}
    unweighted_bone_names = all_bone_names - used_group_names
    unweighted_bones = [bone for bone in arma.data.edit_bones if bone.name in unweighted_bone_names]
    
    useless_bones = set()
    for unweighted_bone in unweighted_bones:
        if all(child_bone.name in unweighted_bone_names for child_bone in unweighted_bone.children_recursive):
            useless_bones |= {unweighted_bone}
    
    for useless_bone in useless_bones:
        arma.data.edit_bones.remove(useless_bone)
    
if __name__ == '__main__':
    main()
```
