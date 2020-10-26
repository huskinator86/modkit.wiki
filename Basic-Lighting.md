Lighting is probably the most difficult aspect of level making. Especially since Fast and Low is built for VR in mind, there are more constraints on the type of lighting that can be used (without tanking the framerates).

1)	Double check your Lighting tab to ensure that **Realtime Global Illlumination is turned off**. 

     ![](https://user-images.githubusercontent.com/70772967/97100491-5a2a5400-166a-11eb-8495-92d3f2c6be1b.png) 

2)	Try to limit your Realtime lights to just **1 source**
3)	Use **Baked Lighting** and **Light Probes**! Check out the Prototype scene for an idea on how this works!
4)	For purely indoor levels, try using a **Mixed Light** with the following _culling mask_

     ![](https://user-images.githubusercontent.com/70772967/97100492-5bf41780-166a-11eb-9070-47ae501a1620.png)
 
