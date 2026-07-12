---
title: "Getters 和 Setters"
category: "Python"
tags: [Google, Style Guide, Python, Getters, Setters, Accessors]
---

# 3.15 Getters 和 Setters

当 getter 和 setter 函数（也称为访问器和修改器）为获取或设置变量的值提供有意义的角色或行为时，应使用它们。

特别是，当获取或设置变量很复杂或成本很高时（无论是当前还是在合理的未来），应使用它们。

例如，如果一对 getter/setter 只是简单地读取和写入内部属性，则应改为使内部属性公开。相比之下，如果设置变量意味着某些状态被失效或重建，则它应该是 setter 函数。函数调用暗示正在发生可能不平凡的操作。或者，当需要简单逻辑时，[properties](#properties) 可能是一个选择，或者重构以不再需要 getter 和 setter。

Getter 和 setter 应遵循[命名](#naming)准则，例如 `get_foo()` 和 `set_foo()`。

如果过去的行为允许通过 property 访问，请不要将新的 getter/setter 函数绑定到 property。任何仍尝试通过旧方法访问变量的代码应明显中断，以便他们意识到复杂性的变化。
