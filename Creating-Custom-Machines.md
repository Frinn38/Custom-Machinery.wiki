## The json file

Custom Machines jsons should be located in `datapacks/(my_datapack)/data/(some_namespace)/machines/(my_machine).json`

**The machine name should be all lowercase with no spaces or any other characters than letters and numbers but you can use "_" or "/"**

Each machines loaded in the game should have a different ID, in the example above the machine Id is : `namespace:my_machine`

You can put any number of machines under the same namespace or separate them.

You can also use subfolders like : `datapacks/(my_datapack)/data/(some_namespace)/machines/tier1/(my_machine).json` so the machine ID will be `namespace:tier1/my_machine`

Just remember that all the machines jsons should be under the machines folder.^

## Machine properties

The machine json has 2 mandatory properties and 5 optional properties.

### Mandatory properties

<details><summary>Name</summary><p>

### Name : `name`

### Description : 
The name of the machine, not to be confused with the ID of the machine (which is the path to the machine json).
It will be the name of both the machine item and the jei category for this machine recipes.
It will also be displayed in The One Probe when the player is pointing the machine block.
The specified name must be a string, any characters are allowed (as long as minecraft can parse it), it can also be a lang key or a Text Component to add more customization options.

### Examples : 

```json5
//Raw string
"name": "My cool machine"

//Lang key
"name": "machine.example.cool"

//Text component
"name": {
    "text": "My cool machine",
    "color": "red"
}
```
</p></details>

[Appearance](https://github.com/Frinn38/Custom-Machinery/wiki/Machine-Appearance)

### Optional properties

[Components](https://github.com/Frinn38/Custom-Machinery/wiki/Machine-Components)

[Gui](https://github.com/Frinn38/Custom-Machinery/wiki/Machine-GUI)

[Jei](https://github.com/Frinn38/Custom-Machinery/wiki/JEI-Recipe-GUI)

[Catalysts](https://github.com/Frinn38/Custom-Machinery/wiki/Catalysts)