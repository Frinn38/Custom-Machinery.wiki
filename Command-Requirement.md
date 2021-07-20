Command Requirement is used to make the Custom Machine execute commands while crafting.

This requirement doesn't have a mode and will not stop the processing of a recipe even if the command fail.

The command can be executed at the start, at the end or every tick of the crafting process (see the `phase` property below).

The Requirement type of Command Requirement is : `"type": "custommachinery:command"` Put this in the requirement json to define a Command Requirement.

# Properties

Beside the `type` mandatory property the Command Requirement have 2 other mandatory properties and 4 optional properties.

## Command (Mandatory)

Description : A string which represent the command to run, it must have the same syntax as when you run command in the chat (so begin with "/").

Example : `"command": /time set 0` The machine's world time will be set to 0.

## Phase (Mandatory)

Description : A string that define when the command will be executed. Available phases are:

* Starting : The command will be executed at the start of the crafting process after all input requirements have been processed.
* Crafting : The command will be executed each tick of the crafting process.
* Ending : The command will be executed at the end of the crafting process after all output requirements have been processed.

Example : `"phase": "starting"`

## Permission Level (Optional)

Description : An integer that define the permission level the machine can run the command. In vanilla a player have a permission level of 1 and an op player have 4, see [here](https://nodecraft.com/support/games/minecraft/how-to-set-a-player-as-op-admin) for more infos.

Default : 2

Example : `"permissionlevel": 4` (The machine will run the command as an op)

## Log (Optional)

Description : A boolean (true/false) that define if the machine should log the command when executed, if true a system message in the chat, console and logs will be shown. It can be used for debug.

Default : false (No logs, the machine will print a message in the logs only when it fail to execute a command but never in the chat)

Example : `"log": "true"` Will print the command result in the chat/console/logs when executed.

## Chance (Optional)

Description : A double between 0.0 and 1.0 that define the chance of the command to be run.

Default : 1.0 (The command will always be run)

Example : `"chance": 0.7` The command will have 70% chance to be run.

## jei (Optional)

Description : A boolean, if false the requirement will not display in jei, if true it will display as a little green "+" below the recipe.

Default : true (The requirement will display)

Example : `"jei": false` (The requirement will not display)

# Example

A Command Requirement that will spawn a Zombie when the recipe finish with 50% chance: 

```json
{
    "type": "custommachinery:command",
    "command": "/summon minecraft:zombie",
    "phase": "ending",
    "permission": 4,
    "chance": 0.5
}
```