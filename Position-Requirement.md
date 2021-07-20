Position Requirement is used to make the Custom Machine Recipe work only in some positions/biomes/dimensions of the world.

The Position Requirement is an **input only** requirement, meaning that you don't have to define the "mode" property. It is used only to restrict or allow the usage of a recipe at certains positions of the world.

The Requirement type of Position Requirement is : "type": "custommachinery:position" Put this in the requirement json to define a Position Requirement.

## Properties

Beside the "type" mandatory property the Position Requirement have 6 optional properties.

### Dimensions (Optional)

Description : An array of dimension ID to check if the machine is in or not. The dimensions ID must be like `"minecraft:overworld`, `"minecraft:the_nether"`, `"minecraft:the_end"` or any custom dimensions. This list may be a whitelist or a blacklist depending of the "dimensionsBlacklist" property.

Default : Empty, so any dimensions will be allowed, even in blacklist mode.

Example : `"dimensions": ["minecraft:the_end"]` The recipe will only work if the machine is in The End.

### DimensionsBlacklist (Optional)

Description : A Boolean value used to define if the "dimensions" property should be a blacklist instead of a whitelist.

Default : `false` So the "dimensions" property list will be a whitelist.

Example : `"dimensionsBlacklist": true` The "dimensions" property list will be a blacklist.

### Biomes (Optional)

Description : An array of Biome ID to check if the machine is in or not. The biomes ID must mus be like "minecraft:plains" or any custom biomes. This list may be a whitelist or a blacklist depending of the "biomesBlacklist" property.

Default : Empty, so any biomes will be allowed, even in blacklist mode.

Example : `"biomes": ["minecraft:savanna"]` The recipe will only run if the machine is in a Savanna biome.

### BiomesBlacklist (Optional)

Description : A Boolean value used to define if the "biomes" property should be a blacklist instead of a whitelist.

Default : `false` So the "biomes" property list will be a whitelist.

Example : `"biomesBlacklist": true` The "biomes" property list will be a blacklist.

### Positions (Optional)

Description : An array of Position Comparators used to check if the machine is in certains positions of the world.

A position comparator is defined by the axis you want to check (X/Y/Z), the mode of the comparator and the actual position you want to compare.

The available modes are : 

* ">>" Strictly higher
* ">=" Higher and equals
* "==" Equals
* "<=" Lower and equals
* "<<" Strictly lower

All the Positions Coparators must be match for the position to be validated.

Default : Empty, so any positions are allowed.

Example : `"positions": ["x<<0", "z<<0"]` The recipe will run only if the machine is in negative coordinates in both X and Z axis.

## jei (Optional)

Description : A boolean, if false the requirement will not display in jei, if true it will display as a little green "+" below the recipe.

Default : true (The requirement will display)

Example : `"jei": false` (The requirement will not display)

## Example

A Position Requirement that will allow the recipe to run only if the machine is in The Nether, in a Soul Sand Valley and higher than the 128 y layer (above the bedrock) : 

```json
{
    "type": "custommachinery:position",
    "dimensions": ["minecraft:the_nether"],
    "biomes": ["minecraft:soul_sand_valley"],
    "positions": ["y>>128"]
}
```
