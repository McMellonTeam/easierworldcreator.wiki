## Base
To assign a `BlockState` to each coordinates, we need 3 things:
* a list of `BlockLayers`;
* a `LayerType`;
* a `PlaceType`;

We're going to focus on `LayersPlace` for this page. The 2 others can be found on the wiki.

The `layerPlace` enums allow you to choose wich BlockState inside of a `BlockLayer` will be placed.

To change a `LayersPlace`, you can use the following method:
```java
shape.setLayersPlace(Shape.LayersPlace./*the type you want*/);
```

## RANDOM
as the name mention, a random `BlockState` will be choosen between every `BlockStates` in the list. 
Using this code will place 50% stone and 50% cobblestone.
```java
sphere.setLayerPlace(Shape.LayerPlace.RANDOM);
BlockLayer layer1 = new BlockLayer(List.of(Blocks.STONE.getDefaultState(), Blocks.COBBLESTONE.getDefaultState()),1);
sphere.setBlockLayers(layer1); 
```
![image](https://github.com/user-attachments/assets/f2c1bd59-021c-4c2e-ac4a-709a2503e90c)

We can change this rate by setting more of one BlockState. If we want 60% stone, 20% cobblestone and 20% mossy cobblestone, we can do:
```java
//better readibility
sphere.setLayerPlace(Shape.LayerPlace.RANDOM);
BlockState STONE = Blocks.STONE.getDefaultState();
BlockState COBBLESTONE = Blocks.COBBLESTONE.getDefaultState();
BlockState MOSSY_COBBLESTONE = Blocks.MOSSY_COBBLESTONE.getDefaultState();
List<BlockState> states = List.of(STONE, STONE, STONE, COBBLESTONE, MOSSY_COBBLESTONE);
            
BlockLayer layer1 = new BlockLayer(states, 1);
sphere.setBlockLayers(layer1);
```
![image](https://github.com/user-attachments/assets/ad5a6fc8-94da-4906-8c64-3f4d0dfd9f65)

## NOISE3D
In that case, the Blocks will be placed depending on a noise. By default, the noise has a frequency of 0.1f, but you can change it:
```java
shape.setNoise(0.05f);
```
In our case, we'll stick with the `BlockLayers` provided in the RANDOM case.

```java
sphere.setLayerPlace(Shape.LayerPlace.NOISE3D);
FastNoiseLite noise = new FastNoiseLite((int) world.getSeed());
noise.SetFrequency(0.05f);
sphere.setNoise(noise);
```
![image](https://github.com/user-attachments/assets/3b9cb57a-a97f-43e0-baf1-f3ea73577829)

