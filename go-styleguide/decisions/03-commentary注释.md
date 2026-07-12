---
title: "Go 风格决策 - 注释"
category: "Go"
tags: [Google, Style Guide, Go, Decisions, Commentary]
---

# Go 风格决策 - 注释

围绕注释的约定（包括注释什么、使用什么样式、如何提供可运行示例等）旨在支持阅读公共 API 文档的体验。有关更多信息，请参阅 [Effective Go](http://golang.org/doc/effective_go.html#commentary)。

最佳实践文档的[文档约定]部分对此进行了进一步讨论。

**最佳实践：** 在开发和代码审查期间使用[文档预览]来查看文档和可运行示例是否有用以及是否按你期望的方式呈现。

**提示：** Godoc 使用很少的特殊格式；列表和代码片段通常应缩进以避免换行。除了缩进外，通常应避免装饰。

[文档预览]: ../best-practices#documentation-preview
[文档约定]: ../best-practices#documentation-conventions

## 注释行长度

Go 中的注释没有固定的[行长度]。

[行长度]: ../guide/03-formatting.md#行长度

长注释行应换行以确保源代码在不执行注释行自动换行的工具中可读。如果你不确定在哪里换行，80 或 100 列是常见的选择。然而，这不是硬性限制；在某些情况下，打断长文字文本是有害的。没有特定列宽换行的要求。目标是在文件内保持[一致](../guide/01-introduction.md#consistency)。

参见这篇[Go 博客关于文档的文章]了解更多关于注释的信息。

[Go 博客关于文档的文章]: https://blog.golang.org/godoc-documenting-go-code

```text
# Good:
// 这是一个注释段落。
// 单个行的长度在 Godoc 中无关紧要；
// 但换行的选择使其在窄屏幕上易于阅读。
//
// 不要太担心长 URL：
// https://supercalifragilisticexpialidocious.example.com:8080/Animalia/Chordata/Mammalia/Rodentia/Geomyoidea/Geomyidae/
//
// 类似地，如果你有其他信息会因过多换行而变得尴尬，
// 请运用你的判断，如果有助于而不是阻碍理解，可以包含长行。
```

避免将大量文本放在单行上的注释，这对读者体验很差。

```text
# Bad:
// 这是一个注释段落。虽然一些代码编辑器和查看器会为读者换行段落，但其他编辑器会显示非常长的行，会溢出大多数窗口并需要用户水平滚动。此外，即使在能够显示整行的屏幕上，阅读较窄的段落也比非常宽的段落更容易。
//
// 不要太担心长 URL：
// https://supercalifragilisticexpialidocious.example.com:8080/Animalia/Chordata/Mammalia/Rodentia/Geomyoidea/Geomyidae/
```

## 文档注释

所有顶级导出名称都必须有文档注释，具有不明显行为或含义的未导出类型或函数声明也应如此。这些注释应是[完整句子]，以被描述对象的名称开头。可以在名称前加冠词（"a"、"an"、"the"）使其读起来更自然。

```go
// Good:
// Request 表示运行命令的请求。
type Request struct { ...

// Encode 将 req 的 JSON 编码写入 w。
func Encode(w io.Writer, req *Request) { ...
```

文档注释出现在 [Godoc](https://pkg.go.dev/) 中并被 IDE 显示，因此应为使用该包的任何人编写。

[完整句子]: #comment-sentences

文档注释适用于后面的符号，如果出现在结构体中则适用于字段组。

```go
// Good:
// Options 配置组管理服务。
type Options struct {
    // 通用设置：
    Name  string
    Group *FooGroup

    // 依赖：
    DB *sql.DB

    // 自定义：
    LargeGroupThreshold int // 可选；默认值：10
    MinimumMembers      int // 可选；默认值：2
}
```

**最佳实践：** 如果你有未导出代码的文档注释，请遵循与导出代码相同的约定（即以未导出名称开头注释）。这使得以后可以轻松地通过在注释和代码中将未导出名称替换为新导出的名称来导出它。

## 注释句子

作为完整句子的注释应像标准英语句子一样大写和加标点。（作为例外，如果其他方面清晰，以未大写的标识符名开头句子是可以的。这种情况最好只在段落开头使用。）

作为句子片段的注释没有此类标点或大写要求。

[文档注释]应始终是完整句子，因此应始终大写和加标点。简单的行尾注释（特别是对于结构体字段）可以是简单的短语，假设字段名是主语。

```go
// Good:
// Server 处理从莎士比亚全集中提供引用的服务。
type Server struct {
    // BaseDir 指向莎士比亚作品存储的基础目录。
    //
    // 目录结构应如下：
    //   {BaseDir}/manifest.json
    //   {BaseDir}/{name}/{name}-part{number}.txt
    BaseDir string

    WelcomeMessage  string // 用户登录时显示
    ProtocolVersion string // 与传入请求对照检查
    PageLength      int    // 打印时每页行数（可选；默认值：20）
}
```

[文档注释]: #doc-comments

## 示例

包应清楚地记录其预期用法。尝试提供[可运行示例]；示例显示在 Godoc 中。可运行示例属于测试文件，而不是生产源文件。参见此示例（[Godoc]、[源代码]）。

[可运行示例]: http://blog.golang.org/examples
[Godoc]: https://pkg.go.dev/time#example-Duration
[源代码]: https://cs.opensource.google/go/go/+/HEAD:src/time/example_test.go

如果提供可运行示例不可行，可以在代码注释中提供示例代码。与注释中的其他代码和命令行片段一样，它应遵循标准格式约定。

## 命名结果参数

命名参数时，考虑函数签名在 Godoc 中的显示方式。函数本身的名称和结果参数的类型通常足够清晰。

```go
// Good:
func (n *Node) Parent1() *Node
func (n *Node) Parent2() (*Node, error)
```

如果函数返回两个或多个相同类型的参数，添加名称可能很有用。

```go
// Good:
func (n *Node) Children() (left, right *Node, err error)
```

如果调用者必须对特定结果参数采取行动，命名它们可以帮助暗示行动是什么：

```go
// Good:
// WithTimeout 返回一个 context，将在从现在起不超过 d 持续时间后被取消。
//
// 调用者必须安排在不再需要 context 时调用返回的取消函数，以防止资源泄漏。
func WithTimeout(parent Context, d time.Duration) (ctx Context, cancel func())
```

在上面的代码中，取消是调用者必须采取的特定行动。然而，如果结果参数仅写为 `(Context, func())`，则"取消函数"的含义将不清楚。

当名称产生[不必要重复](#repetitive-with-type)时，不要使用命名结果参数。

```go
// Bad:
func (n *Node) Parent1() (node *Node)
func (n *Node) Parent2() (node *Node, err error)
```

不要为了在函数内避免声明变量而命名结果参数。这种做法以轻微实现简洁为代价导致了不必要的 API 冗长。

[裸返回]仅在小函数中可接受。一旦是中等大小的函数，请明确返回值。同样，不要仅仅因为命名结果参数使你能够使用裸返回就命名它们。[清晰性](../guide/01-introduction.md#clarity)始终比在函数中节省几行更重要。

如果必须在延迟闭包中更改结果参数的值，命名结果参数始终是可接受的。

> **提示：** 类型在函数签名中通常比名称更清晰。[GoTip #38: Functions as Named Types] 演示了这一点。
>
> 在上面的 [`WithTimeout`] 中，实际代码在结果参数列表中使用 [`CancelFunc`] 而不是原始 `func()`，并且几乎不需要文档。

[裸返回]: https://tour.golang.org/basics/7
[GoTip #38: Functions as Named Types]: https://google.github.io/styleguide/go/index.html#gotip
[`WithTimeout`]: https://pkg.go.dev/context#WithTimeout
[`CancelFunc`]: https://pkg.go.dev/context#CancelFunc

## 包注释

包注释必须出现在 package 子句正上方，注释和包名之间没有空行。示例：

```go
// Good:
// math 包提供基本常量和数学函数。
//
// 此包不保证跨架构的位相同结果。
package math
```

每个包必须有一个包注释。如果包由多个文件组成，则其中一个文件应有包注释。

`main` 包的注释形式略有不同，其中 BUILD 文件中 `go_binary` 规则的名称代替了包名。

```go
// Good:
// seed_generator 命令是一个实用工具，从一组 JSON 研究配置生成 Finch 种子文件。
package main
```

只要二进制文件的名称与 BUILD 文件中完全一致，其他样式的注释也可以。当二进制文件名是第一个词时，即使它不严格匹配命令行调用的拼写，也必须大写。

```go
// Good:
// Binary seed_generator ...
// Command seed_generator ...
// Program seed_generator ...
// The seed_generator command ...
// The seed_generator program ...
// Seed_generator ...
```

提示：

- 示例命令行调用和 API 用法可以是有用的文档。对于 Godoc 格式，缩进包含代码的注释行。

- 如果没有明显的主文件，或者包注释特别长，可以将文档注释放在名为 `doc.go` 的文件中，仅包含注释和 package 子句。

- 多行注释可以代替多个单行注释。如果文档包含可能有用的部分（如示例命令行（对于二进制文件）和模板示例），可以从源文件中复制和粘贴，这主要很有用。

  ```go
  // Good:
  /*
  seed_generator 命令是一个实用工具，从一组 JSON 研究配置生成 Finch 种子文件。

      seed_generator *.json | base64 > finch-seed.base64
  */
  package template
  ```

- 面向维护者且适用于整个文件的注释通常放在导入声明之后。这些不会在 Godoc 中显示，不受上述包注释规则的约束。
