# 构建产物与发布包索引

> 最后更新：2026-11-01
> 本目录内容不入库（`.gitignore` 已忽略，仅保留本文件）。

| 时间 | 名称 | 版本号 | 大小 | 说明 |
|---|---|---|---|---|
| 2026-11-01 | `02-发布包/RecycleReplacementMod.v1.1.zip` | 1.1 | 1,073,000 字节（约 1.02 MB） | 从游戏 `mods/RecycleReplacementMod/` 打包，含 dll/pck/pdb/json 四个文件，已排除 `.sts2-workshop-uploader`（本地上传状态） |
| 2026-11-01 | `02-发布包/RecycleReplacementModSourceCode.zip` | 1.1 | 1,146,081 字节（约 1.09 MB） | 从 `9.SRC/RecycleReplacementMod/` 打包，共 43 个条目，排除 `.godot/`、`bin/`、`obj/`、`*.dll`、`*.pck`、`*.pdb` |

## 产物构成

| 文件 | 说明 |
|---|---|
| `RecycleReplacementMod.dll` | Harmony 补丁与内嵌卡图兜底 |
| `RecycleReplacementMod.pck` | 卡图、`mod_image.png`、15 语言 `cards.json` |
| `RecycleReplacementMod.json` | mod 清单（版本号 1.1、`min_game_version` 0.107.1、无依赖） |
| `RecycleReplacementMod.pdb` | 调试符号（可选分发） |

## 说明

- `01-构建产物/` 目前为空：`9.SRC/RecycleReplacementMod/build.ps1` 直接把构建结果写入游戏 `mods/RecycleReplacementMod/`，不在仓库内归档中间产物。
- 合集项目中没有本 mod 的历史打包件，故无 `03-备份/` 内容。
- 两个压缩包同时作为 GitHub Release `v1.1` 的资产上传。
