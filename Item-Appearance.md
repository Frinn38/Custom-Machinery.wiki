## (Not Implemented Yet) Currently the Item will have the same appearance as the block and that can't be changed !

By default the machine item will have the same appearance that the machine block, you can change it by using the Item Property.

Using the Item Property you can set the item to use any texture loaded in the game as the machine item texture.

The texture should be a PNG file, ideally a square picture 16px wide but any size can be used (note that larger sizes can and will impact performances and render weirdly)

The texture must be loaded in-game using either a ResourcePack or a Resource Loader mod like Open Loader.

Example : A texture located in `assets/my_mod/textures/machine/my_machine_item.png` should be defined as `my_mod:my_machine_item`, the texture loader will search for files in the `textures` folder and it's subfolders and will also add the `.png` at the end of the location so you don't have to.

The property must be defined as such : `"item": "namespace:texture_location"`

## Notes

If no Item property is set the item will just use the machine block appearance.