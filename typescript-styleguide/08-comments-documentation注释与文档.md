---
title: "注释与文档"
category: "TypeScript"
tags: [Google, Style Guide, TypeScript, Comments, Documentation, JSDoc]
---

# 注释与文档

## JSDoc 与注释

有两种类型的注释，JSDoc（`/** ... */`）和非 JSDoc 普通注释（`// ...` 或 `/* ... */`）。

- 使用 `/** JSDoc */` 注释进行文档化，即代码用户应阅读的注释。
- 使用 `// 行注释` 进行实现注释，即仅关注代码本身实现的注释。

JSDoc 注释被工具（如编辑器和文档生成器）理解，而普通注释仅用于其他人。

### 多行注释

多行注释与周围代码缩进相同级别。它们**必须**使用多个单行注释（`//` 风格），而不是块注释风格（`/* */`）。

```typescript
// 这是
// 可以的
```

```typescript
/*
 * 这应该
 * 使用多个
 * 单行注释
 */

/* 这应该使用 // */
```

**禁止**用星号或其他字符绘制的方框包围注释。

## JSDoc 一般形式

JSDoc 注释的基本格式如本示例所示：

```typescript
/**
 * 这里写多行 JSDoc 文本，
 * 正常换行。
 * @param arg 要处理的数字。
 */
function doSomething(arg: number) { … }
```

或在此单行示例中：

```typescript
/** 这个简短的 jsdoc 描述函数。 */
function doSomething(arg: number) { … }
```

如果单行注释溢出到多行，它**必须**使用带 `/**` 和 `*/` 的多行风格，各占一行。

许多工具从 JSDoc 注释中提取元数据以执行代码验证和优化。因此，这些注释**必须**格式正确。

## Markdown

JSDoc 使用 Markdown 编写，但**可以**在必要时包含 HTML。

这意味着解析 JSDoc 的工具将忽略纯文本格式，所以如果您这样做：

```typescript
/**
 * 基于三个因素计算权重：
 *   发送的项目
 *   接收的项目
 *   最后时间戳
 */
```

它将被渲染为：

```
Computes weight based on three factors: items sent items received last timestamp
```

相反，编写 Markdown 列表：

```typescript
/**
 * 基于三个因素计算权重：
 *
 * - 发送的项目
 * - 接收的项目
 * - 最后时间戳
 */
```

## JSDoc 标签

Google 风格允许 JSDoc 标签的子集。大多数标签**必须**占据自己的行，标签位于行的开头。

```typescript
/**
 * "param" 标签必须占据自己的行，不能合并。
 * @param left 左参数的描述。
 * @param right 右参数的描述。
 */
function add(left: number, right: number) { ... }
```

```typescript
/**
 * "param" 标签必须占据自己的行，不能合并。
 * @param left @param right
 */
function add(left: number, right: number) { ... }
```

## 换行

换行的块标签缩进四个空格。换行的描述文本**可以**与前几行的描述对齐，但不鼓励这种水平对齐。

```typescript
/**
 * 说明长参数/返回描述的换行。
 * @param foo 这是一个具有特别长描述的参数，就是
 *     不能放在一行上。
 * @return 这返回一些具有冗长描述的内容，太长不能放在
 *     一行上。
 */
exports.method = function(foo) {
  return 5;
};
```

换行 `@desc` 或 `@fileoverview` 描述时**禁止**缩进。

## 记录模块的所有顶层导出

使用 `/** JSDoc */` 注释向代码用户传达信息。**避免**仅仅重述属性或参数名称。您**还应该**记录所有目的从名称不能立即明显看出的属性和方法（导出/公开与否），由您的审阅者判断。

**例外**：仅为工具使用而导出的符号，如 @NgModule 类，不需要注释。

## 类注释

类的 JSDoc 注释应为读者提供足够的信息，以了解如何以及何时使用该类，以及正确使用该类所需的任何额外考虑。构造函数上的文本描述**可以**省略。

## 方法和函数注释

如果方法、参数和返回描述从方法的 JSDoc 其余部分或方法名称和类型签名中显而易见，**可以**省略。

方法描述以描述方法功能的动词短语开头。这个短语不是祈使句，而是用第三人称编写，就像前面有一个隐含的"This method ..."。

## 参数属性注释

[parameter property](https://www.typescriptlang.org/docs/handbook/2/classes.html#parameter-properties) 是构造函数参数，前缀为 `private`、`protected`、`public` 或 `readonly` 修饰符之一。参数属性声明参数和实例属性，并隐式赋值给它。例如，`constructor(private readonly foo: Foo)` 声明构造函数接受参数 `foo`，但也声明私有只读属性 `foo`，并在执行构造函数的其余部分之前将参数赋值给该属性。

要记录这些字段，请使用 JSDoc 的 `@param` 注释。编辑器在构造函数调用和属性访问时显示描述。

```typescript
/** 此类演示如何记录参数属性。 */
class ParamProps {
  /**
   * @param percolator 用于冲泡的渗滤器。
   * @param beans 冲泡用的咖啡豆。
   */
  constructor(
    private readonly percolator: Percolator,
    private readonly beans: CoffeeBean[]) {}
}
```

```typescript
/** 此类演示如何记录普通字段。 */
class OrdinaryClass {
  /** 将在下次调用 brew() 时使用的咖啡豆。 */
  nextBean: CoffeeBean;

  constructor(initialBean: CoffeeBean) {
    this.nextBean = initialBean;
  }
}
```

## JSDoc 类型注释

JSDoc 类型注释在 TypeScript 源代码中是多余的。**禁止**在 `@param` 或 `@return` 块中声明类型，**禁止**在使用 `implements`、`enum`、`private`、`override` 等关键字的代码上编写 `@implements`、`@enum`、`@private`、`@override` 等。

## 添加实际信息的注释

对于非导出符号，有时函数或参数的名称和类型就足够了。但代码通常会从比变量名更多的文档中受益！

- **避免**仅仅重述参数名称和类型的注释，例如

```typescript
/** @param fooBarService Foo 应用程序的 Bar 服务。 */
```

- 因此，`@param` 和 `@return` 行仅在它们添加信息时才需要，否则**可以**省略。

```typescript
/**
 * POST 请求开始冲泡咖啡。
 * @param amountLitres 要冲泡的量。必须适合壶的大小！
 */
brew(amountLitres: number, logger: Logger) {
  // ...
}
```

## 调用函数时的注释

当方法名称和参数值不能充分传达参数的含义时，应使用"参数名称"注释。

在添加这些注释之前，考虑重构方法以改为接受接口并解构它，以 greatly 提高调用点的可读性。

"参数名称"注释放在参数值之前，包含参数名称和 `=` 后缀：

```typescript
someFunction(obviousParam, /* shouldRender= */ true, /* name= */ 'hello');
```

现有代码可能使用旧版参数名称注释风格，将这些注释放在参数值*之后*并省略 `=`。在文件内继续使用此风格以保持一致性是可接受的。

```typescript
someFunction(obviousParam, true /* shouldRender */, 'hello' /* name */);
```

## 将文档放在装饰器之前

当类、方法或属性同时有装饰器（如 `@Component`）和 JsDoc 时，请确保将 JsDoc 写在装饰器之前。

- **禁止**在装饰器和被装饰的语句之间写 JsDoc。

```typescript
@Component({
  selector: 'foo',
  template: 'bar',
})
/** 打印 "bar" 的组件。 */
export class FooComponent {}
```

- 将 JsDoc 块写在装饰器之前。

```typescript
/** 打印 "bar" 的组件。 */
@Component({
  selector: 'foo',
  template: 'bar',
})
export class FooComponent {}
```

---

**相关章节**

- [[07-toolchain-requirements|工具链要求]]
- [[09-policies|策略]]
