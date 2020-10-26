Located in the _ToolsforMods\Prefabs_ folder, the **WayPoints Setup** prefab can be placed in your level to setup patrol paths for your enemy patrols. 

![](https://user-images.githubusercontent.com/70772967/97100457-23ecd480-166a-11eb-8c3c-51e023f9a27e.png)
 
Each level can have up to **4** patrol paths. These paths are created by the children objects in the **WayPoints Setup** prefab. Each of these children objects is assigned a tag (_waypoint_, _waypoint2_, _waypoint3_, _waypoint4_). An Enemy that is assigned a patrol path 1 will always walk towards different objects with the tag waypoint; an enemy assigned with a patrol path of 2 will always walk towards objects with the tag waypoint2 and etc.

In the example scene, each path only has 2 points. However you can just duplicate these points to extend the pathway and create patrol paths as long as you want…just make sure that the tag in the Inspector has waypoint,waypoint2, waypoint3, or waypoint4. 
 
![](https://user-images.githubusercontent.com/70772967/97100464-36670e00-166a-11eb-87c2-6e79a0c63f69.png)
> e.g. Waypoint Set 1

![](https://user-images.githubusercontent.com/70772967/97100469-3830d180-166a-11eb-9198-1695d47c37c1.png) 
> e.g. Waypoint Set 2

