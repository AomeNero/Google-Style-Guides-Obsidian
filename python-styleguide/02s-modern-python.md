---
title: "现代 Python：from __future__ imports"
category: "Python"
tags: [Google, Style Guide, Python, __future__, Modern Python]
---

# 2.20 现代 Python：from __future__ imports

新的语言版本语义更改可以通过特殊的 future import 来启用，以便在早期运行时中按文件启用它们。

## 2.20.1 定义

能够通过 `from __future__ import` 语句启用一些更现代的特性，允许提前使用预期的未来 Python 版本的特性。

## 2.20.2 优点

事实证明，这可以使运行时版本升级更加顺畅，因为可以按文件进行更改，同时声明兼容性并防止这些文件中的回归。现代代码更易维护，因为它不太可能积累在未来运行时升级期间会产生问题的技术债务。

## 2.20.3 缺点

此类代码可能无法在引入所需 future 语句之前的非常旧的解释器版本上运行。在支持极其广泛环境的项目中，这种需求更为常见。

## 2.20.4 决策

### from __future__ imports

鼓励使用 `from __future__ import` 语句。它允许给定的源文件今天就开始使用更现代的 Python 语法特性。一旦你不再需要在特性被隐藏在 `__future__` import 之后的版本上运行，请随时删除这些行。

在可能在 3.5 等旧版本（而不是 >= 3.7）上执行的代码中，导入：

```python
from __future__ import generator_stop
```

有关更多信息，请阅读 [Python future 语句定义](https://docs.python.org/3/library/__future__.html)文档。

请不要删除这些 import，直到你确信代码只在足够现代的环境中使用。即使你今天没有在代码中使用特定 future import 启用的特性，保留在文件中可以防止代码的后续修改无意中依赖旧行为。

根据需要使用其他 `from __future__` import 语句。
