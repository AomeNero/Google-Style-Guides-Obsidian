---
title: "CSS 规范"
category: "HTML/CSS"
tags: [Google, Style Guide, CSS]
---

# CSS 规范

## CSS 样式规则

### CSS 有效性

尽可能使用有效的 CSS。

除非处理 CSS 验证器 bug 或需要专有语法，否则请使用有效的 CSS 代码。

使用 [W3C CSS 验证器](https://jigsaw.w3.org/css-validator/) 等工具进行测试。

使用有效的 CSS 是一个可衡量的基线质量属性，可以发现可能无效且可删除的 CSS 代码，并确保正确的 CSS 用法。

### 类命名

使用有意义或通用的类名。

不要使用表现性或晦涩的名称，始终使用反映元素用途的类名，或使用通用名称。

能够反映元素用途的具体名称应优先使用，因为它们最容易理解且最不可能更改。

通用名称仅作为没有特殊含义或与其兄弟元素没有区别意义的元素的备选方案。它们通常作为"辅助"类使用。

使用功能性或通用名称可以减少不必要的文档或模板更改的可能性。

```css
/* 不推荐：无意义 */
.yee-1901 {}

/* 不推荐：表现性 */
.button-green {}
.clear {}
```

```css
/* 推荐：具体 */
.gallery {}
.login {}
.video {}

/* 推荐：通用 */
.aux {}
.alt {}
```

### 类名风格

类名应尽量简短，但足够清晰。

尝试在尽可能简洁的同时传达类的含义。

以这种方式使用类名有助于达到可接受的理解度和代码效率。

```css
/* 不推荐 */
.navigation {}
.atr {}
```

```css
/* 推荐 */
.nav {}
.author {}
```

### 类名分隔符

类名中的单词使用连字符分隔。

不要使用连字符以外的任何字符（包括不使用任何字符）来连接选择器中的单词和缩写，以提高理解和可扫描性。

```css
/* 不推荐：没有分隔单词 "demo" 和 "image" */
.demoimage {}

/* 不推荐：使用下划线而非连字符 */
.error_status {}
```

```css
/* 推荐 */
.video-id {}
.ads-sample {}
```

### 前缀

使用应用特定前缀作为选择器前缀（可选）。

在大型项目以及嵌入到其他项目或外部站点的代码中，为类名使用前缀（作为命名空间）。使用简短、唯一的标识符后跟连字符。

使用命名空间有助于防止命名冲突，并使维护更容易，例如在搜索和替换操作中。

```css
.adw-help {} /* AdWords */
.maia-note {} /* Maia */
```

### 类型选择器

避免用类型选择器限定类名。

除非必要（例如辅助类），否则不要将元素名称与类结合使用。

避免不必要的祖先选择器对[性能](http://www.stevesouders.com/blog/2009/06/18/simplifying-css-selectors/)有好处。

```css
/* 不推荐 */
ul.example {}
div.error {}
```

```css
/* 推荐 */
.example {}
.error {}
```

### ID 选择器

避免使用 ID 选择器。

ID 属性在整个页面中应该是唯一的，但当页面包含由许多不同工程师处理的多个组件时，这很难保证。在所有情况下都应优先使用类选择器。

```css
/* 不推荐 */
#example {}
```

```css
/* 推荐 */
.example {}
```

### 简写属性

尽可能使用简写属性。

CSS 提供了多种[简写](https://www.w3.org/TR/CSS21/about.html#shorthand)属性（如 `font`），应尽可能使用，即使只显式设置了一个值。

使用简写属性有助于代码效率和可理解性。

```css
/* 不推荐 */
border-top-style: none;
font-family: palatino, georgia, serif;
font-size: 100%;
line-height: 1.6;
padding-bottom: 2em;
padding-left: 1em;
padding-right: 1em;
padding-top: 0;
```

```css
/* 推荐 */
border-top: 0;
font: 100%/1.6 palatino, georgia, serif;
padding: 0 1em 2em;
```

### 0 和单位

在 "0" 值后省略单位规范，除非必需。

除非必需，否则不要在 `0` 值后使用单位。

```css
flex: 0px; /* 此 flex-basis 组件需要单位。 */
flex: 1 1 0px; /* 没有单位时不会产生歧义，但在 IE11 中需要。 */
margin: 0;
padding: 0;
```

### 前导零

始终在值中包含前导 "0"。

在 -1 到 1 之间的值或长度前加上 `0`。

```css
font-size: 0.8em;
```

### 十六进制表示法

尽可能使用 3 字符十六进制表示法。

对于允许的颜色值，3 字符十六进制表示法更短更简洁。

```css
/* 不推荐 */
color: #eebbcc;
```

```css
/* 推荐 */
color: #ebc;
```

### !important 声明

避免使用 `!important` 声明。

这些声明破坏了 CSS 的自然层叠，使样式难以推理和组合。请使用[选择器特异性](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)来覆盖属性。

```css
/* 不推荐 */
.example {
  font-weight: bold !important;
}
```

```css
/* 推荐 */
.example {
  font-weight: bold;
}
```

### Hack

避免用户代理检测以及 CSS "hack"——请先尝试其他方法。

通过用户代理检测或特殊的 CSS 过滤器、变通方法和 hack 来解决样式差异是很诱人的。这两种方法都应被视为最后的手段，以实现和维护高效且可管理的代码库。换句话说，对检测和 hack 放行会长期损害项目，因为项目往往会选择阻力最小的路径。也就是说，允许并使其易于使用检测和 hack 意味着更频繁地使用检测和 hack——而更频繁就是过于频繁。
