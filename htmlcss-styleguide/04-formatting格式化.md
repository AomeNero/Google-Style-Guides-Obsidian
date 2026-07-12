---
title: "格式化规则"
category: "HTML/CSS"
tags: [Google, Style Guide, CSS, Formatting]
---

# 格式化规则

## CSS 格式化规则

### 声明顺序

按字母顺序排列声明（可选）。

在项目内保持一致的声明排序。在没有工具自动化和强制执行一致排序顺序的情况下，考虑将声明按字母顺序排列，以实现一致的代码，且易于学习、记忆和手动维护。

排序时忽略供应商特定前缀。但是，某个 CSS 属性的多个供应商特定前缀应保持排序（例如 -moz 前缀在 -webkit 之前）。

```css
background: fuchsia;
border: 1px solid;
-moz-border-radius: 4px;
-webkit-border-radius: 4px;
border-radius: 4px;
color: black;
text-align: center;
text-indent: 2em;
```

### 块内容缩进

缩进所有块内容。

缩进所有[块内容](https://www.w3.org/TR/CSS21/syndata.html#block)，即规则中的规则以及声明，以反映层次结构并提高理解。

```css
@media screen, projection {

  html {
    background: #fff;
    color: #444;
  }

}
```

### 声明终止符

每条声明后使用分号。

出于一致性和可扩展性的原因，每条声明都以分号结尾。

```css
/* 不推荐 */
.test {
  display: block;
  height: 100px
}
```

```css
/* 推荐 */
.test {
  display: block;
  height: 100px;
}
```

### 属性名分隔

属性名的冒号后使用空格。

出于一致性原因，始终在属性和值之间使用单个空格（但在属性和冒号之间不使用空格）。

```css
/* 不推荐 */
h3 {
  font-weight:bold;
}
```

```css
/* 推荐 */
h3 {
  font-weight: bold;
}
```

### 声明块分隔

在最后一个选择器和声明块之间使用空格。

始终在最后一个选择器和开始[声明块](https://www.w3.org/TR/CSS21/syndata.html#rule-sets)的左花括号之间使用单个空格。

左花括号应与给定规则中的最后一个选择器在同一行。

```css
/* 不推荐：缺少空格 */
.video{
  margin-top: 1em;
}

/* 不推荐：不必要的换行 */
.video
{
  margin-top: 1em;
}
```

```css
/* 推荐 */
.video {
  margin-top: 1em;
}
```

### 选择器和声明分隔

选择器和声明各占一行。

始终为每个选择器和声明开始新行。

```css
/* 不推荐 */
a:focus, a:active {
  position: relative; top: 1px;
}
```

```css
/* 推荐 */
h1,
h2,
h3 {
  font-weight: normal;
  line-height: 1.2;
}
```

### 规则分隔

规则之间使用空行。

始终在规则之间放置一个空行（两个换行符）。

```css
html {
  background: #fff;
}

body {
  margin: auto;
  width: 50%;
}
```

### CSS 引号

对于属性选择器和属性值，使用单引号（`''`）而非双引号（`""`）。

在 URI 值（`url()`）中不要使用引号。

例外：如果确实需要使用 `@charset` 规则，请使用双引号——[不允许使用单引号](https://www.w3.org/TR/CSS21/syndata.html#charset)。

```css
/* 不推荐 */
@import url("https://www.google.com/css/maia.css");

html {
  font-family: "open sans", arial, sans-serif;
}
```

```css
/* 推荐 */
@import url(https://www.google.com/css/maia.css);

html {
  font-family: 'open sans', arial, sans-serif;
}
```

## CSS 元规则

### 段落注释

使用段落注释分组（可选）。

如果可能，使用注释将样式表段落分组在一起。用空行分隔段落。

```css
/* Header */

.adw-header {}

/* Footer */

.adw-footer {}

/* Gallery */

.adw-gallery {}
```
