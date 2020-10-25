# Editor Prefab - GameManagerPrefab

Located in the _ToolsforMods\Prefabs_ folder, the **GameManagerPrefab** is used to setup the possible player spawn points, customize the missions idle/hostile music, and adjust the enemy/civilian density. Note that, a scene **REQUIRES** this prefab…otherwise your player won’t spawn in the game.

1)	Start by dragging the prefab onto the desired starting location

     ![](https://user-images.githubusercontent.com/70772967/97100448-13d4f500-166a-11eb-8578-c08c640bead0.png)
 
2)	If you open up the prefab in the Hierarchy tab, you can fine-tune the 4 possible spawnpoints.

     ![](https://user-images.githubusercontent.com/70772967/97100449-16374f00-166a-11eb-9b1e-9f5c6c41c243.png)
 
3)	When you click on the GameManagerPrefab. You can find the Game Manager Definition script in the Inspector tab…which is where you can find additional customization options.

     ![](https://user-images.githubusercontent.com/70772967/97100451-1899a900-166a-11eb-9c7d-65e6c0e5eafd.png)
 
4)	**Custom Idle Music Loop** – The level music played when out of combat. If empty, your mission will play the Default audio loop from Mission 1.

     **Use Action Music** – This checkbox determines whether the game will play the “Action Music” when the player is in combat.

     **Custom Action Music Loop** – The level music played when in combat. If empty, your mission will play the Default Action audio loop from Mission 1.

     ![](https://user-images.githubusercontent.com/70772967/97100452-1b949980-166a-11eb-9a1f-cae69dbb6040.png)
 
> Add your desired music file into your Unity Asset folder. And from there, just drag them into the desired slots

5)	The **Enemy Count** and **Civ Count** Fields are pretty self-explanatory. Just fill in the desired number of enemies and civilians you want spawned in your mission. I wouldn’t recommend _exceeding over 25 total npcs_ per mission (for the sake of making your maps more accessible to everyone).
