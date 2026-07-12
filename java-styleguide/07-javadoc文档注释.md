---
title: "7. Javadoc"
category: "Java"
tags: [Google, Style Guide, Java, Javadoc]
---

# 7. Javadoc

## 7.1 格式化

### 7.1.1 一般形式

Javadoc 块的*基本*格式化如下例所示：

```java
/**
 * Multiple lines of Javadoc text are written here,
 * wrapped normally...
 */
public int method(String p1) { ... }
```

... 或如这个单行示例：

```java
/** An especially short bit of Javadoc. */
```

基本形式始终是可接受的。当整个 Javadoc 块（包括注释标记）可以放在单行上时，可以替换为单行形式。注意，这仅适用于没有 `@param` 等块标签时。

### 7.1.2 段落

段落之间以及块标签组（如果存在）之前出现一个空行——即只包含对齐的前导星号（`*`）的行。除第一段外，每段在第一个词之前紧接 `<p>`，其后没有空格。其他块级元素（如 `<ul>` 或 `<table>`）的 HTML 标签*不*前接 `<p>`。

### 7.1.3 块标签

使用的任何标准"块标签"按 `@param`、`@return`、`@throws`、`@deprecated` 顺序出现，且这四种类型从不带有空描述。当块标签不能放在单行上时，续行从 `@` 位置缩进四个（或更多）空格。

## 7.2 摘要片段

每个 Javadoc 块以简短的**摘要片段**开始。这个片段非常重要：它是某些上下文（如类和方法索引）中出现的唯一文本部分。

这是一个片段——一个名词短语或动词短语，而不是完整的句子。它**不**以 `A {@code Foo} is a...` 或 `This method returns...` 开头，也不形成完整的祈使句如 `Save the record.`。但是，该片段的大小写和标点符号如同完整句子一样处理。

> **提示：** 一个常见的错误是以 `/** @return the customer ID */` 的形式编写简单的 Javadoc。这是不正确的，应改为 `/** Returns the customer ID. */` 或 `/** {@return the customer ID} */`。

## 7.3 使用 Javadoc 的场景

*最低限度*，每个*可见的*类、成员或 record 组件都有 Javadoc，下面列出了一些例外。顶级类如果是 `public` 则是可见的；成员如果是 `public` 或 `protected` 且其包含类是可见的，则是可见的；record 组件如果其包含 record 是可见的，则是可见的。

也可以存在额外的 Javadoc 内容，如[第 7.3.4 节，非必需的 Javadoc](#734-非必需的-javadoc)所述。

### 7.3.1 例外：自解释成员

对于"简单、明显"的成员和 record 组件，Javadoc 是可选的，例如 `getFoo()` 方法，*如果*除了"the foo"之外真的没有其他值得说的内容。

> **重要：** 引用此例外来省略典型读者可能需要知道的相关信息是不合适的。例如，对于名为 `canonicalName` 的 record 组件，如果典型读者可能不知道"canonical name"一词的含义，则不要省略其文档（理由是它只会说 `@param canonicalName the canonical name`）！

### 7.3.2 例外：覆盖

覆盖超类型方法的方法不一定总有 Javadoc。

### 7.3.4 非必需的 Javadoc

其他类、成员和 record 组件*根据需要或期望*有 Javadoc。

每当实现注释用于定义类或成员的整体目的或行为时，该注释应写为 Javadoc（使用 `/**`）。

非必需的 Javadoc 不严格要求遵循[第 7.1.1](#711-一般形式)、[7.1.2](#712-段落)、[7.1.3](#713-块标签) 和 [7.2](#72-摘要片段) 节的格式化规则，但当然推荐遵循。

---

**上一章**: [[06-programming-practices编程实践]]
**返回**: [[00-navigation目录]]
