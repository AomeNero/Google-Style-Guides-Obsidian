---
title: "类型系统"
category: "TypeScript"
tags: [Google, Style Guide, TypeScript, Type System, Types, Generics, Interface]
---

# 类型系统

## 类型推断

代码**可以**依赖 TypeScript 编译器为所有类型表达式（变量、字段、返回类型等）实现的类型推断。

```typescript
const x = 15;  // 类型推断。
```

对于简单推断的类型，省略类型注释：初始化为 `string`、`number`、`boolean`、`RegExp` 字面量或 `new` 表达式的变量或参数。

```typescript
const x: boolean = true;  // 不好：这里的 'boolean' 不有助于可读性
```

```typescript
// 不好：'Set' 从初始化中简单推断
const x: Set<string> = new Set();
```

可能需要显式指定类型以防止泛型类型参数被推断为 `unknown`。例如，初始化没有值的泛型类型（例如空数组、对象、`Map` 或 `Set`）。

```typescript
const x = new Set<string>();
```

对于更复杂的表达式，类型注释可以帮助程序的可读性：

```typescript
// 没有注释很难推断 'value' 的类型。
const value = await rpc.getSomeValue().transform();
```

```typescript
// 可以一目了然地看出 'value' 的类型。
const value: string[] = await rpc.getSomeValue().transform();
```

是否需要注释由代码审阅者决定。

### 返回类型

是否为函数和方法包含返回类型注释取决于代码作者。审阅者**可以**要求注释以澄清难以理解的复杂返回类型。项目**可以**有本地策略始终要求返回类型，但这不是一般的 TypeScript 风格要求。

显式键入函数和方法的隐式返回值有两个好处：

- 更精确的文档，有利于代码读者。
- 如果有更改函数返回类型的代码更改，可以更快地发现潜在的类型错误。

## Undefined 和 null

TypeScript 支持 `undefined` 和 `null` 类型。可空类型**可以**构造为联合类型（`string|null`）；同样适用于 `undefined`。`undefined` 和 `null` 的联合没有特殊语法。

TypeScript 代码**可以**使用 `undefined` 或 `null` 来表示值的缺失，没有通用指导原则偏好其中一个。许多 JavaScript API 使用 `undefined`（例如 `Map.get`），而许多 DOM 和 Google API 使用 `null`（例如 `Element.getAttribute`），因此适当的缺失值取决于上下文。

### Nullable/undefined 类型别名

类型别名**禁止**在联合类型中包含 `|null` 或 `|undefined`。可空别名通常表明 null 值正在通过应用程序的太多层传递，这掩盖了导致 `null` 的原始问题的来源。它们还使类或接口上的特定值何时可能缺失变得不清楚。

相反，代码**必须**仅在实际使用别名时添加 `|null` 或 `|undefined`。代码**应该**使用上述技术在 null 值出现的地方附近处理它们。

```typescript
// 不好
type CoffeeResponse = Latte|Americano|undefined;

class CoffeeService {
  getLatte(): CoffeeResponse { ... };
}
```

```typescript
// 更好
type CoffeeResponse = Latte|Americano;

class CoffeeService {
  getLatte(): CoffeeResponse|undefined { ... };
}
```

### 优先使用 optional 而非 |undefined

此外，TypeScript 支持可选参数和字段的特殊构造，使用 `?`：

```typescript
interface CoffeeOrder {
  sugarCubes: number;
  milk?: Whole|LowFat|HalfHalf;
}

function pourCoffee(volume?: Milliliter) { ... }
```

可选参数隐式地在其类型中包含 `|undefined`。但是，它们的不同之处在于在构造值或调用方法时可以省略它们。例如，`{sugarCubes: 1}` 是有效的 `CoffeeOrder`，因为 `milk` 是可选的。

使用可选字段（在接口或类上）和参数，而不是 `|undefined` 类型。

对于类，最好完全避免此模式，并尽可能初始化更多字段。

```typescript
class MyClass {
  field = '';
}
```

## 使用结构类型

TypeScript 的类型系统是结构化的，而不是名义化的。也就是说，如果值具有类型要求的所有属性并且属性的类型递归匹配，则值匹配类型。

当提供基于结构的实现时，在符号的声明处显式包含类型（这允许更精确的类型检查和错误报告）。

```typescript
const foo: Foo = {
  a: 123,
  b: 'abc',
}
```

```typescript
const badFoo = {
  a: 123,
  b: 'abc',
}
```

使用接口定义结构类型，而不是类

```typescript
interface Foo {
  a: number;
  b: string;
}

const foo: Foo = {
  a: 123,
  b: 'abc',
}
```

```typescript
class Foo {
  readonly a: number;
  readonly b: number;
}

const foo: Foo = {
  a: 123,
  b: 'abc',
}
```

### 为什么？

上面的"badFoo"对象依赖于类型推断。可以向"badFoo"添加额外的字段，类型是基于对象本身推断的。

当将"badFoo"传递给接受"Foo"的函数时，错误将在函数调用处，而不是在对象声明处。这在跨广泛代码库更改接口表面时也很有用。

```typescript
interface Animal {
  sound: string;
  name: string;
}

function makeSound(animal: Animal) {}

/**
 * 'cat' 有推断类型 '{sound: string}'
 */
const cat = {
  sound: 'meow',
};

/**
 * 'cat' 不满足函数所需的类型契约，因此
 * TypeScript 编译器在这里报错，这可能离 'cat' 定义的地方很远。
 */
makeSound(cat);

/**
 * Horse 有结构类型，类型错误显示在这里而不是
 * 函数调用处。'horse' 不满足 'Animal' 的类型契约。
 */
const horse: Animal = {
  sound: 'niegh',
};

const dog: Animal = {
  sound: 'bark',
  name: 'MrPickles',
};

makeSound(dog);
makeSound(horse);
```

## 优先使用接口而非类型字面量别名

TypeScript 支持 [type aliases](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-aliases) 来命名类型表达式。这可用于命名原始类型、联合、元组和任何其他类型。

但是，当为对象声明类型时，使用接口而不是对象字面量表达式的类型别名。

```typescript
interface User {
  firstName: string;
  lastName: string;
}
```

```typescript
type User = {
  firstName: string,
  lastName: string,
}
```

### 为什么？

这些形式几乎等同，因此根据从两种形式中选择一种以防止变化的原则，我们应该选择一种。此外，还有一些[有趣的技术原因偏好接口](https://ncjamieson.com/prefer-interfaces/)。该页面引用了 TypeScript 团队负责人："老实说，我的看法是，对于任何可以建模的东西，都应该只使用接口。当存在如此多的显示/性能问题时，类型别名没有任何好处。"

## `Array<T>` 类型

对于简单类型（仅包含字母数字字符和点），使用数组的语法糖 `T[]` 或 `readonly T[]`，而不是更长的形式 `Array<T>` 或 `ReadonlyArray<T>`。

对于简单类型的多维非 `readonly` 数组，使用语法糖形式（`T[][]`、`T[][][]` 等），而不是更长的形式。

对于任何更复杂的内容，使用更长的形式 `Array<T>`。

这些规则在每个嵌套级别都适用，即嵌套在更复杂类型中的简单 `T[]` 仍应拼写为 `T[]`，使用语法糖。

```typescript
let a: string[];
let b: readonly string[];
let c: ns.MyObj[];
let d: string[][];
let e: Array<{n: number, s: string}>;
let f: Array<string|number>;
let g: ReadonlyArray<string|number>;
let h: InjectionToken<string[]>;  // 对嵌套类型使用语法糖。
let i: ReadonlyArray<string[]>;
let j: Array<readonly string[]>;
```

```typescript
let a: Array<string>;  // 语法糖更短。
let b: ReadonlyArray<string>;
let c: Array<ns.MyObj>;
let d: Array<string[]>;
let e: {n: number, s: string}[];  // 大括号使其更难阅读。
let f: (string|number)[];         // 括号同样如此。
let g: readonly (string | number)[];
let h: InjectionToken<Array<string>>;
let i: readonly string[][];
let j: (readonly string[])[];
```

## 可索引类型 / 索引签名（`{[key: string]: T}`）

在 JavaScript 中，通常将对象用作关联数组（也称为"map"、"hash" 或 "dict"）。此类对象可以使用 TypeScript 中的 [index signature](https://www.typescriptlang.org/docs/handbook/2/objects.html#index-signatures)（`[k: string]: T`）进行类型化：

```typescript
const fileSizes: {[fileName: string]: number} = {};
fileSizes['readme.txt'] = 541;
```

在 TypeScript 中，为键提供有意义的标签。（标签仅用于文档；否则未使用。）

```typescript
const users: {[key: string]: number} = ...;
```

```typescript
const users: {[userName: string]: number} = ...;
```

> 与其使用这些之一，考虑使用 ES6 `Map` 和 `Set` 类型。JavaScript 对象具有[令人惊讶的不良行为](http://2ality.com/2012/01/objects-as-maps.html)，ES6 类型更显式地传达您的意图。此外，`Map` 可以按键控 - 而 `Set` 可以包含 - `string` 以外的类型。

TypeScript 内置的 `Record<Keys, ValueType>` 类型允许构造具有定义键集的类型。这与关联数组不同，因为键是静态已知的。请参阅下面关于此的建议。

## 映射和条件类型

TypeScript 的 [mapped types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html) 和 [conditional types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html) 允许基于其他类型指定新类型。TypeScript 的标准库包含几个基于这些的类型运算符（`Record`、`Partial`、`Readonly` 等）。

这些类型系统特性允许简洁地指定类型并构建强大而类型安全的抽象。但它们也有一些缺点：

- 与显式指定属性和类型关系（例如使用接口和扩展，见下文示例）相比，类型运算符要求读者在心理上评估类型表达式。这可以使程序 substantially 更难阅读，特别是与类型推断和跨文件边界的表达式结合时。
- 映射和条件类型的求值模型，特别是与类型推断结合时，未充分指定，不总是被很好地理解，并且经常在 TypeScript 编译器版本中发生变化。代码可能"意外"编译或似乎给出正确的结果。这增加了使用类型运算符的代码的未来支持成本。
- 映射和条件类型在从复杂和/或推断类型派生类型时最强大。反过来说，这也是它们最容易创建难以理解和维护的程序的时候。
- 一些语言工具不能很好地与这些类型系统特性配合工作。例如，IDE 的查找引用（以及重命名属性重构）不会在 `Pick<T, Keys>` 类型中找到属性，代码搜索也不会超链接它们。

风格建议是：

- 始终使用可以表达代码的最简单的类型构造。
- 一点点重复或冗长通常比复杂类型表达式的长期成本便宜得多。
- 映射和条件类型**可以**使用，但需考虑这些因素。

例如，TypeScript 内置的 `Pick<T, Keys>` 类型允许通过子集化另一个类型 `T` 来创建新类型，但简单的接口扩展通常更容易理解。

```typescript
interface User {
  shoeSize: number;
  favoriteIcecream: string;
  favoriteChocolate: string;
}

// FoodPreferences 有 favoriteIcecream 和 favoriteChocolate，但没有 shoeSize。
type FoodPreferences = Pick<User, 'favoriteIcecream'|'favoriteChocolate'>;
```

这等同于拼出 `FoodPreferences` 上的属性：

```typescript
interface FoodPreferences {
  favoriteIcecream: string;
  favoriteChocolate: string;
}
```

为了减少重复，`User` 可以扩展 `FoodPreferences`，或者（可能更好）嵌套一个用于食物偏好的字段：

```typescript
interface FoodPreferences { /* 如上 */ }
interface User extends FoodPreferences {
  shoeSize: number;
  // 也包括偏好。
}
```

在这里使用接口使属性分组显式化，改进了 IDE 支持，允许更好的优化，并且可以说使代码更容易理解。

## `any` 类型

TypeScript 的 `any` 类型是所有其他类型的超类型和子类型，并允许解引用所有属性。因此，`any` 是危险的 - 它可以掩盖严重的编程错误，其使用破坏了拥有静态类型的价值。

**考虑*不要*使用 `any`。** 在您想使用 `any` 的情况下，考虑以下之一：

- [提供更具体的类型](#提供更具体的类型)
- [使用 `unknown`](#使用-unknown-而非-any)
- [抑制 lint 警告并记录原因](#抑制-any-lint-警告)

### 提供更具体的类型

使用接口、内联对象类型或类型别名：

```typescript
// 使用声明的接口表示服务器端 JSON。
declare interface MyUserJson {
  name: string;
  email: string;
}

// 对于重复编写的类型使用类型别名。
type MyType = number|string;

// 或对复杂返回使用内联对象类型。
function getTwoThings(): {something: number, other: string} {
  // ...
  return {something, other};
}

// 使用泛型类型，否则库会说 `any` 来表示
// 它们不关心用户操作的类型（但注意下面的"仅返回类型泛型"）。
function nicestElement<T>(items: T[]): T {
  // 在 items 中找到最好的元素。
  // 代码也可以对 T 设置约束，例如 <T extends HTMLElement>。
}
```

### 使用 unknown 而非 any

`any` 类型允许赋值给任何其他类型并解引用其上的任何属性。通常这种行为不是必需或可取的，代码只需要表达类型未知。在这种情况下使用内置类型 `unknown` - 它表达这个概念并且更安全，因为它不允许解引用任意属性。

```typescript
// 可以将任何值（包括 null 或 undefined）赋值给这个，但不能
// 在不缩窄类型或转换的情况下使用它。
const val: unknown = value;
```

```typescript
const danger: any = value /* 任意表达式的结果 */;
danger.whoops();  // 这个访问完全未检查！
```

要安全地使用 `unknown` 值，使用 [type guard](https://www.typescriptlang.org/docs/handbook/advanced-types.html#type-guards-and-differentiating-types) 缩窄类型。

### 抑制 any lint 警告

有时使用 `any` 是合法的，例如在测试中构造 mock 对象。在这种情况下，添加抑制 lint 警告的注释，并记录为什么它是合法的。

```typescript
// 此测试只需要 BookService 的部分实现，如果我们
// 忽略了什么，测试将以明显的方式失败。
// 这是故意的不安全部分 mock
// tslint:disable-next-line:no-any
const mockBookService = ({get() { return mockBook; }} as any) as BookService;
// 购物车在此测试中未使用
// tslint:disable-next-line:no-any
const component = new MyComponent(mockBookService, /* unused ShoppingCart */ null as any);
```

## `{}` 类型

`{}` 类型，也称为*空接口*类型，表示没有属性的接口。空接口类型没有指定的属性，因此任何非空值都可以赋值给它。

```typescript
let player: {};

player = {
  health: 50,
}; // 允许。

console.log(player.health) // 属性 'health' 不存在于类型 '{}' 上。
```

```typescript
function takeAnything(obj:{}) {

}

takeAnything({});
takeAnything({ a: 1, b: 2 });
```

Google3 代码**不应该**在大多数用例中使用 `{}`。`{}` 表示任何非空原始类型或对象类型，这很少合适。优先使用以下更具描述性的类型之一：

- `unknown` 可以保存任何值，包括 `null` 或 `undefined`，通常更适合不透明的值。
- `Record<string, T>` 更适合类似字典的对象，并通过显式指定包含值的类型 `T`（它本身可以是 `unknown`）提供更好的类型安全性。
- `object` 也排除了原始类型，只留下非空函数和对象，但对可用的属性没有任何其他假设。

## 元组类型

如果您想创建 Pair 类型，请改用元组类型：

```typescript
interface Pair {
  first: string;
  second: string;
}
function splitInHalf(input: string): Pair {
  ...
  return {first: x, second: y};
}
```

```typescript
function splitInHalf(input: string): [string, string] {
  ...
  return [x, y];
}

// 像这样使用：
const [leftHalf, rightHalf] = splitInHalf('my string');
```

但是，通常为属性提供有意义的名称更清晰。

如果声明 `interface` 过于重量级，您可以使用内联对象字面量类型：

```typescript
function splitHostPort(address: string): {host: string, port: number} {
  ...
}

// 像这样使用：
const address = splitHostPort(userAddress);
use(address.port);

// 您也可以使用解构获得类似元组的行为：
const {host, port} = splitHostPort(userAddress);
```

## 包装类型

有一些与 JavaScript 原始类型相关的类型**永远不应该**使用：

- `String`、`Boolean` 和 `Number` 与相应的原始类型 `string`、`boolean` 和 `number` 有 slightly 不同的含义。始终使用小写版本。
- `Object` 与 `{}` 和 `object` 都有相似性，但 slightly 更宽松。使用 `{}` 表示包含除 `null` 和 `undefined` 之外的所有内容的类型，或使用小写 `object` 进一步排除其他原始类型（上面提到的三个，加上 `symbol` 和 `bigint`）。

此外，**永远不要**将包装类型作为构造函数调用（使用 `new`）。

## 仅返回类型泛型

**避免**创建具有仅返回类型泛型的 API。处理具有仅返回类型泛型的现有 API 时，始终显式指定泛型。

---

**相关章节**

- [[05-naming|命名]]
- [[07-toolchain-requirements|工具链要求]]
