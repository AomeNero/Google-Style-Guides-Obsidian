---
title: "线程"
category: "Python"
tags: [Google, Style Guide, Python, Threading]
---

# 2.18 线程

不要依赖内置类型的原子性。

虽然 Python 的内置数据类型（如字典）看起来具有原子操作，但在某些极端情况下它们不是原子的（例如，如果 `__hash__` 或 `__eq__` 作为 Python 方法实现），因此不应依赖它们的原子性。也不应依赖原子变量赋值（因为这又依赖于字典）。

使用 `queue` 模块的 `Queue` 数据类型作为线程间通信的首选方式。否则，使用 `threading` 模块及其锁定原语。优先使用条件变量和 `threading.Condition`，而不是使用低级锁。
