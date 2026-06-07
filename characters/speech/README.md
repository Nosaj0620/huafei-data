# NPC 角色语言库

## 华妃（玩家）

- 原著华妃语言库：**`hua_fei.yaml`**（与 NPC 同目录，格式一致）
- 华妃台词由玩家在游戏对话中**自由输入**；该 YAML **尚未**注入世界 Agent Prompt
- 重生华妃人设预留于 **`characters/player_speech/hua_fei_reborn.yaml`**

## 每个 YAML 必含 `affiliation`

| 字段 | 含义 |
|------|------|
| master_id / master_name | 所服侍主子 |
| allegiance | 常驻宫殿/组织 |
| allowed_places | 可出场 place_id（见 `characters/world_places.yaml`） |
| forbidden_places | 禁止出现的地点 |
| plot_rule | 一句话剧情约束（AI 与代码必读） |

## 角色列表（24）

| character_id | 显示名 | 归属概要 |
|----------------|----------|----------------|
| hua_fei | 华妃 | 玩家·翊坤宫（语言库备档，台词仍由玩家输入） |
| zhou_ninghai | 周宁海 | 华妃·翊坤宫太监 |
| song_zhi | 颂芝 | 华妃·翊坤宫贴身大宫女 |
| cao_qinmo | 曹琴默 | 前期依附华妃 |
| empress | 皇后 | 景仁宫 |
| zhen_huan | 甄嬛 | 碎玉轩 |
| jin_xi | 槿汐 | 甄嬛贴身大宫女 |
| liu_zhu | 流朱 | 甄嬛陪嫁丫鬟 |
| huan_bi | 浣碧 | 甄嬛身边丫鬟（后期果郡王府） |
| guojunwang_yunli | 果郡王 | 允礼·宗室·第13幕吹笛出场 |
| zhen_yu_rao | 甄玉娆 | 甄嬛之妹（探亲入宫，非常驻） |
| emperor | 皇帝 | 养心殿 |
| shen_meizhuang | 沈眉庄 | 存菊堂 |
| an_lingrong | 安陵容 | 延禧宫 |
| xia_dongchun | 夏冬春 | 夏常在·第3幕一丈红相关 |
| chun_changzai | 淳常在 | 方淳意·黏甄嬛·第21/27幕 |
| wen_shichu | 温实初 | 太医院 |
| su_peisheng | 苏培盛 | 御前 |
| jian_qiu | 剪秋 | 皇后·景仁宫 only |
| duan_fei | 端妃 | 延庆殿；恨华妃 |
| jing_fei | 敬妃 | 咸福宫 |
| tai_hou | 太后 | 寿康宫 |
| qi_fei | 齐妃 | 长春宫·皇后阵营 |
| qi_guiren | 祺贵人 | 储秀宫·皇后阵营 |

## 加载约定

- `digest_speech` 注入世界 Agent Prompt
- `resolve_npc_id` 纠正错宫出场（如剪秋禁翊坤宫、端妃禁翊坤宫）

## intimate_profile（旁白艳笔 · 按角色差异化）

- 侧载目录：**`characters/intimate_profiles/{character_id}.yaml`**
- 也可内嵌于本目录 YAML 的 `intimate_profile` 键；侧载优先
- **仅当** `play_settings.narrator_explicit=true` 时由 `digest_intimate_profile` 注入用户 Prompt
- **豁免**：`zhou_ninghai`、`su_peisheng`（太监）不写档案
- 格式见 `doc/skills/intimate_profile_playbook.md`、`.cursor/skills/intimate-profile-yaml/SKILL.md`
- 须含完整 `private_anatomy`（女性大小阴唇/穴口颜色，男性 `male_genitalia`）

