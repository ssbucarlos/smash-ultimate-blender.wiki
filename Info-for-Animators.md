1.) Do not animate helper bones, imported animations do not contain helper bone data since helper bones are automatically animated based on parameters set in the model.nuhlpb.

2.) You can and should still rig to helper bones, they are there to help u

3.) Since vanilla animations do not contain helper bone data, programs that dont parse the .nuhlpb and set up the helper bones wont have the helper bones animated. So dont use studioSB to cross-reference the anim you create

4.) Swing bones (aka physics or dyna or jiggle bones) are similar, tho vanilla animations do sometimes contain swing bone data. More research is needed to determine how manually animated swing bones interact with the calculated animations

5.) For keyframing visibilty, sometimes the game controls visibility via scripts, so sometimes ur animations that contain visibility data wont actually work in game. If thats the case, look into making script changes to achieve the effect you desire.