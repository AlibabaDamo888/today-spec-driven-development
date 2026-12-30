---
name: spec-driven-development
description: "动代码之前先写规格：目标、技术栈、边界、成功标准、不做什么，写清了再开工，规格随改动更新。用户说「先写个规格再动手」时用。"
metadata:
  version: "today.1"
  today:
    category: coding
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# spec-driven-development（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：开新项目、新功能或大改动
- **用**：需求含糊、说不清
- **用**：要写 PRD / 需求文档
- **不用**：小改动、改个文案
- **不用**：已经有成熟 spec 的任务

## 怎么做

1. 写目标与成功标准（怎么算做完）。
2. 写技术栈、项目结构、命令、代码风格、测试策略。
3. 写边界：能改什么、不能改什么、不做什么。
4. 列待确认问题，和用户确认后再进入实现；后续变更以「改规格」的方式记录。

## 规则

- 没有规格不动手写代码。
- 成功标准必须可验证。
- 规格变了要回写，别让文档和代码脱节。
