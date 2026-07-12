---
title: Markdown 风格指南
category: Style Guide
tags:
  - Google
  - Style Guide
  - Markdown
  - Documentation
---

# Markdown 风格指南

Markdown 的一大优点是能够编写纯文本并获得出色的格式化输出。为了保持代码库的整洁，你的 Markdown 应该尽可能简单且与整体保持一致。

我们寻求平衡三个目标：

1. *源文本可读且可移植。*
2. *Markdown 代码库可跨团队长期维护。*
3. *语法简单易记。*

## 目录

1. [最小可行文档](#最小可行文档)
2. [更好胜于最好](#更好胜于最好)
3. [大小写](#大小写)
4. [文档布局](#文档布局)
5. [目录](#目录)
6. [字符行限制](#字符行限制)
7. [尾部空白](#尾部空白)
8. [标题](#标题)
9. [列表](#列表)
10. [代码](#代码)
11. [链接](#链接)
12. [图片](#图片)
13. [表格](#表格)
14. [强烈偏好 Markdown 而非 HTML](#强烈偏好-markdown-而非-html)

## 最小可行文档

一小部分新鲜准确的文档优于大量处于各种失修状态的"文档"松散集合。

**Markdown 方式**鼓励工程师承担文档的所有权，并以我们保持测试良好的同等热情来保持文档更新。努力做到这一点。

- 识别你真正需要的：发布文档、API 文档、测试指南。
- 经常删除无用内容，小批量进行。

## 更好胜于最好

内部文档审查的标准与代码审查的标准不同。审查者应要求改进，但一般来说，作者应该始终能够援引"更好/最好规则"。

快速迭代是你的朋友。为了获得长期改进，**作者在进行短期改进时必须保持高效**。为每个 CL 设置较低的标准，以便**更多这样的 CL**能够发生。

作为文档 CL 的审查者：

1. 在合理的情况下，立即 LGTM 并相信评论会被适当地修复。
2. 倾向于建议替代方案，而不是留下模糊的评论。
3. 对于实质性更改，启动你自己的后续 CL。特别要避免"你还应该*也*..."形式的评论。
4. 在极少数情况下，如果 CL 实际上使文档变得更糟，则阻止提交。可以要求作者回退。

作为作者：

1. 避免在琐碎的争论上浪费时间。尽早让步并继续前进。
2. 根据需要经常引用更好/最好规则。

## 大小写

使用产品、工具和二进制文件的原始名称，保留其大小写。例如：

```markdown
# Markdown 风格指南

`Markdown` 是一个用于内部工程文档的极简平台。
```

而不是：

```markdown
# markdown 错误风格指南示例

`markdown` 是一个用于内部工程文档的极简平台。
```

## 文档布局

一般来说，文档受益于以下某种布局变体：

```markdown
# 文档标题

简短介绍。

[TOC]

## 主题

内容。

## 另请参阅

* https://link-to-more-info
```

1. `# 文档标题`：第一个标题应为一级标题，理想情况下与文件名相同或接近。第一个一级标题用作页面 `<title>`。

2. `作者`：*可选*。如果你想声明文档的所有权或你为此感到非常自豪，请在标题下添加自己。但是，修订历史通常就足够了。

3. `简短介绍。` 1-3 句话提供主题的高级概述。想象自己是一个完全的新手，偶然发现了你的"扩展 Foo"文档，却不知道你认为理所当然的最基本信息。"什么是 Foo？我为什么要扩展它？"

4. `[TOC]`：如果你使用的托管支持目录，如 Gitiles，请在简短介绍后放置 `[TOC]`。参见 [`[TOC]` 文档][TOC-docs]。

5. `## 主题`：其余标题应从二级标题开始。

6. `## 另请参阅`：将杂项链接放在底部，供想要了解更多或未找到所需内容的用户使用。

[TOC-docs]: https://gerrit.googlesource.com/gitiles/+/HEAD/Documentation/markdown.md#Table-of-contents

## 目录

### 使用 `[TOC]` 指令

除非你的所有内容都在笔记本电脑的首屏显示区域[^above]之上，否则请使用 [`[TOC]` 指令][TOC-docs]。

[^above]: 内容在页面首次显示时可见则为"首屏之上"。内容在用户向下滚动页面时才可见则为"首屏之下"。

### 将 `[TOC]` 指令放在介绍之后

将 `[TOC]` 指令放在页面介绍之后、第一个二级标题之前。例如：

```markdown
# 我的页面

这是我在目录**之前**的介绍。

[TOC]

## 我的第一个 H2
```

```markdown
# 我的页面

[TOC]

这是我在目录**之后**的介绍，不应该放在这里。

## 我的第一个 H2
```

对于视觉阅读你文档的用户来说，`[TOC]` 指令放在哪里并不重要，因为 Markdown 总是将目录显示在页面顶部右侧。但是，当涉及屏幕阅读器或键盘控制时，`[TOC]` 的位置非常重要。

这是因为 `[TOC]` 会将目录的 HTML 插入到 DOM 中你包含指令的位置。例如，如果你将指令放在文件的最底部，屏幕阅读器直到文档末尾才会读取它。

## 字符行限制

Markdown 内容遵循 80 字符行限制的传统惯例。为什么？因为我们大多数人对代码都是这样做的。

- **工具集成**：我们所有的工具都是围绕代码设计的，因此我们的文档格式越接近类似的规则，这些工具的工作效果就越好。例如，Code Search 不会自动换行。

- **质量**：工程师在创建和编辑 Markdown 内容时越多地使用他们熟悉的编码习惯，质量就越好。Markdown 利用了我们已有的优秀审查文化。

### 例外情况

80 字符规则的例外情况包括：

- 链接
- 表格
- 标题
- 代码块

这意味着包含链接的行允许超过第 80 列，以及任何相关的标点符号：

```markdown
*   参见
    [foo 文档](https://gerrit.googlesource.com/gitiles/+/HEAD/Documentation/markdown.md)。
    并找到日志文件。
```

但是，请注意链接前后的文本会被换行。

表格也可能很长。但是，有[创建简短可读表格的最佳实践](#表格)。

```markdown
Foo                                                                           | Bar | Baz
----------------------------------------------------------------------------- | --- | ---
Somehow-unavoidable-long-cell-filled-with-content-that-simply-refuses-to-wrap | Foo | Bar
```

## 尾部空白

不要使用尾部空白。使用尾部反斜杠来换行。

[CommonMark 规范](http://spec.commonmark.org/0.20/#hard-line-breaks)规定行末的两个空格应插入一个 `<br />` 标签。但是，许多目录对尾部空白有预提交检查，许多 IDE 无论如何都会清理它。

谨慎使用尾部反斜杠：

```markdown
出于某种原因我真的很想在这里换行，\
尽管可能没有必要。
```

最佳实践是完全避免需要 `<br />`。一对换行将创建一个段落标签；习惯它。

## 标题

### ATX 风格标题

```markdown
# 标题 1

## 标题 2
```

带 `=` 或 `-` 下划线的标题维护起来很烦人，并且与其他标题语法不匹配。编辑者不得不问：`---` 是 H1 还是 H2？

```markdown
标题 - 你还记得是什么级别吗？不要这样做。
---------
```

### 使用唯一、完整的标题名称

为每个标题使用唯一且完全描述性的名称，即使是子章节也是如此。由于链接锚点是从标题构建的，这有助于确保自动构建的锚链接直观且清晰。

例如，不要：

```markdown
## Foo
### 摘要
### 示例
## Bar
### 摘要
### 示例
```

而是：

```markdown
## Foo
### Foo 摘要
### Foo 示例
## Bar
### Bar 摘要
### Bar 示例
```

### 为标题添加间距

在 `#` 后添加间距，并在其前后添加空行：

```markdown
...之前的文本。

## 标题 2

之后的文本...
```

缺乏间距会使源代码更难阅读：

```markdown
...之前的文本。

##标题 2
之后的文本... 不要这样做。
```

### 使用单个 H1 标题

使用一个 H1 标题作为文档的标题。后续标题应为 H2 或更深级别。有关更多信息，请参见[文档布局](#文档布局)。

### 标题和页眉的大小写

遵循 [Google 开发者文档风格指南](https://developers.google.com/style/)中的[大小写指南](https://developers.google.com/style/capitalization#capitalization-in-titles-and-headings)。

## 列表

### 对长列表使用懒惰编号

Markdown 足够智能，可以让生成的 HTML 正确渲染你的编号列表。对于可能更改的较长列表，特别是长嵌套列表，使用"懒惰"编号：

```markdown
1.  Foo.
1.  Bar.
    1.  Foofoo.
    1.  Barbar.
1.  Baz.
```

但是，如果列表很小且你预计不会更改，请优先使用完整编号列表，因为它在源代码中更易阅读：

```markdown
1.  Foo.
2.  Bar.
3.  Baz.
```

### 嵌套列表间距

嵌套列表时，对编号列表和项目符号列表使用 4 空格缩进：

```markdown
1.  在项目编号后使用 2 个空格，这样文本本身缩进 4 个空格。
    换行文本使用 4 空格缩进。
2.  下一个项目再次使用 2 个空格。

*   在项目符号后使用 3 个空格，这样文本本身缩进 4 个空格。
    换行文本使用 4 空格缩进。
    1.  像之前一样，编号列表使用 2 个空格。
        嵌套列表中的换行文本需要 8 空格缩进。
    2.  看起来不错，不是吗？
*   返回项目符号列表，缩进 3 个空格。
```

以下代码可以工作，但非常混乱：

```markdown
* 一个空格，
换行文本没有缩进。
     1. 不规则嵌套... 不要这样做。
```

即使没有嵌套，使用 4 空格缩进也可以使换行文本的布局保持一致：

```markdown
*   Foo，
    使用 4 空格缩进换行。

1.  列表项使用 2 个空格
    换行文本前使用 4 个空格。
2.  返回 2 个空格。
```

但是，当列表很小、不嵌套且为单行时，两种列表都可以使用一个空格：

```markdown
* Foo
* Bar
* Baz.

1. Foo.
2. Bar.
```

## 代码

### 内联

反引号表示将按字面渲染的 `内联代码`。将它们用于简短的代码引用、字段名等：

```markdown
你需要运行 `really_cool_script.sh arg`。

注意该表中的 `foo_bar_whammy` 字段。
```

在泛指文件类型时使用内联代码，而不是特定的现有文件：

```markdown
记得更新你的 `README.md`！
```

### 使用代码跨度进行转义

当你不想让文本作为普通 Markdown 处理时，例如会导致错误自动链接的虚假路径或示例 URL，将其包裹在反引号中：

```markdown
一个 Markdown 短链接示例是：`Markdown/foo/Markdown/bar.md`

一个查询示例可能是：`https://www.google.com/search?q=$TERM`
```

### 代码块

对于超过单行的代码引用，请使用围栏代码块：

````markdown
```python
def Foo(self, bar):
  self.bar = bar
```
````

#### 声明语言

最佳实践是显式声明语言，这样语法高亮器和下一个编辑者都不必猜测。

#### 使用围栏代码块而非缩进代码块

四空格缩进也会被解释为代码块。但是，我们强烈建议对所有代码块使用围栏。

缩进代码块在源代码中有时看起来更干净，但它们有几个缺点：

- 你无法指定语言。某些 Markdown 功能与语言说明符绑定。
- 代码块的开始和结束是模糊的。
- 在 Code Search 中更难搜索缩进代码块。

```markdown
你需要运行：

    bazel run :thing -- --foo

然后：

    bazel run :another_thing -- --bar

再次：

    bazel run :yet_again -- --baz
```

#### 转义换行符

因为大多数命令行片段旨在直接复制粘贴到终端，所以最佳实践是转义任何换行符。在行尾使用单个反斜杠：

````shell
$ bazel run :target -- --flag --foo=longlonglonglonglongvalue \
  --bar=anotherlonglonglonglonglonglonglonglonglonglongvalue
````

#### 在列表中嵌套代码块

如果你需要在列表中嵌入代码块，请确保缩进它以不破坏列表：

```markdown
*   项目符号。

    ```c++
    int foo;
    ```

*   下一个项目符号。
```

你也可以使用 4 个空格创建嵌套代码块。只需从列表缩进额外缩进 4 个空格：

```markdown
*   项目符号。

        int foo;

*   下一个项目符号。
```

## 链接

长链接使源 Markdown 难以阅读，并破坏 80 字符换行。**尽可能缩短你的链接**。

### 在 Markdown 中使用显式路径链接

使用显式路径进行 Markdown 链接。例如：

```markdown
[...](/path/to/other/markdown/page.md)
```

你不需要使用完整的 URL：

```markdown
[...](https://bad-full-url.example.com/path/to/other/markdown/page.md)
```

### 避免使用相对路径，除非在同一目录内

相对路径在同一目录内相当安全。例如：

```markdown
[...](other-page-in-same-dir.md)
[...](/path/to/another/dir/other-page.md)
```

如果你需要使用 `../` 指定其他目录，请避免使用相对链接：

```markdown
[...](../../bad/path/to/another/dir/other-page.md)
```

### 使用信息丰富的 Markdown 链接标题

Markdown 链接语法允许你设置链接标题。明智地使用它。用户通常不阅读文档；他们扫描文档。

链接吸引眼球。但将你的链接标题命名为"这里"、"链接"或简单地重复目标 URL 什么也告诉不了匆忙的读者，而且浪费空间：

```markdown
不要这样做。

有关更多信息，请参见 Markdown 指南：[链接](markdown.md)，或在此处查看
风格指南[这里](style.md)。

查看典型的测试结果：
[https://example.com/foo/bar](https://example.com/foo/bar)。
```

相反，自然地编写句子，然后回头用链接包裹最合适的短语：

```markdown
有关更多信息，请参见 [Markdown 指南](markdown.md)，或查看
[风格指南](style.md)。

查看[典型的测试结果](https://example.com/foo/bar)。
```

### 引用链接

对于长链接或图片 URL，你可能希望将链接使用与链接定义分开，如下所示：

```markdown
参见 [Markdown 风格指南][style]，其中有使文档更易读的建议。

[style]: http://Markdown/corp/Markdown/docs/reference/style.md
```

#### 对长链接使用引用链接

当链接长度会降低周围文本的可读性时，使用引用链接。引用链接使在源文本中更难看到链接的目的地，并添加额外的语法。

在此示例中，引用链接的使用不合适，因为链接不够长，不会破坏文本流：

```markdown
不要这样做。

[风格指南][style_guide] 说除非必要，否则不要使用引用链接。

[style_guide]: https://google.com/Markdown-style
```

直接内联它：

```markdown
https://google.com/Markdown-style 说除非必要，否则不要使用引用链接。
```

在此示例中，链接目的地足够长，使用引用链接是合理的：

```markdown
[风格指南] 说除非必要，否则不要使用引用链接。

[风格指南]: https://docs.google.com/document/d/13HQBxfhCwx8lVRuN2Wf6poqvAfVeEXmFVcawP5I6B3c/edit
```

在表格中更频繁地使用引用链接。保持表格内容简短特别重要，因为 Markdown 没有提供在单元格表格中跨多行换行的功能，而较小的表格更易阅读。

例如，此表格的可读性因内联链接而变差：

```markdown
不要这样做。

站点                                                             | 描述
---------------------------------------------------------------- | -----------------------
[站点 1](http://google.com/excessively/long/path/example_site_1) | 这是示例站点 1。
[站点 2](http://google.com/excessively/long/path/example_site_2) | 这是示例站点 2。
```

相反，使用引用链接保持行长度可控：

```markdown
站点     | 描述
-------- | -----------------------
[站点 1] | 这是示例站点 1。
[站点 2] | 这是示例站点 2。

[站点 1]: http://google.com/excessively/long/path/example_site_1
[站点 2]: http://google.com/excessively/long/path/example_site_2
```

#### 使用引用链接减少重复

在文档中多次引用同一链接目的地时，考虑使用引用链接以减少重复。

#### 在首次使用后定义引用链接

我们建议将引用链接定义放在下一标题之前、首次使用它们的部分末尾。如果你的编辑器对它们应该放在哪里有自己的意见，不要与之抗争；工具总是赢家。

我们将"部分"定义为两个标题之间的所有文本。将引用链接视为脚注，将当前部分视为当前页面。

这种安排使得在源视图中轻松找到链接目的地，同时保持文本流不受干扰。在包含大量引用链接的长文档中，它还可以防止文件底部的"脚注过载"，这使得难以挑选出相关的链接目的地。

此规则有一个例外：在多个部分中使用的引用链接定义应放在文档末尾。这样可以避免在更新或移动部分时出现悬挂链接。

在以下示例中，引用定义远离其初始使用位置，这使得文档更难阅读：

```markdown
# 错误文档的标题

一些带有 [链接][link_def] 的文本。

更多带有相同 [链接][link_def] 的文本。

## 标题 2

... 大量文本 ...

## 标题 3

一些使用 [different_link][different_link_def] 的更多文本。

[link_def]: http://reallyreallyreallylonglink.com
[different_link_def]: http://differentreallyreallylonglink.com
```

相反，将其放在首次使用后的标题之前：

```markdown
# 标题

一些带有 [链接][link_def] 的文本。

更多带有相同 [链接][link_def] 的文本。

[link_def]: http://reallyreallyreallylonglink.com

## 标题 2

... 大量文本 ...

## 标题 3

一些使用 [different_link][different_link_def] 的更多文本。

[different_link_def]: http://differentreallyreallylonglink.com
```

## 图片

参见[图片语法](https://gerrit.googlesource.com/gitiles/+/HEAD/Documentation/markdown.md#Images)。

谨慎使用图片，偏好简单的截图。本指南围绕这样的理念设计：纯文本能让用户更快地进入沟通状态，减少读者分心和作者拖延。然而，有时展示你的意思非常有帮助。

- 当向读者*展示*某些东西比*描述*它更容易时使用图片。例如，解释如何导航 UI 通常使用图片比文本更容易。
- 确保提供适当的文本来描述你的图片。视障读者无法看到你的图片，但仍需要理解内容！请参阅下面的 alt 文本最佳实践。

## 表格

在有意义时使用表格：用于需要快速扫描的表格数据呈现。

当你的数据可以轻松以列表形式呈现时，请避免使用表格。列表在 Markdown 中更容易编写和阅读。

例如：

```markdown
不要这样做

水果  | 指标       | 生长在   | 急性曲率           | 属性                                                                                                     | 备注
------ | ---------- | -------- | ------------------ | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------
苹果   | 非常受欢迎 | 树上     |                    | [多汁](http://cs/SomeReallyReallyReallyReallyReallyReallyReallyReallyLongQuery)、坚实、甜               | 苹果让医生远离。
香蕉   | 非常受欢迎 | 树上     | 平均 16 度         | [方便](http://cs/SomeDifferentReallyReallyReallyReallyReallyReallyReallyReallyLongQuery)、软、甜         | 与普遍看法相反，大多数猿类更喜欢芒果。你呢？参见[设计文档][banana_v2]了解 bananiels 的最新热点。
```

此表格说明了一些典型问题：

- **分布不佳**：几列在行之间没有差异，某些单元格为空。这通常表明你的数据可能不适合表格显示。

- **维度不平衡**：行数相对于列数较少。当此比例在任一方向上不平衡时，表格只不过是文本的不灵活格式。

- **某些单元格中的冗长散文**。表格应能一目了然地讲述简洁的故事。

[列表](#列表)和子标题有时足以呈现相同的信息。让我们以列表形式查看这些数据：

```markdown
## 水果

两种类型都非常受欢迎、甜，并且生长在树上。

### 苹果

*   [多汁](http://SomeReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyReallyLongURL)
*   坚实

苹果让医生远离。

### 香蕉

*   [方便](http://cs/SomeDifferentReallyReallyReallyReallyReallyReallyReallyReallyLongQuery)
*   软
*   平均 16 度急性曲率。

与普遍看法相反，大多数猿类更喜欢芒果。你呢？

参见[设计文档][banana_v2]了解 bananiels 的最新热点。
```

列表形式更宽敞，因此在这种情况下，读者更容易找到她感兴趣的内容。

然而，有时表格是最佳选择。当你有：

- 相对均匀的数据分布在两个维度上。
- 许多具有不同属性的并行项目。

在这些情况下，表格格式正是合适的选择。事实上，紧凑的表格可以提高可读性：

```markdown
交通工具          | 受青睐于     | 优势
---------------- | ------------ | -----------------------------------------------
燕子              | 椰子         | [无负载时速度快][airspeed]
自行车            | Gulch 小姐   | [防风雨][tornado_proofing]
X-34 地行器       | 爱抱怨的农场男孩 | [便宜][tosche_station] 自 XP-38 上市以来

[airspeed]: http://google3/airspeed.h
[tornado_proofing]: http://google3/kansas/
[tosche_station]: http://google3/power_converter.h
```

注意使用了[引用链接](#引用链接)来保持表格单元格的可控性。

## 强烈偏好 Markdown 而非 HTML

请尽可能使用标准 Markdown 语法，避免 HTML hack。如果你似乎无法实现你想要的，请重新考虑你是否真的需要它。除了[大表格](#表格)外，Markdown 几乎满足所有需求。

每一位 HTML hack 都会降低我们 Markdown 代码库的可读性和可移植性。这反过来限制了与其他工具集成的实用性，这些工具可能将源代码作为纯文本呈现或渲染它。参见[理念](02-philosophy.md)。

Gitiles 不渲染 HTML。
