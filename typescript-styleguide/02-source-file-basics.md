---
title: "源文件基础"
category: "TypeScript"
tags: [Google, Style Guide, TypeScript, Source File, Encoding]
---

# 源文件基础

## 文件编码：UTF-8

源文件**必须**使用 **UTF-8** 编码。

### 空白字符

除了行终止符序列外，ASCII 水平空格字符（0x20）是源文件中唯一允许出现的空白字符。这意味着字符串字面量中的所有其他空白字符都**必须**转义。

### 特殊转义序列

对于任何具有特殊转义序列的字符（`\'`、`\"`、`\\`、`\b`、`\f`、`\n`、`\r`、`\t`、`\v`），**必须**使用该转义序列，而不是对应的数字转义（例如 `\x0a`、`
` 或 `\u{a}`）。**禁止**使用遗留的八进制转义。

### 非 ASCII 字符

对于其余非 ASCII 字符，使用实际的 Unicode 字符（例如 `∞`）。对于不可打印字符，可以使用等效的十六进制或 Unicode 转义（例如 `∞`），并附带解释性注释。

```typescript
// 即使没有注释也非常清晰。
const units = 'μs';

// 对不可打印字符使用转义。
const output = '﻿' + content;  // 字节顺序标记
```

```typescript
// 即使有注释也难以阅读且容易出错。
const units = 'μs'; // 希腊字母 mu，'s'

// 读者完全不知道这是什么。
const output = '﻿' + content;
```

---

**相关章节**

- [[01-introduction|简介]]
- [[03-source-file-structure|源文件结构]]
