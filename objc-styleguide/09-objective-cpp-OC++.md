---
title: "Objective-C++"
category: "Objective-C"
tags: [Google, Style Guide, Objective-C, Objective-C++]
---

# Objective-C++

## 风格与语言匹配

在 Objective-C++ 源文件中，遵循您正在实现的函数或方法的语言风格。为了最小化混合 Cocoa/Objective-C 和 C++ 时不同命名风格之间的冲突，遵循正在实现的方法的风格。

对于 `@implementation` 块中的代码，使用 Objective-C 命名规则。对于 C++ 类的方法中的代码，使用 C++ 命名规则。

对于 Objective-C++ 文件中类实现之外的代码，在文件内保持一致。

```objectivec++
// GOOD:

// file: cross_platform_header.h

class CrossPlatformAPI {
 public:
  ...
  int DoSomethingPlatformSpecific();  // impl on each platform
 private:
  int an_instance_var_;
};

// file: mac_implementation.mm
#include "cross_platform_header.h"

/** A typical Objective-C class, using Objective-C naming. */
@interface MyDelegate : NSObject {
 @private
  int _instanceVar;
  CrossPlatformAPI* _backEndObject;
}

- (void)respondToSomething:(id)something;

@end

@implementation MyDelegate

- (void)respondToSomething:(id)something {
  // bridge from Cocoa through our C++ backend
  _instanceVar = _backEndObject->DoSomethingPlatformSpecific();
  NSString* tempString = [NSString stringWithFormat:@"%d", _instanceVar];
  NSLog(@"%@", tempString);
}

@end

/** The platform-specific implementation of the C++ class, using C++ naming. */
int CrossPlatformAPI::DoSomethingPlatformSpecific() {
  NSString* temp_string = [NSString stringWithFormat:@"%d", an_instance_var_];
  NSLog(@"%@", temp_string);
  return [temp_string intValue];
}
```

项目可以选择使用 80 列行长度限制以与 Google 的 C++ 风格指南保持一致。
