# 分段主线 · 双主角

完整设计见：`doc/skills/story_arc_playbook.md`、皇帝线见 `doc/skills/emperor_protagonist_playbook.md`

```
characters/story_arcs/
  flags_glossary.yaml          # 共用旗标
  hua_fei/index.yaml + arc_XX  # 华妃主角 42 幕
  emperor/index.yaml + arc_XX  # 皇帝主角 42 幕
```

- 加载：`load_arc_index(protagonist_id)` → `{pid}/index.yaml`
- 勿在根目录放置重复 arc YAML
