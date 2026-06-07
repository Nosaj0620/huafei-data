# intimate_profiles

旁白艳笔（`narrator_explicit`）开启时，按角色注入 Prompt 的艳笔档案。

- 文件：`{character_id}.yaml`，顶层含 `character_id` + `intimate_profile`
- 23 角色：除太监 `zhou_ninghai`、`su_peisheng`
- 格式：见 `doc/skills/intimate_profile_playbook.md`
- 加载：`backend/agents/intimate_profile.py`

重新 bootstrap（会覆盖）：

```bash
cd backend && python scripts/bootstrap_intimate_profiles.py
```
