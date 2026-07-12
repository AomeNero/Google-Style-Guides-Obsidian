---
title: "函数和方法 Decorator"
category: "Python"
tags: [Google, Style Guide, Python, Decorators]
---

# 2.17 函数和方法 Decorator

在有明显优势时谨慎使用 decorator。避免 `staticmethod` 并限制 `classmethod` 的使用。

## 2.17.1 定义

[函数和方法的 Decorator](https://docs.python.org/3/glossary.html#term-decorator)（也称为 "`@` 表示法"）。一个常见的 decorator 是 `@property`，用于将普通方法转换为动态计算的属性。然而，decorator 语法也允许用户定义的 decorator。具体来说，对于某个函数 `my_decorator`：

```python
class C:
    @my_decorator
    def method(self):
        # method body ...
```

等价于：

```python
class C:
    def method(self):
        # method body ...
    method = my_decorator(method)
```

## 2.17.2 优点

优雅地指定对方法的某种转换；转换可能消除一些重复代码、强制不变量等。

## 2.17.3 缺点

Decorators 可以对函数的参数或返回值执行任意操作，导致令人惊讶的隐式行为。此外，decorator 在对象定义时执行。对于模块级对象（类、模块函数……），这发生在导入时。decorator 代码中的失败几乎不可能恢复。

## 2.17.4 决策

在有明显优势时谨慎使用 decorator。Decorators 应遵循与函数相同的导入和命名准则。decorator docstring 应清楚说明该函数是一个 decorator。为 decorator 编写单元测试。

避免在 decorator 本身中使用外部依赖（例如，不要依赖文件、套接字、数据库连接等），因为它们在 decorator 运行时可能不可用（在导入时，可能来自 `pydoc` 或其他工具）。使用有效参数调用 decorator 应（尽可能）保证在所有情况下成功。

Decorators 是"顶层代码"的特殊情况——有关更多讨论，请参见 [main](#main)。

永远不要使用 `staticmethod`，除非为了与现有库中定义的 API 集成而被迫使用。改用模块级函数。

仅在编写命名构造函数或修改必要的全局状态（如进程级缓存）的类特定例程时使用 `classmethod`。
