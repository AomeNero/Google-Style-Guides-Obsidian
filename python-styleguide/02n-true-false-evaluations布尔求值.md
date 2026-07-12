---
title: "True/False 求值"
category: "Python"
tags: [Google, Style Guide, Python, True, False, Boolean]
---

# 2.14 True/False 求值

尽可能使用"隐式" false（有一些注意事项）。

## 2.14.1 定义

Python 在布尔上下文中将某些值求值为 `False`。一个快速的"经验法则是"所有"空"值都被视为 false，因此 `0, None, [], {}, ''` 在布尔上下文中都求值为 false。

## 2.14.2 优点

使用 Python 布尔值的条件更易读且更不易出错。在大多数情况下，它们也更快。

## 2.14.3 缺点

对 C/C++ 开发者来说可能看起来很奇怪。

## 2.14.4 决策

尽可能使用"隐式" false，例如 `if foo:` 而不是 `if foo != []:`。但你应该记住一些注意事项：

-   始终使用 `if foo is None:`（或 `is not None`）来检查 `None` 值。例如，当测试默认为 `None` 的变量或参数是否被设置为其他值时。另一个值可能在布尔上下文中为 false！

-   永远不要使用 `==` 将布尔变量与 `False` 比较。改用 `if not x:`。如果你需要区分 `False` 和 `None`，则链式表达式，例如 `if not x and x is not None:`。

-   对于序列（字符串、列表、元组），利用空序列为 false 的事实，因此 `if seq:` 和 `if not seq:` 分别优于 `if len(seq):` 和 `if not len(seq):`。

-   处理整数时，隐式 false 可能涉及更多风险而不是收益（即，意外地将 `None` 视为 0）。你可以将已知为整数（且不是 `len()` 的结果）的值与整数 0 进行比较。

    ```python
    Yes: if not users:
             print('no users')

         if i % 10 == 0:
             self.handle_multiple_of_ten()

         def f(x=None):
             if x is None:
                 x = []
    ```

    ```python
    No:  if len(users) == 0:
             print('no users')

         if not i % 10:
             self.handle_multiple_of_ten()

         def f(x=None):
             x = x or []
    ```

-   注意 `'0'`（即 `0` 作为字符串）求值为 true。

-   注意 Numpy 数组在隐式布尔上下文中可能引发异常。在测试 `np.array` 是否为空时，优先使用 `.size` 属性（例如 `if not users.size`）。
