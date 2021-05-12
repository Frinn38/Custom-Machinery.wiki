Item Requirement is used to define item inputs and outputs for a Custom Machine Recipe.

To use it you need to provide the registry name and the amount of the item you want the recipe to consume/produce.

This requirement is available in both `input` and `output` modes.

In input mode : When starting to craft the recipe, the machine will consume the desired amount of the specified item from the input slot they are in.

In output mode : When finishing to craft the recipe, the machine will produce the desired amount of the specified item and put them in the first disponible output slot.

The Requirement type of Item Requirement is : `"type": "custommachinery:item"` Put this in the requirement json to define an Item Requirement.

# Properties

Beside the 2 common mandatory properties ("type" and "mode") the Item Requirement also have 2 other mandatory properties and 2 optional properties.

## Item (Mandatory for Output, Optional for Input)

Description : The registry name of the item you want to be consumed/produced by the recipe. It must be specified like `namespace:item_registry_name` with "namespace" being either "minecraft" if the item is from vanilla or a mod ID if the item is from a mod (ex : "minecraft:diamond" or "mekanism:copper_ingot"). This property is mandatory if the Requirement mode is Output but for Input Mode you can use an Item Tag instead.

Example : `"item": "minecraft:diamond"` The item consumed/produced by the recipe will be a vanilla Diamond.

Note : You can see an item registry name by activating advanced infos (F3 + H in-game) and hovering the item in an inventory.

## Amount (Mandatory)

Description : An integer that define the amount of the specified item you want to be consumed/produced. It can be higher than the maximum stack size of said item but remember that the machine need enough item inventory slots to input/output the items (ex : if you set the requirement to 20 iron chestplate the machine will need 20 input/output slots to consume/produce the items since the maximum stack size of an iron chestplate is 1).

Example : `"amount": 16` The recipe will consume/produce 16 of the specified item.

## Tag (Optional and for Input Requirement only)

Description : An Item Tag ID, the recipe will accept any items that match this tag as item input.

Example : `"tag": "forge:ores/copper"` The recipe will accept any copper ore as item input.

## Chance (Optional)

Description : A double between 0.0 and 1.0 that define the chance of the item to be consumed if input or produced if output, the chance is applied for the whole stack defined in this requirement.

Default : 1.0 (The item will always be consumed/produced)

Example : `"chance": 0.7` The item will have 70% chance to be consumed/produced.

# Example

An Item Requirement that will make the recipe consume 50 vanilla cobblestone: 

```json
{
    "type": "custommachinery:item",
    "mode": "input",
    "item": "minecraft:cobblestone",
    "amount": 50
}
```

An Item Requirement that will make the recipe produce 1 vanilla diamond chestplate with 1% chance:

```json
{
    "type": "custommachinery:item",
    "mode": "output",
    "item": "minecraft:diamond_chestplate",
    "amount": 1,
    "chance": 0.01
}
```