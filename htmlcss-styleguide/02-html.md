---
title: "HTML 规范"
category: "HTML/CSS"
tags: [Google, Style Guide, HTML]
---

# HTML 规范

## HTML 样式规则

### 文档类型

使用 `<!doctype html>`。

始终在文档开头包含 `<!doctype html>`，将 HTML 置于[标准模式](https://developer.mozilla.org/en-US/docs/Web/HTML/Quirks_Mode_and_Standards_Mode)。

没有 doctype 的文档会以"怪异模式"渲染，而使用不同 doctype 的文档可能以"有限怪异模式"渲染。这些模式不遵循广泛理解、广泛文档化的各种核心 HTML 和 CSS 构造的行为，尤其在复用期望标准模式的代码时，可能导致微妙的故障和不兼容性。

### HTML 有效性

尽可能使用有效的 HTML。

除非因文件大小等性能目标而无法实现，否则请使用有效的 HTML 代码。

使用 [W3C HTML 验证器](https://validator.w3.org/nu/) 等工具进行测试。

使用有效的 HTML 是一个可衡量的基线质量属性，有助于了解技术需求和约束，并确保正确的 HTML 用法。

```html
<!-- 不推荐 -->
<title>Test</title>
<article>This is only a test.
```

```html
<!-- 推荐 -->
<!doctype html>
<meta charset="utf-8">
<title>Test</title>
<article>This is only a test.</article>
```

### 语义化

按照用途使用 HTML。

按照元素的创建目的使用元素（有时被错误地称为"标签"）。例如，使用标题元素表示标题，`p` 元素表示段落，`a` 元素表示锚点等。

按照用途使用 HTML 对于可访问性、复用性和代码效率都很重要。

```html
<!-- 不推荐 -->
<div onclick="goToRecommendations();">All recommendations</div>
```

```html
<!-- 推荐 -->
<a href="recommendations/">All recommendations</a>
```

### 多媒体回退

为多媒体提供替代内容。

对于多媒体，如图片、视频、通过 `canvas` 的动画对象，确保提供替代访问方式。对于图片，这意味着使用有意义的替代文本（`alt`）；对于视频和音频，应提供文字记录和字幕（如果可用）。

提供替代内容对于可访问性很重要：盲人用户在没有 `@alt` 的情况下几乎没有线索来判断图片内容，其他用户也可能无法理解视频或音频内容。

（对于 `alt` 属性会造成冗余的图片，以及纯装饰性且无法立即使用 CSS 实现的图片，使用空替代文本，如 `alt=""`。）

```html
<!-- 不推荐 -->
<img src="spreadsheet.png">
```

```html
<!-- 推荐 -->
<img src="spreadsheet.png" alt="Spreadsheet screenshot.">
```

### 关注点分离

将结构、表现和行为严格分离。

严格保持结构（标记）、表现（样式）和行为（脚本）的分离，并尽量将三者之间的交互降到最低。

即确保文档和模板仅包含 HTML，且 HTML 仅服务于结构目的。将所有表现性内容移入样式表，将所有行为性内容移入脚本。

此外，通过从文档和模板中链接尽可能少的样式表和脚本来保持接触面最小化。

将结构、表现和行为分离对于维护非常重要。更改 HTML 文档和模板的成本总是高于更新样式表和脚本。

```html
<!-- 不推荐 -->
<!doctype html>
<title>HTML sucks</title>
<link rel="stylesheet" href="base.css" media="screen">
<link rel="stylesheet" href="grid.css" media="screen">
<link rel="stylesheet" href="print.css" media="print">
<h1 style="font-size: 1em;">HTML sucks</h1>
<p>I've read about this on a few sites but now I'm sure:
  <u>HTML is stupid!!1</u>
<center>I can't believe there's no way to control the styling of
  my website without doing everything all over again!</center>
```

```html
<!-- 推荐 -->
<!doctype html>
<title>My first CSS-only redesign</title>
<link rel="stylesheet" href="default.css">
<h1>My first CSS-only redesign</h1>
<p>I've read about this on a few sites but today I'm actually
  doing it: separating concerns and avoiding anything in the HTML of
  my website that is presentational.
<p>It's awesome!
```

### 实体引用

不要使用实体引用。

假设文件和编辑器以及团队之间使用相同的编码（UTF-8），则无需使用 `&mdash;`、`&rdquo;` 或 `&#x263a;` 等实体引用。

唯一的例外是 HTML 中具有特殊含义的字符（如 `<` 和 `&`）以及控制或"不可见"字符（如不间断空格）。

```html
<!-- 不推荐 -->
The currency symbol for the Euro is &ldquo;&eur;&rdquo;.
```

```html
<!-- 推荐 -->
The currency symbol for the Euro is "€".
```

### 可选标签

省略可选标签（可选）。

出于文件大小优化和可扫描性考虑，可以考虑省略可选标签。[HTML5 规范](https://html.spec.whatwg.org/multipage/syntax.html#syntax-tag-omission) 定义了哪些标签可以省略。

（这种方法可能需要一个过渡期才能成为更广泛的指南，因为它与 Web 开发人员通常所学的内容有显著不同。为了保持一致性和简单性，最好省略所有可选标签，而不仅仅是部分。）

```html
<!-- 不推荐 -->
<!doctype html>
<html>
  <head>
    <title>Spending money, spending bytes</title>
  </head>
  <body>
    <p>Sic.</p>
  </body>
</html>
```

```html
<!-- 推荐 -->
<!doctype html>
<title>Saving money, saving bytes</title>
<p>Qed.
```

### `type` 属性

省略样式表和脚本的 `type` 属性。

不要为样式表（除非不使用 CSS）和脚本（除非不使用 JavaScript）使用 `type` 属性。

在这些上下文中指定 `type` 属性是不必要的，因为 HTML5 将 [`text/css`](https://html.spec.whatwg.org/multipage/obsolete.html#attr-style-type) 和 [`text/javascript`](https://html.spec.whatwg.org/multipage/scripting.html#attr-script-type) 作为默认值。即使对于较旧的浏览器，也可以安全地这样做。

```html
<!-- 不推荐 -->
<link rel="stylesheet" href="https://www.google.com/css/maia.css"
    type="text/css">
```

```html
<!-- 推荐 -->
<link rel="stylesheet" href="https://www.google.com/css/maia.css">
```

```html
<!-- 不推荐 -->
<script src="https://www.google.com/js/gweb/analytics/autotrack.js"
    type="text/javascript"></script>
```

```html
<!-- 推荐 -->
<script src="https://www.google.com/js/gweb/analytics/autotrack.js"></script>
```

### `id` 属性

避免不必要的 `id` 属性。

优先使用 `class` 属性进行样式设置，使用 `data` 属性进行脚本编写。

在严格需要 `id` 属性的情况下，始终在值中包含连字符，以确保它不会匹配 JavaScript 标识符语法，例如使用 `user-profile` 而不是 `profile` 或 `userProfile`。

当元素具有 `id` 属性时，浏览器会将其作为[全局 `window` 原型上的命名属性](https://html.spec.whatwg.org/multipage/window-object.html#named-access-on-the-window-object)，这可能导致意外行为。虽然包含连字符的 `id` 属性值仍可用作属性名称，但它们不能作为全局 JavaScript 变量被引用。

```html
<!-- 不推荐：`window.userProfile` 将解析为引用 <div> 节点 -->
<div id="userProfile"></div>
```

```html
<!-- 推荐：需要 `id` 属性且其值包含连字符 -->
<div aria-describedby="user-profile">
  …
  <div id="user-profile"></div>
  …
</div>
```

## HTML 格式化规则

### 通用格式化

每个块、列表或表格元素使用新行，并缩进每个此类子元素。

无论元素的样式如何（因为 CSS 允许元素通过 `display` 属性承担不同的角色），将每个块、列表或表格元素放在新行上。

如果它们是块、列表或表格元素的子元素，则进行缩进。

（如果遇到列表项之间的空白问题，可以将所有 `li` 元素放在一行中。建议 linter 抛出警告而非错误。）

```html
<blockquote>
  <p><em>Space</em>, the final frontier.</p>
</blockquote>
```

```html
<ul>
  <li>Moe
  <li>Larry
  <li>Curly
</ul>
```

```html
<table>
  <thead>
    <tr>
      <th scope="col">Income
      <th scope="col">Taxes
  <tbody>
    <tr>
      <td>$ 5.00
      <td>$ 4.50
</table>
```

### HTML 换行

长行可选择换行。

虽然 HTML 没有列宽限制建议，但如果能显著提高可读性，可以考虑对长行进行换行。

换行时，每个续行应缩进以区分换行的属性和子元素。项目内的换行应保持一致，最好由自动代码格式化工具强制执行。

```html
<button
  mat-icon-button
  color="primary"
  class="menu-button"
  (click)="openMenu()"
>
  <mat-icon>menu</mat-icon>
</button>
```

```html
<button mat-icon-button color="primary" class="menu-button"
    (click)="openMenu()">
  <mat-icon>menu</mat-icon>
</button>
```

```html
<button
    mat-icon-button
    color="primary"
    class="menu-button"
    (click)="openMenu()">
  <mat-icon>menu</mat-icon>
</button>
```

```html
<button mat-icon-button
        color="primary"
        class="menu-button"
        (click)="openMenu()">
  <mat-icon>menu</mat-icon>
</button>
```

### HTML 引号

引用属性值时，使用双引号。

使用双引号（`""`）而非单引号（`''`）包围属性值。

```html
<!-- 不推荐 -->
<a class='maia-button maia-button-secondary'>Sign in</a>
```

```html
<!-- 推荐 -->
<a class="maia-button maia-button-secondary">Sign in</a>
```
