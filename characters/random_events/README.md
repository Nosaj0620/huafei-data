# 随机事件池维护说明

- 目录：`characters/random_events/*.yaml`
- 引擎按 `arc_order`、`place_id`、`story_flags`、已死亡 NPC 过滤后加权抽取
- `plot_push` 约 70% / `bond_enrich` 约 30%（见 `settings.random_event_plot_ratio`）
- `one_shot: true` 的事件仅触发一次（落库 `re_{event_id}` 旗标）
- 每条须有 `transition_hint`，供 AI 写出「打断但不脱节」的旁白过渡
- 写责罚/动刑时须符合 `characters/npc_action_fidelity.yaml`（例：皇后不得赐一丈红）
