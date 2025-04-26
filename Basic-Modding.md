# Getting Started

## Installing Tools
KDS map mods are built using KDS Level Builder. You can download it [here](https://nalstudio.github.io/NLauncher/store/kds-level-builder) or build it from [source](https://github.com/KL-Corporation/Koponen-Dating-Simulator). We will be providing instructions on how to install using NLauncher.

Once you navigate to the NLauncher website
1. Press `Install`
2. Choose `Manual Install`
![image](https://github.com/user-attachments/assets/91e6ccd2-8e0a-4a68-8c5d-9a5d69fd10c3)

TODO: WARNING

# Creating Your Level
## Level Builder basics
TODO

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
Determines what missions to use. We recommend leaving this empty, by default `preset_default` is used. Although there are no limitations on what mission ids you can use, we strongly recommend on sticking to `preset_default` or `preset_killEnemies` when making a campaign level.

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
