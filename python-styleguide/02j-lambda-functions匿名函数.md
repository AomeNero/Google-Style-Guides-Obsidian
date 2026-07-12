---
title: "Lambda 函数"
category: "Python"
tags: [Google, Style Guide, Python, Lambda]
---

# 2.10 Lambda 函数

适用于单行代码。优先使用生成器表达式而不是带有 `lambda` 的 `map()` 或 `filter()`。

## 2.10.1 定义

Lambda 在表达式中定义匿名函数，而不是语句。

## 2.10.2 优点

方便。

## 2.10.3 缺点

比局部函数更难阅读和调试。缺少名称意味着堆栈跟踪更难理解。表达能力有限，因为函数只能包含一个表达式。

## 2.10.4 决策

允许使用 Lambda。如果 lambda 函数内的代码跨越多行或超过 60-80 个字符，最好将其定义为常规[嵌套函数](#lexical-scoping)。

对于常见操作（如乘法），使用 `operator` 模块中的函数而不是 lambda 函数。例如，优先使用 `operator.mul` 而不是 `lambda x, y: x * y`。
