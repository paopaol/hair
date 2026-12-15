---
name: cpp-developer
description: 编写、重构、审查、调试 C++ 代码，处理 Qt 生命周期与信号槽、编译与链接问题时使用
---

# C++ 开发

写新功能、设计性修改或处理架构与设计问题，先走 `cpp-oop-architect` 输出设计再编码；非设计性小修可跳过设计模板，但仍遵守其设计铁律。写、改、审查任何 C++ 代码按 [references/core.md](references/core.md) 逐条回答；审查代码把 `cpp-oop-architect` 的设计铁律作为设计判据（不输出设计模板）。

| 任务 | 读取/执行 |
|------|-----------|
| 写、改、审查任何 C++ 代码 | [references/core.md](references/core.md)（必读） |
| 写新功能、设计性修改或设计问题 | 先走 `cpp-oop-architect` |
| 审查代码（含设计质量） | `cpp-oop-architect` 设计铁律 + core.md（不强制设计模板） |
| 涉及 Qt（QObject 生命周期、信号槽、QString、moc） | [references/qt.md](references/qt.md) |
| 编译/链接错误、常见编码错误、调试 | [references/troubleshooting.md](references/troubleshooting.md) |

审查代码时，同时用 [references/troubleshooting.md](references/troubleshooting.md) 的错误表逐项扫描。