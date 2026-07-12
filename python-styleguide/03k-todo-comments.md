---
title: "TODO 注释"
category: "Python"
tags: [Google, Style Guide, Python, TODO]
---

# 3.12 TODO 注释

对临时代码、短期解决方案或足够好但不完美的代码使用 `TODO` 注释。

`TODO` 注释以全大写的 `TODO` 一词开头，后跟冒号，以及包含上下文的资源链接，理想情况下是 bug 引用。bug 引用是首选，因为 bug 被跟踪并有后续评论。在这段上下文之后，用连字符 `-` 引入的解释性字符串。目的是拥有一致的 `TODO` 格式，可以搜索以找到如何获取更多详细信息。

```python
# TODO: crbug.com/192795 - Investigate cpufreq optimizations.
```

旧式风格，以前推荐，但不鼓励在新代码中使用：

```python
# TODO(crbug.com/192795): Investigate cpufreq optimizations.
# TODO(yourusername): Use a "\*" here for concatenation operator.
```

避免添加引用个人或团队作为上下文的 TODO：

```python
# TODO: @yourusername - File an issue and use a '*' for repetition.
```

如果你的 `TODO` 是"在将来的日期做某事"的形式，请确保你包含非常具体的日期（"Fix by November 2009"）或非常具体的事件（"Remove this code when all clients can handle XML responses."），以便未来的代码维护者能够理解。Issue 是跟踪此类内容的理想选择。
