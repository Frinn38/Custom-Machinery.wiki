Machine Components are what allow the machine to use the differents systems the game provide.

There is actually 3 Machine Components such as `custommachinery:item`, `custommachinery:fluid` and `custommachinery:energy`.

These components must be defined in the machine json, there is no limit to how many components you can add.

Example : 

`"components": [
    {
        //First component
    },
    {
        //Second component
    }
]`

Machine Components are optional, if you don't want it just don't put it in the machine json.

Each component have various properties that must be defined in json but all components must have a `type` property that define the type of component you want to use here.