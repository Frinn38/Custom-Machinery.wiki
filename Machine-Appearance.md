The Machine Appearance is what will define the in-game appearance (model/texture/sound) of the machine block and item.

Each machine **should** have a Machine Appearance defined in their json like this : 

```json
"appearance": {
    "property1": "value",
    "property2": 666
}
```

All of the machine appearance properties are optionals.
If you don't put any properties in the appearance the machine will still load and use a wonderful pink and black texture for the block and the item.

## Example

```json
"appearance": {
    "block": "minecraft:tnt",
    "sound": "minecraft:block.anvil.place",
    "lightmode": "running",
    "lightlevel": 10
}
```

The machine whith this machine appearance will have the appearance of a TNT block and when running it will make the sound of an anvil and emmit a light level of 10.