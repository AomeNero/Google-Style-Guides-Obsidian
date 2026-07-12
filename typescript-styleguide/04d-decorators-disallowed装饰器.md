---
title: "语言特性：装饰器与禁止的特性"
category: "TypeScript"
tags: [Google, Style Guide, TypeScript, Decorators, Disallowed Features]
---

# 装饰器

装饰器是带有 `@` 前缀的语法，如 `@MyDecorator`。

**禁止**定义新的装饰器。只使用框架定义的装饰器：

- Angular（例如 `@Component`、`@NgModule` 等）
- Polymer（例如 `@property`）

### 为什么？

我们通常希望避免装饰器，因为它们是一个实验性特性，此后与 TC39 提案产生了分歧，并且有已知的不会被修复的错误。

使用装饰器时，装饰器**必须**紧接在它装饰的符号之前，中间没有空行：

```typescript
/** JSDoc 注释放在装饰器之前 */
@Component({...})  // 注意：装饰器后没有空行。
class MyComp {
  @Input() myField: string;  // 字段上的装饰器可以在同一行...

  @Input()
  myOtherField: string;  // ... 或换行。
}
```

---

# 禁止的特性

## 原始类型的包装对象

TypeScript 代码**禁止**实例化原始类型 `String`、`Boolean` 和 `Number` 的包装类。包装类具有令人惊讶的行为，例如 `new Boolean(false)` 求值为 `true`。

```typescript
const s = new String('hello');
const b = new Boolean(false);
const n = new Number(5);
```

包装器**可以**作为函数调用用于强制转换（这优于使用 `+` 或连接空字符串）或创建符号。有关更多信息，请参阅[类型强制转换](04c-this-literals-control.md#类型强制转换)。

## 自动分号插入

**禁止**依赖自动分号插入（ASI）。**必须**使用分号显式结束所有语句。这可以防止由于不正确的分号插入而导致的错误，并确保与 ASI 支持有限的工具（例如 clang-format）的兼容性。

## const 枚举

代码**禁止**使用 `const enum`；改用普通的 `enum`。

### 为什么？

TypeScript 枚举已经不可变；`const enum` 是一个与优化相关的独立语言特性，它使枚举对模块的 JavaScript 用户不可见。

## Debugger 语句

**禁止**在生产代码中包含 debugger 语句。

```typescript
function debugMe() {
  debugger;
}
```

## with

**禁止**使用 `with` 关键字。它使您的代码更难理解，并且[自 ES5 以来在严格模式下已被禁止](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/with)。

## 动态代码求值

**禁止**使用 `eval` 或 `Function(...string)` 构造函数（代码加载器除外）。这些特性具有潜在危险，并且在使用严格 [Content Security Policies](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) 的环境中根本不起作用。

## 非标准特性

**禁止**使用非标准 ECMAScript 或 Web 平台特性。

这包括：

- 已被标记为已弃用或已从 ECMAScript / Web 平台完全移除的旧特性（参见 [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Deprecated_and_obsolete_features)）
- 尚未标准化的新 ECMAScript 特性
  - **避免**使用当前 TC39 工作草案中或当前处于[提案流程](https://tc39.es/process-document/)中的特性
  - **仅使用**当前 ECMA-262 规范中定义的 ECMAScript 特性
- 提议但尚未完成的 Web 标准：
  - 尚未完成[提案流程](https://whatwg.org/faq#adding-new-features)的 WHATWG 提案。
- 非标准语言"扩展"（如某些外部转译器提供的）

针对特定 JavaScript 运行时的项目（如仅最新 Chrome、Chrome 扩展、Node.JS、Electron）显然可以使用这些 API。在考虑仅在某些浏览器中实现的专有 API 表面时请谨慎；考虑是否有通用库可以为您抽象此 API 表面。

## 修改内置对象

**禁止**修改内置类型，无论是通过向其构造函数还是向其原型添加方法。**避免**依赖这样做的库。

**禁止**向全局对象添加符号，除非绝对必要（例如第三方 API 要求）。

---

**相关章节**

- [[04c-this-literals-control|this、字面量与控制结构]]
- [[05-naming|命名]]
