---
title: "Properties"
category: "Python"
tags: [Google, Style Guide, Python, Properties]
---

# 2.13 Properties

Properties 可用于控制需要简单计算或逻辑的属性获取或设置。Property 实现必须符合常规属性访问的普遍期望：它们应该是廉价的、直接的和不出人意料的。

## 2.13.1 定义

一种将获取和设置属性的方法调用包装为标准属性访问的方式。

## 2.13.2 优点

*   允许属性访问和赋值 API，而不是 [getter 和 setter](#getters-and-setters) 方法调用。
*   可用于使属性只读。
*   允许计算延迟执行。
*   当内部实现独立于类用户发展时，提供一种维护类公共接口的方式。

## 2.13.3 缺点

*   可能隐藏副作用，就像运算符重载一样。
*   可能对子类造成混淆。

## 2.13.4 决策

允许使用 properties，但与运算符重载一样，应仅在必要时使用，并符合典型属性访问的期望；否则请遵循 [getters 和 setters](#getters-and-setters) 规则。

例如，使用 property 简单地获取和设置内部属性是不允许的：没有发生计算，因此 property 是不必要的（[改为使属性公开](#getters-and-setters)）。相比之下，使用 property 控制属性访问或计算*简单*派生值是允许的：逻辑简单且不出人意料。

Properties 应使用 `@property` [decorator](#decorators) 创建。手动实现 property descriptor 被视为[高级特性](#power-features)。

使用 properties 的继承可能不直观。不要使用 properties 实现子类可能想要覆盖和扩展的计算。
