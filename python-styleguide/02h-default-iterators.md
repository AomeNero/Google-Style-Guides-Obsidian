---
title: "默认迭代器和运算符"
category: "Python"
tags: [Google, Style Guide, Python, Iterators, Operators]
---

# 2.8 默认迭代器和运算符

对支持它们的类型使用默认迭代器和运算符，如列表、字典和文件。

## 2.8.1 定义

容器类型（如字典和列表）定义默认迭代器和成员测试运算符（`in` 和 `not in`）。

## 2.8.2 优点

默认迭代器和运算符简单高效。它们直接表达操作，无需额外的方法调用。使用默认运算符的函数是通用的。它可以与支持该操作的任何类型一起使用。

## 2.8.3 缺点

你无法通过阅读方法名称来判断对象的类型（除非变量有类型注解）。这也是一个优点。

## 2.8.4 决策

对支持它们的类型使用默认迭代器和运算符，如列表、字典和文件。内置类型也定义了迭代器方法。优先使用这些方法而不是返回列表的方法，但你不应在迭代容器时修改它。

```python
Yes:  for key in adict: ...
      if obj in alist: ...
      for line in afile: ...
      for k, v in adict.items(): ...
```

```python
No:   for key in adict.keys(): ...
      for line in afile.readlines(): ...
```
