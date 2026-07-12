---
title: "Imports"
category: "Python"
tags: [Google, Style Guide, Python, Imports]
---

# 2.2 Imports

仅对包和模块使用 `import` 语句，不要用于单个类型、类或函数。

## 2.2.1 定义

从一个模块到另一个模块共享代码的可复用机制。

## 2.2.2 优点

命名空间管理约定简单。每个标识符的来源以一致的方式表示；`x.Obj` 表示对象 `Obj` 定义在模块 `x` 中。

## 2.2.3 缺点

模块名称仍可能冲突。某些模块名称不方便地长。

## 2.2.4 决策

*   使用 `import x` 导入包和模块。
*   使用 `from x import y`，其中 `x` 是包前缀，`y` 是不带前缀的模块名称。
*   在以下任何情况下使用 `from x import y as z`：
    -   两个名为 `y` 的模块要被导入。
    -   `y` 与当前模块中定义的顶层名称冲突。
    -   `y` 与作为公共 API 一部分的常见参数名称冲突（例如 `features`）。
    -   `y` 是一个不方便地长的名称。
    -   `y` 在你的代码上下文中过于通用（例如 `from storage.file_system import options as fs_options`）。
*   仅当 `z` 是标准缩写时才使用 `import y as z`（例如 `import numpy as np`）。

例如，模块 `sound.effects.echo` 可以按如下方式导入：

```python
from sound.effects import echo
...
echo.EchoFilter(input, output, delay=0.7, atten=4)
```

不要在 import 中使用相对名称。即使模块在同一包中，也要使用完整的包名。这有助于防止意外地两次导入包。

### 2.2.4.1 豁免

此规则的豁免：

*   以下模块中的符号用于支持静态分析和类型检查：
    *   [`typing` 模块](#typing-imports)
    *   [`collections.abc` 模块](#typing-imports)
    *   [`typing_extensions` 模块](https://github.com/python/typing_extensions/blob/main/README.md)
*   来自 [six.moves 模块](https://six.readthedocs.io/#module-six.moves) 的重定向。
