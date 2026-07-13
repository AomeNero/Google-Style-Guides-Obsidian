---
title: "TypeScript 风格指南导航"
category: "TypeScript"
tags: [Google, StyleGuide, TypeScript, Navigation]
---

# Google TypeScript 风格指南

本指南基于 Google 内部的 TypeScript 风格指南，但进行了适当调整以移除 Google 内部特定部分。Google 内部环境对 TypeScript 的约束可能与外部环境不同。本指南对于编写打算导入 Google 的代码特别有用，但在外部环境中可能不完全适用。

## 章节目录

### 基础部分

- [[01-introduction简介|简介]]
- [[02-source-file-basics源文件基础|源文件基础]]
- [[03-source-file-structure源文件结构|源文件结构]]

### 语言特性

- [[04-language-features语言特性|语言特性（变量、数组、对象）]]
- [[04b-classes-functions类与函数|类和函数]]
- [[04c-this-literals-control控制结构|this、字面量与控制结构]]
- [[04d-decorators-disallowed装饰器|装饰器与禁止的特性]]

### 命名规范

- [[05-naming命名规范|命名]]

### 类型系统

- [[06-type-system类型系统|类型系统]]

### 工具链要求

- [[07-toolchain-requirements工具链|工具链要求]]

### 注释与文档

- [[08-comments-documentation注释与文档|注释与文档]]

### 策略

- [[09-policies策略|策略]]

## 核心原则

1. **一致性优先**：在同一文件中保持一致的代码风格
2. **可读性优先**：代码应该易于理解和维护
3. **类型安全**：充分利用 TypeScript 的类型系统
4. **简洁性**：避免不必要的复杂性

## 术语说明

本风格指南使用 [RFC 2119](https://tools.ietf.org/html/rfc2119) 术语：

- **必须（must）**：强制性要求
- **禁止（must not）**：绝对不允许
- **应该（should）**：推荐做法，除非有充分理由否则应遵循
- **不应该（should not）**：不推荐做法，除非有充分理由
- **可以（may）**：可选做法

**偏好（prefer）** 和 **避免（avoid）** 分别对应 **应该** 和 **不应该**。

## 示例说明

所有示例都是**非规范性的**，仅用于说明风格指南的规范性语言。虽然示例遵循 Google 风格，但它们可能不是展示代码的**唯一**优雅方式。示例中的可选格式选择不应作为规则强制执行。
