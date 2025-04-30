# Main Menu
| Main Menu | Generate Menu |
| --- | --- |
| ![image](https://github.com/user-attachments/assets/ced7542e-29fc-4590-8fcd-eb98f72685d7) | ![image](https://github.com/user-attachments/assets/22c2b4ac-f5a0-4fa3-9d7b-84f87c00449e) |

1. Create a new empty map
2. Open an existing map file
3. Upgrade legacy map files to the new level.dat format (_used internally KL Corporation_)
4. Assisted creation of LevelProp and CampaignProp files
    1. Create LevelProp file
    2. Create CampaignProp file

# Editor Features
### Resizing The Map
You can resize the map by pressing `R` and setting the new size. The map is either extended towards or truncated from the bottom-right. \
If you want to resize towards the top-left, use the `insert` and `purge` [commands](#console) instead.

> [!WARNING]
> As the map gets truncated, tile data from the right columns and bottom rows are discarded. \
> Remember to always verify the map's integrity after resizing, and roll back using `CTRL + Z` if necessary.

# Console
Some level builder functionality must be ran through the console. To open the console, press `T`.

Here is a list of all the commands supported by the level builder console:
| Command           | Description |
| ----------------- | ----------- |
| `add`             | Add rows/columns to the bottom/right edge of the map. |
| `rmv`             | Remove rows/columns from the bottom/right edge of the map. |
| `insert`          | Add rows/columns to the top/left edge of the map. |
| `purge`           | Remove rows/columns from the top/left edge of the map. |
|                   |  |
| `set`             | Fill the current selection with a given tile. |
| `set brush`       | Set the brush to a given tile. |
| `replace`         | Replace the first tile with the second tile in the current selection. |
| `flip`            | Mirror the selection either horizontally or vertically. |

> [!WARNING]
> Console commands cannot be undone.