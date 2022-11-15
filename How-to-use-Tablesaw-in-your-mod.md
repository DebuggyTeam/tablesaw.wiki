# With JSON

Make your tablesaw recipes in `src/main/resources/data/<modid>/custom_recipes/tablesaw`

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

# With Gradle (rough draft)
Tablesaw uses the Modrinth Maven, so if you are not sure on how to use the maven, [read here](https://docs.modrinth.com/docs/tutorials/maven/).

In `build.gradle` add:
```
dependencies {
    // Your other dependencies for your project

    modImplementation "maven.modrinth:tablesaw:<versionID>"
}
```
Note: You can get [version IDs here](https://modrinth.com/mod/tablesaw/versions).