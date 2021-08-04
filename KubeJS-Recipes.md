Custom Machine recipes can be made with KubeJS.

Create a .js file in the `kubejs/server_scripts/` folder (ex: `custom_machine_recipes.js`).

Then inside the .js file you can use the `recipes` kubejs event to get the custom machine recipe builder, pass it the id of the machine you want to make the recipe for and the duration of the recipe (in ticks).

```js
onEvent('recipes', event => {

  event.recipes.custommachinery.custom_machine("namespace:machine_id", duration)

})
```

You can now add various requirements by calling the methods below directly on the custom machine recipe builder.


<details><summary>Items</summary><p>

#### Use one of these methods to add an [Item Requirement](https://github.com/Frinn38/Custom-Machinery/wiki/Item-Requirement) to the recipe.

* The `item` param must be created using `Item.of()` KubeJS method. Example : `Item.of("minecraft:diamond", 42)`
* The `slot` param must be a string corresponding to a slot id defined in a custom machine json [Item Component](https://github.com/Frinn38/Custom-Machinery/wiki/Item-Component) `slot` property.
* The `tag` param must be a string starting with # defining a valid tag id. Example : `"#forge:stone"`
* The `amount` param must be a positive integer.

```js
.requireItem(item)
.requireItem(item, "slot")

.requireItemTag("tag", amount)
.requireItemTag("tag", amount, "slot")

.produceItem(item)
.produceItem(item, "slot")
```
</p></details>

<details><summary>Durability</summary><p>

#### Use one of these methods to add a [Durability Requirement](https://github.com/Frinn38/Custom-Machinery/wiki/Durability-Requirement) to the recipe.

* The `item` param must be created using `Item.of()` KubeJS method. Example : `Item.of("minecraft:diamond", 42)`
* The `slot` param must be a string corresponding to a slot id defined in a custom machine json [Item Component](https://github.com/Frinn38/Custom-Machinery/wiki/Item-Component) `slot` property.
* The `tag` param must be a string starting with # defining a valid tag id. Example : `"#forge:stone"`
* The `amount` param must be a positive integer.

```js
.damageItem(item, amount)
.damageItem(item, amount, "slot")

.damageItemTag("tag", amount)
.damageItemTag("tag", amount, "slot")

.repairItem(item, amount)
.repairItem(item, amount, "slot")

.repairItemTag("tag", amount)
.repairItemTag("tag", amount, "slot")
```
</p></details>

<details><summary>Fluid</summary><p>

#### Use one of these methods to add a [Fluid Requirement](https://github.com/Frinn38/Custom-Machinery/wiki/Fluid-Requirement) to the recipe.

* The `fluid` param must be created using `Fluid.of()` KubeJS method. Example : `Fluid.of("minecraft:water", 1000)`
* The `tank` param must be a string corresponding to a tank id defined in a custom machine json [Fluid Component](https://github.com/Frinn38/Custom-Machinery/wiki/Fluid-Component) `tank` property.
* The `tag` param must be a string starting with # defining a valid tag id. Example : `"#minecraft:water"`
* The `amount` param must be a positive integer.

```js
.requireFluid(fluid)
.requireFluid(fluid, "tank")

.requireFluidTag("tag", amount)
.requireFluidTag("tag", amount, "tank")

.produceFluid(fluid, amount)
.produceFluid(fluid, amount, "tank")

.produceFluidTag("tag", amount)
.produceFluidTag("tag", amount, "tank")

.requireFluidPerTick(fluid)
.requireFluidPerTick(fluid, "tank")

.requireFluidTagPerTick("tag", amount)
.requireFluidTagPerTick("tag", amount, "tank")

.produceFluidPerTick(fluid, amount)
.produceFluidPerTick(fluid, amount, "tank")

.produceFluidTagPerTick("tag", amount)
.produceFluidTagPerTick("tag", amount, "tank")
```
</p></details>

<details><summary>Energy</summary><p>

#### Use one of these methods to add an [Energy Requirement](https://github.com/Frinn38/Custom-Machinery/wiki/Energy-Requirement) to the recipe.

* The `amount` param must be a positive integer.

```js
.requireEnergy(amount)

.requireEnergyPerTick(amount)

.produceEnergy(amount)

.produceEnergyPerTick(amount)
```
</p></details>

<details><summary>Time</summary><p>

#### Use one of these methods to add a [Time Requirement](https://github.com/Frinn38/Custom-Machinery/wiki/Time-Requirement) to the recipe.

* The `time` param must be a string or an array of strings. Look at the time requirement wiki page to know what to put here.

```js
.requireTime("time")

.requireTime(["time1", "time2", "etc..."])
```
</p></details>

<details><summary>Position</summary><p>

#### Use one of these methods to add a [Position Requirement](https://github.com/Frinn38/Custom-Machinery/wiki/Position-Requirement) to the recipe.

* The `position` param must be a string or an array of strings. Look at the position requirement wiki page to know what to put here.
* The `biome` param must be a string defining a valid biome id. Example : `minecraft:ocean`
* The `dimension` param must be a string defining a valid dimension id. Example : `minecraft:overworld`

```js
.requirePosition("position")
.requirePosition(["position1", "position2", "etc..."])

.biomeWhitelist("biome")
.biomeWhitelist(["biome1", "biome2", "etc..."])

.biomeBlacklist("biome")
.biomeBlacklist(["biome1", "biome2", "etc..."])

.dimensionWhitelist("dimension")
.dimensionWhitelist(["dimension1", "dimension2", "etc..."])
```
</p></details>