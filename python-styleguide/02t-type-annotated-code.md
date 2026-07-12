---
title: "类型注解代码"
category: "Python"
tags: [Google, Style Guide, Python, Type Annotations, Type Hints]
---

# 2.21 类型注解代码

你可以使用[类型提示](https://docs.python.org/3/library/typing.html)注解 Python 代码。使用类型检查工具（如 [pytype](https://github.com/google/pytype)）在构建时对代码进行类型检查。在大多数情况下，在可行的情况下，类型注解位于源文件中。对于第三方或扩展模块，注解可以位于 [stub `.pyi` 文件](https://peps.python.org/pep-0484/#stub-files)中。

## 2.21.1 定义

类型注解（或"类型提示"）用于函数或方法参数和返回值：

```python
def func(a: int) -> list[int]:
```

你也可以使用类似语法声明变量的类型：

```python
a: SomeType = some_func()
```

## 2.21.2 优点

类型注解提高了代码的可读性和可维护性。类型检查器会将许多运行时错误转换为构建时错误，并减少你使用[高级特性](#power-features)的能力。

## 2.21.3 缺点

你必须保持类型声明是最新的。你可能会看到你认为是有效代码的类型错误。使用[类型检查器](https://github.com/google/pytype)可能会减少你使用[高级特性](#power-features)的能力。

## 2.21.4 决策

强烈建议在更新代码时启用 Python 类型分析。在添加或修改公共 API 时，包含类型注解并在构建系统中通过 pytype 启用检查。由于静态分析对 Python 来说相对较新，我们承认不希望的副作用（如错误推断的类型）可能会阻止某些项目的采用。在这些情况下，鼓励作者在 BUILD 文件或代码本身中添加带有 TODO 或链接到 bug 的注释，描述当前阻止类型注解采用的问题。
