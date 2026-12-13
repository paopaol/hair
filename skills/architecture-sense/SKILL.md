---
name: architecture-sense
description: 在已有代码上添加功能、修复缺陷或做局部修改前使用；先判断现有架构是否适配本次改动，识别职责错位、耦合过高、重复逻辑与缺失的扩展点，再决定原地修改、先重构再修改还是结构性重构。也用于用户抱怨代码是流水账、越改越乱，或询问某处改动该放在哪里时
---

# 架构感知

改已有代码前读 [references/core.md](references/core.md)，逐条回答；答不上就查代码，答完前不动手。

| 任务 | 读取 |
|------|------|
| 添加功能、修复缺陷、局部修改 | [references/core.md](references/core.md)（必读） |
| 识别坏味道、职责错位、耦合过高 | [references/diagnosis.md](references/diagnosis.md) |
| 已决定重构 | [references/refactoring.md](references/refactoring.md) |

纯文案、配置值、格式化可直接改。语言规范见对应语言 skill（C++：`cpp-developer`，Rust：`rust-developer`）。