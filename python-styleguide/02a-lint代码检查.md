---
title: "Lint"
category: "Python"
tags: [Google, Style Guide, Python, Lint, pylint]
---

# 2.1 Lint

使用此 [pylintrc](https://google.github.io/styleguide/pylintrc) 对你的代码运行 `pylint`。

## 2.1.1 定义

`pylint` 是一个用于在 Python 源代码中查找 bug 和风格问题的工具。它能找到通常由 C 和 C++ 等动态性较低的语言的编译器捕获的问题。由于 Python 的动态特性，某些警告可能是不正确的；然而，虚假警告应该相当少见。

## 2.1.2 优点

捕获容易遗漏的错误，如拼写错误、在赋值之前使用变量等。

## 2.1.3 缺点

`pylint` 并不完美。为了利用它，有时我们需要绕过它编写代码、抑制其警告或修复它。

## 2.1.4 决策

确保你对代码运行了 `pylint`。

如果警告不合适，则抑制它们，以免隐藏其他问题。要抑制警告，你可以设置行级注释：

```python
def do_PUT(self):  # WSGI name, so pylint: disable=invalid-name
  ...
```

`pylint` 警告各由符号名称（`empty-docstring`）标识。Google 特定的警告以 `g-` 开头。

如果从符号名称无法清楚了解抑制原因，请添加解释。

以这种方式抑制的优点是我们可以轻松搜索抑制并重新审视它们。

你可以通过以下方式获取 `pylint` 警告列表：

```shell
pylint --list-msgs
```

要获取特定消息的更多信息，请使用：

```shell
pylint --help-msg=invalid-name
```

优先使用 `pylint: disable` 而不是已弃用的旧形式 `pylint: disable-msg`。

可以通过在函数开头删除变量来抑制未使用参数的警告。始终包含一条注释，解释你为什么删除它。"Unused." 就足够了。例如：

```python
def viking_cafe_order(spam: str, beans: str, eggs: str | None = None) -> str:
    del beans, eggs  # Unused by vikings.
    return spam + spam + spam
```

抑制此警告的其他常见形式包括使用 `_` 作为未使用参数的标识符，或以 `unused_` 为参数名添加前缀，或将它们赋值给 `_`。这些形式是允许的，但不再鼓励使用。这些形式会破坏按名称传递参数的调用者，并且不强制参数确实未被使用。
