Located in the _ToolsforMods\Prefabs_ folder, the **CoverPoints Setup** prefab can be placed in your level to setup cover points for your enemies. Place the Coverpoints behind things that you want your enemies to hide behind. 

![](https://user-images.githubusercontent.com/70772967/97100470-3a932b80-166a-11eb-89de-2d49d0e53d3d.png)
  
By default, the **Coverpoints Setup** prefab contains 5 coverpoints. However you can just duplicate the coverpoints if you need more. As long as a GameObject has the _Layer – Coverpoints_ and the _Coverpoint Definition_ script attached…it will serve as a coverpoint for Fast and Low.

![](https://user-images.githubusercontent.com/70772967/97100473-441c9380-166a-11eb-9a40-05ea42469fca.png)
 
In each Coverpoint object, there is a _CoverpointDefinition_ script. With the dropdown menu, you can choose what cover “stance” you want the enemy to use when it reaches this point for cover.

**CrouchCover** – The enemy will crouch down behind cover.

**RightCover** – The enemy will have their right shoulder against the wall.

**LeftCover** – The enemy will have their left shoulder against the wall.
