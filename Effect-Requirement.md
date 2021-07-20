Effect Requirement is used to make the Custom Machine give effects to entities.

This requirement doesn't have a mode and will never stop the processing of a recipe.

The effect can be given every tick or only at the end of the crafting process (see the `finish` property below).

The Requirement type of Effect Requirement is : `"type": "custommachinery:effect"` Put this in the requirement json to define a Effect Requirement.

# Properties

Beside the `type` mandatory property the Effect Requirement have 3 other mandatory properties and 4 optional properties.

## Effect (Mandatory)

Description : An effect ID, it can be any registered effect modded or vanilla. The effect ID must be defined by `nemaspace:id` like `minecraft:levitation` for example.

Example : `"effect": "minecraft:strength"` The requirement will apply a vanilla Strength effect.

## Time (Mandatory)

Description : A positive integer that define the duration in ticks of the effect.

Example : `"time": 100` The effect duration will be 100 ticks -> 5 seconds.

## Radius (Mandatory)

Description : A positive integer that define the radius around the machine where the effect will be applied. The radius is in block size and is a circle.

Example : `"radius": 10` The effect will be applied in all entities whithin 10 blocks of the machine.

## Level (Optional)

Description : A positive integer that define level of the effect, vanilla hardcode the effect level limit at 255.

Default : 1

Example : `"level": 4` The effect will be applied at level 4.

## Filter (Optional)

Description : An array of entity ID that can have the effect applied. Any registered entity ID can be used here and must be specified in the format `namespace:id` like `minecraft:zombie` for example.

Default : empty (Any entity can have the effect applied)

Example : `["minecraft:zombie", "minecraft:villager"]` The effect will only be given to vanilla zombies and villagers. The `[]` are required even if only one entity ID is specified.

## Finish (Optional)

Description : A boolean, if true the effect will only be applied at the end of the crafting process, if false the effect will be applied each tick while the machine is running.

Default : false

Example : `"finish": true`

## jei (Optional)

Description : A boolean, if false the requirement will not display in jei, if true it will display as a little green "+" below the recipe.

Default : true (The requirement will display)

Example : `"jei": false` (The requirement will not display)

# Example

An Effect Requirement that add a 10 seconds, level 2 absorption effect to all players (and only players) in an area of 50 blocks at the end of the recipe: 

```json
{
    "type": "custommachinery:effect",
    "effect": "minecraft:absorption",
    "time": 200,
    "radius": 50,
    "level": 2,
    "filter": "minecraft:player",
    "finish": true
}
```