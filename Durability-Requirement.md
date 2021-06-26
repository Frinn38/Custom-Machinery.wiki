Durability Requirement is used to damage or repair items in inputs slots.

To use it you need to provide the registry name of the item and the amount of durability you want the recipe to damage/repair.

This requirement is available in both `input` and `output` modes.

In input mode : When starting to craft the recipe, the machine will consume the desired amount of the specified item durability from the input slot they are in.

In output mode : When finishing to craft the recipe, the machine will repair the desired amount of the specified item durability. The item must still be in an input slot.

The Requirement type of Durability Requirement is : `"type": "custommachinery:durability"` Put this in the requirement json to define a Durability Requirement.

# Properties

Beside the 2 common mandatory properties ("type" and "mode") the Durability Requirement also have 2 other mandatory properties and 3 optional properties.

## Item (Mandatory)

Description : The registry name of the item you want to damage/repair. It must be specified like `namespace:item_registry_name` with "namespace" being either "minecraft" if the item is from vanilla or a mod ID if the item is from a mod (ex : "minecraft:diamond" or "mekanism:copper_ingot").

Example : `"item": "minecraft:diamond"` The item damaged/repaired by the recipe will be a vanilla Diamond.

Note : You can see an item registry name by activating advanced infos (F3 + H in-game) and hovering the item in an inventory.

## Amount (Mandatory)

Description : An integer that define the amount of durability you want to remove/add to the specified item. 

Example : `"amount": 16` The recipe will damage/repair the specified item 16 durability.

## Chance (Optional)

Description : A double between 0.0 and 1.0 that define the chance of the item to be damaged if input or repaired if output, the chance is applied for the whole stack defined in this requirement.

Default : 1.0 (The item will always be damaged/repaired)

Example : `"chance": 0.7` The item will have 70% chance to be damaged/repaired.

## nbt (Optional)

Description : A string that represent a nbt tag that will be required on the item. Only item that have all nbt tags specified here will be damaged/repaired.

You can see the nbt tag of an item using `/data get entity @s SelectedItem` and then copy the part after `tag:` inside {}.

Default : nothing (no nbt tags required)

Example : `"nbt": "{'test1': true, 'Amount': 10}"` The item requirement will search for items with nbt tag "test1" with value true and tag "Amount" with value 10.

## slot (Optional)

Description : The slot id of a slot you want to force the player to put the item in. The slot id **must be exactly the same** as the one specified in the [Item Component ID property](https://github.com/Frinn38/Custom-Machinery/wiki/Item-Component#id-mandatory) or it will not work.

Default : empty (The item can be put in any slot).

Example : `"slot": "input1"` The item will be input/output only in the slot with id `input1`.

# Example

An Durability Requirement that will make the recipe damage a vanilla diamond pickaxe 50 durability points: 

```json
{
    "type": "custommachinery:durability",
    "mode": "input",
    "item": "minecraft:diamond_pickaxe",
    "amount": 50
}
```