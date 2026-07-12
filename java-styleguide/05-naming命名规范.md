---
title: "5. 命名规范"
category: "Java"
tags: [Google, Style Guide, Java, Naming]
---

# 5. 命名规范

## 5.1 所有标识符的通用规则

标识符仅使用 ASCII 字母和数字，在下面提到的少数情况下使用下划线。因此，每个有效的标识符名称都与正则表达式 `\w+` 匹配。

在 Google 风格中，**不使用**特殊的前缀或后缀。例如，这些名称不是 Google 风格：`name_`、`mName`、`s_name` 和 `kName`。

## 5.2 按标识符类型的规则

### 5.2.1 包名和模块名

包名和模块名仅使用小写字母和数字（无下划线）。连续的单词简单地连接在一起。例如，`com.example.deepspace`，而不是 `com.example.deepSpace` 或 `com.example.deep_space`。

### 5.2.2 类名

类名使用 [UpperCamelCase](#53-驼峰命名法定义) 风格。

类名通常是名词或名词短语。例如，`Character` 或 `ImmutableList`。接口名也可以是名词或名词短语（例如，`List`），但有时可以是形容词或形容词短语（例如，`Readable`）。

对于注解类型没有特定的规则或成熟的约定。

*测试*类名以 `Test` 结尾，例如，`HashIntegrationTest`。如果它覆盖单个类，则其名称是该类的名称加上 `Test`，例如 `HashImplTest`。

### 5.2.3 方法名

方法名使用 [lowerCamelCase](#53-驼峰命名法定义) 风格。

方法名通常是动词或动词短语。例如，`sendMessage` 或 `stop`。

在 JUnit *测试*方法名中，下划线可用于分隔名称的逻辑组件，*每个*组件使用 [lowerCamelCase](#53-驼峰命名法定义) 风格书写，例如 `transferMoney_deductsFromSource`。命名测试方法没有唯一正确的方式。

### 5.2.4 常量名

常量名使用 `UPPER_SNAKE_CASE`：全大写字母，每个单词之间用单个下划线分隔。但什么是常量？

常量是内容深度不可变且方法没有可检测副作用的静态 final 字段。示例包括原始类型、字符串、不可变值类以及设置为 `null` 的任何内容。如果实例的任何可观察状态可以改变，则它不是常量。仅仅*打算*永远不修改对象是不够的。示例：

```java
// 常量
static final int NUMBER = 5;
static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");
static final Map<String, Integer> AGES = ImmutableMap.of("Ed", 35, "Ann", 32);
static final Joiner COMMA_JOINER = Joiner.on(','); // 因为 Joiner 是不可变的
static final SomeMutableType[] EMPTY_ARRAY = {};

// 非常量
static String nonFinal = "non-final";
final String nonStatic = "non-static";
static final Set<String> mutableCollection = new HashSet<String>();
static final ImmutableSet<SomeMutableType> mutableElements = ImmutableSet.of(mutable);
static final ImmutableMap<String, SomeMutableType> mutableValues =
    ImmutableMap.of("Ed", mutableInstance, "Ann", mutableInstance2);
static final Logger logger = Logger.getLogger(MyClass.getName());
static final String[] nonEmptyArray = {"these", "can", "change"};
```

这些名称通常是名词或名词短语。

### 5.2.5 非常量字段名

非常量字段名（静态或其他）使用 [lowerCamelCase](#53-驼峰命名法定义) 风格。

这些名称通常是名词或名词短语。例如，`computedValues` 或 `index`。

### 5.2.6 参数名

参数名使用 [lowerCamelCase](#53-驼峰命名法定义) 风格。

公共方法中应避免使用单字符参数名。

### 5.2.7 局部变量名

局部变量名使用 [lowerCamelCase](#53-驼峰命名法定义) 风格。

即使是 final 和不可变的，局部变量也不被视为常量，不应按常量风格命名。

### 5.2.8 类型变量名

每个类型变量使用以下两种风格之一命名：

- 单个大写字母，可选地后跟单个数字（例如 `E`、`T`、`X`、`T2`）

- 使用类名形式的名称（参见[第 5.2.2 节，类名](#522-类名)），后跟大写字母 `T`（示例：`RequestT`、`FooBarT`）

### 5.2.9 未命名变量

`_` 语法用于未命名变量和参数，在适用的地方允许使用。例如：

```java
Predicate<String> alwaysTrue = _ -> true;
```

## 5.3 驼峰命名法：定义

有时将英语短语转换为驼峰命名法有多种合理方式，例如当存在首字母缩写或不寻常的构造（如"IPv6"或"iOS"）时。为了提高可预测性，Google 风格指定了以下（近乎）确定性的方案。

从名称的散文形式开始：

1. 将短语转换为纯 ASCII 并删除所有撇号。例如，"Müller's algorithm" 可能变成 "Muellers algorithm"。

2. 将此结果拆分为单词，在空格和任何剩余标点符号（通常是连字符）处拆分。
   - *推荐：* 如果任何单词在常见用法中已有传统的驼峰形式，请将其拆分为组成部分（例如，"AdWords" 变成 "ad words"）。注意，像 "iOS" 这样的词本身并不真正是驼峰命名法；它违反*任何*约定，因此此建议不适用。

3. 现在将*所有内容*小写（包括首字母缩写），然后仅将以下内容的首字母大写：
   - ... 每个单词，产生*大驼峰命名法*（UpperCamelCase），或
   - ... 除第一个外的每个单词，产生*小驼峰命名法*（lowerCamelCase）

4. 最后，将所有单词连接成单个标识符。注意，原始单词的大小写几乎完全被忽略。

在极少数情况下（例如，多部分版本号），你可能需要使用下划线分隔相邻数字，因为数字没有大小写变体。

示例：

| 散文形式 | 正确 | 不正确 |
|----------|------|--------|
| "XML HTTP request" | `XmlHttpRequest` | `XMLHTTPRequest` |
| "new customer ID" | `newCustomerId` | `newCustomerID` |
| "inner stopwatch" | `innerStopwatch` | `innerStopWatch` |
| "supports IPv6 on iOS?" | `supportsIpv6OnIos` | `supportsIPv6OnIOS` |
| "YouTube importer" | `YouTubeImporter`<br>`YoutubeImporter`* | |
| "Turn on 2SV" | `turnOn2sv` | `turnOn2Sv` |
| "Guava 33.4.6" | `guava33_4_6` | `guava3346` |

*可接受，但不推荐。

> **注意：** 有些词在英语中的连字符使用是模糊的：例如 "nonempty" 和 "non-empty" 都是正确的，所以方法名 `checkNonempty` 和 `checkNonEmpty` 同样都是正确的。

---

**上一章**: [[04-formatting格式化]]
**下一章**: [[06-programming-practices编程实践]]
