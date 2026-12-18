# Getting Started

## Installing Tools
KDS map mods are built using KDS Level Builder. You can download it through NLauncher or build from source.

<details>
<summary><b>Install Through NLauncher</b></summary>

Navigate to the [KDS Level Builder store page](https://nalstudio.github.io/NLauncher/store/kds-level-builder):
1. Press `Install`
2. Choose `Manual Install`
3. You will see a warning, press `I Know What I'm Doing!`:

| ![image](https://github.com/user-attachments/assets/7da16d5a-5c56-4208-a264-1e73cd308849) | ![image](https://github.com/user-attachments/assets/3e7a71b3-91bd-4915-b167-f35224b6bfac) |
| --- | --- |

Your browser should start downloading a `LevelBuilder.zip` file. Once downloaded, extract it using your preferred extractor (7-Zip, WinRAR, Windows Explorer). You can now navigate to the extracted directory and run `LevelBuilder.exe`.

![image](https://github.com/user-attachments/assets/95f26f85-217b-48cf-9a8c-ed4fce3a4be0)

The Level Builder executable is not signed and thus might trigger the Windows Defender or some other 3rd party antivirus software. If the Windows Defender popup is shown, you can press 1. `More info` and 2. `Run anyway`:

| <img height="300px" src="https://github.com/user-attachments/assets/567c2565-e175-4497-b4bf-7761ab9f9dda" /> | <img height="300px" src="https://github.com/user-attachments/assets/8454a950-4297-44d5-ba7e-d60d5beb5cd1" /> |
| --- | --- |
</details>
<details>
<summary><b>Build From Source</b></summary>

TODO
</details>

# Creating Your Level

## Level Builder Basics

### Creating a new map
When starting the level builder, you will be presented with the [main menu](https://github.com/KL-Corporation/Koponen-Dating-Simulator/wiki/Level-Builder-Documentation#main-menu). Press 1. `New Map` to create a new level. You will be asked to set the initial map size. This must be in the format `<width>,<height>`. Let's set this as `250,100`. _Don't worry, [this can be changed later](https://github.com/KL-Corporation/Koponen-Dating-Simulator/wiki/Level-Builder-Documentation#resizing-the-map)._

![image](https://github.com/user-attachments/assets/cedeebd4-4821-4320-934c-8197f8860dbe)

Once you've created your map, press `CTRL + S` to save it. Choose/Create an empty directory and save the file as `level.dat`.
<details>
<summary>Example</summary>

![image](https://github.com/user-attachments/assets/956d8a1d-08f4-4bb5-974d-2c26d327874e)
</details>

### Painting tiles
To start painting, press `E`. This will open the material menu. The material menu contains all of the tiles, items and entities that are discovered in your current KDS build. To make custom tiles/items, refer to the [Advanced Modding Documentation](https://github.com/KL-Corporation/Koponen-Dating-Simulator/wiki/Advanced-Modding).

Choose a tile from the material menu and start painting! To paint, hold down left click and drag your cursor over tiles. To erase, hold down right click instead. You can scroll to move your camera vertically and if you hold `SHIFT` while scrolling, the camera will move horizontally instead. To zoom, hold `CTRL` while scrolling.

<details>
<summary>Example</summary>

| ![image](https://github.com/user-attachments/assets/94df97fd-d474-4354-9765-829106a65cdd) | ![image](https://github.com/user-attachments/assets/571b10ea-9bfa-4dcc-9026-3bad8ebe5f66) |
| --- | --- |

</details>

> [!TIP]
> Press `H` and scroll up to view all of KDS Level Builder's key bindings. \
> The commands `Get Serial` and `Change Brush Size` are especially useful.

## Unit Properties
I've gone ahead and created an example map. Although it looks good in the editor, there are some glaring issues that might or might not be obvious.
<details>
<summary><h4>Example Map</h4></summary>

![image](https://github.com/user-attachments/assets/f25a8bbe-f2a4-4a1d-8791-f984c43a4c77)
</details>

### Rotating Enemies

As you can see in the [example map](#example-map), our enemy is facing towards a wall.
The enemy thus won't see the player entering its hut before being brutally murdered.

We can fix this using Koponen Engine™'s properties feature.
Properties are flags that can be targeted to all units of a specific type in a given cell.
In this example, we will be targeting all units of the type `enemy` and setting their `direction` flag to `true`.
This flips the enemy so that it's facing the door instead.

To set the property, we must first locate the origin cell of our enemy. For most tiles, items and entities, the origin cell is located at the bottom-left cell of their bounding box, although doors are a notable exception with them using the topmost tile instead.

> [!TIP]
> If you're unsure where a unit's origin tile is located, you can try by picking the current unit using middle mouse button. \
> If the brush picked the correct unit (the preview in the top-right matches the targeted unit),
> the origin cell is located at the cursor's current tile position.

Once you know which cell is the unit's origin cell, move your cursor on that cell and press `F`. This will open up the property dialog. First, we must enter the property type. This is, as established earlier, `enemy`. Then we must provide the property key we want to set a value for, this was `direction`. To set the value as a boolean, we can write either `true`, `t`, `false` or `f`. Let's write `t` to set the `direction` property as `true`.

<details>
<summary>Example</summary>

| Before | After |
| ------ | ----- |
| ![image](https://github.com/user-attachments/assets/94940d2a-685d-4977-aa79-941ba037a0bd) | ![image](https://github.com/user-attachments/assets/5f1acf05-7be3-4209-9d24-fb20bb711947) |

| Commands |
| -------- |
| ![image](https://github.com/user-attachments/assets/d3c63e34-3d38-4cc9-9516-17b62124a130) |
| ![image](https://github.com/user-attachments/assets/5e31e16f-5d1c-455d-91d8-fbda219cc8db) |
| ![image](https://github.com/user-attachments/assets/4fe02df3-5a1f-49b6-9efe-e0d2005188af) |

</details>

Now our enemy is facing the door; ready to plant a mag full of rounds into the player as soon as they open it.

> [!TIP]
> You can remove the direction property by setting its value back to empty.

### Ignoring Collisions
TODO

### Other Properties
<details>
<summary><b>Commonly Used Properties</b></summary>

|         Tile         |     Property     |        Format        |     Description     |
| -------------------- | ---------------- | -------------------- | ------------------- |
| _Generic_            | `checkCollision` | `true` or `false`    | Set as `false` to ignore collisions on collidable tiles. <br /> Set as `true` to force collisions on non-collidable tiles instead. |
| Door                 | `force_locked`   | `true` or `false`    | Set as `true` to not allow the player to open the door. |
| Level Ender Door     | `interactable`   | `true` or `false`    | Set as `false` to not allow the player to open the door. |
| Door (front)         | `locked`         | `true` or `false`    | Set as `true` to not allow the player to open the door. |
| Tent                 | `disableSleep`   | `true` or `false`    | Disable the tent's sleeping feature to use it as a decorative object instead. |
| Jungle Cannon        | `interactable`   | `true` or `false`    | Set as `false` to use the cannon as a purely decorative object instead. |
|                      | `startAngle`     | `<int>`              | The angle the cannon will be pointing at by default. Defaults to 45 degrees. |
|                      | `endAngle`       | `<int>`              | The angle the cannon will target when shooting. Defaults to 135 degrees. |
|                      | `shootVelocity`  | `<int>`              | The velocity at which the player will be shot out of the cannon. |

|     Teleport         |     Property     |        Format        |     Description     |
| -------------------- | ---------------- | -------------------- | ------------------- |
| _Generic_            | `interactable`   | `true` or `false`    | Set as `false` to disable teleporting. <br /> Disabled teleport behaviour differs based on the teleport's type. Doors usually play a locked sound effect for example. |

|       Item           |      Property       |        Format        |     Description     |
| -------------------- | ------------------- | -------------------- | ------------------- |
| Walkie Talkie        | `clip`              | `<string>`           | Provide a path to an audio file to play when the walkie talkie is picked up. |
|                      | `clipVolume`        | `<float>`            | Provide a value from 0 to 1 to adjust the volume of `clip`. |
| Wallet               | `balance`           | `<float>`            | Set an amount of money to be added for the player when the wallet is picked up. You can use the decimal point to add cents as well (i.e. `12,50`), although floating point rounding errors can occur when this is converted by KDS. |
| Lappi Sytytyspalat   | `igniteTiles`       | `true` or `false`    | Set as `false` to not allow the player to light any tiles on fire by using this sytytyspalat. |
|                      | `requireZoneWithId` | `<string>`           | Provide a zone name to limit sytytyspalat usage to this specific zone only. |

|        Enemy         |     Property     |        Format        |     Description     |
| -------------------- | ---------------- | -------------------- | ------------------- |
| _Generic_            | `direction`      | `true` or `false`    | Set as `true` to make the enemy initially face towards the left instead of right. |
|                      | `allowJump`      | `true` or `false`    | Set as `false` to forbid the enemy from climbing one-tile-high edges. |
|                      | `sleep`          | `true` or `false`    | Set as `false` to make the enemy start to roam the level immediately. |
</details>

Since there are so many possible properties, there is no way of listing them all. Above are the most commonly used properties, you can find the rest [here](https://github.com/KL-Corporation/Koponen-Dating-Simulator/blob/4bb7a68b4d0a15a01b3b55cecb59480259bd1549/KoponenDatingSimulator.py#L847).

### Saving Properties
Are you ready to save your work? You can do so by pressing `CTRL + S`. When saving properties for the first time, the level builder will ask you to create a properties file. Press `Yes`, this will create a `properties.kdf` file in the same directory your `level.dat` is located. All of the unit property data will be written to this file from now on.

<details>
<summary>Example</summary>

![image](https://github.com/user-attachments/assets/0a46b930-a167-4cc9-b6c4-497f44cc9b06)
</details>

> [!CAUTION]
> If you do not to make a properties file, 
> you will lose all of your level's unit properties when you close the level builder.

## Designing engaging levels


### Doors & Keys
Keys are a great way to improve a level's pacing. You can use locked doors to direct the player to another location in search of the key. Locked doors also force the player to explore the map more, making them feel larger and increasing playtime. You must always remember to give the player the key at some point of the level, so they can advance it further.

You might have already noticed that our [example map](#example-map)'s door has some red dashes at the side of it. This means that the door requires a red key. There are four types of doors in KDS: red, green, blue and brown. The first three require their corresponding-coloured key to be opened while the last one can be opened without any key unless it's locked using [unit properties](#other-properties).

As you can see, there isn't a way for the player to enter the building we have on our example map. We can fix this by either giving them the red key or switching out the door to one which doesn't need a key to begin with.

<details>
<summary>Giving The Key</summary>

Press `E` to go to the material menu. Scroll down to the items section and locate the red key. Place the red key to a location where it is accessible to the player:

| ![image](https://github.com/user-attachments/assets/dca22e46-6fb0-4960-845d-edc1dbdd8a5c) | ![image](https://github.com/user-attachments/assets/01b21c41-9561-470f-be1f-2f86817980b5) |
| -- | -- |

The player is now able to open the door after they've picked up the key laying on the ground!
</details>

<details>
<summary>Changing The Door</summary>

Press `E` to go to the material menu. Locate the tile `Door (Key: None)`. You can identify this door from the brown dashes on the side of it. Replace the red dashed door with the brown dashed door:

| ![image](https://github.com/user-attachments/assets/81606f32-8914-49d6-bd73-cf1666b8229f) | ![image](https://github.com/user-attachments/assets/4c224f6c-219e-4408-9e5b-5d5b3ba9f46b) |
| -- | -- |

The player is now able to open the door without a key!
</details>


> [!NOTE]
> Locked doors without a key can frustrate players, as the level's objective might not be clear.
> Therefore, if you want to lock a door permanently, consider locking the brown door with [unit properties](#other-properties) instead.

### Ambiance
TODO

### Weapons & Ammo
TODO

## Testing Your Map
You might want to test your map during development. To do this, you must import your map into KDS. You can make your map importable by following [the bundling instructions](#bundling-your-mod-for-publishing) after which you can [import your custom map into KDS](https://github.com/KL-Corporation/Koponen-Dating-Simulator/wiki/Importing-Custom-Maps). You can run KDS and the level builder simultaneously. Reloading the level builder's changes is as simple as returning to the main menu and loading the map again. Remember that only the changes that have been saved will be visible in KDS.

# Bundling Your Mod for Publishing

## Level Builder files
When designing your level, the level builder has already created the files `level.dat`, which contains your level's layout, and an optional `properties.kdf` if you decide to use the [unit properties](#unit-properties) feature.

<details>
<summary>Example</summary>

![image](https://github.com/user-attachments/assets/82f1f128-44bd-45a6-b850-eedb120ff355)
</details>

The map can't still be played though, as we are still missing crucial metadata KDS needs to actually run the level. Continue to [LevelProp](#levelprop) to learn more.

## LevelProp
The `levelprop.kdf` file, usually referred to as the LevelProp, is the only other required file in addition to `level.dat` that is needed to make a given level playable inside KDS. This file controls the behaviours and ambiance of a given level.

You can create the LevelProp by using the level builder's assisted LevelProp generation tool, or copy the template below, and edit one manually instead.

<details>
<summary><b>Assisted LevelProp generation</b></summary>

Open up the [LevelBuilder's main menu](https://github.com/KL-Corporation/Koponen-Dating-Simulator/wiki/Level-Builder-Documentation#main-menu) and navigate to 4. `Generate` and then i. `levelprop.kdf`. You will then be prompted to fill some basic info about your level. Each of the questions are documented below:

| Question                       | Format            | Description |
| ------------------------------ | ------            | ----------- |
| **Player Start Position**      | `<x>,<y>`         | The position this player will initially spawn. The player will also respawn here if no respawn anchors were activated. You can leave this as default and [adjust it later](#player-position). |
| **Koponen Enabled**            | `true` or `false` | Whether to spawn a Koponen in the level. `false` recommended. <br /> _Spawning Koponen is pretty useless in custom maps, as they miss the ability to modify Koponen's behaviour apart from `lscript`_ |
| **Koponen Start Position**      | `<x>,<y>`         | The position Koponen will initially spawn. Koponen will stay at this position or move away depending on its LevelProp settings. You can leave this as default and [adjust it later](#koponen-position). |
| **Darkness Enabled**           | `true` or `false` | Whether to tint the screen to be darker. Lights and glowing particle effects will only be visible when this is set to `true`. |
| **Darkness Strength**          | `<strength>`      | A value from 0 to 255. The higher the value, the darker the screen. In levels with `strength >= 128`, lighting starts to play a huge role, and the level might be unplayable without proper lighting. |
| **Player Light**               | `true` or `false` | Whether to show a glowing halo around the player. `true` recommended, although `false` can be used on levels where darkness is a key element of level design. |
| **Time Bonus Range**           | `<a>,<b>`         | The level's time bonus range in seconds. The entire time bonus of 500 points will be given to the player if the time taken to complete the level `t` was `t <= a`. The time bonus will be 0 if `t >= b`. For `t` values in between `a` and `b`, the time bonus is interpolated from 500 to 0. The values are constrained so that: `b > a` and `a, b >= 0`. If you don't know the average time it will take to complete your level, you can use `1,2` temporarily to test your map first and [adjust it again later](#time-bonus). |

Once you've answered all of the questions, you'll be prompted to save your answers as a LevelProp file. Save this file to the same directory your `level.dat` file is located.

<details>
<summary>Example</summary>

![image](https://github.com/user-attachments/assets/912a50fe-1ea5-47da-8b64-e658e9e35a95)
</details>

</details>

<details>
<summary><b>LevelProp template</b></summary>

Copy this template and save it as `levelprop.kdf` to the same directory your `level.dat` is located. You can adjust it manually using the documentation below.
```json
{
    "Data": {
        "TimeBonus": {
            "start": 1,
            "end": 2
        },
        "infiniteAmmo": false,
        "missionsId": "default"
    },
    "Entities": {
        "Koponen": {
            "enabled": false,
            "forceIdle": false,
            "forceTalk": false,
            "listeners": [],
            "lscript": [],
            "startPos": [
                0,
                0
            ],
            "startWithTalk": false,
            "talk": false
        },
        "Player": {
            "Inventory": {},
            "keys": [],
            "spawnInverted": false,
            "startPos": [
                100,
                100
            ],
            "walletBalance": 0
        }
    },
    "Rendering": {
        "AmbientLight": {
            "enabled": false,
            "tint": [
                0,
                0,
                0
            ]
        },
        "Darkness": {
            "enabled": false,
            "playerLight": false,
            "strength": 0
        }
    }
}
```
</details>

Now you can follow the documentation below to adjust the LevelProp file to your liking!

### Player Position
TODO

### Koponen Position
Koponen's position can be modified the same way as [the player](#player-position), just remember to enable Koponen first.

### Time Bonus
Choosing the correct time bonus range is difficult, even we haven't nailed it quite perfectly down yet. There are still tips you can apply to set a more reasonable time bonus for your level.

To get an approximate feeling on how long it takes to finish your level, play your level a couple of times. Try to finish the level as fast as possible and very slowly, like how a normal player would play. It's usually nice to give the player a bit of leeway on getting the highest time bonus – I like to personally double the fastest run and round it to a nice value.

Even though you played your level slowly, you'll still vastly underestimate the time it will take for a given player to finish your level on the first try. Thus, I like to usually quadruple the slower time to guesstimate a more reasonable finishing time, although you can also get away with only tripling on shorter levels. All things considered, it's better to overestimate the value rather than underestimating it, since it feels nicer as a player to get at least some points as the time bonus instead of a big, round 0.

We can apply these tips to the first campaign level for example. After playing the map for a couple of times, my fastest run was 32 seconds, and the slow time was around a minute. We can double and round the fastest round to get 60 as the minimum time. The level is quite short so the longest time taken won't be affected that much, thus I think we can probably just triple the slow time instead of the quadrupling, so around 3 minutes (180 seconds) might be fine. We then set the time bonus as `start: 60` and `end: 180`.

### Missions ID
Determines what missions to use. We recommend leaving this empty, as by default `default` is used. Even though there are no limitations on what mission ids you can use, we strongly recommend on sticking to `default` or `preset_killEnemies` when making a campaign level, as the rest are purpose-built for KDS and contain a lot of Koponen dialogue.

Here are all of the mission ids that can be used in levelprop (list might not be exhaustive):
| Mission ID           | Description                                                                     |
| -------------------- | ------------------------                                                        |
| `default`            | Creates a mission to reach the level exit.                                      |
| `preset_killEnemies` | Creates a mission to kill all of the enemies in the level.                      |
| `preset_tutorial`    | The default tutorial (walk, use inventory, drop iPuhelin)                       |
| `campaign_tutorial`  | Campaign level 1 missions (preset tutorial with locked door and red key)        |
| `campaign_legacy1`   | Campaign legacy level 1 (level 15) missions (many bring item tasks for Koponen) |
| `story_1`, `story_2`, ... | Story mode missions. These are very likely not useful as they are hyper specific to the KDS story. |

There is currently no way to chain many missions together without writing a [custom implementation](https://github.com/KL-Corporation/Koponen-Dating-Simulator/blob/732758d2301ee6a7c4d6bacce2a1ba7c5deaddbb/KDS/Gamemode.py#L63). If you would like to see this implemented, please go and upvote [this issue](https://github.com/KL-Corporation/Koponen-Dating-Simulator/issues/124), and comment what kind of additional presets you would like to see implemented as well.

## CampaignProp (optional)
The `campaignprop.json` file contains a campaign levels metadata, like its name and ID. The name is displayed on the campaign level selection menu, while the ID is used to record player stats. Because the `campaignprop.json` file's layout changes depending on its inputs, one must be generated through the level builder. The steps are documented below.

<details>
<summary><b>Assisted CampaignProp generation</b></summary>

Open up the [LevelBuilder's main menu](https://github.com/KL-Corporation/Koponen-Dating-Simulator/wiki/Level-Builder-Documentation#main-menu) and navigate to 4. `Generate` and then ii. `campaignprop.kdf`. You will then be prompted to fill some basic info about your level. Each of the questions are documented below:

| Question                       | Format            | Description |
| ------------------------------ | ------            | ----------- |
| **Level Name**                 | `<name>`          | The name of your level in any format and casing you wish, although beware of the maximum character limit. |
| **High Score Enabled**         | `true` or `false` | Whether any stats like high scores, fastest runs, total deaths, etc. are recorded for the level. If you choose to enable high scores, a unique GUID will be generated for your level. **DO NOT EDIT THIS GUID MANUALLY!!** If you wish to change your level GUID (to reset all stats for example), generate a new unique GUID (UUID version 4) [here](https://www.uuidgenerator.net/version4) instead. |

Once you've answered all of the questions, you'll be prompted to save your answers as a CampaignProp file. Save this file to the same directory your `level.dat` file is located.

<details>
<summary>Example</summary>

![image](https://github.com/user-attachments/assets/33575ff2-1c7a-4d60-9d1a-faa7a733c124)
</details>

</details>
</details>

## Level Music (optional)
You can include an optional music file to be played on loop while the player plays your level. This can be either in `OGG Vorbis` or `OPUS` audio format. We recommend `OPUS` due to its better compression, higher sound quality and lower latency. `MP3` is not supported due to pygame/SDL limitations.

If you decide to use `OPUS`, save your music file as `music.opus` in your map directory. If you use `OGG Vorbis`, save your music file as `music.ogg` instead. Note that the audio has to be encoded into the chosen format and changing the extension will not work.

If you're also targeting older versions of KDS that did not support the `music.opus` format, you can include both formats in your map directory. KDS will pick `.opus` if both formats are available.

## Preview Image (optional)
You can include an optional preview image that will be displayed as the campaign menu's background. The image must be exactly either `600x400` or `1200x800` and in the `PNG` image format. Save this image in your map directory as `preview.png`.

> [!NOTE]
> If the chosen image size is `600x400`, KDS will automatically scale it to `1200x800` when loading your level. \
> Other image sizes, other than the two mentioned, will not render correctly.

<details>
<summary>How to screenshot your level as a preview</summary>

The recommended method to making preview images is using KDS's built-in screenshot tool. Follow the steps below to capture your level preview.

| Step | Preview |
| ---- | ------- |
| Open up your level and find the place or moment you want to capture. | ![image](https://github.com/user-attachments/assets/e6408f08-01a1-4105-9807-0329fedc2476) |
| Press `F1` to hide the UI. | ![image](https://github.com/user-attachments/assets/beb134fb-78f3-4086-9282-8c11a37e4d65) | 
| Press `F12` to capture a screenshot. <br /><br /> _You can do an action (like shoot) simultaneously to make your preview more interesting._ | ![image](https://github.com/user-attachments/assets/e2ccd6b4-64a8-429c-9525-7ac6b8db920f) |
| Navigate to `%AppData%/KL Corporation/Koponen Dating Simulator/screenshots` and pick the screenshot you want to use as your preview. | ![image](https://github.com/user-attachments/assets/730495f2-89f5-48a9-b5c8-65b17ccb58f9) |
| Copy this file to your map directory and name it as `preview.png` | ![image](https://github.com/user-attachments/assets/3c2940b3-ba6b-49c7-9595-ad425138c4ff) ![image](https://github.com/user-attachments/assets/a9bc2304-6e0c-4c24-b9c5-89a643e00cc9) |
| You now have your very own level preview! | ![image](https://github.com/user-attachments/assets/3965e7e5-a18c-40d5-92c2-81c1211f172c) |

</details>

