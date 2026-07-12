---
title: "语言特性"
category: "TypeScript"
tags: [Google, Style Guide, TypeScript, Language Features, Variables, Arrays, Objects]
---

# 语言特性

本节概述了哪些特性可以或不可以使用，以及对其使用的任何额外约束。

本风格指南中未讨论的语言特性**可以**使用，没有使用建议。

## 局部变量声明

### 使用 const 和 let

始终使用 `const` 或 `let` 声明变量。默认使用 `const`，除非变量需要重新赋值。**禁止**使用 `var`。

```typescript
const foo = otherValue;  // 如果 "foo" 永不改变则使用。
let bar = someValue;     // 如果 "bar" 之后会被赋值则使用。
```

`const` 和 `let` 是块作用域的，就像大多数其他语言中的变量一样。JavaScript 中的 `var` 是函数作用域的，这可能导致难以理解的错误。不要使用它。

```typescript
var foo = someValue;     // 不要使用 - var 作用域复杂且会导致错误。
```

变量**禁止**在声明之前使用。

### 每个声明一个变量

每个局部变量声明只声明一个变量：**禁止**使用 `let a = 1, b = 2;` 这样的声明。

## 数组字面量

### 不要使用 Array 构造函数

**禁止**使用 `Array()` 构造函数，无论是否使用 `new`。它具有令人困惑和矛盾的用法：

```typescript
const a = new Array(2); // [undefined, undefined]
const b = new Array(2, 3); // [2, 3];
```

相反，始终使用括号表示法初始化数组，或使用 `from` 初始化具有特定大小的 `Array`：

```typescript
const a = [2];
const b = [2, 3];

// 等同于 Array(2)：
const c = [];
c.length = 2;

// [0, 0, 0, 0, 0]
Array.from<number>({length: 5}).fill(0);
```

### 不要在数组上定义属性

**禁止**在数组上定义或使用非数字属性（`length` 除外）。改用 `Map`（或 `Object`）。

### 使用展开语法

使用展开语法 `[...foo];` 是浅拷贝或连接可迭代对象的便捷简写。

```typescript
const foo = [
  1,
];

const foo2 = [
  ...foo,
  6,
  7,
];

const foo3 = [
  5,
  ...foo,
];

foo2[1] === 6;
foo3[1] === 1;
```

使用展开语法时，被展开的值**必须**匹配正在创建的内容。创建数组时，只展开可迭代对象。**禁止**展开原始值（包括 `null` 和 `undefined`）。

```typescript
const foo = [7];
const bar = [5, ...(shouldUseFoo && foo)]; // 可能是 undefined

// 创建 {0: 'a', 1: 'b', 2: 'c'} 但没有 length
const fooStrings = ['a', 'b', 'c'];
const ids = {...fooStrings};
```

```typescript
const foo = shouldUseFoo ? [7] : [];
const bar = [5, ...foo];
const fooStrings = ['a', 'b', 'c'];
const ids = [...fooStrings, 'd', 'e'];
```

### 数组解构

数组字面量**可以**用在赋值的左侧进行解构（例如从单个数组或可迭代对象中解包多个值）。**可以**包含一个最终的"rest"元素（`...` 和变量名之间没有空格）。如果元素未使用，则应省略。

```typescript
const [a, b, c, ...rest] = generateResults();
let [, b,, d] = someArray;
```

解构也可用于函数参数。如果解构的数组参数是可选的，始终指定 `[]` 作为默认值，并在左侧提供默认值：

```typescript
function destructured([a = 4, b = 2] = []) { … }
```

禁止：

```typescript
function badDestructuring([a, b] = [4, 2]) { … }
```

提示：对于将多个值打包到函数参数或返回值中，尽可能优先使用对象解构而不是数组解构，因为它允许命名各个元素并为每个元素指定不同的类型。

## 对象字面量

### 不要使用 Object 构造函数

**禁止**使用 `Object` 构造函数。改用对象字面量（`{}` 或 `{a: 0, b: 1, c: 2}`）。

### 迭代对象

使用 `for (... in ...)` 迭代对象容易出错。它将包含来自原型链的可枚举属性。

**禁止**使用未过滤的 `for (... in ...)` 语句：

```typescript
for (const x in someObj) {
  // x 可能来自某个父级原型！
}
```

使用 `if` 语句显式过滤值，或使用 `for (... of Object.keys(...))`。

```typescript
for (const x in someObj) {
  if (!someObj.hasOwnProperty(x)) continue;
  // 现在 x 确实是在 someObj 上定义的
}
for (const x of Object.keys(someObj)) { // 注意：是 for _of_！
  // 现在 x 确实是在 someObj 上定义的
}
for (const [key, value] of Object.entries(someObj)) { // 注意：是 for _of_！
  // 现在 key 确实是在 someObj 上定义的
}
```

### 使用展开语法

使用展开语法 `{...bar}` 是创建对象浅拷贝的便捷简写。在对象初始化中使用展开语法时，后面的值会替换相同键的较早值。

```typescript
const foo = {
  num: 1,
};

const foo2 = {
  ...foo,
  num: 5,
};

const foo3 = {
  num: 5,
  ...foo,
}

foo2.num === 5;
foo3.num === 1;
```

使用展开语法时，被展开的值**必须**匹配正在创建的内容。也就是说，创建对象时，只展开对象；**禁止**展开数组和原始值（包括 `null` 和 `undefined`）。避免展开具有 Object 原型以外原型的对象（例如类定义、类实例、函数），因为行为不直观（只展开可枚举的非原型属性）。

```typescript
const foo = {num: 7};
const bar = {num: 5, ...(shouldUseFoo && foo)}; // 可能是 undefined

// 创建 {0: 'a', 1: 'b', 2: 'c'} 但没有 length
const fooStrings = ['a', 'b', 'c'];
const ids = {...fooStrings};
```

```typescript
const foo = shouldUseFoo ? {num: 7} : {};
const bar = {num: 5, ...foo};
```

### 计算属性名

允许使用计算属性名（例如 `{['key' + foo()]: 42}`），并被视为字典风格（带引号）键（即，**禁止**与不带引号的键混合使用），除非计算属性是 [symbol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol)（例如 `[Symbol.iterator]`）。

### 对象解构

对象解构模式**可以**用在赋值的左侧进行解构，从单个对象中解包多个值。

解构对象也可用作函数参数，但应尽可能简单：单层不带引号的速记属性。参数解构中**禁止**使用更深层次的嵌套和计算属性。在解构参数的左侧指定任何默认值（`{str = 'some default'} = {}`，而不是 `{str} = {str: 'some default'}`），如果解构对象本身是可选的，它**必须**默认为 `{}`。

示例：

```typescript
interface Options {
  /** 执行某事的次数。 */
  num?: number;

  /** 要处理的字符串。 */
  str?: string;
}

function destructured({num, str = 'default'}: Options = {}) {}
```

禁止：

```typescript
function nestedTooDeeply({x: {num, str}}: {x: Options}) {}
function nontrivialDefault({num, str}: Options = {num: 42, str: 'default'}) {}
```

---

**相关章节**

- [[03-source-file-structure|源文件结构]]
- [[05-naming|命名]]
