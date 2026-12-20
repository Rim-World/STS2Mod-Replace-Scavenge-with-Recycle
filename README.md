# STS2Mod-回收

> 把《杀戮尖塔 2》故障机器人的「内存清理」整卡替换为《杀戮尖塔 1》的「回收」。
> Replaces the Defect's "Scavenge" card in Slay the Spire 2 with the "Recycle" card from Slay the Spire 1.

- 当前版本：**1.1**
- mod id：`RecycleReplacementMod`（显示名「回收 (Recycle)」）
- 游戏版本：default 0.107.1 / public beta 0.110.x / beta 0.111
- 仓库：<https://github.com/Rim-World/STS2Mod-Replace-Scavenge-with-Recycle>
- 许可：MITNC-1.0（MIT + No Claude，见 [LICENSE](LICENSE)）

## 功能

- **打出效果**：消耗 1 张手牌，立即获得与其当前费用相等的能量。0 费卡得 0 能量；X 费卡按塔 1 口径获得玩家当前能量；取消选择则不结算。
- **升级效果**：费用 1 → 0。原版的「下回合能量 +1」被替换。
- **卡名与描述**：15 个语言目录（deu/eng/esp/fra/ita/jpn/kor/pol/ptb/rus/spa/tha/tur/zhs/zht），文本取自 STS1 原文，能量写作塔 2 的能量图标。
- **卡图**：替换为 STS1 原版立绘，pck 优先、DLL 内嵌 PNG 兜底。
- **存档**：直接修改原卡模型，不新增卡牌；开启即替换历史记录中的卡牌，关闭即恢复。

## 兼容性

- 单 DLL 通吃 107 / 110：两版 `Scavenge` 反编译逐字一致，无需条件编译。
- 1.1 起兼容 beta 111：`CardCmd.Exhaust` 在 111 改了返回类型，补丁改为按参数类型反射查找，两种签名共用一份 DLL。
- 不依赖任何基础 mod；不保证与盗版、修改版、移动版、老旧版本或冷门次级 mod 的兼容性。
- 0.111 新增的语言目录 `ind` 未收录 `RE_RECYCLE.*` 键，印尼语环境的表现未记录。

## 安装

1. 构建产物为 `RecycleReplacementMod.dll` + `RecycleReplacementMod.pck` + `RecycleReplacementMod.json` 三件套。
2. 放入游戏目录 `mods/RecycleReplacementMod/`。
3. 启动游戏，日志出现 `RecycleReplacementMod: Harmony patches applied (Scavenge -> Recycle)` 即生效。

## 构建

```powershell
cd 9.SRC\RecycleReplacementMod
pwsh .\build.ps1
```

`build.ps1` 会依次执行：`dotnet build -c Debug` → Godot headless 导入 → `--export-pack "Windows Desktop"` → 拷贝 dll/pdb/json 到游戏 `mods/` 目录。依赖本机 `sts2.dll`、`0Harmony.dll` 与 Godot 4.5.1 mono（路径在 `*.csproj` / `build.ps1` 顶部）。

## 目录结构

```
1.ADR/          决策记录（ADR.md 索引）
2.PLANS/        施工计划（PLANS.md 索引）
3.DOCS/         知识与取证（DOCS.md 索引）
4.SDD/          软件设计（SDD.md 索引）
5.ChangeLog/    版本日志分片（ChangeLog.md 索引）
9.SRC/          源码（Godot + C# 工程）
10.OUTPUT/      构建产物与发布包（output.md 索引，不入库）
PRIVACY/        机密信息（不入库）
TMP/            临时与过程文件（TMP.md 索引，不入库）
TOOLS/          工具与自写脚本（TOOLS.md 索引）
description/    创意工坊文案（中/英）
pics/           封面与素材图
```

## 文档索引

- 决策：[1.ADR/001-回收整卡替换立项.md](1.ADR/001-回收整卡替换立项.md)
- 计划：[2.PLANS/001-G-回收整卡替换计划.md](2.PLANS/001-G-回收整卡替换计划.md)
- 调研：[3.DOCS/001-T-回收与内存清理卡牌调研.md](3.DOCS/001-T-回收与内存清理卡牌调研.md)
- 翻译审定：[3.DOCS/003-T-回收十五语言翻译审定.md](3.DOCS/003-T-回收十五语言翻译审定.md)
- 设计：[4.SDD/001-总体设计.md](4.SDD/001-总体设计.md)
- 版本日志：[5.ChangeLog/001-1.0-1.1-2026-08-14.md](5.ChangeLog/001-1.0-1.1-2026-08-14.md)、[CHANGELOG.md](CHANGELOG.md)

## 版本

| 版本 | 时间 | 主要内容 |
|---|---|---|
| 1.1 | 2026-08-14 | 兼容 beta 111（`CardCmd.Exhaust` 反射适配） |
| 1.0 | 2026-08-10 构建 / 2026-08-11 推送源码 | 首发：整卡替换、15 语言、STS1 卡图 |

## 致谢

本 mod 使用 Codex（桌面版）+ DeepSeek V4 Flash（0731 正式版）完成，感谢梁圣。
感谢《杀戮尖塔 2》制作组提供的 mod 支持；感谢 Baselib 文档、GitHub 项目
[jiegec/STS2RevertAnthony](https://github.com/jiegec/STS2RevertAnthony) 提供的源码参考。

## 许可

本项目原创代码与文档采用 [MITNC-1.0（MIT + No Claude）](https://github.com/the-shop/mitnc) 许可，许可证全文见 [LICENSE](LICENSE)。该许可基于 MIT 风格条款，排除了 Anthropic, PBC 及其关联方，并要求衍生作品保留相同的排除条款；它是源码可用许可，不是 OSI 认可的开源许可。

## 反馈

欢迎在创意工坊评论区或 GitHub Issues 提出意见与反馈。
