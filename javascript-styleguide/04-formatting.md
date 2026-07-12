---
title: "4 格式化"
category: "JavaScript"
tags: [Google, Style Guide, JavaScript, Formatting, Indentation, Whitespace]
---

# 4 格式化

**术语说明**：*类块构造*指的是类、函数、方法或大括号分隔的代码块的主体。请注意，根据[数组字面量](#52-数组字面量)和[对象字面量](#53-对象字面量)，任何数组或对象字面量都可以选择性地被视为类块构造。

**提示**：使用 `clang-format`。JavaScript 社区已投入精力确保 clang-format 在 JavaScript 文件上"做正确的事"。`clang-format` 与多个流行编辑器集成。

## 4.1 大括号

### 4.1.1 所有控制结构都使用大括号

所有控制结构（即 `if`、`else`、`for`、`do`、`while` 以及任何其他控制结构）都需要大括号，即使主体只包含单个语句。非空块的第一条语句必须在自己的行上开始。

不允许：

```javascript
if (someVeryLongCondition())
  doSomething();

for (let i = 0; i < foo.length; i++) bar(foo[i]);
```

**例外**：一个简单的 if 语句，如果可以完全放在一行中而不需要换行（并且没有 else），可以在没有大括号的情况下保持在一行中，如果这能提高可读性。这是控制结构可以省略大括号和换行的唯一情况。

```javascript
if (shortCondition()) foo();
```

### 4.1.2 非空块：K&R 风格

大括号遵循 Kernighan 和 Ritchie 风格（"埃及括号"）用于*非空*块和类块构造：

- 开括号前不换行。
- 开括号后换行。
- 闭括号前换行。
- 闭括号后换行*如果*该大括号终止语句或函数体、类语句或类方法。具体来说，如果后面跟着 `else`、`catch`、`while`、逗号、分号或右括号，则*不*换行。

示例：

```javascript
class InnerClass {
  constructor() {}

  /** @param {number} foo */
  method(foo) {
    if (condition(foo)) {
      try {
        // 注意：这可能会失败。
        something();
      } catch (err) {
        recover();
      }
    }
  }
}
```

### 4.1.3 空块：可以简洁

空块或类块构造*可以*在打开后立即关闭，中间没有字符、空格或换行（即 `{}`），**除非**它是*多块语句*的一部分（直接包含多个块的语句：`if`/`else` 或 `try`/`catch`/`finally`）。

示例：

```javascript
function doNothing() {}
```

不允许：

```javascript
if (condition) {
  // …
} else if (otherCondition) {} else {
  // …
}

try {
  // …
} catch (e) {}
```

## 4.2 块缩进：+2 空格

每次打开新的块或类块构造时，缩进增加两个空格。当块结束时，缩进返回到之前的缩进级别。缩进级别适用于整个块中的代码和注释。

### 4.2.1 数组字面量：可选的"类块"

任何数组字面量都可以选择性地格式化为"类块构造"。例如，以下都是有效的（**不是**详尽列表）：

```javascript
const a = [
  0,
  1,
  2,
];

const b =
    [0, 1, 2];
```

```javascript
const c = [0, 1, 2];

someMethod(foo, [
  0, 1, 2,
], bar);
```

允许其他组合，特别是当强调元素之间的语义分组时，但不应仅用于减少较大型数组的垂直大小。

### 4.2.2 对象字面量：可选的"类块"

任何对象字面量都可以选择性地格式化为"类块构造"。相同的示例适用于[数组字面量](#421-数组字面量可选的类块)。例如，以下都是有效的（**不是**详尽列表）：

```javascript
const a = {
  a: 0,
  b: 1,
};

const b =
    {a: 0, b: 1};
```

```javascript
const c = {a: 0, b: 1};

someMethod(foo, {
  a: 0, b: 1,
}, bar);
```

### 4.2.3 类字面量

类字面量（无论是声明还是表达式）按块缩进。不要在方法后面或类*声明*的闭大括号后面添加分号（包含类*表达式*的语句——如赋值——仍以分号终止）。对于继承，`extends` 关键字就足够了，除非超类是模板化的。模板化类型的子类必须在 `@extends` JSDoc 注解中显式指定模板类型，即使只是传递相同的模板名称。

示例：

```javascript
/** @template T */
class Foo {
  /** @param {T} x */
  constructor(x) {
    /** @type {T} */
    this.x = x;
  }
}

/** @extends {Foo<number>} */
class Bar extends Foo {
  constructor() {
    super(42);
  }
}

exports.Baz = class extends Bar {
  /** @return {number} */
  method() {
    return this.x;
  }
};
```

```javascript
// 错误：不必要的 @extends
/** @extends {Bar} */
exports.Baz = class extends Bar {
  /** @return {number} */
  method() {
    return this.x;
  }
};
```

### 4.2.4 函数表达式

在函数调用的参数列表中声明匿名函数时，函数体比前面的缩进深度多缩进两个空格。

示例：

```javascript
prefix.something.reallyLongFunctionName('whatever', (a1, a2) => {
  // 相对于上面 'prefix' 语句的缩进深度，函数体缩进 +2
  if (a1.equals(a2)) {
    someOtherLongFunctionName(a1);
  } else {
    andNowForSomethingCompletelyDifferent(a2.parrot);
  }
});

some.reallyLongFunctionCall(arg1, arg2, arg3)
    .thatsWrapped()
    .then((result) => {
      // 相对于 '.then()' 调用的缩进深度，函数体缩进 +2
      if (result) {
        result.use();
      }
    });
```

### 4.2.5 Switch 语句

与任何其他块一样，switch 块的内容缩进 +2。

在 switch 标签之后，出现换行，缩进级别增加 +2，就像打开了一个块一样。如果词法作用域需要，可以使用显式块。以下 switch 标签返回到之前的缩进级别，就像关闭了一个块一样。

`break` 和后面的 case 之间可以选择空行。

示例：

```javascript
switch (animal) {
  case Animal.BANDERSNATCH:
    handleBandersnatch();
    break;

  case Animal.JABBERWOCK:
    handleJabberwock();
    break;

  default:
    throw new Error('Unknown animal');
}
```

## 4.3 语句

### 4.3.1 每行一条语句

每条语句后面跟一个换行。

### 4.3.2 分号是必需的

每条语句必须以分号终止。禁止依赖自动分号插入。

## 4.4 行宽限制：80

JavaScript 代码的行宽限制为 80 个字符。除下面注明的情况外，任何超过此限制的行都必须换行，如[换行](#45-换行)中所述。

**例外**：

1. `goog.module`、`goog.require` 和 `goog.requireType` 语句
2. ES 模块 `import` 和 `export from` 语句
3. 遵守行宽限制不可能或会阻碍可发现性的行。示例包括：
   - 应在源代码中可点击的长 URL
   - 旨在复制粘贴的 shell 命令
   - 可能需要完整复制或搜索的长字符串字面量（例如长文件路径）

## 4.5 换行

**术语说明**：*换行*是将一段代码分成多行以遵守行宽限制，而该段代码原本可以合法地放在一行中。

没有全面的、确定性的公式来显示在每种情况下*确切*如何换行。通常有几种有效的方式来换行同一段代码。

注意：虽然换行的典型原因是避免超出行宽限制，但即使实际上适合行宽限制的代码也可以由作者自行决定换行。

**提示**：提取方法或局部变量可能解决问题而无需换行。

### 4.5.1 在哪里断行

换行的首要原则是：优先在**更高的语法级别**断行。

推荐：

```javascript
currentEstimate =
    calc(currentEstimate + x * currentEstimate) /
        2.0;
```

不推荐：

```javascript
currentEstimate = calc(currentEstimate + x *
    currentEstimate) / 2.0;
```

在前面的示例中，语法级别从高到低依次为：赋值、除法、函数调用、参数、数字常量。

运算符换行如下：

1. 当在运算符处断行时，断点在符号之后。（请注意，这与 Google Java 风格中的做法不同。）
   - 这不适用于"点"（`.`），它实际上不是运算符。
2. 方法或构造函数名称保持附着在后面的开括号（`(`）上。
3. 逗号（`,`）保持附着在前面的标记上。
4. 永远不要在 return 和返回值之间添加换行，因为这会改变代码的含义。
5. 带有类型名称的 JSDoc 注解在 `{` 之后断行。这是必要的，因为带有可选类型（@const、@private、@param 等）的注解不会扫描下一行。

> 注意：换行的主要目标是拥有清晰的代码，而不一定是用最少行数的代码。

### 4.5.2 续行缩进至少 +4 空格

换行时，第一行之后的每一行（每个*续行*）从原始行缩进至少 +4，除非它属于块缩进的规则。

当有多个续行时，缩进可以根据需要变化超过 +4。通常，更深层次语法级别的续行缩进更大的 4 的倍数，两行使用相同的缩进级别当且仅当它们以语法上并行的元素开始。

[水平对齐](#463-水平对齐不推荐)讨论了不推荐的做法，即使用可变数量的空格将某些标记与前面的行对齐。

## 4.6 空白

### 4.6.1 垂直空白

单个空行出现在：

1. 类或对象字面量中连续方法之间
   - 例外：对象字面量中两个连续属性定义之间（它们之间没有其他代码）的空行是可选的。这些空行用于创建字段的*逻辑分组*。
2. 在方法体内，谨慎使用以创建语句的*逻辑分组*。函数体开头或结尾的空行是不允许的。
3. *可选地*在类或对象字面量中第一个方法之前或最后一个方法之后（既不鼓励也不阻止）。
4. 本文档其他部分要求的地方。

*多个*连续空行是允许的，但永远不需要（也不鼓励）。

### 4.6.2 水平空白

水平空白的使用取决于位置，分为三大类：*前导*（行首）、*尾随*（行尾）和*内部*。前导空白（即缩进）在其他地方讨论。尾随空白是禁止的。

除了语言或其他风格规则要求的地方，以及字面量、注释和 JSDoc 之外，单个内部 ASCII 空格也**仅**出现在以下位置：

1. 将任何保留字（如 `if`、`for` 或 `catch`）（`function` 和 `super` 除外）与该行上后面的开括号（`(`）分隔开。
2. 将任何保留字（如 `else` 或 `catch`）与该行上前面的闭大括号（`}`）分隔开。
3. 在任何开大括号（`{`）之前，有两个例外：
   - 在作为函数第一个参数或数组字面量第一个元素的对象字面量之前（例如 `foo({a: [{c: d}]})`）。
   - 在模板展开中，因为语言禁止（例如有效：`` `ab${1 + 2}cd` ``，无效：`` `xy$ {3}z` ``）。
4. 在任何二元或三元运算符的两侧。
5. 在逗号（`,`）或分号（`;`）之后。请注意，这些字符之前*永远不*允许有空格。
6. 在对象字面量中的冒号（`:``）之后。
7. 在开始行尾注释的双斜杠（`//`）的两侧。这里允许多个空格，但不是必需的。
8. 在开块注释字符之后和闭字符的两侧（例如用于简短类型声明、强制转换和参数名注释：`this.foo = /** @type {number} */ (bar)`；或 `function(/** string */ foo) {`；或 `baz(/* buzz= */ true)`）。

### 4.6.3 水平对齐：不推荐

**术语说明**：*水平对齐*是在代码中添加可变数量的额外空格的做法，目的是使某些标记直接出现在前面行中某些其他标记的下方。

此做法是允许的，但 Google 风格**通常不推荐**。甚至不需要*维护*已经使用水平对齐的地方。

以下是没有对齐的示例，然后是有对齐的示例。两者都是允许的，但后者不推荐：

```javascript
{
  tiny: 42, // 这很好
  longer: 435, // 这也是
};

{
  tiny:   42,  // 允许，但未来的编辑
  longer: 435, // 可能会使其不对齐
};
```

**提示**：对齐可以提高可读性，但它会给未来的维护带来问题。考虑未来只需要修改一行的更改。这个更改可能会使以前令人愉悦的格式变得混乱，这是允许的。更常见的是，它会促使编码者（也许是您）也调整附近行的空白，可能触发一系列级联的重新格式化。那一行更改现在有了"爆炸半径"。这在最坏的情况下可能导致无意义的忙碌工作，但在最好的情况下它仍然会破坏版本历史信息，减慢审查速度并加剧合并冲突。

### 4.6.4 函数参数

优先将所有函数参数与函数名放在同一行。如果这样做会超过 80 列限制，参数必须以可读的方式换行。为了节省空间，您可以换行到尽可能接近 80，或者将每个参数放在自己的行上以提高可读性。缩进应为四个空格。允许对齐到括号，但不推荐。以下是参数换行最常见的模式：

```javascript
// 参数从新行开始，缩进四个空格。当参数不适合与函数名（或关键字
// "function"）在同一行但完全适合第二行时推荐。适用于非常长的
// 函数名，在重命名时无需重新缩进，节省空间。
doSomething(
    descriptiveArgumentOne, descriptiveArgumentTwo, descriptiveArgumentThree) {
  // …
}

// 如果参数列表更长，在 80 处换行。使用更少的垂直空间，
// 但违反矩形规则，因此不推荐。
doSomething(veryDescriptiveArgumentNumberOne, veryDescriptiveArgumentTwo,
    tableModelEventHandlerProxy, artichokeDescriptorAdapterIterator) {
  // …
}

// 四个空格，每行一个参数。适用于长函数名，
// 在重命名时存活，并强调每个参数。
doSomething(
    veryDescriptiveArgumentNumberOne,
    veryDescriptiveArgumentTwo,
    tableModelEventHandlerProxy,
    artichokeDescriptorAdapterIterator) {
  // …
}
```

## 4.7 分组括号：推荐

只有当作者和审查者一致认为没有合理的机会代码会被误解，且它们也不会使代码更容易阅读时，才可以省略可选的分组括号。假设每个读者都记住了整个运算符优先级表是*不*合理的。

不要在 `delete`、`typeof`、`void`、`return`、`throw`、`case`、`in`、`of` 或 `yield` 之后的整个表达式周围使用不必要的括号。

类型转换需要括号：`/** @type {!Foo} */ (foo)`。

## 4.8 注释

本节讨论*实现注释*。JSDoc 在 [JSDoc](#7-jsdoc) 中单独讨论。

### 4.8.1 块注释风格

块注释与周围代码缩进相同。它们可以是 `/* ... */` 或 `//` 风格。对于多行 `/* ... */` 注释，后续行必须以 `*` 开头，与前一行的 `*` 对齐，以便在没有额外上下文的情况下使注释明显。

```javascript
/*
 * 这是
 * 可以的。

 // 这也是
 // 可以的。

/* 这也是可以的。 */
```

注释不用星号或其他字符绘制的框包围。

不要将 JSDoc（`/** ... */`）用于实现注释。

### 4.8.2 参数名注释

当值和方法名称不能充分传达含义，并且重构方法使其更清晰不可行时，应使用"参数名"注释。它们的首选格式是在值之前带有 `=`：

```javascript
someFunction(obviousParam, /* shouldRender= */ true, /* name= */ 'hello');
```

为了与周围代码保持一致，您可以将它们放在值之后，不带 `=`：

```javascript
someFunction(obviousParam, true /* shouldRender */, 'hello' /* name */);
```
