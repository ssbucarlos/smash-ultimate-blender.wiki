# General
* Smash has a 512 bone limit! Exceeding this limit will cause the game to crash

* Please make sure to preview the exo skel animation in blender first! Some issues such as floating chars, weapons not aligning, etc. can all be previewed in blender before exporting to smash. Sometimes, the issues may be just a natural consequence of copying the rotations from the smash skeleton onto the custom skeleton.
* Also, please make sure you go through the general mesh issue trouble shooting (Removing Zero-Weights, mesh cleanup, normalizing weights, etc...).
* Also, please keep in mind that Helper bones only copy rotation from bones, as such using exo skeleton on bones that are supposed to translate (such as robins tome) will cause the exo bone to just rotate in place and not behave as one might have expected.

# Characters reported to not work with exo skel.
* Kirby

# Foot / Arm randomly spazzes out in certain animations
* To fix this, need to manually edit the .nuhlpb with ssbh_lib_json and change the 'unk_type' of the problematic bone from '1' to '2'.
* * Current guess is that this changes the 'solver' being used 