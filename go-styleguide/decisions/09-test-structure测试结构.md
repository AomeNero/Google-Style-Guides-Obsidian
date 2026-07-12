---
title: "Go 风格决策 - 测试结构"
category: "Go"
tags: [Google, Style Guide, Go, Decisions, Test Structure]
---

# Go 风格决策 - 测试结构

## 子测试

标准 Go 测试库提供了[定义子测试]的功能。这允许在设置和清理、控制并行性和测试过滤方面具有灵活性。子测试可能很有用（特别是对于表驱动测试），但使用它们不是强制性的。另请参阅 [Go 博客关于子测试的文章](https://blog.golang.org/subtests)。

子测试不应依赖其他用例的执行来获得成功或初始状态，因为子测试应能够使用 `go test -run` 标志或 Bazel [test filter] 表达式单独运行。

[定义子测试]: https://pkg.go.dev/testing#hdr-Subtests_and_Sub_benchmarks
[test filter]: https://bazel.build/docs/user-manual#test-filter

### 子测试名称

命名你的子测试，使其在测试输出中可读，并且对测试过滤的用户在命令行上有用。当你使用 `t.Run` 创建子测试时，第一个参数用作测试的描述性名称。为确保测试结果对阅读日志的人类可读，选择在转义后仍有用且可读的子测试名称。将子测试名称视为函数标识符而不是散文描述。

测试运行器将空格替换为下划线，并转义非打印字符。为确保测试日志和源代码之间的准确关联，建议避免在子测试名称中使用这些字符。

如果你的测试数据受益于更长的描述，考虑将描述放在单独的字段中（可能使用 `t.Log` 打印或与失败消息一起打印）。

子测试可以使用 [Go 测试运行器]的标志或 Bazel [test filter] 单独运行，因此选择易于输入的描述性名称。

> **警告：** 斜杠字符在子测试名称中特别不友好，因为它们对[测试过滤器有特殊含义]。
>
> > ```sh
> > # Bad:
> > # 假设 TestTime 和 t.Run("America/New_York", ...)
> > bazel test :mytest --test_filter="Time/New_York"    # 什么也不运行！
> > bazel test :mytest --test_filter="Time//New_York"   # 正确，但尴尬。
> > ```

要[识别函数的输入]，将它们包含在测试的失败消息中，测试运行器不会转义它们。

```go
// Good:
func TestTranslate(t *testing.T) {
    data := []struct {
        name, desc, srcLang, dstLang, srcText, wantDstText string
    }{
        {
            name:        "hu=en_bug-1234",
            desc:        "bug 1234 后的回归测试。联系人：cleese",
            srcLang:     "hu",
            srcText:     "cigarettát és egy öngyújtót kérek",
            dstLang:     "en",
            wantDstText: "cigarettes and a lighter please",
        }, // ...
    }
    for _, d := range data {
        t.Run(d.name, func(t *testing.T) {
            got := Translate(d.srcLang, d.dstLang, d.srcText)
            if got != d.wantDstText {
                t.Errorf("%s\nTranslate(%q, %q, %q) = %q, want %q",
                    d.desc, d.srcLang, d.dstLang, d.srcText, got, d.wantDstText)
            }
        })
    }
}
```

以下是一些应避免事项的示例：

```go
// Bad:
// 太冗长。
t.Run("check that there is no mention of scratched records or hovercrafts", ...)
// 斜杠在命令行上造成问题。
t.Run("AM/PM confusion", ...)
```

另请参阅 [Go Tip #117: Subtest Names](https://google.github.io/styleguide/go/index.html#gotip)。

[Go 测试运行器]: https://golang.org/cmd/go/#hdr-Testing_flags
[识别函数的输入]: #identify-the-input
[测试过滤器有特殊含义]: https://blog.golang.org/subtests#:~:text=Perhaps%20a%20bit,match%20any%20tests

## 表驱动测试

当许多不同的测试用例可以使用相似的测试逻辑进行测试时，使用表驱动测试。

- 当测试函数的实际输出是否等于预期输出时。例如，[`fmt.Sprintf`] 的众多[测试]或下面的最小片段。
- 当测试函数的输出是否始终符合相同的不变量集时。例如，[`net.Dial` 的测试]。

[`fmt.Sprintf`]: https://cs.opensource.google/go/go/+/master:src/fmt/fmt_test.go
[测试]: https://cs.opensource.google/go/go/+/master:src/fmt/fmt_test.go
[`net.Dial` 的测试]: https://cs.opensource.google/go/go/+/master:src/net/dial_test.go;l=318;drc=5b606a9d2b7649532fe25794fa6b99bd24e7697c

以下是表驱动测试的最小结构。如果需要，你可以使用不同的名称或添加额外的功能（如子测试或设置和清理函数）。始终牢记[有用的测试失败](#有用的测试失败)。

```go
// Good:
func TestCompare(t *testing.T) {
    compareTests := []struct {
        a, b string
        want int
    }{
        {"", "", 0},
        {"a", "", 1},
        {"", "a", -1},
        {"abc", "abc", 0},
        {"ab", "abc", -1},
        {"abc", "ab", 1},
        {"x", "ab", 1},
        {"ab", "x", -1},
        {"x", "a", 1},
        {"b", "x", -1},
        // 测试 runtime·memeq 的分块实现
        {"abcdefgh", "abcdefgh", 0},
        {"abcdefghi", "abcdefghi", 0},
        {"abcdefghi", "abcdefghj", -1},
    }

    for _, test := range compareTests {
        got := Compare(test.a, test.b)
        if got != test.want {
            t.Errorf("Compare(%q, %q) = %v, want %v", test.a, test.b, got, test.want)
        }
    }
}
```

**注意**：上面示例中的失败消息满足[识别函数](#识别函数)和[识别输入](#识别输入)的指导。不需要[数字识别行](#识别行)。

当某些测试用例需要使用与其他测试用例不同的逻辑进行检查时，编写多个测试函数是合适的，如 [GoTip #50: Disjoint Table Tests] 中所述。

当额外的测试用例很简单（例如基本错误检查）并且不在表测试的循环体中引入条件化代码流时，允许将该用例包含在现有测试中，但使用此类逻辑时要小心。今天开始简单的东西可以有机地增长为不可维护的东西。

例如：

```go
func TestDivide(t *testing.T) {
    tests := []struct {
        dividend, divisor int
        want              int
        wantErr           bool
    }{
        {
            dividend: 4,
            divisor:  2,
            want:     2,
        },
        {
            dividend: 10,
            divisor:  2,
            want:     5,
        },
        {
            dividend: 1,
            divisor:  0,
            wantErr:  true,
        },
    }

    for _, test := range tests {
        got, err := Divide(test.dividend, test.divisor)
        if (err != nil) != test.wantErr {
            t.Errorf("Divide(%d, %d) error = %v, want error presence = %t", test.dividend, test.divisor, err, test.wantErr)
        }

        // 在此示例中，我们仅在测试函数未失败时测试值结果。
        if err != nil {
            continue
        }

        if got != test.want {
            t.Errorf("Divide(%d, %d) = %d, want %d", test.dividend, test.divisor, got, test.want)
        }
    }
}
```

测试代码中更复杂的逻辑，如基于测试设置中的条件差异的复杂错误检查（通常基于表测试输入参数），当表中的每个条目都有基于输入的专门逻辑时，可能[难以理解](../guide/01-introduction.md#maintainability)。如果测试用例有不同的逻辑但相同的设置，单个测试函数内的一系列[子测试](#子测试)可能更可读。测试辅助函数也可能有助于简化测试设置，以保持测试主体的可读性。

你可以将表驱动测试与多个测试函数结合使用。例如，当测试函数的输出完全匹配预期输出，并且函数对无效输入返回非 nil 错误时，编写两个单独的表驱动测试函数是最佳方法：一个用于正常非错误输出，一个用于错误输出。

[GoTip #50: Disjoint Table Tests]: https://google.github.io/styleguide/go/index.html#gotip

### 数据驱动的测试用例

表测试行有时会变得复杂，行值决定测试用例内的条件行为。测试用例之间重复带来的额外清晰度对于可读性是必要的。

```go
// Good:
type decodeCase struct {
    name   string
    input  string
    output string
    err    error
}

func TestDecode(t *testing.T) {
    // setupCodex 很慢，因为它为测试创建真实的 Codex。
    codex := setupCodex(t)

    var tests []decodeCase // 为简洁省略行

    for _, test := range tests {
        t.Run(test.name, func(t *testing.T) {
            output, err := Decode(test.input, codex)
            if got, want := output, test.output; got != want {
                t.Errorf("Decode(%q) = %v, want %v", test.input, got, want)
            }
            if got, want := err, test.err; !cmp.Equal(got, want) {
                t.Errorf("Decode(%q) err %q, want %q", test.input, got, want)
            }
        })
    }
}

func TestDecodeWithFake(t *testing.T) {
    // fakeCodex 是真实 Codex 的快速近似。
    codex := newFakeCodex()

    var tests []decodeCase // 为简洁省略行

    for _, test := range tests {
        t.Run(test.name, func(t *testing.T) {
            output, err := Decode(test.input, codex)
            if got, want := output, test.output; got != want {
                t.Errorf("Decode(%q) = %v, want %v", test.input, got, want)
            }
            if got, want := err, test.err; !cmp.Equal(got, want) {
                t.Errorf("Decode(%q) err %q, want %q", test.input, got, want)
            }
        })
    }
}
```

在下面的反例中，注意在用例设置中区分每个测试用例使用哪种类型的 `Codex` 有多么困难。（突出的部分违反了 [TotT: Data Driven Traps!][tott-97] 的建议。）

```go
// Bad:
type decodeCase struct {
  name   string
  input  string
  codex  testCodex
  output string
  err    error
}

type testCodex int

const (
  fake testCodex = iota
  prod
)

func TestDecode(t *testing.T) {
  var tests []decodeCase // 为简洁省略行

  for _, test := tests {
    t.Run(test.name, func(t *testing.T) {
      var codex Codex
      switch test.codex {
      case fake:
        codex = newFakeCodex()
      case prod:
        codex = setupCodex(t)
      default:
        t.Fatalf("Unknown codex type: %v", codex)
      }
      output, err := Decode(test.input, codex)
      if got, want := output, test.output; got != want {
        t.Errorf("Decode(%q) = %q, want %q", test.input, got, want)
      }
      if got, want := err, test.err; !cmp.Equal(got, want) {
        t.Errorf("Decode(%q) err %q, want %q", test.input, got, want)
      }
    })
  }
}
```

[tott-97]: https://testing.googleblog.com/2008/09/tott-data-driven-traps.html

### 识别行

不要使用测试表中的索引来代替命名测试或打印输入。没有人想通过你的测试表并计算条目以找出哪个测试用例正在失败。

```go
// Bad:
tests := []struct {
    input, want string
}{
    {"hello", "HELLO"},
    {"wORld", "WORLD"},
}
for i, d := range tests {
    if strings.ToUpper(d.input) != d.want {
        t.Errorf("Failed on case #%d", i)
    }
}
```

向测试结构体添加测试描述，并在失败消息中打印它。使用子测试时，子测试名称应有效识别行。

**重要：** 即使 `t.Run` 限定输出和执行范围，你也必须始终[识别输入]。表测试行名称必须遵循[子测试命名]指导。

[识别输入]: #identify-the-input
[子测试命名]: #子测试名称

## 测试辅助函数

测试辅助函数是执行设置或清理任务的函数。测试辅助函数中发生的所有失败都应该是环境的失败（不是被测代码的失败）——例如当测试数据库无法启动，因为此机器上没有更多空闲端口时。

如果你传递 `*testing.T`，调用 [`t.Helper`] 以将测试辅助函数中的失败归因于调用辅助函数的行。此参数应在 [context](#context) 参数（如果存在）之后，在任何剩余参数之前。

```go
// Good:
func TestSomeFunction(t *testing.T) {
    golden := readFile(t, "testdata/golden-result.txt")
    // ... 对 golden 进行测试 ...
}

// readFile 返回数据文件的内容。
// 它只能从启动测试的同一 goroutine 调用。
func readFile(t *testing.T, filename string) string {
    t.Helper()
    contents, err := runfiles.ReadFile(filename)
    if err != nil {
        t.Fatal(err)
    }
    return string(contents)
}
```

当它模糊测试失败与导致它的条件之间的联系时，不要使用此模式。具体来说，关于[断言库](#断言库)的指导仍然适用，[`t.Helper`] 不应用于实现此类库。

**提示：** 有关测试辅助函数和断言辅助函数之间区别的更多信息，请参阅[最佳实践](../best-practices#test-functions)。

虽然上面提到的是 `*testing.T`，但大部分建议对于基准测试和模糊测试辅助函数保持不变。

[`t.Helper`]: https://pkg.go.dev/testing#T.Helper

## 测试包

### 同一包中的测试

测试可以定义在与被测代码相同的包中。

要在同一包中编写测试：

- 将测试放在 `foo_test.go` 文件中
- 测试文件使用 `package foo`
- 不要显式导入要测试的包

```build
# Good:
go_library(
    name = "foo",
    srcs = ["foo.go"],
    deps = [
        ...
    ],
)

go_test(
    name = "foo_test",
    size = "small",
    srcs = ["foo_test.go"],
    library = ":foo",
    deps = [
        ...
    ],
)
```

同一包中的测试可以访问包中的未导出标识符。这可以实现更好的测试覆盖率和更简洁的测试。请注意，测试中声明的任何[示例]都不会有用户在其代码中需要的包名。

[`library`]: https://github.com/bazelbuild/rules_go/blob/master/docs/go/core/rules.md#go_library
[示例]: #examples

### 不同包中的测试

在与被测代码相同的包中定义测试并不总是合适甚至可能的。在这些情况下，使用带有 `_test` 后缀的包名。这是[包名](02-naming.md#包名)"无下划线"规则的例外。例如：

- 如果集成测试没有明显的所属库

  ```go
  // Good:
  package gmailintegration_test

  import "testing"
  ```

- 如果在同一包中定义测试会导致循环依赖

  ```go
  // Good:
  package fireworks_test

  import (
    "fireworks"
    "fireworkstestutil" // fireworkstestutil 也导入 fireworks
  )
  ```

## 使用 `testing` 包

Go 标准库提供了 [`testing` 包]。这是 Google 代码库中 Go 代码允许的唯一测试框架。特别是，[断言库](#断言库)和第三方测试框架是不允许的。

`testing` 包提供了编写良好测试的最小但完整的功能集：

- 顶级测试
- 基准测试
- [可运行示例](https://blog.golang.org/examples)
- 子测试
- 日志记录
- 失败和致命失败

这些被设计为与核心语言特性（如[复合字面量]和[带初始化器的 if] 语法）协同工作，以使测试作者能够编写[清晰、可读和可维护的测试]。

[`testing` 包]: https://pkg.go.dev/testing
[复合字面量]: https://go.dev/ref/spec#Composite_literals
[带初始化器的 if]: https://go.dev/ref/spec#If_statements
