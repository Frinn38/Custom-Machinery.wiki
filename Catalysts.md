The machine json have a `catalysts` property, used to tell jei that other machines can craft the same recipes that this machine.

This is only used for display and navigating through the jei recipe gui.

The machines must be specified by their ID, a machine json located in `data/mymod/machines/mymachine.json` will have an ID of `mymod:mymachine`.

The `catalysts` can be 1 machine ID or an array.

The machine current machine is already specified by default, you don't need to put it again in that list.

### Example

Add the folowing property to the Power Crusher in the test datapack, now when checking a Power Crusher recipe jei will also display the Stone Generator and Magic Spawner at the left of the GUI.

```json
{
    "catalysts": ["custommachinery:magic_spawner", "custommachinery:stone_generator"]
}
```

![example](https://github.com/Frinn38/Custom-Machinery/blob/1.16.5/wiki/catalysts.png)