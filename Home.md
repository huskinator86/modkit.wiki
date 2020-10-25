Welcome to the Fast and Low Modkit Wiki

This SDK is used to create custom content for the Asymmetric VR game "Fast and Low". At the moment, this editor is only used to create/add user-made missions/levels.

This editor is Unity based…and requires Unity 2017.4.33f1 (which can be easily found on the Unity website). Using the Unity editor, users can import their own 3d-Assets, and use the tools to set-up things like enemy placements, enemy patrol paths, cover points and etc. Each of these tools will be covered in the documentation.

This repository is still a work in progress and should evolve over time depending of game updates and community involvement. Let's get started!!!

# Getting Started:
Getting the tool up and running only takes several steps:

1) Download Unity 2017.4.33.f1. This can be found on Unity’s main download page: https://unity3d.com/get-unity/download/archive
Asset packages can only be built for this version of Unity for this tool

2) Once installed, start a brand new project.

![](https://user-images.githubusercontent.com/70772967/97100425-dc664880-1669-11eb-94fc-9a70567cfd42.png)
> Start a new project for each new level 

3) Grab all the files from the Github repository.
4) Find your saved project folder in Windows Explorer. The location of this folder is determined when you first create your project.  

![](https://user-images.githubusercontent.com/70772967/97100430-f2740900-1669-11eb-9223-8a0d2db04258.png)

5) Copy and paste all the files/folders (pulled from the Github repository) into here. Replace everything.

![](https://user-images.githubusercontent.com/70772967/97100431-f4d66300-1669-11eb-80f4-187c47cd13e3.png)
> It should look like the above image.
  
6) Once the Unity Project recompiles all the new assets/scripts, you should be ready to start!

# General Overview:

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

11. Export the Mod into an Assetpackage.

12. Put the Mod in your FastandLow/Mods directory (which will be created upon starting up your game for the first time).
