# Intro
* Before beginning, please read the following pages to learn about what each color set does and how they are scaled.
* [https://scanmountgoat.github.io/Smush-Material-Research/colorsets](https://scanmountgoat.github.io/Smush-Material-Research/colorsets)
* [https://github.com/ScanMountGoat/Smush-Material-Research/blob/master/Vertex%20Attributes.md#color-set-attributes](https://github.com/ScanMountGoat/Smush-Material-Research/blob/master/Vertex%20Attributes.md#color-set-attributes)

# Scaling
* Smash_ultimate_blender does not scale the values on import or export, instead the values are scaled at render-time in the material.

# Setting / Painting
In blender, normally when you paint a vertex color, the actual color value that gets applied is color-corrected.
This is typically useful when painting normal vertex color layers, but smash uses scaling so this may not be desirable
So, if u painted with a value of (0.5, 0.5, 0.5), the resulting export will not have these values as you might expect.
For manually setting exact values, please use the "Set Vertex Colors (Linear)" operator found in the paint menu
![image](https://github.com/ssbucarlos/smash-ultimate-blender/assets/77519735/cff17e53-70b6-4274-833b-b55978d577b0)
