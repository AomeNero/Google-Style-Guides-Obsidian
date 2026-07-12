---
title: "Go 风格决策 - 常用库"
category: "Go"
tags: [Google, Style Guide, Go, Decisions, Common Libraries]
---

# Go 风格决策 - 常用库

## 标志

Go 程序在 Google 代码库中使用[标准 `flag` 包]的内部变体。它有类似的接口，但能与 Google 内部系统良好互操作。Go 二进制文件中的标志名称应优先使用下划线分隔单词，但持有标志值的变量应遵循标准 Go 名称样式（[混合大小写]）。具体来说，标志名称应为蛇形命名法，变量名称应为等效的驼峰命名法。

```go
// Good:
var (
    pollInterval = flag.Duration("poll_interval", time.Minute, "轮询间隔。")
)
```

```go
// Bad:
var (
    poll_interval = flag.Int("pollIntervalSeconds", 60, "轮询间隔（秒）。")
)
```

标志只能在 `package main` 或等效位置定义。

通用包应使用 Go API 配置，而不是通过命令行接口；不要让导入库作为副作用导出新标志。也就是说，优先使用显式函数参数或结构体字段赋值，或者在最严格的审查下，导出全局变量。在极少数情况下需要打破此规则时，标志名称必须清楚地指示它配置的包。

如果你的标志是全局变量，请将它们放在自己的 `var` 组中，紧跟导入部分之后。

有关使用子命令创建[复杂 CLI] 的更多讨论。

另请参阅：

- [本周提示 #45：避免标志，特别是在库代码中][totw-45]
- [Go Tip #10：配置结构体和标志](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #80：依赖注入原则](https://google.github.io/styleguide/go/index.html#gotip)

[标准 `flag` 包]: https://golang.org/pkg/flag/
[混合大小写]: ../guide/02-naming.md#mixedcaps
[复杂 CLI]: ../best-practices#complex-clis
[totw-45]: https://abseil.io/tips/45

## 日志

Go 程序在 Google 代码库中使用标准 [`log`] 包的变体。它有类似但更强大的接口，并能与 Google 内部系统良好互操作。此库的开源版本作为 [package `glog`] 可用，开源 Google 项目可以使用它，但本指南全文将其称为 `log`。

**注意：** 对于异常程序退出，此库使用 `log.Fatal` 中止并显示堆栈跟踪，使用 `log.Exit` 不显示堆栈跟踪停止。标准库中没有 `log.Panic` 函数。

**提示：** `log.Info(v)` 等同于 `log.Infof("%v", v)`，其他日志级别也是如此。当没有格式化要做时，优先使用非格式化版本。

另请参阅：

- 关于[记录错误](../best-practices#error-logging)和[自定义详细级别](../best-practices#vlog)的最佳实践
- 何时以及如何使用日志包[停止程序](../best-practices#checks-and-panics)

[`log`]: https://pkg.go.dev/log
[`log/slog`]: https://pkg.go.dev/log/slog
[package `glog`]: https://pkg.go.dev/github.com/golang/glog
[`log.Exit`]: https://pkg.go.dev/github.com/golang/glog#Exit
[`log.Fatal`]: https://pkg.go.dev/github.com/golang/glog#Fatal

## Context

[`context.Context`] 类型的值携带安全凭据、跟踪信息、截止日期和取消信号跨越 API 和进程边界。与 Google 代码库中使用线程本地存储的 C++ 和 Java 不同，Go 程序沿整个函数调用链显式传递 context，从传入的 RPC 和 HTTP 请求到传出请求。

[`context.Context`]: https://pkg.go.dev/context

当传递给函数或方法时，[`context.Context`] 始终是第一个参数。

```go
func F(ctx context.Context /* 其他参数 */) {}
```

例外情况是：

- 在 HTTP 处理程序中，context 来自 [`req.Context()`](https://pkg.go.dev/net/http#Request.Context)
- 在流式 RPC 方法中，context 来自流

  使用 gRPC 流的代码从生成的服务器类型中的 `Context()` 方法访问 context，该类型实现了 `grpc.ServerStream`。参见 [gRPC 生成代码文档](https://grpc.io/docs/languages/go/generated-code/)。

- 在测试函数中（例如 `TestXXX`、`BenchmarkXXX`、`FuzzXXX`），context 来自 [`(testing.TB).Context()`](https://pkg.go.dev/testing#TB.Context)

- 在其他入口点函数中（参见下面的示例），使用 [`context.Background()`]

  - 在二进制目标中：`main`
  - 在通用代码和库中：`init`

> **注意**：调用链中间的代码很少需要使用 [`context.Background()`] 创建自己的基础 context。始终优先从调用者获取 context，除非是错误的 context。
>
> 你可能会遇到服务器库（Google 的 Go 服务器框架中 Stubby、gRPC 或 HTTP 的实现），它们为每个请求构造新的 context 对象。这些 context 立即填充来自传入请求的信息，因此当传递给请求处理程序时，context 的附加值已从客户端调用者跨网络传播到它。此外，这些 context 的生命周期范围限定为请求的生命周期：当请求完成时，context 被取消。
>
> 除非你正在实现服务器框架，否则不应在库代码中使用 [`context.Background()`] 创建 context。相反，优先使用下面提到的 context 分离（如果存在可用的现有 context）。如果你认为确实需要在入口点函数之外使用 [`context.Background()`]，请在实现之前与 Google Go 风格邮件列表讨论。

[`context.Context`] 在函数中排在第一位的约定也适用于测试辅助函数。

```go
// Good:
func readTestFile(ctx context.Context, t *testing.T, path string) string {}
```

不要向结构体类型添加 context 成员。相反，为需要传递它的类型上的每个方法添加 context 参数。唯一的例外是其签名必须匹配标准库或 Google 控制之外的第三方库中的接口的方法。这种情况非常罕见，应在实现和可读性审查之前与 Google Go 风格邮件列表讨论。

**注意：** Go 1.24 添加了 [`(testing.TB).Context()`] 方法。在测试中，优先使用 [`(testing.TB).Context()`] 而不是 [`context.Background()`] 来提供测试使用的初始 [`context.Context`]。从测试函数体调用的辅助函数、环境或测试替身设置以及其他需要 context 的函数应显式传递一个。

[`(testing.TB).Context()`]: https://pkg.go.dev/testing#TB.Context

Google 代码库中必须在父 context 取消后仍能运行的后台操作的代码可以使用内部包进行分离。关注 [issue #40221](https://github.com/golang/go/issues/40221) 了解开源替代方案的讨论。

由于 context 是不可变的，将同一 context 传递给共享相同截止日期、取消信号、凭据、父跟踪等的多个调用是可以的。

另请参阅：

- [Context 和结构体]

[`context.Background()`]: https://pkg.go.dev/context/#Background
[Context 和结构体]: https://go.dev/blog/context-and-structs

### 自定义 context

不要创建自定义 context 类型或在函数签名中使用 [`context.Context`] 以外的接口。此规则没有例外。

想象一下，如果每个团队都有一个自定义 context。从包 `p` 到包 `q` 的每个函数调用都必须确定如何将 `p.Context` 转换为 `q.Context`，对于所有包对 `p` 和 `q`。这对人类来说是不切实际且容易出错的，它使得添加 context 参数的自动化重构几乎不可能。

如果你有应用程序数据要传递，请将其放在参数中、receiver 中、全局变量中，或者如果它确实属于那里，则放在 `Context` 值中。创建你自己的 context 类型是不可接受的，因为它破坏了 Go 团队使 Go 程序在生产中正常工作的能力。

## crypto/rand

不要使用 `math/rand` 包生成密钥，即使是临时密钥。如果未设置种子，生成器是完全可预测的。以 `time.Nanoseconds()` 设置种子，只有几位熵。相反，使用 `crypto/rand` 的 Reader，如果你需要文本，打印为十六进制或 base64。

```go
// Good:
import (
    "crypto/rand"
    // "encoding/base64"
    // "encoding/hex"
    "fmt"

    // ...
)

func Key() string {
    buf := make([]byte, 16)
    if _, err := rand.Read(buf); err != nil {
        log.Fatalf("Out of randomness, should never happen: %v", err)
    }
    return fmt.Sprintf("%x", buf)
    // 或 hex.EncodeToString(buf)
    // 或 base64.StdEncoding.EncodeToString(buf)
}
```

**注意：** `log.Fatalf` 不是标准库日志。参见 [#logging]。
