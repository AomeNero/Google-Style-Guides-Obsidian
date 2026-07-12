---
title: "9 附录"
category: "JavaScript"
tags: [Google, Style Guide, JavaScript, Appendices, JSDoc Tags, Tools]
---

# 9 附录

## 9.1 JSDoc 标签参考

JSDoc 在 JavaScript 中有多种用途。除了用于生成文档外，它还用于控制工具。最知名的是 Closure Compiler 类型注解。

### 9.1.1 类型注解和其他 Closure Compiler 注解

Closure Compiler 使用的 JSDoc 文档在[为 Closure Compiler 注解 JavaScript](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler) 和 [Closure 类型系统中的类型](https://github.com/google/closure-compiler/wiki/Types-in-the-Closure-Type-System)中描述。

### 9.1.2 文档注解

除了[为 Closure Compiler 注解 JavaScript](https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler) 中描述的 JSDoc 外，以下标签是常见的，并被各种文档生成工具（如 [JsDossier](https://github.com/jleyba/js-dossier)）很好地支持，纯用于文档目的。

#### 9.1.2.1 `@author` 或 `@owner` - *不推荐*

**不推荐。**

语法：`@author username@google.com (First Last)`

```javascript
/**
 * @fileoverview 处理 textarea 的实用工具。
 * @author kuth@google.com (Uthur Pendragon)
 */
```

记录文件的作者或测试的所有者，通常只在 `@fileoverview` 注释中使用。`@owner` 标签被单元测试仪表板用于确定谁拥有测试结果。

#### 9.1.2.2 `@bug`

语法：`@bug bugnumber`

```javascript
/** @bug 1234567 */
function testSomething() {
  // …
}

/**
 * @bug 1234568
 * @bug 1234569
 */
function testTwoBugs() {
  // …
}
```

指示给定测试函数回归测试了哪些 bug。

多个 bug 应各自有自己的 `@bug` 行，以便尽可能轻松地搜索回归测试。

#### 9.1.2.3 `@code` - *已弃用。不要使用。*

**已弃用。不要使用。使用 Markdown 反引号代替。**

语法：`{@code ...}`

历史上，`` `BatchItem` `` 被写为 `{@code BatchItem}`。

```javascript
/** 处理待处理的 `BatchItem` 实例。 */
function processBatchItems() {}
```

指示 JSDoc 描述中的术语是代码，以便在生成的文档中正确格式化。

#### 9.1.2.4 `@desc`

语法：`@desc Message description`

```javascript
/** @desc 通知用户他们的账户已创建。 */
exports.MSG_ACCOUNT_CREATED = goog.getMsg(
    'Your account has been successfully created.');
```

#### 9.1.2.5 `@link`

语法：`{@link ...}`

此标签用于在生成的文档中生成交叉引用链接。

```javascript
/** 处理待处理的 {@link BatchItem} 实例。 */
function processBatchItems() {}
```

**历史说明：** @link 标签也用于在生成的文档中创建外部链接。对于外部链接，始终使用 Markdown 的链接语法代替：

```javascript
/**
 * 此类实现了有用的原生
 * [Event 接口](https://dom.spec.whatwg.org/#event)子集。
 */
class ApplicationEvent {}
```

#### 9.1.2.6 `@see`

语法：`@see Link`

```javascript
/**
 * 鲁莽地添加单个项目。
 * @see #addSafely
 * @see goog.Collect
 * @see goog.RecklessAdder#add
 */
```

引用对另一个类函数或方法的查找。

#### 9.1.2.7 `@supported`

语法：`@supported Description`

```javascript
/**
 * @fileoverview 事件管理器
 * 提供对浏览器事件系统的抽象接口。
 * @supported IE10+, Chrome, Safari
 */
```

在 fileoverview 中使用，指示文件支持哪些浏览器。

您也可能在第三方代码中看到其他类型的 JSDoc 注解。这些注解出现在 [JSDoc Toolkit 标签参考](http://code.google.com/p/jsdoc-toolkit/wiki/TagReference) 中，但不被视为有效 Google 风格的一部分。

### 9.1.3 框架特定注解

以下注解特定于特定框架。

#### 9.1.3.1 Angular 1 的 `@ngInject`

#### 9.1.3.2 Polymer 的 `@polymerBehavior`

[https://github.com/google/closure-compiler/wiki/Polymer-Pass](https://github.com/google/closure-compiler/wiki/Polymer-Pass)

### 9.1.4 关于标准 Closure Compiler 注解的说明

以下标签曾经是标准的，但现在已弃用。

#### 9.1.4.1 `@expose` - *已弃用。不要使用。*

**已弃用。不要使用。使用 `@export` 和/或 `@nocollapse` 代替。**

#### 9.1.4.2 `@inheritDoc` - *已弃用。不要使用。*

**已弃用。不要使用。使用 `@override` 代替。**

## 9.2 常见误解的风格规则

以下是关于 Google JavaScript 风格鲜为人知或常被误解的事实集合。（以下是正确的陈述；这不是"神话"列表。）

- 源文件中既不需要版权声明，也不需要 `@author` 署名。（也没有明确推荐。）
- 没有"硬性"规则来管理类成员的排序（[类](#54-类)）。
- 空块通常可以简洁地表示为 `{}`，如（[空块：可以简洁](#413-空块可以简洁)）中所述。
- 换行的首要原则是：优先在更高的语法级别断行（[在哪里断行](#451-在哪里断行)）。
- 非 ASCII 字符允许在字符串字面量、注释和 JSDoc 中使用，事实上当它们使代码比等效的 Unicode 转义更容易阅读时推荐使用（[非 ASCII 字符](#233-非-ascii-字符)）。

## 9.3 风格相关工具

以下工具存在以支持 Google 风格的各个方面。

### 9.3.1 Closure Compiler

此程序执行类型检查和其他检查、优化和其他转换（如将代码降低到 ECMAScript 5）。

### 9.3.2 `clang-format`

此程序将 JavaScript 源代码重新格式化为 Google 风格，并遵循许多非必需但经常提高可读性的格式化实践。`clang-format` 产生的输出符合风格指南。

`clang-format` 不是必需的。作者可以更改其输出，审查者可以要求进行此类更改；争端以通常的方式解决。但是，子树可以选择在本地选择启用此类强制执行。

### 9.3.3 Closure 编译器 linter

此程序检查各种失误和反模式。

### 9.3.4 一致性框架

JS 一致性框架是 Closure Compiler 的一部分工具，为开发者提供了一种简单的方式来指定一组额外的检查，以在标准检查之上对其代码库运行。一致性检查可以，例如，禁止访问某些属性，或调用某些函数，或缺少类型信息（unknowns）。

这些规则通常用于强制执行关键限制（如定义全局变量，这可能会破坏代码库）和安全模式（如使用 `eval` 或分配给 `innerHTML`），或更松散地用于提高代码质量。

有关更多信息，请参阅 [JS 一致性框架](https://github.com/google/closure-compiler/wiki/JS-Conformance-Framework)的官方文档。

## 9.4 遗留平台的例外

### 9.4.1 概述

本节描述当现代 ECMAScript 语法对代码作者不可用时要遵循的例外和额外规则。当现代 ECMAScript 语法不可能时，需要对推荐风格进行例外，概述如下：

- 允许使用 `var` 声明
- 允许使用 `arguments`
- 允许没有默认值的可选参数

### 9.4.2 使用 `var`

#### 9.4.2.1 `var` 声明**不**是块作用域的

`var` 声明的作用域是最近的包含函数、脚本或模块的开头，这可能导致意外行为，特别是引用循环内 `var` 声明的函数闭包。以下代码给出了一个示例：

```javascript
// 错误示例
for (var i = 0; i < 3; ++i) {
  var iteration = i;
  setTimeout(function() { console.log(iteration); }, i*1000);
}

// 输出 2, 2, 2 -- 不是 0, 1, 2
// 因为 `iteration` 是函数作用域的，不是循环本地的。
```

#### 9.4.2.2 尽可能靠近首次使用处声明变量

即使 `var` 声明的作用域是包含函数的开头，`var` 声明也应尽可能靠近其首次使用处，以提高可读性。但是，如果变量在块外部被引用，不要将 `var` 声明放在块内。例如：

```javascript
function sillyFunction() {
  var count = 0;
  for (var x in y) {
    // "count" 可以在这里声明，但不要这样做。
    count++;
  }
  console.log(count + ' items in y');
}
```

#### 9.4.2.3 对常量变量使用 @const

对于全局声明，如果 `const` 关键字可用，请改用 `@const` 注解 `var` 声明（这对局部变量是可选的）。

### 9.4.3 不要使用块作用域函数声明

不要这样做：

```javascript
if (x) {
  function foo() {}
}
```

虽然 ECMAScript 6 之前实现的大多数 JavaScript VM 支持块内的函数声明，但它没有被标准化。实现彼此不一致，也与现在标准化的 ECMAScript 块作用域函数声明行为不一致。ECMAScript 5 标准及之前只允许在脚本或函数的根语句列表中进行函数声明，并在严格模式下明确禁止它们在块作用域中。

要获得一致的行为，请改用用函数表达式初始化的 `var` 来在块内定义函数：

```javascript
if (x) {
  var foo = function() {};
}
```

### 9.4.4 使用 `goog.provide`/`goog.require` 进行依赖管理

#### 9.4.4.1 摘要

**警告：`goog.provide` 依赖管理已弃用。** 所有新文件，即使在对旧文件使用 `goog.provide` 的项目中，也应使用 [`goog.module`](#33-googmodule-语句)。以下规则仅适用于预先存在的 `goog.provide` 文件。

- 首先放置所有 `goog.provide`，其次放置 `goog.require`。用空行分隔 provide 和 require。
- 按字母顺序排序条目（大写优先）。
- 不要换行 `goog.provide` 和 `goog.require` 语句。必要时超过 80 列。
- 只提供顶层符号。

`goog.provide` 语句应分组在一起并放在首位。所有 `goog.require` 语句应跟在后面。两个列表应用空行分隔。

类似于其他语言中的导入语句，`goog.provide` 和 `goog.require` 语句应写在一行中，即使它们超过 80 列行长度限制。

行应按字母顺序排序，大写字母优先：

```javascript
goog.provide('namespace.MyClass');
goog.provide('namespace.helperFoo');

goog.require('an.extremelyLongNamespace.thatSomeoneThought.wouldBeNice.andNowItIsLonger.Than80Columns');
goog.require('goog.dom');
goog.require('goog.dom.TagName');
goog.require('goog.dom.classes');
goog.require('goog.dominoes');
```

在类上定义的所有成员应在同一文件中。只有顶层类应在包含在同一类上定义的多个成员的文件中提供（例如枚举、内部类等）。

这样做：

```javascript
goog.provide('namespace.MyClass');
```

不要这样做：

```javascript
goog.provide('namespace.MyClass');
goog.provide('namespace.MyClass.CONSTANT');
goog.provide('namespace.MyClass.Enum');
goog.provide('namespace.MyClass.InnerClass');
goog.provide('namespace.MyClass.TypeDef');
goog.provide('namespace.MyClass.staticMethod');
```

命名空间上的成员也可以被提供：

```javascript
goog.provide('foo.bar');
goog.provide('foo.bar.CONSTANT');
goog.provide('foo.bar.method');
```

#### 9.4.4.2 使用 `goog.scope` 别名

**警告：`goog.scope` 已弃用。** 新文件不应使用 `goog.scope`，即使在已有 `goog.scope` 使用的项目中也是如此。

`goog.scope` 可用于缩短使用 `goog.provide`/`goog.require` 依赖管理的代码中对命名空间符号的引用。

每个文件只能添加一个 `goog.scope` 调用。始终将其放在全局作用域中。

开头的 `goog.scope(function() {` 调用必须前面正好有一个空行，并跟在任何 `goog.provide` 语句、`goog.require` 语句或顶层注释之后。调用必须在文件的最后一行关闭。将 `// goog.scope` 附加到作用域的闭合语句。用两个空格将注释与分号分开。

类似于 C++ 命名空间，不要在 `goog.scope` 声明下缩进。相反，从第 0 列继续。

只为不会被重新分配给另一个对象的名称创建别名（例如大多数构造函数、枚举和命名空间）。不要这样做（参见下面如何为构造函数创建别名）：

```javascript
// 错误示例
goog.scope(function() {
var Button = goog.ui.Button;

Button = function() { ... };
...
```

名称必须与其别名的全局的最后一个属性相同。

```javascript
goog.provide('my.module.SomeType');

goog.require('goog.dom');
goog.require('goog.ui.Button');

goog.scope(function() {
var Button = goog.ui.Button;
var dom = goog.dom;

// 在构造函数声明之后为新类型创建别名。
my.module.SomeType = function() { ... };
var SomeType = my.module.SomeType;

// 像往常一样在 prototype 上声明方法：
SomeType.prototype.findButton = function() {
  // Button 如上面别名的。
  this.button = new Button(dom.getElement('my-button'));
};
...
});  // goog.scope
```

#### 9.4.4.3 `goog.forwardDeclare`

优先使用 `goog.requireType` 而不是 `goog.forwardDeclare` 来打破同一库中文件之间的循环依赖。与 `goog.require` 不同，`goog.requireType` 语句允许在定义之前导入命名空间。

`goog.forwardDeclare` 语句必须遵循与 `goog.require` 和 `goog.requireType` 相同的风格规则。`goog.forwardDeclare`、`goog.require` 和 `goog.requireType` 语句的整个块按字母顺序排序。

`goog.forwardDeclare` 在遗留代码中用于打破*跨库边界*的循环引用。然而，这种模式构建工具支持不佳，不应使用。代码应被组织以避免跨库的循环依赖（通过拆分/合并库）。

#### 9.4.4.4 `goog.module.get(name)`

如果 `goog.provide` 文件依赖于 `goog.module` 文件，`goog.provide` 文件通常无法通过全局名称引用模块的导出。相反，除了 `goog.require()` 模块外，`goog.provide` 文件必须通过调用 `goog.module.get('module.name')` 来获取模块的导出对象。

注意：仅调用 `goog.module.get('module.name')` 不会创建代码对模块的构建时依赖。`goog.require` 是构建依赖所必需的。

#### 9.4.4.5 `goog.module.declareLegacyNamespace()`

**警告：`goog.module.declareLegacyNamespace` 仅用于过渡用途。**

`goog.module.declareLegacyNamespace` 仅在将 JavaScript 文件及其使用者从 `goog.provide` 迁移到 `goog.module` 时使用。将您的 [`goog.module`](#33-googmodule-语句) 的使用者更新为他们自己使用 `goog.module`。尽可能删除对 `goog.module.declareLegacyNamespace` 的调用。

如果您无法很快将遗留命名空间的使用者从 `goog.provide` 更新到 `goog.module`，请将文件的内容包装在对 `goog.scope` 的调用中，使用 `goog.module.get` 导入遗留命名空间——然后删除 `goog.module` 中对 `goog.module.declareLegacyNamespace` 的调用。

在 `goog.module(name)` 内调用 `goog.module.declareLegacyNamespace()` 将把模块的命名空间声明为全局名称，就像 `goog.provide()` 调用一样。这允许非 `goog.module` 命名空间访问模块的导出，而无需调用 `goog.module.get(name)`。
