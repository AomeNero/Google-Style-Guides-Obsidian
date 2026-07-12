---
title: "命名"
category: "Objective-C"
tags: [Google, Style Guide, Objective-C, Naming]
---

# 命名

名称应尽可能具有描述性，但要在合理范围内。遵循标准的 [Objective-C 命名规则](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html)。

避免使用非标准缩写（包括非标准首字母缩略词和首字母缩写）。不要担心节省水平空间，因为让新读者立即理解你的代码要重要得多。例如：

```objectivec
// GOOD:

// Good names.
int numberOfErrors = 0;
int completedConnectionsCount = 0;
tickets = [[NSMutableArray alloc] init];
userInfo = [someObject object];
port = [network port];
NSDate *gAppLaunchDate;
```

```objectivec
// AVOID:

// Names to avoid.
int w;
int nerr;
int nCompConns;
tix = [[NSMutableArray alloc] init];
obj = [someObject object];
p = [network port];
```

任何类、类别、方法、函数或变量名称中的缩写词和[首字母缩写词](https://en.wikipedia.org/wiki/Initialism)（包括在名称开头的）都应使用全大写。这遵循了 Apple 的标准，即在名称中使用全大写的缩写词，如 URL、ID、TIFF 和 EXIF。

C 函数和 typedef 的名称应大写，并在适当的情况下对周围代码使用驼峰命名法。

## 包容性语言

在所有代码中，包括命名和注释，使用包容性语言，避免其他程序员可能认为不尊重或冒犯的术语（如"master"和"slave"、"blacklist"和"whitelist"或"redline"），即使这些术语也有表面上中性的含义。同样，使用性别中立的语言，除非您指的是特定的人（并使用他们的代词）。例如，对于性别不指定的人使用"they"/"them"/"their"（即使在单数情况下），对于非人使用"it"/"its"。

## 文件名

文件名应反映其所包含的类实现的名称——包括大小写。

遵循项目使用的约定。

文件扩展名应如下：

| 扩展名 | 类型 |
|--------|------|
| .h | C/C++/Objective-C 头文件 |
| .m | Objective-C 实现文件 |
| .mm | Objective-C++ 实现文件 |
| .cc | 纯 C++ 实现文件 |
| .c | C 实现文件 |

包含可在项目之间共享或在大型项目中使用的代码的文件应具有清晰的唯一名称，通常包括项目或类[前缀](#前缀)。

类别的文件名应包含被扩展的类名，如 GTMNSString+Utils.h 或 NSTextView+GTMAutocomplete.h。

## 前缀

在 Objective-C 中，前缀通常用于避免全局命名空间中的命名冲突。类、协议、全局函数和全局常量通常应使用以大写字母开头、后跟一个或多个大写字母或数字的前缀命名。

> **警告：** Apple 保留两个字母的前缀——参见 [Objective-C 编程中的约定](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/Conventions/Conventions.html)——因此至少三个字符的前缀被认为是最佳实践。

```objectivec
// GOOD:

/** An example error domain. */
GTM_EXTERN NSString *GTMExampleErrorDomain;

/** Gets the default time zone. */
GTM_EXTERN NSTimeZone *GTMGetDefaultTimeZone(void);

/** An example delegate. */
@protocol GTMExampleDelegate <NSObject>
@end

/** An example class. */
@interface GTMExample : NSObject
@end
```

## 类名

类名（以及类别和协议名称）应以大写字母开头，并使用混合大小写来分隔单词。

在多个应用程序之间共享的代码中的类和协议必须具有适当的[前缀](#前缀)（例如 GTMSendMessage）。对于其他类和协议，建议使用前缀，但不是必需的。

## 类别命名

类别名称应以适当的[前缀](#前缀)开头，标识该类别是项目的一部分还是开放供一般使用。

类别源文件名称应以被扩展的类名开头，后跟加号和类别名称，例如 `NSString+GTMParsing.h`。类别中的方法应以前缀的小写版本为前缀，后跟下划线（例如 `gtm_myCategoryMethodOnAString:`），以防止 Objective-C 全局命名空间中的冲突。

类名和类别的左括号之间应有一个空格。

```objectivec
// GOOD:

// UIViewController+GTMCrashReporting.h

/** A category that adds metadata to include in crash reports to UIViewController. */
@interface UIViewController (GTMCrashReporting)

/** A unique identifier to represent the view controller in crash reports. */
@property(nonatomic, setter=gtm_setUniqueIdentifier:) int gtm_uniqueIdentifier;

/** Returns an encoded representation of the view controller's current state. */
- (nullable NSData *)gtm_encodedState;

@end
```

如果一个类不与其他项目共享，扩展它的类别可以省略名称前缀和方法名前缀。

```objectivec
// GOOD:

/** This category extends a class that is not shared with other projects. */
@interface XYZDataObject (Storage)
- (NSString *)storageIdentifier;
@end
```

## Objective-C 方法名

方法和参数名通常以小写字母开头，然后使用混合大小写。

应遵守正确的大写，包括名称的开头。

```objectivec
// GOOD:

+ (NSURL *)URLWithString:(NSString *)URLString;
```

方法名应尽可能像句子一样阅读，这意味着您应该选择与方法名流畅衔接的参数名。Objective-C 方法名往往很长，但这样做的好处是一段代码几乎可以像散文一样阅读，从而使许多实现注释变得不必要。

仅在需要澄清方法的含义或行为时，在第二个及以后的参数名中使用介词和连词，如"with"、"from"和"to"。

```objectivec
// GOOD:

- (void)addTarget:(id)target action:(SEL)action;                          // GOOD; no conjunction needed
- (CGPoint)convertPoint:(CGPoint)point fromView:(UIView *)view;           // GOOD; conjunction clarifies parameter
- (void)replaceCharactersInRange:(NSRange)aRange
            withAttributedString:(NSAttributedString *)attributedString;  // GOOD.
```

如果方法返回接收器的属性，则以该属性命名方法。

```objectivec
// GOOD:

/** Returns this instance's sandwich. */
- (Sandwich *)sandwich;      // GOOD.

- (CGFloat)height;           // GOOD.

// GOOD; Returned value is not an attribute.
- (UIBackgroundTaskIdentifier)beginBackgroundTask;
```

```objectivec
// AVOID:

- (CGFloat)calculateHeight;  // AVOID.
- (id)theDelegate;           // AVOID.
```

访问器方法应与其获取的对象同名，但不应以 `get` 为前缀。例如：

```objectivec
// GOOD:

- (id)delegate;     // GOOD.
```

```objectivec
// AVOID:

- (id)getDelegate;  // AVOID.
```

返回布尔形容词值的访问器方法名以 `is` 开头，但这些方法的属性名省略 `is`。

点表示法仅用于属性名，不用于方法名。

```objectivec
// GOOD:

@property(nonatomic, getter=isGlorious) BOOL glorious;
// The method for the getter of the property above is:
// - (BOOL)isGlorious;

BOOL isGood = object.glorious;      // GOOD.
BOOL isGood = [object isGlorious];  // GOOD.
```

```objectivec
// AVOID:

BOOL isGood = object.isGlorious;    // AVOID.
```

```objectivec
// GOOD:

NSArray<Frog *> *frogs = [NSArray<Frog *> arrayWithObject:frog];
NSEnumerator *enumerator = [frogs reverseObjectEnumerator];  // GOOD.
```

```objectivec
// AVOID:

NSEnumerator *enumerator = frogs.reverseObjectEnumerator;    // AVOID.
```

有关 Objective-C 命名的更多详细信息，请参阅 Apple 的[方法命名指南](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CodingGuidelines/Articles/NamingMethods.html#//apple_ref/doc/uid/20001282-BCIGIJJF)。

这些指南仅适用于 Objective-C 方法。C++ 方法名继续遵循 C++ 风格指南中设置的规则。

## 函数名

函数名应以大写字母开头，每个新单词都使用大写字母（即"[驼峰命名法](https://en.wikipedia.org/wiki/Camel_case)"或"Pascal 命名法"）。

```objectivec
// GOOD:

static void AddTableEntry(NSString *tableEntry);
static BOOL DeleteFile(const char *filename);
```

由于 Objective-C 不提供命名空间，非静态函数应具有[前缀](#前缀)以最大程度地减少名称冲突的可能性。

```objectivec
// GOOD:

GTM_EXTERN NSTimeZone *GTMGetDefaultTimeZone(void);
GTM_EXTERN NSString *GTMGetURLScheme(NSURL *URL);
```

## 变量名

变量名通常以小写字母开头，并使用混合大小写来分隔单词。

实例变量有前导下划线。文件作用域或全局变量有前缀 `g`。例如：`myLocalVariable`、`_myInstanceVariable`、`gMyGlobalVariable`。

### 常见变量名

读者应能够从名称推断变量类型，但不要对语法属性使用匈牙利命名法，例如变量的静态类型（int 或指针）。

在方法或函数作用域之外声明的文件作用域或全局变量（与常量相反）应很少使用，并应具有前缀 `g`。

```objectivec
// GOOD:

static int gGlobalCounter;
```

### 实例变量

实例变量名为混合大小写，应以 `_` 前缀开头，如 `_usernameTextField`。

> **注意：** Google 以前的 Objective-C 实例变量约定是使用后缀下划线。现有项目可以选择在新代码中继续使用后缀下划线，以保持项目代码库的一致性。每个类内应保持前缀或后缀下划线的一致性。

### 常量

常量符号（const 全局和静态变量以及用 `#define` 创建的常量）应使用混合大小写来分隔单词。

全局和文件作用域常量应具有适当的[前缀](#前缀)。

```objectivec
// GOOD:

/** The domain for GTL service errors. */
GTL_EXTERN NSString *const GTLServiceErrorDomain;

/** An enumeration of GTL service error codes. */
typedef NS_ENUM(int32_t, GTLServiceError) {
  /** An error code indicating that a query result was missing. */
  GTLServiceErrorQueryResultMissing = -3000,
  /** An error code indicating that the query timed out. */
  GTLServiceErrorQueryTimedOut      = -3001,
};
```

由于 Objective-C 不提供命名空间，具有外部链接的常量应具有前缀以最大程度地减少名称冲突的可能性，通常如 `ClassNameConstantName` 或 `ClassNameEnumName`。

为了与 Swift 代码互操作，枚举值的名称应扩展 typedef 名称：

```objectivec
// GOOD:

/** An enumeration of supported display tinges. */
typedef NS_ENUM(int32_t, DisplayTinge) {
  DisplayTingeGreen = 1,
  DisplayTingeBlue = 2,
};
```

小写 k 可以用作在实现文件中声明的静态存储持续时间常量的独立前缀：

```objectivec
// GOOD:

static const int kFileCount = 12;
static NSString *const kUserKey = @"kUserKey";
```

> **注意：** 以前的约定是公共常量名称以小写 k 开头，后跟项目特定的[前缀](#前缀)。不再推荐此做法。
