There are 3 ways of defining the Custom Machine block Appearance : 
* Block : mimic the default state of another block (Vanilla or Modded)
* Blockstate : mimic a specific state of another block (Vanilla or Modded)
* Model : use a custom model added by a resourcepack

These properties are optional and if no one is specified in the Machine Appearance block of the Custom Machine Json the default texture will be used for the machine.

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

The model MUST be located in `assets/namespace/models/machine` any other model location such as `assets/namespace/models/block` may not work.

Example : A model located in `assets/namespace/models/machine/my_machine.json` must be defined as `namespace:machine/my_machine`, the model loader will search for files in the `models` folder and it's subfolders and will also add the `.json` so you don't have to.

The property must be defined as such : `"model": "namespace:model_location"`

## Notes

All of the above properties are optionals but the Machine Appearance can use only one of block/blockstate/model property, the priority order is : 

`Blockstate > Block > Model` so the machine will first try to use the blockstate then the block then the model property.

Setting more of one of those three properties is pointless but if you really want to but don't want to have the above priority you can use a Type property to set which property you want the machine to use : `"type": "block"` will make the machine use the block property even if the blockstate one is set.

If neither of those three properties are set the appearance will be the default custom machine model and textures.

If you use a custom minecraft json model for your machine you can color some faces using the `tintIndex` property (inside the json model). 

Available `tintIndex` values are: 
* 1 : color the face using the biome water color
* 2 : color the face using the biome grass color
* 3 : color the face using the biome foliage color
* 4 : color the face using the Machine Appearance color property value

If you don't specify a tintIndex in the json model the face will use it's texture and not color it.