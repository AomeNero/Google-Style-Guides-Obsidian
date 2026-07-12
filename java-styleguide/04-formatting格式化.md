---
title: "4. 格式化"
category: "Java"
tags: [Google, Style Guide, Java, Formatting]
---

# 4. 格式化

**术语说明：** *类块构造*（block-like construct）指类、方法、构造函数或 switch 的主体。注意，根据[第 4.8.3.1 节关于数组初始化器](#4831-数组初始化器可以是类块形式)的规定，任何数组初始化器*可以*选择性地被视为类块构造。

## 4.1 花括号

### 4.1.1 使用可选花括号

`if`、`else`、`for`、`do` 和 `while` 语句即使主体为空或仅包含单个语句，也使用花括号。

其他可选花括号，例如 lambda 表达式中的花括号，仍然是可选的。

### 4.1.2 非空块：K&R 风格

花括号遵循 Kernighan 和 Ritchie 风格（即"K&R 风格"）用于*非空*块和类块构造：

- 开括号前不换行，除非如下所述。
- 开括号后换行。
- 闭括号前换行。
- 闭括号后换行，*仅当*该花括号终止一条语句或终止方法、构造函数或*命名*类的主体时。例如，如果闭括号后跟 `else` 或逗号，则*不*换行。

**例外：** 在这些规则允许以分号（`;`）结尾的单条语句的地方，可以出现语句块，并且此块的开括号前有换行。这样的块通常用于限制局部变量的作用域。

示例：

```java
return () -> {
  while (condition()) {
    method();
  }
};

return new MyClass() {
  @Override public void method() {
    if (condition()) {
      try {
        something();
      } catch (ProblemException e) {
        recover();
      }
    } else if (otherCondition()) {
      somethingElse();
    } else {
      lastThing();
    }
    {
      int x = foo();
      frob(x);
    }
  }
};
```

枚举类的一些例外在[第 4.8.1 节，枚举类](#481-枚举类)中给出。

### 4.1.3 空块：可以简洁

空块或类块构造可以采用 K&R 风格（如[第 4.1.2 节](#412-非空块kr-风格)所述）。或者，可以在打开后立即关闭，中间没有字符或换行（`{}`），**除非**它是*多块语句*的一部分（直接包含多个块的语句：`if/else` 或 `try/catch/finally`）。

示例：

```java
// 这是可接受的
void doNothing() {}

// 这同样可接受
void doNothingElse() {
}
```

```java
// 这不可接受：多块语句中不允许简洁空块
try {
  doSomething();
} catch (Exception e) {}
```

## 4.2 块缩进：+2 个空格

每次打开新的块或类块构造时，缩进增加 2 个空格。当块结束时，缩进返回到上一个缩进级别。缩进级别适用于整个块中的代码和注释。（参见[第 4.1.2 节，非空块：K&R 风格](#412-非空块kr-风格)中的示例。）

## 4.3 每行一条语句

每条语句后跟一个换行符。

## 4.4 列宽限制：100

Java 代码的列宽限制为 100 个字符。"字符"指任何 Unicode 码点。除如下所述外，任何超过此限制的行必须换行，如[第 4.5 节，换行](#45-换行)所述。

> **提示：** 每个 Unicode 码点计为一个字符，即使其显示宽度大于或小于一个字符。例如，如果使用[全角字符](https://en.wikipedia.org/wiki/Halfwidth_and_fullwidth_forms)，你可以选择比此规则严格要求的位置更早换行。

**例外：**

1. 无法遵守列宽限制的行（例如，Javadoc 中的长 URL 或长 JSNI 方法引用）。

2. `package` 声明和 import（参见[第 3.2 节，Package 声明](#32-package-声明)和[第 3.3 节，Import 语句](#33-import-语句)）。

3. [文本块](#489-文本块)的内容。

4. 注释中可能复制粘贴到 shell 的命令行。

5. 非常长的标识符（在极少数需要的情况下）允许超过列宽限制。在这种情况下，周围代码的有效换行由 [google-java-format](https://github.com/google/google-java-format) 生成。

## 4.5 换行

**术语说明：** 当可能占据单行的代码被分成多行时，此活动称为*换行*（line-wrapping）。

没有全面、确定性的公式来显示*确切*如何在每种情况下换行。通常有多种有效的方式来换同一段代码。

> **注意：** 虽然换行的典型原因是避免超出列宽限制，但即使代码实际上适合列宽限制，作者也可以自行决定换行。

> **提示：** 提取方法或局部变量可能解决问题而无需换行。

### 4.5.1 在哪里断行

换行的首要原则是：优先在**更高的语法级别**断行。此外：

1. 当一行在*非赋值*运算符处断行时，断行在符号*之前*。（注意，这与 Google 其他语言风格（如 C++ 和 JavaScript）的做法不同。）
   - 这也适用于以下"类运算符"符号：
     - 点分隔符（`.`）
     - 方法引用的双冒号（`::`）
     - 类型限定中的与号（`<T extends Foo & Bar>`）
     - catch 块中的管道（`catch (FooException | BarException e)`）

2. 当一行在*赋值*运算符处断行时，断行通常在符号*之后*，但两种方式都可接受。
   - 这也适用于增强型 `for`（"foreach"）语句中的冒号。

3. 方法、构造函数或 record 类名称与其后的开括号（`(`）保持连接。

4. 逗号（`,`）与其前面的标记保持连接。

5. 在 lambda 或 switch 规则中，箭头附近不断行，但如果箭头后的文本由单个无花括号表达式组成，则可以在箭头之后立即断行。示例：

```java
MyLambda<String, Long, Object> lambda =
    (String label, Long value, Object obj) -> {
      ...
    };

Predicate<String> predicate = str ->
    longExpressionInvolving(str);

switch (x) {
  case ColorPoint(Color color, Point(int x, int y)) ->
      handleColorPoint(color, x, y);
  ...
}
```

> **注意：** 换行的主要目标是使代码清晰，*不一定*是使代码占用最少行数。

### 4.5.2 续行缩进至少 +4 个空格

换行时，第一行之后的每一行（每个*续行*）相对于原始行至少缩进 +4 个空格。

当有多个续行时，缩进可以根据需要超过 +4。通常，两个续行使用相同的缩进级别，当且仅当它们以语法上平行的元素开始。

[第 4.6.3 节关于水平对齐](#463-水平对齐从不要求)讨论了不建议使用可变数量的空格将某些标记与前几行对齐的做法。

## 4.6 空白

### 4.6.1 垂直空白（空行）

单个空行始终出现在：

1. 类的连续成员或初始化器*之间*：字段、构造函数、方法、嵌套类、静态初始化器和实例初始化器。
   - **例外：** 两个连续字段之间（它们之间没有其他代码）的空行是可选的。这些空行根据需要用于创建字段的*逻辑分组*。
   - **例外：** 枚举常量之间的空行在[第 4.8.1 节](#481-枚举类)中介绍。

2. 本文档其他部分要求时（如[第 3 节，源文件结构](#3-源文件结构)和[第 3.3 节，Import 语句](#33-import-语句)）。

单个空行也可以出现在任何提高可读性的地方，例如在语句之间将代码组织成逻辑子部分。类的第一个成员或初始化器之前，或最后一个成员或初始化器之后的空行，既不鼓励也不反对。

*多个*连续空行是允许的，但从不要求（或鼓励）。

### 4.6.2 水平空白

除了语言或其他风格规则要求的地方，以及字面量、注释和 Javadoc 内部之外，单个 ASCII 空格**仅**出现在以下位置：

1. 将任何关键字（如 `if`、`for` 或 `catch`）与其后同行的开括号（`(`）分隔开。

2. 将任何关键字（如 `else` 或 `catch`）与其前同行的闭花括号（`}`）分隔开。

3. 在任何开花括号（`{`）之前，有两个例外：
   - `@SomeAnnotation({a, b})`（不使用空格）
   - `String[][] x = {{"foo"}};`（`{{` 之间不需要空格，根据下面第 10 项）

4. 在任何二元或三元运算符的两侧。这也适用于以下"类运算符"符号：
   - 分隔多个类型限定的与号：`<T extends Foo & Bar>`
   - 处理多个异常的 catch 块中的管道：`catch (FooException | BarException e)`
   - 增强型 `for`（"foreach"）语句中的冒号（`:`）
   - lambda 表达式中的箭头：`(String str) -> str.length()`
   - switch 规则：`case "FOO" -> bar();`

   但不适用于：
   - 方法引用的双冒号（`::`），写作 `Object::toString`
   - 点分隔符（`.`），写作 `object.toString()`

5. 在 `,`、`:`、`;` 或类型转换的闭括号（`)`）之后。

6. 在任何内容和以双斜杠（`//`）开始的注释之间。允许多个空格。

7. 在以双斜杠（`//`）开始的注释和注释文本之间。允许多个空格。

8. 在声明的类型和标识符之间：`List<String> list`

9. *可选地*在数组初始化器的两个花括号内
   - `new int[] {5, 6}` 和 `new int[] { 5, 6 }` 都是有效的

10. 在类型注解和 `[]` 或 `...` 之间。

此规则从不被解释为要求或禁止在行首或行尾有额外空间；它只涉及*内部*空间。

### 4.6.3 水平对齐：从不要求

**术语说明：** *水平对齐*是在代码中添加可变数量的额外空间的做法，目的是使某些标记直接位于前几行某些标记的正下方。

此做法是允许的，但 Google 风格**从不要求**。甚至不要求*维护*已使用水平对齐的地方。

这是一个没有对齐的示例，然后使用对齐：

```java
private int x; // 这很好
private Color color; // 这也是

private int   x;      // 允许，但未来的编辑
private Color color;  // 可能使其不对齐
```

> **提示：** 对齐可以提高可读性，但仅为对齐而对齐会产生未来的问题。例如，考虑只修改一行的更改。如果该更改破坏了之前的对齐，重要的是**不要**仅仅为了重新对齐而在附近行引入额外的更改。在其他未受影响的行引入格式化更改会破坏版本历史、减慢审查速度并加剧合并冲突。这些实际问题优先于对齐。

## 4.7 分组括号：推荐

可选的分组括号仅在作者和审查者同意没有合理机会被误解且不会使代码更易读时才省略。假设每个读者都记住了整个 Java 运算符优先级表是*不*合理的。

## 4.8 特定构造

### 4.8.1 枚举类

在枚举常量后的逗号之后，换行是可选的。额外的空行（通常只有一个）也是允许的。这是一种可能：

```java
private enum Answer {
  YES {
    @Override public String toString() {
      return "yes";
    }
  },

  NO,
  MAYBE
}
```

没有方法且其常量没有文档的枚举类可以选择性地格式化为数组初始化器（参见[第 4.8.3.1 节关于数组初始化器](#4831-数组初始化器可以是类块形式)）。

```java
private enum Suit { CLUBS, HEARTS, SPADES, DIAMONDS }
```

由于枚举类*是类*，所有其他格式化类的规则都适用。

### 4.8.2 变量声明

#### 4.8.2.1 每个声明一个变量

每个变量声明（字段或局部变量）只声明一个变量：不使用类似 `int a, b;` 的声明。

**例外：** 在 `for` 循环的头部中，多个变量声明是可接受的。

#### 4.8.2.2 需要时声明

局部变量**不**习惯性地在其包含块或类块构造的开头声明。相反，局部变量在首次使用点附近声明（在合理范围内），以最小化其作用域。局部变量声明通常有初始化器，或在声明后立即初始化。

### 4.8.3 数组

#### 4.8.3.1 数组初始化器：可以是"类块形式"

任何数组初始化器*可以*选择性地格式化为"类块构造"。例如，以下都是有效的（不是详尽列表）：

```java
new int[] {           new int[] {
  0, 1, 2, 3            0,
}                       1,
                        2,
new int[] {             3,
  0, 1,               }
  2, 3
}                     new int[]
                          {0, 1, 2, 3}
```

#### 4.8.3.2 不使用 C 风格数组声明

方括号是*类型*的一部分，而不是变量：`String[] args`，而不是 `String args[]`。

### 4.8.4 Switch 语句和表达式

由于历史原因，Java 语言有两种不同的 `switch` 语法，我们可以称之为*旧式*和*新式*。新式 switch 在 switch 标签后使用箭头（`->`），而旧式 switch 使用冒号（`:`）。

**术语说明：** 在*switch 块*的花括号内，要么是一个或多个*switch 规则*（新式）；要么是一个或多个*语句组*（旧式）。*switch 规则*由一个*switch 标签*（`case ...` 或 `default`）后跟 `->` 和一个表达式、块或 `throw` 组成。语句组由一个或多个 switch 标签（每个后跟冒号），然后一个或多个语句组成，或者对于*最后一个*语句组，*零个*或多个语句组成。（这些定义与 Java 语言规范 [§14.11](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.11) 匹配。）

#### 4.8.4.1 缩进

与任何其他块一样，switch 块的内容缩进 +2。每个 switch 标签以此 +2 缩进开始。

在新式 switch 中，如果 switch 规则符合 Google 风格，可以写在单行上。（它不得超过列宽限制，如果包含非空块，则 `{` 后必须有换行。）[第 4.5 节](#45-换行)的换行规则适用，包括续行的 +4 缩进。对于箭头后有非空块的 switch 规则，与其他地方的块规则相同：`{` 和 `}` 之间的行相对于 switch 标签行再缩进 +2。

```java
switch (number) {
  case 0, 1 -> handleZeroOrOne();
  case 2 ->
      handleTwoWithAnExtremelyLongMethodCallThatWouldNotFitOnTheSameLine();
  default -> {
    logger.atInfo().log("Surprising number %s", number);
    handleSurprisingNumber(number);
  }
}
```

在旧式 switch 中，每个 switch 标签的冒号后跟一个换行。语句组中的语句再缩进 +2。

#### 4.8.4.2 Fall-through：需要注释

在旧式 switch 块中，每个语句组要么突然终止（使用 `break`、`continue`、`return` 或抛出的异常），要么用注释标记以指示执行将或*可能*继续到下一个语句组。任何传达 fall-through 意图的注释都是足够的（通常是 `// fall through`）。此特殊注释在 switch 块的最后一个语句组中不需要。示例：

```java
switch (input) {
  case 1:
  case 2:
    prepareOneOrTwo();
  // fall through
  case 3:
    handleOneTwoOrThree();
    break;
  default:
    handleLargeNumber(input);
}
```

注意 `case 1:` 之后不需要注释，只在语句组末尾需要。

新式 switch 中没有 fall-through。

#### 4.8.4.3 穷举性和 `default` 标签的存在

Java 语言要求 switch 表达式和多种 switch 语句是*穷举的*。这实际上意味着每个可能的 switch 值都将被某个 switch 标签匹配。如果 switch 有 `default` 标签，或者例如被 switch 的值是枚举且每个枚举值都被 switch 标签匹配，则 switch 是穷举的。Google 风格要求*每个* switch 都是穷举的，即使语言本身不要求。这可能需要添加 `default` 标签，即使它不包含代码。

#### 4.8.4.4 Switch 表达式

Switch 表达式必须是新式 switch：

```java
  return switch (list.size()) {
    case 0 -> "";
    case 1 -> list.getFirst();
    default -> String.join(", ", list);
  };
```

### 4.8.5 注解

#### 4.8.5.1 类型使用注解

类型使用注解出现在被注解类型的紧前面。如果注解被元注解 `@Target(ElementType.TYPE_USE)` 标记，则它是类型使用注解。示例：

```java
final @Nullable String name;

public @Nullable Person getPersonByName(String name);
```

#### 4.8.5.2 类、包和模块注解

应用于类、包或模块声明的注解出现在文档块之后，每个注解独占一行（即每行一个注解）。这些换行不构成换行（[第 4.5 节，换行](#45-换行)），因此缩进级别不增加。示例：

```java
/** This is a class. */
@Deprecated
@CheckReturnValue
public final class Frozzler { ... }
```

```java
/** This is a package. */
@Deprecated
@CheckReturnValue
package com.example.frozzler;
```

```java
/** This is a module. */
@Deprecated
@SuppressWarnings("CheckReturnValue") // TODO: b/123 - Fix existing CRV violations.
module com.example.frozzler { ... }
```

#### 4.8.5.3 方法和构造函数注解

方法和构造函数声明上的注解规则与[上一节](#4852-类包和模块注解)相同。示例：

```java
@Deprecated
@Override
public String getNameIfPresent() { ... }
```

**例外：** 如果方法或构造函数只有*单个*、*无参数*注解，它*可以*与签名的第一行一起出现，例如：

```java
@Override public int hashCode() { ... }
```

#### 4.8.5.4 字段注解

应用于字段的注解也出现在文档块之后，但在这种情况下，*多个*注解（可能参数化）可以列在同一行上；例如：

```java
@Partial @Mock DataLoader loader;
```

#### 4.8.5.5 参数和局部变量注解

对于参数或局部变量上的注解格式没有特定规则（当然，当注解是类型使用注解时除外）。

### 4.8.6 注释

本节讨论*实现注释*。Javadoc 在[第 7 节，Javadoc](#7-javadoc) 中单独讨论。

任何换行都可以在任意空白后跟一个实现注释。这样的注释使该行成为非空行。

#### 4.8.6.1 块注释风格

块注释与周围代码缩进级别相同。它们可以是 `/* ... */` 风格或 `// ...` 风格。对于多行 `/* ... */` 注释，后续行必须以 `*` 开始，与上一行的 `*` 对齐。

```java
/*
 * This is          // And so           /* Or you can
 * okay.            // is this.          * even do this. */
 */
```

注释不用星号或其他字符绘制的框包围。

> **提示：** 编写多行注释时，如果希望自动代码格式化器在必要时重新换行，请使用 `/* ... */` 风格（段落风格）。大多数格式化器不会在 `// ...` 风格注释块中重新换行。

#### 4.8.6.2 TODO 注释

对临时代码、短期解决方案或足够好但不完美的代码使用 `TODO` 注释。

`TODO` 注释以全大写的 `TODO` 开始，后跟冒号和包含上下文的资源链接（理想情况下是错误引用）。错误引用更可取，因为错误会被跟踪并有后续注释。在此上下文后跟一个用连字符 `-` 引入的解释性字符串。

目的是有一个一致的 `TODO` 格式，可以搜索以了解如何获取更多详细信息。

```java
// TODO: crbug.com/12345678 - Remove this after the 2047q4 compatibility window expires.
```

避免添加引用个人或团队作为上下文的 TODO：

```java
// TODO: @yourusername - File an issue and use a '*' for repetition.
```

如果你的 `TODO` 是"在将来的某个日期做某事"的形式，请确保包含非常具体的日期（"Fix by November 2005"）或非常具体的事件（"Remove this code when all clients can handle XML responses."）。

### 4.8.7 修饰符

类和成员修饰符（如果存在）按 Java 语言规范推荐的顺序出现：

```
public protected private abstract default static final sealed non-sealed
  transient volatile synchronized native strictfp
```

`requires` 模块指令上的修饰符（如果存在）按以下顺序出现：

```
transitive static
```

### 4.8.8 数值字面量

`long` 类型的整数字面量使用大写 `L` 后缀，从不使用小写（以避免与数字 `1` 混淆）。例如，`3000000000L` 而不是 `3000000000l`。

### 4.8.9 文本块

文本块的开引号 `"""` 始终在新行上。该行可以遵循与其他构造相同的缩进规则，也可以完全没有缩进（因此从左边距开始）。闭引号 `"""` 在新行上，与开引号 `"""` 缩进相同，并且可以在同一行后跟更多代码。文本块中的每一行文本至少与开引号和闭引号 `"""` 缩进相同。（如果一行缩进更多，则文本块定义的字符串字面量将在该行开头有空格。）

文本块的内容可以超过[列宽限制](#44-列宽限制100)。

---

**上一章**: [[03-source-file-structure源文件结构]]
**下一章**: [[05-naming命名规范]]
