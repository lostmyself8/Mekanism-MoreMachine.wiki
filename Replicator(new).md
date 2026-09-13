After 1.21.1-1.4.0, it was changed to use datapack to modify recipes, and many recipes were also built-in.

Create a datapack in the following format:

```
replicator_recipes/
├── pack.mcmeta
└── data/
    └── mekmm/
        └── data_maps/
            ├── item/
            │   └── item_replicator.json
            ├── fluid/
            │   └── fluid_replicator.json
            └── mekanism/
                └── chemical/
                    └── chemical_replicator.json
```

The approximate format of each file is as follows, which can be modified accordingly:

Item Replicator:
```
{
  "values": {
    "minecraft:diamond": {
      "uu_amount": 100
    },
    "minecraft:netherite_ingot": {
      "uu_amount": 1000
    },
    "#c:ores": {
      "uu_amount": 50
    }
  }
}
```
Fluid Replicator:
```
{
  "values": {
    "minecraft:water": {
      "input_amount": 1000,
      "uu_amount": 10,
      "output_amount": 1000
    },
    "minecraft:lava": {
      "input_amount": 1000,
      "uu_amount": 20,
      "output_amount": 1000
    },
    "#c:water": {
      "input_amount": 1000,
      "uu_amount": 10,
      "output_amount": 1000
    }
  }
}
```
Chemical Replicator:
```
{
  "values": {
    "mekanism:oxygen": {
      "input_amount": 1000,
      "uu_amount": 10,
      "output_amount": 1000
    },
    "mekanism:fissile_fuel": {
      "input_amount": 1,
      "uu_amount": 100,
      "output_amount": 100
    }
  }
}
```