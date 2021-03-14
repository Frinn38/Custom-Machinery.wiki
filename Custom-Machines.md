# Creating Custom Machines with json

## The json file

Custom Machines jsons should be located in `(your_datapack)/data/(namespace)/machines/my_machine.json`

**The machine name should be all lowercase with no spaces or any other characters than letters and numbers but you can use "_" or "/"**

Each machines loaded in the game should have a different ID, in the example above the machine Id is : `namespace:my_machine`

You can put any number of machines under the same namespace or separate them.

You can also use subfolders like : `(your_datapack)/data/(namespace)/machines/tier1/my_machine.json` so the machine ID will be `namespace:tier1/my_machine`

Just remember that all the machines jsons should be under the machines folder.

## The machine name

Each machines should have a name, this name will be the in game name for the machine item and block. 

It can be any String or a lang file key if you want to support diferents languages.

The name defined in the machine json like this : `"name": "My Machine"`

Just put that in the machine json.