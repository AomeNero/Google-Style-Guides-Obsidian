---
title: README 文件指南
category: Style Guide
tags:
  - Google
  - Style Guide
  - README
  - Documentation
---

# README 文件

关于 README.md 文件。

## 目录

1. [概述](#概述)
2. [可读的 README 文件](#可读的-readme-文件)
3. [将 README 放在哪里](#将-readme-放在哪里)
4. [在 README 中放什么](#在-readme-中放什么)

## 概述

README 是目录内容的简短摘要。当你查看包含目录的内容时，该文件的内容会显示在 GitHub 和 Gitiles 中。README 文件为浏览代码的人提供关键信息，特别是首次用户。

本文档涵盖如何创建可在 GitHub 和 Gitiles 中阅读的 README 文件。

## 可读的 README 文件

**README 文件必须命名为 `README.md`。** 文件名*必须*以 `.md` 扩展名结尾，并且区分大小写。

例如，文件 /README.md 在你查看包含目录的内容时会被渲染：

https://github.com/google/styleguide/tree/gh-pages

同样，`HEAD` 引用处的 `README.md` 在 Gitiles 显示仓库索引时会被渲染：

https://gerrit.googlesource.com/gitiles/

## 将 README 放在哪里

与所有其他 Markdown 文件不同，`README.md` 文件不应位于产品或库的文档目录内。`README.md` 文件应位于产品或库实际代码库的顶层目录中。

代码包的所有顶层目录都应有一个最新的 `README.md` 文件。这对于为其他团队提供接口的包目录尤其重要。

## 在 README 中放什么

至少，你的 `README.md` 文件应包含指向你的用户和/或团队文档的链接。

每个包级别的 `README.md` 应包含或指向以下信息：

1.  此包或库中包含什么以及它的用途。
2.  联系人。
3.  此包或库是否已弃用，或不适合公开发布等状态。
4.  如何使用包或库。示例包括示例代码、可复制的 `bazel run` 或 `bazel test` 命令等。
5.  相关文档链接。
