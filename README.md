# Tinkerlands Mods

**简体中文** · [English](README.en.md)

本仓库仅提供 Tinkerlands 模组总览与分发链接。各模组的源码、更新与安装包由对应独立仓库维护。

| 模组 | 功能 | 下载 |
| --- | --- | --- |
| [Just Enough Items for Tinkerlands](https://github.com/SiRanOvO/TinkerlandsJustEnoughItems) | 在人物物品栏中搜索物品，查询配方、用途和获取途径。 | [发布与下载](https://github.com/SiRanOvO/TinkerlandsJustEnoughItems/releases/latest) |
| [SiRan's Quality of Life Updates](https://github.com/SiRanOvO/TinkerlandsQualityOfLife) | 一套持续扩充的 Tinkerlands 便利功能，减少重复操作，让探索和日常游玩更顺手。可在模组设置中按需启用可选功能。 | [发布与下载](https://github.com/SiRanOvO/TinkerlandsQualityOfLife/releases/latest) |
| [ModList](https://github.com/SiRanOvO/TinkerlandsModList) | 在主菜单为模组排序、设置别名、分组，以及单项或批量启停。 | [发布与下载](https://github.com/SiRanOvO/TinkerlandsModList/releases/latest) |
| [Point Shop for Tinkerlands](https://github.com/SiRanOvO/TinkerlandsPointShop) | 拾取积分币，按岛屿兑换已核实的随机装备、蓝图和部分 Boss 掉落。仅单人。 | [发布与下载](https://github.com/SiRanOvO/TinkerlandsPointShop/releases/latest) |
| [Tinkerlands Storage](https://github.com/SiRanOvO/TinkerlandsStorage) | 在主岛搭建储物网络，用库存制作，跨岛无线存取。仅单人，需 [SiRanLib](https://github.com/SiRanOvO/SiRanLib/releases/latest) 运行库 1.1.0 或更高的 1.x 版本。 | [发布与下载](https://github.com/SiRanOvO/TinkerlandsStorage/releases/latest) |
| [SiRan‘s Presonal Chinese](https://github.com/SiRanOvO/TinkerlandsPersonalChinese) | 优化简体中文译文，补充装备、饰品和套装的效果说明，统一物品和界面术语。 | [发布与下载](https://github.com/SiRanOvO/TinkerlandsPersonalChinese/releases/latest) |
| [Action Queue for Tinkerlands](https://github.com/SiRanOvO/TinkerlandsActionQueue) | 按住 Shift 框选目标，角色会依次采集、耕地、播种或放置物品。仅单人。 | [发布与下载](https://github.com/SiRanOvO/TinkerlandsActionQueue/releases/latest) |
| [painter](https://github.com/SiRanOvO/TinkerlandsPainter) | 在大地图上为地板、墙和家具逐格设置 RGB 颜色，像素画同步显示在小地图上。仅单人。 | [发布与下载](https://github.com/SiRanOvO/TinkerlandsPainter/releases/latest) |
| [白面鸮·抚云间](https://github.com/SiRanOvO/TinkerlandsPtilopsis) | 灵感来自《明日方舟》。白面鸮会随你探岛、抚琴协战，在你生命降到一半时自动治疗。可通过送礼解锁脑啡肽和专精训练。仅单人。 | [发布与下载](https://github.com/SiRanOvO/TinkerlandsPtilopsis/releases/latest) |
| [神明吞噬者](https://github.com/SiRanOvO/TinkerlandsDevourerOfGods) | 后期单人 Boss 战。在普通工作台制作宇宙之虫，挑战两种形态、异界连刺和高速轮射。 | [发布与下载](https://github.com/SiRanOvO/TinkerlandsDevourerOfGods/releases/latest) |

下载 ZIP 后，将整个压缩包放入 Tinkerlands 安装目录中的 `mods` 文件夹，再启动游戏。更新时移除同一模组的旧版 ZIP。

## 开发工具与公共前置

[SiRanLib](https://github.com/SiRanOvO/SiRanLib) · [发布与下载](https://github.com/SiRanOvO/SiRanLib/releases/latest)

用 `模组名:名称` 定义物品和配方，给装备添加属性和命中效果。支持独立打包，也可以让多个 Mod 共用一份前置。在单人模式下，运行库会逐岛保存建筑编号，加载顺序变化后按标识恢复已放置的建筑。

- 玩家只在所用 Mod 要求时安装一份 `SiRanLib.zip`，保留压缩格式。
- 作者可用 `SiRanLib-SDK.zip` [按需选择和同步模块](https://github.com/SiRanOvO/SiRanLib/blob/main/docs/modules.md)，或解压 `SiRanLib-Examples.zip` 试玩并修改示例。
