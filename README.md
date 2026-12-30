# today-spec-driven-development

```yaml
skill: spec-driven-development
repo: https://github.com/AlibabaDamo888/today-spec-driven-development
for: Today (todayai.cn) local skill
category: coding
what: "动代码之前先写规格：目标、技术栈、边界、成功标准、不做什么，写清了再开工，规格随改动更新。"
use_when:
  - "开新项目、新功能或大改动"
  - "需求含糊、说不清"
  - "要写 PRD / 需求文档"
not_for:
  - "小改动、改个文案"
  - "已经有成熟 spec 的任务"
triggers:
  - "先写个规格再动手"
  - "帮我写需求文档"
  - "这个功能怎么定范围"
  - "写个 spec"
skill_path: ~/.today/skills/user/spec-driven-development/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-spec-driven-development.git ~/.today/skills/user/spec-driven-development
commands:
  - "读 references/upstream-skill.md 的完整流程（addyosmani/agent-skills）"
input: "想法、需求或项目说明"
output: "一份结构化规格文档"
runtime: "纯提示词"
upstream: https://github.com/addyosmani/agent-skills
upstream_stars: "127125"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)（2026-12-28：127125 ★ · MIT · 最近更新 2026-12-23）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-spec-driven-development.git ~/.today/skills/user/spec-driven-development
```

说「先写规格」，把想法讲清楚就行。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

## 许可证

MIT，见 `LICENSE`。
