The Machine Appearance is what will define the in-game appearance (model/texture/sound) of the machine block and item.

A machine appearance can be defined for each status of the machine : `idle`, `running`, `errored` and `paused` independantly.

```json
"appearance": {
    "idle": {
        "property1": "value",
        "property2": 42
    },
    "running": {
        "property1": "some_value",
        "property2": 23
    },
    "errored": {
        "property1": "another_value",
        "property2": 666
    },
    "paused": {
        "property1": "again_another_value",
        "property2": 56487
    }
}
```

* The `idle` status is considered as the default, if one of the other status is not specified the idle one will be used.
* If the `idle` status is not specified the machine will use the default machine model when idle and for all other **non-specified** status.

If you want the machine appearance to be always the same you can directly put the properties inside the `appearance` block :

```json
"appearance": {
    "property1": "value",
    "property2": 42
}
```

All of the machine appearance properties are optionals and have default values.

# Properties

Machine appearance currently have 5 optional properties :

## block

Define the appearance of the machine block, see [here](https://github.com/Frinn38/Custom-Machinery/wiki/Block)

## item

Define the appearance of the machine item, see [here](https://github.com/Frinn38/Custom-Machinery/wiki/Item-Appearance)

## sound

Define the sound the machine will emmit, see [here](https://github.com/Frinn38/Custom-Machinery/wiki/Sound)

## light

Define the light level the machine will emmit, see [here](https://github.com/Frinn38/Custom-Machinery/wiki/Light)

## color

Define a color that can be used in the custom machine model for elements using tint index of 4 (advanced model stuff)

# Example

```json
"appearance": {
    "block": "minecraft:tnt",
    "sound": "minecraft:block.anvil.place",
    "lightlevel": 10
}
```

The machine whith this machine appearance will have the appearance of a TNT block and when running it will make the sound of an anvil and emmit a light level of 10.