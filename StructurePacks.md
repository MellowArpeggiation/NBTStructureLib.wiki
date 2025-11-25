Want to make new additions to the randomly generated NBTStructureLib structures in your favourite mod? Don't know how to write Java?

Don't fret, you can now take advantage of the new StructurePack format (similar to resourcepacks, but server friendly)!

## Installing a StructurePack
Place the structure pack folder/`.zip` into `.minecraft/structurepacks/`, if that folder doesn't exist, either launch the game once or create it yourself.

## Creating a new StructurePack
To be a valid structure pack, it must be either a `.zip` or a folder with a `pack.mcmeta` file at the root. At the moment this pack file is simply a marker and can be left empty.

You can add structures to this pack in two ways.

## Adding new simple structures
Any `.nbt` structure files added to the root of the pack (next to the `pack.mcmeta` file) will be added to the Overworld world generation, spawning in any non-ocean biomes. This allows for adding any basic structure to the game immediately with no configuration!

## Adding new jigsaw pieces to an existing structure
Create a new set of folders with this structure within your pack:

```
target_mod_id/target_structure_name/target_pool/
```

Any `.nbt` files inside the deepest folder will be added to any structures added by `target_mod_id`, with the name of `target_structure_name`, inside the jigsaw pool named `target_pool`.

## Structure configuration
By default, structures will spawn with a weight of 1, and only in the overworld, and only in biomes above the waterline. If you wish to change these defaults, you can add a `.nbt.mcmeta` file for each of your structures, in the same directory as the structure `.nbt` itself.

These `.mcmeta` files are JSON formatted, and allow for configuring pretty much any biome based spawn condition you could possibly dream of, take a look at this example that will spawn a structure in cold, hilly biomes:
```json
{
    "spawnWeight": 16,
    "heightOffset": -4,
    "dimensions": [
        0
    ],
    "minHeight": 64,
    "maxHeight": 96,
    "canSpawn": {
        "types": [
            "COLD"
        ],
        "heightVariation": {
            "gt": 0.5
        }
    }
}
```

### Configuration options
|Property Name|Type|Description|Example|
|---|---|---|---|
|`dimensions`|`Array[Int]`|A list of dimension IDs to spawn in|`"dimensions": [23, 24, 25]`|
|`spawnWeight`|`Float`|How common this structure is, relative to others|`"spawnWeight": 16`|
|`heightOffset`|`Float`|The relative Y-level of the base of the structure (negative sinks into terrain)|`"heightOffset": -1`|
|`minHeight`|`Float`|Clamps the minimum Y-height that the structure generates at (eg. a boat that should sit on the surface of the water)|`"minHeight": 63`|
|`maxHeight`|`Float`|Clamps the maximum Y-height that the structure generates at(eg. a submarine that must always spawn under the water)|`"maxHeight": 96`|
|`conformToTerrain`|`Boolean`|Should the individual columns of this structure move to fit the terrain shape|`"conformToTerrain": true`|
|`canSpawn`|`Object`|Options for defining what biomes this structure should spawn in|`"canSpawn": { "types": ["COLD"] }`|

### `canSpawn` options

|Property Name|Type|Description|Example|
|---|---|---|---|
|`types`|`Array[String]`|A list of `BiomeDictionary.Type`s to spawn in|`"types": ["COLD"]`|
|`rootHeight`|`Condition`|The biome average height level to spawn in|`"rootHeight": { "gt": 0.2" }`|
|`heightVariation`|`Condition`|The biome "hilly-ness" to spawn in|`"heightVariation": { "lt": 0.0" }`|
|`temperature`|`Condition`|The biome temperature to spawn in|`"temperature": { "lte": 0.0" }`|
|`rainfall`|`Condition`|The biome rainfall amount to spawn in|`"rainfall": { "gte": -0.5" }`|

### Using `Condition`s
Conditions are JSON objects that allow for defining comparison operations against commonly used biome float fields, like biome height, rainfall, etc.
|Property Name|Type|Description|Example|
|---|---|---|---|
|`gt`|`Float`|Will evaluate to true if the biome value is greater than specified|`"gt": 0.1`|
|`lt`|`Float`|Will evaluate to true if the biome value is less than specified|`"lt": -0.1`|
|`gte`|`Float`|Will evaluate to true if the biome value is greater than or equal specified|`"gte": 0.0`|
|`lte`|`Float`|Will evaluate to true if the biome value is less than or equal specified|`"lte": 0.0`|
|`eq`|`Float`|Will evaluate to true if the biome value is exactly equal specified (you generally don't want to use this)|`"eq": 0.0`|


### Vanilla `BiomeDictionary.Type`s
Vanilla provides a bunch of biome types for mods to register with:
```java
    public enum Type
    {
        /*Temperature-based tags. Specifying neither implies a biome is temperate*/
        HOT,
        COLD,
        /*Tags specifying the amount of vegetation a biome has. Specifying neither implies a biome to have moderate amounts*/
        SPARSE,
        DENSE,
        /*Tags specifying how moist a biome is. Specifying neither implies the biome as having moderate humidity*/
        WET,
        DRY,
        /*Tree-based tags, SAVANNA refers to dry, desert-like trees (Such as Acacia), CONIFEROUS refers to snowy trees (Such as Spruce) and JUNGLE refers to jungle trees.
         * Specifying no tag implies a biome has temperate trees (Such as Oak)*/
        SAVANNA,
        CONIFEROUS,
        JUNGLE,

        /*Tags specifying the nature of a biome*/
        SPOOKY,
        DEAD,
        LUSH,
        NETHER,
        END,
        MUSHROOM,
        MAGICAL,

        OCEAN,
        RIVER,
        /**A general tag for all water-based biomes. Shown as present if OCEAN or RIVER are.**/
        WATER(OCEAN, RIVER),

        /*Generic types which a biome can be*/
        MESA,
        FOREST,
        PLAINS,
        MOUNTAIN,
        HILLS,
        SWAMP,
        SANDY,
        SNOWY,
        WASTELAND,
        BEACH,
    }
```