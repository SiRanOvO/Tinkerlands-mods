# Tinkerlands Mods

This repository contains only the Tinkerlands mod overview and distribution links. Source code, updates and packages are maintained in each mod's independent repository.

[简体中文](README.md) · **English**

| Mod | What it does | Download |
| --- | --- | --- |
| [Just Enough Items for Tinkerlands](https://github.com/SiRanOvO/TinkerlandsJustEnoughItems/blob/main/docs/readme/README.en.md) | Search for items and look up their recipes, uses, and sources from the player inventory. | [Releases and downloads](https://github.com/SiRanOvO/TinkerlandsJustEnoughItems/releases/latest) |
| [SiRan's Quality of Life Updates](https://github.com/SiRanOvO/TinkerlandsQualityOfLife/blob/main/README.en.md) | A growing collection of quality-of-life improvements for Tinkerlands that reduces repetitive tasks and makes exploration and everyday play smoother. Enable optional features in Mod Settings. | [Releases and downloads](https://github.com/SiRanOvO/TinkerlandsQualityOfLife/releases/latest) |
| [ModList](https://github.com/SiRanOvO/TinkerlandsModList#english) | Sort, rename, group and toggle installed mods from the main menu. | [Releases and downloads](https://github.com/SiRanOvO/TinkerlandsModList/releases/latest) |
| [Point Shop for Tinkerlands](https://github.com/SiRanOvO/TinkerlandsPointShop/blob/main/README.en.md) | Collect island points and redeem selected random gear, blueprints, and boss loot. Single-player only. | [Releases and downloads](https://github.com/SiRanOvO/TinkerlandsPointShop/releases/latest) |
| [Tinkerlands Storage](https://github.com/SiRanOvO/TinkerlandsStorage/blob/main/README.en.md) | Build a storage network, craft from stock and access it across islands. Single-player only. Requires [SiRanLib](https://github.com/SiRanOvO/SiRanLib/releases/latest) runtime 1.1.0 or a later 1.x release. | [Releases and downloads](https://github.com/SiRanOvO/TinkerlandsStorage/releases/latest) |
| [SiRan‘s Presonal Chinese](https://github.com/SiRanOvO/TinkerlandsPersonalChinese/blob/main/README.en.md) | Revises Simplified Chinese translations, clarifies equipment and set bonuses, and standardizes item and menu terms. | [Releases and downloads](https://github.com/SiRanOvO/TinkerlandsPersonalChinese/releases/latest) |
| [Action Queue for Tinkerlands](https://github.com/SiRanOvO/TinkerlandsActionQueue/blob/main/README.en.md) | Hold Shift and drag to queue gathering, tilling, planting, and building. Single-player only. | [Releases and downloads](https://github.com/SiRanOvO/TinkerlandsActionQueue/releases/latest) |
| [painter](https://github.com/SiRanOvO/TinkerlandsPainter/blob/main/README.en.md) | Create pixel art on the world map with custom RGB colors for floors, walls and furniture. The artwork also appears on the minimap. Single-player only. | [Releases and downloads](https://github.com/SiRanOvO/TinkerlandsPainter/releases/latest) |
| [Ptilopsis: Among the Clouds](https://github.com/SiRanOvO/TinkerlandsPtilopsis/blob/main/docs/README.en.md) | An Arknights-inspired companion who explores islands with you, fights by your side and heals you at half HP. Give her gifts to unlock Enkephalin and mastery training. Single-player only. | [Releases and downloads](https://github.com/SiRanOvO/TinkerlandsPtilopsis/releases/latest) |
| [Devourer of Gods](https://github.com/SiRanOvO/TinkerlandsDevourerOfGods/blob/main/README.en.md) | Craft a Cosmic Worm at a Working Table to challenge a two-form endgame boss with portal charges and rotating beams. Single-player only. | [Releases and downloads](https://github.com/SiRanOvO/TinkerlandsDevourerOfGods/releases/latest) |

Place the ZIP file as-is in the `mods` folder of your Tinkerlands installation and restart the game. When updating a mod, remove its previous ZIP first.

## Developer tools and shared runtime

[SiRanLib](https://github.com/SiRanOvO/SiRanLib/blob/main/README.en.md) · [Releases and downloads](https://github.com/SiRanOvO/SiRanLib/releases/latest)

Define items and recipes by name, such as `foundry:machine`, and add equipment bonuses and on-hit effects. Ship a standalone mod or share one runtime across several mods. In single-player, the runtime saves building IDs on each island and matches placed buildings by key when mod order changes.

- Players only need `SiRanLib.zip` when a mod requires it. Install one copy and leave it zipped.
- Mod authors can use `SiRanLib-SDK.zip` to [choose and sync modules](https://github.com/SiRanOvO/SiRanLib/blob/main/docs/modules.en.md) or extract `SiRanLib-Examples.zip` to play and edit the examples.
