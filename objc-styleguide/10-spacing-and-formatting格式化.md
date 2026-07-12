---
title: "空格与格式"
category: "Objective-C"
tags: [Google, Style Guide, Objective-C, Spacing, Formatting]
---

# 空格与格式

## 空格与制表符

仅使用空格，每次缩进 2 个空格。我们使用空格进行缩进。不要在代码中使用制表符。

您应将编辑器设置为在按 Tab 键时输出空格，并修剪行尾的空格。

## 行长度

Objective-C 文件的最大行长度为 100 列。

## 方法声明和定义

`-` 或 `+` 与返回类型之间应使用一个空格。通常，参数列表中不应有空格，参数之间除外。

方法应如下所示：

```objectivec
// GOOD:

- (void)doSomethingWithString:(NSString *)theString {
  ...
}
```

星号之前的空格是可选的。添加新代码时，与周围文件的风格保持一致。

如果方法声明无法放在一行上，请将每个参数放在自己的行上。除第一行外，所有行都应缩进至少四个空格。参数前的冒号应在所有行上对齐。如果方法声明第一行上的参数前的冒号位置使得冒号对齐会导致后续行的缩进少于四个空格，则冒号对齐仅对除第一行之外的所有行是必需的。如果方法声明或定义中 `:` 之后声明的参数会导致超出行限制，请将内容换行到下一行，缩进至少四个空格。

```objectivec
// GOOD:

- (void)doSomethingWithFoo:(GTMFoo *)theFoo
                      rect:(NSRect)theRect
                  interval:(float)theInterval {
  ...
}

- (void)shortKeyword:(GTMFoo *)theFoo
            longerKeyword:(NSRect)theRect
    someEvenLongerKeyword:(float)theInterval
                    error:(NSError **)theError {
  ...
}

- (id<UIAdaptivePresentationControllerDelegate>)
    adaptivePresentationControllerDelegateForViewController:(UIViewController *)viewController;

- (void)presentWithAdaptivePresentationControllerDelegate:
    (id<UIAdaptivePresentationControllerDelegate>)delegate;

- (void)updateContentHeaderViewForExpansionToContentOffset:(CGPoint)contentOffset
                                            withController:
                                                (GTMCollectionExpansionController *)controller;
```

## 函数声明和定义

优先将返回类型与函数名放在同一行，如果参数可以放在同一行，则将所有参数附加在同一行。如果参数列表无法放在一行上，请像在[函数调用](#函数调用)中一样换行。

```objectivec
// GOOD:

NSString *GTMVersionString(int majorVersion, int minorVersion) {
  ...
}

void GTMSerializeDictionaryToFileOnDispatchQueue(
    NSDictionary<NSString *, NSString *> *dictionary,
    NSString *filename,
    dispatch_queue_t queue) {
  ...
}
```

函数声明和定义还应满足以下条件：

*   左括号必须始终与函数名在同一行。
*   如果无法将返回类型和函数名放在一行上，请在它们之间换行，不要缩进函数名。
*   左括号之前不应有空格。
*   函数括号和参数之间不应有空格。
*   左花括号始终在函数声明最后一行的末尾，而不是下一行的开头。
*   右花括号单独在最后一行或与左花括号在同一行。
*   右括号和左花括号之间应有一个空格。
*   所有参数应尽可能对齐。
*   函数作用域应缩进 2 个空格。
*   换行的参数应缩进 4 个空格。

## 条件语句

在 `if`、`while`、`for` 和 `switch` 之后以及比较运算符周围包含空格。

```objectivec
// GOOD:

for (int i = 0; i < 5; ++i) {
}

while (test) {};
```

当循环体或条件语句可以放在一行上时，可以省略花括号。

```objectivec
// GOOD:

if (hasSillyName) LaughOutLoud();

for (int i = 0; i < 10; i++) {
  BlowTheHorn();
}
```

```objectivec
// AVOID:

if (hasSillyName)
  LaughOutLoud();               // AVOID.

for (int i = 0; i < 10; i++)
  BlowTheHorn();                // AVOID.
```

如果 `if` 子句有 `else` 子句，两个子句都应使用花括号。

```objectivec
// GOOD:

if (hasBaz) {
  foo();
} else {  // The else goes on the same line as the closing brace.
  bar();
}
```

```objectivec
// AVOID:

if (hasBaz) foo();
else bar();        // AVOID.

if (hasBaz) {
  foo();
} else bar();      // AVOID.
```

故意贯穿到下一个 case 的情况应使用注释记录，除非该 case 在下一个 case 之前没有中间代码。

```objectivec
// GOOD:

switch (i) {
  case 1:
    ...
    break;
  case 2:
    j++;
    // Falls through.
  case 3: {
    int k;
    ...
    break;
  }
  case 4:
  case 5:
  case 6: break;
}
```

## 表达式

在二元运算符和赋值周围使用空格。一元运算符省略空格。不要在括号内添加空格。

```objectivec
// GOOD:

x = 0;
v = w * x + y / z;
v = -y * (x + z);
```

表达式中的因子可以省略空格。

```objectivec
// GOOD:

v = w*x + y/z;
```

## 方法调用

方法调用的格式应与方法声明类似。

当有格式化风格选择时，遵循给定源文件中已使用的约定。调用应将所有参数放在一行上：

```objectivec
// GOOD:

[myObject doFooWith:arg1 name:arg2 error:arg3];
```

或者每行一个参数，冒号对齐：

```objectivec
// GOOD:

[myObject doFooWith:arg1
               name:arg2
              error:arg3];
```

不要使用以下任何风格：

```objectivec
// AVOID:

[myObject doFooWith:arg1 name:arg2  // some lines with >1 arg
              error:arg3];

[myObject doFooWith:arg1
               name:arg2 error:arg3];

[myObject doFooWith:arg1
          name:arg2  // aligning keywords instead of colons
          error:arg3];
```

与声明和定义一样，当第一个关键字比其他关键字短时，将后续行缩进至少四个空格，保持冒号对齐：

```objectivec
// GOOD:

[myObj short:arg1
          longKeyword:arg2
    evenLongerKeyword:arg3
                error:arg4];
```

包含多个内联块的调用可以将其参数名左对齐在四个空格的缩进处。

## 函数调用

函数调用应在每行上包含尽可能多的参数，除非需要较短的行来提高清晰度或记录参数。

函数参数的续行可以缩进以与左括号对齐，或者可以有四个空格的缩进。

```objectivec
// GOOD:

CFArrayRef array = CFArrayCreate(kCFAllocatorDefault, objects, numberOfObjects,
                                 &kCFTypeArrayCallBacks);

NSString *string = NSLocalizedStringWithDefaultValue(@"FEET", @"DistanceTable",
    resourceBundle,  @"%@ feet", @"Distance for multiple feet");

UpdateTally(scores[x] * y + bases[x],  // Score heuristic.
            x, y, z);

TransformImage(image,
               x1, x2, x3,
               y1, y2, y3,
               z1, z2, z3);
```

使用具有描述性名称的局部变量来缩短函数调用并减少调用嵌套。

```objectivec
// GOOD:

double scoreHeuristic = scores[x] * y + bases[x];
UpdateTally(scoreHeuristic, x, y, z);
```

## 异常

格式化异常时，将 `@catch` 和 `@finally` 标签放在前一个 `}` 的同一行。在 `@` 标签和左花括号（`{`）之间以及 `@catch` 和捕获的对象声明之间添加空格。如果必须使用 Objective-C 异常，请按如下方式格式化它们。但是，请参阅[避免抛出异常](#避免抛出异常)了解不应使用异常的原因。

```objectivec
// GOOD:

@try {
  foo();
} @catch (NSException *ex) {
  bar(ex);
} @finally {
  baz();
}
```

## 函数长度

优先使用小型且专注的函数。

长函数和方法有时是合适的，因此对函数长度没有硬性限制。如果函数超过约 40 行，请考虑是否可以在不损害程序结构的情况下将其分解。

即使您的长函数现在运行良好，几个月后修改它的人可能会添加新行为。这可能导致难以发现的错误。保持函数简短且简单，使其他人更容易阅读和修改您的代码。

更新遗留代码时，还考虑将长函数分解为更小、更易管理的部分。

## 垂直空白

谨慎使用垂直空白。

为允许在屏幕上轻松查看更多代码，避免在函数花括号内放置空行。

将函数之间和代码逻辑组之间的空行限制为一到两行。
