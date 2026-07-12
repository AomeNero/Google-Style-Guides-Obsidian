---
title: "语言特性：类和函数"
category: "TypeScript"
tags: [Google, Style Guide, TypeScript, Classes, Functions, Methods]
---

# 类

## 类声明

类声明**禁止**以分号结尾：

```typescript
class Foo {
}
```

```typescript
class Foo {
}; // 不必要的分号
```

相反，包含类表达式的语句**必须**以分号结尾：

```typescript
export const Baz = class extends Bar {
  method(): number {
    return this.x;
  }
}; // 这里需要分号，因为这是语句，不是声明
```

```typescript
exports const Baz = class extends Bar {
  method(): number {
    return this.x;
  }
}
```

在类声明大括号与其他类内容之间是否使用空行既不鼓励也不禁止：

```typescript
// 大括号周围没有空格 - 没问题。
class Baz {
  method(): number {
    return this.x;
  }
}

// 两个大括号周围都有一个空格 - 也可以。
class Foo {

  method(): number {
    return this.x;
  }

}
```

## 类方法声明

类方法声明**禁止**使用分号分隔各个方法声明：

```typescript
class Foo {
  doThing() {
    console.log("A");
  }
}
```

```typescript
class Foo {
  doThing() {
    console.log("A");
  }; // <-- 不必要
}
```

方法声明应与周围的代码用一个空行分隔：

```typescript
class Foo {
  doThing() {
    console.log("A");
  }

  getOtherThing(): number {
    return 4;
  }
}
```

```typescript
class Foo {
  doThing() {
    console.log("A");
  }
  getOtherThing(): number {
    return 4;
  }
}
```

### 覆盖 toString

**可以**覆盖 `toString` 方法，但**必须**始终成功且**禁止**有可见的副作用。

提示：特别注意不要从 toString 中调用其他方法，因为异常条件可能导致无限循环。

## 静态方法

### 避免私有静态方法

在不影响可读性的情况下，优先使用模块本地函数而不是私有静态方法。

### 不要依赖动态分派

代码**不应该**依赖静态方法的动态分派。静态方法**应该**只在定义它的基类本身上调用。静态方法**不应该**在包含动态实例的变量上调用（该实例可能是构造函数或子类构造函数），如果这样做**必须**使用 `@nocollapse` 定义，**禁止**在未定义该方法的子类上调用。

禁止：

```typescript
// 以下示例的上下文（此类本身没问题）
class Base {
  /** @nocollapse */ static foo() {}
}
class Sub extends Base {}

// 不鼓励：不要动态调用静态方法
function callFoo(cls: typeof Base) {
  cls.foo();
}

// 禁止：不要在未定义静态方法的子类上调用
Sub.foo();

// 禁止：不要在静态方法中访问 this
class MyClass {
  static foo() {
    return this.staticField;
  }
}
MyClass.staticField = 1;
```

### 避免静态 this 引用

代码**禁止**在静态上下文中使用 `this`。

JavaScript 允许通过 `this` 访问静态字段。与其他语言不同，静态字段也会被继承。

```typescript
class ShoeStore {
  static storage: Storage = ...;

  static isAvailable(s: Shoe) {
    // 不好：不要在静态方法中使用 `this`。
    return this.storage.has(s.id);
  }
}

class EmptyShoeStore extends ShoeStore {
  static storage: Storage = EMPTY_STORE;  // 覆盖 ShoeStore 的 storage
}
```

#### 为什么？

这段代码通常令人惊讶：作者可能不会期望静态字段可以通过 this 指针访问，并且可能会惊讶地发现它们可以被覆盖 - 这个特性并不常用。

这段代码还鼓励了一种反模式，即拥有大量静态状态，这会导致可测试性问题。

## 构造函数

构造函数调用**必须**使用括号，即使没有传递参数：

```typescript
const x = new Foo;
```

```typescript
const x = new Foo();
```

省略括号可能导致微妙的错误。这两行不等价：

```typescript
new Foo().Bar();
new Foo.Bar();
```

不需要提供空构造函数或简单委托给父类的构造函数，因为 ES2015 在未指定时提供默认类构造函数。但是，具有参数属性、可见性修饰符或参数装饰器的构造函数**不应该**省略，即使构造函数体为空。

```typescript
class UnnecessaryConstructor {
  constructor() {}
}
```

```typescript
class UnnecessaryConstructorOverride extends Base {
    constructor(value: number) {
      super(value);
    }
}
```

```typescript
class DefaultConstructor {
}

class ParameterProperties {
  constructor(private myService) {}
}

class ParameterDecorators {
  constructor(@SideEffectDecorator myService) {}
}

class NoInstantiation {
  private constructor() {}
}
```

构造函数应与周围的代码上下各用一个空行分隔：

```typescript
class Foo {
  myField = 10;

  constructor(private readonly ctorParam) {}

  doThing() {
    console.log(ctorParam.getThing() + myField);
  }
}
```

```typescript
class Foo {
  myField = 10;
  constructor(private readonly ctorParam) {}
  doThing() {
    console.log(ctorParam.getThing() + myField);
  }
}
```

## 类成员

### 不使用 #private 字段

**禁止**使用私有字段（也称为私有标识符）：

```typescript
class Clazz {
  #ident = 1;
}
```

相反，使用 TypeScript 的可见性注释：

```typescript
class Clazz {
  private ident = 1;
}
```

#### 为什么？

私有标识符在 TypeScript 降级时会导致显著的代码大小和性能回退，并且在 ES2015 之前不受支持。它们只能降级到 ES2015，不能更低。同时，当使用静态类型检查来强制可见性时，它们不会提供实质性的好处。

### 使用 readonly

标记在构造函数之外从未重新赋值的属性为 `readonly` 修饰符（这些不需要深度不可变）。

### 参数属性

与其将明显的初始化器传递给类成员，不如使用 TypeScript [parameter property](https://www.typescriptlang.org/docs/handbook/2/classes.html#parameter-properties)。

```typescript
class Foo {
  private readonly barService: BarService;

  constructor(barService: BarService) {
    this.barService = barService;
  }
}
```

```typescript
class Foo {
  constructor(private readonly barService: BarService) {}
}
```

如果参数属性需要文档，请使用 `@param` JSDoc 标签。

### 字段初始化器

如果类成员不是参数，请在声明时初始化它，这有时可以让您完全省略构造函数。

```typescript
class Foo {
  private readonly userList: string[];

  constructor() {
    this.userList = [];
  }
}
```

```typescript
class Foo {
  private readonly userList: string[] = [];
}
```

提示：构造函数完成后，**禁止**向实例添加或删除属性，因为这会严重阻碍 VM 优化类的"形状"的能力。稍后可能填充的可选字段应显式初始化为 `undefined`，以防止后续形状更改。

### 在类词法作用域外使用的属性

从包含类的词法作用域外部使用的属性（例如 Angular 组件模板中使用的属性）**禁止**使用 `private` 可见性，因为它们在包含类的词法作用域外部使用。

根据属性情况使用 `protected` 或 `public`。Angular 和 AngularJS 模板属性应使用 `protected`，但 Polymer 应使用 `public`。

TypeScript 代码**禁止**使用 `obj['foo']` 绕过属性的可见性。

#### 为什么？

当属性是 `private` 时，您正在向自动化系统和人类声明属性访问仅限于声明类的方法，他们将依赖于此。例如，未使用代码检查将标记似乎未使用的私有属性，即使其他文件设法绕过了可见性限制。

虽然 `obj['foo']` 看起来可以在 TypeScript 编译器中绕过可见性，但这种模式可以通过重新排列构建规则来打破，并且也违反了优化兼容性。

### Getter 和 Setter

类成员的 getter 和 setter（也称为访问器）**可以**使用。getter 方法**必须**是 [pure function](https://en.wikipedia.org/wiki/Pure_function)（即结果一致且无副作用：getter **禁止**更改可观察状态）。它们也可用作限制内部或冗长实现细节可见性的手段（如下所示）。

```typescript
class Foo {
  constructor(private readonly someService: SomeService) {}

  get someMember(): string {
    return this.someService.someVariable;
  }

  set someMember(newValue: string) {
    this.someService.someVariable = newValue;
  }
}
```

```typescript
class Foo {
  nextId = 0;
  get next() {
    return this.nextId++; // 不好：getter 更改可观察状态
  }
}
```

如果访问器用于隐藏类属性，隐藏的属性**可以**以任何完整单词为前缀或后缀，如 `internal` 或 `wrapped`。使用这些私有属性时，尽可能通过访问器访问值。属性的至少一个访问器**必须**是非平凡的：**禁止**仅为隐藏属性而定义"直通"访问器。相反，将属性公开（或考虑将其设为 `readonly` 而不是只定义没有 setter 的 getter）。

```typescript
class Foo {
  private wrappedBar = '';
  get bar() {
    return this.wrappedBar || 'bar';
  }

  set bar(wrapped: string) {
    this.wrappedBar = wrapped.trim();
  }
}
```

```typescript
class Bar {
  private barInternal = '';
  // 这些访问器都没有逻辑，所以只需将 bar 设为公开。
  get bar() {
    return this.barInternal;
  }

  set bar(value: string) {
    this.barInternal = value;
  }
}
```

getter 和 setter **禁止**使用 `Object.defineProperty` 定义，因为这会干扰属性重命名。

### 计算属性

计算属性只能在类中使用，当属性是 symbol 时。字典风格的属性（即带引号或计算的非 symbol 键）是不允许的（参见[不混合键类型的原理](#features-objects-mixing-keys)）。对于任何逻辑上可迭代的类，应定义 `[Symbol.iterator]` 方法。除此之外，应谨慎使用 `Symbol`。

提示：小心使用任何其他内置符号（例如 `Symbol.isConcatSpreadable`），因为编译器不会填充它们，因此在较旧的浏览器中无法工作。

## 可见性

限制属性、方法和整个类型的可见性有助于保持代码解耦。

- 尽可能限制符号可见性。
- 考虑将私有方法转换为同一文件中但在任何类外部的非导出函数，并将私有属性移动到单独的非导出类中。
- TypeScript 符号默认是公开的。**禁止**使用 `public` 修饰符，除非在构造函数中声明非只读公共参数属性时。

```typescript
class Foo {
  public bar = new Bar();  // 不好：不需要 public 修饰符

  constructor(public readonly baz: Baz) {}  // 不好：readonly 意味着它是默认为 public 的属性
}
```

```typescript
class Foo {
  bar = new Bar();  // 好：不需要 public 修饰符

  constructor(public baz: Baz) {}  // 允许 public 修饰符
}
```

另请参阅[导出可见性](03-source-file-structure.md#导出可见性)。

## 禁止的类模式

### 不要直接操作 prototype

`class` 关键字允许比定义 `prototype` 属性更清晰、更易读的类定义。普通实现代码没有理由操作这些对象。**明确禁止** mixin 和修改内置对象的原型。

**例外**：框架代码（如 Polymer 或 Angular）可能需要使用 `prototype`，并且不应诉诸更糟糕的解决方法来避免这样做。

---

# 函数

## 术语

有许多不同类型的函数，它们之间有细微的区别。本指南使用以下术语，与 [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions) 一致：

- **函数声明**：使用 `function` 关键字的声明（即不是表达式）
- **函数表达式**：表达式，通常用于赋值或作为参数传递，使用 `function` 关键字
- **箭头函数**：使用 `=>` 语法的表达式
- **块体**：带大括号的箭头函数的右侧
- **简洁体**：不带大括号的箭头函数的右侧

本节不涵盖方法和类/构造函数。

## 优先使用函数声明

定义命名函数时，优先使用函数声明而不是箭头函数或函数表达式。

```typescript
function foo() {
  return 42;
}
```

```typescript
const foo = () => 42;
```

**可以**使用箭头函数，例如当需要显式类型注释时。

```typescript
interface SearchFunction {
  (source: string, subString: string): boolean;
}

const fooSearch: SearchFunction = (source, subString) => { ... };
```

## 嵌套函数

嵌套在其他方法或函数中的函数**可以**根据情况使用函数声明或箭头函数。特别是在方法体中，优先使用箭头函数，因为它们可以访问外部的 `this`。

## 不要使用函数表达式

**禁止**使用函数表达式。改用箭头函数。

```typescript
bar(() => { this.doSomething(); })
```

```typescript
bar(function() { ... })
```

**例外**：函数表达式**仅在**代码需要动态重新绑定 `this` 时**可以**使用（但这是[不鼓励的](#rebinding-this)），或用于生成器函数（它们没有箭头语法）。

## 箭头函数体

根据情况使用带简洁体（即表达式）或块体的箭头函数。

```typescript
// 顶层函数使用函数声明。
function someFunction() {
  // 块体没问题：
  const receipts = books.map((b: Book) => {
    const receipt = payMoney(b.price);
    recordTransaction(receipt);
    return receipt;
  });

  // 如果使用返回值，简洁体也可以：
  const longThings = myValues.filter(v => v.length > 1000).map(v => String(v));

  function payMoney(amount: number) {
    // 函数声明没问题，但禁止访问 `this`。
  }

  // 嵌套箭头函数可以赋值给 const。
  const computeTax = (amount: number) => amount * 0.12;
}
```

仅在函数的返回值实际被使用时才使用简洁体。块体确保返回类型为 `void`，并防止潜在的副作用。

```typescript
// 不好：如果函数的返回值未被使用，请使用块体。
myPromise.then(v => console.log(v));
// 不好：这通过类型检查，但返回值仍然泄漏。
let f: () => void;
f = () => 1;
```

```typescript
// 好：返回值未使用，使用块体。
myPromise.then(v => {
  console.log(v);
});
// 好：代码可以使用块来提高可读性。
const transformed = [1, 2, 3].map(v => {
  const intermediate = someComplicatedExpr(v);
  const more = acrossManyLines(intermediate);
  return worthWrapping(more);
});
// 好：显式 `void` 确保不会泄漏返回值
myPromise.then(v => void console.log(v));
```

提示：`void` 运算符可用于确保带表达式体的箭头函数在结果未使用时返回 `undefined`。

## 重新绑定 this

函数表达式和函数声明**禁止**使用 `this`，除非它们专门存在是为了重新绑定 `this` 指针。在大多数情况下，可以通过使用箭头函数或显式参数来避免重新绑定 `this`。

```typescript
function clickHandler() {
  // 不好：这个上下文中的 `this` 是什么？
  this.textContent = 'Hello';
}
// 不好：`this` 指针引用被隐式设置为 document.body。
document.body.onclick = clickHandler;
```

```typescript
// 好：从箭头函数显式引用对象。
document.body.onclick = () => { document.body.textContent = 'hello'; };
// 或者：接受显式参数
const setTextFn = (e: HTMLElement) => { e.textContent = 'hello'; };
document.body.onclick = setTextFn.bind(null, document.body);
```

优先使用箭头函数而不是其他绑定 `this` 的方法，如 `f.bind(this)`、`goog.bind(f, this)` 或 `const self = this`。

## 优先传递箭头函数作为回调

回调可能会使用意外的参数调用，这些参数可以通过类型检查但仍会导致逻辑错误。

**避免**将命名回调传递给高阶函数，除非您确定两个函数的调用签名都是稳定的。特别注意不太常用的可选参数。

```typescript
// 不好：参数未显式传递，导致意外行为
// 当可选的 `radix` 参数获得数组索引 0、1 和 2 时。
const numbers = ['11', '5', '10'].map(parseInt);
// > [11, NaN, 2];
```

相反，优先传递一个显式将参数转发给命名回调的箭头函数。

```typescript
// 好：参数显式传递给回调
const numbers = ['11', '5', '3'].map((n) => parseInt(n));
// > [11, 5, 3]

// 好：函数在本地定义，设计用作回调
function dayFilter(element: string|null|undefined) {
  return element != null && element.endsWith('day');
}

const days = ['tuesday', undefined, 'juice', 'wednesday'].filter(dayFilter);
```

## 箭头函数作为属性

类通常**不应该**包含初始化为箭头函数的属性。箭头函数属性要求调用函数理解被调用者的 `this` 已经绑定，这增加了关于 `this` 是什么的混淆，使用此类处理程序的调用站点和引用看起来是坏的（即需要非本地知识来确定它们是正确的）。代码**应该**始终使用箭头函数调用实例方法（`const handler = (x) => { this.listener(x); };`），**不应该**获取或传递实例方法的引用（~~`const handler = this.listener; handler(x);`~~）。

> 注意：在某些特定情况下，例如在模板中绑定函数时，箭头函数作为属性很有用，并创建更具可读性的代码。请自行判断此规则。另请参阅下面的[事件处理程序](#事件处理程序)部分。

```typescript
class DelayHandler {
  constructor() {
    // 问题：`this` 在回调中未保留。回调中的 `this`
    // 不会是 DelayHandler 的实例。
    setTimeout(this.patienceTracker, 5000);
  }
  private patienceTracker() {
    this.waitedPatiently = true;
  }
}
```

```typescript
// 箭头函数通常不应该是属性。
class DelayHandler {
  constructor() {
    // 不好：这段代码看起来像是忘记绑定 `this`。
    setTimeout(this.patienceTracker, 5000);
  }
  private patienceTracker = () => {
    this.waitedPatiently = true;
  }
}
```

```typescript
// 在调用时显式管理 `this`。
class DelayHandler {
  constructor() {
    // 如果可能，使用匿名函数。
    setTimeout(() => {
      this.patienceTracker();
    }, 5000);
  }
  private patienceTracker() {
    this.waitedPatiently = true;
  }
}
```

## 事件处理程序

当不需要卸载处理程序时（例如，如果事件由类本身发出），事件处理程序**可以**使用箭头函数。如果处理程序需要卸载，箭头函数属性是正确的方法，因为它们自动捕获 `this` 并提供稳定的引用来卸载。

```typescript
// 事件处理程序可以是匿名函数或箭头函数属性。
class Component {
  onAttached() {
    // 事件由此类发出，无需卸载。
    this.addEventListener('click', () => {
      this.listener();
    });
    // this.listener 是稳定的引用，我们稍后可以卸载它。
    window.addEventListener('onbeforeunload', this.listener);
  }
  onDetached() {
    // 事件由 window 发出。如果我们不卸载，this.listener 将
    // 因为它被绑定而保留对 `this` 的引用，导致内存泄漏。
    window.removeEventListener('onbeforeunload', this.listener);
  }
  // 存储在属性中的箭头函数自动绑定到 `this`。
  private listener = () => {
    confirm('Do you want to exit the page?');
  }
}
```

**禁止**在安装事件处理程序的表达式中使用 `bind`，因为它会创建无法卸载的临时引用。

```typescript
// 绑定监听器会创建阻止卸载的临时引用。
class Component {
  onAttached() {
    // 这会创建一个我们无法卸载的临时引用
    window.addEventListener('onbeforeunload', this.listener.bind(this));
  }
  onDetached() {
    // 这个 bind 创建了不同的引用，所以这行什么都不做。
    window.removeEventListener('onbeforeunload', this.listener.bind(this));
  }
  private listener() {
    confirm('Do you want to exit the page?');
  }
}
```

## 参数初始化器

可选函数参数**可以**在省略参数时使用默认初始化器。初始化器**禁止**有任何可观察的副作用。初始化器**应该**尽可能简单。

```typescript
function process(name: string, extraContext: string[] = []) {}
function activate(index = 0) {}
```

```typescript
// 不好：递增计数器的副作用
let globalCounter = 0;
function newId(index = globalCounter++) {}

// 不好：暴露共享可变状态，可能在函数调用之间引入意外耦合
class Foo {
  private readonly defaultPaths: string[];
  frobnicate(paths = defaultPaths) {}
}
```

谨慎使用默认参数。当有超过少量没有自然顺序的可选参数时，优先使用[解构](04-language-features.md#对象解构)来创建可读的 API。

## 优先使用 rest 和 spread

使用 **rest** 参数而不是访问 `arguments`。**禁止**将本地变量或参数命名为 `arguments`，这会令人困惑地遮蔽内置名称。

```typescript
function variadic(array: string[], ...numbers: number[]) {}
```

使用函数展开语法而不是 `Function.prototype.apply`。

## 格式化函数

**禁止**在函数体的开头或结尾有空行。

在函数体内**可以**谨慎地使用单个空行来创建语句的*逻辑分组*。

生成器应将 `*` 附加到 `function` 和 `yield` 关键字，如 `function* foo()` 和 `yield* iter`，而不是 ~~`function *foo()`~~ 或 ~~`yield *iter`~~。

单参数箭头函数左侧的括号是推荐的，但不是必需的。

**禁止**在 rest 或 spread 语法中的 `...` 后面放置空格。

```typescript
function myFunction(...elements: number[]) {}
myFunction(...array, ...iterable, ...generator());
```

---

**相关章节**

- [[04-language-features|语言特性（第一部分）]]
- [[05-naming|命名]]
