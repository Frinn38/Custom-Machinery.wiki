The Machine Appearance is what will define the in-game appearance (model/texture/sound) of the machine block and item.

Each machine **should** have a Machine Appearance defined in their json like this : 

`"appearance": {
    //Put appearance properties here
}`

All of the machine appearance properties are optionals.
If you don't put any properties in the appearance the machine will still load and use a wonderful pink and black texture for the block and the item.

## Block

The Block property will mimic the appearance of any existing block registered in the game.

The block must be referenced with it's registry name like `minecraft:stone` or `mekanism:copper_block` for example.

The property is defined as such : `"block": "the_block_registry_name"`

Note : the block property will only mimic the default variant of the block, for using a specific variant of a block see the **BlockState Property**

## BlockState

The BlockState property will mimic the appearance of a specific block variant.

The blockstate is referenced by the block registry name followed by all the block variants the block have and their values like : `minecraft:furnace#facing=south,lit=true`

With the example above the machine will have the appearance of a lit furnace facing south direction (with the Block property you will always have a unlit, north oriented furnace as it's the default furnace variant).

The property is defined as such : `"blockstate": "the_block_registry_name#variant1=value,variant2=value,variant3=value..."`

Tips : you can see all of one block properties in-game when you focus the block whith F3 screen enabled (it's on the right under Targeted block).

## Model

If you don't want to mimic an existing block you can use the Model Property to point a custom model that the machine will use.

The model must be a Minecraft type json model, if you are not familiar with this type of model see the [Wiki](https://minecraft.gamepedia.com/Model) (note : you need only the model and texture file but not the blockstates file)

The model must be loaded in-game using either a ResourcePack or a Resource Loader mod like Open Loader.

Example : A model located in `assets/my_mod/models/machine/my_machine.json` must be defined as `my_mod:machine/my_machine`, the model loader will search for files in the `models` folder and it's subfolders and will also add the `.json` so you don't have to.

The property must be defined as such : `"model": "namespace:model_location"`

## Item (Not Implemented Yet)

By default the machine item will have the same appearance that the machine block, you can change it by using the Item Property.

Using the Item Property you can set the item to use any texture loaded in the game as the machine item texture.

The texture should be a PNG file, ideally a square picture 16px wide but any size can be used (note that larger sizes can and will impact performances and render weirdly)

The texture must be loaded in-game using either a ResourcePack or a Resource Loader mod like Open Loader.

Example : A texture located in `assets/my_mod/textures/machine/my_machine_item.png` should be defined as `my_mod:my_machine_item`, the texture loader will search for files in the `textures` folder and it's subfolders and will also add the `.png` at the end of the location so you don't have to.

The property must be defined as such : `"item": "namespace:texture_location"`

## Sound

You can also define a running sound for your machine. The sound will be played endlessly while the machine is running.

The sound must be a OGG file and must be loaded in-game. Sounds are differents than models and textures and must be registered to be usable so for using custom sounds you will have either to use a mod that let you add sounds to the game or replace an existing sound with a resource pack and use it's name in the property.

The property must be defined as such : `"sound": "namespace:sound_location"`

## Notes

All of the above properties are optionals but the Machine Appearance can use only one of block/blockstate/model property, the priority order is : 

`Blockstate > Block > Model` so the machine will first try to use the blockstate then the block then the model property.

Setting more of one of those three properties is pointless but if you really want to but don't want to have the above priority you can use a Type property to set which property you want the machine to use : `"type": "block"` will make the machine use the block property even if the blockstate one is set.

If neither of those three properties are set the appearance will be a pink and black cube.

If no Item property is set the item will just use the machine block appearance.

If no sound property is set the machine will just make no sound while running.

## Example

`"appearance": {
    "block": "minecraft:tnt",
    "sound": "minecraft:block.anvil.place"
}`

The machine whith this machine appearance will have the appearance of a TNT block and make the sound of an anvil when running.