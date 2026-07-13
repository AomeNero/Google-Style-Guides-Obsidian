---
title: "R 风格指南导航"
category: "R"
tags: [导航, R, StyleGuide]
created: 2026-07-13
---

# R 风格指南

> 源自 Google R StyleGuide，基于 [Tidyverse StyleGuide](https://style.tidyverse.org/) 修改而来。

## 章节索引

| 章节 | 说明 |
|------|------|
| [[r-style-guide-R风格指南#命名约定\|命名约定]] | BigCamelCase 函数命名、私有函数前缀 |
| [[r-style-guide-R风格指南#不要使用 attach()\|不要使用 attach()]] | 避免 attach() 引发的错误 |
| [[r-style-guide-R风格指南#Pipe\|Pipe]] | 右赋值、显式返回、namespace 限定 |
| [[r-style-guide-R风格指南#文档\|文档]] | 包级别文档要求 |

## 核心要点速览

- **函数命名**：使用 `BigCamelCase`
- **私有函数**：以点号 `.` 开头
- **禁止**：右赋值 (`->`)、隐式返回、`attach()`
- **namespace**：始终使用 `::` 显式限定外部函数
- **文档**：每个包必须包含 `packagename-package.R` 文档文件

## 关联资源

- [[../index|风格指南总目录]]
- [Tidyverse StyleGuide](https://style.tidyverse.org/)
- [Google R StyleGuide 原文](https://google.github.io/styleguide/Rguide.html)
