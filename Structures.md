# List of every structures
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
you can see here an ellipsoid of a radiusx = 10, radiusz = 5 on top of a circle of a radius of 10 on top of the previous circle
![image](https://github.com/user-attachments/assets/0e1f2a07-4c2b-4958-8963-88ae4b61a124)

## cylinder

