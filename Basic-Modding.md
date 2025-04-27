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
When starting the level builder, you will be presented with the [main menu](https://github.com/KL-Corporation/Koponen-Dating-Simulator/wiki/Level-Builder-Documentation#main-menu). Press 1. `New Map` to create a new level. You will be asked to set the initial map size. This must be in the format `<width>,<height>`. Let's set this as `250,100`. _Don't worry, this can be changed later._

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

| ![image](https://github.com/user-attachments/assets/b297dc15-68c4-404f-b919-096da3e4f4a3) | ![image](https://github.com/user-attachments/assets/4cc01fe1-633e-4ec7-951e-d4449d038eee) |
| --- | --- |

</details>

> [!TIP]
> Press `H` and scroll up to view all of KDS Level Builder's key bindings. \
> The commands `Get Serial` and `Change Brush Size` are especially useful.

## Unit Properties
TODO

## Testing Your Map
You might want to test your map during development. To do this, you must import your map into KDS. You can make your map importable by following [the bundling instructions](#bundling-your-mod-for-publishing) after which you can [import your custom map into KDS](https://github.com/KL-Corporation/Koponen-Dating-Simulator/wiki/Importing-Custom-Maps). You can run KDS and the level builder simultaneously. Reloading the level builder's changes is as simple as returning to the main menu and loading the map again. Remember that only the changes that have been saved will be visible in KDS.

# Bundling Your Mod for Publishing

## Level Builder files
TODO

## LevelProp
TODO

### Mission IDs
Determines what missions to use. We recommend leaving this empty, as by default `preset_default` is used. Even though there are no limitations on what mission ids you can use, we strongly recommend on sticking to `preset_default` or `preset_killEnemies` when making a campaign level.

Here are all of the mission ids that can be used in levelprop (list might not be exhaustive):
```
preset_default: Creates a mission to reach the level exit.
preset_killEnemies: Creates a mission to kill all of the enemies in the level.
preset_tutorial: The default tutorial (walk, use inventory, drop iPuhelin)

campaign_tutorial: Campaign level 1 missions (preset tutorial with locked door and red key)
campaign_legacy1: Campaign legacy level 1 missions (Many bring item tasks for Koponen)

story_1, story_2, story_3, ...: Story mode missions. These are very likely not useful as they are hyper specific to the KDS story.
```

## CampaignProp (optional)
TODO

## Level Music (optional)
TODO
If you're also targeting older versions of KDS that did not support the `music.opus` format, you can include both formats in your map directory. KDS will pick `.opus` if both formats are available.

## Preview Image (optional)
TODO
