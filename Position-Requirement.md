Position Requirement is used to make the Custom Machine Recipe work only in some positions of the world.

The Position Requirement is an **input only** requirement, meaning that you don't have to define the "mode" property. It is used only to restrict or allow the usage of a recipe at certains positions of the world.

The Requirement type of Position Requirement is : `"type": "custommachinery:position"` Put this in the requirement json to define a Position Requirement.

# Properties

Beside the "type" mandatory property the Position Requirement have 2 optional properties.

## positions (Optional)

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

A Position Requirement that will allow the recipe to run only if the machine is higher than the 128 y layer : 

```json
{
    "type": "custommachinery:position",
    "positions": ["y>>128"]
}
```
