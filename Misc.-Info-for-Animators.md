*  Do not animate helper bones. Imported animations do not contain helper bone data since helper bones are automatically animated based on parameters set in the model.nuhlpb.

* You can and should still skin to the existing helper bones, using vanilla smash meshes as reference

* Since vanilla animations do not contain helper bone data, programs that don't parse the .nuhlpb and set up the helper bones wont have the helper bones animated. Use SSBH Editor or this Blender addon instead of StudioSB (or other programs that do not implement helper bones) to cross-reference the anim you create.

* Swing bones (aka physics or dyna or jiggle bones) are similar, tho vanilla animations do sometimes contain swing bone data. swingblend.prc is used to control when an animation should use the 'baked' swing bone positions rather than the dynamically calculated positions. This is used for an intentional, cinematic look such as sephiroth swinging his hair in the victory animation or for characters with skirts where relying on physics to avoid clipping during animations is not feasible.

* For keyframing visibility, sometimes the game controls visibility via scripts, so sometimes your animations that contain visibility data wont actually work in game. If that is the case, look into making script changes instead.