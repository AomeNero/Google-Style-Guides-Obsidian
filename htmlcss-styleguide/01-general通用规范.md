---
title: "通用规范"
category: "HTML/CSS"
tags: [Google, Style Guide, General, Formatting]
---

# 通用规范

## 通用样式规则

### 协议

尽可能使用 HTTPS 加载嵌入资源。

对于图片和其他媒体文件、样式表和脚本，始终使用 HTTPS（`https:`），除非相应文件无法通过 HTTPS 获取。

```html
<!-- 不推荐：省略协议 -->
<script src="//ajax.googleapis.com/ajax/libs/jquery/3.4.0/jquery.min.js"></script>

<!-- 不推荐：使用 HTTP -->
<script src="http://ajax.googleapis.com/ajax/libs/jquery/3.4.0/jquery.min.js"></script>
```

```html
<!-- 推荐 -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.0/jquery.min.js"></script>
```

```css
/* 不推荐：省略协议 */
@import '//fonts.googleapis.com/css?family=Open+Sans';

/* 不推荐：使用 HTTP */
@import 'http://fonts.googleapis.com/css?family=Open+Sans';
```

```css
/* 推荐 */
@import 'https://fonts.googleapis.com/css?family=Open+Sans';
```

## 通用格式化规则

### 缩进

每次缩进 2 个空格。

不要使用制表符或混合使用制表符和空格进行缩进。

```html
<ul>
  <li>Fantastic
  <li>Great
</ul>
```

```css
.example {
  color: blue;
}
```

### 大小写

统一使用小写。

所有代码必须使用小写：这适用于 HTML 元素名称、属性、属性值（`text/CDATA` 除外）、CSS 选择器、属性和属性值（字符串除外）。

```html
<!-- 不推荐 -->
<A HREF="/">Home</A>
```

```html
<!-- 推荐 -->
<img src="google.png" alt="Google">
```

```css
/* 不推荐 */
color: #E5E5E5;
```

```css
/* 推荐 */
color: #e5e5e5;
```

### 尾部空白

移除尾部空白字符。

尾部空白是不必要的，会使差异比较变得复杂。

```html
<!-- 不推荐 -->
<p>What?_
```

```html
<!-- 推荐 -->
<p>Yes please.
```

## 通用元规则

### 编码

使用 UTF-8（无 BOM）。

确保编辑器使用 UTF-8 作为字符编码，且不带字节顺序标记。

在 HTML 模板和文档中通过 `<meta charset="utf-8">` 指定编码。不要指定样式表的编码，因为样式表默认使用 UTF-8。

（更多关于编码以及何时、如何指定编码的信息，请参阅 [在 HTML 和 CSS 中处理字符编码](https://www.w3.org/International/tutorials/tutorial-char-enc/)。）

### 注释

按需解释代码，尽可能做到。

使用注释来解释代码：它涵盖什么内容、起什么作用、为什么使用或偏好相应的解决方案？

（此条目是可选的，因为始终要求完全文档化的代码并不现实。HTML 和 CSS 代码的实际情况可能因项目复杂度而有很大差异。）

### 待办事项

使用 `TODO` 标记待办事项和行动项。

仅使用关键字 `TODO` 来突出待办事项，不要使用其他常见格式如 `@@`。

在冒号后附加行动项，如 `TODO: action item`。

```django
{# TODO: Revisit centering. #}
<center>Test</center>
```

```html
<!-- TODO: Remove optional tags. -->
<ul>
  <li>Apples</li>
  <li>Oranges</li>
</ul>
```
