---
title: "6. 编程实践"
category: "Java"
tags: [Google, Style Guide, Java, Programming Practices]
---

# 6. 编程实践

## 6.1 @Override：始终使用

每当合法时，方法都用 `@Override` 注解标记。这包括类方法覆盖超类方法、类方法实现接口方法、接口方法重新指定超接口方法，以及 record 组件的显式声明的访问器方法。

**例外：** 当父方法是 `@Deprecated` 时，可以省略 `@Override`。

## 6.2 捕获的异常：不忽略

在捕获异常时什么都不做很少是正确的。（典型的响应是记录它，或者如果认为"不可能"，则将其作为 `AssertionError` 重新抛出。）

当确实适合在 catch 块中不采取任何操作时，在注释中解释这样做的原因。

```java
try {
  int i = Integer.parseInt(response);
  return handleNumericResponse(i);
} catch (NumberFormatException _) {
  // it's not numeric; that's fine, just continue
}
return handleTextResponse(response);
```

## 6.3 静态成员：使用类限定

当必须限定对静态类成员的引用时，使用该类的名称限定，而不是使用该类类型的引用或表达式。

```java
Foo aFoo = ...;
Foo.aStaticMethod(); // good
aFoo.aStaticMethod(); // bad
somethingThatYieldsAFoo().aStaticMethod(); // very bad
```

## 6.4 终结器：不使用

不要覆盖 `Object.finalize`。终结器支持[已计划移除](https://openjdk.org/jeps/421)。

---

**上一章**: [[05-naming命名规范]]
**下一章**: [[07-javadoc文档注释]]
