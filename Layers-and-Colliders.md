## Layers

All game objects in your imported level should be labeled with **1 of the 4** Layers. Each of the 4 layers have distinct properties and have different interactions with the players, the NPCs, and the bullet physics

1)	**Environment** – The basic layer (**good for ground and walls**). Players/Bullets/Enemies **cannot** pass through Environment Layers. Enemies **cannot** see through Environment Layers

2)	**halfCollider** – The layer for coverpoints (**like furniture/boxes**). Players/Enemies/Bullets **cannot** pass through halfCollider layers. However Enemies **can** see through halfCollider layers.

3)	**sideCover** - The layer for Walls **around doors or openings**. Players/Enemies/Bullets **cannot** pass through sideCover layers. Enemies **CAN** only see through "sideCover" layers when they are in combat. These are used so that enemies will keep firing at a player, even if the player is hiding behind a “sideCover” wall.

4)	**playerRestriction** – Creates an _invisible boundary_ for a player (**to prevent players from phasing through tables or falling off ledges**). Enemies **CAN** see through “playerRestriction” colliders, and bullets **CAN** pass through “playerRestriction” colliders.
Please check out the provided Example Scene to see how layers are used on each Game Object

## Colliders

There are 2 ways to add colliders to your levels. Through **Mesh Colliders** and **Box Colliders**…

Although Mesh Colliders are easier to tack on, they are **much less performant** than Box Colliders. Box Colliders on the other hand, gives the user the **flexibility** to add different layers to different parts of a wall. With the below example:

![](https://user-images.githubusercontent.com/70772967/97100486-5565a000-166a-11eb-9b28-ad85cd10891e.png)

The Wall with the door is built with a bunch of Box Colliders. By doing this, I have the option of making the wall on the **left side** of the door a Collider with the "sideCover" layer. (Having a sideCover layer on the wall makes gunfights feel more exciting and dynamic).

![](https://user-images.githubusercontent.com/70772967/97100489-57c7fa00-166a-11eb-8e19-11dafd586262.png)
 
_For staircases, please use a diagonal Box Collider. This can be achieved by a box collider on a Child Object of the staircase, and rotating it._
