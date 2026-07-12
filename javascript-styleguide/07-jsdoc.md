---
title: "7 JSDoc"
category: "JavaScript"
tags: [Google, Style Guide, JavaScript, JSDoc, Documentation, Type Annotations]
---

# 7 JSDoc

[JSDoc](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler) 用于所有类、字段和方法。

## 7.1 一般形式

JSDoc 块的基本格式如下例所示：

```javascript
/**
 * 这里写多行 JSDoc 文本，
 * 正常换行。
 * @param {number} arg 要做某事的数字。
 */
function doSomething(arg) { … }
```

或在这个单行示例中：

```javascript
/** @const @private {!Foo} 一小段 JSDoc。 */
this.foo_ = foo;
```

如果单行注释溢出到多行，它必须使用多行风格，`/**` 和 `*/` 各在自己的行上。

许多工具从 JSDoc 注释中提取元数据以执行代码验证和优化。因此，这些注释**必须**格式正确。

## 7.2 Markdown

JSDoc 使用 Markdown 编写，但在必要时可以包含 HTML。

请注意，自动提取 JSDoc 的工具（例如 [JsDossier](https://github.com/jleyba/js-dossier)）通常会忽略纯文本格式，所以如果您这样做：

```javascript
/**
 * 基于三个因素计算权重：
 *   发送的项目
 *   接收的项目
 *   最后时间戳
 */
```

它会变成这样：

```
基于三个因素计算权重：发送的项目 接收的项目 最后时间戳
```

相反，编写 Markdown 列表：

```javascript
/**
 * 基于三个因素计算权重：
 *
 *  - 发送的项目
 *  - 接收的项目
 *  - 最后时间戳
 */
```

## 7.3 JSDoc 标签

Google 风格允许 JSDoc 标签的子集。有关完整列表，请参阅 [JSDoc 标签参考](#91-jsdoc-标签参考)。大多数标签必须占据自己的行，标签在行的开头。

不允许：

```javascript
/**
 * "param" 标签必须占据自己的行，不能合并。
 * @param {number} left @param {number} right
 */
function add(left, right) { ... }
```

不需要任何额外数据的简单标签（如 `@private`、`@const`、`@final`、`@export`）可以合并到同一行，在适当时带有可选类型。

```javascript
/**
 * 将更复杂的注解（如 "implements" 和 "template"）
 * 放在它们自己的行上。多个简单标签（如 "export" 和 "final"）
 * 可以合并为一行。
 * @export @final
 * @implements {Iterable<TYPE>}
 * @template TYPE
 */
class MyClass {
  /**
   * @param {!ObjType} obj 某个对象。
   * @param {number=} num 一个可选的数字。
   */
  constructor(obj, num = 42) {
    /** @private @const {!Array<!ObjType|number>} */
    this.data_ = [obj, num];
  }
}
```

关于何时合并标签或以何种顺序合并，没有硬性规定，但要保持一致。

有关在 JavaScript 中注解类型的一般信息，请参阅[为 Closure Compiler 注解 JavaScript](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler) 和 [Closure 类型系统中的类型](https://github.com/google/closure-compiler/wiki/Types-in-the-Closure-Type-System)。

## 7.4 换行

换行的块标签缩进四个空格。换行的描述文本可以与前面行的描述对齐，但不推荐这种水平对齐。

```javascript
/**
 * 说明长参数/返回描述的换行。
 * @param {string} foo 这是一个描述太长而不能放在一行的参数。
 * @return {number} 这返回一个描述太长而不能放在一行的值。
 */
exports.method = function(foo) {
  return 5;
};
```

在换行 `@desc` 或 `@fileoverview` 描述时不要缩进。

## 7.5 顶层/文件级注释

文件可以有顶层文件概述。版权信息、作者信息和默认[可见性级别](#711-可见性注解)是可选的。当文件包含多个类定义时，通常建议使用文件概述。顶层注释旨在让不熟悉代码的读者了解此文件的内容。如果存在，它可以提供文件内容的描述以及任何依赖项或兼容性信息。换行不缩进。

示例：

```javascript
/**
 * @fileoverview 文件描述、其用途和
 * 关于其依赖项的信息。
 * @package
 */
```

## 7.6 类注释

类、接口和记录必须用描述和任何模板参数、实现的接口、可见性或其他适当的标签记录。类描述应为读者提供足够的信息，以了解如何以及何时使用该类，以及正确使用该类所需的任何额外考虑。文本描述可以在构造函数上省略。定义类时，`@constructor` 和 `@extends` 注解不与 `class` 关键字一起使用，除非它扩展了泛型类。定义 `@interface` 或 `@record` 时，定义子类时使用 `@extends` 注解，且从不使用 `extends` 关键字。

```javascript
/**
 * 一个做很酷事情的更高级的事件目标。
 * @implements {Iterable<string>}
 */
class MyFancyTarget extends EventTarget {
  /**
   * @param {string} arg1 一个使这更有趣的参数。
   * @param {!Array<number>} arg2 要处理的数字列表。
   */
  constructor(arg1, arg2) {
    // ...
  }
};

/**
 * 记录也很有用。
 * @extends {Iterator<TYPE>}
 * @record
 * @template TYPE
 */
class Listable {
  /** @return {TYPE} 队列中的下一个要返回的项目。 */
  next() {}
}
```

## 7.7 枚举和 typedef 注释

所有枚举和 typedef 必须在前面的行上用适当的 JSDoc 标签（`@typedef` 或 `@enum`）记录。公共枚举和 typedef 还必须有描述。各个枚举项可以在前面的行上用 JSDoc 注释记录。

```javascript
/**
 * 一个有用且经常重用的类型联合。
 * @typedef {!FruitType|!FruitTypeEnum}
 */
let CoolUnionType;
 
/**
 * 水果类型。
 * @enum {string}
 */
const FruitTypeEnum = {
  /** 这种非常酸。 */
  SOUR: 'sour',
  /** 不那么酸的那种。 */
  SWEET: 'sweet',
};
```

typedef 对于定义短记录类型或联合、复杂函数或泛型类型的别名很有用。应避免对具有多个字段的记录类型使用 typedef，因为它们不允许记录各个字段，也不允许使用模板或递归引用。对于大型记录类型，优先使用 `@record`。

## 7.8 方法和函数注释

在方法和命名函数中，参数和返回类型必须记录，即使对于相同签名的 `@override` 也是如此。必要时应记录 `this` 类型。如果函数没有非空 `return` 语句，可以省略返回类型。

如果方法、参数和返回描述（但不是类型）从方法的其余 JSDoc 或其签名中显而易见，可以省略。

方法描述以描述方法功能的动词短语开头。这个短语不是祈使句，而是用第三人称编写，就像前面有一个隐含的"This method ..."。

如果方法重写了超类方法，它必须包含 `@override` 注解。对于重写的方法，所有 `@param` 和 `@return` 注解必须显式指定，即使没有从超类方法细化的类型。这是为了与 TypeScript 保持一致。

```javascript
/** 做某事的类。 */
class SomeClass extends SomeBaseClass {
  /**
   * 操作 MyClass 的实例并返回某些内容。
   * @param {!MyClass} obj 一个因某种原因需要详细解释的对象，
   *     解释跨越多行。
   * @param {!OtherClass} obviousOtherClass
   * @return {boolean} 是否发生了某些事情。
   */
  someMethod(obj, obviousOtherClass) { ... }

  /**
   * @param {string} param
   * @return {string}
   * @override
   */
  overriddenMethod(param) { ... }
}

/**
 * 演示顶层函数如何遵循相同的规则。这个函数
 * 创建一个数组。
 * @param {TYPE} arg
 * @return {!Array<TYPE>}
 * @template TYPE
 */
function makeArray(arg) { ... }
```

如果您只需要记录函数的参数和返回类型，可以选择在函数签名中使用内联 JSDoc。这些内联 JSDoc 指定返回和参数类型，不使用标签。

```javascript
function /** string */ foo(/** number */ arg) {...}
```

如果您需要描述或标签，在方法上方使用单个 JSDoc 注释。例如，返回值的方法需要 `@return` 标签。

```javascript
class MyClass {
  /**
   * @param {number} arg
   * @return {string}
   */
  bar(arg) {...}
}
```

```javascript
// 非法的内联 JSDoc。

class MyClass {
  /** @return {string} */ foo() {...}
}

/** 这里不允许内联函数描述。 */ function bar() {...}

function /** 函数描述在这里也是非法的。 */ baz() {...}
```

在匿名函数中，注解通常是可选的。如果自动类型推断不足或显式注解提高了可读性，则像这样注解参数和返回类型：

```javascript
promise.then(
    /** @return {string} */
    (/** !Array<string> */ items) => {
      doSomethingWith(items);
      return items[0];
    });
```

有关函数类型表达式，请参阅[函数类型表达式](#7104-函数类型表达式)。

## 7.9 属性注释

属性类型必须记录。对于私有属性，如果名称和类型提供了足够的文档来理解代码，可以省略描述。

公共导出的常量以与属性相同的方式注释。

```javascript
/** 我的类。 */
class MyClass {
  /** @param {string=} someString */
  constructor(someString = 'default string') {
    /** @private @const {string} */
    this.someString_ = someString;

    /** @private @const {!OtherType} */
    this.someOtherThing_ = functionThatReturnsAThing();

    /**
     * 每个窗格的最大事物数。
     * @type {number}
     */
    this.someProperty = 4;
  }
}

/**
 * 放弃前我们将尝试的次数。
 * @const {number}
 */
MyClass.RETRY_COUNT = 33;
```

## 7.10 类型注解

类型注解出现在 `@param`、`@return`、`@this` 和 `@type` 标签上，以及可选的 `@const`、`@export` 和任何可见性标签上。附加到 JSDoc 标签的类型注解必须始终用大括号括起来。

### 7.10.1 可空性

类型系统定义了修饰符 `!` 和 `?` 分别用于非空和可空。这些修饰符必须在类型之前。

可空性修饰符对不同类型有不同的要求，分为两大类：

1. 原始类型（`string`、`number`、`boolean`、`symbol`、`undefined`、`null`）和字面量（`{function(...): ...}` 和 `{{foo: string...}}`）的类型注解默认始终是非空的。使用 `?` 修饰符使其可空，但省略多余的 `!`。
2. 引用类型（通常是 `UpperCamelCase` 中的任何内容，包括 `some.namespace.ReferenceType`）引用在其他地方定义的类、枚举、记录或 typedef。由于这些类型可能可空也可能不可空，仅从名称无法判断它是否可空。始终对这些类型使用显式的 `?` 和 `!` 修饰符，以防止使用点的歧义。

错误：

```javascript
const /** MyObject */ myObject = null; // 非原始类型必须注解。
const /** !number */ someNum = 5; // 原始类型默认非空。
const /** number? */ someNullableNum = null; // ? 应在类型之前。
const /** !{foo: string, bar: number} */ record = ...; // 已经是非空的。
const /** MyTypeDef */ def = ...; // 不确定 MyTypeDef 是否可空。

// 不确定是对象（可空）、枚举（非空，除非另有说明）
// 还是 typedef（取决于定义）。
const /** SomeCamelCaseName */ n = ...;
```

正确：

```javascript
const /** ?MyObject */ myObject = null;
const /** number */ someNum = 5;
const /** ?number */ someNullableNum = null;
const /** {foo: string, bar: number} */ record = ...;
const /** !MyTypeDef */ def = ...;
const /** ?SomeCamelCaseName */ n = ...;
```

### 7.10.2 类型转换

在编译器无法准确推断表达式类型，且 [goog.asserts](https://google.github.io/closure-library/api/goog.asserts.html) 中的断言函数无法补救的情况下，可以通过添加类型注解注释并将表达式括在括号中来收紧类型。请注意，括号是必需的。

```javascript
/** @type {number} */ (x)
```

### 7.10.3 模板参数类型

始终指定模板参数。这样编译器可以做得更好，也使读者更容易理解代码的功能。

错误：

```javascript
const /** !Object */ users = {};
const /** !Array */ books = [];
const /** !Promise */ response = ...;
```

正确：

```javascript
const /** !Object<string, !User> */ users = {};
const /** !Array<string> */ books = [];
const /** !Promise<!Response> */ response = ...;

const /** !Promise<undefined> */ thisPromiseReturnsNothingButParameterIsStillUseful = ...;
const /** !Object<string, *> */ mapOfEverything = {};
```

不应使用模板参数的情况：

- `Object` 用于类型层次结构而不是类似映射的结构。

### 7.10.4 函数类型表达式

**术语说明**：*函数类型表达式*指的是在注解中使用 `function` 关键字的函数类型注解（参见下面的示例）。

在给出函数定义的地方，不要使用函数类型表达式。使用 `@param` 和 `@return` 指定参数和返回类型，或使用内联注解（请参阅[方法和函数注释](#78-方法和函数注释)）。这包括匿名函数和定义并分配给 const 的函数（函数 jsdoc 出现在整个赋值表达式之上）。

函数类型表达式在 `@typedef`、`@param` 或 `@return` 内部需要。如果变量或函数类型的属性没有立即用函数定义初始化，也要使用它。

```javascript
/** @private {function(string): string} */
this.idGenerator_ = googFunctions.identity;
```

使用函数类型表达式时，始终显式指定返回类型。否则默认返回类型是 "unknown"（`?`），这会导致奇怪和意外的行为，很少是实际想要的。

错误 - 类型错误，但没有给出警告：

```javascript
/** @param {function()} generateNumber */
function foo(generateNumber) {
  const /** number */ x = generateNumber();  // 这里没有编译时类型错误。
}

foo(() => 'clearly not a number');
```

正确：

```javascript
/**
 * @param {function(): *} inputFunction1 可以返回任何类型。
 * @param {function(): undefined} inputFunction2 肯定不返回任何东西。
 * 注意：`foo` 本身的返回类型被安全地推断为 {undefined}。
 */
function foo(inputFunction1, inputFunction2) {...}
```

### 7.10.5 空白

在类型注解中，每个逗号或冒号之后需要单个空格或换行。可以插入额外的换行以提高可读性或避免超出行宽限制。这些断行应根据适用的指南选择和缩进（例如[换行](#45-换行)和[块缩进](#42-块缩进2-空格)）。类型注解中不允许其他空白。

正确：

```javascript
/** @type {function(string): number} */

/** @type {{foo: number, bar: number}} */

/** @type {number|string} */

/** @type {!Object<string, string>} */

/** @type {function(this: Object<string, string>, number): string} */

/**
 * @type {function(
 *     !SuperDuperReallyReallyLongTypedefThatForcesTheLineBreak,
 *     !OtherVeryLongTypedef): string}
 */

/**
 * @type {!SuperDuperReallyReallyLongTypedefThatForcesTheLineBreak|
 *     !OtherVeryLongTypedef}
 */
```

错误：

```javascript
// 只在冒号后放空格
/** @type {function(string) : number} */

// 在冒号和逗号后放空格
/** @type {{foo:number,bar:number}} */

// 联合类型中没有空格
/** @type {number | string} */
```

## 7.11 可见性注解

可见性注解（`@private`、`@package`、`@protected`）可以在 `@fileoverview` 块中指定，或在任何导出的符号或属性上指定。不要为局部变量指定可见性，无论是在函数内还是在模块的顶层。`@private` 名称可以选择以下划线结尾。
