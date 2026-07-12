---
title: "C 语言特性"
category: "Objective-C"
tags: [Google, Style Guide, Objective-C, C Language Features]
---

# C 语言特性

## 宏

避免使用宏，特别是在可以使用 `const` 变量、枚举、Xcode 代码片段或 C 函数的情况下。

宏使您看到的代码与编译器看到的代码不同。现代 C 使宏在常量和实用函数方面的传统用途变得不必要。宏只应在没有其他可用解决方案时使用。

在需要宏的地方，使用唯一的名称以避免编译单元中的符号冲突风险。如果可行，通过在使用后 `#undef` 宏来限制其作用域。

宏名称应使用 `SHOUTY_SNAKE_CASE`——所有大写字母，单词之间用下划线分隔。类似函数的宏可以使用 C 函数命名实践。不要定义看起来像 C 或 Objective-C 关键字的宏。

```objectivec
// GOOD:

#define GTM_EXPERIMENTAL_BUILD ...      // GOOD

// Assert unless X > Y
#define GTM_ASSERT_GT(X, Y) ...         // GOOD, macro style.

// Assert unless X > Y
#define GTMAssertGreaterThan(X, Y) ...  // GOOD, function style.
```

```objectivec
// AVOID:

#define kIsExperimentalBuild ...        // AVOID

#define unless(X) if(!(X))              // AVOID
```

避免展开为不平衡的 C 或 Objective-C 构造的宏。避免引入作用域或可能模糊块中值捕获的宏。

避免在头文件中生成类、属性或方法定义以用作公共 API 的宏。这些只会使代码难以理解，而且语言已经有更好的方法来实现这一点。

避免生成方法实现的宏，或生成稍后在宏外部使用的变量声明的宏。宏不应通过隐藏变量的声明位置和方式使代码难以理解。

```objectivec
// AVOID:

#define ARRAY_ADDER(CLASS) \
  -(void)add ## CLASS ## :(CLASS *)obj toArray:(NSMutableArray *)array

ARRAY_ADDER(NSString) {
  if (array.count > 5) {              // AVOID -- where is 'array' defined?
    ...
  }
}
```

可接受的宏使用示例包括基于构建设置条件编译的断言和调试日志宏——通常这些不会编译到发布版本中。

## 非标准扩展

除非另有规定，否则不得使用 C/Objective-C 的非标准扩展。

编译器支持各种不属于标准 C 的扩展。示例包括复合语句表达式（例如 `foo = ({ int x; Bar(&x); x })`）。

### `__typeof__` 关键字

在类型无助于读者理解的情况下允许使用 `__typeof__` 关键字。鼓励使用 `__typeof__` 关键字而非其他类似关键字（例如 `typeof` 关键字），因为它在所有语言变体中都受支持。

```objectivec
// GOOD:

  __weak __typeof__(self) weakSelf = self;
```

```objectivec
// AVOID:

  __typeof__(data) copiedData = [data copy];  // AVOID.
  __weak typeof(self) weakSelf = self;        // AVOID.
```

### `__auto_type` 关键字和类型推导

仅允许对块和函数指针类型的局部变量使用 `__auto_type` 关键字进行类型推导。如果块或指针类型已存在 typedef，则避免类型推导。

```objectivec
// GOOD:

__auto_type block = ^(NSString *arg1, int arg2) { ... };
__auto_type functionPointer = &MyFunction;

typedef void(^SignInCallback)(Identity *, NSError *);
SignInCallback signInCallback = ^(Identity *identity, NSError *error) { ... };
```

```objectivec
// AVOID:

__auto_type button = [self createButtonForInfo:info];
__auto_type viewController = [[MyCustomViewControllerClass alloc] initWith...];

typedef void(^SignInCallback)(Identity *, NSError *);
__auto_type signInCallback = ^(Identity *identity, NSError *error) { ... };
```

### 已批准的非标准扩展

*   `__attribute__` 关键字已获批准，因为它用于 Apple API 声明。
*   条件运算符的二元形式 `A ?: B` 已获批准。
