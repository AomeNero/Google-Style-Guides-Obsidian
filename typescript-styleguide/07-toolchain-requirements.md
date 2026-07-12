---
title: "工具链要求"
category: "TypeScript"
tags: [Google, Style Guide, TypeScript, Toolchain, Compiler, Conformance]
---

# 工具链要求

Google 风格要求以特定方式使用一些工具，此处概述。

## TypeScript 编译器

所有 TypeScript 文件**必须**使用标准工具链通过类型检查。

### @ts-ignore

**禁止**使用 `@ts-ignore` 及其变体 `@ts-expect-error` 或 `@ts-nocheck`。

#### 为什么？

它们表面上似乎是"修复"编译器错误的简单方法，但实际上，特定的编译器错误通常是由可以更直接修复的更大问题引起的。

例如，如果您使用 `@ts-ignore` 来抑制类型错误，那么很难预测周围代码最终会看到什么类型。对于许多类型错误，[如何最好地使用 `any`](06-type-system.md#any-类型) 中的建议很有用。

您**可以**在单元测试中使用 `@ts-expect-error`，尽管通常**不应该**。`@ts-expect-error` 抑制所有错误。很容易意外地过度匹配并抑制更严重的错误。考虑以下之一：

- 当测试需要在运行时处理未检查值的 API 时，添加到预期类型或 `any` 的转换，并添加解释性注释。这将错误抑制限制在单个表达式。
- 抑制 lint 警告并记录原因，类似于[抑制 `any` lint 警告](06-type-system.md#抑制-any-lint-警告)。

## 一致性

Google TypeScript 包括几个*一致性框架*，[tsetse](https://tsetse.info) 和 [tsec](https://github.com/google/tsec)。

这些规则通常用于强制执行关键限制（如定义全局变量，可能破坏代码库）和安全模式（如使用 `eval` 或赋值给 `innerHTML`），或更宽松地用于提高代码质量。

Google 风格的 TypeScript **必须**遵守任何适用的全局或框架本地一致性规则。

---

**相关章节**

- [[06-type-system|类型系统]]
- [[08-comments-documentation|注释与文档]]
