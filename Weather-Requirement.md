Weather Requirement is used to make the recipe work only under some time of the Minecraft weather cycle.

The weather that this requirement use is dependant to the dimension the machine is in.

This Requirement is an **input only** requirement, meaning that you don't have to define the "mode" property. It is used only to block or allow the usage of a recipe during certains times of the weather cycle but don't have any real inputs or outputs.

To use this requirement you must provide the weather type the machine will need to work.

The available weather types are these : 

* `clear`
* `rain`
* `snow`
* `thunder`

Note that if you define the weather type as `rain` and it's actually thundering th requirement will success because it's still raining during weather storm. This is also true for snow but only in cold biomes/high altitudes.

The Requirement type of Weather Requirement is : `"type": "custommachinery:weather"` Put this in the requirement json to define a Weather Requirement.

# Properties

Beside the "type" mandatory property the Weather Requirement only have 1 other mandatory property and 2 optional property.

## Weather (Mandatory)

Description : The weather type needed for the machine to work, see above for available weather types.

Example : `"weather": "rain"` The recipe will only start if it's raining on the machine.

## On Machine (Optional)

Description : A boolean that define if the weather must "touch" the machine. If true the machine must see the sky and be at a place the weather required is happening. If false the machine can be anywhere in the world, as long as the world weather is the same as the requirement weather it will success.

Default : true

Example : `"onmachine": false`

## jei (Optional)

Description : A boolean, if false the requirement will not display in jei, if true it will display as a little green "+" below the recipe.

Default : true (The requirement will display)

Example : `"jei": false` (The requirement will not display)

# Example

A WeatherRequirement that will make the recipe start only if it's raining in the dimension the machine is in. "onmachine" is false here so the machine can be in a desert or in a cave, as long as it's raining anywhere in the world the recipe process will start.

```json
{
    "type": "custommachinery:weather",
    "weather": "rain",
    "onmachine": false
}
```