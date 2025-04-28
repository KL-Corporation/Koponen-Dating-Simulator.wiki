# Getting Familiar With Koponen Engine™
TODO

# Custom Units
## Custom Tiles
TODO

## Custom Items
TODO

## Custom Teleports
TODO

## Limitations
TODO (cannot handle interactivity, etc.)

# Overriding Existing Textures
TODO

# Custom Built-in Maps
You can add built-in maps to KDS by placing your map files inside the `Assets/Maps/Campaign` directory. The directory name should be in the format `map<index>` with the index formatted to exactly two numbers, i.e. `map07`. You must modify the `Assets/GameData.kdf` file to match the changes you've made to the built-in maps. Under the GameData's `Campaign` section there are two variables:

`officialLevelCount` controls how many levels from the start the player can navigate to using the level end screen's `Next Level` button. For example, with `"officialLevelCount": 9`, the player can press `Next Level` button from levels 1-9, but must navigate to the main menu to select level 10, 11, ...

`totalLevelCount` controls how many built-in levels there are in the game in total. For example, with `"totalLevelCount": 15`, the player can navigate from level 1 up to level 15 in the main menu.

These variables do not affect custom maps which can always be accessed regardless of the values set in `officialLevelCount` and `totalLevelCount`.

# Packaging Your Mod
Since your custom build data, textures, etc. are distributed in different parts of the app, there is no way to bundle them efficiently into a mod package. Thus, we recommend that you package all of KDS in its entirety and distribute it bundled with your mod instead. To improve the end-users' experience, you can include your custom maps as your mod's [built-in maps](#custom-built-in-maps). This cuts down on the installation work the user has to do, as they do not need to also import all of your custom maps after installing the mod.