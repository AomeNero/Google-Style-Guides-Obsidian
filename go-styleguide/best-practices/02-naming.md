---
title: "Go 最佳实践 - 命名"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Naming]
---

# Go 最佳实践 - 命名

## 函数和方法名称

### 避免重复

为函数或方法选择名称时，考虑名称将被阅读的上下文。考虑以下建议，以避免在调用点过多[重复](../decisions/02-naming.md#重复)：

- 以下内容通常可以从函数和方法名称中省略：
  - 输入和输出的类型（当没有冲突时）
  - 方法 receiver 的类型
  - 输入或输出是否是指针

- 对于函数，不要[重复包名](../decisions/02-naming.md#包-vs-导出符号名)。

  ```go
  // Bad:
  package yamlconfig

  func ParseYAMLConfig(input string) (*Config, error)
  ```

  ```go
  // Good:
  package yamlconfig

  func Parse(input string) (*Config, error)
  ```

- 对于方法，不要重复方法 receiver 的名称。

  ```go
  // Bad:
  func (c *Config) WriteConfigTo(w io.Writer) (int64, error)
  ```

  ```go
  // Good:
  func (c *Config) WriteTo(w io.Writer) (int64, error)
  ```

- 不要重复作为参数传递的变量的名称。

  ```go
  // Bad:
  func OverrideFirstWithSecond(dest, source *Config) error
  ```

  ```go
  // Good:
  func Override(dest, source *Config) error
  ```

- 不要重复返回值的名称和类型。

  ```go
  // Bad:
  func TransformToJSON(input *Config) *jsonconfig.Config
  ```

  ```go
  // Good:
  func Transform(input *Config) *jsonconfig.Config
  ```

当需要消除相似名称的歧义时，包含额外信息是可接受的。

```go
// Good:
func (c *Config) WriteTextTo(w io.Writer) (int64, error)
func (c *Config) WriteBinaryTo(w io.Writer) (int64, error)
```

### 命名约定

为函数和方法选择名称时有一些其他常见约定：

- 返回某些内容的函数使用类似名词的名称。

  ```go
  // Good:
  func (c *Config) JobName(key string) (value string, ok bool)
  ```

  这的一个推论是函数和方法名称应[避免前缀 `Get`](../decisions/02-naming.md#getter)。

  ```go
  // Bad:
  func (c *Config) GetJobName(key string) (value string, ok bool)
  ```

- 执行某些操作的函数使用类似动词的名称。

  ```go
  // Good:
  func (c *Config) WriteDetail(w io.Writer) (int64, error)
  ```

- 仅涉及类型不同的相同函数在名称末尾包含类型的名称。

  ```go
  // Good:
  func ParseInt(input string) (int, error)
  func ParseInt64(input string) (int64, error)
  func AppendInt(buf []byte, value int) []byte
  func AppendInt64(buf []byte, value int64) []byte
  ```

  如果有明确的"主要"版本，可以从该版本的名称中省略类型：

  ```go
  // Good:
  func (c *Config) Marshal() ([]byte, error)
  func (c *Config) MarshalText() (string, error)
  ```

## 测试替身和辅助包

你可以应用几种规范来[命名]提供测试辅助函数，特别是[测试替身]的包和类型。测试替身可以是 stub、fake、mock 或 spy。

这些示例大多使用 stub。如果你的代码使用 fake 或其他类型的测试替身，请相应更新你的名称。

[命名]: ../guide/02-naming.md
[测试替身]: https://abseil.io/resources/swe-book/html/ch13.html#basic_concepts

假设你有一个专注于提供类似以下生产代码的包：

```go
package creditcard

import (
    "errors"

    "path/to/money"
)

// ErrDeclined 表示发行方拒绝收费。
var ErrDeclined = errors.New("creditcard: declined")

// Card 包含有关信用卡的信息，如其发行方、到期日和限额。
type Card struct {
    // 省略
}

// Service 允许你对信用卡执行针对外部支付处理供应商的操作，如收费、授权、退款和订阅。
type Service struct {
    // 省略
}

func (s *Service) Charge(c *Card, amount money.Money) error { /* 省略 */ }
```

### 创建测试辅助包

假设你想创建一个包含另一个包的测试替身的包。我们将为此示例使用 `package creditcard`（来自上面）：

一种方法是为测试引入一个新的基于生产代码的 Go 包。安全的选择是在原始包名后附加"test"一词（"creditcard" + "test"）：

```go
// Good:
package creditcardtest
```

除非另有明确说明，以下部分中的所有示例都在 `package creditcardtest` 中。

### 简单情况

你想为 `Service` 添加一组测试替身。因为 `Card` 实际上是一个哑数据类型，类似于协议缓冲区消息，它在测试中不需要特殊处理，所以不需要替身。如果你只预期为一种类型（如 `Service`）提供测试替身，你可以采用简洁的方法来命名替身：

```go
// Good:
import (
    "path/to/creditcard"
    "path/to/money"
)

// Stub 存根 creditcard.Service 并不提供自己的行为。
type Stub struct{}

func (Stub) Charge(*creditcard.Card, money.Money) error { return nil }
```

这严格优于 `StubService` 或非常差的 `StubCreditCardService` 等命名选择，因为基础包名及其领域类型暗示了 `creditcardtest.Stub` 是什么。

最后，如果包是用 Bazel 构建的，确保新包的 `go_library` 规则标记为 `testonly`：

```build
# Good:
go_library(
    name = "creditcardtest",
    srcs = ["creditcardtest.go"],
    deps = [
        ":creditcard",
        ":money",
    ],
    testonly = True,
)
```

上面的方法是传统的，其他工程师会相当好理解。

另请参阅：

- [Go Tip #42: Authoring a Stub for Testing](https://google.github.io/styleguide/go/index.html#gotip)

### 多个测试替身行为

当一种 stub 不够时（例如，你也需要一个总是失败的），我们建议根据它们模拟的行为命名 stub。这里我们将 `Stub` 重命名为 `AlwaysCharges`，并引入一个名为 `AlwaysDeclines` 的新 stub：

```go
// Good:
// AlwaysCharges 存根 creditcard.Service 并模拟成功。
type AlwaysCharges struct{}

func (AlwaysCharges) Charge(*creditcard.Card, money.Money) error { return nil }

// AlwaysDeclines 存根 creditcard.Service 并模拟拒绝收费。
type AlwaysDeclines struct{}

func (AlwaysDeclines) Charge(*creditcard.Card, money.Money) error {
    return creditcard.ErrDeclined
}
```

### 多个类型的多个替身

但现在假设 `package creditcard` 包含多个值得创建替身的类型，如下所示的 `Service` 和 `StoredValue`：

```go
package creditcard

type Service struct {
    // 省略
}

type Card struct {
    // 省略
}

// StoredValue 管理客户信用余额。当退货被记入客户本地账户而不是由信用发行方处理时适用。因此，它被实现为单独的服务。
type StoredValue struct {
    // 省略
}

func (s *StoredValue) Credit(c *Card, amount money.Money) error { /* 省略 */ }
```

在这种情况下，更显式的测试替身命名是合理的：

```go
// Good:
type StubService struct{}

func (StubService) Charge(*creditcard.Card, money.Money) error { return nil }

type StubStoredValue struct{}

func (StubStoredValue) Credit(*creditcard.Card, money.Money) error { return nil }
```

### 测试中的本地变量

当测试中的变量引用替身时，选择最能基于上下文将替身与其他生产类型区分开的名称。考虑一些你想测试的生产代码：

```go
package payment

import (
    "path/to/creditcard"
    "path/to/money"
)

type CreditCard interface {
    Charge(*creditcard.Card, money.Money) error
}

type Processor struct {
    CC CreditCard
}

var ErrBadInstrument = errors.New("payment: instrument is invalid or expired")

func (p *Processor) Process(c *creditcard.Card, amount money.Money) error {
    if c.Expired() {
        return ErrBadInstrument
    }
    return p.CC.Charge(c, amount)
}
```

在测试中，`CreditCard` 的称为"spy"的测试替身与生产类型并列，因此为名称添加前缀可能提高清晰度。

```go
// Good:
package payment

import "path/to/creditcardtest"

func TestProcessor(t *testing.T) {
    var spyCC creditcardtest.Spy
    proc := &Processor{CC: spyCC}

    // 声明省略：card 和 amount
    if err := proc.Process(card, amount); err != nil {
        t.Errorf("proc.Process(card, amount) = %v, want nil", err)
    }

    charges := []creditcardtest.Charge{
        {Card: card, Amount: amount},
    }

    if got, want := spyCC.Charges, charges; !cmp.Equal(got, want) {
        t.Errorf("spyCC.Charges = %v, want %v", got, want)
    }
}
```

这比名称没有前缀时更清晰。

```go
// Bad:
package payment

import "path/to/creditcardtest"

func TestProcessor(t *testing.T) {
    var cc creditcardtest.Spy

    proc := &Processor{CC: cc}

    // 声明省略：card 和 amount
    if err := proc.Process(card, amount); err != nil {
        t.Errorf("proc.Process(card, amount) = %v, want nil", err)
    }

    charges := []creditcardtest.Charge{
        {Card: card, Amount: amount},
    }

    if got, want := cc.Charges, charges; !cmp.Equal(got, want) {
        t.Errorf("cc.Charges = %v, want %v", got, want)
    }
}
```

## 遮蔽

**注意：** 此解释使用两个非正式术语，*覆盖*和*遮蔽*。它们不是 Go 语言规范中的官方概念。

与许多编程语言一样，Go 有可变变量：赋值给变量会更改其值。

```go
// Good:
func abs(i int) int {
    if i < 0 {
        i *= -1
    }
    return i
}
```

当使用 `:=` 运算符的[短变量声明]时，在某些情况下不会创建新变量。我们可以称之为*覆盖*。当原始值不再需要时，这样做是可以的。

```go
// Good:
// innerHandler 是某个请求处理程序的辅助函数，它本身向其他后端发出请求。
func (s *Server) innerHandler(ctx context.Context, req *pb.MyRequest) *pb.MyResponse {
    // 无条件限制此部分请求处理的截止时间。
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel()
    ctxlog.Info(ctx, "Capped deadline in inner request")

    // 此处的代码不再能够访问原始 context。
    // 如果在首次编写此代码时，你预期即使代码增长，也没有操作应该合法使用调用者提供的（可能无界的）原始 context，那么这是好的风格。

    // ...
}
```

但在新作用域中使用短变量声明时要小心：这引入了一个新变量。我们可以称之为*遮蔽*原始变量。块结束后的代码引用原始变量。以下是有 bug 的尝试，条件性地缩短截止时间：

```go
// Bad:
func (s *Server) innerHandler(ctx context.Context, req *pb.MyRequest) *pb.MyResponse {
    // 尝试条件性地限制截止时间。
    if *shortenDeadlines {
        ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
        defer cancel()
        ctxlog.Info(ctx, "Capped deadline in inner request")
    }

    // BUG: 这里的 "ctx" 再次意味着调用者提供的 context。
    // 上面的有 bug 的代码能编译是因为 ctx 和 cancel 都在 if 语句内使用。

    // ...
}
```

代码的正确版本可能是：

```go
// Good:
func (s *Server) innerHandler(ctx context.Context, req *pb.MyRequest) *pb.MyResponse {
    if *shortenDeadlines {
        var cancel func()
        // 注意使用简单赋值，= 而不是 :=。
        ctx, cancel = context.WithTimeout(ctx, 3*time.Second)
        defer cancel()
        ctxlog.Info(ctx, "Capped deadline in inner request")
    }
    // ...
}
```

在我们称之为覆盖的情况下，因为没有新变量，被赋值的类型必须与原始变量的类型匹配。使用遮蔽时，引入了一个全新的实体，因此它可以有不同的类型。有意的遮蔽可能是有用的实践，但如果能提高[清晰性](../guide/01-introduction.md#clarity)，你总是可以使用新名称。

使用与标准包同名的变量在非常小的作用域之外不是好主意，因为这使得该包的自由函数和值无法访问。相反，为你的包选择名称时，避免可能需要[导入重命名](../decisions/04-imports.md#导入重命名)或在客户端导致遮蔽其他良好变量名的名称。

```go
// Bad:
func LongFunction() {
    url := "https://example.com/"
    // 糟糕，现在我们不能在下面的代码中使用 net/url。
}
```

[短变量声明]: https://go.dev/ref/spec#Short_variable_declarations

## 实用工具包

Go 包在 `package` 声明上有一个名称，与导入路径分开。包名称对可读性比路径更重要。

Go 包名称应[与包提供内容相关](../decisions/02-naming.md#包名)。将包仅命名为 `util`、`helper`、`common` 或类似名称通常是糟糕的选择（它可以用作名称的*一部分*）。无信息量的名称使代码更难读，如果过度使用，它们容易引起不必要的[导入冲突](../decisions/04-imports.md#导入重命名)。

相反，考虑调用点将是什么样子。

```go
// Good:
db := spannertest.NewDatabaseFromFile(...)

_, err := f.Seek(0, io.SeekStart)

b := elliptic.Marshal(curve, x, y)
```

即使不知道导入列表（`cloud.google.com/go/spanner/spannertest`、`io` 和 `crypto/elliptic`），你也能大致知道每个调用的作用。使用不太专注的名称，这些可能读作：

```go
// Bad:
db := test.NewDatabaseFromFile(...)

_, err := f.Seek(0, common.SeekStart)

b := helper.Marshal(curve, x, y)
```
