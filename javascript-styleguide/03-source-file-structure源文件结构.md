---
title: "3 源文件结构"
category: "JavaScript"
tags: [Google, Style Guide, JavaScript, Module, Import, Export]
---

# 3 源文件结构

所有新的源文件都应该是 `goog.module` 文件（包含 `goog.module` 调用的文件）或 ECMAScript (ES) 模块（使用 `import` 和 `export` 语句）。

文件按以下顺序**依次**包含：

1. 许可证或版权信息（如果有）
2. `@fileoverview` JSDoc（如果有）
3. `goog.module` 语句（如果是 `goog.module` 文件）
4. ES `import` 语句（如果是 ES 模块）
5. `goog.require` 和 `goog.requireType` 语句
6. 文件的实现部分

每个存在的部分之间用**一个空行**分隔，但文件的实现部分前面可以有 1 或 2 个空行。

## 3.1 许可证或版权信息

如果文件中需要包含许可证或版权信息，应放在这里。

## 3.2 `@fileoverview` JSDoc

有关格式化规则，请参阅 [顶层/文件级注释](#75-顶层文件级注释)。

## 3.3 `goog.module` 语句

所有 `goog.module` 文件必须在一行中声明一个 `goog.module` 名称：包含 `goog.module` 声明的行不得换行，因此是 80 列限制的例外。

`goog.module` 的整个参数定义了一个命名空间。它是包名（反映代码所在目录结构片段的标识符），加上可选的、它定义的主要类/枚举/接口以 `lowerCamelCase` 形式连接在末尾。

示例：

```javascript
goog.module('search.urlHistory.urlHistoryService');
```

### 3.3.1 层次结构

模块命名空间永远不能被命名为另一个模块命名空间的*直接*子级。

不允许：

```javascript
goog.module('foo.bar');   // 但 'foo.bar.qux' 是可以的
goog.module('foo.bar.baz');
```

目录层次结构反映了命名空间层次结构，因此更深层次的嵌套子目录是更高层级父目录的子目录。请注意，这意味着"父"命名空间组的所有者必然知道所有子命名空间，因为它们存在于同一目录中。

### 3.3.2 `goog.module.declareLegacyNamespace`

单个 `goog.module` 语句后面可以选择性地跟随对 `goog.module.declareLegacyNamespace();` 的调用。应尽可能避免使用 `goog.module.declareLegacyNamespace()`。

示例：

```javascript
goog.module('my.test.helpers');
goog.module.declareLegacyNamespace();
goog.setTestOnly();
```

`goog.module.declareLegacyNamespace` 的存在是为了简化从传统的基于对象层次结构的命名空间的过渡，但带有一些命名限制。由于子模块名称必须在父命名空间之后创建，此名称**不得**是任何其他 `goog.module` 的子级或父级（例如，`goog.module('parent');` 和 `goog.module('parent.child');` 不能同时安全存在，`goog.module('parent');` 和 `goog.module('parent.child.grandchild');` 也不能）。

### 3.3.3 `goog.module` 导出

类、枚举、函数、常量和其他符号通过 `exports` 对象导出。导出的符号可以直接定义在 `exports` 对象上，或者先在本地声明然后单独导出。只有当符号旨在模块外部使用时才导出。未导出的模块本地符号不需要声明为 `@private`。导出符号和模块本地符号没有规定的顺序。

示例：

```javascript
const /** !Array<number> */ exportedArray = [1, 2, 3];

const /** !Array<number> */ moduleLocalArray = [4, 5, 6];

/** @return {number} */
function moduleLocalFunction() {
  return moduleLocalArray.length;
}

/** @return {number} */
function exportedFunction() {
  return moduleLocalFunction() * 2;
}

exports = {exportedArray, exportedFunction};
```

```javascript
/** @const {number} */
exports.CONSTANT_ONE = 1;

/** @const {string} */
exports.CONSTANT_TWO = 'Another constant';
```

不要将 `exports` 对象注解为 `@const`，因为编译器已经将其视为常量。

```javascript
// 错误示例
/** @const */
exports = {exportedFunction};
```

不要使用默认导出，因为它们不容易转换为 ES 模块语义。

```javascript
// 错误示例
exports = FancyClass;
```

## 3.4 ES 模块

ES 模块是使用 `import` 和 `export` 关键字的文件。

### 3.4.1 导入

Import 语句不得换行，因此是 80 列限制的例外。

#### 3.4.1.1 导入路径

ES 模块文件必须使用 `import` 语句导入其他 ES 模块文件。不要对另一个 ES 模块使用 `goog.require`。

```javascript
import './sideeffects.js';

import * as goog from '../closure/goog/goog.js';
import * as parent from '../parent.js';

import {name} from './sibling.js';
```

##### 3.4.1.1.1 导入路径中的文件扩展名

`.js` 文件扩展名在导入路径中是必需的，必须始终包含。

```javascript
// 错误
import '../directory/file';

// 正确
import '../directory/file.js';
```

#### 3.4.1.2 多次导入同一文件

不要多次导入同一文件。这会使确定文件的聚合导入变得困难。

```javascript
// 错误：路径相同，但由于未对齐，可能难以看清
import {short} from './long/path/to/a/file.js';
import {aLongNameThatBreaksAlignment} from './long/path/to/a/file.js';
```

#### 3.4.1.3 命名导入

##### 3.4.1.3.1 命名模块导入

模块导入名称（`import * as name`）是从导入文件名派生的 `lowerCamelCase` 名称。

```javascript
import * as fileOne from '../file-one.js';
import * as fileTwo from '../file_two.js';
import * as fileThree from '../filethree.js';
```

```javascript
import * as libString from './lib/string.js';
import * as math from './math/math.js';
import * as vectorMath from './vector/math.js';
```

某些库可能通常使用违反此命名方案的命名空间导入前缀，但压倒性的常见开源使用使得违反风格更具可读性。目前唯一符合此例外的库是 [threejs](https://threejs.org/)，使用 `THREE` 前缀。

##### 3.4.1.3.2 命名默认导入

默认导入名称从导入的文件名派生，并遵循[按标识符类型的规则](#62-按标识符类型的规则)。

```javascript
import MyClass from '../my-class.js';
import myFunction from '../my_function.js';
import SOME_CONSTANT from '../someconstant.js';
```

注意：通常这不应该发生，因为默认导出被本风格指南禁止，请参阅[命名导出与默认导出](#3421-命名导出与默认导出)。默认导入仅用于导入不符合本风格指南的模块。

##### 3.4.1.3.3 命名具名导入

通常，通过具名导入（`import {name}`）导入的符号应保持相同的名称。避免为导入创建别名（`import {SomeThing as SomeOtherThing}`）。优先通过使用模块导入（`import *`）或重命名导出本身来解决名称冲突。

```javascript
import * as bigAnimals from './biganimals.js';
import * as domesticatedAnimals from './domesticatedanimals.js';

new bigAnimals.Cat();
new domesticatedAnimals.Cat();
```

如果需要重命名具名导入，请在结果别名中使用导入模块文件名或路径的组成部分。

```javascript
import {Cat as BigCat} from './biganimals.js';
import {Cat as DomesticatedCat} from './domesticatedanimals.js';

new BigCat();
new DomesticatedCat();
```

### 3.4.2 导出

符号只有在旨在模块外部使用时才导出。未导出的模块本地符号不需要声明为 `@private`。导出符号和模块本地符号没有规定的顺序。

#### 3.4.2.1 命名导出与默认导出

在所有代码中使用命名导出。可以将 `export` 关键字应用于声明，或使用 `export {name};` 语法。

不要使用默认导出。导入模块必须为这些值命名，这可能导致跨模块的命名不一致。

```javascript
// 不要使用默认导出：
export default class Foo { ... } // 错误！
```

```javascript
// 使用命名导出：
export class Foo { ... }
```

```javascript
// 替代风格的命名导出：
class Foo { ... }

export {Foo};
```

#### 3.4.2.2 导出的可变性

导出的变量不得在模块初始化之外被修改。

如果需要修改，有替代方案，包括导出对具有可变字段的对象的常量引用，或导出用于可变数据的访问器函数。

```javascript
// 错误：foo 和 mutateFoo 都被导出并被修改。
export let /** number */ foo = 0;

/**
 * 修改 foo。
 */
export function mutateFoo() {
  ++foo;
}

/**
 * @param {function(number): number} newMutateFoo
 */
export function setMutateFoo(newMutateFoo) {
  // 导出的类和函数可以被修改！
  mutateFoo = () => {
    foo = newMutateFoo(foo);
  };
}
```

```javascript
// 好：不要直接导出可变变量 foo 和 mutateFoo，
// 而是将它们设为模块作用域，并导出 foo 的 getter 和 mutateFooFunc 的包装器。
let /** number */ foo = 0;
let /** function(number): number */ mutateFooFunc = (foo) => foo + 1;

/** @return {number} */
export function getFoo() {
  return foo;
}

export function mutateFoo() {
  foo = mutateFooFunc(foo);
}

/** @param {function(number): number} mutateFoo */
export function setMutateFoo(mutateFoo) {
  mutateFooFunc = mutateFoo;
}
```

#### 3.4.2.3 export from

`export from` 语句不得换行，因此是 80 列限制的例外。这适用于两种 `export from` 风格。

```javascript
export {specificName} from './other.js';
export * from './another.js';
```

### 3.4.3 ES 模块中的循环依赖

不要在 ES 模块之间创建循环，即使 ECMAScript 规范允许这样做。请注意，使用 `import` 和 `export` 语句都可能创建循环。

```javascript
// a.js
import './b.js';
```

```javascript
// b.js
import './a.js';

// `export from` 也可能导致循环依赖！
export {x} from './c.js';
```

```javascript
// c.js
import './b.js';

export let x;
```

### 3.4.4 与 Closure 的互操作

#### 3.4.4.1 引用 goog

要引用 Closure 的 `goog` 命名空间，请导入 Closure 的 `goog.js`。

```javascript
import * as goog from '../closure/goog/goog.js';

const {compute} = goog.require('a.name');

export const CONSTANT = compute();
```

`goog.js` 仅导出全局 `goog` 中可在 ES 模块中使用的属性子集。

#### 3.4.4.2 ES 模块中的 goog.require

ES 模块中的 `goog.require` 的工作方式与 `goog.module` 文件中的相同。您可以 require 任何 Closure 命名空间符号（即由 `goog.provide` 或 `goog.module` 创建的符号），`goog.require` 将返回该值。

```javascript
import * as goog from '../closure/goog/goog.js';
import * as anEsModule from './anEsModule.js';

const GoogPromise = goog.require('goog.Promise');
const myNamespace = goog.require('my.namespace');
```

#### 3.4.4.3 在 ES 模块中声明 Closure 模块 ID

`goog.declareModuleId` 可以在 ES 模块中使用，以声明类似 `goog.module` 的模块 ID。这意味着此模块 ID 可以被 `goog.require`、`goog.module.get` 等，就像它是没有调用 `goog.module.declareLegacyNamespace` 的 `goog.module` 一样。它不会将模块 ID 创建为全局可用的 JavaScript 符号。

`goog.require`（或 `goog.module.get`）来自 `goog.declareModuleId` 的模块 ID 将始终返回模块对象（就像它是 `import *` 的一样）。因此，`goog.declareModuleId` 的参数应始终以 `lowerCamelCaseName` 结尾。

注意：在 ES 模块中调用 `goog.module.declareLegacyNamespace` 是错误的，它只能从 `goog.module` 文件中调用。没有直接的方法将"遗留"命名空间与 ES 模块关联。

`goog.declareModuleId` 应仅用于将 Closure 文件原地升级为 ES 模块，其中使用命名导出。

```javascript
import * as goog from '../closure/goog.js';

goog.declareModuleId('my.esm');

export class Class {};
```

## 3.5 `goog.setTestOnly`

在 `goog.module` 文件中，`goog.module` 语句以及（如果存在）`goog.module.declareLegacyNamespace()` 语句后面可以选择性地跟随对 `goog.setTestOnly()` 的调用。

在 ES 模块中，`import` 语句后面可以选择性地跟随对 `goog.setTestOnly()` 的调用。

## 3.6 `goog.require` 和 `goog.requireType` 语句

导入通过 `goog.require` 和 `goog.requireType` 语句完成。`goog.require` 语句导入的名称可以在代码和类型注解中使用，而 `goog.requireType` 导入的名称只能在类型注解中使用。

`goog.require` 和 `goog.requireType` 语句形成一个连续的块，中间没有空行。此块跟在 `goog.module` 声明之后，用[单个空行](#3-源文件结构)分隔。`goog.require` 或 `goog.requireType` 的整个参数是由单独文件中的 `goog.module` 定义的命名空间。`goog.require` 和 `goog.requireType` 语句不得出现在文件中的任何其他位置。

每个 `goog.require` 或 `goog.requireType` 被分配给一个单独的常量别名，或者解构为多个常量别名。这些别名是在类型注解或代码中引用依赖项的唯一可接受方式。完全限定的命名空间不得在任何地方使用，除了作为 `goog.require` 或 `goog.requireType` 的参数。

**例外**：在 externs 文件中声明的类型、变量和函数必须在类型注解和代码中使用其完全限定名称。

当 `goog.require` 被分配给单个常量别名时，它必须与导入模块命名空间的最后一个点分隔组件匹配。

**例外**：在某些情况下，可以使用命名空间的附加组件来形成更长的别名。结果别名必须保留原始标识符的大小写，以便仍然正确标识其类型。更长的别名可用于消除其他相同别名的歧义，或者如果它显著提高可读性。此外，必须使用更长的别名来防止遮蔽原生类型，如 `Element`、`Event`、`Error`、`Map` 和 `Promise`（更完整的列表请参阅 MDN 上的[标准内置对象](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects)和 [Web API](https://developer.mozilla.org/en-US/docs/Web/API)）。

在重命名解构别名时，冒号后面必须有空格，如[水平空白](#462-水平空白)中所要求的。

文件不应同时包含同一命名空间的 `goog.require` 和 `goog.requireType` 语句。如果导入的名称在代码和类型注解中都使用，应通过单个 `goog.require` 语句导入。

如果模块仅因其副作用而导入，调用必须是 `goog.require`（不是 `goog.requireType`），并且可以省略赋值。需要添加注释来解释为什么需要这样做，并抑制编译器警告。

行按以下规则排序：所有左侧有名称的 require 排在最前面，按这些名称的字母顺序排序。然后是解构 require，同样按左侧的名称排序。最后是任何独立的 require 调用（通常这些是仅因其副作用而导入的模块）。

**提示**：不需要记住这个顺序并手动强制执行。您可以依赖 IDE 来报告排序不正确的 require。

如果长别名或模块名导致行超过 80 列限制，则**不得**换行：require 行是 80 列限制的例外。

示例：

```javascript
// 标准别名风格。
const asserts = goog.require('goog.asserts');
// 用于消除歧义的基于命名空间的别名。
const testingAsserts = goog.require('goog.testing.asserts');
// 标准解构为别名。
const {MyClass} = goog.require('some.package');
const {MyType} = goog.requireType('other.package');
const {clear, clone} = goog.require('goog.array');
const {Rgb} = goog.require('goog.color');
// 用于消除歧义的基于命名空间的解构别名。
const {MyClass: NsMyClass} = goog.require('other.ns');
const {SomeType: FooSomeType} = goog.requireType('foo.types');
const {clear: objectClear, clone: objectClone} = goog.require('goog.object');
// 用于防止遮蔽原生类型的基于命名空间的解构别名。
const {Element: RendererElement} = goog.require('web.renderer');
// 用于提高可读性的乱序基于命名空间的别名。
// 另外，超过 80 列的 require 行不得换行。
const {SomeDataStructure: SomeDataStructureModel} = goog.requireType('identical.package.identifiers.models');
const {SomeDataStructure: SomeDataStructureProto} = goog.require('proto.identical.package.identifiers');
// 没有别名的 goog.require，用于触发副作用。
/** @suppress {extraRequire} 初始化 MyFramework。 */
goog.require('my.framework.initialization');
```

不推荐：

```javascript
// 某些遗留代码使用"默认导出"风格来导出单个类、枚举、记录类型等。
// 不要在新的 JS 中使用此模式。
// 使用"默认导出"时，优先解构为别名。
const MyClass = goog.require('some.package.MyClass');
const MyType = goog.requireType('some.package.MyType');
```

```javascript
// 如果需要消除歧义，优先使用 PackageClass 而不是 SomeClass，
// 因为它更接近模块名的格式。
const SomeClass = goog.require('some.package.Class');
```

不允许：

```javascript
// 额外的术语必须来自命名空间。
const MyClassForBizzing = goog.require('some.package.MyClass');
// 别名必须包含整个最终命名空间组件。
const MyClass = goog.require('some.package.MyClassForBizzing');
// 别名不得遮蔽原生类型（这里应该是 `const JspbMap`）。
const Map = goog.require('jspb.Map');
// 不要将超过 80 列的 goog.require 行换行。
const SomeDataStructure =
    goog.require('proto.identical.package.identifiers.SomeDataStructure');
// 别名必须基于命名空间。
const randomName = goog.require('something.else');
// 冒号后面缺少空格。
const {Foo:FooProto} = goog.require('some.package.proto.Foo');
// 没有别名的 goog.requireType。
goog.requireType('some.package.with.a.Type');


/**
 * @param {!some.unimported.Dependency} param JSDoc 注解中使用的所有外部类型
 *     必须被 goog.require，除非在 externs 中声明。
 */
function someFunction(param) {
  // goog.require 行必须在任何其他代码之前的顶层。
  const alias = goog.require('my.long.name.alias');
  // ...
}
```

## 3.7 文件的实现部分

实际的实现在所有依赖信息声明之后（至少用一个空行分隔）。

这可以包括任何模块本地声明（常量、变量、类、函数等），以及任何导出的符号。
