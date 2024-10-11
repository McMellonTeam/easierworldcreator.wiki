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