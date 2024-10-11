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
