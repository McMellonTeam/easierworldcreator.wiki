# List Of every structures
## Circle
### base
you can generate a circle with a radius of 20 blocks by using the following code : 
```java
CircleGen circle = new CircleGen(world, pos, 20);
circle.setBlockLayers(new BlockLayer([...]))
circle.place()
```
this code will place a relatively simple circle : 
![image](https://github.com/user-attachments/assets/9fd0b1dc-1650-4478-be8f-03377b402ac5)


### changing radius
before placing, you can change the radius : 
```java
circle.setRadiusX([...])
```

and also create an ellipsoid : 
```java
circle.setRadiusZ([...])
```
