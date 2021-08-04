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

* The `item` param must be created using `Item.of()` KubeJS method.
* The `slot_id` and `tag` params must be a string.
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

* The `item` param must be created using `Item.of()` KubeJS method.
* The `slot_id` and `tag` params must be a string.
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