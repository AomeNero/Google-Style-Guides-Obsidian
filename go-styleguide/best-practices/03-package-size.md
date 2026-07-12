---
title: "Go 最佳实践 - 包大小"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Package Size]
---

# Go 最佳实践 - 包大小

如果你正在思考你的 Go 包应该有多大，以及是将相关类型放在同一个包中还是将它们分成不同的包，一个好的起点是 [Go 博客关于包名的文章][blog-pkg-names]。尽管文章标题如此，它不仅仅是关于命名。它包含一些有用的提示，并引用了几篇有用的文章和演讲。

以下是一些其他考虑因素和注意事项。

用户在一页中看到包的 [godoc]，包提供的类型导出的任何方法按其类型分组。Godoc 还将构造函数与其返回的类型分组。如果*客户端代码*可能需要两个不同类型的值相互交互，将它们放在同一个包中可能对用户很方便。

包内的代码可以访问包中的未导出标识符。如果你有几个相关的类型，其*实现*紧密耦合，将它们放在同一个包中可以让你实现这种耦合，而不会用这些细节污染公共 API。这种耦合的一个好的测试是想象两个包的假设用户，其中包涵盖密切相关的主题：如果用户必须导入两个包才能以任何有意义的方式使用其中一个，将它们组合在一起通常是正确的做法。标准库通常很好地展示了这种范围和分层。

话虽如此，将整个项目放在一个包中可能会使该包太大。当某些东西在概念上是不同的，给它自己的小包可以使它更容易使用。客户端已知的包的短名与导出的类型名一起构成有意义的标识符：例如 `bytes.Buffer`、`ring.New`。[包名博客文章][blog-pkg-names] 有更多示例。

Go 风格对文件大小是灵活的，因为维护者可以在不影响调用者的情况下将代码从一个文件移动到同一包中的另一个文件。但作为一般准则：单个文件有数千行或有许多小文件通常不是好主意。没有像某些其他语言那样的"一个类型，一个文件"约定。根据经验，文件应该足够专注，维护者可以知道哪个文件包含某些内容，并且文件应该足够小，一旦在那里就很容易找到。标准库通常将大包拆分为多个源文件，按文件分组相关代码。[package `bytes`] 的源代码是一个很好的例子。包文档很长的包可以选择专门创建一个名为 `doc.go` 的文件，其中包含[包文档](../decisions/03-commentary.md#包注释)、package 声明，没有其他内容，但这不是必需的。

在 Google 代码库和使用 Bazel 的项目中，Go 代码的目录布局与开源 Go 项目不同：你可以在单个目录中有多个 `go_library` 目标。给每个包自己的目录的一个好理由是如果你期望在未来开源你的项目。

一些非权威参考示例来帮助演示这些想法的实际应用：

- 包含一个凝聚想法的小包，不添加也不删除任何东西：

  - [package `csv`][package `csv`]：CSV 数据编码和解码，职责分别在 [reader.go] 和 [writer.go] 之间分配。
  - [package `expvar`][package `expvar`]：白盒程序遥测全部包含在 [expvar.go] 中。

- 包含一个大领域及其多个职责的中等大小包：

  - [package `flag`][package `flag`]：命令行标志管理全部包含在 [flag.go] 中。

- 将几个密切相关的领域跨多个文件划分的大包：

  - [package `http`][package `http`]：HTTP 的核心：[client.go][http-client]，HTTP 客户端支持；[server.go][http-client]，HTTP 服务器支持；[cookie.go]，cookie 管理。
  - [package `os`][package `os`]：跨平台操作系统抽象：[exec.go]，子进程管理；[file.go]，文件管理；[tempfile.go]，临时文件。

另请参阅：

- [测试替身包](02-naming.md#测试替身和辅助包)
- [组织 Go 代码（博客文章）]
- [组织 Go 代码（演示）]

[blog-pkg-names]: https://go.dev/blog/package-names
[package `bytes`]: https://go.dev/src/bytes/
[组织 Go 代码（博客文章）]: https://go.dev/blog/organizing-go-code
[组织 Go 代码（演示）]: https://go.dev/talks/2014/organizeio.slide
[package `csv`]: https://pkg.go.dev/encoding/csv
[reader.go]: https://go.googlesource.com/go/+/refs/heads/master/src/encoding/csv/reader.go
[writer.go]: https://go.googlesource.com/go/+/refs/heads/master/src/encoding/csv/writer.go
[package `expvar`]: https://pkg.go.dev/expvar
[expvar.go]: https://go.googlesource.com/go/+/refs/heads/master/src/expvar/expvar.go
[package `flag`]: https://pkg.go.dev/flag
[flag.go]: https://go.googlesource.com/go/+/refs/heads/master/src/flag/flag.go
[godoc]: https://pkg.go.dev/
[package `http`]: https://pkg.go.dev/net/http
[http-client]: https://go.googlesource.com/go/+/refs/heads/master/src/net/http/client.go
[http-server]: https://go.googlesource.com/go/+/refs/heads/master/src/net/http/server.go
[cookie.go]: https://go.googlesource.com/go/+/refs/heads/master/src/net/http/cookie.go
[package `os`]: https://pkg.go.dev/os
[exec.go]: https://go.googlesource.com/go/+/refs/heads/master/src/os/exec.go
[file.go]: https://go.googlesource.com/go/+/refs/heads/master/src/os/file.go
[tempfile.go]: https://go.googlesource.com/go/+/refs/heads/master/src/os/tempfile.go
