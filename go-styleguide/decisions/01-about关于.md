---
title: "Go 风格决策 - 关于"
category: "Go"
tags: [Google, Style Guide, Go, Decisions, About]
---

# Go 风格决策 - 关于

**注意：** 这是概述 Google [Go 风格](../01-overview)的系列文档的一部分。本文档是**[规范性](../01-overview#normative)但非[权威性](../01-overview#canonical)**的，并且是[核心风格指南](../guide)的附属文档。有关更多信息，请参阅[概述](../01-overview#about)。

## 文档说明

本文档包含风格决策，旨在统一并为 Go 可读性导师提供的建议提供标准指导、解释和示例。

本文档**并非详尽无遗**，并将随时间增长。如果[核心风格指南](../guide)与此处给出的建议相矛盾，**风格指南优先**，本文档应相应更新。

有关完整的 Go 风格文档集，请参阅[概述](../01-overview#about)。

## 已迁移的章节

以下章节已从风格决策迁移到指南的其他部分：

- **MixedCaps**：参见 [guide#mixed-caps](../guide/02-naming.md#mixedcaps)
- **格式化**：参见 [guide#formatting](../guide/03-formatting.md)
- **行长度**：参见 [guide#line-length](../guide/03-formatting.md#行长度)

## 文档结构

本文档涵盖以下主要主题：

1. **[命名](02-naming.md)** - 命名相关决策
2. **[注释](03-commentary.md)** - 注释规范和最佳实践
3. **[导入](04-imports.md)** - 导入管理规范
4. **[错误处理](05-errors.md)** - 错误处理相关决策
5. **[语言特性](06-language.md)** - 语言特性使用规范
6. **[常用库](07-common-libraries.md)** - 常用库使用规范
7. **[测试失败](08-test-failures.md)** - 有用的测试失败
8. **[测试结构](09-test-structure.md)** - 测试组织规范

## 与其他文档的关系

- **风格指南**：提供核心规范，所有代码都应遵循
- **风格决策**：提供具体决策的详细解释和理由
- **最佳实践**：提供常见问题的解决方案和模式

## 使用建议

- **代码作者**：熟悉核心风格指南，参考决策文档了解具体规则
- **代码审查者**：使用决策文档作为审查参考
- **可读性导师**：深入理解决策文档，保持审查标准一致
