---
title: "源文件结构"
category: "TypeScript"
tags: [Google, Style Guide, TypeScript, Source File, Structure, Import, Export]
---

# 源文件结构

文件由以下部分**按顺序**组成：

1. 版权信息（如果有）
2. 包含 `@fileoverview` 的 JSDoc（如果有）
3. 导入语句（如果有）
4. 文件的实现代码

每个存在的部分之间用**一个空行**分隔。

## 版权信息

如果文件中需要许可证或版权信息，请将其添加在文件顶部的 JSDoc 中。

## `@fileoverview` JSDoc

文件**可以**有一个顶层的 `@fileoverview` JSDoc。如果存在，它**可以**提供文件内容的描述、其用途或有关其依赖关系的信息。换行时不缩进。

示例：

```typescript
/**
 * @fileoverview 文件描述。Lorem ipsum dolor sit amet, consectetur
 * adipiscing elit, sed do eiusmod tempor incididunt.
 */
```

## 导入

ES6 和 TypeScript 中有四种导入语句变体：

| 导入类型 | 示例 | 用途 |
|---------|------|------|
| 命名空间导入 | `import * as foo from '...';` | TypeScript 导入 |
| 命名导入 | `import {SomeThing} from '...';` | TypeScript 导入 |
| 默认导入 | `import SomeThing from '...';` | 仅用于需要它们的外部代码 |
| 副作用导入 | `import '...';` | 仅用于导入具有加载副作用的库（如自定义元素） |

```typescript
// 好：根据情况选择两种方式之一（见下文）。
import * as ng from '@angular/core';
import {Foo} from './foo';

// 仅在需要时使用：默认导入。
import Button from 'Button';

// 有时需要导入具有副作用的库：
import 'jasmine';
import '@polymer/paper-button';
```

### 导入路径

TypeScript 代码**必须**使用路径导入其他 TypeScript 代码。路径**可以**是相对的（即以 `.` 或 `..` 开头），也可以基于根目录（例如 `root/path/to/file`）。

代码**应该**使用相对导入（`./foo`）而不是绝对导入 `path/to/foo`，当引用同一（逻辑）项目中的文件时，这样可以在移动项目时无需更改这些导入。

考虑限制父级步骤的数量（`../../../`），因为这些会使模块和路径结构难以理解。

```typescript
import {Symbol1} from 'path/from/root';
import {Symbol2} from '../parent/file';
import {Symbol3} from './sibling';
```

### 命名空间导入与命名导入

命名空间导入和命名导入都可以使用。

对于文件中频繁使用的符号或具有清晰名称的符号（例如 Jasmine 的 `describe` 和 `it`），优先使用命名导入。命名导入**可以**使用 `as` 别名以获得更清晰的名称。

当使用来自大型 API 的许多不同符号时，优先使用命名空间导入。命名空间导入（尽管使用 `*` 字符）与其他语言中的"通配符"导入不同。相反，命名空间导入为模块的所有导出提供名称，模块的每个导出符号都成为模块名称上的属性。命名空间导入可以提高具有常见名称（如 `Model` 或 `Controller`）的导出符号的可读性，而无需声明别名。

```typescript
// 不好：过长的导入语句，不必要的命名空间名称。
import {Item as TableviewItem, Header as TableviewHeader, Row as TableviewRow,
  Model as TableviewModel, Renderer as TableviewRenderer} from './tableview';

let item: TableviewItem|undefined;
```

```typescript
// 更好：使用模块进行命名空间管理。
import * as tableview from './tableview';

let item: tableview.Item|undefined;
```

```typescript
import * as testing from './testing';

// 不好：模块名称没有提高可读性。
testing.describe('foo', () => {
  testing.it('bar', () => {
    testing.expect(null).toBeNull();
    testing.expect(undefined).toBeUndefined();
  });
});
```

```typescript
// 更好：为这些常用函数提供本地名称。
import {describe, it, expect} from './testing';

describe('foo', () => {
  it('bar', () => {
    expect(null).toBeNull();
    expect(undefined).toBeUndefined();
  });
});
```

#### 特殊情况：Apps JSPB protos

Apps JSPB protos **必须**使用命名导入，即使这会导致很长的导入行。

此规则有助于构建性能和死代码消除，因为通常 `.proto` 文件包含许多不需要一起使用的 `message`。通过利用解构导入，构建系统可以对 Apps JSPB 消息创建更细粒度的依赖关系，同时保留基于路径的导入的人体工程学。

```typescript
// 好：从 proto 文件中导入您需要的确切符号集。
import {Foo, Bar} from './foo.proto';

function copyFooBar(foo: Foo, bar: Bar) {...}
```

### 重命名导入

代码**应该**通过使用命名空间导入或重命名导出本身来修复名称冲突。如果需要，代码**可以**重命名导入（`import {SomeThing as SomeOtherThing}`）。

重命名可能有帮助的三个示例：

1. 如果需要避免与其他导入符号冲突。
2. 如果导入的符号名称是生成的。
3. 如果导入的符号名称本身不清晰，重命名可以提高代码清晰度。例如，使用 RxJS 时，`from` 函数重命名为 `observableFrom` 可能更具可读性。

## 导出

在所有代码中使用命名导出：

```typescript
// 使用命名导出：
export class Foo { ... }
```

**禁止**使用默认导出。这确保所有导入遵循统一的模式。

```typescript
// 禁止使用默认导出：
export default class Foo { ... } // 不好！
```

### 为什么？

默认导出不提供规范名称，这使得集中维护变得困难，而对代码所有者的好处相对较少，包括可能降低可读性：

```typescript
import Foo from './bar';  // 合法。
import Bar from './bar';  // 也合法。
```

命名导出具有在导入语句尝试导入未声明的内容时发出错误的优势。在 `foo.ts` 中：

```typescript
const foo = 'blah';
export default foo;
```

在 `bar.ts` 中：

```typescript
import {fizz} from './foo';
```

导致 `error TS2614: Module '"./foo"' has no exported member 'fizz'`。而 `bar.ts`：

```typescript
import fizz from './foo';
```

导致 `fizz === foo`，这可能是意外的且难以调试。

此外，默认导出鼓励人们将所有内容放入一个大对象中以将其命名空间化在一起：

```typescript
export default class Foo {
  static SOME_CONSTANT = ...
  static someHelpfulFunction() { ... }
  ...
}
```

使用上述模式，我们有文件作用域，可以用作命名空间。我们还有一个可能不必要的第二个作用域（类 `Foo`），它可以在其他文件中被模糊地用作类型和值。

相反，优先使用文件作用域进行命名空间化，以及命名导出：

```typescript
export const SOME_CONSTANT = ...
export function someHelpfulFunction()
export class Foo {
  // 仅包含类相关内容
}
```

### 导出可见性

TypeScript 不支持限制导出符号的可见性。仅导出模块外部使用的符号。通常，最小化模块的导出 API 表面。

### 可变导出

无论技术支持如何，可变导出都可能导致难以理解和调试的代码，特别是在跨多个模块重新导出时。可以用另一种方式表达此风格点：**禁止** `export let`。

```typescript
export let foo = 3;
// 在纯 ES6 中，foo 是可变的，导入者将在一秒后观察到值变化。
// 在 TS 中，如果 foo 被第二个文件重新导出，导入者将不会看到值变化。
window.setTimeout(() => {
  foo = 4;
}, 1000 /* ms */);
```

如果需要支持外部可访问和可变绑定，**应该**改用显式 getter 函数。

```typescript
let foo = 3;
window.setTimeout(() => {
  foo = 4;
}, 1000 /* ms */);
// 使用显式 getter 访问可变导出。
export function getFoo() { return foo; };
```

对于有条件地导出两个值之一的常见模式，先进行条件检查，然后导出。确保模块主体执行后所有导出都是最终的。

```typescript
function pickApi() {
  if (useOtherApi()) return OtherApi;
  return RegularApi;
}
export const SomeApi = pickApi();
```

### 容器类

**禁止**为了命名空间化而创建具有静态方法或属性的容器类。

```typescript
export class Container {
  static FOO = 1;
  static bar() { return 1; }
}
```

相反，导出单独的常量和函数：

```typescript
export const FOO = 1;
export function bar() { return 1; }
```

## 导入和导出类型

### 导入类型

当仅将导入的符号用作类型时，**可以**使用 `import type {...}`。对于值使用常规导入：

```typescript
import type {Foo} from './foo';
import {Bar} from './foo';

import {type Foo, Bar} from './foo';
```

### 为什么？

TypeScript 编译器自动处理区别，不会为类型引用插入运行时加载。那么为什么要注释类型导入呢？

TypeScript 编译器可以在两种模式下运行：

- 在开发模式中，我们通常希望快速迭代循环。编译器将 TypeScript 转译为 JavaScript，但没有完整的类型信息。这要快得多，但在某些情况下需要 `import type`。
- 在生产模式中，我们希望正确性。编译器进行类型检查，并确保正确使用 `import type`。

注意：如果需要强制运行时加载以产生副作用，请使用 `import '...';`。

### 导出类型

重新导出类型时使用 `export type`，例如：

```typescript
export type {AnInterface} from './foo';
```

### 为什么？

`export type` 有助于在逐文件转译中允许类型重新导出。请参阅 [`isolatedModules` 文档](https://www.typescriptlang.org/tsconfig#exports-of-non-value-identifiers)。

`export type` 也可能看起来有助于避免为 API 导出值符号。但它也不能提供保证：下游代码可能仍然通过不同的路径导入 API。拆分和保证 API 的类型与值用法的更好方法是实际将符号拆分为例如 `UserService` 和 `AjaxUserService`。这更不容易出错，也能更好地传达意图。

### 使用模块而非命名空间

TypeScript 支持两种组织代码的方法：**命名空间**和**模块**，但命名空间是被禁止的。也就是说，您的代码**必须**使用 `import {foo} from 'bar';` 形式的导入和导出引用其他文件中的代码。

您的代码**禁止**使用 `namespace Foo { ... }` 构造。`namespace` **仅在**需要与外部第三方代码接口时**可以**使用。要在语义上命名空间化代码，请使用单独的文件。

代码**禁止**使用 `require`（如 `import x = require('...');`）进行导入。使用 ES6 模块语法。

```typescript
// 不好：不要使用命名空间：
namespace Rocket {
  function launch() { ... }
}

// 不好：不要使用 <reference>
/// <reference path="..."/>

// 不好：不要使用 require()
import x = require('mydep');
```

> 注意：TypeScript `namespace` 曾经被称为内部模块，并使用 `module` 关键字，形式为 `module Foo { ... }`。也不要使用它。始终使用 ES6 导入。

---

**相关章节**

- [[02-source-file-basics|源文件基础]]
- [[04-language-features|语言特性]]
