---
title: "Go 最佳实践 - 测试"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Tests]
---

# Go 最佳实践 - 测试

## 将测试留给 `Test` 函数

Go 区分"测试辅助函数"和"断言辅助函数"：

- **测试辅助函数**是执行设置或清理任务的函数。测试辅助函数中发生的所有失败都应该是环境的失败（不是被测代码的失败）——例如当测试数据库无法启动，因为此机器上没有更多空闲端口时。对于此类函数，调用 `t.Helper` 通常适合将它们[标记为测试辅助函数]。参见[测试辅助函数中的错误处理]了解更多详细信息。

- **断言辅助函数**是检查系统正确性并在未满足期望时使测试失败的函数。断言辅助函数在 Go 中[不被认为是习惯用法]。

测试的目的是报告被测代码的通过/失败条件。使测试失败的理想位置是在 `Test` 函数本身内，因为这确保[失败消息]和测试逻辑是清晰的。

[标记为测试辅助函数]: ../decisions/09-test-structure.md#测试辅助函数
[测试辅助函数中的错误处理]: #测试辅助函数中的错误处理
[不被认为是习惯用法]: ../decisions/08-test-failures.md#断言库
[失败消息]: ../decisions/08-test-failures.md#有用的测试失败

随着测试代码的增长，可能需要将某些功能提取到单独的函数中。标准软件工程考虑仍然适用，因为*测试代码仍然是代码*。如果功能不与测试框架交互，则所有通常的规则都适用。然而，当公共代码与框架交互时，必须小心避免可能导致无信息失败消息和不可维护测试的常见陷阱。

如果许多单独的测试用例需要相同的验证逻辑，按以下方式之一安排测试，而不是使用断言库或复杂的验证函数：

- 内联逻辑（验证和失败）在 `Test` 函数中，即使它是重复的。这在简单情况下效果最好。
- 如果输入相似，考虑将它们统一为[表驱动测试]，同时将逻辑内联在循环中。这有助于避免重复，同时将验证和失败保留在 `Test` 中。
- 如果有多个调用者需要相同的验证函数但表测试不合适（通常因为输入不够简单或验证作为操作序列的一部分需要），安排验证函数返回值（通常是 `error`）而不是接受 `testing.T` 参数并使用它使测试失败。使用 `Test` 中的逻辑来决定是否失败，并提供[有用的测试失败]。你还可以创建测试辅助函数来提取公共样板设置代码。

最后一点概述的设计保持了正交性。例如，[package `cmp`] 不是为了使测试失败，而是为了比较（和差异）值。因此它不需要知道比较是在什么上下文中进行的，因为调用者可以提供上下文。如果你的公共测试代码为你的数据类型提供了 `cmp.Transformer`，这通常是最简单的设计。对于其他验证，考虑返回 `error` 值。

```go
// Good:
// polygonCmp 返回一个 cmp.Option，将 s2 几何对象等同于某个小的浮点误差。
func polygonCmp() cmp.Option {
    return cmp.Options{
        cmp.Transformer("polygon", func(p *s2.Polygon) []*s2.Loop { return p.Loops() }),
        cmp.Transformer("loop", func(l *s2.Loop) []s2.Point { return l.Vertices() }),
        cmpopts.EquateApprox(0.00000001, 0),
        cmpopts.EquateEmpty(),
    }
}

func TestFenceposts(t *testing.T) {
    // 这是针对虚构函数 Fenceposts 的测试，该函数围绕某个 Place 对象绘制围栏。细节不重要，除了结果是具有 s2 几何（github.com/golang/geo/s2）的某个对象。
    got := Fencepost(tomsDiner, 1*meter)
    if diff := cmp.Diff(want, got, polygonCmp()); diff != "" {
        t.Errorf("Fencepost(tomsDiner, 1m) returned unexpected diff (-want+got):\n%v", diff)
    }
}

func FuzzFencepost(f *testing.F) {
    // 相同的模糊测试（https://go.dev/doc/fuzz）。

    f.Add(tomsDiner, 1*meter)
    f.Add(school, 3*meter)

    f.Fuzz(func(t *testing.T, geo Place, padding Length) {
        got := Fencepost(geo, padding)
        // 简单参考实现：不在生产中使用，但易于推理，因此在随机测试中检查很有用。
        reference := slowFencepost(geo, padding)

        // 在模糊测试中，输入和输出可能很大，所以不要费心打印差异。cmp.Equal 就足够了。
        if !cmp.Equal(got, reference, polygonCmp()) {
            t.Errorf("Fencepost returned wrong placement")
        }
    })
}
```

`polygonCmp` 函数对其如何被调用是不可知的；它不接受具体输入类型，也不监督两个对象不匹配时该做什么。因此，更多调用者可以使用它。

**注意：** 测试辅助函数和普通库代码之间有类比。库中的代码通常[不应恐慌]，除了极少数情况；从测试中调用的代码不应停止测试，除非[没有继续的意义]。

[表驱动测试]: ../decisions/09-test-structure.md#表驱动测试
[有用的测试失败]: ../decisions/08-test-failures.md#有用的测试失败
[package `cmp`]: https://pkg.go.dev/github.com/google/go-cmp/cmp
[不应恐慌]: ../decisions/06-language.md#不要恐慌
[没有继续的意义]: #t-error-vs-t-fatal

## 设计可扩展的验证 API

风格指南中关于测试的大部分建议都是关于测试你自己的代码。本节是关于如何为其他人提供工具来测试他们编写的代码以确保其符合你的库要求。

### 验收测试

此类测试称为[验收测试]。此类测试的前提是使用测试的人不知道测试中发生的每一个细节；他们只是将输入交给测试设施来完成工作。这可以被视为[控制反转]的一种形式。

在典型的 Go 测试中，测试函数控制程序流程，[无断言](../decisions/08-test-failures.md#断言库)和[测试函数](#将测试留给-test-函数)指导鼓励你保持这种方式。本节解释如何以符合 Go 风格的方式为这些测试编写支持。

在深入如何之前，考虑来自 [`io/fs`] 的示例，摘录如下：

```go
type FS interface {
    Open(name string) (File, error)
}
```

虽然存在众所周知的 `fs.FS` 实现，但 Go 开发者可能被期望编写一个。为帮助验证用户实现的 `fs.FS` 是否正确，[`testing/fstest`] 中提供了一个通用库，称为 [`fstest.TestFS`]。此 API 将实现视为黑盒，以确保它维护 `io/fs` 契约的最基本部分。

[验收测试]: https://en.wikipedia.org/wiki/Acceptance_testing
[控制反转]: https://en.wikipedia.org/wiki/Inversion_of_control
[`io/fs`]: https://pkg.go.dev/io/fs
[`testing/fstest`]: https://pkg.go.dev/testing/fstest
[`fstest.TestFS`]: https://pkg.go.dev/testing/fstest#TestFS

## 使用真实传输

测试组件集成时，特别是当 HTTP 或 RPC 用作组件之间的底层传输时，优先使用真实的底层传输连接到后端的测试版本。

例如，假设你想测试的代码（有时称为"被测系统"或 SUT）与实现[长时间运行操作] API 的后端交互。要测试你的 SUT，使用连接到 [OperationsServer] 的[测试替身]（例如 mock、stub 或 fake）的真实 [OperationsClient]。

[测试替身]: https://abseil.io/resources/swe-book/html/ch13.html#basic_concepts
[长时间运行操作]: https://pkg.go.dev/google.golang.org/genproto/googleapis/longrunning
[OperationsClient]: https://pkg.go.dev/google.golang.org/genproto/googleapis/longrunning#OperationsClient
[OperationsServer]: https://pkg.go.dev/google.golang.org/genproto/googleapis/longrunning#OperationsServer

这优于手动实现客户端，因为正确模拟客户端行为的复杂性。通过使用生产客户端和特定于测试的服务器，你确保你的测试使用尽可能多的真实代码。

**提示：** 在可能的情况下，使用被测服务的作者提供的测试库。

## `t.Error` vs. `t.Fatal`

如[决策](../decisions/09-test-structure.md#继续进行)中所讨论，测试通常不应在遇到的第一个问题时中止。

然而，某些情况要求测试不要继续。当某些测试设置失败时，调用 `t.Fatal` 是合适的，特别是在[测试设置辅助函数]中，没有它们你无法运行测试的其余部分。在表驱动测试中，`t.Fatal` 适用于在测试循环之前设置整个测试函数的失败。影响测试表中单个条目、使其无法继续该条目的失败应按以下方式报告：

- 如果你没有使用 `t.Run` 子测试，使用 `t.Error` 后跟 `continue` 语句移动到下一个表条目。
- 如果你使用子测试（并且你在 `t.Run` 调用内），使用 `t.Fatal`，它结束当前子测试并允许你的测试用例进展到下一个子测试。

**警告：** 调用 `t.Fatal` 和类似函数并不总是安全的。[更多详细信息在这里](#不要从单独的-goroutine-调用-tfatal)。

[测试设置辅助函数]: #测试辅助函数中的错误处理

## 测试辅助函数中的错误处理

**注意：** 本节讨论 Go 使用该术语意义上的[测试辅助函数]：执行测试设置和清理的函数，不是通用断言工具。有关更多讨论，请参阅[测试函数](#将测试留给-test-函数)部分。

[测试辅助函数]: ../decisions/09-test-structure.md#测试辅助函数

测试辅助函数执行的操作有时会失败。例如，使用文件设置目录涉及 I/O，这可能失败。当测试辅助函数失败时，它们的失败通常意味着测试无法继续，因为设置前置条件失败。发生这种情况时，优先在辅助函数中调用 `Fatal` 函数之一：

```go
// Good:
func mustAddGameAssets(t *testing.T, dir string) {
    t.Helper()
    if err := os.WriteFile(path.Join(dir, "pak0.pak"), pak0, 0644); err != nil {
        t.Fatalf("Setup failed: could not write pak0 asset: %v", err)
    }
    if err := os.WriteFile(path.Join(dir, "pak1.pak"), pak1, 0644); err != nil {
        t.Fatalf("Setup failed: could not write pak1 asset: %v", err)
    }
}
```

这使调用端比辅助函数将错误返回给测试本身更干净：

```go
// Bad:
func addGameAssets(t *testing.T, dir string) error {
    t.Helper()
    if err := os.WriteFile(path.Join(d, "pak0.pak"), pak0, 0644); err != nil {
        return err
    }
    if err := os.WriteFile(path.Join(d, "pak1.pak"), pak1, 0644); err != nil {
        return err
    }
    return nil
}
```

**警告：** 调用 `t.Fatal` 和类似函数并不总是安全的。[更多详细信息](#不要从单独的-goroutine-调用-tfatal)在这里。

失败消息应包括发生了什么的描述。这很重要，因为你可能正在向许多用户提供测试 API，特别是当辅助函数中产生错误的步骤增加时。当测试失败时，用户应该知道在哪里以及为什么。

**提示：** Go 1.14 引入了 [`t.Cleanup`] 函数，可用于注册在测试完成时运行的清理函数。该函数也适用于测试辅助函数。参见 [GoTip #4: Cleaning Up Your Tests](https://google.github.io/styleguide/go/index.html#gotip) 了解简化测试辅助函数的指导。

下面名为 `paint_test.go` 的虚构文件中的代码片段演示了 `(*testing.T).Helper` 如何影响 Go 测试中的失败报告：

```go
package paint_test

import (
    "fmt"
    "testing"
)

func paint(color string) error {
    return fmt.Errorf("no %q paint today", color)
}

func badSetup(t *testing.T) {
    // 这里应该调用 t.Helper，但没有。
    if err := paint("taupe"); err != nil {
        t.Fatalf("Could not paint the house under test: %v", err) // 第 15 行
    }
}

func goodSetup(t *testing.T) {
    t.Helper()
    if err := paint("lilac"); err != nil {
        t.Fatalf("Could not paint the house under test: %v", err)
    }
}

func TestBad(t *testing.T) {
    badSetup(t)
    // ...
}

func TestGood(t *testing.T) {
    goodSetup(t) // 第 32 行
    // ...
}
```

以下是运行时此输出的示例。注意突出显示的文本及其差异：

```text
=== RUN   TestBad
    paint_test.go:15: Could not paint the house under test: no "taupe" paint today
--- FAIL: TestBad (0.00s)
=== RUN   TestGood
    paint_test.go:32: Could not paint the house under test: no "lilac" paint today
--- FAIL: TestGood (0.00s)
FAIL
```

`paint_test.go:15` 的错误指的是 `badSetup` 中失败的设置函数行：

`t.Fatalf("Could not paint the house under test: %v", err)`

而 `paint_test.go:32` 指的是 `TestGood` 中失败的测试行：

`goodSetup(t)`

正确使用 `(*testing.T).Helper` 更好地归因于失败的位置：

- 辅助函数增长时
- 辅助函数调用其他辅助函数时
- 测试函数中辅助函数的使用量增长时

**提示：** 如果辅助函数调用 `(*testing.T).Error` 或 `(*testing.T).Fatal`，在格式字符串中提供一些上下文以帮助确定出了什么问题以及为什么。

**提示：** 如果辅助函数所做的任何事情都不会导致测试失败，它不需要调用 `t.Helper`。通过从函数参数列表中删除 `t` 来简化其签名。

[`t.Cleanup`]: https://pkg.go.dev/testing#T.Cleanup

## 不要从单独的 goroutine 调用 `t.Fatal`

如[测试包中所记录](https://pkg.go.dev/testing#T)，从运行测试函数（或子测试）以外的任何 goroutine 调用 `t.FailNow`、`t.Fatal` 等是不正确的。如果你的测试启动新的 goroutine，它们不得从这些 goroutine 内部调用这些函数。

[测试辅助函数](#将测试留给-test-函数)通常不从新 goroutine 发出失败信号，因此它们可以使用 `t.Fatal`。有疑问时，调用 `t.Error` 并返回。

```go
// Good:
func TestRevEngine(t *testing.T) {
    engine, err := Start()
    if err != nil {
        t.Fatalf("Engine failed to start: %v", err)
    }

    num := 11
    var wg sync.WaitGroup
    wg.Add(num)
    for i := 0; i < num; i++ {
        go func() {
            defer wg.Done()
            if err := engine.Vroom(); err != nil {
                // 这不能是 t.Fatalf。
                t.Errorf("No vroom left on engine: %v", err)
                return
            }
            if rpm := engine.Tachometer(); rpm > 1e6 {
                t.Errorf("Inconceivable engine rate: %d", rpm)
            }
        }()
    }
    wg.Wait()

    if seen := engine.NumVrooms(); seen != num {
        t.Errorf("engine.NumVrooms() = %d, want %d", seen, num)
    }
}
```

向测试或子测试添加 `t.Parallel` 不会使调用 `t.Fatal` 不安全。

当所有对 `testing` API 的调用都在[测试函数](#将测试留给-test-函数)中时，通常很容易发现不正确的用法，因为 `go` 关键字显而易见。传递 `testing.T` 参数使跟踪此类用法变得更加困难。通常，传递这些参数的原因是引入测试辅助函数，而这些不应依赖于被测系统。因此，如果测试辅助函数[注册致命测试失败](#测试辅助函数中的错误处理)，它可以并且应该从测试的 goroutine 中执行。

## 在结构体字面量中使用字段名

在表驱动测试中，初始化测试用例结构体字面量时优先指定字段名。当测试用例覆盖大量垂直空间（例如超过 20-30 行）、具有相同类型的相邻字段，以及你希望省略具有零值的字段时，这很有帮助。例如：

```go
// Good:
func TestStrJoin(t *testing.T) {
    tests := []struct {
        slice     []string
        separator string
        skipEmpty bool
        want      string
    }{
        {
            slice:     []string{"a", "b", ""},
            separator: ",",
            want:      "a,b,",
        },
        {
            slice:     []string{"a", "b", ""},
            separator: ",",
            skipEmpty: true,
            want:      "a,b",
        },
        // ...
    }
    // ...
}
```
