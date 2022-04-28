### Context is the object provided in the function requirement using the KubeJS integration.

It contains various methods for interacting with the machine.

## Methods

<details><summary>Get the remaining crafting time</summary><p>

### Name : `remainingTime`

### Description : 
Return a decimal value that represent the time in ticks before the end of the current recipe process.  
This value does not take into account any speed modifiers applied to the machine.

### Example

```js
.requireFunctionEachTick(ctx => {
		var time = ctx.remainingTime;
                //Use time here
	})
```
</p></details>

<details><summary>Get the machine as a tile entity</summary><p>

### Name : `tile`

### Description : 
Return a TileEntity, you can use it to get various informations about the machine (couldn't find KubeJS docs for that one sorry).

### Example

```js
.requireFunctionEachTick(ctx => {
		var tile = ctx.tile;
                //Use tile here
	})
```
</p></details>

<details><summary>Get the machine as a custom machine</summary><p>

### Name : `machine`

### Description : 
Return a [Custom Machine](https://github.com/Frinn38/Custom-Machinery/wiki/JS-Machine), you can use it to check, input and output energy, fluids and items from/to the machine.

### Example

```js
.requireFunctionEachTick(ctx => {
		var machine = ctx.machine;
                //Use machine here
	})
```
</p></details>