The Reset Gui Element is a button used to reset the machine to it's idle state.

When clicked, the Reset button will stop the current process and put the machine in it's idle state, all already used inputs will be lost.

Reset Elements are defined in json with : `"type": "custommachinery:reset"`.

## Properties

Beside the 3 mandatory properties (type/x/y) and the 3 optional properties (width/height/priority) the Reset Element only have 1 optional property.

### Texture (Optional)

Description : The location of the texture that will be rendered into the GUI. The location must be referenced by : `namespace:path/file.png` The texture loader will search for textures in the `assets/namespace` folder, the .png extension is required or the file will not be found.

Default: `custommachinery:textures/gui/base_reset.png` The default Reset Element texture.

Example : `"texture": "namespace:textures/my_texture.png"` The file `assets/textures/my_texture.png` will be used by the Reset Element.

Note : The texture can be any size, if the texture size is different from the default size the width and height properties of the element will be automatically changed to fit the texture size if not provided. If the width and/or height properties of the element are provided, the texture will be stretched to fit the dimensions of the element (it can render weirdly in that case).

## Example

A basic Reset Gui Element : 

```json
{
    "type": "custommachinery:reset",
    "x": 20,
    "y": 20
}
```

![reset_element](https://github.com/Frinn38/Custom-Machinery/blob/master/wiki/reset_element.png)

