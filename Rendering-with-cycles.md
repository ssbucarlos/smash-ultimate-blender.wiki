**These steps are no longer required as of 3/15/2022**

* Due to the way this plugin sets up shaders to accurately preview as many material parameters as possible, it has to use the 'Shader To RGB' node which makes it incompatible for cycles rendering. The following steps need to be taken to render with cycles.

1. Press 'Tab' on the Shader Node Group in the Shader Editor to enter the node group.
![](https://i.imgur.com/vV7kfGU.png)

2. Re-route the 'Shader To RGB' node. (I have the free Node Wrangler add-on enabled, so re-routing is as ez as shift + left-clicking on the principled node.)
![](https://i.imgur.com/w7vx2dy.png)

3. Delete this missing colorSet5 vertex color field (need to do this or else fighter eyes wont work correctly)
![](https://i.imgur.com/NJ3H6Ib.png)

4. The mesh should now render, repeat this for other materials.
![](https://i.imgur.com/rSADrW1.png)

5. Should now be able to use cycles
