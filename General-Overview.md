Creating a new level for Fast and Low generally follows the following steps:

1. Start a **Blank Project** on Unity
2. Import the files/folders from Github into your project (see getting started)
3. Start a **New scene** within your project
4. Import level assets created by a 3rd party modeling tool (like blender) or import a level from the Unity Asset store. [Importing your Custom Level Asset](https://github.com/huskinator86/modkit/wiki/Importing-a-Level-Asset-into-the-Editor)
5. Add/modify the following tools to your imported model (Please use the PrototypeScene included with the tools as a reference). There will be sections to provide more detail for each of the prefabs/tools.

   a. **GameManagerPrefab** – Required object on the scene. Sets up the possible player spawn points, allows users to change the level’s music,     adjust enemy/civilian count. [Setting up the GameManager](https://github.com/huskinator86/modkit/wiki/Editor-Prefab:-GameManagerPrefab)

   b. **PresetCivilianSpawnPointTemplate** – Place these in locations where you want civilians to spawn. When the level is run in Fast and Low, it will randomly choose between these locations to spawn civilians. [Adding Civilian Spawns](https://github.com/huskinator86/modkit/wiki/Editor-Prefab:-NPC-Prefabs)

   c. **PresetEnemySpawnPointTemplate** - Place these in locations where you want enemies to spawn. When the level is run in Fast and Low, it will randomly choose between these locations to spawn civilians. [Adding Enemy Spawns](https://github.com/huskinator86/modkit/wiki/Editor-Prefab:-NPC-Prefabs)

   d. **WayPoints Setup** – You can setup to 4 different patrol paths in your level. [Adding Waypoints/Patrolpaths](https://github.com/huskinator86/modkit/wiki/Editor-Prefab:-Waypoints-Setup)

   e. **Coverpoints Setup** – You can setup possible places for enemies to run to for cover, and determine what “cover-stance” they use. [Adding Coverpoints](https://github.com/huskinator86/modkit/wiki/Editor-Prefab:-Coverpoint-Setup)

   f. **PresetDoorTemplate** – Provides users with a template door to place over door openings. Once the mission loads in Fast and Low, a door (with the specified details) will be spawned. [Adding Preset Doors](https://github.com/huskinator86/modkit/wiki/Editor-Prefab:-PresetDoorTemplate)

   g. **LevelDescriptionPrefab** - Users only need to modify the values of this prefab. This changes the Mission Summary and the Mission Snapshot in the Debriefing screen. [Modifying your LevelDescription Prefab](https://github.com/huskinator86/modkit/wiki/Editor-Prefab:-LevelDescriptionPrefab)

   h. **Custom Destroyable objects** – There are scripts available for users who want to add destructible objects (like windows) to their levels. [Adding Destroyable Elements](https://github.com/huskinator86/modkit/wiki/Adding-Destroyable-Objects)

   i. **Custom Door Models** – There are scripts available for users who want to use their own door models for their levels. [Adding CustomModel Doors](https://github.com/huskinator86/modkit/wiki/Adding-Custom-Doors-**Advanced**)

6. Add **Colliders** and the relevant **Layers** to Game Objects (such as walls, furniture, ground). [Layers and Colliders](https://github.com/huskinator86/modkit/wiki/Layers-and-Colliders)

7. Bake the **Navigation** and **Occlusion** using Unity. [Navigation and Occlusion](https://github.com/huskinator86/modkit/wiki/Adding-Navigation-Mesh-and-Occlusion)

8. Setting up the **Lighting** for your map. [Basic Lighting Tips](https://github.com/huskinator86/modkit/wiki/Basic-Lighting)

9. **Delete the “PrototypeScene” scene** from your project to avoid conflicts

10. **Export the Mod** into an Assetpackage. [Exporting your Mod](https://github.com/huskinator86/modkit/wiki/Exporting-your-Mod)

11. Put the Mod in your **FastandLow/Mods** directory (which will be created upon starting up your game for the first time).
