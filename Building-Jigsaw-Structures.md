[Earlier](../Building-Basic-Structures#preparing-your-structure) we mentioned two structure blocks used for defining structure information for the generator to use. However, there is another:
* **Structure Jigsaw Block** - When the generator finds one of these in a structure, it'll grab another `.nbt` structure from a defined pool of structures and attach it directly, based on the connecting arrow direction. The system will continuously add new pieces until it connects all available jigsaw blocks or it hits either the piece limit (sizeLimit) or horizontal range limit (rangeLimit).

In order to define the pools that must be used in the structure, instead of defining a single structure, we instead define pools, and the first piece that the structure places down will be pulled from the pool named in startPool.

```java
NBTGeneration.registerStructure(0, new SpawnCondition() {{

	// Which of the below pools should be used to select our first piece.
	startPool = "start";

	// The pools from which structure pieces are pulled from to connect to a given jigsaw.
	pools = new HashMap<String, JigsawPool>() {{

		// Our starting pool, this one has just one structure in it, so we'll always generate from the same piece.
		put("start", new JigsawPool() { {
			add(new JigsawPiece("my_structure_core", StructureManager.my_structure_core), 1);
		}});

		// By default, jigsaw blocks will target a pool named "default" to pull from, so it's easiest to use that name.
		// There are multiple pieces in here, so one will be randomly selected, based on weight
		put("default", new JigsawPool() { {
			add(new JigsawPiece("my_structure_corner", StructureManager.my_structure_corner), 2);
			add(new JigsawPiece("my_structure_t", StructureManager.my_structure_t), 3);
			add(new JigsawPiece("my_structure_stairs", StructureManager.my_structure_stairs), 1);

			// If the structure runs out of space or has too many pieces, it'll instead grab a piece from this pool.
			// Fallbacks do not generate any more connecting pieces.
			fallback = "fallback";
		}});

		// Our fallback pool, note that none of these names are explicit, they can be called whatever you want,
		// as long as the jigsaw blocks use them in their defined Target Pool.
		put("fallback", new JigsawPool() { {
			add(new JigsawPiece("my_structure_fallback", StructureManager.my_structure_fallback), 1);
		}});
	}};

}});
```


## Defining Jigsaw Connections

Before you save your .nbt structure however, you'll need to add and configure the jigsaw blocks. Jigsaw blocks have fields that determine how they connect new pieces to themselves, which are:

* Target Pool - The name of the pool to grab from, as defined in the code above. For example, you may have a "loot" pool with many small 3x3x3 structures inside, to randomize loot placed at a certain location within your structure.
* Name - The name of this jigsaw block.
* Target Name - When the generator goes through all unconnected jigsaw blocks, it'll use this field to target specific jigsaw blocks in the incoming piece. This can be used to make sure that a piece with further connections doesn't pick the wrong jigsaw piece to connect at.
* Selection Priority - The order in which to evaluate unconnected jigsaw blocks for new connections. This can ensure that a given jigsaw is connected to before others.
* Placement Priority - The order in which incoming pieces are evaluated for further connections. This is useful in niche scenarios where you want a specific room type to always generate early, so it doesn't get skipped due to range/size limits.
* Joint Type - This only applies to vertical connections: Rollable joints will rotate randomly, and Aligned joints will be fixed in rotation relative to each other.

I recommend that you ***do not change the Name or Target Name*** of your jigsaw blocks until you have some experience with the system, as it'll make it harder to debug more basic issues. These names are for connecting to specific jigsaw blocks *within* a jigsaw piece, not for selecting jigsaw pieces, that is the **pool's** job!



## How to design good jigsaw structures
[This video by CodeNeon](https://www.youtube.com/watch?v=BIa_gqc93ok) is a great resource for designing good dungeons with jigsaw blocks, exploring interesting ways of generating rooms. Note that the vanilla 8 structure piece limit does not apply here, and air is _not_ included by default!

A good way to quickly iterate on your structures is to create a new world and `/locate` your structure, and then `/tp` to it. Once you've located a structure and inspected it, leave the world, open the world in your file browser, and delete both the `region/` and `data/` folders. Upon reloading the world, it'll regenerate the structure from scratch, but due to the deterministic nature of world generation, the structure will generate the same way at the same location, but with your changes included!