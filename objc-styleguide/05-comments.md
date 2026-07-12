---
title: "注释"
category: "Objective-C"
tags: [Google, Style Guide, Objective-C, Comments]
---

# 注释

注释对于保持代码可读性至关重要。以下规则描述了您应该注释什么以及在哪里注释。但请记住：虽然注释很重要，但最好的代码是自文档化的。为类型和变量赋予合理的名称比使用晦涩的名称然后尝试通过注释来解释它们要好得多。

注意标点、拼写和语法；阅读写得好的注释比阅读写得差的注释更容易。

注释应像叙述性文本一样可读，使用正确的大写和标点。在许多情况下，完整的句子比句子片段更可读。较短的注释，例如代码行末尾的注释，有时可以不那么正式，但要使用一致的风格。

编写注释时，为您的读者编写：需要理解您代码的下一位贡献者。要慷慨——下一个可能就是您自己！

## 文件注释

文件可以选择性地以对其内容的描述开头。

每个文件可以按顺序包含以下项目：
- 如果需要，许可证样板。为项目使用的许可证选择适当的样板。
- 如果需要，文件内容的基本描述。

如果您对带有作者行的文件进行了重大更改，请考虑删除作者行，因为修订历史已经提供了更详细和准确的作者记录。

## 声明注释

每个非平凡的接口（公共和私有）都应有附带的注释，描述其目的以及它如何融入更大的图景。

注释应用于文档化类、属性、实例变量、函数、类别、协议声明和枚举。

```objectivec
// GOOD:

/**
 * A delegate for NSApplication to handle notifications about app
 * launch and shutdown. Owned by the main app controller.
 */
@interface MyAppDelegate : NSObject {
  /**
   * The background task in progress, if any. This is initialized
   * to the value UIBackgroundTaskInvalid.
   */
  UIBackgroundTaskIdentifier _backgroundTaskID;
}

/** The factory that creates and manages fetchers for the app. */
@property(nonatomic) GTMSessionFetcherService *fetcherService;

@end
```

鼓励使用 [Doxygen](https://doxygen.nl) 风格的注释作为接口，因为它们会被 Xcode 解析以显示格式化的文档。有各种各样的 [Doxygen 命令](https://www.doxygen.nl/manual/commands.html)；在项目中一致地使用它们。

如果您已经在文件顶部的注释中详细描述了一个接口，可以简单地说明"有关完整描述，请参阅文件顶部的注释"，但请确保有某种注释。

此外，每个方法都应有注释解释其功能、参数、返回值、线程或队列假设以及任何副作用。文档注释应在公共方法的 header 中，或在非平凡私有方法之前立即出现。

使用描述形式（"Opens the file"）而不是命令形式（"Open the file"）作为方法和函数注释。注释描述函数；它不告诉函数该做什么。

记录类、属性或方法的线程使用假设（如果有的话）。如果类的实例可以被多个线程访问，请特别注意记录围绕多线程使用的规则和不变量。

属性和实例变量的任何哨兵值（如 `NULL` 或 `-1`）都应在注释中记录。

声明注释解释方法或函数的使用方式。解释方法或函数如何实现的注释应与实现放在一起，而不是与声明放在一起。

如果注释除了方法名之外不会传达任何额外信息，则可以在测试用例类和测试方法上省略声明注释。测试中的实用方法或测试特定类（如辅助类）应有注释。

## 实现注释

提供注释解释代码中棘手、微妙或复杂的部分。

```objectivec
// GOOD:

// Set the property to nil before invoking the completion handler to
// avoid the risk of reentrancy leading to the callback being
// invoked again.
CompletionHandler handler = self.completionHandler;
self.completionHandler = nil;
handler();
```

在有用时，也提供关于已考虑或放弃的实现方法的注释。

行末注释应与代码之间至少有 2 个空格。如果您在连续几行上有多个注释，通常将它们对齐会更可读。

```objectivec
// GOOD:

[self doSomethingWithALongName];  // Two spaces before the comment.
[self doSomethingShort];          // More spacing to align the comment.
```

## 符号消歧

在需要避免歧义的情况下，使用反引号或竖线引用注释中的变量名和符号，优先于使用引号或内联命名符号。

在 Doxygen 风格的注释中，优先使用等宽文本命令来标记符号，如 [`@c`](https://www.doxygen.nl/manual/commands.html#cmdc)。

标记有助于在符号是常见词汇、可能使句子读起来结构不佳时提供清晰度。一个常见的例子是符号 `count`：

```objectivec
// GOOD:

// Sometimes `count` will be less than zero.
```

或者当引用已包含引号的内容时

```objectivec
// GOOD:

// Remember to call `StringWithoutSpaces("foo bar baz")`
```

当符号不言自明时，不需要反引号或竖线。

```objectivec
// GOOD:

// This class serves as a delegate to GTMDepthCharge.
```

Doxygen 格式也适用于标识符号。

```objectivec
// GOOD:

/** @param maximum The highest value for @c count. */
```

## 对象所有权

对于不由 ARC 管理的对象，当指针所有权模型超出最常见的 Objective-C 使用习惯时，应尽可能明确。

### 手动引用计数

从 NSObject 派生的对象的实例变量被假定为被保留；如果它们未被保留，则应注释为弱引用或使用 `__weak` 生命周期限定符声明。

Mac 软件中标记为 `@IBOutlets` 的实例变量是例外，它们被假定为未被保留。

当实例变量是指向 Core Foundation、C++ 和其他非 Objective-C 对象的指针时，它们应始终使用强引用和弱引用来声明，以指示哪些指针被保留、哪些不被保留。Core Foundation 和其他非 Objective-C 对象指针需要显式内存管理，即使在构建自动引用计数时也是如此。

强引用和弱引用声明的示例：

```objectivec
// GOOD:

@interface MyDelegate : NSObject

@property(nonatomic) NSString *doohickey;
@property(nonatomic, weak) NSString *parent;

@end


@implementation MyDelegate {
  IBOutlet NSButton *_okButton;  // Normal NSControl; implicitly weak on Mac only

  AnObjcObject *_doohickey;  // My doohickey
  __weak MyObjcParent *_parent;  // To send messages back (owns this instance)

  // non-NSObject pointers...
  CWackyCPPClass *_wacky;  // Strong, some cross-platform object
  CFDictionaryRef *_dict;  // Strong
}
@end
```

### 自动引用计数

使用 ARC 时，对象所有权和生命周期是显式的，因此对于自动保留的对象不需要额外的注释。
