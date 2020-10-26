Creating a new level for Fast and Low generally follows the following steps:

1. Start a Blank Project on Unity
2. Import the files/folders from Github into your project (see getting started)
3. Start a new scene within your project
4. Import level assets created by a 3rd party modeling tool (like blender) or import a level from the Unity Asset store
5. Add/modify the following tools to your imported model (Please use the PrototypeScene included with the tools as a reference). There will be sections to provide more detail for each of the prefabs/tools.

   a. **GameManagerPrefab** – Required object on the scene. Sets up the possible player spawn points, allows users to change the level’s music,     adjust enemy/civilian count

   b. **PresetCivilianSpawnPointTemplate** – Place these in locations where you want civilians to spawn. When the level is run in Fast and Low, it will randomly choose between these locations to spawn civilians.

   c. **PresetEnemySpawnPointTemplate** - Place these in locations where you want enemies to spawn. When the level is run in Fast and Low, it will randomly choose between these locations to spawn civilians.

   d. **WayPoints Setup** – You can setup to 4 different patrol paths in your level. 

   e. **Coverpoints Setup** – You can setup possible places for enemies to run to for cover, and determine what “cover-stance” they use.

   f. **PresetDoorTemplate** – Provides users with a template door to place over door openings. Once the mission loads in Fast and Low, a door (with the specified details) will be spawned.

   g. **LevelDescriptionPrefab** - Users only need to modify the values of this prefab. This changes the Mission Summary and the Mission Snapshot in the Debriefing screen.

   h. **Custom Door Models/Custom Destroyable objects** – There are scripts available for users who want to use their own door models, or want to add destructible objects (like windows)

6. Add **Colliders** and the relevant **Layers** to Game Objects (such as walls, furniture, ground). There will be a section covering this topic.

7. Bake the **Navigation** using Unity 

8. Bake the **Occlusion** using Unity

9. Setting up the **Lighting** for your map

10. Delete the “PrototypeScene” scene from your project to avoid conflicts

11. Export the Mod into an Assetpackage. [Goto: Exporting your Mod](https://github.com/huskinator86/modkit/wiki/Exporting-your-Mod)

12. Put the Mod in your FastandLow/Mods directory (which will be created upon starting up your game for the first time).
