Custom Machines support light emission, to make your machine emit light you will need to define 2 properties in the Machine Appearance block of your Custom Machine Json.

* LightMode : define when the machine should emit light
* LightLevel : the actual light level the machine will be emitting on a scale from 0 to 15 (this is from vanilla)

If none of those properties is defined the machine will never emit light.

## LightMode (Optional)

Description : Define when the machine will emit light. Valid values are : `always`, `never`, `idle`, `running` and `errored`. 
* Always : The machine will always emit light.
* Never : The machine will never emit light.
* Idle : The machine will emit light only when idle.
* Running : The machine will emit light only when running (aka crafting).
* Errored : The Machine will emit light only when errored.

Default : Never

Example :
```json
"lightmode": "running"
```

## LightLevel (Optional)

Description : Define the light the mahine will be emitting, note that the light level will only be applied if the `lightmode` property is matched. The light level must be an integer between 0 and 15 (defined by vanilla, a torch emit 14 and a redstone torch 7 for example).

Default : 0

Example : 
```json
"lightlevel": 15
```