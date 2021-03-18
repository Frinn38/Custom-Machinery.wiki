Energy Requirement is used to define energy inputs and outputs for a Custom Machine Recipe.

To use it you just need to provide the amount of energy (Forge Energy aka FE) you want the recipe to consume/produce.

This requirement is available in both `input` and `output` modes.

In input mode : When starting to craft the recipe, the machine will consume the specified amount of energy from the machine Energy Component.

In output mode : When starting to craft the recipe, the machine will produce the specified amount of energy and put it in the machine Energy Component.

The Requirement type of Energy Requirement is : `"type": "custommachinery:energy"` Put this in the requirement json to define an Energy Requirement.

## Properties

Beside the 2 common mandatory properties ("type" and "mode") the Energy Requirement only have 1 other mandatory property.

### Amount (Mandatory)

Description : An integer value that define the amount of energy the recipe will consume/produce. It can be any positive number but remember that the machine Energy Component must be able to store at least this amount of energy.

Example : `"amount": 1000` The recipe will consume/produce 1000FE.

## Example

An Energy Requirement that will make the recipe produce 2672FE : 

```json
{
    "type": "custommachinery:energy",
    "mode": "output",
    "amount": 2672
}
```