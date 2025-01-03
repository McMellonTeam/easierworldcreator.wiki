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

## Create custom config:

You can see the following example 
```java
public class ExampleConfig {
    //the base config
    public static final ModConfig CONFIG = new ModConfig(EWCTest.MOD_ID);
    
    //the categories belonging to the base config
    public static final ConfigCategory FOO = new ConfigCategory("foo");
    public static final ConfigCategory DOO = new ConfigCategory("doo");

    public static void registerConfig() {
        //booleans
        BooleanConfigObject bool1Test = new BooleanConfigObject(true, "bool1test");

        // if the boolean is modified, the game will restart when clicking on "save & exit
        bool1Test.requireRestart = true;

        //we add the category
        FOO.addBoolean(bool1Test);
        //we add other categories
        FOO.addBoolean(new BooleanConfigObject(false, "here is some description that will be written in the config file", "bool2test"));
        FOO.addBoolean("bool3test", "other way of registering the boolean", true);

        //integers
        IntegerConfigObject int1Test = new IntegerConfigObject(0, "int1test");
        int1Test.requireRestart = true;
        FOO.addInt(int1Test);
        FOO.addInt(new IntegerConfigObject(78, "otherint"));
        FOO.addInt("int2test", 12, "adding min and max values", -9, 15151);

        //enums
        EnumConfigObject enum1Test = new EnumConfigObject("value1", "enum1test", Set.of("value1", "value2", "value3", "value4"));
        enum1Test.requireRestart = true;
        FOO.addEnum(enum1Test);
        FOO.addEnum(new EnumConfigObject("banana", "fruits", "list of some fruits", Set.of("banana", "apple", "orange", "tomato")));
        FOO.addEnum("newenum", "hello", Set.of("hello", "world"));

        CONFIG.addCategory(FOO);
        // will add the empty doo category
        CONFIG.addCategory(DOO);

        CONFIG.init();
    }

    //methods to get the value of the config
    public static boolean getBool1Test() {
        return CONFIG.getCategory("foo").getBools().get("bool1test").getActualValue();
    }
    
    public static int getInt1Test() {
        return CONFIG.getCategory("foo").getInts().get("int1test").getActualValue();
    }
}
```

 