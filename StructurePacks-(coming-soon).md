Want to make new additions to the randomly generated NBTStructureLib structures in your favourite mod? Don't know how to write Java?

Don't fret, you can now take advantage of the new StructurePack format (similar to resourcepacks, but server friendly)!

## Creating a new StructurePack
To be a valid structure pack, it must be either a `.zip` or a folder with a `pack.mcmeta` file at the root. At the moment it is simply a marker and can be left empty.

You can add structures to this pack in two ways.

## Adding new simple structures
Any `.nbt` structure files added to the root of the pack (next to the `pack.mcmeta` file) will be added to the Overworld world generation, spawning in any non-ocean biomes. This allows for adding any basic structure to the game immediately with no configuration!

## Adding new jigsaw pieces to an existing structure
Create a new set of folders with this structure within your pack:

```
target_mod_id/target_structure_name/target_pool/
```

Any `.nbt` files inside the deepest folder will be added to any structures added by `target_mod_id`, with the name of `target_structure_name`, inside the jigsaw pool named `target_pool`.