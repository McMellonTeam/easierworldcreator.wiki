### Concept
Starting from 2.4.0, the mod provide an integrated config that you can use. 

A Mod Config is composed of categories (1 - n number of categories) defined by the modder 

categories example:
----
 * server
 * client
---
 * mob1
 * mob2
 * mob3
 * biome1
 * biome2
 * ...
---
Those are just examples and if you want to put everything under one category, you can.

Each categories are composed of:
 * BooleanConfigObject
 * IntegerConfigObject
 * EnumsConfigObject

Representing each differents aspects of the configuration.

### ConfigObject
a config object is an object used to store:
 * the default value of an object (true/ false for booleans, x for ints...)
 * the value set by the user(can or cannot be equal to the default value)
 * the name related to the value
 * an optional boolean to define the restart of the game when the value is modified. To activate it, set `requireRestart` to true.

### BooleanConfigObject
used to store differents booleans variables

### IntegerConfigObject
used to store differents integers values.

You can set a minimum and a maximum value accepted.

The default value has to be between between the max and min value

### EnumConfigObject
used to store a set of String. 

the default value has to be present in the set of string.



 