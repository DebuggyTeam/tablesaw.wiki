# With JSON

In `src/main/resources/data/<modid>/custom_recipes/tablesaw`, add the following for registering a 1:1 recipe.
```json
{
    "input": "minecraft:oak_planks",
    "result": "minecraft:oak_button"
}
```

In `src/main/resources/data/<modid>/custom_recipes/tablesaw`, add the following for registering a recipe that takes more than one item and outputs more than one item.
```json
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

# With Gradle
Tablesaw uses the Modrinth Maven, so if you are not sure on how to use the maven, [read here](https://docs.modrinth.com/docs/tutorials/maven/).

In `build.gradle` add:
```
dependencies {
    // Your other dependencies for your project

    modImplementation "maven.modrinth:tablesaw:<versionID>"
}
```
Note: You can get [version IDs here](https://modrinth.com/mod/tablesaw/versions).

In `quilt.mod.json`, add
```json
"entrypoints": {
    "init": "com.example.<modID>.ExampleMod",
    "tablesaw": "com.example.<modID>.TableSawImplementation"
}
```

In `src/main/java/com/example/<modID>/`, add a java file named `TableSawIntegration`and populate it with the following:
```java
public class TableSawIntegration implements TableSawCompat {
    @Override
    public void run(TableSawAPI api) {
        // This is how you'd add Tablesaw recipes.
        api.registerTableSawRecipe(item, itemCount, itemStack);
        // This is helpful for ensuring your recipes are actually loaded.
        LOGGER.info("Someone ate a debuggy block today");
    }
}
```