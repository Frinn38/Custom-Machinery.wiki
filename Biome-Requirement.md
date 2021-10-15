Biome Requirement is used to make the Custom Machine Recipe work only in some biomes of the world.

The Biome Requirement is an input only requirement, meaning that you don't have to define the `mode` property. It is used only to restrict or allow the usage of a recipe in certains biomes of the world.

The type of Biome Requirement is : `"type": "custommachinery:biome"` Put this in the requirement json to define a Biome Requirement.

# Properties

Beside the "type" mandatory property the Biome Requirement have 1 other mandatory property and 2 optional properties.

## filter (Mandatory)

Description : A single or array of Biome ID to check if the machine is in or not. The biomes ID must mus be like "minecraft:plains" or any custom biomes. This list may be a whitelist or a blacklist depending of the "blacklist" property.

Default : Empty, so any biomes will be allowed, even in blacklist mode.

Example : `"filter": ["minecraft:savanna"]` The recipe will only run if the machine is in a Savanna biome.

## blacklist (Optional)

Description : A Boolean value used to define if the "biomes" property should be a blacklist instead of a whitelist.

Default : false So the "filter" property list will be a whitelist.

Example : `"biomesBlacklist": true` The "filter" property list will be a blacklist.

## jei (Optional)

Description : A boolean, if false the requirement will not display in jei, if true it will display as a little green "+" below the recipe.

Default : true (The requirement will display)

Example : "jei": false (The requirement will not display)

# Example

A biome requirement that will make the recipe works in all biomes but the vanilla plains :

```json
{
    "type": "custommachinery:biome",
    "filter": "minecraft:plains",
    "blacklist": true
}
```