---
title: "圆括号"
category: "Python"
tags: [Google, Style Guide, Python, Parentheses]
---

# 3.3 圆括号

谨慎使用圆括号。

在元组周围使用圆括号是可以的，尽管不是必需的。不要在 return 语句或条件语句中使用它们，除非使用圆括号进行隐式行连接或表示元组。

```python
Yes: if foo:
         bar()
     while x:
         x = bar()
     if x and y:
         bar()
     if not x:
         bar()
     # For a 1 item tuple the ()s are more visually obvious than the comma.
     onesie = (foo,)
     return foo
     return spam, beans
     return (spam, beans)
     for (x, y) in dict.items(): ...
```

```python
No:  if (x):
         bar()
     if not(x):
         bar()
     return (foo)
```
