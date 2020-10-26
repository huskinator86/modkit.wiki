For users who would rather use their own door models instead of the Preset Fast and Low Doors. It takes a lot more steps and it requires you to know how to make your own door animations. Use the example scene as a reference for a working custom door. Below is a basic list of what you need to get your custom door up and running.

![](https://user-images.githubusercontent.com/70772967/97100482-4f6fbf00-166a-11eb-8302-9f2881badd60.png)
 
1)	Set the **Tag** for your door to: **door**
2)	Set the **Layer** for your door to: **sideCover**
3)	Attach an Animator component to your door object. The Door Controller needs to have 2 parameters in order for Fast and Low to pick up the animations.

     a.	**doorOpen** – Cap sensitive. This is the animation when the door opens normally

     b.	**fastOpen** – Cap sensitive. This is the animation when the door is shot open

4)	Attach the **_CustomDoorDefinition_** script (found under _ToolsforMods\Scripts_)

     a.	**DoorOpenAudio** – Sound played when the door is opened

     b.	**DoorCloseAudio** – Sound played when the door is closed

     c.	**DoorHP** – Set the health of the door before it gets shot open. Setting it to 9999 will make it practically unbreakable

     d.	**DoorknobGib** – The gibs that will activate when the door is shot open

     e.	**FulldoorGib** – The gibs that will activate when the door is breached

     f.	**VrdoorHandle** – Place an **empty Game Object** near the door handle and drag that object into this field. This will spawn a ”door handle” which can be operated by the VR player in-game

5)	Attach a **Box Collider (Trigger)**. This is a Box Collider that is placed at the base of the door. Required for Desktop players to open the door
6)	Attach another **Box Collider**. This is for the actual door so players can’t walk through the door

> If you want the DoorHandle to disappear when the door is shot open, add a Shapekey/Blendshape to the door model (when building the door in the 3d modeling tool).
