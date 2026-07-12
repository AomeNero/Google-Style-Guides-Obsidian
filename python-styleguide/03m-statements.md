---
title: "语句"
category: "Python"
tags: [Google, Style Guide, Python, Statements]
---

# 3.14 语句

通常每行只有一条语句。

但是，你可以将测试的结果与测试放在同一行，前提是整个语句适合一行。特别是，你永远不能对 `try`/`except` 这样做，因为 `try` 和 `except` 不能同时放在同一行，而且你只能在没有 `else` 的情况下对 `if` 这样做。

```python
Yes:

  if foo: bar(foo)
```

```python
No:

  if foo: bar(foo)
  else:   baz(foo)

  try:               bar(foo)
  except ValueError: baz(foo)

  try:
      bar(foo)
  except ValueError: baz(foo)
```
