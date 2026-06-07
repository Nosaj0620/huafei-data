# 华妃玩家角色语言库（预留）

本目录存放**重生华妃**等人设变体，供后续模式切换、AI 辅助校验等使用。

## 当前状态

- **尚未接入** `speech_loader` / 世界 Agent Prompt / 前端
- 游戏运行时华妃台词仍由玩家自由输入，逻辑不变

## 文件

| 文件 | character_id | 说明 |
|------|----------------|------|
| `hua_fei_reborn.yaml` | `hua_fei_reborn` | 重生华妃：温婉表象、步步为营、改命复仇 |

原著华妃（`hua_fei`）语言库见 **`characters/speech/hua_fei.yaml`**，与 NPC 同目录。

## 地点 ID 说明

YAML 内 `allowed_places` / `forbidden_places` 已对齐 `characters/world_places.yaml` 中的 `place_id`（如 `yikun_bedchamber` 而非口语「翊坤宫」）。`lenggong`（冷宫）为剧情约束占位，代码侧尚未单独建模。

## 接入时建议

1. 重生人设经本目录或专用 loader 按 `character_id` 加载
2. 原著华妃经 `characters/speech/hua_fei.yaml` 与 NPC 同一套 `load_speech_profile` 读取
3. 切换人设时同步更新 `WorldState` 中玩家 `persona_tags` / 旁白约束
