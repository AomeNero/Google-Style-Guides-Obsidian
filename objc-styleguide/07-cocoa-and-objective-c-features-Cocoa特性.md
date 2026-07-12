---
title: "Cocoa 和 Objective-C 特性"
category: "Objective-C"
tags: [Google, Style Guide, Objective-C, Cocoa, Features]
---

# Cocoa 和 Objective-C 特性

## 标识指定初始化器

清晰地标识您的指定初始化器。

对于子类化，类清晰地标识其指定初始化器非常重要。这允许子类覆盖初始化器子集以初始化子类状态或调用子类提供的新指定初始化器。清晰标识的指定初始化器还使跟踪和调试初始化代码变得更容易。

优先通过使用指定初始化器属性注释它们来标识指定初始化器，例如 `NS_DESIGNATED_INITIALIZER`。当指定初始化器属性不可用时，在注释中声明指定初始化器。除非有令人信服的原因或要求多个指定初始化器，否则优先使用单个指定初始化器。

通过[覆盖超类指定初始化器](#覆盖指定初始化器)来支持从超类继承的初始化器，以确保所有继承的初始化器都通过子类指定初始化器。当有令人信服的原因或要求不应支持继承的初始化器时，可以使用可用性属性（例如 `NS_UNAVAILABLE`）注释该初始化器以阻止使用；但是请注意，仅使用可用性属性并不能完全防止无效初始化。

## 覆盖指定初始化器

编写需要新指定初始化器的子类时，请确保覆盖超类的所有指定初始化器。

在类上声明指定初始化器时，请记住，在超类上被视为指定初始化器的任何初始化器除非另有声明，否则将成为子类的便利初始化器。未能覆盖超类指定初始化器可能导致由于使用超类初始化器进行无效初始化而产生的错误。为避免无效初始化，请确保便利初始化器调用指定初始化器。

## 重写的 NSObject 方法位置

将 NSObject 的重写方法放在 `@implementation` 的顶部。

这通常适用于（但不限于）`init...`、`copyWithZone:` 和 `dealloc` 方法。`init...` 方法应分组在一起，包括那些不是 `NSObject` 重写的 `init...` 方法，然后是其他典型的 `NSObject` 方法，如 `description`、`isEqual:` 和 `hash`。

用于创建实例的便利类工厂方法可以在 `NSObject` 方法之前。

## 初始化

不要在 `init` 方法中将实例变量初始化为 `0` 或 `nil`；这样做是多余的。

新分配对象的所有实例变量都[被初始化为](https://developer.apple.com/library/mac/documentation/General/Conceptual/CocoaEncyclopedia/ObjectAllocation/ObjectAllocation.html) `0`（isa 除外），因此不要通过将变量重新初始化为 `0` 或 `nil` 来使 init 方法变得混乱。

## 头文件中的实例变量应为 @protected 或 @private

实例变量通常应在实现文件中声明或由属性自动合成。当实例变量在头文件中声明时，它们应标记为 `@protected` 或 `@private`。

```objectivec
// GOOD:

@interface MyClass : NSObject {
 @protected
  id _myInstanceVariable;
}
@end
```

## 不要使用 +new

不要调用 `NSObject` 类方法 `new`，也不要在子类中覆盖它。`+new` 很少使用，并且与初始化器用法有很大对比。请改用 `+alloc` 和 `-init` 方法来实例化保留的对象。

## 保持公共 API 简单

保持您的类简单；避免"大杂烩"API。如果方法不需要是公共的，请将其排除在公共接口之外。

与 C++ 不同，Objective-C 不区分公共和私有方法；任何消息都可以发送给对象。因此，除非确实期望类的使用者使用方法，否则避免将其放在公共 API 中。这有助于降低在您不期望时调用它们的可能性。这包括从父类覆盖的方法。

由于内部方法并不是真正私有的，因此很容易意外覆盖超类的"私有"方法，从而产生非常难以修复的错误。通常，私有方法应具有相当独特的名称，以防止子类无意中覆盖它们。

## #import 和 #include

使用 `#import` 导入 Objective-C 和 Objective-C++ 头文件，使用 `#include` 导入 C/C++ 头文件。

C/C++ 头文件使用 `#include` 包含其他 C/C++ 头文件。对 C/C++ 头文件使用 `#import` 会阻止将来使用 `#include` 进行包含，并可能导致意外的编译行为。

C/C++ 头文件应提供自己的 `#define` 保护。

## 包含顺序

头文件包含的标准顺序是：相关头文件、操作系统头文件、语言库头文件，最后是其他依赖的头文件组。

相关头文件在其他头文件之前，以确保它没有隐藏的依赖关系。对于实现文件，相关头文件是头文件。对于测试文件，相关头文件是包含被测接口的头文件。

用一个空行分隔每个非空的包含组。在每个组内，包含应按字母顺序排列。

使用相对于项目源目录的路径导入头文件。

```objectivec
// GOOD:

#import "ProjectX/BazViewController.h"

#import <Foundation/Foundation.h>

#include <unistd.h>
#include <vector>

#include "base/basictypes.h"
#include "base/integral_types.h"
#import "base/mac/FOOComplexNumberSupport"
#include "util/math/mathutil.h"

#import "ProjectX/BazModel.h"
#import "Shared/Util/Foo.h"
```

## 为系统框架使用伞形头文件

导入系统框架和系统库的伞形头文件，而不是包含单个文件。

虽然可能很想从 Cocoa 或 Foundation 等框架包含单个系统头文件，但实际上包含顶层根框架对编译器来说工作量更少。根框架通常是预编译的，可以更快地加载。此外，请记住对 Objective-C 框架使用 `@import` 或 `#import`，而不是 `#include`。

```objectivec
// GOOD:

@import UIKit;     // GOOD.
#import <Foundation/Foundation.h>     // GOOD.
```

```objectivec
// AVOID:

#import <Foundation/NSArray.h>        // AVOID.
#import <Foundation/NSString.h>
...
```

## 避免在初始化器和 -dealloc 中向当前对象发送消息

初始化器和 `-dealloc` 中的代码应尽可能避免调用实例方法。

超类初始化在子类初始化之前完成。在所有类有机会其实例状态之前，对 self 的任何方法调用都可能导致子类对未初始化的实例状态进行操作。

`-dealloc` 也存在类似问题，方法调用可能导致类对已释放的状态进行操作。

一个不太明显的情况是属性访问器。它们可以像任何其他选择器一样被覆盖。在初始化器和 `-dealloc` 中，尽可能直接赋值和释放实例变量，而不是依赖访问器。

```objectivec
// GOOD:

- (instancetype)init {
  self = [super init];
  if (self) {
    _bar = 23;  // GOOD.
  }
  return self;
}
```

注意将公共初始化代码提取到辅助方法中：

-   方法可以在子类中被覆盖，无论是故意的还是由于命名冲突导致的意外覆盖。
-   编辑辅助方法时，可能不容易看出代码是从初始化器中运行的。

```objectivec
// AVOID:

- (instancetype)init {
  self = [super init];
  if (self) {
    self.bar = 23;  // AVOID.
    [self sharedMethod];  // AVOID. Fragile to subclassing or future extension.
  }
  return self;
}
```

```objectivec
// GOOD:

- (void)dealloc {
  [_notifier removeObserver:self];  // GOOD.
}
```

```objectivec
// AVOID:

- (void)dealloc {
  [self removeNotifications];  // AVOID.
}
```

在某些常见情况下，类可能需要在初始化期间使用超类提供的属性和方法。这通常发生在从 UIKit 和 AppKit 基类等派生的类中。在决定是否对此规则进行例外处理时，请运用您的判断和对常见实践的了解。

## 避免冗余的属性访问

代码应避免冗余的属性访问。当属性值不期望改变且需要多次使用时，优先将属性值赋给局部变量。

```objc
// GOOD:

UIView *view = self.view;
UIScrollView *scrollView = self.scrollView;
[scrollView.leadingAnchor constraintEqualToAnchor:view.leadingAnchor].active = YES;
[scrollView.trailingAnchor constraintEqualToAnchor:view.trailingAnchor].active = YES;
```

```objc
// AVOID:

[self.scrollView.loadingAnchor constraintEqualToAnchor:self.view.loadingAnchor].active = YES;
[self.scrollView.trailingAnchor constraintEqualToAnchor:self.view.trailingAnchor].active = YES;
```

当重复引用链式属性调用时，优先将重复表达式捕获到局部变量中：

```objc
// AVOID:

foo.bar.baz.field1 = 10;
foo.bar.baz.field2 = @"Hello";
foo.bar.baz.field3 = 2.71828183;
```

```objc
// GOOD:

Baz *baz = foo.bar.baz;
baz.field1 = 10;
baz.field2 = @"Hello";
baz.field3 = 2.71828183;
```

冗余访问相同的属性会导致多次消息分发以获取相同的值，并且在 ARC 下需要对返回的对象进行保留和释放；编译器无法优化掉这些额外操作，导致执行速度变慢和二进制大小大幅增加。

## 可变对象、副本和所有权

对于[同时包含不可变和可变子类的 Foundation 和其他层次结构](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/ObjectMutability/ObjectMutability.html)，只要遵守不可变的契约，可变子类可以替代不可变子类。

这种替代最常见的例子是所有权转移，特别是对于返回值。在这些情况下，不需要额外的副本，返回可变子类更有效。[调用者应将返回值视为其声明的类型](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/ObjectMutability/ObjectMutability.html#//apple_ref/doc/uid/TP40010810-CH5-SW67)，因此返回值将被视为不可变对象继续使用。

```objectivec
// GOOD:

- (NSArray *)listOfThings {
  NSMutableArray *generatedList = [NSMutableArray array];
  for (NSInteger i = 0; i < _someLimit; i++) {
    [generatedList addObject:[self thingForIndex:i]];
  }
  // Copy not necessary, ownership of generatedList is transferred.
  return generatedList;
}
```

此规则也适用于只有可变变体的类，只要所有权转移是清晰的。Protos 是一个常见的例子。

```objectivec
// GOOD:

- (SomeProtoMessage *)someMessageForValue:(BOOL)value {
  SomeProtoMessage *message = [SomeProtoMessage message];
  message.someValue = value;
  return message;
}
```

如果可变参数在方法调用期间不会改变，则不需要创建可变类型的局部不可变副本以匹配被调用方法的方法签名。被调用方法应将参数视为声明的类型，并在打算在调用持续时间之外保留这些参数时进行[防御性副本](#复制潜在可变对象)（[Apple 称之为"快照"](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/ObjectMutability/ObjectMutability.html#//apple_ref/doc/uid/TP40010810-CH5-SW68)）。

```objectivec
// AVOID:

NSMutableArray *updatedThings = [NSMutableArray array];
[updatedThings addObject:newThing];
[_otherManager updateWithCurrentThings:[updatedThings copy]];  // AVOID
```

## 复制潜在可变对象

接收和保留具有[可变变体](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/ObjectMutability/ObjectMutability.html)的集合或其他类型的代码应考虑传递的对象可能是可变的，因此应保留不可变或可变副本而不是原始对象。特别是，初始化器和 setter[应复制而不是保留具有可变变体的对象](https://developer.apple.com/library/archive/documentation/General/Conceptual/CocoaEncyclopedia/ObjectMutability/ObjectMutability.html#//apple_ref/doc/uid/TP40010810-CH5-SW68)。

合成访问器应使用 `copy` 关键字以确保生成的代码符合这些期望。

> **注意：** [`copy` 属性关键字仅影响合成的 setter，对 getter 没有影响](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ObjectiveC/Chapters/ocProperties.html#//apple_ref/doc/uid/TP30001163-CH17-SW27)。由于属性关键字对直接实例变量访问没有影响，自定义访问器必须实现相同的复制语义。

```objectivec
// GOOD:

@property(nonatomic, copy) NSString *name;
@property(nonatomic, copy) NSSet<FilterThing *> *filters;

- (instancetype)initWithName:(NSString *)name
                     filters:(NSSet<FilterThing *> *)filters {
  self = [super init];
  if (self) {
    _name = [name copy];
    _filters = [filters copy];
  }
  return self;
}

- (void)setFilters:(NSSet<FilterThing *> *)filters {
  // Ensure that we retain an immutable collection.
  _filters = [filters copy];
}
```

同样，getter 必须返回与其返回的不可变类型的契约期望匹配的类型。

```objectivec
// GOOD:


@implementation Foo {
  NSMutableArray<ContentThing *> *_currentContent;
}

- (NSArray<ContentThing *> *)currentContent {
  return [_currentContent copy];
}
```

所有 Objective-C protos 都是可变的，通常应复制而不是保留，[除非在明确的所有权转移情况下](#可变对象副本和所有权)。

```objectivec
// GOOD:

- (void)setFooMessage:(FooMessage *)fooMessage {
  // Copy proto to ensure no other retainer can mutate our value.
  _fooMessage = [fooMessage copy];
}

- (FooMessage *)fooMessage {
  // Copy proto to return so that caller cannot mutate our value.
  return [_fooMessage copy];
}
```

异步代码应在分发前复制潜在可变对象。块捕获的对象被保留但不被复制。

```objectivec
// GOOD:

- (void)doSomethingWithThings:(NSArray<Thing *> *)things {
  NSArray<Thing *> *thingsToWorkOn = [things copy];
  dispatch_async(_workQueue, ^{
    for (id<Thing> thing in thingsToWorkOn) {
      ...
    }
  });
}
```

> **注意：** 不需要复制没有可变变体的对象，例如 `NSURL`、`NSNumber`、`NSDate`、`UIColor` 等。

## 使用轻量级泛型文档化包含类型

在 Xcode 7 或更新版本上编译的所有项目应使用 Objective-C 轻量级泛型表示法来类型化包含的对象。

每个 `NSArray`、`NSDictionary` 或 `NSSet` 引用都应使用轻量级泛型声明，以提高类型安全性并明确记录用法。

```objectivec
// GOOD:

@property(nonatomic, copy) NSArray<Location *> *locations;
@property(nonatomic, copy, readonly) NSSet<NSString *> *identifiers;

NSMutableArray<MyLocation *> *mutableLocations = [otherObject.locations mutableCopy];
```

如果完全注释的类型变得复杂，请考虑使用 typedef 以保持可读性。

```objectivec
// GOOD:

typedef NSSet<NSDictionary<NSString *, NSDate *> *> TimeZoneMappingSet;
TimeZoneMappingSet *timeZoneMappings = [TimeZoneMappingSet setWithObjects:...];
```

使用可用的最具描述性的公共超类或协议。在最通用的情况下，当没有其他信息时，使用 id 显式声明集合为异构的。

```objectivec
// GOOD:

@property(nonatomic, copy) NSArray<id> *unknowns;
```

## 避免抛出异常

不要 `@throw` Objective-C 异常，但您应准备好从第三方或操作系统调用中捕获它们。

这遵循了 [Apple 的 Cocoa 异常编程主题简介](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/Exceptions/Exceptions.html)中使用错误对象进行错误传递的建议。

我们确实使用 `-fobjc-exceptions` 编译（主要是为了获得 `@synchronized`），但我们不 `@throw`。当需要正确使用第三方代码或库时，允许使用 `@try`、`@catch` 和 `@finally`。如果确实使用它们，请准确记录您期望哪些方法会抛出异常。

## `nil` 检查

避免仅用于防止向 `nil` 发送消息的 `nil` 指针检查。向 `nil` 发送消息[可靠地返回](http://www.sealiesoftware.com/blog/archive/2012/2/29/objc_explain_return_value_of_message_to_nil.html) `nil` 作为指针、零作为整数或浮点值、初始化为 `0` 的结构体以及等于 `{0, 0}` 的 `_Complex` 值。

```objectivec
// AVOID:

if (dataSource) {  // AVOID.
  [dataSource moveItemAtIndex:1 toIndex:0];
}
```

```objectivec
// GOOD:

[dataSource moveItemAtIndex:1 toIndex:0];  // GOOD.
```

请注意，这适用于作为消息目标的 `nil`，而不是作为参数值的 `nil`。个别方法可能安全也可能不安全地处理 `nil` 参数值。

还请注意，这与检查 C/C++ 指针和块指针是否为 `NULL` 不同，运行时不会处理 `NULL`，并且会导致应用程序崩溃。您仍然需要确保不解引用 `NULL` 指针。

## 可空性

接口可以用可空性注释来装饰，以描述接口的使用方式和行为。可空性区域（例如 `NS_ASSUME_NONNULL_BEGIN` 和 `NS_ASSUME_NONNULL_END`）和显式可空性注释都是可以接受的。优先使用 `_Nullable` 和 `_Nonnull` 关键字而不是 `__nullable` 和 `__nonnull` 关键字。对于 Objective-C 方法和属性，优先使用上下文敏感的、不带下划线的关键字，例如 `nonnull` 和 `nullable`。

```objectivec
// GOOD:

/** A class representing an owned book. */
@interface GTMBook : NSObject

/** The title of the book. */
@property(nonatomic, readonly, copy, nonnull) NSString *title;

/** The author of the book, if one exists. */
@property(nonatomic, readonly, copy, nullable) NSString *author;

/** The owner of the book. Setting nil resets to the default owner. */
@property(nonatomic, copy, null_resettable) NSString *owner;

/** Initializes a book with a title and an optional author. */
- (nonnull instancetype)initWithTitle:(nonnull NSString *)title
                               author:(nullable NSString *)author
    NS_DESIGNATED_INITIALIZER;

/** Returns nil because a book is expected to have a title. */
- (nullable instancetype)init;

@end

/** Loads books from the file specified by the given path. */
NSArray<GTMBook *> *_Nullable GTMLoadBooksFromFile(NSString *_Nonnull path);
```

```objectivec
// AVOID:

NSArray<GTMBook *> *__nullable GTMLoadBooksFromTitle(NSString *__nonnull path);
```

不要基于 nonnull 限定符假设指针不为 null，因为编译器只检查此类情况的子集，并且不保证指针不为 null。避免故意违反函数、方法和属性声明的可空性语义。

## BOOL 陷阱

### BOOL 表达式和转换

将一般整数值转换为 `BOOL` 时要小心。避免直接与 `YES` 比较或使用比较运算符比较多个 `BOOL` 值。

在某些 Apple 平台（特别是 Intel macOS、watchOS 和 32 位 iOS）上，`BOOL` 定义为有符号 `char`，因此它可能具有除 `YES`（`1`）和 `NO`（`0`）之外的值。不要直接将一般整数值强制转换或转换为 `BOOL`。

常见错误包括将数组大小、指针值或位逻辑运算的结果强制转换或转换为 `BOOL`。这些操作可能取决于整数值的最后一个字节的值，并导致意外的 `NO` 值。NS_OPTIONS 值和标志掩码的操作尤其常见。

将一般整数值转换为 `BOOL` 时，使用条件运算符返回 `YES` 或 `NO` 值。

您可以安全地互换和转换 `BOOL`、`_Bool` 和 `bool`（参见 C++ Std 4.7.4、4.12 和 C99 Std 6.3.1.2）。在 Objective-C 方法签名中使用 `BOOL`。

使用逻辑运算符（`&&`、`||` 和 `!`）与 `BOOL` 一起使用也是有效的，并且会返回可以安全转换为 `BOOL` 的值，无需条件运算符。

```objectivec
// AVOID:

- (BOOL)isBold {
  return [self fontTraits] & NSFontBoldTrait;  // AVOID.
}
- (BOOL)isValid {
  return [self stringValue];  // AVOID.
}
- (BOOL)isLongEnough {
  return (BOOL)([self stringValue].count);  // AVOID.
}
```

```objectivec
// GOOD:

- (BOOL)isBold {
  return ([self fontTraits] & NSFontBoldTrait) ? YES : NO;
}
- (BOOL)isValid {
  return [self stringValue] != nil;
}
- (BOOL)isLongEnough {
  return [self stringValue].count > 0;
}
- (BOOL)isEnabled {
  return [self isValid] && [self isBold];
}
```

不要直接将 `BOOL` 变量与 `YES` 比较。不仅对精通 C 的人来说更难阅读，而且上面第一点表明返回值可能并不总是您期望的。

```objectivec
// AVOID:

BOOL great = [foo isGreat];
if (great == YES) {  // AVOID.
  // ...be great!
}
```

```objectivec
// GOOD:

BOOL great = [foo isGreat];
if (great) {         // GOOD.
  // ...be great!
}
```

不要使用比较运算符直接比较 `BOOL` 值。为 true 的 `BOOL` 值可能不相等。使用逻辑运算符代替 `BOOL` 值的位比较。

```objectivec
// AVOID:

if (oldBOOLValue != newBOOLValue) {  // AVOID.
  // ... code that should only run when the value changes.
}
```

```objectivec
// GOOD:

if ((!oldBoolValue && newBoolValue) || (oldBoolValue && !newBoolValue)) {  // GOOD.
  // ... code that should only run when the value changes.
}

// GOOD, the results of logical operators on BOOLs are safe to compare.
if (!oldBoolValue != !newBoolValue) {
  // ... code that should only run when the value changes.
}
```

### BOOL 字面量

[BOOL NSNumber 字面量](https://clang.llvm.org/docs/ObjectiveCLiterals.html#nsnumber-literals)是 `@YES` 和 `@NO`，等同于 `[NSNumber numberWithBool:...]`。

避免使用[装箱表达式](https://clang.llvm.org/docs/ObjectiveCLiterals.html#boxed-expressions)创建 BOOL 值，包括像 `@(YES)` 这样的简单表达式。装箱表达式存在与其他 BOOL 表达式相同的陷阱，因为装箱一般整数值可以产生不等于 `@YES` 和 `@NO` 的 true 或 false `NSNumber`。

将一般整数值转换为 BOOL 字面量时，使用条件运算符转换为 `@YES` 或 `@NO`。不要在装箱表达式内嵌入条件运算符，因为这等同于装箱一般整数值，即使操作的结果是 BOOL。

```objectivec
// AVOID:

[_boolArray addValue:@(YES)];  // AVOID boxing even in simple cases.
NSNumber *isBold = @(self.fontTraits & NSFontBoldTrait);  // AVOID.
NSNumber *hasContent = @([self stringValue].length);  // AVOID.
NSNumber *isValid = @([self stringValue]);  // AVOID.
NSNumber *isStringNotNil = @([self stringValue] ? YES : NO);  // AVOID.
```

```objectivec
// GOOD:

[_boolArray addValue:@YES];  // GOOD.
NSNumber *isBold = self.fontTraits & NSFontBoldTrait ? @YES : @NO;  // GOOD.
NSNumber *hasContent = [self stringValue].length ? @YES : @NO;  // GOOD.
NSNumber *isValid = [self stringValue] ? @YES : @NO;  // GOOD.
NSNumber *isStringNotNil = [self stringValue] ? @YES : @NO;  // GOOD.
```

## 没有实例变量的容器

省略没有实例变量声明的接口、类扩展和实现的空花括号集。

```objectivec
// GOOD:

@interface MyClass : NSObject
// Does a lot of stuff.
- (void)fooBarBam;
@end

@interface MyClass ()
- (void)classExtensionMethod;
@end

@implementation MyClass
// Actual implementation.
@end
```

```objectivec
// AVOID:

@interface MyClass : NSObject {
}
// Does a lot of stuff.
- (void)fooBarBam;
@end

@interface MyClass () {
}
- (void)classExtensionMethod;
@end

@implementation MyClass {
}
// Actual implementation.
@end
```
