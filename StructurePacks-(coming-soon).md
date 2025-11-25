Want to make new additions to the randomly generated NBTStructureLib structures in your favourite mod? Don't know how to write Java?

Don't fret, you can now take advantage of the new StructurePack format (similar to resourcepacks, but server friendly)!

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
|`spawnWeight`|`Float`|How common this structure is, relative to others|`"spawnWeight": 16`|
|   |   |   |   |
|   |   |   |   |

### Using Conditions
Conditions are JSON objects that allow for defining comparison operations against commonly used biome float fields, like biome height, rainfall, etc.
|Property Name|Type|Description|Example|
|---|---|---|---|
|`gt`|`Float`|Will evaluate to true if the biome value is greater than specified|`"gt": 0.1`|
|   |   |   |   |
|   |   |   |   |