You'd add new recipes to Tablesaw via a tablesaw recipe datapack.

Make your datapack in `src/main/resources/data/<modid>/custom_recipes/tablesaw`

Example of adding a 1:1 recipe:
```
{
    "input": "minecraft:oak_planks",
    "result": "minecraft:oak_button"
}
```

Example of adding a recipe that takes more than one item and outputs more than one item:
```
{
    "input": {
        "item": "minecraft:oak_planks",
        "count": 3
    },
    "result": {
        "item": "minecraft:oak_stairs",
        "count": 2
    }
}
```