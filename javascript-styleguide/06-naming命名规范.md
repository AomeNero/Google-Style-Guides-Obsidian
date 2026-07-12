---
title: "6 命名规范"
category: "JavaScript"
tags: [Google, Style Guide, JavaScript, Naming, CamelCase]
---

# 6 命名规范

## 6.1 所有标识符通用的规则

标识符只使用 ASCII 字母和数字，在下面注明的少数情况下使用下划线，极少数情况下（当 Angular 等框架要求时）使用美元符号。

在合理范围内，给出尽可能描述性的名称。不要担心节省水平空间，因为让新读者立即理解您的代码要重要得多。不要使用对项目外部读者来说模糊或不熟悉的缩写，也不要通过删除单词内的字母来缩写。

```javascript
errorCount          // 不缩写。
dnsConnectionIndex  // 大多数人都知道 "DNS" 代表什么。
referrerUrl         // "URL" 同理。
customerId          // "Id" 既普遍又不太可能被误解。
```

不允许：

```javascript
n                   // 无意义。
nErr                // 模糊的缩写。
nCompConns          // 模糊的缩写。
wgcConnections      // 只有你的团队知道这代表什么。
pcReader            // 很多东西都可以缩写为 "pc"。
cstmrId             // 删除了内部字母。
kSecondsPerDay      // 不要使用匈牙利命名法。
```

**例外**：作用域在 10 行或更少的变量，包括*不*属于导出 API 的参数，*可以*使用短（例如单个字母）变量名。

## 6.2 按标识符类型的规则

### 6.2.1 包名

包名全部使用 `lowerCamelCase`。例如，`my.exampleCode.deepSpace`，而不是 `my.examplecode.deepspace` 或 `my.example_code.deep_space`。

**例外**：包名可以符合 TypeScript 的基于路径的模式。这通常是全小写，文件名中存在的下划线保持不变。

### 6.2.2 类名

类、接口、记录和 typedef 名称使用 `UpperCamelCase` 编写。未导出的类只是局部变量：它们不标记为 `@private`。

类型名称通常是名词或名词短语。例如，`Request`、`ImmutableView` 或 `VisibilityMode`。此外，接口名称有时可以是形容词或形容词短语（例如 `Readable`）。

### 6.2.3 方法名

方法名使用 `lowerCamelCase` 编写。`@private` 方法的名称可以选择以下划线结尾。

方法名通常是动词或动词短语。例如，`sendMessage` 或 `stop_`。属性的 getter 和 setter 方法永远不是必需的，但如果使用，应命名为 `getFoo`（或对于布尔值可选 `isFoo` 或 `hasFoo`），或 `setFoo(value)` 用于 setter。

下划线也可以出现在 JsUnit 测试方法名称中，以分隔名称的逻辑组成部分。一个典型的模式是 `test<MethodUnderTest>_<state>_<expectedOutcome>`，例如 `testPop_emptyStack_throws`。没有一种正确的方式来命名测试方法。

### 6.2.4 枚举名

枚举名使用 `UpperCamelCase` 编写，类似于类，通常应该是单数名词。枚举中的各个项目使用 `CONSTANT_CASE` 命名。

### 6.2.5 常量名

常量名使用 `CONSTANT_CASE`：所有大写字母，单词用下划线分隔。常量没有理由以下划线结尾，因为私有静态属性可以被（隐式私有的）模块局部变量替代。

#### 6.2.5.1 "常量"的定义

每个常量都是 `@const` 静态属性或模块局部 `const` 声明，但并非所有 `@const` 静态属性和模块局部 `const` 都是常量。在选择常量大小写之前，考虑该字段是否真的感觉像一个*深度不可变*的常量。例如，如果该实例的任何可观察状态可以改变，它几乎肯定不是常量。仅仅打算永远不修改对象通常是不够的。

示例：

```javascript
// 常量
const NUMBER = 5;
/** @const */ exports.NAMES = goog.debug.freeze(['Ed', 'Ann']);
/** @enum */ exports.SomeEnum = { ENUM_CONSTANT: 'value' };

// 不是常量
let letVariable = 'non-const';

class MyClass {
  constructor() { /** @const {string} */ this.nonStatic = 'non-static'; }
};
/** @type {string} */
MyClass.staticButMutable = '不是 @const，可以重新赋值';

const /** Set<string> */ mutableCollection = new Set();

const /** MyImmutableContainer<SomeMutableType> */ stillMutable =
    new MyImmutableContainer(mutableInner);

const {Foo} = goog.require('my.foo');  // 反映导入的名称

const logger = log.getLogger('loggers.are.not.immutable');
```

常量的名称通常是名词或名词短语。

#### 6.2.5.2 局部别名

局部别名应在提高可读性时使用，而不是使用完全限定名称。遵循与 `goog.require` 相同的规则（[`goog.require` 和 `goog.requireType` 语句](#36-googrequire-和-googrequiretype-语句)），保持别名的最后一部分。别名也可以在函数内使用。别名必须是 `const`。

示例：

```javascript
const staticHelper = importedNamespace.staticHelper;
const CONSTANT_NAME = ImportedClass.CONSTANT_NAME;
const {assert, assertInstanceof} = asserts;
```

### 6.2.6 非常量字段名

非常量字段名（静态或其他）使用 `lowerCamelCase` 编写，私有字段可选以下划线结尾。

这些名称通常是名词或名词短语。例如，`computedValues` 或 `index_`。

### 6.2.7 参数名

参数名使用 `lowerCamelCase` 编写。请注意，即使参数期望构造函数，这也适用。

公共方法中不应使用单字符参数名。

**例外**：当第三方框架要求时，参数名可以以 `$` 开头。此例外不适用于任何其他标识符（例如局部变量或属性）。

### 6.2.8 局部变量名

局部变量名使用 `lowerCamelCase` 编写，模块局部（顶层）常量除外，如上所述。函数作用域中的常量仍使用 `lowerCamelCase` 命名。请注意，即使变量持有构造函数，也使用 `lowerCamelCase`。

### 6.2.9 模板参数名

模板参数名应是简洁的、单词或单字母标识符，且必须全大写，如 `TYPE` 或 `THIS`。

### 6.2.10 模块局部名

未导出的模块局部名称是隐式私有的。它们不标记为 `@private`。这适用于类、函数、变量、常量、枚举和其他模块局部标识符。

## 6.3 驼峰命名法：定义

有时将英语短语转换为驼峰命名法有不止一种合理的方式，例如当存在首字母缩写词或不寻常的构造如 "IPv6" 或 "iOS" 时。为了提高可预测性，Google 风格指定了以下（近乎）确定性的方案。

从名称的散文形式开始：

1. 将短语转换为纯 ASCII 并删除所有撇号。例如，"Müller's algorithm" 可能变成 "Muellers algorithm"。
2. 将此结果分成单词，在空格和任何剩余标点符号（通常是连字符）处拆分。
   - 推荐：如果任何单词在常见用法中已经具有常规的驼峰形式，将其分成组成部分（例如，"AdWords" 变成 "ad words"）。请注意，像 "iOS" 这样的单词本身并不真正属于驼峰形式；它违背任何惯例，因此此建议不适用。
3. 现在将所有内容小写（包括首字母缩写词），然后只大写以下内容的第一个字符：
   - ... 每个单词，以产生 `UpperCamelCase`，或
   - ... 除第一个外的每个单词，以产生 `lowerCamelCase`
4. 最后，将所有单词连接成单个标识符。

请注意，原始单词的大小写几乎完全被忽略。

`lowerCamelCase` 的示例：

| 散文形式 | 正确 | 不正确 |
|---------|------|--------|
| "XML HTTP request" | `xmlHttpRequest` | `XMLHTTPRequest` |
| "new customer ID" | `newCustomerId` | `newCustomerID` |
| "inner stopwatch" | `innerStopwatch` | `innerStopWatch` |
| "supports IPv6 on iOS?" | `supportsIpv6OnIos` | `supportsIPv6OnIOS` |
| "YouTube importer" | `youTubeImporter` | `youtubeImporter`* |

*可接受，但不推荐。

对于 `UpperCamelCase` 的示例，将每个正确的 `lowerCamelCase` 示例的首字母大写。

注意：某些单词在英语中存在模糊的连字符：例如 "nonempty" 和 "non-empty" 都是正确的，因此方法名 `checkNonempty` 和 `checkNonEmpty` 同样都是正确的。
