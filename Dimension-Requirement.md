Dimension Requirement is used to make the Custom Machine Recipe work only in some dimensions of the world.

The Dimension Requirement is an input only requirement, meaning that you don't have to define the "mode" property. It is used only to restrict or allow the usage of a recipe in certains dimensions of the world.

The type of Dimension Requirement is : `"type": "custommachinery:dimension"` Put this in the requirement json to define a Dimension Requirement.

# Properties

Beside the "type" mandatory property the Dimension Requirement have 1 other mandatory property and 2 optional properties.

## filter (Mandatory)

Description : A single or array of dimensions ID to check if the machine is in or not. The dimensions ID must mus be like "minecraft:overworld" or any custom dimensions. This list may be a whitelist or a blacklist depending of the "blacklist" property.

Default : Empty, so any biomes will be allowed if the filter is a whitelist.

Example : `"filter": ["minecraft:overworld"]` The recipe will only run if the machine is in the overworld.

## blacklist (Optional)

Description : A Boolean value used to define if the "filter" property should be a blacklist instead of a whitelist.

Default : false So the "filter" property list will be a whitelist.

Example : `"blacklist": true` The "filter" property list will be a blacklist.

## jei (Optional)

Description : A boolean, if false the requirement will not display in jei, if true it will display as a little green "+" below the recipe.

Default : true (The requirement will display)

Example : "jei": false (The requirement will not display)

# Example

A dimension requirement that will make the recipe works in all dimensions but the overworld :

```json
{
    "type": "custommachinery:dimension",
    "filter": "minecraft:overworld",
    "blacklist": true
}
```