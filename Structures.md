# List of every structures
##In this section we're gonna be looking at the shapes only. 
some code here will be used but are explained in other sections (PlaceMoment as well as the try/catch)

## Circle
### Base
you can generate a circle with a radius of 20 blocks by using the following code : 
```java
CircleGen circle = new CircleGen(world, pos, PlaceMoment.OTHER 20);
circle.setBlockLayers(new BlockLayer([...]))
try {
    circle.place()
} catch (IOException e) {
    throw new RuntimeException(e);
}
```
this code will place a relatively simple circle : 
![image](https://github.com/user-attachments/assets/9fd0b1dc-1650-4478-be8f-03377b402ac5)


### Changing radius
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

## Cylinder
### Base
as previously show, you can create a cylinder by doing this : 
```java
CylinderGen cylinder= new CylinderGen(world, pos, 10,20);
cylinder.setBlockLayers(new BlockLayer([...]))
try {
    cylinder.place()
} catch (IOException e) {
    throw new RuntimeException(e);
}
```
this will create a cylinder of a radius of 10 blocks with a height of 20 blocks
![image](https://github.com/user-attachments/assets/b2f9f648-aaee-4a22-81cb-def622782c9c)

### Changing values
Like the circle, you can change the radius as well as the height before placing the structure.

## Sphere
### Base
like previously, to generate a sphere, you can do this 
```java
SphereGen sphere= new SphereGen(world, pos, 10);
sphere.setBlockLayers(new BlockLayer([...]))
try {
    sphere.place()
} catch (IOException e) {
    throw new RuntimeException(e);
}
```
![image](https://github.com/user-attachments/assets/cca4a90c-3f8a-4855-bb12-1d671b70b25a)

### changing the radius
You can change the three possible radius : 
```java
sphere.setRadiusx(10);
sphere.setRadiusz(20);
sphere.setRadiusy(5);
```
![image](https://github.com/user-attachments/assets/0023862d-d5a5-4461-a936-88000dd2c01e)

## Torus
### Base
you can generate a torus Using the following code : 
```java
TorusGen torus = new TorusGen(world, pos, 7, 20);
torus.setBlockLayers(new BlockLayer([...]))
try{
    torus.place()
} catch (IOException e) {
    throw new RuntimeException(e);
}
```
this will generate a torus like this : 
![image](https://github.com/user-attachments/assets/e828222d-821d-4e79-9343-a1a6e8bc731b)

basically, the numbers two numbers that you put you see correspond to this : 
![image](https://github.com/user-attachments/assets/5c933cab-eaed-468e-ba15-55502d151a69)
### Torus Types
torus generation comes with different types.
Those types are defined inside the following enum class : 
```java
public enum TorusType {
        FULL,
        VERTICAL_HALF,
        HORIZONTAL_HALF,
        VERTICAL_CUSTOM,
        HORIZONTAL_CUSTOM,
        CUSTOM
    }
```
The full torus is the torus that we saw before. Every block will be placed.
you have example of the different types : 

* case FULL, saw earlier,

* case VERTICAL_HALF: 
to invert the direction, you can set a yRotation of 180° (rotations explained in another file)
![image](https://github.com/user-attachments/assets/1dbc822c-d1e6-4029-b672-c5a19962a7ef)

* cave HORIZONTAL_HALF:
![image](https://github.com/user-attachments/assets/fed28ed2-27e2-4fd4-b4ee-93826ed618d7)

## Spiral
### Base
you can generate a spiral using the following code : 
```java
SpiralGen spiralGen = new SpiralGen(world, pos, Shape.PlaceMoment.OTHER,10,30);
spiralGen .setBlockLayers(new BlockLayer([...]))
try {
    spiralGen.place();
} catch (IOException e) {
    throw new RuntimeException(e);
}
```
this gives you a fairly simple spiral but you can create way more.
![image](https://github.com/user-attachments/assets/45224f50-f268-4b17-8ea1-15255670dd53)

### Modifying values:
here you can see what are the values corresponding.
![image](https://github.com/user-attachments/assets/bc55f483-d267-4075-a8e1-a265d74423e7)

we can change the value of the x and z radius and can create a pair of radius.
A pair of radius allow us to change automatically the radius depending of the height we're at.
For example, we set the radiusx the following pair : `new Pair(10,1)`. That means that when the coordinate generation starts, we're at a height of 0, the radius x will be at 10. At the end, the radius will be at 1. This means that when the coordinate generation reached 50% of the height, the radius will be 5 blocks.

In the following case, you can see
```java
SpiralGen spiralGen = new SpiralGen(world, pos, Shape.PlaceMoment.OTHER, 10, 60);
spiralGen.setRadiusx(new Pair<>(10,1));
spiralGen.setRadiusz(new Pair<>(15,1));
spiralGen .setBlockLayers(new BlockLayer([...]))
try {
    spiralGen.place();
} catch (IOException e) {
    throw new RuntimeException(e);
}
```

You can see the result here.
![image](https://github.com/user-attachments/assets/23cf29cd-9a2e-4096-b659-3937588196be)

You can also set an offset in degrees: 
```java
spiralGen.setOffset(90);
```
The second spiral has an offset of 90°.
![image](https://github.com/user-attachments/assets/ef651761-2de2-4484-94fb-8d29389f4f76)

### Spiral Types
like the torus, there are different types of spirals defined in an enum : 
```java
public enum SpiralType {
        DEFAULT,
        HELICOID,
        HALF_HELICOID,
        CUSTOM_HELICOOID,
        DOUBLE_HELICOID,
        HALF_DOUBLE_HELICOID,
        CUSTOM_DOUBLE_HELICOID,
        LARGE_OUTLINE
}
```
We used before the `DEFAULT` type.

here are the different other types: 

* case `HELICOID`:
creates an helicoid.
![image](https://github.com/user-attachments/assets/68b073d1-a5dc-494c-8a42-234a67636f35)

you can also set an angle of the sides with a pair: 
```java
spiralGen.setHelicoidAngle(new Pair<>(0,80));
```
![image](https://github.com/user-attachments/assets/5a4c375a-8445-45e9-b0c4-b19c23c9b948)
* case `HALF_HELICOID`: 
creates a hole in the center of the helicoid large of 50% of the radius.
![image](https://github.com/user-attachments/assets/dfb337a4-6095-4b40-a696-45ea3a444704)

* case `CUSTOM_HELICOID`:

* case `DOUBLE_HELICOID`:

* case `HALF_DOUBLE_HELICOID`:
 