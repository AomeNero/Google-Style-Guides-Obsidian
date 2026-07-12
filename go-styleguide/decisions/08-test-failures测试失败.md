---
title: "Go 风格决策 - 测试失败"
category: "Go"
tags: [Google, Style Guide, Go, Decisions, Test Failures]
---

# Go 风格决策 - 测试失败

## 有用的测试失败

应该能够在不阅读测试源代码的情况下诊断测试的失败。测试应以有用的消息失败，详细说明：

- 什么导致了失败
- 什么输入导致了错误
- 实际结果
- 预期是什么

实现此目标的具体约定概述如下。

## 断言库

不要创建"断言库"作为测试的辅助工具。

断言库是尝试在测试中组合验证和失败消息产生的库（尽管同样的陷阱也适用于其他测试辅助函数）。有关测试辅助函数和断言库之间区别的更多信息，请参阅[最佳实践](../best-practices#test-functions)。

```go
// Bad:
var obj BlogPost

assert.IsNotNil(t, "obj", obj)
assert.StringEq(t, "obj.Type", obj.Type, "blogPost")
assert.IntEq(t, "obj.Comments", obj.Comments, 2)
assert.StringNotEq(t, "obj.Body", obj.Body, "")
```

断言库往往要么提前停止测试（如果 `assert` 调用 `t.Fatalf` 或 `panic`），要么省略关于测试哪些方面正确的相关信息：

```go
// Bad:
package assert

func IsNotNil(t *testing.T, name string, val any) {
    if val == nil {
        t.Fatalf("Data %s = nil, want not nil", name)
    }
}

func StringEq(t *testing.T, name, got, want string) {
    if got != want {
        t.Fatalf("Data %s = %q, want %q", name, got, want)
    }
}
```

复杂的断言函数通常不提供[有用的失败消息]和测试函数中存在的上下文。过多的断言函数和库导致开发者体验碎片化：我应该使用哪个断言库，它应该发出什么风格的输出格式等？碎片化产生不必要的困惑，特别是对于库维护者和大规模更改的作者，他们负责修复潜在的下游破坏。与其为测试创建特定领域语言，不如使用 Go 本身。

断言库通常提取比较和相等性检查。优先使用标准库（如 [`cmp`] 和 [`fmt`]）：

```go
// Good:
var got BlogPost

want := BlogPost{
    Comments: 2,
    Body:     "Hello, world!",
}

if !cmp.Equal(got, want) {
    t.Errorf("Blog post = %v, want = %v", got, want)
}
```

对于更特定领域的比较辅助函数，优先返回可用于测试失败消息的值或错误，而不是传递 `*testing.T` 并调用其错误报告方法：

```go
// Good:
func postLength(p BlogPost) int { return len(p.Body) }

func TestBlogPost_VeritableRant(t *testing.T) {
    post := BlogPost{Body: "I am Gunnery Sergeant Hartman, your senior drill instructor."}

    if got, want := postLength(post), 60; got != want {
        t.Errorf("Length of post = %v, want %v", got, want)
    }
}
```

**最佳实践：** 如果 `postLength` 不简单，直接测试它，独立于使用它的任何测试，是有意义的。

另请参阅：

- [相等性比较和差异](#相等性比较和差异)
- [打印差异](#打印差异)
- 有关测试辅助函数和断言辅助函数之间区别的更多信息，请参阅[最佳实践](../best-practices#test-functions)
- [Go FAQ] 关于[测试框架]及其有主见的缺失的部分

[有用的失败消息]: #有用的测试失败
[`fmt`]: https://golang.org/pkg/fmt/
[标记测试辅助函数]: #标记测试辅助函数
[Go FAQ]: https://go.dev/doc/faq
[测试框架]: https://go.dev/doc/faq#testing_framework

## 识别函数

在大多数测试中，失败消息应包括失败函数的名称，即使从测试函数名称来看这很明显。具体来说，你的失败消息应是 `YourFunc(%v) = %v, want %v` 而不是 `got %v, want %v`。

## 识别输入

在大多数测试中，如果输入较短，失败消息应包括函数输入。如果输入的相关属性不明显（例如因为输入很大或不透明），你应该用测试内容的描述命名你的测试用例，并将描述作为错误消息的一部分打印。

## got 在 want 之前

测试输出应包括函数返回的实际值，然后再打印预期值。打印测试输出的标准格式是 `YourFunc(%v) = %v, want %v`。在你会写"actual"和"expected"的地方，优先分别使用"got"和"want"。

对于差异，方向性不太明显，因此包含一个键以帮助解释失败非常重要。参见[打印差异部分]。无论你在失败消息中使用哪种差异顺序，你都应明确将其作为失败消息的一部分指示，因为现有代码对顺序不一致。

[打印差异部分]: #打印差异

## 完整结构比较

如果你的函数返回结构体（或任何具有多个字段的数据类型，如切片、数组和映射），避免编写对结构体执行手动逐字段比较的测试代码。相反，构造你期望函数返回的数据，并使用[深度比较]直接比较。

**注意：** 如果你的数据包含模糊测试意图的无关字段，这不适用。

如果你的结构体需要进行近似（或等效语义）相等性比较，或者它包含无法进行相等性比较的字段（例如其中一个字段是 `io.Reader`），使用 [`cmpopts`] 选项（如 [`cmpopts.IgnoreInterfaces`]）调整 [`cmp.Diff`] 或 [`cmp.Equal`] 比较可能满足你的需求（[示例](https://play.golang.org/p/vrCUNVfxsvF)）。

如果你的函数返回多个返回值，你不需要在比较之前将它们包装在结构体中。只需单独比较返回值并打印它们。

```go
// Good:
val, multi, tail, err := strconv.UnquoteChar(`\"Fran & Freddie's Diner\"`, '"')
if err != nil {
  t.Fatalf(...)
}
if val != `"` {
  t.Errorf(...)
}
if multi {
  t.Errorf(...)
}
if tail != `Fran & Freddie's Diner"` {
  t.Errorf(...)
}
```

[深度比较]: #相等性比较和差异
[`cmpopts`]: https://pkg.go.dev/github.com/google/go-cmp/cmp/cmpopts
[`cmpopts.IgnoreInterfaces`]: https://pkg.go.dev/github.com/google/go-cmp/cmp/cmpopts#IgnoreInterfaces

## 比较稳定结果

避免比较可能依赖于你不拥有的包的输出稳定性的结果。相反，测试应在语义相关信息上进行比较，这些信息是稳定的且对依赖变化具有抵抗力。对于返回格式化字符串或序列化字节的功能，通常不安全假设输出是稳定的。

例如，[`json.Marshal`] 可以更改（并且过去已经更改）它发出的特定字节。对 JSON 字符串执行字符串相等性比较的测试可能会在 `json` 包更改其序列化字节方式时中断。相反，更健壮的测试将解析 JSON 字符串的内容，并确保它在语义上等同于某个预期数据结构。

[`json.Marshal`]: https://golang.org/pkg/encoding/json/#Marshal

## 继续进行

测试应尽可能长时间继续，即使在失败之后，以便在一次运行中打印所有失败的检查。这样，修复失败测试的开发人员不必在修复每个 bug 后重新运行测试来找到下一个 bug。

优先调用 `t.Error` 而不是 `t.Fatal` 来报告不匹配。比较函数输出的几个不同属性时，对每个比较使用 `t.Error`。

```go
// Good:
gotMean, gotVariance, err := MyDistribution(input)
if err != nil {
  t.Fatalf("MyDistribution(%v) returned unexpected error: %v", input, err)
}
if diff := cmp.Diff(wantMean, gotMean); diff != "" {
  t.Errorf("MyDistribution(%v) returned unexpected difference in mean value (-want +got):\n%s", input, diff)
}
if diff := cmp.Diff(wantVariance, gotVariance); diff != "" {
  t.Errorf("MyDistribution(%v) returned unexpected difference in variance value (-want +got):\n%s", input, diff)
}
```

调用 `t.Fatal` 主要在报告意外情况（如错误或输出不匹配）时有用，当后续失败无意义甚至误导调查者时。注意下面的代码如何调用 `t.Fatalf` *然后*调用 `t.Errorf`：

```go
// Good:
gotEncoded := Encode(input)
if gotEncoded != wantEncoded {
  t.Fatalf("Encode(%q) = %q, want %q", input, gotEncoded, wantEncoded)
  // 从意外的编码输入解码没有意义。
}
gotDecoded, err := Decode(gotEncoded)
if err != nil {
  t.Fatalf("Decode(%q) returned unexpected error: %v", gotEncoded, err)
}
if gotDecoded != input {
  t.Errorf("Decode(%q) = %q, want %q", gotEncoded, gotDecoded, input)
}
```

对于表驱动测试，考虑使用子测试并使用 `t.Fatal` 而不是 `t.Error` 和 `continue`。另请参阅 [GoTip #25: Subtests: Making Your Tests Lean](https://google.github.io/styleguide/go/index.html#gotip)。

**最佳实践：** 有关何时应使用 `t.Fatal` 的更多讨论，请参阅[最佳实践](../best-practices#t-fatal)。

## 相等性比较和差异

`==` 运算符使用[语言定义的比较]计算相等性。标量值（数字、布尔值等）根据其值进行比较，但只有一些结构体和接口可以这种方式比较。指针根据它们是否指向同一变量进行比较，而不是根据它们指向的值的相等性。

[`cmp`] 包可以比较 `==` 未适当处理的更复杂数据结构（如切片）。使用 [`cmp.Equal`] 进行相等性比较，使用 [`cmp.Diff`] 获取对象之间的可读差异。

```go
// Good:
want := &Doc{
    Type:     "blogPost",
    Comments: 2,
    Body:     "This is the post body.",
    Authors:  []string{"isaac", "albert", "emmy"},
}
if !cmp.Equal(got, want) {
    t.Errorf("AddPost() = %+v, want %+v", got, want)
}
```

作为通用比较库，`cmp` 可能不知道如何比较某些类型。例如，只有在传递了 [`protocmp.Transform`] 选项时才能比较协议缓冲区消息。

<!-- 这里 want 和 got 的顺序是故意的。参见 #print-diffs 中的注释。 -->

```go
// Good:
if diff := cmp.Diff(want, got, protocmp.Transform()); diff != "" {
    t.Errorf("Foo() returned unexpected difference in protobuf messages (-want +got):\n%s", diff)
}
```

虽然 `cmp` 包不是 Go 标准库的一部分，但它由 Go 团队维护，应随时间产生稳定的相等性结果。它是用户可配置的，应满足大多数比较需求。

[语言定义的比较]: http://golang.org/ref/spec#Comparison_operators
[`cmp`]: https://pkg.go.dev/github.com/google/go-cmp/cmp
[`cmp.Equal`]: https://pkg.go.dev/github.com/google/go-cmp/cmp#Equal
[`cmp.Diff`]: https://pkg.go.dev/github.com/google/go-cmp/cmp#Diff
[`protocmp.Transform`]: https://pkg.go.dev/google.golang.org/protobuf/testing/protocmp#Transform

现有代码可能使用以下较旧的库，并且可以继续使用它们以保持一致性：

- [`pretty`] 产生美观的差异报告。然而，它故意将具有相同视觉表示的值视为相等。特别是，`pretty` 不会捕获 nil 切片和空切片之间的差异，对具有相同字段的不同接口实现不敏感，并且可以使用嵌套映射作为与结构体值进行比较的基础。它还在产生差异之前将整个值序列化为字符串，因此不是比较大型值的好选择。默认情况下，它比较未导出字段，这使其对依赖项中实现细节的更改敏感。因此，在 protobuf 消息上使用 `pretty` 是不合适的。

[`pretty`]: https://pkg.go.dev/github.com/kylelemons/godebug/pretty

对于新代码优先使用 `cmp`，并且在实际可行的情况下考虑将较旧代码更新为使用 `cmp` 是值得的。

较旧的代码可能使用标准库 `reflect.DeepEqual` 函数来比较复杂结构。不应使用 `reflect.DeepEqual` 来检查相等性，因为它对未导出字段和其他实现细节的更改敏感。正在使用 `reflect.DeepEqual` 的代码应更新为上述库之一。

**注意：** `cmp` 包是为测试而设计的，而不是生产使用。因此，当它怀疑比较执行不正确时可能会 panic，以指导用户如何改进测试以减少脆弱性。鉴于 cmp 的 panic 倾向，使其不适合在生产中使用的代码，因为虚假的 panic 可能是致命的。

## 详细程度

传统的失败消息适用于大多数 Go 测试，是 `YourFunc(%v) = %v, want %v`。然而，有些情况可能需要更多或更少的细节：

- 执行复杂交互的测试也应描述交互。例如，如果同一个 `YourFunc` 被调用多次，识别哪个调用导致测试失败。如果知道系统的任何额外状态很重要，请将其包含在失败输出中（或至少在日志中）。
- 如果数据是具有大量样板的复杂结构体，在消息中仅描述重要部分是可以接受的，但不要过度模糊数据。
- 设置失败不需要相同级别的详细程度。如果测试辅助函数填充 Spanner 表但 Spanner 宕机，你可能不需要包含你打算存储在数据库中的测试输入。`t.Fatalf("Setup: Failed to set up test database: %s", err)` 通常足够有用以解决问题。

**提示：** 在开发期间触发你的失败模式。查看失败消息的样子以及维护者是否能有效处理失败。

有一些技术可以清晰地重现测试输入和输出：

- 打印字符串数据时，[`%q` 通常很有用](#use-percent-q)以强调值很重要并更容易发现坏值。
- 打印（小型）结构体时，`%+v` 可能比 `%v` 更有用。
- 验证较大值失败时，[打印差异](#打印差异)可以更容易理解失败。

## 打印差异

如果你的函数返回大型输出，那么当测试失败时，阅读失败消息的人可能很难找到差异。不要同时打印返回值和期望值，而是制作差异。

要计算此类值的差异，`cmp.Diff` 是首选，特别是对于新测试和新代码，但也可以使用其他工具。参见[相等性类型]了解每个函数优缺点的指导。

- [`cmp.Diff`]
- [`pretty.Compare`]

你可以使用 [`diff`] 包比较多行字符串或字符串列表。你可以将其用作其他类型差异的构建块。

[相等性类型]: #相等性比较和差异
[`diff`]: https://pkg.go.dev/github.com/kylelemons/godebug/diff
[`pretty.Compare`]: https://pkg.go.dev/github.com/kylelemons/godebug/pretty#Compare

在失败消息中添加一些文本解释差异的方向。

<!-- 这些示例中 want 和 got 的顺序是故意的，因为这是 Google 代码库中的普遍顺序。关于使用哪种顺序缺乏立场也是故意的，因为没有共识哪种"最可读"。 -->

* 当你使用 `cmp`、`pretty` 和 `diff` 包时，类似 `diff (-want +got)` 的内容很好（如果你将 `(want, got)` 传递给函数），因为你添加到格式字符串中的 `-` 和 `+` 将与实际出现在差异行开头的 `-` 和 `+` 匹配。如果你将 `(got, want)` 传递给函数，正确的键将是 `(-got +want)`。

* `messagediff` 包使用不同的输出格式，因此当你使用它时（如果你将 `(want, got)` 传递给函数），消息 `diff (want -> got)` 是合适的，因为箭头的方向将与"修改"行中的箭头方向匹配。

差异将跨越多行，因此在打印差异之前应打印换行符。

## 测试错误语义

当单元测试执行字符串比较或使用原始 `cmp` 来检查特定输入是否返回特定类型的错误时，你可能会发现如果将来任何这些错误消息被重写，你的测试会变得脆弱。由于这有可能将你的单元测试变成变更检测器（参见 [TotT: Change-Detector Tests Considered Harmful][tott-350]），不要使用字符串比较来检查函数返回什么类型的错误。然而，允许使用字符串比较来检查被测包的错误消息是否满足某些属性，例如包含参数名。

Go 中的错误值通常有一个面向人类的组件和一个用于语义控制流的组件。测试应仅寻求测试可可靠观察的语义信息，而不是用于人类调试的显示信息，因为这通常会受到未来更改的影响。有关构造具有语义意义的错误的指导，请参阅[关于错误的最佳实践](../best-practices#error-handling)。如果来自你控制之外的依赖项的错误语义信息不足，考虑向所有者提交 bug 以帮助改进 API，而不是依赖解析错误消息。

在单元测试中，通常只关心是否发生了错误。如果是这样，那么仅测试错误在你预期错误时是否非 nil 就足够了。如果你想测试错误在语义上是否与其他错误匹配，那么考虑使用 [`errors.Is`] 或带有 [`cmpopts.EquateErrors`] 的 `cmp`。

> **注意：** 如果测试使用 [`cmpopts.EquateErrors`] 但其所有 `wantErr` 值都是 `nil` 或 `cmpopts.AnyError`，则使用 `cmp` 是[不必要的机制](../guide/01-introduction.md#least-mechanism)。通过使 want 字段为 `bool` 来简化代码。然后你可以使用 `!=` 进行简单比较。
>
> ```go
> // Good:
> err := f(test.input)
> if gotErr := err != nil; gotErr != test.wantErr {
>     t.Errorf("f(%q) = %v, want error presence = %v", test.input, err, test.wantErr)
> }
> ```

另请参阅 [GoTip #13: Designing Errors for Checking](https://google.github.io/styleguide/go/index.html#gotip)。

[tott-350]: https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html
[`cmpopts.EquateErrors`]: https://pkg.go.dev/github.com/google/go-cmp/cmp/cmpopts#EquateErrors
[`errors.Is`]: https://pkg.go.dev/errors#Is
