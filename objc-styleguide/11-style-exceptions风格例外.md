---
title: "风格例外"
category: "Objective-C"
tags: [Google, Style Guide, Objective-C, Style Exceptions]
---

# 风格例外

## 标识风格例外

不期望遵守这些风格建议的代码行需要在行末使用 `// NOLINT` 或在前一行末尾使用 `// NOLINTNEXTLINE`。有时需要 Objective-C 代码的某些部分忽略这些风格建议（例如，代码可能是机器生成的，或者代码构造使得无法正确设置风格）。

该行上的 `// NOLINT` 注释或前一行上的 `// NOLINTNEXTLINE` 可用于向读者表明代码故意忽略了风格指南。此外，这些注释也可以被自动化工具（如 linter）捕获并正确处理代码。请注意，`//` 和 `NOLINT*` 之间有一个空格。
