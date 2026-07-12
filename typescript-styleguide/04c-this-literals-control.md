---
title: "语言特性：this、字面量与控制结构"
category: "TypeScript"
tags: [Google, Style Guide, TypeScript, this, Literals, Control Structures, Exceptions]
---

# this

仅在类构造函数和方法、声明了显式 `this` 类型的函数（例如 `function func(this: ThisType, ...)`）或在可使用 `this` 的作用域中定义的箭头函数中使用 `this`。

**禁止**使用 `this` 引用全局对象、`eval` 的上下文、事件的目标，或不必要地 `call()` 或 `apply()` 的函数。

```typescript
this.alert('Hello');
```

## 接口

（本节内容已在类型系统章节中详细讨论，请参阅 [[06-type-system|类型系统]]）

## 原始字面量

### 字符串字面量

#### 使用单引号

普通字符串字面量用单引号（`'`）分隔，而不是双引号（`"`）。

提示：如果字符串包含单引号字符，请考虑使用模板字符串以避免转义引号。

#### 不要使用行延续

**禁止**在普通或模板字符串字面量中使用*行延续*（即在字符串字面量中用反斜杠结束一行）。即使 ES5 允许这样做，但如果斜杠后面有任何尾随空格，它可能导致棘手的错误，并且对读者来说不太明显。

禁止：

```typescript
const LONG_STRING = 'This is a very very very very very very very long string. \
    It inadvertently contains long stretches of spaces due to how the \
    continued lines are indented.';
```

相反，写成：

```typescript
const LONG_STRING = 'This is a very very very very very very long string. ' +
    'It does not contain long stretches of spaces because it uses ' +
    'concatenated strings.';
const SINGLE_STRING =
    'http://it.is.also/acceptable_to_use_a_single_long_string_when_breaking_would_hinder_search_discoverability';
```

#### 模板字面量

使用模板字面量（用 `` ` `` 分隔）而不是复杂的字符串连接，特别是涉及多个字符串字面量时。模板字面量可以跨越多行。

如果模板字面量跨越多行，它不需要遵循包含块的缩进，但如果添加的空白无关紧要，它**可以**这样做。

示例：

```typescript
function arithmetic(a: number, b: number) {
  return `Here is a table of arithmetic operations:
${a} + ${b} = ${a + b}
${a} - ${b} = ${a - b}
${a} * ${b} = ${a * b}
${a} / ${b} = ${a / b}`;
}
```

### 数字字面量

数字可以用十进制、十六进制、八进制或二进制指定。对于十六进制、八进制和二进制，分别使用 `0x`、`0o` 和 `0b` 前缀，字母小写。**禁止**包含前导零，除非它后面紧跟 `x`、`o` 或 `b`。

### 类型强制转换

TypeScript 代码**可以**使用 `String()` 和 `Boolean()`（注意：没有 `new`！）函数、字符串模板字面量或 `!!` 来强制转换类型。

```typescript
const bool = Boolean(false);
const str = String(aNumber);
const bool2 = !!str;
const str2 = `result: ${bool2}`;
```

枚举类型（包括枚举类型和其他类型的联合）的值**禁止**使用 `Boolean()` 或 `!!` 转换为布尔值，**必须**改用比较运算符进行显式比较。

```typescript
enum SupportLevel {
  NONE,
  BASIC,
  ADVANCED,
}

const level: SupportLevel = ...;
let enabled = Boolean(level);

const maybeLevel: SupportLevel|undefined = ...;
enabled = !!maybeLevel;
```

```typescript
enum SupportLevel {
  NONE,
  BASIC,
  ADVANCED,
}

const level: SupportLevel = ...;
let enabled = level !== SupportLevel.NONE;

const maybeLevel: SupportLevel|undefined = ...;
enabled = level !== undefined && level !== SupportLevel.NONE;
```

#### 为什么？

对于大多数目的，枚举名称在运行时映射到什么数字或字符串值并不重要，因为枚举类型的值在源代码中是按名称引用的。因此，工程师习惯于不考虑这一点，所以当它*确实*重要时，情况会令人惊讶。枚举到布尔值的转换就是这样一种情况；特别是，默认情况下，第一个声明的枚举值是 falsy（因为它是 0），而其他值是 truthy，这可能是意外的。使用枚举值的代码读者甚至可能不知道它是否是第一个声明的值。

**不鼓励**使用字符串连接转换为字符串，因为我们会检查加号运算符的操作数是否匹配类型。

代码**必须**使用 `Number()` 解析数值，并且**必须**显式检查其返回值是否为 `NaN`，除非从上下文中不可能解析失败。

注意：`Number('')`、`Number(' ')` 和 `Number('\t')` 会返回 `0` 而不是 `NaN`。`Number('Infinity')` 和 `Number('-Infinity')` 会分别返回 `Infinity` 和 `-Infinity`。此外，指数表示法如 `Number('1e+309')` 和 `Number('-1e+309')` 可能会溢出到 `Infinity`。这些情况可能需要特殊处理。

```typescript
const aNumber = Number('123');
if (!isFinite(aNumber)) throw new Error(...);
```

代码**禁止**使用一元加号（`+`）将字符串强制转换为数字。解析数字可能失败，有令人惊讶的角落情况，并且可能是代码异味（在错误的层解析）。鉴于此，一元加号在代码审查中太容易被遗漏。

```typescript
const x = +y;
```

代码也**禁止**使用 `parseInt` 或 `parseFloat` 解析数字，除非是解析非十进制字符串（见下文）。这两个函数都忽略字符串中的尾随字符，这可能掩盖错误条件（例如将 `12 dwarves` 解析为 `12`）。

```typescript
const n = parseInt(someString, 10);  // 容易出错，
const f = parseFloat(someString);    // 无论是否传递 radix。
```

需要使用基数解析的代码**必须**在调用 `parseInt` 之前检查其输入仅包含该基数的适当数字；

```typescript
if (!/^[a-fA-F0-9]+$/.test(someString)) throw new Error(...);
// 需要解析十六进制。
// tslint:disable-next-line:ban
const n = parseInt(someString, 16);  // 仅允许用于 radix != 10
```

使用 `Number()` 后跟 `Math.floor` 或 `Math.trunc`（如果可用）解析整数：

```typescript
let f = Number(someString);
if (isNaN(f)) handleError();
f = Math.floor(f);
```

#### 隐式强制转换

**禁止**在具有隐式布尔强制转换的条件子句中使用显式布尔强制转换。这些是 `if`、`for` 和 `while` 语句中的条件。

```typescript
const foo: MyInterface|null = ...;
if (!!foo) {...}
while (!!foo) {...}
```

```typescript
const foo: MyInterface|null = ...;
if (foo) {...}
while (foo) {...}
```

与[显式转换](#类型强制转换)一样，枚举类型（包括枚举类型和其他类型的联合）的值**禁止**被隐式强制转换为布尔值，**必须**改用比较运算符进行显式比较。

```typescript
enum SupportLevel {
  NONE,
  BASIC,
  ADVANCED,
}

const level: SupportLevel = ...;
if (level) {...}

const maybeLevel: SupportLevel|undefined = ...;
if (level) {...}
```

```typescript
enum SupportLevel {
  NONE,
  BASIC,
  ADVANCED,
}

const level: SupportLevel = ...;
if (level !== SupportLevel.NONE) {...}

const maybeLevel: SupportLevel|undefined = ...;
if (level !== undefined && level !== SupportLevel.NONE) {...}
```

其他类型的值**可以**被隐式强制转换为布尔值，或使用比较运算符进行显式比较：

```typescript
// 显式比较 > 0 是可以的：
if (arr.length > 0) {...}
// 依赖布尔强制转换也可以：
if (arr.length) {...}
```

---

# 控制结构

## 控制流语句和块

控制流语句（`if`、`else`、`for`、`do`、`while` 等）始终使用大括号块包含代码，即使主体只包含单个语句。非空块的第一条语句**必须**从自己的行开始。

```typescript
for (let i = 0; i < x; i++) {
  doSomethingWith(i);
}

if (x) {
  doSomethingWithALongMethodNameThatForcesANewLine(x);
}
```

```typescript
if (x)
  doSomethingWithALongMethodNameThatForcesANewLine(x);

for (let i = 0; i < x; i++) doSomethingWith(i);
```

**例外**：适合在一行内的 `if` 语句**可以**省略块。

```typescript
if (x) x.doFoo();
```

### 控制语句中的赋值

**避免**在控制语句内赋值变量。赋值在控制语句内很容易被误认为是相等性检查。

```typescript
if (x = someFunction()) {
  // 赋值容易与相等性检查混淆
  // ...
}
```

```typescript
x = someFunction();
if (x) {
  // ...
}
```

在控制语句内赋值更可取的情况下，用额外的括号括住赋值以表明这是有意的。

```typescript
while ((x = someFunction())) {
  // 双括号表示赋值是有意的
  // ...
}
```

### 迭代容器

优先使用 `for (... of someArr)` 迭代数组。`Array.prototype.forEach` 和普通的 `for` 循环也是允许的：

```typescript
for (const x of someArr) {
  // x 是 someArr 的一个值。
}

for (let i = 0; i < someArr.length; i++) {
  // 如果需要索引，显式计数，否则使用 for/of 形式。
  const x = someArr[i];
  // ...
}
for (const [i, x] of someArr.entries()) {
  // 上面的替代版本。
}
```

`for`-`in` 循环只能用于字典风格的对象（更多信息请参见[下文](#optimization-compatibility-for-property-access)）。**禁止**使用 `for (... in ...)` 迭代数组，因为它会反直觉地给出数组的索引（作为字符串！），而不是值：

```typescript
for (const x in someArray) {
  // x 是索引！
}
```

在 `for`-`in` 循环中应使用 `Object.prototype.hasOwnProperty` 来排除不需要的原型属性。尽可能优先使用 `for`-`of` 配合 `Object.keys`、`Object.values` 或 `Object.entries`，而不是 `for`-`in`。

```typescript
for (const key in obj) {
  if (!obj.hasOwnProperty(key)) continue;
  doWork(key, obj[key]);
}
for (const key of Object.keys(obj)) {
  doWork(key, obj[key]);
}
for (const value of Object.values(obj)) {
  doWorkValOnly(value);
}
for (const [key, value] of Object.entries(obj)) {
  doWork(key, value);
}
```

## 分组括号

只有在作者和审阅者同意没有合理可能性代码会被误解，且它们也不会使代码更容易阅读时，才可以省略可选的分组括号。假设每个读者都记住了整个运算符优先级表是*不*合理的。

**禁止**在 `delete`、`typeof`、`void`、`return`、`throw`、`case`、`in`、`of` 或 `yield` 后面的整个表达式周围使用不必要的括号。

## 异常处理

异常是语言的重要组成部分，应在发生异常情况时使用。

自定义异常提供了一种很好的方式来传达函数的额外错误信息。只要原生 `Error` 类型不足，就应定义和使用它们。

优先抛出异常而不是临时错误处理方法（如传递错误容器引用类型，或返回带有错误属性的对象）。

### 使用 new 实例化错误

实例化异常时始终使用 `new Error()`，而不是只调用 `Error()`。两种形式都创建新的 `Error` 实例，但使用 `new` 与其他对象的实例化方式更一致。

```typescript
throw new Error('Foo is not a valid bar.');
```

```typescript
throw Error('Foo is not a valid bar.');
```

### 只抛出错误

JavaScript（以及 TypeScript）允许抛出或拒绝 Promise 时使用任意值。但是，如果抛出或拒绝的值不是 `Error`，它不会填充堆栈跟踪信息，使调试变得困难。此处理扩展到 `Promise` 拒绝值，因为 `Promise.reject(obj)` 等同于异步函数中的 `throw obj;`。

```typescript
// 不好：不会获得堆栈跟踪。
throw 'oh noes!';
// 对于 promises
new Promise((resolve, reject) => void reject('oh noes!'));
Promise.reject();
Promise.reject('oh noes!');
```

相反，只抛出 `Error`（的子类）：

```typescript
// 只抛出 Errors
throw new Error('oh noes!');
// ... 或 Error 的子类型。
class MyError extends Error {}
throw new MyError('my oh noes!');
// 对于 promises
new Promise((resolve) => resolve()); // 没有 reject 是可以的。
new Promise((resolve, reject) => void reject(new Error('oh noes!')));
Promise.reject(new Error('oh noes!'));
```

### 捕获和重新抛出

捕获错误时，代码**应该**假设所有抛出的错误都是 `Error` 的实例。

```typescript
function assertIsError(e: unknown): asserts e is Error {
  if (!(e instanceof Error)) throw new Error("e is not an Error");
}

try {
  doSomething();
} catch (e: unknown) {
  // 所有抛出的错误必须是 Error 子类型。除非您知道它们被抛出，
  // 否则不要处理其他可能的值。
  assertIsError(e);
  displayError(e.message);
  // 或重新抛出：
  throw e;
}
```

异常处理程序**禁止**防御性地处理非 `Error` 类型，除非调用的 API 确定已知会违反上述规则抛出非 `Error`。在这种情况下，应包含注释以具体说明非 `Error` 的来源。

```typescript
try {
  badApiThrowingStrings();
} catch (e: unknown) {
  // 注意：糟糕的 API 抛出字符串而不是错误。
  if (typeof e === 'string') { ... }
}
```

#### 为什么？

避免[过度防御性编程](https://en.wikipedia.org/wiki/Defensive_programming#Offensive_programming)。对大多数代码中不存在的问题重复相同的防御会导致无用的样板代码。

### 空 catch 块

在捕获的异常中什么都不做很少是正确的。当 catch 块中确实适合不采取任何操作时，应在注释中解释原因。

```typescript
  try {
    return handleNumericResponse(response);
  } catch (e: unknown) {
    // 响应不是数字。继续作为文本处理。
  }
  return handleTextResponse(response);
```

禁止：

```typescript
  try {
    shouldFail();
    fail('expected an error');
  } catch (expected: unknown) {
  }
```

提示：与某些其他语言不同，上述模式根本不起作用，因为这会捕获 `fail` 抛出的错误。改用 `assertThrows()`。

## Switch 语句

所有 `switch` 语句**必须**包含一个 `default` 语句组，即使它不包含代码。`default` 语句组**必须**是最后一个。

```typescript
switch (x) {
  case Y:
    doSomethingElse();
    break;
  default:
    // 无操作。
}
```

在 switch 块内，每个语句组要么以 `break`、`return` 语句突然终止，要么抛出异常。非空语句组（`case ...`）**禁止**贯穿（由编译器强制执行）：

```typescript
switch (x) {
  case X:
    doSomething();
    // 贯穿 - 不允许！
  case Y:
    // ...
}
```

空语句组允许贯穿：

```typescript
switch (x) {
  case X:
  case Y:
    doSomething();
    break;
  default: // 无操作。
}
```

## 相等性检查

始终使用三等号（`===`）和不等号（`!==`）。双等号运算符会导致容易出错的类型强制转换，难以理解且对 JavaScript 虚拟机来说实现更慢。另请参阅 [JavaScript 相等性表](https://dorey.github.io/JavaScript-Equality-Table/)。

```typescript
if (foo == 'bar' || baz != bam) {
  // 由于类型强制转换，行为难以理解。
}
```

```typescript
if (foo === 'bar' || baz !== bam) {
  // 这里一切正常。
}
```

**例外**：与字面量 `null` 值的比较**可以**使用 `==` 和 `!=` 运算符来同时覆盖 `null` 和 `undefined` 值。

```typescript
if (foo == null) {
  // 当 foo 是 null 或 undefined 时会触发。
}
```

## 类型和非空性断言

类型断言（`x as SomeType`）和非空性断言（`y!`）是不安全的。两者都只是让 TypeScript 编译器静默，但不会插入任何运行时检查来匹配这些断言，因此它们可能导致程序在运行时崩溃。

因此，**不应该**在没有明显或显式理由的情况下使用类型和非空性断言。

与其使用以下方式：

```typescript
(x as Foo).foo();

y!.bar();
```

当您想断言类型或非空性时，最好的答案是显式编写执行该检查的运行时检查。

```typescript
// 假设 Foo 是一个类。
if (x instanceof Foo) {
  x.foo();
}

if (y) {
  y.bar();
}
```

有时由于代码的某些本地属性，您可以确定断言形式是安全的。在这些情况下，**应该**添加澄清以解释为什么您接受不安全的行为：

```typescript
// x 是 Foo，因为...
(x as Foo).foo();

// y 不能是 null，因为...
y!.bar();
```

如果类型或非空性断言背后的推理是显而易见的，注释**可以**不是必需的。例如，生成的 proto 代码始终是可空的，但也许在代码上下文中众所周知某些字段始终由后端提供。请自行判断。

### 类型断言语法

类型断言**必须**使用 `as` 语法（而不是尖括号语法）。这在访问成员时强制对断言使用括号。

```typescript
const x = (<Foo>z).length;
const y = <Foo>z.length;
```

```typescript
// z 必须是 Foo，因为...
const x = (z as Foo).length;
```

### 双重断言

根据 [TypeScript 手册](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)，TypeScript 只允许转换为*更具体*或*更不具体*版本的类型的类型断言。添加不满足此条件的类型断言（`x as Foo`）将给出错误："Conversion of type 'X' to type 'Y' may be a mistake because neither type sufficiently overlaps with the other."

如果您确定断言是安全的，可以执行*双重断言*。这涉及通过 `unknown` 进行转换，因为它比所有类型都不具体。

```typescript
// x 在这里是 Foo，因为...
(x as unknown as Foo).fooMethod();
```

使用 `unknown`（而不是 `any` 或 `{}`）作为中间类型。

### 类型断言和对象字面量

使用类型注释（`: Foo`）而不是类型断言（`as Foo`）来指定对象字面量的类型。这允许在接口字段随时间变化时检测重构错误。

```typescript
interface Foo {
  bar: number;
  baz?: string;  // 原为 "bam"，但后来重命名为 "baz"。
}

const foo = {
  bar: 123,
  bam: 'abc',  // 没有错误！
} as Foo;

function func() {
  return {
    bar: 123,
    bam: 'abc',  // 没有错误！
  } as Foo;
}
```

```typescript
interface Foo {
  bar: number;
  baz?: string;
}

const foo: Foo = {
  bar: 123,
  bam: 'abc',  // 抱怨 "bam" 未在 Foo 上定义。
};

function func(): Foo {
  return {
    bar: 123,
    bam: 'abc',   // 抱怨 "bam" 未在 Foo 上定义。
  };
}
```

## 保持 try 块聚焦

如果可以在不影响可读性的情况下完成，请限制 try 块内的代码量。

```typescript
try {
  const result = methodThatMayThrow();
  use(result);
} catch (error: unknown) {
  // ...
}
```

```typescript
let result;
try {
  result = methodThatMayThrow();
} catch (error: unknown) {
  // ...
}
use(result);
```

将不可抛出的行移出 try/catch 块有助于读者了解哪个方法会抛出异常。一些不抛出异常的内联调用可以留在里面，因为它们可能不值得使用临时变量的额外复杂性。

**例外**：如果 try 块在循环内，可能会有性能问题。将 try 块扩大以覆盖整个循环是可以的。

---

**相关章节**

- [[04b-classes-functions|类和函数]]
- [[06-type-system|类型系统]]
