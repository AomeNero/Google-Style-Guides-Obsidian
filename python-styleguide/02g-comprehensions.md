---
title: "推导式与生成器表达式"
category: "Python"
tags: [Google, Style Guide, Python, Comprehensions, Generator Expressions]
---

# 2.7 推导式与生成器表达式

在简单情况下可以使用。

## 2.7.1 定义

列表、字典和集合推导式以及生成器表达式提供了一种简洁高效的方式来创建容器类型和迭代器，而无需使用传统循环、`map()`、`filter()` 或 `lambda`。

## 2.7.2 优点

简单的推导式可以比其他字典、列表或集合创建技术更清晰、更简单。生成器表达式可以非常高效，因为它们完全避免了列表的创建。

## 2.7.3 缺点

复杂的推导式或生成器表达式可能难以阅读。

## 2.7.4 决策

允许使用推导式，但不允许使用多个 `for` 子句或过滤器表达式。优化可读性，而不是简洁性。

```python
Yes:
  result = [mapping_expr for value in iterable if filter_expr]

  result = [
      is_valid(metric={'key': value})
      for value in interesting_iterable
      if a_longer_filter_expression(value)
  ]

  descriptive_name = [
      transform({'key': key, 'value': value}, color='black')
      for key, value in generate_iterable(some_input)
      if complicated_condition_is_met(key, value)
  ]

  result = []
  for x in range(10):
    for y in range(5):
      if x * y > 10:
        result.append((x, y))

  return {
      x: complicated_transform(x)
      for x in long_generator_function(parameter)
      if x is not None
  }

  return (x**2 for x in range(10))

  unique_names = {user.name for user in users if user is not None}
```

```python
No:
  result = [(x, y) for x in range(10) for y in range(5) if x * y > 10]

  return (
      (x, y, z)
      for x in range(5)
      for y in range(5)
      if x != y
      for z in range(5)
      if y != z
  )
```
