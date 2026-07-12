---
title: "Go 最佳实践 - 全局状态"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Global State]
---

# Go 最佳实践 - 全局状态

库不应强制其客户端使用依赖[全局状态](https://en.wikipedia.org/wiki/Global_variable)的 API。建议它们不要暴露控制所有客户端行为的 API 或导出[包级](https://go.dev/ref/spec#TopLevelDecl)变量作为其 API 的一部分。本节的其余部分将"全局"和"包级状态"同义使用。

相反，如果你的功能维护状态，允许你的客户端创建和使用实例值。

**重要：** 虽然此指导适用于所有开发人员，但对于向其他团队提供库、集成和服务的基础架构提供者来说最为关键。

```go
// Good:
// sidecar 包管理为应用程序提供功能的子进程。
package sidecar

type Registry struct { plugins map[string]*Plugin }

func New() *Registry { return &Registry{plugins: make(map[string]*Plugin)} }

func (r *Registry) Register(name string, p *Plugin) error { ... }
```

你的用户将实例化他们需要的数据（`*sidecar.Registry`），然后将其作为显式依赖传递：

```go
// Good:
package main

func main() {
  sidecars := sidecar.New()
  if err := sidecars.Register("Cloud Logger", cloudlogger.New()); err != nil {
    log.Exitf("Could not setup cloud logger: %v", err)
  }
  cfg := &myapp.Config{Sidecars: sidecars}
  myapp.Run(context.Background(), cfg)
}
```

有不同方法将现有代码迁移为支持依赖传递。你将使用的主要方法是将依赖作为参数传递给构造器、函数、方法或调用链上的结构体字段。

另请参阅：

- [Go Tip #5: Slimming Your Client Libraries](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #24: Use Case-Specific Constructions](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #40: Improving Time Testability with Function Parameters](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #41: Identify Function Call Parameters](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #44: Improving Time Testability with Struct Fields](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #80: Dependency Injection Principles](https://google.github.io/styleguide/go/index.html#gotip)

不支持显式依赖传递的 API 随着客户端数量的增加而变得脆弱：

```go
// Bad:
package sidecar

var registry = make(map[string]*Plugin)

func Register(name string, p *Plugin) error { /* 在注册表中注册插件 */ }
```

考虑在测试中传递依赖使用 sidecar 进行云日志记录的代码会发生什么。

```go
// Bad:
package app

import (
  "cloudlogger"
  "sidecar"
  "testing"
)

func TestEndToEnd(t *testing.T) {
  // 被测系统（SUT）依赖于 sidecar 的生产云日志记录器已被注册。
  ... // 运行 SUT 并检查不变量。
}

func TestRegression_NetworkUnavailability(t *testing.T) {
  // 由于网络分区导致云日志记录器无法工作，我们出现了中断，因此我们添加了回归测试，使用模拟日志记录器网络不可用的测试替身运行 SUT。
  sidecar.Register("cloudlogger", cloudloggertest.UnavailableLogger)
  ... // 运行 SUT 并检查不变量。
}

func TestRegression_InvalidUser(t *testing.T) {
  // 被测系统（SUT）依赖于 sidecar 的生产云日志记录器已被注册。
  //
  // 糟糕。cloudloggertest.UnavailableLogger 仍从上一个测试注册。
  ... // 运行 SUT 并检查不变量。
}
```

Go 测试默认顺序执行，因此上面的测试按以下顺序运行：

1. `TestEndToEnd`
2. `TestRegression_NetworkUnavailability`，覆盖了 cloudlogger 的默认值
3. `TestRegression_InvalidUser`，需要在 `package sidecar` 中注册的 cloudlogger 默认值

这创建了依赖于顺序的测试用例，破坏了使用测试过滤器运行，并防止测试并行运行或分片。

使用全局状态对你和 API 客户端来说都存在缺乏简单答案的问题：

- 如果客户端需要在同一进程空间中使用不同且独立运行的 `Plugin` 集（例如支持多个服务器），会发生什么？

- 如果客户端想在测试中用替代实现替换注册的 `Plugin`，比如[测试替身]，会发生什么？

  如果客户端的测试需要 `Plugin` 实例之间或所有注册插件之间的密封性，会发生什么？

- 如果多个客户端在相同名称下注册 `Plugin`，会发生什么？哪个赢了，如果有的话？

  错误应如何[处理](../decisions/05-errors.md#处理错误)？如果代码 panic 或调用 `log.Fatal`，这对[API 被调用的所有地方都合适](../decisions/06-language.md#不要恐慌)吗？客户端能否在这样做之前验证它不会做坏事？

- 程序启动阶段或生命周期中是否有某些阶段可以调用 `Register`，哪些阶段不能？

  如果在错误时间调用 `Register` 会发生什么？客户端可以在 [`func init`](https://go.dev/ref/spec#Package_initialization) 中、在标志解析之前或在 `main` 之后调用 `Register`。函数被调用的阶段影响错误处理。如果 API 的作者假设 API *仅*在程序初始化期间调用而没有要求，该假设可能会促使作者设计错误处理以通过将 API 建模为类似 `Must` 的函数来[中止程序](#程序初始化)。中止对于可在任何阶段使用的通用库函数不合适。

- 如果客户端和设计者的并发需求不匹配怎么办？

另请参阅：

- [Go Tip #36: Enclosing Package-Level State](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #71: Reducing Parallel Test Flakiness](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #80: Dependency Injection Principles](https://google.github.io/styleguide/go/index.html#gotip)
- 错误处理：[三思而后行](https://docs.python.org/3/glossary.html#term-LBYL) vs [请求宽恕比请求许可更容易](https://docs.python.org/3/glossary.html#term-EAFP)
- [公共 API 的单元测试实践]

全局状态对 [Google 代码库的健康](../guide/01-introduction.md#maintainability)有级联效应。应以**极度审视**对待全局状态。

[全局状态有几种形式](#包状态-api-的主要形式)，你可以使用一些[石蕊测试来识别何时安全](#石蕊测试)。

[公共 API 的单元测试实践]: ../01-overview.md#unit-testing-practices

## 包状态 API 的主要形式

下面列举了一些最常见的有问题 API 形式：

- 顶级变量，无论是否导出。

  ```go
  // Bad:
  package logger

  // Sinks 管理此包日志 API 的默认输出源。此变量应在包初始化时设置，此后永不更改。
  var Sinks []Sink
  ```

  参见[石蕊测试](#石蕊测试)以了解何时安全。

- [服务定位器模式](https://en.wikipedia.org/wiki/Service_locator_pattern)。参见[第一个示例](#全局状态)。服务定位器模式本身没有问题，而是定位器被定义为全局的。

- 用于[回调](https://en.wikipedia.org/wiki/Callback_\(computer_programming\))和类似行为的注册表。

  ```go
  // Bad:
  package health

  var unhealthyFuncs []func

  func OnUnhealthy(f func()) {
    unhealthyFuncs = append(unhealthyFuncs, f)
  }
  ```

- 用于后端、存储、数据访问层和其他系统资源的厚客户端单例。这些通常对服务可靠性造成额外问题。

  ```go
  // Bad:
  package useradmin

  var client pb.UserAdminServiceClientInterface

  func Client() *pb.UserAdminServiceClient {
      if client == nil {
          client = ...  // 设置客户端。
      }
      return client
  }
  ```

> **注意：** Google 代码库中的许多遗留 API 不遵循此指导；事实上，一些 Go 标准库允许通过全局值进行配置。然而，遗留 API 对此指导的违反**[不应被用作先例](../guide/01-introduction.md#local-consistency)**来继续该模式。
>
> 今天投资于适当的 API 设计比以后支付重新设计更好。

## 石蕊测试

[使用上述模式的 API](#包状态-api-的主要形式) 在以下情况下是不安全的：

- 多个函数在同一程序中执行时通过全局状态交互，尽管它们在其他方面是独立的（例如，由不同作者在完全不同的目录中编写）。
- 独立的测试用例通过全局状态彼此交互。
- API 的用户为测试目的被诱惑交换或替换全局状态，特别是用测试替身（如 stub、fake、spy 或 mock）替换状态的任何部分。
- 用户在与全局状态交互时必须考虑特殊的排序要求：`func init`、标志是否已解析等。

在避免上述条件的情况下，有**少数有限情况下这些 API 是安全的**，即当以下任何一项为真时：

- 全局状态在逻辑上是常量（[示例](https://github.com/klauspost/compress/blob/290f4cfacb3eff892555a491e3eeb569a48665e7/zstd/snappy.go#L413)）。
- 包的可观察行为是无状态的。例如，公共函数可能使用私有全局变量作为缓存，但只要调用者无法区分缓存命中和未命中，该函数就是无状态的。
- 全局状态不会泄漏到程序外部的事物，如 sidecar 进程或共享文件系统上的文件。
- 没有可预测行为的期望（[示例](https://pkg.go.dev/math/rand)）。

> **注意：**
> [Sidecar 进程](https://www.oreilly.com/library/view/designing-distributed-systems/9781491983638/ch02.html)可能**不**严格是进程本地的。它们可以并且经常与多个应用程序进程共享。此外，这些 sidecar 通常与外部分布式系统交互。
>
> 此外，除了上述基本考虑之外，相同的无状态、幂等和本地规则将适用于 sidecar 进程本身的代码！

这些安全情况的一个示例是 [`package image`](https://pkg.go.dev/image) 及其 [`image.RegisterFormat`](https://pkg.go.dev/image#RegisterFormat) 函数。考虑上面的石蕊测试应用于典型的解码器，如处理 [PNG](https://pkg.go.dev/image/png) 格式的解码器：

- 对 `package image` API（例如 `image.Decode`）的多次调用使用注册的解码器不会相互干扰，测试也是如此。唯一的例外是 `image.RegisterFormat`，但这被下面的要点缓解。
- 用户不太可能用测试替身替换解码器，因为 PNG 解码器体现了我们代码库偏好真实对象的情况。然而，如果解码器与操作系统资源（例如网络）有状态交互，用户更可能用测试替身替换解码器。
- 注册中的冲突是可能的，尽管在实践中可能很少。
- 解码器是无状态的、幂等的和纯粹的。

## 提供默认实例

虽然不推荐，但如果你需要为用户最大化便利性，提供使用包级状态的简化 API 是可以接受的。

遵循[石蕊测试](#石蕊测试)并遵守以下准则：

1. 包必须提供客户端创建隔离实例的能力，如[上文](#包状态-api-的主要形式)所述。
2. 使用全局状态的公共 API 必须是前一个 API 的薄代理。一个好的例子是 [`http.Handle`](https://pkg.go.dev/net/http#Handle) 内部调用 [`(*http.ServeMux).Handle`](https://pkg.go.dev/net/http#ServeMux.Handle) 在包变量 [`http.DefaultServeMux`](https://pkg.go.dev/net/http#DefaultServeMux) 上。
3. 此包级 API 只能由[二进制构建目标]使用，不能由[库]使用，除非库正在进行重构以支持依赖传递。可由其他包导入的基础架构库不得依赖于它们导入的包的包级状态。

   例如，实现要与其他团队共享的 sidecar 的基础架构提供者应提供 API 以适应：

   ```go
   // Good:
   package cloudlogger

   func New() *Logger { ... }

   func Register(r *sidecar.Registry, l *Logger) {
     r.Register("Cloud Logging", l)
   }
   ```

4. 此包级 API 必须[文档化](06-documentation.md#约定)并强制执行其不变量（例如在程序生命周期的哪个阶段可以调用，是否可以并发使用）。此外，它必须提供 API 将全局状态重置为已知良好的默认值（例如以方便测试）。

[二进制构建目标]: https://github.com/bazelbuild/rules_go/blob/master/docs/go/core/rules.md#go_binary
[库]: https://github.com/bazelbuild/rules_go/blob/master/docs/go/core/rules.md#go_library

另请参阅：

- [Go Tip #36: Enclosing Package-Level State](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #80: Dependency Injection Principles](https://google.github.io/styleguide/go/index.html#gotip)
