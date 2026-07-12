---
title: "类型与声明"
category: "Objective-C"
tags: [Google, Style Guide, Objective-C, Types, Declarations]
---

# 类型与声明

## 方法声明

如[示例](#示例)所示，`@interface` 声明中推荐的声明顺序是：属性、类方法、初始化器，最后是实例方法。类方法部分应以任何便利构造函数开头。

## 局部变量

在尽可能窄的实际作用域中声明变量，并靠近其使用位置。在声明中初始化变量。

```objectivec
// GOOD:

CLLocation *location = [self lastKnownLocation];
for (int meters = 1; meters < 10; meters++) {
  reportFrogsWithinRadius(location, meters);
}
```

有时，效率会使在使用作用域之外声明变量更为合适。此示例将 meters 的声明与初始化分开，并且在每次循环时不必要地发送 lastKnownLocation 消息：

```objectivec
// AVOID:

int meters;                                         // AVOID.
for (meters = 1; meters < 10; meters++) {
  CLLocation *location = [self lastKnownLocation];  // AVOID.
  reportFrogsWithinRadius(location, meters);
}
```

在自动引用计数下，指向 Objective-C 对象的强指针和弱指针会自动初始化为 `nil`，因此对于这些常见情况不需要显式初始化为 `nil`。但是，对于许多 Objective-C 指针类型，包括使用 `__unsafe_unretained` 所有权限定符声明的对象指针和 CoreFoundation 对象指针类型，**不会**发生自动初始化。如有疑问，优先初始化所有 Objective-C 局部变量。

## 静态变量

当实现文件中的文件作用域变量/常量声明不需要在该文件之外引用时，将它们声明为静态的（或在 Objective-C++ 中使用匿名命名空间）。不要在 .h 文件中声明具有静态存储持续时间（或在 Objective-C++ 中的匿名命名空间中）的文件作用域变量或常量。

```objectivec
// GOOD:

// file: Foo.m
static const int FOORequestLimit = 5;
```

```objectivec
// AVOID:

// file: Foo.h
static const int FOORequestLimit = 5;  // AVOID.
```

## 无符号整数

除非与系统接口使用的类型匹配，否则避免使用无符号整数。

在使用无符号整数进行数学运算或倒计数到零时，会出现细微的错误。在数学表达式中仅依赖有符号整数，除非匹配系统接口中的 NSUInteger。

```objectivec
// GOOD:

NSUInteger numberOfObjects = array.count;
for (NSInteger counter = numberOfObjects - 1; counter >= 0; --counter)
```

```objectivec
// AVOID:

for (NSUInteger counter = numberOfObjects - 1; counter >= 0; --counter)  // AVOID.
```

无符号整数可用于标志和位掩码，尽管通常 NS_OPTIONS 或 NS_ENUM 更合适。

## 大小不一致的类型

请注意，long、NSInteger、NSUInteger 和 CGFloat 类型在 32 位和 64 位构建中的大小不同。当匹配系统接口时使用它们是合适的，但在处理需要精确大小的 API 时应避免使用，例如 proto API。

```objectivec
// GOOD:

int32_t scalar1 = proto.intValue;

int64_t scalar2 = proto.longValue;

NSUInteger numberOfObjects = array.count;

CGFloat offset = view.bounds.origin.x;
```

```objectivec
// AVOID:

NSInteger scalar2 = proto.longValue;  // AVOID.
```

文件和缓冲区大小通常超过 32 位限制，因此应使用 `int64_t` 声明，而不是 `long`、`NSInteger` 或 `NSUInteger`。

### 浮点常量

定义 `CGFloat` 常量时，请记住以下几点。

以前，对于面向 32 位平台的项目，使用 `float` 字面量（带 `f` 后缀的数字）可能是避免类型转换警告所必需的。

由于所有 Google iOS 项目现在仅面向 64 位运行时，`CGFloat` 常量可以省略后缀（使用 `double` 值）。但是，团队可以选择继续使用 `float` 数字以保持遗留代码的一致性，直到最终在所有地方迁移到 `double` 值。避免在同一代码中混合使用 `float` 和 `double` 值。

```objectivec
// GOOD:

// Good since CGFloat is double
static const CGFloat kHorizontalMargin = 8.0;
static const CGFloat kVerticalMargin = 12.0;

// This is OK as long as all values for CGFloat constants in your project are float
static const CGFloat kHorizontalMargin = 8.0f;
static const CGFloat kVerticalMargin = 12.0f;
```

```objectivec
// AVOID:

// Avoid a mixture of float and double constants
static const CGFloat kHorizontalMargin = 8.0f;
static const CGFloat kVerticalMargin = 12.0;
```
