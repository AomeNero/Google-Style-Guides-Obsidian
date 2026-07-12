---
title: "命名"
category: "TypeScript"
tags: [Google, Style Guide, TypeScript, Naming, Identifiers, CamelCase]
---

# 命名

## 标识符

标识符**必须**仅使用 ASCII 字母、数字、下划线（用于常量和结构化测试方法名称）以及（很少）`$` 符号。

### 命名风格

TypeScript 在类型中表达信息，因此名称**不应该**装饰类型中已包含的信息。（另请参阅 [Testing Blog](https://testing.googleblog.com/2017/10/code-health-identifiernamingpostforworl.html) 了解更多关于不要包含的内容。）

此规则的一些具体示例：

- **禁止**为私有属性或方法使用前导或尾随下划线。
- **禁止**为可选参数使用 `opt_` 前缀。
  - 对于访问器，请参阅下面的[访问器规则](#getters-and-setters-accessors)。
- **禁止**特殊标记接口（~~`IMyInterface`~~ 或 ~~`MyFooInterface`~~），除非在其环境中是惯用的。当为类引入接口时，给它一个表达接口存在原因的名称（例如 `class TodoItem` 和 `interface TodoItemStorage`，如果接口表达用于存储/序列化的 JSON 格式）。
- 为 `Observable` 添加 `$` 后缀是常见的外部约定，可以帮助解决可观察值与具体值之间的混淆。是否有用的判断留给各个团队，但**应该**在项目内保持一致。

### 描述性名称

名称**必须**具有描述性，对新读者清晰。**禁止**使用对项目外部读者模糊或不熟悉的缩写，也**禁止**通过删除单词内的字母来缩写。

- **例外**：作用域在 10 行或更少的变量，包括*不是*导出 API 一部分的参数，**可以**使用短（例如单字母）变量名。

```typescript
// 好的标识符：
errorCount          // 无缩写。
dnsConnectionIndex  // 大多数人知道 "DNS" 代表什么。
referrerUrl         // "URL" 同理。
customerId          // "Id" 既普遍又不太可能被误解。
```

```typescript
// 禁止的标识符：
n                   // 无意义。
nErr                // 模糊的缩写。
nCompConns          // 模糊的缩写。
wgcConnections      // 只有您的团队知道这代表什么。
pcReader            // 很多东西可以缩写为 "pc"。
cstmrId             // 删除了内部字母。
kSecondsPerDay      // 不要使用匈牙利命名法。
customerID          // "ID" 的驼峰式大小写不正确。
```

### 驼峰式命名法

将名称中的缩写视为整个单词，即使用 `loadHttpUrl`，而不是 ~~`loadHTTPURL`~~，除非平台名称要求（例如 `XMLHttpRequest`）。

### 美元符号

标识符**通常不应该**使用 `$`，除非第三方框架的命名约定要求。有关在 `Observable` 值中使用 `$` 的更多信息，请参阅[上文](#命名风格)。

---

## 按标识符类型的规则

大多数标识符名称应遵循下表中的大小写，基于标识符的类型。

| 风格 | 类别 |
|------|------|
| `UpperCamelCase` | class / interface / type / enum / decorator / type parameters / TSX 中的组件函数 / JSXElement 类型参数 |
| `lowerCamelCase` | variable / parameter / function / method / property / module alias |
| `CONSTANT_CASE` | 全局常量值，包括枚举值。请参阅下面的[常量](#常量)。 |
| `#ident` | 私有标识符永远不使用。 |

### 类型参数

类型参数，如 `Array<T>` 中的，**可以**使用单个大写字符（`T`）或 `UpperCamelCase`。

### 测试名称

xUnit 风格测试框架中的测试方法名称**可以**使用 `_` 分隔符构造，例如 `testX_whenY_doesZ()`。

### `_` 前缀/后缀

标识符**禁止**使用 `_` 作为前缀或后缀。

这也意味着 `_` **禁止**单独用作标识符（例如表示参数未使用）。

> 提示：如果您只需要数组（或 TypeScript 元组）中的某些元素，可以在解构语句中插入额外的逗号以忽略中间元素：
>
> ```typescript
> const [a, , b] = [1, 5, 10];  // a <- 1, b <- 10
> ```

### 导入

模块命名空间导入是 `lowerCamelCase`，而文件是 `snake_case`，这意味着导入在大小写风格上正确地不匹配，例如

```typescript
import * as fooBar from './foo_bar';
```

一些库可能通常使用违反此命名方案的命名空间导入前缀，但过于普遍的开源使用使违规风格更具可读性。目前唯一属于此例外的库是：

- [jquery](https://jquery.com/)，使用 `$` 前缀
- [threejs](https://threejs.org/)，使用 `THREE` 前缀

### 常量

**不可变**：`CONSTANT_CASE` 表示值*预期*不会改变，**可以**用于技术上可修改的值（即未深度冻结的值），以向用户表明它们**禁止**被修改。

```typescript
const UNIT_SUFFIXES = {
  'milliseconds': 'ms',
  'seconds': 's',
};
// 即使根据 JavaScript 的规则 UNIT_SUFFIXES 是
// 可变的，大写显示用户不应修改它。
```

常量**也可以**是类的 `static readonly` 属性。

```typescript
class Foo {
  private static readonly MY_SPECIAL_NUMBER = 5;

  bar() {
    return 2 * Foo.MY_SPECIAL_NUMBER;
  }
}
```

**全局**：只有模块级别声明的符号、模块级别类的静态字段和模块级别枚举的值**可以**使用 `CONST_CASE`。如果值在程序生命周期内可以多次实例化（例如函数内声明的局部变量，或嵌套在函数中的类的静态字段），那么它**必须**使用 `lowerCamelCase`。

如果值是实现接口的箭头函数，那么它**可以**声明为 `lowerCamelCase`。

### 别名

创建现有符号的本地作用域别名时，使用现有标识符的格式。本地别名**必须**匹配源的现有命名和格式。对于变量，为本地别名使用 `const`，对于类字段使用 `readonly` 属性。

> 注意：如果您创建别名只是为了将其暴露给您选择的框架中的模板，请记住也要应用适当的[访问修饰符](04b-classes-functions.md#在类词法作用域外使用的属性)。

```typescript
const {BrewStateEnum} = SomeType;
const CAPACITY = 5;

class Teapot {
  readonly BrewStateEnum = BrewStateEnum;
  readonly CAPACITY = CAPACITY;
}
```

---

**相关章节**

- [[04d-decorators-disallowed|装饰器与禁止的特性]]
- [[06-type-system|类型系统]]
