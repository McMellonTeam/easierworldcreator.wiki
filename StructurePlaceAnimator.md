# Base
The mod allows you to animate the placement of a structure. 
To animate your structure, you first need to sort your BlockList comparator $using a BlockSorter

#  Animation parameters
In order to use the animator you need to define a `AnimatorTime` and also a `AnimatorSound`.

## AnimatorTime
the animator time define the time your structure will take to be placed. There are many value that you can use:


### `CONSTANT_BLOCKS_PER_TICK`
this will place a constant number of block each tick. To use it, you have to set a number of blockPerTick using `setBlocksPerTick()`

this graph shows the number of block placed each tick from the start to the end
![image](https://github.com/user-attachments/assets/423fbbf1-fb64-4ec9-aeb6-7389c5b2cf0b)



### `LINEAR_BLOCK_PER_TICK`
Will place an increasing (or decreasing) number of blocks per ticks linearly.
You will have to specify the number of blockPerTicks that will be used based on the following principle:
<ul>
<li> tick0 -> zero blocks placed </li>
<li> tick1 -> blockPerTick blocks placed </li>
<li> tick2 -> 2 * blockPerTick blocks placed </li>
<p> ...
<li> tickN-1 -> (N-1) * blockPerTick blocks placed </li>
<li> tickN -> min(N * blockPerTick blocks placed, remaining blocks) </li>
</ul>

to init the animator, You simply have to specify the number of `BlockPerTicks`
this graph shows the evolution of the placed block each tick where blockPerTick = 2

![image](https://github.com/user-attachments/assets/de82ad6b-8e8c-499b-b764-c06fcdada4ea)




### `QUADRATIC_BLOCK_PER_TICK`

Will place an increasing (or decreasing) number of blocks per ticks that will grow on x².
You will have to specify the number of blockPerTicks that will be used based on the following principle:
<ul>
<li> tick0 -> zero blocks placed
<li> tick1 -> blockPerTick blocks placed
<li> tick2 -> 4 * blockPerTick blocks placed (2*2)
<p> ...
<li> tickN-1 -> (N-1) * (N-1) * blockPerTick blocks placed
<li> tickN -> min(N * N * blockPerTick blocks placed, remaining blocks)
</ul>
<br>

to init the animator, You simply have to specify the number of `BlockPerTicks`

the graph shows the evolution of block placed each tick
![image](https://github.com/user-attachments/assets/bec9b445-1088-4f51-8c9c-6fa87076c9a1)


### `RANDOM_BLOCKS_PER_TICK`

Will place a random number blocks every tick.
For that you need to use the `bounds`:

```java
animator.setBounds(min_value, max_value);
```

<p> The animator will then choose a random number of blocks to place each tick.
<p> The random number chose will be contained between the min value and the max value.
For example:

```java
//possible values : {5, 6, 7, 8, 9, 10}
animator.setBounds(5,10);
```

this graph shows one case where the bounds are set between 10 and 30:
![image](https://github.com/user-attachments/assets/9e19c0af-3a4b-41c2-8f81-2b3604bb9957)



### `CONSTANT_TICKS`
<p> Determines a fixed number of ticks to place the structure.
<p> For that, you need to specify the number of ticks: `setTicks()`.
<p> The structure will then place a number of `blockSize / ticks` block each tick.


### `LINEAR_TICKS`


Will place an increasing (or decreasing) number of blocks per ticks linearly.
You have to set a bound of blocks StructurePlaceAnimator.
<ul>
<li> The number of blocks that will be placed on the first tick is the first integer of the pair.
<li> The last int of the pair represents the number of blocks that will be placed at the last tick.
</ul>
The related method will then calculate the coefficients
that will determine how much blocks will be placed each tick.

this graph shows an example where startTick = 10 and end = 30 
![image](https://github.com/user-attachments/assets/54c3d70e-f24c-45a1-a6db-b0aae37d6006)
of course, you can have a decreasing curve



### `QUADRATIC_TICKS`

Will place an increasing (or decreasing) number of blocks per ticks following a quadratic curve.
You have to set a bound of blocks {@link StructurePlaceAnimator}.
<ul>
<li> The number of blocks that will be placed on the first tick is the first integer of the pair.
<li> The last int of the pair represents the number of blocks that will be placed at the last tick.
</ul>
The related method will then calculate the coefficients
that will determine how much blocks will be placed each tick.

this graph shows an example where you set the start and the end number of block placed each tick 
![image](https://github.com/user-attachments/assets/756fb4d9-51ba-4e92-9a63-7b5220a8c5ef)

of course, you can have a decreasing curve


## AnimatorSound
this enum determines if the animation should play sound. The sound that will be played correspond to the first block placed the tick



         
         