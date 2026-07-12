---
title: "Go 最佳实践 - 变量声明"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Variable Declarations]
---

# Go 最佳实践 - 变量声明

## 初始化

为保持一致性，当用非零值初始化新变量时，优先使用 `:=` 而不是 `var`。

```go
// Good:
i := 42
```

```go
// Bad:
var i = 42
```

## 声明零值变量

以下声明使用[零值]：

```go
// Good:
var (
    coords Point
    magic  [4]byte
    primes []int
)
```

[零值]: https://golang.org/ref/spec#The_zero_value

当你想传达一个**准备好供以后使用**的空值时，应使用零值声明。使用带有显式初始化的复合字面量可能很笨重：

```go
// Bad:
var (
    coords = Point{X: 0, Y: 0}
    magic  = [4]byte{0, 0, 0, 0}
    primes = []int(nil)
)
```

零值声明的一个常见应用是在反序列化时使用变量作为输出：

```go
// Good:
var coords Point
if err := json.Unmarshal(data, &coords); err != nil {
```

当你需要指针类型的变量时，使用以下形式的零值也是可以的：

```go
// Good:
msg := new(pb.Bar) // 或 "&pb.Bar{}"
if err := proto.Unmarshal(data, msg); err != nil {
```

如果你的结构体需要锁或其他[不能复制](../decisions/06-language.md#复制)的字段，你可以使其成为值类型以利用零值初始化。这确实意味着包含类型现在必须通过指针而不是值传递。类型上的方法必须使用指针接收器。

```go
// Good:
type Counter struct {
    // 此字段不必是 "*sync.Mutex"。但是，用户现在必须在彼此之间传递 *Counter 对象，而不是 Counter。
    mu   sync.Mutex
    data map[string]int64
}

// 注意这必须是指针接收器以防止复制。
func (c *Counter) IncrementBy(name string, n int64)
```

即使复合体包含此类不可复制的字段，也可以将值类型用于复合体（如结构体和数组）的本地变量。但是，如果函数返回复合体，或者对它的所有访问最终都需要取地址，则最好一开始就将变量声明为指针类型。类似地，protobuf 消息应声明为指针类型。

```go
// Good:
func NewCounter(name string) *Counter {
    c := new(Counter) // "&Counter{}" 也可以。
    registerCounter(name, c)
    return c
}

var msg = new(pb.Bar) // 或 "&pb.Bar{}"。
```

这是因为 `*pb.Something` 满足 [`proto.Message`] 而 `pb.Something` 不满足。

```go
// Bad:
func NewCounter(name string) *Counter {
    var c Counter
    registerCounter(name, &c)
    return &c
}

var msg = pb.Bar{}
```

[`proto.Message`]: https://pkg.go.dev/google.golang.org/protobuf/proto#Message

> **重要：** Map 类型在修改之前必须显式初始化。然而，从零值 map 读取是完全可以的。
>
> 对于 map 和切片类型，如果代码特别性能敏感，并且你事先知道大小，请参阅[大小提示](#大小提示)部分。

## 复合字面量

以下是[复合字面量]声明：

```go
// Good:
var (
    coords   = Point{X: x, Y: y}
    magic    = [4]byte{'I', 'W', 'A', 'D'}
    primes   = []int{2, 3, 5, 7, 11}
    captains = map[string]string{"Kirk": "James Tiberius", "Picard": "Jean-Luc"}
)
```

当你知道初始元素或成员时，应使用复合字面量声明值。

相比之下，使用复合字面量声明空的或无成员的值可能比[零值初始化](#声明零值变量)在视觉上更嘈杂。

当你需要指向零值的指针时，有两个选择：空复合字面量和 `new`。两者都可以，但 `new` 关键字可以提醒读者，如果需要非零值，复合字面量将不起作用：

```go
// Good:
var (
  buf = new(bytes.Buffer) // 非空缓冲区使用构造函数初始化。
  msg = new(pb.Message) // 非空 proto 消息使用构建器或逐个设置字段初始化。
)
```

[复合字面量]: https://golang.org/ref/spec#Composite_literals

## 大小提示

以下声明利用大小提示来预分配容量：

```go
// Good:
var (
    // 目标文件系统的首选缓冲区大小：st_blksize。
    buf = make([]byte, 131072)
    // 通常每次运行处理 8-10 个元素（16 是安全假设）。
    q = make([]Node, 0, 16)
    // 每个分片处理 shardSize（通常 32000+）个元素。
    seen = make(map[string]bool, shardSize)
)
```

大小提示和预分配是**与代码及其集成的实证分析相结合**时的重要步骤，用于创建性能敏感和资源高效的代码。

大多数代码不需要大小提示或预分配，可以允许运行时根据需要增长切片或 map。当最终大小已知时（例如在 map 和切片之间转换时）预分配是可以接受的，但这不是可读性要求，在小情况下可能不值得增加杂乱。

**警告：** 预分配比你需要的更多内存可能浪费内存甚至损害性能。有疑问时，请参阅 [GoTip #3: Benchmarking Go Code]，并默认使用[零初始化](#声明零值变量)或[复合字面量声明](#复合字面量)。

[GoTip #3: Benchmarking Go Code]: https://google.github.io/styleguide/go/index.html#gotip

## Channel 方向

在可能的情况下指定 [channel 方向]。

```go
// Good:
// sum 计算所有值的总和。它从 channel 读取直到 channel 关闭。
func sum(values <-chan int) int {
    // ...
}
```

这防止了没有指定时可能发生的随意编程错误：

```go
// Bad:
func sum(values chan int) (out int) {
    for v := range values {
        out += v
    }
    // values 必须已经关闭才能到达此代码，这意味着第二次关闭会触发 panic。
    close(values)
}
```

当指定方向时，编译器会捕获此类简单错误。它还有助于向类型传达所有权度量。

另请参阅 Bryan Mills 的演讲"重新思考经典并发模式"：[幻灯片][rethinking-concurrency-slides] [视频][rethinking-concurrency-video]。

[rethinking-concurrency-slides]: https://drive.google.com/file/d/1nPdvhB0PutEJzdCq5ms6UI58dp50fcAN/view?usp=sharing
[rethinking-concurrency-video]: https://www.youtube.com/watch?v=5zXAHh5tJqQ
[channel 方向]: https://go.dev/ref/spec#Channel_types
