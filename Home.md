### Welcome to the Mekanism:MoreMachine wiki!

Here I will tell you the recipe format for these machines.

Since KubeJs and Crt have not yet been adapted, you can only add your own recipes using the most primitive methods ( e.g. kubejs custom ).

#### Add recipes using kubejs:
```javascript
ServerEvents.recipes(event => {
    event.custom(
        {
            "type": "mekmm:stamper",
            "input": {
                "count": 1,
    		   "tag": "c:ingots/copper"
            },
            "mold": {
                "item": "immersiveengineering:mold_plate"
            },
            "output": {
                "count": 1,
                "id": "immersiveengineering:plate_copper"
            }
        }
    )
}
```
Of course, some special methods can also be used, which can be referred to [here](https://github.com/lostmyself8/Mekanism-MoreMachine/wiki/Kubejs) for details