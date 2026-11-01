# 更新日志

本文件记录本项目所有重要变更。
格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循语义化版本。
详细的分版本施工记录（含开发人员反馈、失败教训与提交编号）见 `5.ChangeLog/`。

## [1.1] - 2026-08-14

### 新增

- 兼容 public beta 0.111：`CardCmd.Exhaust` 改为按参数类型反射查找，兼容返回 `Task` 与 `Task<CardPileAddResult?>` 两种签名。

### 变更

- mod 清单 `version` 由 `0.1.0` 升至 `1.1`。

## [1.0] - 2026-08-10

### 新增

- 打出效果替换：消耗 1 张手牌，立即获得与其当前费用相等的能量（`Scavenge.OnPlay` 整体替换）。
- 升级效果替换：费用 1 → 0（`Scavenge.OnUpgrade`）。
- 卡面数值占位改为 `EnergyVar(1)`，悬停提示只保留「消耗」关键词。
- 卡名与卡面描述替换为《杀戮尖塔 1》原文，覆盖 15 个语言目录。
- 卡图替换为 STS1 原版立绘（1000×760 与 250×190 两档），DLL 内嵌 PNG 兜底。
- mod 清单、Godot 工程、`build.ps1` 构建链与创意工坊图标（420×420）。

### 变更

- 文案键改用模组专属前缀 `RE_RECYCLE.*`，避免与第三方 mod 的 `RECYCLE.*` 键冲突。

### 修复

- 撤销误加的 `CanonicalKeywords = Exhaust` 补丁（塔 1 的回收不消耗自身）。
- 移除开发期引入的 RitsuLib 实时开关与形状守卫，`ModConfig.IsReplaceScavengeEnabled` 恒为 `true`。

### 已知问题

- 0.111 新增的语言目录 `ind` 未收录 `RE_RECYCLE.*` 键，印尼语环境的表现未记录。

## 未发布

### 变更

- 仓库整理：源码移入 `9.SRC/`，文档按 AGENTS.md 规范重新编号并补全 `4.SDD`、`5.ChangeLog`、`10.OUTPUT`、`PRIVACY`、`TMP`、`TOOLS` 骨架。未改动任何代码。（提交 `dff4aa6`）
