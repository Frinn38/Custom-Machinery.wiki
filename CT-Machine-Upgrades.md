Custom Machine upgrades can be made with Crafttweaker.

Create a .zs file in the script folder (ex: custom_machine_upgrades.zs) and look at the example below to see all the available methods to create a Custom Machine upgrade with Crafttweaker.

If you're not familiar about custom machine upgrades see [the wiki page](https://github.com/Frinn38/Custom-Machinery/wiki/Machine-Upgrade-Items).

## Creating custom machine upgrade with Crafttweaker

```java
//Create the upgrade builder and give it the item that will act as upgrade and the max amount of this upgrade that can be used in a machine.
mods.custommachinery.CMUpgradeBuilder.create(Item item, @Optional(64) int maxAmount)
//Add a machine that will accept this upgrade, the machine ID must be "namespace:id" like "custommachinery:my_machine" if the json is located in (my_datapack)/data/custommachinery/machines/my_machine.json
.machine(String machineID)
//Add a modifier with mode input and operation addition
.addInput(CTRequirementType type, double value, @Optional("") String target, @Optional(1.0) double chance)
//Add a modifier with mode input and operation multiplication
.mulInput(CTRequirementType type, double value, @Optional("") String target, @Optional(1.0) double chance)
//Add a modifier with mode output and operation addition
.addOutput(CTRequirementType type, double value, @Optional("") String target, @Optional(1.0) double chance)
//Add a modifier with mode output and operation multiplication
.mulOutput(CTRequirementType type, double value, @Optional("") String target, @Optional(1.0) double chance)
//Finish (don't forget the semicolon ';')
.build();
```