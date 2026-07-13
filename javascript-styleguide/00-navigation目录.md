---
title: "JavaScript 风格指南导航"
category: "JavaScript"
tags: [Google, StyleGuide, JavaScript, Navigation]
---

# Google JavaScript 风格指南

> **注意**：本指南已不再更新。Google 建议迁移到 TypeScript，并参考 [TypeScript 风格指南](https://google.github.io/styleguide/tsguide.html)。

## 章节导航

### 基础部分
- [[01-introduction简介|1 简介]] - 指南概述和术语说明
- [[02-source-file-basics源文件基础|2 源文件基础]] - 文件名、编码、特殊字符
- [[03-source-file-structure源文件结构|3 源文件结构]] - 文件组织和模块系统

### 核心规范
- [[04-formatting格式化|4 格式化]] - 代码格式化规则
- [[05-language-features语言特性|5 语言特性]] - JavaScript 语言特性的使用规范
- [[06-naming命名规范|6 命名规范]] - 标识符命名规则
- [[07-jsdoc文档注释|7 JSDoc]] - 文档注释规范

### 政策与附录
- [[08-policies策略|8 政策]] - 风格指南的执行政策
- [[09-appendices附录|9 附录]] - JSDoc 标签参考和工具说明

## 快速参考

### 文件命名
- 全小写字母
- 可使用下划线 (`_`) 或连字符 (`-`)
- 扩展名必须是 `.js`

### 编码格式
- UTF-8 编码
- 使用 ASCII 空格 (0x20)
- 不使用制表符缩进

### 代码格式
- 缩进：+2 空格
- 行宽限制：80 列
- 使用分号
- 每行一条语句

### 命名约定
| 类型 | 格式 | 示例 |
|------|------|------|
| 类名 | UpperCamelCase | `MyClass` |
| 方法名 | lowerCamelCase | `myMethod` |
| 常量名 | CONSTANT_CASE | `MAX_SIZE` |
| 枚举名 | UpperCamelCase | `ColorEnum` |
| 枚举值 | CONSTANT_CASE | `RED` |

### 变量声明
- 优先使用 `const`
- 需要重新赋值时使用 `let`
- 禁止使用 `var`
