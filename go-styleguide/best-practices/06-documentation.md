---
title: "Go 最佳实践 - 文档"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Documentation]
---

# Go 最佳实践 - 文档

## 约定

本节补充决策文档的[注释]部分。

以熟悉风格记录的 Go 代码比错误记录或根本没有记录的代码更容易阅读且不太可能被误用。可运行的[示例]显示在 Godoc 和代码搜索中，是解释如何使用代码的绝佳方式。

[示例]: ../decisions/03-commentary.md#examples

### 参数和配置

并非每个参数都必须在文档中枚举。这适用于：

- 函数和方法参数
- 结构体字段
- 选项 API

记录容易出错或不明显的字段和参数，说明为什么它们值得注意。

在以下代码片段中，突出的注释几乎没有向读者添加有用信息：

```go
// Bad:
// Sprintf 根据格式说明符格式化并返回结果字符串。
//
// format 是格式，data 是插值数据。
func Sprintf(format string, data ...any) string
```

然而，此代码片段演示了类似于前一个的代码场景，但注释说明了某些不明显或对读者有实质性帮助的内容：

```go
// Good:
// Sprintf 根据格式说明符格式化并返回结果字符串。
//
// 提供的数据用于插值格式字符串。如果数据与预期格式动词不匹配或数据量不满足格式规范，函数将在输出字符串中内联格式错误警告，如上面的格式错误部分所述。
func Sprintf(format string, data ...any) string
```

在选择记录内容和深度时，考虑你可能的受众。维护者、团队新人、外部用户，甚至六个月后的你自己可能与你首次编写文档时的想法略有不同。

另请参阅：

- [GoTip #41: Identify Function Call Parameters]
- [GoTip #51: Patterns for Configuration]

[注释]: ../decisions/03-commentary.md
[GoTip #41: Identify Function Call Parameters]: https://google.github.io/styleguide/go/index.html#gotip
[GoTip #51: Patterns for Configuration]: https://google.github.io/styleguide/go/index.html#gotip

### Context

context 参数的取消会中断提供给它的函数，这是隐含的。如果函数可以返回错误，通常是 `ctx.Err()`。

此事实不需要重申：

```go
// Bad:
// Run 执行工作者的运行循环。
//
// 该方法将处理工作直到 context 被取消，并相应地返回错误。
func (Worker) Run(ctx context.Context) error
```

因为这是隐含的，以下更好：

```go
// Good:
// Run 执行工作者的运行循环。
func (Worker) Run(ctx context.Context) error
```

当 context 行为不同或不明显时，如果以下任何一项为真，应明确记录。

- 当 context 被取消时，函数返回 `ctx.Err()` 以外的错误：

  ```go
  // Good:
  // Run 执行工作者的运行循环。
  //
  // 如果 context 被取消，Run 返回 nil 错误。
  func (Worker) Run(ctx context.Context) error
  ```

- 函数有其他可能中断它或影响生命周期的机制：

  ```go
  // Good:
  // Run 执行工作者的运行循环。
  //
  // Run 处理工作直到 context 被取消或调用 Stop。
  // Context 取消在内部异步处理：run 可能在所有工作停止之前返回。
  // Stop 方法是同步的，等待运行循环的所有操作完成。使用 Stop 进行优雅关闭。
  func (Worker) Run(ctx context.Context) error

  func (Worker) Stop()
  ```

- 函数对 context 生命周期、血统或附加值有特殊期望：

  ```go
  // Good:
  // NewReceiver 开始接收发送到指定队列的消息。
  // context 不应有截止时间。
  func NewReceiver(ctx context.Context) *Receiver

  // Principal 返回进行调用的一方的可读名称。
  // context 必须有来自 security.NewContext 的附加值。
  func Principal(ctx context.Context) (name string, ok bool)
  ```

  **警告：** 避免设计向调用者提出此类要求（如 context 没有截止时间）的 API。上面只是如果无法避免时如何记录的示例，不是对该模式的认可。

### 并发

Go 用户假设概念上只读操作对并发使用是安全的，不需要额外同步。

此 Godoc 中关于并发的额外说明可以安全删除：

```go
// Len 返回缓冲区未读部分的字节数；
// b.Len() == len(b.Bytes())。
//
// 可以安全地由多个 goroutine 并发调用。
func (*Buffer) Len() int
```

然而，变更操作不假设对并发使用安全，需要用户考虑同步。

类似地，这里关于并发的额外说明可以安全删除：

```go
// Grow 增长缓冲区的容量。
//
// 不能安全地由多个 goroutine 并发调用。
func (*Buffer) Grow(n int)
```

如果以下任何一项为真，强烈鼓励文档。

- 不清楚操作是只读还是变更：

  ```go
  // Good:
  package lrucache

  // Lookup 从缓存中返回与键关联的数据。
  //
  // 此操作对并发使用不安全。
  func (*Cache) Lookup(key string) (data []byte, ok bool)
  ```

  为什么？查找键时的缓存命中会在内部修改 LRU 缓存。这对所有读者来说可能不明显。

- API 提供同步：

  ```go
  // Good:
  package fortune_go_proto

  // NewFortuneTellerClient 返回 FortuneTeller 服务的 *rpc.Client。
  // 可以安全地由多个 goroutine 同时使用。
  func NewFortuneTellerClient(cc *rpc.ClientConn) *FortuneTellerClient
  ```

  为什么？Stubby 提供同步。

  **注意：** 如果 API 是类型，并且 API 整体提供同步，通常只有类型定义记录语义。

- API 消费用户实现的接口类型，并且接口的消费者有特定的并发要求：

  ```go
  // Good:
  package health

  // Watcher 报告某个实体（通常是后端服务）的健康状况。
  //
  // Watcher 方法可以安全地由多个 goroutine 同时使用。
  type Watcher interface {
      // Watch 当 Watcher 的状态改变时在传入的 channel 上发送 true。
      Watch(changed chan<- bool) (unwatch func())

      // Health 如果被监视的实体健康则返回 nil，或返回解释实体不健康原因的非 nil 错误。
      Health() error
  }
  ```

  为什么？API 是否可以安全地由多个 goroutine 使用是其契约的一部分。

### 清理

记录 API 有的任何显式清理要求。否则，调用者不会正确使用 API，导致资源泄漏和其他可能的 bug。

指出由调用者负责的清理：

```go
// Good:
// NewTicker 返回一个新的 Ticker，包含一个 channel，将在每个 tick 后在 channel 上发送当前时间。
//
// 完成后调用 Stop 释放 Ticker 的关联资源。
func NewTicker(d Duration) *Ticker

func (*Ticker) Stop()
```

如果如何清理资源可能不清楚，请解释：

```go
// Good:
// Get 向指定 URL 发出 GET 请求。
//
// 当 err 为 nil 时，resp 始终包含非 nil 的 resp.Body。
// 读取完成后，调用者应关闭 resp.Body。
//
//    resp, err := http.Get("http://example.com/")
//    if err != nil {
//        // 处理错误
//    }
//    defer resp.Body.Close()
//    body, err := io.ReadAll(resp.Body)
func (c *Client) Get(url string) (resp *Response, err error)
```

另请参阅：

- [GoTip #110: Don't Mix Exit With Defer]

[GoTip #110: Don't Mix Exit With Defer]: https://google.github.io/styleguide/go/index.html#gotip

### 错误

记录你的函数返回给调用者的重要错误哨兵值或错误类型，以便调用者可以预期在其代码中处理什么类型的条件。

```go
// Good:
package os

// Read 从文件中读取最多 len(b) 字节并将其存储在 b 中。它返回读取的字节数和遇到的任何错误。
//
// 在文件末尾，Read 返回 0, io.EOF。
func (*File) Read(b []byte) (n int, err error) {
```

当函数返回特定错误类型时，正确注明错误是否是指针接收器：

```go
// Good:
package os

type PathError struct {
    Op   string
    Path string
    Err  error
}

// Chdir 将当前工作目录更改为命名目录。
//
// 如果有错误，它将是 *PathError 类型。
func Chdir(dir string) error {
```

记录返回的值是否是指针接收器使调用者能够使用 [`errors.Is`]、[`errors.As`] 和 [`package cmp`] 正确比较错误。这是因为非指针值不等同于指针值。

**注意：** 在 `Chdir` 示例中，返回类型写为 `error` 而不是 `*PathError`，原因是 [nil 接口值的工作方式](https://go.dev/doc/faq#nil_error)。

当行为适用于包中的大多数错误时，在[包文档](../decisions/03-commentary.md#包注释)中记录整体错误约定：

```go
// Good:
// os 包提供平台无关的操作系统功能接口。
//
// 通常，错误中有更多信息可用。例如，如果接受文件名的调用（如 Open 或 Stat）失败，错误在打印时将包含失败的文件名，并且将是 *PathError 类型，可以解包以获取更多信息。
package os
```

这些方法的深思熟虑的应用可以不费力地[向错误添加额外信息](#向错误添加信息)，并帮助调用者避免添加冗余注释。

另请参阅：

- [Go Tip #106: Error Naming Conventions](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #89: When to Use Canonical Status Codes as Errors](https://google.github.io/styleguide/go/index.html#gotip)

## 预览

Go 提供了一个[文档服务器](https://pkg.go.dev/golang.org/x/pkgsite/cmd/pkgsite)。建议在代码审查过程之前和期间预览你的代码生成的文档。这有助于验证 [godoc 格式]是否正确渲染。

[godoc 格式]: #godoc-格式

## Godoc 格式

[Godoc] 提供了一些特定语法来[格式化文档]。

- 需要空行来分隔段落：

  ```go
  // Good:
  // LoadConfig 从命名文件中读取配置。
  //
  // 参见 some/shortlink 了解配置文件格式详细信息。
  ```

- 测试文件可以包含[可运行示例]，这些示例附在 godoc 中的相应文档中：

  ```go
  // Good:
  func ExampleConfig_WriteTo() {
    cfg := &Config{
      Name: "example",
    }
    if err := cfg.WriteTo(os.Stdout); err != nil {
      log.Exitf("Failed to write config: %s", err)
    }
    // Output:
    // {
    //   "name": "example"
    // }
  }
  ```

- 额外缩进两格的行会按原样格式化：

  ```go
  // Good:
  // Update 在原子事务中运行函数。
  //
  // 这通常与匿名 TransactionFunc 一起使用：
  //
  //   if err := db.Update(func(state *State) { state.Foo = bar }); err != nil {
  //     //...
  //   }
  ```

  然而，请注意，将代码放在可运行示例中通常比包含在注释中更合适。

  这种按原样格式化可以用于 godoc 不原生支持的格式，如列表和表格：

  ```go
  // Good:
  // LoadConfig 从命名文件中读取配置。
  //
  // LoadConfig 以特殊方式处理以下键：
  //   "import" 将使此配置继承自命名文件。
  //   "env" 如果存在将填充系统环境。
  ```

- 以大写字母开头、除括号和逗号外不包含标点、后跟另一段落的单行被格式化为标题：

  ```go
  // Good:
  // 以下行被格式化为标题。
  //
  // 使用标题
  //
  // 标题带有自动生成的锚标签，便于链接。
  ```

[Godoc]: https://pkg.go.dev/
[格式化文档]: https://go.dev/doc/comment
[可运行示例]: ../decisions/03-commentary.md#examples

## 信号增强

有时一行代码看起来像常见的东西，但实际上不是。最好的例子之一是 `err == nil` 检查（因为 `err != nil` 更常见）。以下两个条件检查很难区分：

```go
// Good:
if err := doSomething(); err != nil {
    // ...
}
```

```go
// Bad:
if err := doSomething(); err == nil {
    // ...
}
```

你可以通过添加注释来"增强"条件的信号：

```go
// Good:
if err := doSomething(); err == nil { // 如果没有错误
    // ...
}
```

注释引起了对条件差异的注意。
