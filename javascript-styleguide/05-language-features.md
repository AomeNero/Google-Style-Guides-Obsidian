---
title: "5 语言特性"
category: "JavaScript"
tags: [Google, Style Guide, JavaScript, Language Features, const, let, Class, Function]
---

# 5 语言特性

JavaScript 包含许多可疑（甚至危险）的特性。本节描述了哪些特性可以或不可以使用，以及对其使用的任何额外约束。

本风格指南中未讨论的语言特性可以使用，无需使用建议。

## 5.1 局部变量声明

### 5.1.1 使用 `const` 和 `let`

使用 `const` 或 `let` 声明所有局部变量。默认使用 `const`，除非变量需要重新赋值。**不得**使用 `var` 关键字。

### 5.1.2 每个声明一个变量

每个局部变量声明只声明一个变量：不使用 `let a = 1, b = 2;` 这样的声明。

### 5.1.3 需要时声明，尽快初始化

局部变量**不**习惯性地在其包含块或类块构造的开头声明。相反，局部变量在首次使用点附近声明（在合理范围内），以最小化其作用域，并尽快初始化。

### 5.1.4 根据需要声明类型

JSDoc 类型注解可以添加在声明行的上方，或者如果没有其他 JSDoc 存在，则内联在变量名之前。

示例：

```javascript
const /** !Array<number> */ data = [];

/**
 * 某些描述。
 * @type {!Array<number>}
 */
const data = [];
```

不允许混合内联和 JSDoc 风格：编译器只会处理第一个 JSDoc，内联注解将丢失。

```javascript
// 错误
/** 某些描述。 */
const /** !Array<number> */ data = [];
```

**提示**：在许多情况下，编译器可以推断模板化类型但不能推断其参数。当初始化字面量或构造函数调用不包含模板参数类型的任何值时（例如空数组、对象、`Map` 或 `Set`），或者如果变量在闭包中被修改，尤其如此。局部变量类型注解在这些情况下特别有帮助，因为否则编译器会将模板参数推断为 unknown。

## 5.2 数组字面量

### 5.2.1 使用尾随逗号

当最后一个元素和闭括号之间有换行时，包含尾随逗号。

示例：

```javascript
const values = [
  'first value',
  'second value',
];
```

### 5.2.2 不要使用可变参数 `Array` 构造函数

如果添加或删除参数，构造函数容易出错。使用字面量代替。

不允许：

```javascript
const a1 = new Array(x1, x2, x3);
const a2 = new Array(x1, x2);
const a3 = new Array(x1);
const a4 = new Array();
```

这按预期工作，除了第三种情况：如果 `x1` 是整数，那么 `a3` 是大小为 `x1` 的数组，其中所有元素都是 `undefined`。如果 `x1` 是任何其他数字，则会抛出异常，如果是其他任何东西，则将是单元素数组。

相反，写：

```javascript
const a1 = [x1, x2, x3];
const a2 = [x1, x2];
const a3 = [x1];
const a4 = [];
```

在适当时，允许使用 `new Array(length)` 显式分配给定长度的数组。

### 5.2.3 非数字属性

不要在数组上定义或使用非数字属性（`length` 除外）。使用 `Map`（或 `Object`）代替。

### 5.2.4 解构

数组字面量可以用在赋值的左侧以执行解构（例如从单个数组或可迭代对象中解包多个值）。可以在末尾包含"rest"元素（`...` 和变量名之间没有空格）。如果未使用元素，应省略。

```javascript
const [a, b, c, ...rest] = generateResults();
let [, b,, d] = someArray;
```

解构也可以用于函数参数（请注意，参数名是必需的但会被忽略）。如果解构的数组参数是可选的，始终指定 `[]` 作为默认值，并在左侧提供默认值：

```javascript
/** @param {!Array<number>=} param1 */
function optionalDestructuring([a = 4, b = 2] = []) { … };
```

不允许：

```javascript
function badDestructuring([a, b] = [4, 2]) { … };
```

**提示**：对于将多个值打包到函数参数或返回值中，尽可能优先使用对象解构而不是数组解构，因为它允许命名各个元素并为每个元素指定不同的类型。

### 5.2.5 展开运算符

数组字面量可以包含展开运算符（`...`）以展平一个或多个其他可迭代对象的元素。应使用展开运算符而不是使用 `Array.prototype` 的更笨拙的构造。`...` 后面没有空格。

示例：

```javascript
[...foo]   // 优于 Array.prototype.slice.call(foo)
[...foo, ...bar]   // 优于 foo.concat(bar)
```

## 5.3 对象字面量

### 5.3.1 使用尾随逗号

当最后一个属性和闭大括号之间有换行时，包含尾随逗号。

### 5.3.2 不要使用 `Object` 构造函数

虽然 `Object` 没有与 `Array` 相同的问题，但为了保持一致性，仍然不允许使用。使用对象字面量（`{}` 或 `{a: 0, b: 1, c: 2}`）代替。

### 5.3.3 不要混合带引号和不带引号的键

对象字面量可以表示*结构体*（带有不带引号的键和/或符号）或*字典*（带有带引号的和/或计算的键）。不要在单个对象字面量中混合这些键类型。

不允许：

```javascript
{
  width: 42, // 结构体风格的不带引号的键
  'maxWidth': 43, // 字典风格的带引号的键
}
```

这也延伸到将属性名传递给函数，如 `hasOwnProperty`。具体来说，这样做会在编译代码中出现问题，因为编译器无法重命名/混淆字符串字面量。

不允许：

```javascript
/** @type {{width: number, maxWidth: (number|undefined)}} */
const o = {width: 42};
if (o.hasOwnProperty('maxWidth')) {
  ...
}
```

最好这样实现：

```javascript
/** @type {{width: number, maxWidth: (number|undefined)}} */
const o = {width: 42};
if (o.maxWidth != null) {
  ...
}
```

### 5.3.4 计算属性名

计算属性名（例如 `{['key' + foo()]: 42}`）是允许的，被视为字典风格（带引号）的键（即不得与不带引号的键混合），除非计算属性是[符号](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol)（例如 `[Symbol.iterator]`）。枚举值也可以用作计算键，但不应在同一字面量中与非枚举键混合。

### 5.3.5 方法简写

方法可以使用方法简写（`{method() {… }}`）在对象字面量上定义，代替冒号后跟 `function` 或箭头函数字面量。

示例：

```javascript
return {
  stuff: 'candy',
  method() {
    return this.stuff;  // 返回 'candy'
  },
};
```

请注意，方法简写或 `function` 中的 `this` 指向对象字面量本身，而箭头函数中的 `this` 指向对象字面量外的作用域。

示例：

```javascript
class {
  getObjectLiteral() {
    this.stuff = 'fruit';
    return {
      stuff: 'candy',
      method: () => this.stuff,  // 返回 'fruit'
    };
  }
}
```

### 5.3.6 简写属性

对象字面量上允许简写属性。

示例：

```javascript
const foo = 1;
const bar = 2;
const obj = {
  foo,
  bar,
  method() { return this.foo + this.bar; },
};
assertEquals(3, obj.method());
```

### 5.3.7 解构

对象解构模式可以用在赋值的左侧以执行解构并从单个对象中解包多个值。

解构对象也可以用作函数参数，但应尽可能保持简单：单层不带引号的简写属性。参数解构中不得使用更深层次的嵌套和计算属性。在解构参数的左侧指定任何默认值（`{str = 'some default'} = {}`，而不是 `{str} = {str: 'some default'}`），如果解构对象本身是可选的，它必须默认为 `{}`。解构参数的 JSDoc 可以给出任何名称（名称未使用但编译器需要）。

示例：

```javascript
/**
 * @param {string} ordinary
 * @param {{num: (number|undefined), str: (string|undefined)}=} param1
 *     num: 做某事的次数。
 *     str: 要处理的字符串。
 */
function destructured(ordinary, {num, str = 'some default'} = {}) {}
```

不允许：

```javascript
/** @param {{x: {num: (number|undefined), str: (string|undefined)}}} param1 */
function nestedTooDeeply({x: {num, str}}) {};
/** @param {{num: (number|undefined), str: (string|undefined)}=} param1 */
function nonShorthandProperty({num: a, str: b} = {}) {};
/** @param {{a: number, b: number}} param1 */
function computedKey({a, b, [a + b]: c}) {};
/** @param {{a: number, b: string}=} param1 */
function nontrivialDefault({a, b} = {a: 2, b: 4}) {};
```

解构也可以用于 `goog.require` 语句，在这种情况下不得换行：整个语句占一行，无论它有多长（请参阅 [`goog.require` 和 `goog.requireType` 语句](#36-googrequire-和-googrequiretype-语句)）。

### 5.3.8 枚举

通过将 `@enum` 注解添加到对象字面量来定义枚举。枚举必须是模块本地的或直接分配在 `exports` 上，而不是嵌套在类型或对象下。

枚举定义后不得添加额外的属性。枚举必须是常量。所有枚举值必须是字符串字面量或数字。

```javascript
/**
 * 支持的温度刻度。
 * @enum {string}
 */
const TemperatureScale = {
  CELSIUS: 'celsius',
  FAHRENHEIT: 'fahrenheit',
};

/**
 * 有两个值的枚举。
 * @enum {number}
 */
const Value = {
  /** 使用的值应该是第一个。 */
  FIRST_VALUE: 1,
  /** 两个值中的第二个。 */
  SECOND_VALUE: 2,
};
```

对于字符串枚举，所有值必须静态初始化，不能使用算术运算符、模板字面量替换、函数调用甚至变量引用进行计算。

```javascript
// 错误
const ABSOLUTE_ZERO = '-273°F';

/**
 * 字符串枚举中不支持计算值。
 * @enum {string}
 */
const TemperatureInFahrenheit = {
  MIN_POSSIBLE: ABSOLUTE_ZERO,
  ZERO_FAHRENHEIT: 0 + '°F',
  ONE_FAHRENHEIT: `${Values.FIRST_VALUE}°F`,
  TWO_FAHRENHEIT: Values.SECOND_VALUE + '°F',
  SOME_FAHRENHEIT: getTemperatureInFahrenheit() + '°F',
};
```

注意：虽然 TypeScript 支持更多枚举值模式（例如 `A: 'a'+'b'` 等），但只允许字符串字面量和数字作为枚举值的限制是为了帮助迁移到 TypeScript。对于复杂值，考虑使用不带 `@enum` 的 const 对象。

## 5.4 类

### 5.4.1 构造函数

构造函数是可选的。子类构造函数必须在设置任何字段或以其他方式访问 `this` 之前调用 `super()`。接口应在构造函数中声明非方法属性。

### 5.4.2 字段

在构造函数中定义具体对象的所有字段（即除方法外的所有属性）。用 `@const` 注解永远不会重新赋值的字段（这些不需要深度不可变）。用正确的可见性注解（`@private`、`@protected`、`@package`）注解非公共字段。`@private` 字段的名称可以选择以下划线结尾。字段不得在构造函数中的嵌套范围内定义，也不得在具体类的 `prototype` 上定义。

示例：

```javascript
class Foo {
  constructor() {
    /** @private @const {!Bar} */
    this.bar_ = computeBar();

    /** @protected @const {!Baz} */
    this.baz = computeBaz();
  }
}
```

**提示**：构造函数完成后，永远不应向实例添加或删除属性，因为这会严重妨碍 VM 的优化能力。如果需要，稍后初始化的字段应在构造函数中显式设置为 `undefined` 以防止后续的形状更改。向对象添加 `@struct` 将检查是否添加/访问了未声明的属性。类默认添加此属性。

### 5.4.3 计算属性

计算属性只能在属性是符号时在类中使用。字典风格的属性（即带引号或计算的非符号键，如[不要混合带引号和不带引号的键](#533-不要混合带引号和不带引号的键)中所定义）是不允许的。对于任何逻辑上可迭代的类，应定义 `[Symbol.iterator]` 方法。除此之外，应谨慎使用 `Symbol`。

**提示**：小心使用任何其他内置符号（例如 `Symbol.isConcatSpreadable`），因为编译器不会为它们提供 polyfill，因此在旧浏览器中将无法工作。

### 5.4.4 静态方法

在不影响可读性的情况下，优先使用模块本地函数而不是私有静态方法。

代码不应依赖静态方法的动态分发，因为它会干扰 Closure Compiler 优化。静态方法应只在基类本身上调用。静态方法不应在可能包含构造函数或子类构造函数的动态实例的变量上调用（如果这样做，必须用 `@nocollapse` 定义），并且不得在未定义该方法本身的子类上直接调用。不要在静态方法中访问 `this`。

不允许：

```javascript
// 以下示例的上下文；此代码本身是允许的。
class Base {
  /** @nocollapse */ static foo() {}
}
class Sub extends Base {}

// 不推荐：不要动态调用静态方法
function callFoo(cls) { cls.foo(); }

// 不允许：不要在未定义它的子类上调用静态方法
Sub.foo();

// 不允许：不要在静态方法中访问 this。
class Clazz {
  static foo() {
    return this.staticField;
  }
}
Class.staticField = 1;
```

### 5.4.5 旧式类声明

虽然 ES6 类是首选，但在某些情况下 ES6 类可能不可行。例如：

1. 如果存在或将会存在子类，包括创建子类的框架，这些子类不能立即更改为使用 ES6 类语法。如果这样的类使用 ES6 语法，所有不使用 ES6 类语法的下游子类都需要被修改。
2. 在调用超类构造函数之前需要已知 `this` 值的框架，因为具有 ES6 超类的构造函数在调用 `super` 返回之前无法访问实例 `this` 值。

在所有其他方面，风格指南仍然适用于此代码：`let`、`const`、默认参数、rest 和箭头函数在适当时都应使用。

`goog.defineClass` 允许类似 ES6 类语法的类定义：

```javascript
let C = goog.defineClass(S, {
  /**
   * @param {string} value
   */
  constructor(value) {
    S.call(this, 2);
    /** @const */
    this.prop = value;
  },

  /**
   * @param {string} param
   * @return {number}
   */
  method(param) {
    return 0;
  },
});
```

或者，虽然 `goog.defineClass` 应该是所有新代码的首选，但也允许更传统的语法。

```javascript
/**
  * @constructor @extends {S}
  * @param {string} value
  */
function C(value) {
  S.call(this, 2);
  /** @const */
  this.prop = value;
}
goog.inherits(C, S);

/**
 * @param {string} param
 * @return {number}
 */
C.prototype.method = function(param) {
  return 0;
};
```

实例属性应在调用超类构造函数之后在构造函数中定义（如果有超类）。方法应在构造函数的 prototype 上定义。

正确定义构造函数原型层次结构比最初看起来要难！因此，最好使用来自 [Closure Library](http://code.google.com/closure/library/) 的 `goog.inherits`。

### 5.4.6 不要直接操作 `prototype`

`class` 关键字允许比定义 `prototype` 属性更清晰、更易读的类定义。普通实现代码没有理由操作这些对象，尽管它们仍然用于定义[旧式类声明](#545-旧式类声明)中定义的类。明确禁止 mixin 和修改内置对象的 prototype。

**例外**：框架代码（如 Polymer 或 Angular）可能需要使用 `prototype`，不应为了避免这样做而诉诸更糟糕的变通方法。

### 5.4.7 Getter 和 Setter

不要使用 [JavaScript getter 和 setter 属性](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get)。它们可能令人惊讶且难以推理，并且在编译器中的支持有限。提供普通方法代替。

**例外**：在某些情况下，定义 getter 或 setter 是不可避免的（例如 Angular 和 Polymer 等数据绑定框架，或与无法调整的外部 API 的兼容性）。仅在这些情况下，getter 和 setter 可以*谨慎*使用，前提是它们使用 `get` 和 `set` 简写方法关键字或 `Object.defineProperties`（不是 `Object.defineProperty`，它会干扰属性重命名）定义。Getter **不得**更改可观察状态。

不允许：

```javascript
class Foo {
  get next() { return this.nextId++; }
}
```

### 5.4.8 重写 toString

`toString` 方法可以被重写，但必须始终成功且永远不能有可见的副作用。

**提示**：特别注意不要从 toString 调用其他方法，因为异常条件可能导致无限循环。

### 5.4.9 接口

接口可以用 `@interface` 或 `@record` 声明。用 `@record` 声明的接口可以由类或对象字面量显式（即通过 `@implements`）或隐式实现。

接口上的所有方法必须是非静态的，方法体必须是空块。字段必须在类构造函数中声明为未初始化的成员。

示例：

```javascript
/**
 * 可以进行 frobnicate 的东西。
 * @record
 */
class Frobnicator {
  constructor() {
    /** @type {number} 放弃前的尝试次数。 */
    this.attempts;
  }

  /**
   * 根据给定策略执行 frobnication。
   * @param {!FrobnicationStrategy} strategy
   */
  frobnicate(strategy) {}
}
```

### 5.4.10 抽象类

在适当时使用抽象类。抽象类和方法必须用 `@abstract` 注解。不要使用 `goog.abstractMethod`。请参阅[抽象类和方法](https://github.com/google/closure-compiler/wiki/@abstract-classes-and-methods)。

### 5.4.11 不要创建静态容器类

不要为了命名空间而使用仅包含静态方法或属性的容器类。

```javascript
// 错误：Container 是一个导出的类，只有静态方法和字段。
class Container {
  /** @return {number} */
  static bar() {
    return 1;
  }
}

/** @const {number} */
Container.FOO = 1;

exports = {Container};
```

相反，导出单独的常量和函数：

```javascript
/** @return {number} */
exports.bar = () => {
  return 1;
}

/** @const {number} */
exports.FOO = 1;
```

### 5.4.12 不要定义嵌套命名空间

不要在另一个模块本地名称上定义嵌套类型（例如类、typedef、枚举、接口）。

```javascript
// 错误示例
goog.module('my.namespace');

class Foo {...}

Foo.Bar = class {...};

/** @enum {number} */
Foo.Baz = {...};

/** @typedef {{value: number}} */
Foo.Qux;

/** @interface */
Foo.Quuz = class {...}

exports.Foo = Foo;
```

这些值应该是顶层导出。为这些值选择清晰的名称（例如 FooConverter 用于可能嵌套在 Foo 上的 Converter）。但是，当模块名与类名的一部分冗余时，考虑省略冗余：`foo.Foo` 和 `foo.Converter` 而不是 `foo.Foo` 和 `foo.FooConverter`。导入者可以在需要时添加前缀以提高清晰度（例如 `import {Converter as FooConverter} from './foo';`），但在将整个模块作为命名空间导入时无法轻松删除冗余。

```javascript
// 正确示例
goog.module('my.namespace');

class Foo {...}

class FooBar {...}

/** @enum {string} */
let FooBaz = {...};

/** @typedef {{value: number}} */
let FooQux;

/** @interface */
class FooQuuz {...};

export = {
  Foo,
  FooBar,
  FooBaz,
  FooQux,
  FooQuuz,
};
```

## 5.5 函数

### 5.5.1 顶层函数

顶层函数可以直接定义在 `exports` 对象上，或者先在本地声明然后可选择导出。有关导出的更多信息，请参阅 [`goog.module` 导出](#333-googmodule-导出)。

示例：

```javascript
/** @param {string} str */
exports.processString = (str) => {
  // 处理字符串。
};
```

```javascript
/** @param {string} str */
const processString = (str) => {
  // 处理字符串。
};

exports = {processString};
```

### 5.5.2 嵌套函数和闭包

函数可以包含嵌套的函数定义。如果给函数命名有用，应将其分配给本地 `const`。

### 5.5.3 箭头函数

箭头函数提供简洁的函数语法，并简化嵌套函数的 `this` 作用域。对于嵌套函数，优先使用箭头函数而不是 `function` 关键字（但请参阅[方法简写](#535-方法简写)）。

优先使用箭头函数而不是其他 `this` 作用域方法，如 `f.bind(this)`、`goog.bind(f, this)` 和 `const self = this`。箭头函数对于调用回调特别有用，因为它们允许显式指定传递给回调的参数，而绑定会盲目传递所有参数。

箭头的左侧包含零个或多个参数。如果只有一个非解构参数，参数周围的括号是可选的。使用括号时，可以指定内联参数类型（请参阅[方法和函数注释](#78-方法和函数注释)）。

**提示**：即使对于单参数箭头函数也始终使用括号，可以避免添加参数但忘记添加括号可能导致可解析但不再按预期工作的代码的情况。

箭头的右侧包含函数体。默认情况下，主体是块语句（零个或多个用大括号包围的语句）。如果程序逻辑需要返回值，或者 `void` 运算符在单个函数或方法调用之前（使用 `void` 确保返回 `undefined`，防止泄漏值，并传达意图），主体也可以是隐式返回的单个表达式。如果单表达式形式能提高可读性（例如对于简短或简单的表达式），则首选该形式。

示例：

```javascript
/**
 * 箭头函数可以像普通函数一样被文档化。
 * @param {number} numParam 要添加的数字。
 * @param {string} strParam 另一个要添加的数字，恰好是字符串。
 * @return {number} 两个参数的和。
 */
const moduleLocalFunc = (numParam, strParam) => numParam + Number(strParam);

// 使用带有 `void` 的单表达式语法，因为程序逻辑不需要返回值。
getValue((result) => void alert(`Got ${result}`));

class CallbackExample {
  constructor() {
    /** @private {number} */
    this.cachedValue_ = 0;

    // 对于内联回调，可以为参数使用内联类型。
    // 使用块语句，因为单表达式的值不应被返回，
    // 且表达式不是单个函数调用。
    getNullableValue((/** ?number */ result) => {
      this.cachedValue_ = result == null ? 0 : result;
    });
  }
}
```

不允许：

```javascript
/**
 * 一个没有参数且没有返回值的函数。
 * 这种单表达式体的使用是非法的，因为程序逻辑不需要返回值，
 * 且我们缺少 `void` 运算符。
 */
const moduleLocalFunc = () => anotherFunction();
```

### 5.5.4 生成器

生成器支持许多有用的抽象，可以根据需要使用。

定义生成器函数时，将 `*` 附着到 `function` 关键字（如果存在），并用空格与函数名分隔。使用委托 yield 时，将 `*` 附着到 `yield` 关键字。

示例：

```javascript
/** @return {!Iterator<number>} */
function* gen1() {
  yield 42;
}

/** @return {!Iterator<number>} */
const gen2 = function*() {
  yield* gen1();
}

class SomeClass {
  /** @return {!Iterator<number>} */
  * gen() {
    yield 42;
  }
}
```

### 5.5.5 参数和返回类型

函数参数和返回类型通常应使用 JSDoc 注解记录。有关更多信息，请参阅[方法和函数注释](#78-方法和函数注释)。

#### 5.5.5.1 默认参数

可选参数在参数列表中使用等号运算符。可选参数必须在等号运算符两侧包含空格，命名与必需参数完全相同（即不以 `opt_` 为前缀），在其 JSDoc 类型中使用 `=` 后缀，在必需参数之后，并且不使用产生可观察副作用的初始化器。具体函数的所有可选参数必须有默认值，即使该值是 `undefined`。与具体函数相反，抽象和接口方法必须省略默认参数值。

示例：

```javascript
/**
 * @param {string} required 此参数始终需要。
 * @param {string=} optional 此参数可以省略。
 * @param {!Node=} node 另一个可选参数。
 */
function maybeDoSomething(required, optional = '', node = undefined) {}

/** @interface */
class MyInterface {
  /**
   * 接口和抽象方法必须省略默认参数值。
   * @param {string=} optional
   */
  someMethod(optional) {}
}
```

谨慎使用默认参数。当有多个没有自然顺序的可选参数时，优先使用解构（如[解构](#537-解构)）来创建可读的 API。

注意：与 Python 的默认参数不同，使用返回新的可变对象（如 `{}` 或 `[]`）的初始化器是可以的，因为初始化器在每次使用默认值时都会求值，因此不会在调用之间共享单个对象。

**提示**：虽然任意表达式（包括函数调用）可以用作初始化器，但应尽可能保持简单。避免暴露共享可变状态的初始化器，因为这很容易在函数调用之间引入意外的耦合。

#### 5.5.5.2 Rest 参数

使用 *rest* 参数而不是访问 `arguments`。Rest 参数在其 JSDoc 中以 `...` 前缀类型化。rest 参数必须是列表中的最后一个参数。`...` 和参数名之间没有空格。不要将 rest 参数命名为 `var_args`。永远不要将局部变量或参数命名为 `arguments`，这会令人困惑地遮蔽内置名称。

示例：

```javascript
/**
 * @param {!Array<string>} array 这是一个普通参数。
 * @param {...number} numbers 其余参数都是数字。
 */
function variadic(array, ...numbers) {}
```

### 5.5.6 泛型

在必要时使用 `@template TYPE` 在函数或方法定义上方的 JSDoc 中声明泛型函数和方法。

### 5.5.7 展开运算符

函数调用可以使用展开运算符（`...`）。当数组或可迭代对象被解包为可变函数的多个参数时，优先使用展开运算符而不是 `Function.prototype.apply`。`...` 后面没有空格。

示例：

```javascript
function myFunction(...elements) {}
myFunction(...array, ...iterable, ...generator());
```

## 5.6 字符串字面量

### 5.6.1 使用单引号

普通字符串字面量用单引号（`'`）分隔，而不是双引号（`"`）。

**提示**：如果字符串包含单引号字符，考虑使用模板字符串来避免转义引号。

普通字符串字面量不能跨多行。

### 5.6.2 模板字面量

使用模板字面量（用 `` ` `` 分隔）而不是复杂的字符串连接，特别是涉及多个字符串字面量时。模板字面量可以跨多行。

如果模板字面量跨多行，它不需要遵循包含块的缩进，但如果添加的空白无关紧要，则可以遵循。

示例：

```javascript
function arithmetic(a, b) {
  return `以下是算术运算表：
${a} + ${b} = ${a + b}
${a} - ${b} = ${a - b}
${a} * ${b} = ${a * b}
${a} / ${b} = ${a / b}`;
}
```

### 5.6.3 不使用行继续

不要在普通或模板字符串字面量中使用*行继续*（即在字符串字面量中用反斜杠结束一行）。即使 ES5 允许这样做，如果斜杠后面有任何尾随空白，可能会导致棘手的错误，且对读者来说不太明显。

不允许：

```javascript
const longString = 'This is a very long string that far exceeds the 80 \
    column limit. It unfortunately contains long stretches of spaces due \
    to how the continued lines are indented.';
```

相反，写：

```javascript
const longString = 'This is a very long string that far exceeds the 80 ' +
    'column limit. It does not contain long stretches of spaces since ' +
    'the concatenated strings are cleaner.';
```

## 5.7 数字字面量

数字可以用十进制、十六进制、八进制或二进制指定。对于十六进制、八进制和二进制，分别使用 `0x`、`0o` 和 `0b` 前缀，字母小写。永远不要包含前导零，除非它后面紧跟 `x`、`o` 或 `b`。

## 5.8 控制结构

### 5.8.1 For 循环

使用 ES6，语言现在有三种不同类型的 `for` 循环。都可以使用，但应尽可能优先使用 `for-of` 循环。

`for-in` 循环只能用于字典风格的对象（请参阅[不要混合带引号和不带引号的键](#533-不要混合带引号和不带引号的键)），不应用于迭代数组。应在 `for-in` 循环中使用 `Object.prototype.hasOwnProperty` 来排除不需要的原型属性。尽可能优先使用 `for-of` 和 `Object.keys` 而不是 `for-in`。

### 5.8.2 异常

异常是语言的重要组成部分，应在发生异常情况时使用。始终抛出 `Error` 或 `Error` 的子类：永远不要抛出字符串字面量或其他对象。构造 `Error` 时始终使用 `new`。

此处理延伸到 `Promise` 拒绝值，因为 `Promise.reject(obj)` 等同于异步函数中的 `throw obj;`。

自定义异常提供了一种从函数传达额外错误信息的好方法。在原生 `Error` 类型不足的地方应定义和使用它们。

优先抛出异常而不是临时的错误处理方法（如传递错误容器引用类型，或返回带有错误属性的对象）。

#### 5.8.2.1 空 catch 块

对捕获的异常不采取任何行动很少是正确的。当确实适合在 catch 块中不采取任何行动时，应在注释中解释原因。

```javascript
try {
  return handleNumericResponse(response);
} catch (ok) {
  // 不是数字；没关系，继续
}
return handleTextResponse(response);
```

不允许：

```javascript
try {
  shouldFail();
  fail('expected an error');
} catch (expected) {
}
```

**提示**：与某些其他语言不同，上述模式根本不起作用，因为这会捕获 `fail` 抛出的错误。使用 `assertThrows()` 代替。

### 5.8.3 Switch 语句

术语说明：switch 块的大括号内是一个或多个语句组。每个语句组由一个或多个 switch 标签（`case FOO:` 或 `default:`）后跟一个或多个语句组成。

#### 5.8.3.1 Fall-through：需要注释

在 switch 块中，每个语句组要么突然终止（使用 `break`、`return` 或抛出的异常），要么用注释标记以指示执行将或可能继续到下一个语句组。任何传达 fall-through 概念的注释都是足够的（通常是 `// fall through`）。这个特殊注释在 switch 块的最后一个语句组中不需要。

示例：

```javascript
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

#### 5.8.3.2 存在 `default` 情况

每个 switch 语句都包含一个 `default` 语句组，即使它不包含任何代码。`default` 语句组必须是最后一个。

## 5.9 this

只在类构造函数和方法中、在类构造函数和方法中定义的箭头函数中，或在立即外层函数的 JSDoc 中声明了显式 `@this` 的函数中使用 `this`。

永远不要使用 `this` 来引用全局对象、`eval` 的上下文、事件的目标，或不必要地 `call()` 或 `apply()` 的函数。

## 5.10 相等性检查

使用恒等运算符（`===`/`!==`），除非下面记录的情况。

### 5.10.1 需要强制转换的例外

同时捕获 `null` 和 `undefined` 值：

```javascript
if (someObjectOrPrimitive == null) {
  // 检查 null 会同时捕获对象和原始类型的 null 和 undefined，
  // 但不会捕获其他假值如 0 或空字符串。
}
```

## 5.11 禁止的特性

### 5.11.1 with

不要使用 `with` 关键字。它使您的代码更难理解，自 ES5 以来已在严格模式下被禁止。

### 5.11.2 动态代码评估

不要使用 `eval` 或 `Function(...string)` 构造函数（代码加载器除外）。这些特性具有潜在危险，在 CSP 环境中根本不起作用。

### 5.11.3 自动分号插入

始终用分号终止语句（函数和类声明除外，如上所述）。

### 5.11.4 非标准特性

不要使用非标准特性。这包括已删除的旧特性（例如 `WeakMap.clear`）、尚未标准化的新特性（例如当前的 TC39 工作草案、任何阶段的提案或提议但尚未完成的 Web 标准），或仅在某些浏览器中实现的专有特性。只使用当前 ECMA-262 或 WHATWG 标准中定义的特性。（请注意，针对特定 API 编写的项目，如 Chrome 扩展或 Node.js，显然可以使用这些 API）。禁止非标准语言"扩展"（如某些外部转译器提供的）。

### 5.11.5 原始类型的包装对象

永远不要对原始对象包装器（`Boolean`、`Number`、`String`、`Symbol`）使用 `new`，也不要在类型注解中包含它们。

不允许：

```javascript
const /** Boolean */ x = new Boolean(false);
if (x) alert(typeof x);  // 弹出 'object' - 什么？
```

包装器可以作为函数调用用于强制转换（优于使用 `+` 或连接空字符串）或创建符号。

示例：

```javascript
const /** boolean */ x = Boolean(0);
if (!x) alert(typeof x);  // 弹出 'boolean'，符合预期
```

### 5.11.6 修改内置对象

永远不要修改内置类型，无论是向其构造函数还是向其 prototype 添加方法。避免依赖这样做的库。请注意，JSCompiler 的运行时库将在可能的地方提供符合标准的 polyfill；其他任何东西都不得修改内置对象。

除非绝对必要（例如第三方 API 要求），否则不要向全局对象添加符号。

### 5.11.7 调用构造函数时省略 `()`

永远不要在 `new` 语句中不使用括号 `()` 来调用构造函数。

不允许：

```javascript
new Foo;
```

使用：

```javascript
new Foo();
```

省略括号可能导致微妙的错误。这两行不等价：

```javascript
new Foo().Bar();
new Foo.Bar();
```
