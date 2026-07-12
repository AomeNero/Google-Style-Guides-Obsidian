---
title: "默认参数值"
category: "Python"
tags: [Google, Style Guide, Python, Default Arguments]
---

# 2.12 默认参数值

在大多数情况下可以使用。

## 2.12.1 定义

你可以在函数参数列表的末尾指定变量的值，例如 `def foo(a, b=0):`。如果 `foo` 只用一个参数调用，则 `b` 设置为 0。如果用两个参数调用，则 `b` 具有第二个参数的值。

## 2.12.2 优点

通常你有一个使用很多默认值的函数，但在极少数情况下你想覆盖默认值。默认参数值提供了一种简单的方法来做到这一点，而无需为极少数异常定义大量函数。由于 Python 不支持重载方法/函数，默认参数是"伪造"重载行为的简单方法。

## 2.12.3 缺点

默认参数在模块加载时求值一次。如果参数是可变对象（如列表或字典），这可能会导致问题。如果函数修改对象（例如，向列表追加项），则默认值会被修改。

## 2.12.4 决策

可以使用，但有以下注意事项：

不要在函数或方法定义中使用可变对象作为默认值。

```python
Yes: def foo(a, b=None):
         if b is None:
             b = []
Yes: def foo(a, b: Sequence | None = None):
         if b is None:
             b = []
Yes: def foo(a, b: Sequence = ()):  # Empty tuple OK since tuples are immutable.
         ...
```

```python
from absl import flags
_FOO = flags.DEFINE_string(...)

No:  def foo(a, b=[]):
         ...
No:  def foo(a, b=time.time()):  # Is `b` supposed to represent when this module was loaded?
         ...
No:  def foo(a, b=_FOO.value):  # sys.argv has not yet been parsed...
         ...
No:  def foo(a, b: Mapping = {}):  # Could still get passed to unchecked code.
         ...
```
