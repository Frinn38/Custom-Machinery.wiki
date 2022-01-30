## Description

Biome Requirement is used to make the Custom Machine Recipe work only in some biomes of the world.

The Biome Requirement is an input only requirement, meaning that you don't have to define the `mode` property. It is used only to restrict or allow the usage of a recipe in certains biomes of the world.

The type of Biome Requirement is : `"type": "custommachinery:biome"` Put this in the requirement json to define a Biome Requirement.

## Properties

The biome requirement have 2 mandatory properties and 1 optional property.

### Mandatory properties

<details><summary>Type</summary><p>

```json
"type": "custommachinery:biome"
```

</p></details>

<details><summary>Filter</summary><p>

* Name : `"filter"`

* Description : A single or array of Biome ID to check if the machine is in or not. The biomes ID must mus be like "minecraft:plains" or any custom biomes. This list may be a whitelist or a blacklist depending of the "blacklist" property.

* Default : Empty, so any biomes will be allowed if the filter is a whitelist.

* Example : The recipe will only run if the machine is in a Savanna biome.

```json
"filter": ["minecraft:savanna"]
``` 

</p></details>

### Optional properties

<details><summary>Blacklist</summary><p>

Name: `blacklist`

Description : A Boolean value used to define if the "filter" property should be a blacklist instead of a whitelist.

Default : false So the "filter" property list will be a whitelist.

Example : `"blacklist": true` The "filter" property list will be a blacklist.

</p></details>

## Example

A biome requirement that will make the recipe works in all biomes but the vanilla plains :

```json
{
    "type": "custommachinery:biome",
    "filter": "minecraft:plains",
    "blacklist": true
}
```