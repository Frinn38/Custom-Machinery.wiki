Custom Machine recipes can be made with Crafttweaker.

Create a .zs file in the script folder (ex: `custom_machine_recipes.zs`) and look at the example below to see all the available methods to create a Custom Machine recipe with Crafttweaker.

## Creating Custom Machine recipe with Zenscript:

```java
//Create the recipe builder and give it the machine ID and the recipe time
mods.custommachinery.CMRecipeBuilder.create(String machineID, int time)
//Add Energy input
.requireEnergy(int amount, @Optional(1.0) double chance)
//Add Energy output
.produceEnergy(int amount, @Optional(1.0) double chance)
//Add Energy per tick input
.requireEnergyPerTick(int amount, @Optional(1.0) double chance)
//Add Energy per tick output
.produceEnergyPerTick(int amount, @Optional(1.0) double chance)
//Add Fluid input
.requireFluid(Fluid fluid, int amount, @Optional(1.0) double chance, @Optional("") String tank)
//Add Fluid tag input
.requireFluid(Tag<Fluid> tag, int amount, @Optional(1.0) double chance, @Optional("") String tank)
//Add Fluid output
.produceFluid(Fluid fluid, int amount, @Optional(1.0) double chance, @Optional("") String tank)
//Add Fluid per tick input
.requireFluidPerTick(Fluid fluid, int amount, @Optional(1.0) double chance, @Optional("") String tank)
//Add Fluid per tick tag input
.requireFluidPerTick(Tag<Fluid> tag, int amount, @Optional(1.0) double chance, @Optional("") String tank)
//Add Fluid per tick output
.produceFluidPerTick(Fluid fluid, int amount, @Optional(1.0) double chance, @Optional("") String tank)
//Add Item input
.requireItem(Item item, int amount, @Optional(1.0) double chance, @Optional("") String slotID)
//Add Item tag input
.requireItem(Tag<Item> tag, int amount, @Optional(1.0) double chance, @Optional("") String slotID)
//Add Item output
.produceItem(Item item, int amount, @Optional(1.0) double chance, Optional("") String slotID)
//Consume Item durability
.damageItem(Item item, int amount, @Optional(1.0) double chance, @Optional("") String slotID)
//Consume Item durability (using tag)
.damageItem(Tag<Item> tag, int amount, @Optional(1.0) double chance, @Optional("") String slotID)
//Repair item durability
.repairItem(Item item, int amount, @Optional(1.0) double chance, @Optional("") String slotID)
//Add multiples Time Requirements (https://github.com/Frinn38/Custom-Machinery/wiki/Time-Requirement)
.requireTimes(String[] times)
//Add a single Time Requirement (https://github.com/Frinn38/Custom-Machinery/wiki/Time-Requirement)
.requireTime(String time)
//Add multiples Position Requirements (https://github.com/Frinn38/Custom-Machinery/wiki/Position-Requirement#positions-optional)
.requirePositions(String[] positions)
//Add a single Position Requirement (https://github.com/Frinn38/Custom-Machinery/wiki/Position-Requirement#positions-optional)
.requirePosition(String position)
//Add multiples biome requirements
.requireBiomes(Biome[] biomes, @Optional(false) boolean blacklist)
//Add a single biome requirement
.requireBiome(Biome biome, @Optional(false) boolean blacklist)
//Add multiples dimension requirements
.requireDimensions(String[] dimensionIDs, @Optional(false) boolean blacklist)
//Add a single dimension requirement
.requireDimension(String dimensionID, @Optional(false) boolean blacklist)
//Add a fuel requirement
.requireFuel()
//Add a command to run when the crafting process start
.runCommandOnStart(String command, @Optional(2) int permissionLevel, @Optional(false) boolean log, @Optional(1.0) double chance)
//Add a command to run each ticks of the crafting process
.runCommandEachTick(String command, @Optional(2) int permissionLevel, @Optional(false) boolean log, @Optional(1.0) double chance)
//Add a command to run when the crafting process end
.runCommandOnEnd(String command, @Optional(2) int permissionLevel, @Optional(false) boolean log, @Optional(1.0) double chance)
//Give an effect when the recipe is finished
.giveEffectAtEnd(Effect effect, int time, int radius, @Optional(1) int level, @Optional([]) Entity[] whitelist)
//Give an effect each tick the recipe is processing
.giveEffectEachTick(Effect effect, int time, int radius, @Optional(1) int level, @Optional([]) Entity[] whitelist)
//Add a weather requirement
.requireWeather(String weatherType, @Optional(true) boolean onMachine)
//Requires a redstone signal
.requireRedstone(int power, @Optional(">=") String comparator)
//Require an amount of entities in radius to process the recipe
.requireEntities(int amount, int radius, @Optional([]) Entity[] filter, @Optional(true) boolean whitelist, @Optional(true) boolean jeiVisible)
//Require an amount of entity life points in radius to process the recipe
.requireEntitiesHealth(int amount, int radius, @Optional([]) Entity[] filter, @Optional(true) boolean whitelist, @Optional(true) boolean jeiVisible)
//Require an amount of entities and kill them on start
.requireEntitiesKill(int amount, int radius, @Optional([]) Entity[] filter, @Optional(true) boolean whitelist, @Optional(true) boolean jeiVisible)
//Require an amount of entity life points and consume them on start
.requireEntitiesConsumeHealth(int amount, int radius, @Optional([]) Entity[] filter, @Optional(true) boolean whitelist, @Optional(true) boolean jeiVisible)
//Kill an amount of entities on finish
.killEntities(int amount, int radius, @Optional([]) Entity[] filter, @Optional(true) boolean whitelist, @Optional(true) boolean jeiVisible)
//Consume an amount of entity life points on finish
.consumeEntitiesHealth(int amount, int radius, @Optional([]) Entity[] filter, @Optional(true) boolean whitelist, @Optional(true) boolean jeiVisible)
//Require a specific sky light level
.requireSkyLight(int level, @Optional(">=") String comparator)
//Require a specific block light level
.requireBlockLight(int level, @Optional(">=") String comparator)
//Check for a specific block in a box
.requireBlock(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(">=") String comparator, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Place some blocks when the recipe start (replace air block by the specified block)
.placeBlockOnStart(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Replace some blocks when the recipe start (break any block and replace it by the specified block)
.breakAndPlaceBlockOnStart(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Replace some blocks when the recipe start (destroy any block and replace it by the specified block)
.destroyAndPlaceBlockOnStart(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Place some blocks when the recipe end (replace air block by the specified block)
.placeBlockOnEnd(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Replace some blocks when the recipe end (break any block and replace it by the specified block)
.breakAndPlaceBlockOnEnd(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Replace some blocks when the recipe end (destroy any block and replace it by the specified block)
.destroyAndPlaceBlockOnEnd(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Break some block when the recipe start (and drop it)
.breakBlockOnStart(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Destroy some block when the recipe start (destroy the drops)
.destroyBlockOnStart(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Break some block when the recipe end (and drop it)
.breakBlockOnEnd(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Destroy some block when the recipe end (destroy the drops)
.destroyBlockOnEnd(Block block, int left, int bottom, int front, int right, int top, int back, @Optional(1) int amount, @Optional(0.0) double delay, @Optional(true) jeiVisible)
//Build the recipe and give it a name
.build(String name);
```

## Zenscript syntax

* All parameters with `@Optional()` in front of it can be omitted, the default value (value inside '()') will be used instead.
* If a method have several @Optional parameters and you want to specify one, all before that one must also be specified.  
(Example : `.requireItem(<minecraft:diamond>, 5, "input1")` is invalid because the `@Optional double chance` parameter must also be specified.
* Item is specified with: `<item:namespace:item_id>` ex: `<item:minecraft:diamond>`
* Block is specified with: `<block:namespace:block_id>` ex: `<block:minecraft:stone>`
* Fluid is specified with: `<fluid:namespace:fluid_id>` ex: `<fluid:minecraft:lava>`
* Tag<Type> is specified with: `<tag:type:namespace:tag_id>` ex: `<tag:item:forge:ingots/copper>`
* Biome is specified with: `<biome:namespace:biome_id>` ex: `<biome:minecraft:desert>`
* Dimension IDs are specified with: `"namespace:dimension_id"` ex: `"minecraft:overworld"`
* Effect is specified with: `<effect:namespace:effect_id>` ex: `<effect:minecraft:levitation>`
* Entity is specified with `<entitytype:namespace:entity_id>` ex: `<entitytype:minecraft:blaze>`