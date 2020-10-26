## Navigation Mesh

The **Default** Navigation settings work just fine for Fast and Low. Just open up the **Navigation Tab** in Unity and click **Bake**. 

![](https://user-images.githubusercontent.com/70772967/97100483-51d21900-166a-11eb-8e93-eab7914635c7.png)
 
Your level in the Scene view should look like this. 

_Blue means it’s walkable by enemies and civilians._

## Occlusion Setup
It is extremely important to have a basic **occlusion map** setup for a VR game, as every saved polygon helps with the framerate. Usually the **default** parameters will work just fine. However, if you have a lot of small holes or tiny windows, it might be in your best interest to tweak these values a bit.
 
![](https://user-images.githubusercontent.com/70772967/97100485-53034600-166a-11eb-94bc-719eb3f43ff7.png)

You can test your occlusion out by putting in a Camera object in your scene view, and just moving it around manually. 
