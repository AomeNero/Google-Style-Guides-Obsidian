---
title: "Go 最佳实践 - 错误处理"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Error Handling]
---

# Go 最佳实践 - 错误处理

在 Go 中，[错误是值]；它们由代码创建并由代码消费。错误可以：

- 转换为显示给人类的诊断信息
- 由维护者使用
- 由最终用户解释

错误消息也出现在各种不同的表面上，包括日志消息、错误转储和渲染的 UI。

处理（产生或消费）错误的代码应深思熟虑地这样做。忽略或盲目传播错误返回值可能很诱人。然而，始终值得考虑调用帧中的当前函数是否处于最有效处理错误的位置。这是一个大话题，很难给出分类建议。运用你的判断，但记住以下考虑因素：

- 创建错误值时，决定是否赋予它任何[结构](#错误结构)。
- 处理错误时，考虑[添加信息](#向错误添加信息)，你有但调用者和/或被调用者可能没有。
- 另请参阅关于[错误日志记录](#记录错误)的指导。

虽然忽略错误通常不合适，但在编排相关操作时，通常只有第一个错误是有用的，这是一个合理的例外。Package [`errgroup`] 为一组可以全部失败或被取消的操作提供方便的抽象。

[错误是值]: https://go.dev/blog/errors-are-values
[`errgroup`]: https://pkg.go.dev/golang.org/x/sync/errgroup

另请参阅：

- [Effective Go 关于错误](https://go.dev/doc/effective_go#errors)
- [Go 博客关于错误的文章](https://go.dev/blog/go1.13-errors)
- [Package `errors`](https://pkg.go.dev/errors)
- [Package `upspin.io/errors`](https://commandcenter.blogspot.com/2017/12/error-handling-in-upspin.html)
- [GoTip #89: When to Use Canonical Status Codes as Errors](https://google.github.io/styleguide/go/index.html#gotip)
- [GoTip #48: Error Sentinel Values](https://google.github.io/styleguide/go/index.html#gotip)
- [GoTip #13: Designing Errors for Checking](https://google.github.io/styleguide/go/index.html#gotip)

## 错误结构

如果调用者需要查询错误（例如区分不同的错误条件），赋予错误值结构，以便可以编程方式完成，而不是让调用者执行字符串匹配。此建议适用于生产代码以及关心不同错误条件的测试。

最简单的结构化错误是非参数化的全局值。

```go
type Animal string

var (
    // ErrDuplicate 如果此动物已经被看到则发生。
    ErrDuplicate = errors.New("duplicate")

    // ErrMarsupial 发生是因为我们对澳大利亚以外的有袋动物过敏。
    // 抱歉。
    ErrMarsupial = errors.New("marsupials are not supported")
)

func process(animal Animal) error {
    switch {
    case seen[animal]:
        return ErrDuplicate
    case marsupial(animal):
        return ErrMarsupial
    }
    seen[animal] = true
    // ...
    return nil
}
```

调用者可以简单地将函数的返回错误值与一个已知错误值进行比较：

```go
// Good:
func handlePet(...) {
    switch err := process(an); err {
    case ErrDuplicate:
        return fmt.Errorf("feed %q: %v", an, err)
    case ErrMarsupial:
        // 尝试用朋友恢复。
        alternate = an.BackupAnimal()
        return handlePet(..., alternate, ...)
    }
}
```

上面使用哨兵值，其中错误必须等于（在 `==` 的意义上）预期值。这在许多情况下完全足够。如果 `process` 返回包装的错误（下面讨论），你可以使用 [`errors.Is`]。

```go
// Good:
func handlePet(...) {
    switch err := process(an); {
    case errors.Is(err, ErrDuplicate):
        return fmt.Errorf("feed %q: %v", an, err)
    case errors.Is(err, ErrMarsupial):
        // ...
    }
}
```

不要尝试根据错误的字符串形式区分错误。（参见 [Go Tip #13: Designing Errors for Checking](https://google.github.io/styleguide/go/index.html#gotip) 了解更多。）

```go
// Bad:
func handlePet(...) {
    err := process(an)
    if regexp.MatchString(`duplicate`, err.Error()) {...}
    if regexp.MatchString(`marsupial`, err.Error()) {...}
}
```

如果错误中有调用者需要编程访问的额外信息，理想情况下应以结构化方式呈现。例如，[`os.PathError`] 类型被记录为将失败操作的路径名放在结构体字段中，调用者可以轻松访问。

其他错误结构可以酌情使用，例如包含错误代码和详细字符串的项目结构。[Package `status`][status] 是常见的封装；如果你选择这种方法（你没有义务这样做），使用[规范代码]。参见 [Go Tip #89: When to Use Canonical Status Codes as Errors](https://google.github.io/styleguide/go/index.html#gotip) 了解使用状态代码是否是正确的选择。

[`os.PathError`]: https://pkg.go.dev/os#PathError
[`errors.Is`]: https://pkg.go.dev/errors#Is
[`errors.As`]: https://pkg.go.dev/errors#As
[`package cmp`]: https://pkg.go.dev/github.com/google/go-cmp/cmp
[status]: https://pkg.go.dev/google.golang.org/grpc/status
[规范代码]: https://pkg.go.dev/google.golang.org/grpc/codes

## 向错误添加信息

向错误添加信息时，避免底层错误已经提供的冗余信息。例如，`os` 包已经在其错误中包含路径信息。

```go
// Good:
if err := os.Open("settings.txt"); err != nil {
  return fmt.Errorf("launch codes unavailable: %v", err)
}

// 输出：
//
// launch codes unavailable: open settings.txt: no such file or directory
```

这里，"launch codes unavailable" 向 `os.Open` 错误添加了特定于当前函数上下文的含义，而不会重复底层文件路径信息。

```go
// Bad:
if err := os.Open("settings.txt"); err != nil {
  return fmt.Errorf("could not open settings.txt: %v", err)
}

// 输出：
//
// could not open settings.txt: open settings.txt: no such file or directory
```

如果注释的唯一目的是指示失败而不添加新信息，不要添加注释。错误的存在足以向调用者传达失败。

```go
// Bad:
return fmt.Errorf("failed: %v", err) // 直接返回 err
```

使用 `fmt.Errorf` 包装错误时[在 `%v` 和 `%w` 之间选择](https://go.dev/blog/go1.13-errors#whether-to-wrap)是一个细微的决定，显著影响错误在应用程序中的传播、处理、检查和记录方式。核心原则是使错误值对其观察者有用，无论这些观察者是人类还是代码。

1. **`%v` 用于简单注释或新错误**

   `%v` 动词是用于任何 Go 值（包括错误）的字符串格式化的通用工具。当与 `fmt.Errorf` 一起使用时，它将错误的字符串表示（其 `Error()` 方法返回的内容）嵌入到新的错误值中，丢弃原始错误中的任何结构化信息。使用 `%v` 的示例：

   - 添加有趣、非冗余的上下文：如上面的示例。

   - 记录或显示错误：当主要目标是在日志中或向用户呈现人类可读的错误消息，并且你不打算让调用者编程地 `errors.Is` 或 `errors.As` 错误时（注意：这里通常不推荐 `errors.Unwrap`，因为它不处理多错误）。

   - 创建新的独立错误：有时需要将错误转换为新的错误消息，从而隐藏原始错误的具体信息。这种做法在系统边界特别有益，包括但不限于 RPC、IPC 和存储，我们将特定领域错误转换为规范错误空间。

     ```go
     // Good:
     func (*FortuneTeller) SuggestFortune(context.Context, *pb.SuggestionRequest) (*pb.SuggestionResponse, error) {
       // ...
       if err != nil {
         return nil, fmt.Errorf("couldn't find fortune database: %v", err)
       }
     }
     ```

     我们也可以显式地在上面的示例中注释 RPC 代码 `Internal`。

     ```go
     // Good:
     import (
       "google.golang.org/grpc/codes"
       "google.golang.org/grpc/status"
     )

     func (*FortuneTeller) SuggestFortune(context.Context, *pb.SuggestionRequest) (*pb.SuggestionResponse, error) {
       // ...
       if err != nil {
         // 或者如果故意包装调用者应该解包的错误，使用带 %w 动词的 fmt.Errorf。
         return nil, status.Errorf(codes.Internal, "couldn't find fortune database", status.ErrInternal)
       }
     }
     ```

2. **`%w`（包装）用于编程检查和错误链**

   `%w` 动词专门用于错误包装。它创建一个提供 `Unwrap()` 方法的新错误，允许调用者使用 `errors.Is` 和 `errors.As` 编程检查错误链。使用 `%w` 的示例：

   - 添加上下文同时保留原始错误用于编程检查：这是应用程序辅助函数中的主要用例。你想用额外的上下文（例如失败时正在执行的操作）丰富错误，但仍然允许调用者检查底层错误是否是特定的哨兵错误或类型。

     ```go
     // Good:
     func (s *Server) internalFunction(ctx context.Context) error {
       // ...
       if err != nil {
         return fmt.Errorf("couldn't find remote file: %w", err)
       }
     }
     ```

     这允许高级函数在底层错误是 `fs.ErrNotExist` 时执行 `errors.Is(err, fs.ErrNotExist)`，即使它被包装了。

     在你的系统与外部系统（如 RPC、IPC 或存储）交互的点，通常最好将特定领域错误转换为标准化错误空间（例如 gRPC 状态代码），而不是简单地用 `%w` 包装原始底层错误。客户端通常不关心确切的内部文件系统错误；他们关心规范结果（例如 `Internal`、`NotFound`、`PermissionDenied`）。

   - 当你显式文档化和测试你暴露的底层错误时：如果你的包的 API 保证某些底层错误可以被调用者解包和检查（例如"此函数可能返回包装在更一般错误中的 `ErrInvalidConfig`"），那么 `%w` 是合适的。这构成了你的包契约的一部分。

另请参阅：

- [错误文档约定](06-documentation.md#错误)
- [关于错误包装的博客文章](https://blog.golang.org/go1.13-errors)

## 记录错误

函数有时需要告诉外部系统有关错误而不将其传播给调用者。日志记录是这里明显的选择；但要注意你记录错误的内容和方式。

- 像[好的测试失败消息]一样，日志消息应清楚表达出了什么问题，并通过包含相关信息来帮助维护者诊断问题。

- 避免重复。如果你返回错误，通常最好不要自己记录它，而是让调用者处理它。调用者可以选择记录错误，或者使用 [`rate.Sometimes`] 限制日志记录速率。其他选项包括尝试恢复甚至[停止程序]。在任何情况下，让调用者控制有助于避免日志垃圾。

  然而，这种方法的缺点是任何日志都使用调用者的行坐标写入。

- 小心 [PII]。许多日志接收器不适合作为敏感最终用户信息的目的地。

- 谨慎使用 `log.Error`。ERROR 级别日志记录会导致刷新，比低级别日志记录更昂贵。这可能对你的代码产生严重的性能影响。在错误和警告级别之间决定时，考虑错误级别消息应该是可操作的而不是"更严肃"的最佳实践。

- 在 Google 内部，我们有监控系统，可以设置为比写入日志文件并希望有人注意到更有效的警报。这类似于但不等同于标准库 [package `expvar`]。

[好的测试失败消息]: ../decisions/08-test-failures.md#有用的测试失败
[停止程序]: #程序检查和恐慌
[`rate.Sometimes`]: https://pkg.go.dev/golang.org/x/time/rate#Sometimes
[PII]: https://en.wikipedia.org/wiki/Personal_data
[package `expvar`]: https://pkg.go.dev/expvar

### 自定义详细级别

使用详细日志记录（[`log.V`]）来发挥你的优势。详细日志记录对开发和跟踪很有用。围绕详细级别建立约定可能很有帮助。例如：

- 在 `V(1)` 写入少量额外信息
- 在 `V(2)` 跟踪更多信息
- 在 `V(3)` 转储大型内部状态

为最小化详细日志记录的成本，你应该确保即使 `log.V` 关闭时也不会意外调用昂贵的函数。`log.V` 提供两个 API。更方便的一个有这种意外开销的风险。有疑问时，使用稍微冗长的样式。

```go
// Good:
for _, sql := range queries {
  log.V(1).Infof("Handling %v", sql)
  if log.V(2) {
    log.Infof("Handling %v", sql.Explain())
  }
  sql.Run(...)
}
```

```go
// Bad:
// 即使不打印此日志也调用 sql.Explain。
log.V(2).Infof("Handling %v", sql.Explain())
```

[`log.V`]: https://pkg.go.dev/github.com/golang/glog#V

## 程序初始化

程序初始化错误（如错误的标志和配置）应向上传播到 `main`，`main` 应调用 `log.Exit` 并附带解释如何修复错误的消息。在这些情况下，通常不应使用 `log.Fatal`，因为指向检查的堆栈跟踪不太可能像人类生成的可操作消息那样有用。

## 程序检查和恐慌

如[反对恐慌的决策]中所述，标准错误处理应围绕错误返回值构建。库应优先返回错误给调用者而不是中止程序，特别是对于瞬态错误。

偶尔需要对不变量执行一致性检查，如果违反则终止程序。通常，这只在不变量检查失败意味着内部状态变得不可恢复时才执行。在 Google 代码库中最可靠的方法是调用 `log.Fatal`。在这些情况下使用 `panic` 不可靠，因为延迟函数可能死锁或进一步损坏内部或外部状态。

类似地，抵制恢复恐慌以避免崩溃的诱惑，因为这样做可能导致传播损坏的状态。你离恐慌越远，你对程序状态的了解就越少，程序可能持有锁或其他资源。然后程序可能发展出其他意外的失败模式，使问题更难诊断。与其尝试在代码中处理意外的恐慌，不如使用监控工具来发现意外故障并高优先级修复相关 bug。

**注意：** 标准 [`net/http` 服务器] 违反了此建议并从请求处理程序恢复恐慌。经验丰富的 Go 工程师之间的共识是，这是一个历史错误。如果你从其他语言的应用程序服务器采样服务器日志，通常会发现未处理的大型堆栈跟踪。在你的服务器中避免这个陷阱。

[反对恐慌的决策]: ../decisions/06-language.md#不要恐慌
[`net/http` 服务器]: https://pkg.go.dev/net/http#Server

## 何时恐慌

标准库在 API 滥用时 panic。例如，[`reflect`] 在许多情况下当值以暗示被误解的方式访问时发出 panic。这类似于核心语言 bug 的 panic，例如访问越界的切片元素。代码审查和测试应该发现此类 bug，它们不期望出现在生产代码中。这些 panic 作为不依赖库的不变量检查，因为标准库无法访问 Google 代码库使用的[分级 `log`] 包。

[`reflect`]: https://pkg.go.dev/reflect
[分级 `log`]: ../decisions/07-common-libraries.md#日志

恐慌可能有用的另一种情况，虽然不常见，是作为包的内部实现细节，该包在调用链中始终有匹配的恢复。解析器和类似的深度嵌套、紧密耦合的内部函数组可以从这种设计中受益，其中管道错误返回增加复杂性而没有价值。

此设计的关键属性是这些**恐慌永远不允许跨越包边界**，并且不构成包 API 的一部分。这通常通过顶级延迟函数实现，该函数使用 `recover` 将传播的恐慌转换为公共 API 边界的返回错误。它要求恐慌和恢复的代码区分代码自身引发的恐慌和它不引发的恐慌：

```go
// Good:
type syntaxError struct {
  msg string
}

func parseInt(in string) int {
  n, err := strconv.Atoi(in)
  if err != nil {
    panic(&syntaxError{"not a valid integer"})
  }
}

func Parse(in string) (_ *Node, err error) {
  defer func() {
    if p := recover(); p != nil {
      sErr, ok := p.(*syntaxError)
      if !ok {
        panic(p) // 传播恐慌，因为它超出我们代码的领域。
      }
      err = fmt.Errorf("syntax error: %v", sErr.msg)
    }
  }()
  ... // 解析输入，在内部调用 parseInt 来解析整数
}
```

> **警告：** 使用此模式的代码必须小心管理在这样的 defer 管理部分中运行的代码关联的任何资源（例如关闭、释放或解锁）。
>
> 参见：[Go Tip #81: Avoiding Resource Leaks in API Design]

恐慌也用于编译器无法识别不可达代码时，例如使用 `log.Fatal` 等不会返回的函数时：

```go
// Good:
func answer(i int) string {
    switch i {
    case 42:
        return "yup"
    case 54:
        return "base 13, huh"
    default:
        log.Fatalf("Sorry, %d is not the answer.", i)
        panic("unreachable")
    }
}
```

[不要在标志解析之前调用 `log` 函数。](https://pkg.go.dev/github.com/golang/glog#pkg-overview)如果你必须在包初始化函数（`init` 或 ["must" 函数](../decisions/06-language.md#must-函数)）中死亡，恐慌可以代替致命日志调用。

另请参阅：

- 语言规范中的[处理恐慌]和[运行时恐慌]
- [Defer, Panic, and Recover]
- [On the uses and misuses of panics in Go]

[Go Tip #81: Avoiding Resource Leaks in API Design]: https://google.github.io/styleguide/go/index.html#gotip
[处理恐慌]: https://go.dev/ref/spec#Handling_panics
[运行时恐慌]: https://go.dev/ref/spec#Run_time_panics
[Defer, Panic, and Recover]: https://go.dev/blog/defer-panic-and-recover
[On the uses and misuses of panics in Go]: https://eli.thegreenplace.net/2018/on-the-uses-and-misuses-of-panics-in-go/
