# Welcome to the easierworldcreator wiki!

You will find everything to understand how the mod work and how to use it.

The wiki is currently under creation, everything will not be present.

## What is this mod about?
create your world gen features easily with this library. It allow you to generate simple shapes that combined together can create some beautiful features

### What Shapes can you create?
you can for the moment create :
  - Circles
  - Spheres
  - 2d and 3d ellipsoid
  - Lines between 2 points
  - Spirals and some variations
  - Tores with free rotation

### Other features?
Yes there are a performance maths class as well as an utility world gen class that provide useful methods 

## Setup
to setup the mod, put this in your `build.gradle`
```gradle
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
}

dependencies {
    modImplementation "maven.modrinth:ewc:<version>"
}
```

## Infos
### Performance
this mod use is own maths that you can use For example calculating 1 000 000 cosinus :
gives an avarage calculating time of 476 ms when using `Math.cos()`, using the custom maths, you get an average time of 7ms when using `FatsMaths.getFastCos()` and an average of 14ms when using `FastMaths.getPreciseCos()`

### Using the library
the methods comes with common parameter : 
you can see more on the others pages of the wiki
## Future?
I continue to develop actively this mod to support more and more possible things. You have any idea, suggestion on how to improve the mod? Let me know on the [github](https://github.com/RodoFire/easierworldcreator). 

I am rewriting the entire mod for more possibilities and for easier usage.




