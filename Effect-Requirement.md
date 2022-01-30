## Description

Effect Requirement is used to make the Custom Machine give effects to entities.

This requirement doesn't have a mode and will never stop the processing of a recipe.

The effect can be given every tick or only at the end of the crafting process (see the `finish` property below).

The requirement type of effect requirement is : `"custommachinery:effect"`.

## Properties

The effect requirement have 4 mandatory properties and 3 optional properties.

### Mandatory properties

<details><summary>Type</summary><p>

```json
"type": "custommachinery:effect"
```
</p></details>

<details><summary>Effect</summary><p>

### Name : `effect`

### Description : 
An effect ID, it can be any registered effect modded or vanilla.  
The effect ID must be defined by `nemaspace:id` like `minecraft:levitation` for example.

### Example : 
```json
"effect": "minecraft:strength"
```
The requirement will apply a vanilla Strength effect.
</p></details>

<details><summary>Time</summary><p>

### Name : `time`

### Description : 
A positive integer that define the duration in ticks of the effect.

### Example : 
```json
"time": 100
```
The effect duration will be 100 ticks -> 5 seconds.
</p></details>

<details><summary>Radius</summary><p>

### Name : `radius`

### Description : 
A positive integer that define the radius around the machine where the effect will be applied.  
The radius is in block size and is a circle.

### Example : 
```json
"radius": 10
```
The effect will be applied in all entities whithin 10 blocks of the machine.
</p></details>

### Optional properties

<details><summary>Level</summary><p>

### Name : `level`

### Description : 
A positive integer that define level of the effect, vanilla hardcode the effect level limit at 255.

### Default : 
```json
"level": 1
```
The effect will be applied at level 1.

### Example : 
```json
"level": 4
```
The effect will be applied at level 4.
</p></details>

<details><summary>Filter</summary><p>

### Name : `filter`

### Description : 
An array of entity ID that can have the effect applied.  
Any registered entity ID can be used here and must be specified in the format `namespace:id` like `minecraft:zombie` for example.

### Default : 
Empty, any entity can have the effect applied.

### Example : 
```json
"filter": ["minecraft:zombie", "minecraft:villager"]
```
The effect will only be given to vanilla zombies and villagers.  
The `[]` are not required if only one entity ID is specified.
</p></details>

<details><summary>Finish</summary><p>

### Name : `finish`

### Description : 
A boolean, if true the effect will only be applied at the end of the crafting process, if false the effect will be applied each tick while the machine is running.

Default : 
```json
"finish": false
```
The effect is applied each tick of the crafting process.

### Example : 
```json
"finish": true
```
The effect is applied only once, at the end of the crafting process.
</p></details>

## Example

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