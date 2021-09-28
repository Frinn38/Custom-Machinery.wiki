## The json file

Custom Machines jsons should be located in `datapacks/(my_datapack)/data/(some_namespace)/machines/(my_machine).json`

**The machine name should be all lowercase with no spaces or any other characters than letters and numbers but you can use "_" or "/"**

Each machines loaded in the game should have a different ID, in the example above the machine Id is : `namespace:my_machine`

You can put any number of machines under the same namespace or separate them.

You can also use subfolders like : `datapacks/(my_datapack)/data/(some_namespace)/machines/tier1/(my_machine).json` so the machine ID will be `namespace:tier1/my_machine`

Just remember that all the machines jsons should be under the machines folder.

## The machine name

Each machines should have a name, this name will be the in game name for the machine item and block. 

It can be any String or a lang file key if you want to support differents languages.

The machine name is defined in the machine json like this : `"name": "My Machine"`

Just put that in the machine json and the machine name, displayed in the item tooltip, in Jei and The One Probe will be `My Machine`.

You can also use a Minecraft Json Text instead, to enable advanced formatting and coloring options.

Example:
```json
"name": {
    "text": "My Machine",
    "color": "red"
}
```
To color the machine name in red.

Available formatting options are:
* bold (true/false)
* italic (true/false)
* underlined (true/false)
* strikethrough (true/false)
* obfuscated (true/false)
* color ("color_name" or #1515645 some integer value)
* font (custom font renderer id)