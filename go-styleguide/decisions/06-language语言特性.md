---
title: "Go 风格决策 - 语言特性"
category: "Go"
tags: [Google, Style Guide, Go, Decisions, Language]
---

# Go 风格决策 - 语言特性

## 字面量格式

Go 具有异常强大的[复合字面量语法]，可以用单个表达式表示深度嵌套、复杂的值。在可能的情况下，应使用此字面量语法而不是逐字段构建值。字面量的 `gofmt` 格式通常相当好，但有一些额外规则来保持这些字面量的可读性和可维护性。

[复合字面量语法]: https://golang.org/ref/spec#Composite_literals

### 字段名

结构体字面量必须为当前包外定义的类型指定**字段名**。

- 为来自其他包的类型包含字段名

  ```go
  // Good:
  // https://pkg.go.dev/encoding/csv#Reader
  r := csv.Reader{
    Comma: ',',
    Comment: '#',
    FieldsPerRecord: 4,
  }
  ```

  结构体中字段的位置和完整字段集（省略字段名时两者都必须正确）通常不被视为结构体公共 API 的一部分；需要指定字段名以避免不必要的耦合。

  ```go
  // Bad:
  r := csv.Reader{',', '#', 4, false, false, false, false}
  ```

- 对于包本地类型，字段名是可选的

  ```go
  // Good:
  okay := Type{42}
  also := internalType{4, 2}
  ```

  如果使用字段名使代码更清晰，仍应使用字段名，并且这样做非常常见。例如，具有大量字段的结构体几乎应始终使用字段名初始化。

  ```go
  // Good:
  okay := StructWithLotsOfFields{
    field1: 1,
    field2: "two",
    field3: 3.14,
    field4: true,
  }
  ```

### 匹配大括号

大括号对的右半部分应始终出现在与左大括号相同缩进量的行上。单行字面量必然具有此属性。当字面量跨越多行时，保持此属性使字面量的大括号匹配与常见 Go 语法构造（如函数和 `if` 语句）的大括号匹配相同。

此领域最常见的错误是在多行结构体字面量中将右大括号放在值的同一行上。在这些情况下，行应以逗号结尾，右大括号应出现在下一行。

```go
// Good:
good := []*Type{{Key: "value"}}
```

```go
// Good:
good := []*Type{
    {Key: "multi"},
    {Key: "line"},
}
```

```go
// Bad:
bad := []*Type{
    {Key: "multi"},
    {Key: "line"}}
```

```go
// Bad:
bad := []*Type{
    {
        Key: "value"},
}
```

### 拥抱大括号

仅当以下两者都为真时，才允许在切片和数组字面量中删除大括号之间的空白（也称为"拥抱"它们）。

- [缩进匹配](#匹配大括号)
- 内部值也是字面量或 proto 构建器（即不是变量或其他表达式）

```go
// Good:
good := []*Type{
    { // 不拥抱
        Field: "value",
    },
    {
        Field: "value",
    },
}
```

```go
// Good:
good := []*Type{{ // 正确拥抱
    Field: "value",
}, {
    Field: "value",
}}
```

```go
// Good:
good := []*Type{
    first, // 不能被拥抱
    {Field: "second"},
}
```

```go
// Good:
okay := []*pb.Type{pb.Type_builder{
    Field: "first", // Proto 构建器可以被拥抱以节省垂直空间
}.Build(), pb.Type_builder{
    Field: "second",
}.Build()}
```

```go
// Bad:
bad := []*Type{
    first,
    {
        Field: "second",
    }}
```

### 重复类型名

可以从切片和映射字面量中省略重复的类型名。这有助于减少杂乱。显式重复类型名的合理场合是处理项目中不常见的复杂类型时，当重复的类型名在相距较远的行上时可以提醒读者上下文。

```go
// Good:
good := []*Type{
    {A: 42},
    {A: 43},
}
```

```go
// Bad:
repetitive := []*Type{
    &Type{A: 42},
    &Type{A: 43},
}
```

```go
// Good:
good := map[Type1]*Type2{
    {A: 1}: {B: 2},
    {A: 3}: {B: 4},
}
```

```go
// Bad:
repetitive := map[Type1]*Type2{
    Type1{A: 1}: &Type2{B: 2},
    Type1{A: 3}: &Type2{B: 4},
}
```

**提示：** 如果你想在结构体字面量中删除重复的类型名，可以运行 `gofmt -s`。

### 零值字段

当不会因此丢失清晰度时，可以从结构体字面量中省略[零值]字段。

设计良好的 API 通常采用零值构造以提高可读性。例如，从以下结构体中省略三个零值字段将注意力集中在唯一指定的选项上。

[零值]: https://golang.org/ref/spec#The_zero_value

```go
// Bad:
import (
  "github.com/golang/leveldb"
  "github.com/golang/leveldb/db"
)

ldb := leveldb.Open("/my/table", &db.Options{
    BlockSize: 1<<16,
    ErrorIfDBExists: true,

    // 这些字段都有它们的零值。
    BlockRestartInterval: 0,
    Comparer: nil,
    Compression: nil,
    FileSystem: nil,
    FilterPolicy: nil,
    MaxOpenFiles: 0,
    WriteBufferSize: 0,
    VerifyChecksums: false,
})
```

```go
// Good:
import (
  "github.com/golang/leveldb"
  "github.com/golang/leveldb/db"
)

ldb := leveldb.Open("/my/table", &db.Options{
    BlockSize: 1<<16,
    ErrorIfDBExists: true,
})
```

表驱动测试中的结构体通常受益于[显式字段名]，特别是当测试结构体不简单时。这允许作者在相关字段与测试用例无关时完全省略零值字段。例如，成功的测试用例应省略任何与错误相关或与失败相关的字段。在零值对于理解测试用例是必需的情况下（例如测试零或 `nil` 输入），应指定字段名。

[显式字段名]: #字段名

**简洁**

```go
tests := []struct {
    input      string
    wantPieces []string
    wantErr    error
}{
    {
        input:      "1.2.3.4",
        wantPieces: []string{"1", "2", "3", "4"},
    },
    {
        input:   "hostname",
        wantErr: ErrBadHostname,
    },
}
```

**显式**

```go
tests := []struct {
    input    string
    wantIPv4 bool
    wantIPv6 bool
    wantErr  bool
}{
    {
        input:    "1.2.3.4",
        wantIPv4: true,
        wantIPv6: false,
    },
    {
        input:    "1:2::3:4",
        wantIPv4: false,
        wantIPv6: true,
    },
    {
        input:    "hostname",
        wantIPv4: false,
        wantIPv6: false,
        wantErr:  true,
    },
}
```

## Nil 切片

对于大多数用途，`nil` 和空切片之间没有功能差异。内置函数（如 `len` 和 `cap`）在 `nil` 切片上按预期行为。

```go
// Good:
import "fmt"

var s []int         // nil

fmt.Println(s)      // []
fmt.Println(len(s)) // 0
fmt.Println(cap(s)) // 0
for range s {...}   // 无操作

s = append(s, 42)
fmt.Println(s)      // [42]
```

如果你将空切片声明为本地变量（特别是如果它可能是返回值的来源），优先使用 nil 初始化以减少调用者出现 bug 的风险。

```go
// Good:
var t []string
```

```go
// Bad:
t := []string{}
```

不要创建强制其客户端区分 nil 和空切片的 API。

```go
// Good:
// Ping 对其目标进行 ping 操作。
// 返回成功响应的主机。
func Ping(hosts []string) ([]string, error) { ... }
```

```go
// Bad:
// Ping 对其目标进行 ping 操作并返回成功响应的主机列表。
// 如果输入为空则可以为空。
// nil 表示发生系统错误。
func Ping(hosts []string) []string { ... }
```

设计接口时，避免区分 `nil` 切片和非 `nil` 零长度切片，因为这可能导致细微的编程错误。这通常通过使用 `len` 检查是否为空而不是 `== nil` 来实现。

此实现接受 `nil` 和零长度切片作为"空"：

```go
// Good:
// describeInts 使用给定前缀描述 s，除非 s 为空。
func describeInts(prefix string, s []int) {
    if len(s) == 0 {
        return
    }
    fmt.Println(prefix, s)
}
```

而不是依赖区分作为 API 的一部分：

```go
// Bad:
func maybeInts() []int { /* ... */ }

// describeInts 使用给定前缀描述 s；传入 nil 以完全跳过。
func describeInts(prefix string, s []int) {
  // 此函数的行为会根据 maybeInts() 在"空"情况下返回的内容（nil 或 []int{}）而无意中改变。
  if s == nil {
    return
  }
  fmt.Println(prefix, s)
}

describeInts("Here are some ints:", maybeInts())
```

有关进一步讨论，请参阅[带内错误](#带内错误)。

## 缩进混淆

如果引入换行符会使其余行与缩进的代码块对齐，则避免引入换行符。如果这不可避免，请留一个空格将块中的代码与换行的行分开。

```go
// Bad:
if longCondition1 && longCondition2 &&
    // 条件 3 和 4 与 if 内的代码具有相同的缩进
    longCondition3 && longCondition4 {
    log.Info("all conditions met")
}
```

有关具体指南和示例，请参阅以下部分：

- [函数格式](#函数格式)
- [条件和循环](#条件和循环)
- [字面量格式](#字面量格式)

## 函数格式

函数或方法声明的签名应保持在单行上，以避免[缩进混淆](#缩进混淆)。

函数参数列表可以构成 Go 源文件中最长的行。然而，它们在缩进更改之前，因此很难以一种不会使后续行以令人困惑的方式看起来像函数体一部分的方式换行：

```go
// Bad:
func (r *SomeType) SomeLongFunctionName(foo1, foo2, foo3 string,
    foo4, foo5, foo6 int) {
    foo7 := bar(foo1)
    // ...
}
```

有关缩短否则会有许多参数的函数调用点的一些选项，请参阅[最佳实践](../best-practices#funcargs)。

行通常可以通过提取局部变量来缩短。

```go
// Good:
local := helper(some, parameters, here)
good := foo.Call(list, of, parameters, local)
```

类似地，函数和方法调用不应仅基于行长度进行拆分。

```go
// Good:
good := foo.Call(long, list, of, parameters, all, on, one, line)
```

```go
// Bad:
bad := foo.Call(long, list, of, parameters,
    with, arbitrary, line, breaks)
```

尽可能避免为特定函数参数添加行内注释。相反，使用[选项结构](../best-practices#option-structure)或向函数文档添加更多详细信息。

```go
// Good:
good := server.New(ctx, server.Options{Port: 42})
```

```go
// Bad:
bad := server.New(
    ctx,
    42, // 端口
)
```

如果 API 无法更改，或者本地调用不寻常（无论调用是否太长），如果有助于理解调用，始终允许添加换行符。

```go
// Good:
canvas.RenderHeptagon(fillColor,
    x0, y0, vertexColor0,
    x1, y1, vertexColor1,
    x2, y2, vertexColor2,
    x3, y3, vertexColor3,
    x4, y4, vertexColor4,
    x5, y5, vertexColor5,
    x6, y6, vertexColor6,
)
```

请注意，上面示例中的行不是在特定列边界处换行，而是基于顶点坐标和颜色进行分组。

函数内的长字符串字面量不应为了行长度而换行。对于包含此类字符串的函数，可以在字符串格式后添加换行符，并且可以在下一行或后续行上提供参数。关于换行符应放在哪里的决定最好基于输入的语义分组，而不是纯粹基于行长度。

```go
// Good:
log.Warningf("Database key (%q, %d, %q) incompatible in transaction started by (%q, %d, %q)",
    currentCustomer, currentOffset, currentKey,
    txCustomer, txOffset, txKey)
```

```go
// Bad:
log.Warningf("Database key (%q, %d, %q) incompatible in"+
    " transaction started by (%q, %d, %q)",
    currentCustomer, currentOffset, currentKey, txCustomer,
    txOffset, txKey)
```

## 条件和循环

`if` 语句不应换行；多行 `if` 子句可能导致[缩进混淆](#缩进混淆)。

```go
// Bad:
// 第二个 if 语句与 if 块内的代码对齐，导致缩进混淆。
if db.CurrentStatusIs(db.InTransaction) &&
    db.ValuesEqual(db.TransactionKey(), row.Key()) {
    return db.Errorf(db.TransactionError, "query failed: row (%v): key does not match transaction key", row)
}
```

如果不需要短路行为，可以直接提取布尔操作数：

```go
// Good:
inTransaction := db.CurrentStatusIs(db.InTransaction)
keysMatch := db.ValuesEqual(db.TransactionKey(), row.Key())
if inTransaction && keysMatch {
    return db.Error(db.TransactionError, "query failed: row (%v): key does not match transaction key", row)
}
```

如果条件已经重复，可能还有其他可以提取的本地变量：

```go
// Good:
uid := user.GetUniqueUserID()
if db.UserIsAdmin(uid) || db.UserHasPermission(uid, perms.ViewServerConfig) || db.UserHasPermission(uid, perms.CreateGroup) {
    // ...
}
```

```go
// Bad:
if db.UserIsAdmin(user.GetUniqueUserID()) || db.UserHasPermission(user.GetUniqueUserID(), perms.ViewServerConfig) || db.UserHasPermission(user.GetUniqueUserID(), perms.CreateGroup) {
    // ...
}
```

包含闭包或多行结构体字面量的 `if` 语句应确保[大括号匹配](#匹配大括号)以避免[缩进混淆](#缩进混淆)。

```go
// Good:
if err := db.RunInTransaction(func(tx *db.TX) error {
    return tx.Execute(userUpdate, x, y, z)
}); err != nil {
    return fmt.Errorf("user update failed: %s", err)
}
```

```go
// Good:
if _, err := client.Update(ctx, &upb.UserUpdateRequest{
    ID:   userID,
    User: user,
}); err != nil {
    return fmt.Errorf("user update failed: %s", err)
}
```

类似地，不要尝试在 `for` 语句中插入人工换行符。如果没有优雅的重构方式，你可以始终让行简单地长：

```go
// Good:
for i, max := 0, collection.Size(); i < max && !collection.HasPendingWriters(); i++ {
    // ...
}
```

然而，通常有优雅的方式：

```go
// Good:
for i, max := 0, collection.Size(); i < max; i++ {
    if collection.HasPendingWriters() {
        break
    }
    // ...
}
```

`switch` 和 `case` 语句也应保持在单行上。

```go
// Good:
switch good := db.TransactionStatus(); good {
case db.TransactionStarting, db.TransactionActive, db.TransactionWaiting:
    // ...
case db.TransactionCommitted, db.NoTransaction:
    // ...
default:
    // ...
}
```

```go
// Bad:
switch bad := db.TransactionStatus(); bad {
case db.TransactionStarting,
    db.TransactionActive,
    db.TransactionWaiting:
    // ...
case db.TransactionCommitted,
    db.NoTransaction:
    // ...
default:
    // ...
}
```

如果行过长，缩进所有情况并用空行分隔它们以避免[缩进混淆](#缩进混淆)：

```go
// Good:
switch db.TransactionStatus() {
case
    db.TransactionStarting,
    db.TransactionActive,
    db.TransactionWaiting,
    db.TransactionCommitted:

    // ...
case db.NoTransaction:
    // ...
default:
    // ...
}
```

在将变量与常量进行比较的条件中，将变量值放在等号运算符的左侧：

```go
// Good:
if result == "foo" {
  // ...
}
```

而不是常量在前的不太清晰的措辞（["Yoda 风格条件"](https://en.wikipedia.org/wiki/Yoda_conditions)）：

```go
// Bad:
if "foo" == result {
  // ...
}
```

## 复制

为避免意外别名和类似 bug，从另一个包复制结构体时要小心。例如，`sync.Mutex` 等同步对象不得复制。

`bytes.Buffer` 类型包含 `[]byte` 切片，并且作为小字符串的优化，包含一个小字节数组，切片可能引用该数组。如果你复制 `Buffer`，副本中的切片可能会别名原始中的数组，导致后续方法调用产生意外效果。

一般来说，如果类型 `T` 的方法与指针类型 `*T` 关联，则不要复制类型 `T` 的值。

```go
// Bad:
b1 := bytes.Buffer{}
b2 := b1
```

调用采用值 receiver 的方法可以隐藏复制。当你编写 API 时，如果你的结构体包含不应复制的字段，通常应采用和返回指针类型。

这些是可接受的：

```go
// Good:
type Record struct {
  buf bytes.Buffer
  // 其他字段省略
}

func New() *Record {...}

func (r *Record) Process(...) {...}

func Consumer(r *Record) {...}
```

但这些通常是错误的：

```go
// Bad:
type Record struct {
  buf bytes.Buffer
  // 其他字段省略
}


func (r Record) Process(...) {...} // 复制 r.buf

func Consumer(r Record) {...} // 复制 r.buf
```

此指导也适用于复制 `sync.Mutex`。

## 不要恐慌

不要将 `panic` 用于正常错误处理。相反，使用 `error` 和多个返回值。参见 [Effective Go 关于错误的部分]。

在 `package main` 和初始化代码中，考虑对应该终止程序的错误（例如无效配置）使用 [`log.Exit`]，因为在许多情况下堆栈跟踪对读者没有帮助。请注意 [`log.Exit`] 调用 [`os.Exit`]，任何延迟函数都不会运行。

对于表示"不可能"条件的错误，即应该始终在代码审查和/或测试期间捕获的 bug，函数可以合理地返回错误或调用 [`log.Fatal`]。

另请参阅[何时恐慌可接受](../best-practices#when-to-panic)。

**注意：** `log.Fatalf` 不是标准库日志。参见 [#logging]。

[Effective Go 关于错误的部分]: http://golang.org/doc/effective_go.html#errors
[`os.Exit`]: https://pkg.go.dev/os#Exit

## Must 函数

在失败时停止程序的设置辅助函数遵循 `MustXYZ`（或 `mustXYZ`）的命名约定。一般来说，它们应该只在程序启动早期调用，而不是在用户输入等事物上调用，后者优先使用正常的 Go 错误处理。

这通常出现在[包初始化时](https://golang.org/ref/spec#Package_initialization)调用以初始化包级变量的函数中（例如 [template.Must](https://golang.org/pkg/text/template/#Must) 和 [regexp.MustCompile](https://golang.org/pkg/regexp/#MustCompile)）。

```go
// Good:
func MustParse(version string) *Version {
    v, err := Parse(version)
    if err != nil {
        panic(fmt.Sprintf("MustParse(%q) = _, %v", version, err))
    }
    return v
}

// 包级"常量"。如果我们想使用 `Parse`，我们将不得不在 `init` 中设置值。
var DefaultVersion = MustParse("1.2.3")
```

相同的约定可用于仅停止当前测试（使用 `t.Fatal`）的测试辅助函数。此类辅助函数在创建测试值时通常很方便，例如在[表驱动测试](#表驱动测试)的结构体字段中，因为返回错误的函数不能直接分配给结构体字段。

```go
// Good:
func mustMarshalAny(t *testing.T, m proto.Message) *anypb.Any {
  t.Helper()
  any, err := anypb.New(m)
  if err != nil {
    t.Fatalf("mustMarshalAny(t, m) = %v; want %v", err, nil)
  }
  return any
}

func TestCreateObject(t *testing.T) {
  tests := []struct{
    desc string
    data *anypb.Any
  }{
    {
      desc: "my test case",
      // 在表驱动测试用例中直接创建值。
      data: mustMarshalAny(t, mypb.Object{}),
    },
    // ...
  }
  // ...
}
```

在这两种情况下，此模式的价值在于辅助函数可以在"值"上下文中调用。这些辅助函数不应在难以确保错误被捕获的地方调用，也不应在应[检查]错误的上下文中调用（例如在许多请求处理程序中）。对于常量输入，这允许测试轻松确保 `Must` 参数格式正确，对于非常量输入，它允许测试验证错误是否被[正确处理或传播](../best-practices#error-handling)。

在测试中使用 `Must` 函数时，通常应将它们[标记为测试辅助函数](#标记测试辅助函数)并在出错时调用 `t.Fatal`（有关使用它的更多注意事项，请参阅[测试辅助函数中的错误处理](../best-practices#test-helper-error-handling)）。

当可以进行[普通错误处理](../best-practices#error-handling)（包括一些重构）时，不应使用它们：

```go
// Bad:
func Version(o *servicepb.Object) (*version.Version, error) {
    // 返回错误而不是使用 Must 函数。
    v := version.MustParse(o.GetVersionString())
    return dealiasVersion(v)
}
```

## Goroutine 生命周期

启动 goroutine 时，明确它们何时或是否退出。

Goroutine 可能通过阻塞在 channel 发送或接收上而泄漏。垃圾收集器不会终止阻塞在 channel 上的 goroutine，即使没有其他 goroutine 引用该 channel。

即使 goroutine 没有泄漏，在不再需要时让它们仍在运行也可能导致其他细微且难以诊断的问题。在已关闭的 channel 上发送会导致 panic。

```go
// Bad:
ch := make(chan int)
ch <- 42
close(ch)
ch <- 13 // panic
```

在"结果不再需要后"修改仍在使用的输入可能导致数据竞争。让 goroutine 任意长时间运行可能导致不可预测的内存使用。

并发代码应编写得使 goroutine 生命周期显而易见。通常这意味着将同步相关代码限制在函数范围内，并将逻辑提取到[同步函数]中。如果并发仍然不明显，记录 goroutine 何时以及为何退出很重要。

遵循关于 context 使用的最佳实践的代码通常有助于使这一点清晰。通常使用 [`context.Context`] 管理：

```go
// Good:
func (w *Worker) Run(ctx context.Context) error {
    var wg sync.WaitGroup
    // ...
    for item := range w.q {
        // 处理最迟在 context 取消时返回。
        wg.Add(1)
        go func() {
            defer wg.Done()
            process(ctx, item)
        }()
    }
    // ...
    wg.Wait()  // 防止启动的 goroutine 比此函数存活更久。
}
```

上面还有其他变体使用原始信号 channel（如 `chan struct{}`）、同步变量、[条件变量][rethinking-slides] 等。重要的是 goroutine 的结束对后续维护者是明显的。

相比之下，以下代码对其启动的 goroutine 何时完成粗心大意：

```go
// Bad:
func (w *Worker) Run() {
    // ...
    for item := range w.q {
        // 处理在完成时返回，如果曾经完成，可能没有干净地处理状态转换或 Go 程序本身的终止。
        go process(item)
    }
    // ...
}
```

这段代码可能看起来没问题，但有几个潜在问题：

- 代码在生产中可能有未定义的行为，程序可能不会干净地终止，即使操作系统释放了资源。
- 由于代码的不确定生命周期，代码难以有意义地测试。
- 代码可能如上所述泄漏资源。

另请参阅：

- [永远不要在不知道它将如何停止的情况下启动 goroutine][cheney-stop]
- 重新思考经典并发模式：[幻灯片][rethinking-slides]、[视频][rethinking-video]
- [Go 程序何时结束]
- [文档约定：Contexts]

[同步函数]: #synchronous-functions
[cheney-stop]: https://dave.cheney.net/2016/12/22/never-start-a-goroutine-without-knowing-how-it-will-stop
[rethinking-slides]: https://drive.google.com/file/d/1nPdvhB0PutEJzdCq5ms6UI58dp50fcAN/view
[rethinking-video]: https://www.youtube.com/watch?v=5zXAHh5tJqQ
[Go 程序何时结束]: https://changelog.com/gotime/165
[文档约定：Contexts]: ../best-practices#documentation-conventions-contexts

## 接口

避免在[真正需求](../guide/01-introduction.md#simplicity)存在之前创建接口。专注于所需行为，而不仅仅是抽象命名模式（如"服务"或"仓库"等）。

- 不要仅为抽象或测试目的将 RPC 客户端包装在新的手动接口中。相反，[使用真实传输](../best-practices#use-real-transports)（[测试 RPC]）。
- 不要仅为测试定义后门或导出接口的[测试替身]实现。优先通过真实实现的[公共 API] 进行测试。

设计接口要小，以便更容易实现和组合（[GoTip #78: Minimal Viable Interfaces]）。适当记录接口，包括其契约、边缘情况和预期错误。如果接口类型仅在包内部使用，则保持未导出。

接口的消费者应定义它（而不是实现接口的包），确保它只包含他们实际使用的方法。如果接口是产品（通用协议），生产者包可以导出接口以防止接口重定义膨胀。

有一句格言：函数应将接口作为参数但返回具体类型（[GoTip #49: Accept Interfaces, Return Concrete Types]）。返回具体类型允许调用者访问该特定实现的每个公共方法和字段，而不仅仅是预选接口中定义的方法子集。调用者仍然可以将该具体结果传递给任何其他期望接口的函数。有时返回接口对于封装（例如 `error` 接口）是可接受的，某些构造（如命令、链、工厂和[策略](https://en.wikipedia.org/wiki/Strategy_pattern)模式）也是如此。

有关接口的更深入讨论，请参阅[最佳实践接口部分](../best-practices#interfaces)。

[GoTip #78: Minimal Viable Interfaces]: https://google.github.io/styleguide/go/index.html#gotip
[GoTip #49: Accept Interfaces, Return Concrete Types]: https://google.github.io/styleguide/go/index.html#gotip
[测试 RPC]: https://codelabs.developers.google.com/grpc/getting-started-grpc-go#3
[测试替身]: https://abseil.io/resources/swe-book/html/ch13.html
[公共 API]: https://abseil.io/resources/swe-book/html/ch12.html#test_via_public_apis

## 泛型

泛型（正式称为"[类型参数]"）在满足业务需求时是允许的。在许多应用中，使用现有语言特性（切片、映射、接口等）的传统方法同样有效，且没有额外的复杂性，因此要警惕过早使用。参见关于[最少机制](../guide/01-introduction.md#least-mechanism)的讨论。

引入使用泛型的导出 API 时，确保有适当的文档。强烈鼓励包含激励性的可运行[示例]。

不要仅仅因为你实现的算法或数据结构不关心其成员元素的类型就使用泛型。如果实际上只实例化了一种类型，首先让你的代码在该类型上工作，完全不使用泛型。添加多态性将比删除发现不必要的抽象更简单。

不要使用泛型来发明特定领域语言（DSL）。特别是，避免引入可能给读者带来重大负担的错误处理框架。相反，优先使用既定的[错误处理](#错误处理)实践。对于测试，要特别警惕引入[断言库](#断言库)或导致不太有用的[测试失败](#有用的测试失败)的框架。

一般来说：

- [编写代码，不要设计类型]。来自 Robert Griesemer 和 Ian Lance Taylor 的 GopherCon 演讲。
- 如果你有几个共享有用统一接口的类型，考虑使用该接口对解决方案建模。可能不需要泛型。
- 否则，与其依赖 `any` 类型和过度的[类型切换](https://tour.golang.org/methods/16)，考虑泛型。

另请参阅：

- [在 Go 中使用泛型]，Ian Lance Taylor 的演讲
- Go 网页上的[泛型教程]

[泛型教程]: https://go.dev/doc/tutorial/generics
[类型参数]: https://go.dev/design/43651-type-parameters
[在 Go 中使用泛型]: https://www.youtube.com/watch?v=nr8EpUO9jhw
[编写代码，不要设计类型]: https://www.youtube.com/watch?v=Pa_e9EeCdy8&t=1250s

## 传递值

不要仅为节省几个字节而将指针作为函数参数传递。如果函数始终仅将参数 `x` 读取为 `*x`，则参数不应是指针。常见情况包括传递字符串指针（`*string`）或接口值指针（`*io.Reader`）。在这两种情况下，值本身是固定大小的，可以直接传递。

此建议不适用于大型结构体，甚至不适用于可能增长的小型结构体。特别是，协议缓冲区消息通常应通过指针而不是值来处理。指针类型满足 `proto.Message` 接口（被 `proto.Marshal`、`protocmp.Transform` 等接受），并且协议缓冲区消息可能相当大，并且通常会随着时间增长。

## Receiver 类型

[方法 receiver] 可以作为值或指针传递，就像它是普通函数参数一样。两者之间的选择基于方法应属于哪个[方法集]。

[方法 receiver]: https://golang.org/ref/spec#Method_declarations
[方法集]: https://golang.org/ref/spec#Method_sets

**正确性胜过速度或简洁性。** 在某些情况下，你必须使用指针值。在其他情况下，对于大型类型选择指针，或者如果你不确定代码将如何增长，选择指针以实现未来证明；对于简单的[普通旧数据]使用值。

下面的列表详细说明了每种情况：

- 如果 receiver 是切片，并且方法不重新切片或重新分配切片，使用值而不是指针。

  ```go
  // Good:
  type Buffer []byte

  func (b Buffer) Len() int { return len(b) }
  ```

- 如果方法需要修改 receiver，receiver 必须是指针。

  ```go
  // Good:
  type Counter int

  func (c *Counter) Inc() { *c++ }

  // 参见 https://pkg.go.dev/container/heap。
  type Queue []Item

  func (q *Queue) Push(x Item) { *q = append([]Item{x}, *q...) }
  ```

- 如果 receiver 是包含[不能安全复制]的字段的结构体，使用指针 receiver。常见示例是 [`sync.Mutex`] 和其他同步类型。

  ```go
  // Good:
  type Counter struct {
      mu    sync.Mutex
      total int
  }

  func (c *Counter) Inc() {
      c.mu.Lock()
      defer c.mu.Unlock()
      c.total++
  }
  ```

  **提示：** 检查类型的 [Godoc] 以了解复制是否安全。

- 如果 receiver 是"大型"结构体或数组，指针 receiver 可能更高效。传递结构体等同于将其所有字段或元素作为参数传递给方法。如果这似乎太大而无法[按值传递](#传递值)，指针是不错的选择。

- 对于将调用或与修改 receiver 的其他函数并发运行的方法，如果这些修改不应被你的方法看到，则使用值；否则使用指针。

- 如果 receiver 是结构体或数组，其任何元素是指向可能被修改的内容的指针，则优先使用指针 receiver 以向读者明确可变性意图。

  ```go
  // Good:
  type Counter struct {
      m *Metric
  }

  func (c *Counter) Inc() {
      c.m.Add(1)
  }
  ```

- 如果 receiver 是[内置类型]（如整数或字符串），不需要修改，则使用值。

  ```go
  // Good:
  type User string

  func (u User) String() { return string(u) }
  ```

- 如果 receiver 是 map、函数或 channel，使用值而不是指针。

  ```go
  // Good:
  // 参见 https://pkg.go.dev/net/http#Header。
  type Header map[string][]string

  func (h Header) Add(key, value string) { /* 省略 */ }
  ```

- 如果 receiver 是"小型"数组或结构体，自然是值类型，没有可变字段且没有指针，值 receiver 通常是正确的选择。

  ```go
  // Good:
  // 参见 https://pkg.go.dev/time#Time。
  type Time struct { /* 省略 */ }

  func (t Time) Add(d Duration) Time { /* 省略 */ }
  ```

- 有疑问时，使用指针 receiver。

作为一般准则，优先使类型的方法全部为指针方法或全部为值方法。

**注意：** 关于传递值还是指针给函数是否会影响性能存在很多错误信息。编译器可以选择将指针传递给栈上的值以及复制栈上的值，但在大多数情况下，这些考虑不应超过代码的可读性和正确性。当性能确实重要时，在决定一种方法优于另一种方法之前，使用现实的基准测试对两种方法进行性能分析非常重要。

[普通旧数据]: https://en.wikipedia.org/wiki/Passive_data_structure
[`sync.Mutex`]: https://pkg.go.dev/sync#Mutex
[内置类型]: https://pkg.go.dev/builtin

## `switch` 和 `break`

不要在 `switch` 子句末尾使用没有目标标签的 `break` 语句；它们是多余的。与 C 和 Java 不同，Go 中的 `switch` 子句会自动 break，需要 `fallthrough` 语句才能实现 C 风格行为。如果你想澄清空子句的目的，请使用注释而不是 `break`。

```go
// Good:
switch x {
case "A", "B":
    buf.WriteString(x)
case "C":
    // 在 switch 语句外处理
default:
    return fmt.Errorf("unknown value: %q", x)
}
```

```go
// Bad:
switch x {
case "A", "B":
    buf.WriteString(x)
    break // 这个 break 是多余的
case "C":
    break // 这个 break 是多余的
default:
    return fmt.Errorf("unknown value: %q", x)
}
```

> **注意：** 如果 `switch` 子句在 `for` 循环内，在 `switch` 内使用 `break` 不会退出外层 `for` 循环。
>
> ```go
> for {
>   switch x {
>   case "A":
>      break // 退出 switch，不是循环
>   }
> }
> ```
>
> 要退出外层循环，请在 `for` 语句上使用标签：
>
> ```go
> loop:
>   for {
>     switch x {
>     case "A":
>        break loop // 退出循环
>     }
>   }
> ```

## 同步函数

同步函数直接返回其结果，并在返回前完成任何回调或 channel 操作。优先使用同步函数而不是异步函数。

同步函数将 goroutine 保持在调用范围内。这有助于推理其生命周期，并避免泄漏和数据竞争。同步函数也更容易测试，因为调用者可以传递输入并检查输出，而无需轮询或同步。

如果需要，调用者可以通过在单独的 goroutine 中调用函数来添加并发性。然而，在调用者端删除不必要的并发是相当困难的（有时不可能）。

另请参阅：

- "重新思考经典并发模式"，Bryan Mills 的演讲：[幻灯片][rethinking-slides]，[视频][rethinking-video]

## 类型别名

使用*类型定义* `type T1 T2` 来定义新类型。使用[*类型别名*] `type T1 = T2` 来引用现有类型而不定义新类型。类型别名很少见；它们的主要用途是帮助将包迁移到新的源代码位置。不需要时不要使用类型别名。

[*类型别名*]: http://golang.org/ref/spec#Type_declarations

## 使用 %q

Go 的格式函数（`fmt.Printf` 等）有 `%q` 动词，它在双引号内打印字符串。

```go
// Good:
fmt.Printf("value %q looks like English text", someText)
```

优先使用 `%q` 而不是使用 `%s` 手动执行等效操作：

```go
// Bad:
fmt.Printf("value \"%s\" looks like English text", someText)
// 也要避免手动用单引号包装字符串：
fmt.Printf("value '%s' looks like English text", someText)
```

在面向人类的输出中，当输入值可能为空或包含控制字符时，建议使用 `%q`。很难注意到静默的空字符串，但 `""` 作为这样的字符串清晰可见。

## 使用 any

Go 1.18 引入了 `any` 类型作为 `interface{}` 的[别名]。因为它是别名，`any` 在许多情况下等同于 `interface{}`，在其他情况下可以通过显式转换轻松互换。在新代码中优先使用 `any`。

[别名]: https://go.googlesource.com/proposal/+/master/design/18130-type-alias.md
