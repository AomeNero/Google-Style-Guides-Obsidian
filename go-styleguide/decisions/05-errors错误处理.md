---
title: "Go 风格决策 - 错误处理"
category: "Go"
tags: [Google, Style Guide, Go, Decisions, Errors]
---

# Go 风格决策 - 错误处理

## 返回错误

使用 `error` 来表示函数可能失败。按照惯例，`error` 是最后一个结果参数。

```go
// Good:
func Good() error { /* ... */ }
```

返回 `nil` 错误是表示可能失败的操作成功的习惯方式。如果函数返回错误，调用者必须将所有非错误返回值视为未指定，除非明确另行记录。通常，非错误返回值是它们的零值，但不能假设这一点。

```go
// Good:
func GoodLookup() (*Result, error) {
    // ...
    if err != nil {
        return nil, err
    }
    return res, nil
}
```

返回错误的导出函数应使用 `error` 类型返回它们。具体错误类型容易出现细微的 bug：具体的 `nil` 指针可以被包装到接口中，从而成为非 nil 值（参见[Go FAQ 关于此主题的条目][nil error]）。

```go
// Bad:
func Bad() *os.PathError { /*...*/ }
```

**提示：** 接受 [`context.Context`] 参数的函数通常应返回 `error`，以便调用者可以确定函数运行时 context 是否被取消。

[nil error]: https://golang.org/doc/faq#nil_error

## 错误字符串

错误字符串不应大写（除非以导出名称、专有名词或首字母缩略词开头），也不应以标点结尾。这是因为错误字符串通常在打印给用户之前出现在其他上下文中。

```go
// Bad:
err := fmt.Errorf("Something bad happened.")
```

```go
// Good:
err := fmt.Errorf("something bad happened")
```

另一方面，完整显示消息（日志、测试失败、API 响应或其他 UI）的风格取决于具体情况，但通常应大写。

```go
// Good:
log.Infof("Operation aborted: %v", err)
log.Errorf("Operation aborted: %v", err)
t.Errorf("Op(%q) failed unexpectedly; err=%v", args, err)
```

## 处理错误

遇到错误的代码应就如何处理错误做出深思熟虑的选择。通常不适合使用 `_` 变量丢弃错误。如果函数返回错误，请执行以下操作之一：

- 立即处理和解决错误
- 将错误返回给调用者
- 在特殊情况下，调用 [`log.Fatal`] 或（如果绝对必要）`panic`

**注意：** `log.Fatalf` 不是标准库日志。参见 [#logging]。

在适合忽略或丢弃错误的罕见情况下（例如对 [`(*bytes.Buffer).Write`] 的调用，该调用被记录为永远不会失败），应有随附注释解释为什么这是安全的。

```go
// Good:
var b *bytes.Buffer

n, _ := b.Write(p) // 永远不会返回非 nil 错误
```

有关错误处理的更多讨论和示例，请参阅 [Effective Go](http://golang.org/doc/effective_go.html#errors) 和[最佳实践](../best-practices#error-handling)。

[`(*bytes.Buffer).Write`]: https://pkg.go.dev/bytes#Buffer.Write

## 带内错误

在 C 和类似语言中，函数通常返回 -1、null 或空字符串等值来表示错误或缺失结果。这被称为带内错误处理。

```go
// Bad:
// Lookup 返回 key 的值，如果 key 没有映射则返回 -1。
func Lookup(key string) int
```

未能检查带内错误值可能导致 bug，并可能将错误归因于错误的函数。

```go
// Bad:
// 以下行返回 Parse 因输入值失败的错误，而失败是因为 missingKey 没有映射。
return Parse(Lookup(missingKey))
```

Go 对多返回值的支持提供了更好的解决方案（参见[Effective Go 关于多返回值的部分]）。函数应返回一个额外的值来指示其其他返回值是否有效，而不是要求客户端检查带内错误值。此返回值可以是错误或不需要解释时的布尔值，并且应该是最终返回值。

```go
// Good:
// Lookup 返回 key 的值，如果 key 没有映射则返回 ok=false。
func Lookup(key string) (value string, ok bool)
```

此 API 防止调用者不正确地编写 `Parse(Lookup(key))`，这会导致编译时错误，因为 `Lookup(key)` 有 2 个输出。

以这种方式返回错误鼓励更健壮和显式的错误处理：

```go
// Good:
value, ok := Lookup(key)
if !ok {
    return fmt.Errorf("no value for %q", key)
}
return Parse(value)
```

一些标准库函数（如 `strings` 包中的函数）返回带内错误值。这大大简化了字符串操作代码，但代价是要求程序员更加勤奋。一般来说，Google 代码库中的 Go 代码应返回额外的错误值。

[Effective Go 关于多返回值的部分]: http://golang.org/doc/effective_go.html#multiple-returns

## 缩进错误流

在继续其余代码之前处理错误。这通过使读者能够快速找到正常路径来提高代码的可读性。同样的逻辑适用于任何测试条件然后以终止条件（例如 `return`、`panic`、`log.Fatal`）结束的块。

如果未满足终止条件则运行的代码应出现在 `if` 块之后，不应在 `else` 子句中缩进。

```go
// Good:
if err != nil {
    // 错误处理
    return // 或 continue 等
}
// 正常代码
```

```go
// Bad:
if err != nil {
    // 错误处理
} else {
    // 由于缩进看起来不正常的正常代码
}
```

> **提示：** 如果你将变量用于超过几行代码，通常不值得使用带初始化器的 `if` 样式。在这些情况下，通常最好将声明移出并使用标准 `if` 语句：
>
> ```go
> // Good:
> x, err := f()
> if err != nil {
>   // 错误处理
>   return
> }
> // 使用 x 的大量代码
> // 跨多行
> ```
>
> ```go
> // Bad:
> if x, err := f(); err != nil {
>   // 错误处理
>   return
> } else {
>   // 使用 x 的大量代码
>   // 跨多行
> }
> ```

有关更多详细信息，请参阅 [Go Tip #1: Line of Sight] 和 [TotT: 通过减少嵌套降低代码复杂性](https://testing.googleblog.com/2017/06/code-health-reduce-nesting-reduce.html)。

[Go Tip #1: Line of Sight]: https://google.github.io/styleguide/go/index.html#gotip
