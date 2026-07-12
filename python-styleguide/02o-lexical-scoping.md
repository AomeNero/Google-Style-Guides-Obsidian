---
title: "词法作用域"
category: "Python"
tags: [Google, Style Guide, Python, Lexical Scoping, Closures]
---

# 2.16 词法作用域

可以使用。

## 2.16.1 定义

嵌套的 Python 函数可以引用在封闭函数中定义的变量，但不能赋值给它们。变量绑定使用词法作用域解析，即基于静态程序文本。块中对名称的任何赋值都会导致 Python 将对该名称的所有引用视为局部变量，即使使用在赋值之前。如果发生全局声明，则该名称被视为全局变量。

此功能使用的一个示例是：

```python
def get_adder(summand1: float) -> Callable[[float], float]:
    """Returns a function that adds numbers to a given number."""
    def adder(summand2: float) -> float:
        return summand1 + summand2

    return adder
```

## 2.16.2 优点

通常会产生更清晰、更优雅的代码。对经验丰富的 Lisp 和 Scheme（以及 Haskell 和 ML 等）程序员尤其令人欣慰。

## 2.16.3 缺点

可能导致令人困惑的 bug，例如这个基于 [PEP-0227](https://peps.python.org/pep-0227/) 的示例：

```python
i = 4
def foo(x: Iterable[int]):
    def bar():
        print(i, end='')
    # ...
    # A bunch of code here
    # ...
    for i in x:  # Ah, i *is* local to foo, so this is what bar sees
        print(i, end='')
    bar()
```

因此 `foo([1, 2, 3])` 将打印 `1 2 3 3`，而不是 `1 2 3 4`。

## 2.16.4 决策

可以使用。
