---
title: "Go 风格指南导航"
category: "Go"
tags: [Google, StyleGuide, Go, Navigation]
---

# Go 风格指南导航

## 文档结构

本笔记库包含 Google Go 风格指南的完整中文翻译，组织结构如下：

### 主要文档

| 文档 | 说明 | 受众 |
|------|------|------|
| [[01-overview概述]] | 风格指南的整体介绍和文档说明 | 所有人 |
| [[guide/01-introduction简介]] | 核心风格规范（规范性且权威） | 所有人 |
| [[decisions/01-about关于]] | 具体风格点的决策和理由 | 可读性导师 |
| [[best-practices/01-about关于]] | 常见问题的解决方案和模式 | 所有人 |

### 风格指南 (Guide)

核心风格规范，所有 Go 代码都应遵循：

- [[guide/01-introduction简介|引言]] - 风格原则概述
- [[guide/02-naming命名|命名规范]] - 命名相关规范
- [[guide/03-formatting格式化|格式化]] - 代码格式化要求
- [[guide/04-programming编程实践|编程实践]] - 编程实践指南

### 风格决策 (Decisions)

具体的风格决策和详细说明：

- [[decisions/01-about关于|关于]] - 文档说明
- [[decisions/02-naming命名决策|命名]] - 命名详细决策
- [[decisions/03-commentary注释|注释]] - 注释规范
- [[decisions/04-imports导入|导入]] - 导入管理
- [[decisions/05-errors错误处理|错误处理]] - 错误处理规范
- [[decisions/06-language语言特性|语言特性]] - 语言特性使用
- [[decisions/07-common-libraries常用库|常用库]] - 常用库使用规范
- [[decisions/08-test-failures测试失败|测试失败]] - 有用的测试失败
- [[decisions/09-test-structure测试结构|测试结构]] - 测试组织规范

### 最佳实践 (BestPractices)

常见问题的解决方案和模式：

- [[best-practices/01-about关于|关于]] - 文档说明
- [[best-practices/02-naming命名|命名]] - 命名最佳实践
- [[best-practices/03-package-size包大小|包大小]] - 包组织建议
- [[best-practices/04-imports导入|导入]] - 导入最佳实践
- [[best-practices/05-error-handling错误处理|错误处理]] - 错误处理模式
- [[best-practices/06-documentation文档|文档]] - 文档编写规范
- [[best-practices/07-variable-declarations变量声明|变量声明]] - 变量声明规范
- [[best-practices/08-function-args函数参数|函数参数]] - 函数参数设计
- [[best-practices/09-complex-clis复杂CLI|复杂CLI]] - 命令行接口设计
- [[best-practices/10-tests测试|测试]] - 测试最佳实践
- [[best-practices/11-string-concat字符串拼接|字符串拼接]] - 字符串处理
- [[best-practices/12-global-state全局状态|全局状态]] - 全局状态管理
- [[best-practices/13-interfaces接口|接口]] - 接口设计

## 文档关系

```
概述 (01-overview)
├── 风格指南 (guide/) - 核心规范
│   ├── 引言和原则
│   ├── 命名规范
│   ├── 格式化
│   └── 编程实践
├── 风格决策 (decisions/) - 详细决策
│   ├── 命名决策
│   ├── 注释规范
│   ├── 错误处理
│   └── 测试结构
└── 最佳实践 (best-practices/) - 实用指南
    ├── 错误处理模式
    ├── 文档规范
    ├── 测试实践
    └── 接口设计
```

## 快速参考

### 核心原则

1. **清晰性** - 代码的目的和理由对读者清晰
2. **简洁性** - 以最简单的方式完成目标
3. **精炼性** - 高信噪比
4. **可维护性** - 易于维护
5. **一致性** - 与更广泛的代码库保持一致

### 关键规范

- 使用 `gofmt` 格式化代码
- 使用 `MixedCaps` 而非下划线
- 命名应简洁且具有描述性
- 错误处理要明确
- 测试要有用且可维护

## 参考资源

- [Effective Go](https://go.dev/doc/effective_go)
- [Go 语言规范](https://go.dev/ref/spec)
- [Go FAQ](https://go.dev/doc/faq)
- [Go 内存模型](https://go.dev/ref/mem)
- [Go Proverbs](https://go-proverbs.github.io/)
