---
title: "Go 最佳实践 - 接口"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Interfaces]
---

# Go 最佳实践 - 接口

Go 中的接口很强大，但可能被过度使用或误解。因为 Go 接口是隐式满足的，它们是结构工具而不是声明工具。以下指导提供了如何在不过度工程化代码库的情况下在 Go 中设计和返回接口的最佳实践。

参见[决策接口部分](../decisions/06-language.md#接口)了解摘要。

## 避免不必要的接口

最常见的错误是在[真正需求](../guide/01-introduction.md#simplicity)存在之前创建接口。

1. **不要将概念与关键字混淆：** 仅仅因为你正在设计"服务"或"仓库"或类似模式，并不意味着你需要命名接口类型（例如 `type Service interface`）。首先关注行为及其具体实现。

2. **重用现有接口：** 如果接口已经存在，特别是在生成的代码中，如 RPC 客户端或服务器，使用它（[测试 RPC]）。不要仅为抽象或测试将生成的 RPC 代码包装在新的手动接口中。相反，[使用真实传输](#使用真实传输)。

3. **不要仅为测试定义后门：** 不要从消费接口的 API 导出接口的[测试替身]实现。相反，设计 API 以便可以使用真实实现的[公共 API] 进行测试。

   每个导出的类型都增加了读者的认知负担。当你在真实实现旁边导出测试替身时，你强迫读者理解三个实体（接口、真实实现和测试替身）而不是一个。

   当你有[实质性需求](../guide/01-introduction.md#least-mechanism)支持替换时，导出测试替身的接口。

当创建接口确实有意义时：

1. **多个实现：** 当有两个或多个具体类型必须由相同的逻辑处理时（例如同时操作 [json.Encoder](https://pkg.go.dev/encoding/json#Encoder) 和 [gob.GobEncoder](https://pkg.go.dev/encoding/gob#GobEncoder) 的东西），API 消费者可以定义接口。

2. **解耦包：** 为打破两个包之间的循环依赖（参见[示例](#避免循环依赖)），API 生产者可以定义接口。

   **注意：** 仔细遵守关于[包大小](03-package-size.md)的指导。引入接口来打破依赖循环通常是包结构不当的信号。

3. **隐藏复杂性：** 当具体类型有巨大的 API 表面，但特定函数只需要一个或两个方法时，API 消费者可以定义接口。

## 接口所有权和可见性

1. **不要不必要地导出接口类型：** 如果接口仅在包内部使用以满足特定逻辑流，则保持接口未导出。导出接口意味着你承诺为外部调用者维护该 API。

2. **消费者定义接口：** 在 Go 中，接口通常属于使用它们的包，而不是实现它们的包。消费者应只定义他们实际使用的方法 [GoTip #78: Minimal Viable Interfaces]，遵守[接口越大，抽象越弱](https://go-proverbs.github.io/)的理念。

   有常见情况，生产者（提供逻辑的包）导出接口通常有意义：

   - **接口是产品：** 当包的主要目的是提供许多不同实现必须遵循的通用协议时，生产者定义接口。例如，[io.Writer](https://pkg.go.dev/io#Writer)、[hash.Hash](https://pkg.go.dev/hash#Hash)。"协议"的概念包括需要集中和规范解释的关键行为方面的[文档](#设计有效接口)（例如预期用例、边缘情况、并发）。另一个突出的例子是 protobuf 生成的接口。它不抽象特定行为，它定义了边界。其目的是确保你的服务器实现完全匹配 `.proto` 文件中定义的架构。在这里，接口作为服务与其客户端之间的严格法律契约。

     对于大型系统，如果接口位于巨大的实现包内部，每个客户端被迫导入整个世界只是引用接口。你可以在独立的、无实现的包中定义接口，避免不必要的符号和潜在的循环依赖。这与 protobuf 生成的代码使用的理念相同。

   - **防止接口膨胀：** 在大型代码库中，如果众多包使用相同的 `AuthService`，而每个包定义相同的 `type Authorizer interface`，维护变得困难。虽然 Go 通常偏好[少量复制胜过少量依赖](https://go-proverbs.github.io/)，但记住维护完美镜像的接口（见上文）跨许多包可能造成不必要的负担。

   - **解决循环依赖：** 参见下面的[示例](#避免循环依赖)。

## 设计有效接口

1. **保持接口小：** 接口越大，[实现和利用它的代码就越难编写](https://go-proverbs.github.io/)。小接口更容易在需要时组合成更大的接口。

2. **文档：** 将每个接口视为你的抽象的"用户手册"。文档的深度应与接口的认知负荷成正比，而不仅仅是其方法的数量。无论接口有十个方法还是单个 `Write` 的 [io.Writer](https://pkg.go.dev/io#Writer)，如果程序员被期望与该类型交互，API 必须被彻底记录。

   - **单方法接口：** 类型本身的文档通常足够（例如 io.Writer）。解释其契约、边缘情况和预期错误。
   - **多方法接口：** 每个单独的方法需要自己的文档。
   - **未导出接口：** 考虑无论如何记录它们。它们通常是将复杂内部逻辑粘合在一起的粘合剂，因为它们对用户不可见，它们容易成为未来维护者（包括你未来的自己）的神秘代码。

3. **接受接口，返回具体类型：** 返回具体类型允许调用者使用值的全部功能，而不被锁定在特定的接口抽象中 [GoTip #49: Accept Interfaces, Return Concrete Types]。

有几种常见情况，返回接口是习惯选择：

1. **封装：** 虽然接口不能严格隐藏导出的类型（因为它们仍然可以通过类型断言访问），但返回接口是限制默认 API 表面和引导调用者行为的强大工具。最常见的例子是 `error` 接口；你[几乎从不返回具体错误类型](../decisions/05-errors.md#返回错误)如 `*MyCustomError`。

   考虑一个实现 `io.Reader` 但也有 `Refill` 方法用于内部桶管理的 `ThrottledReader`。返回具体的 `*ThrottledReader` 会邀请调用者手动管理桶，这可能导致竞争条件或破坏速率限制逻辑。通过返回接口，你告诉调用者你的唯一工作是消费这个 reader。如果你尝试将其强制转换回 `ThrottledReader` 以 `Refill` 内部桶，你正在打破契约。

   ```go
   // Good:
   type ThrottledReader struct {
       source     io.Reader
       limit      int  // 每秒字节数
       balance    int  // 当前字节配额
       lastRefill time.Time
   }

   // Read 使用速率限制逻辑实现 io.Reader 接口。
   func (t *ThrottledReader) Read(p []byte) (int, error) { ... }

   // Refill 手动向桶中添加令牌。
   // 仅供内部使用：从外部调用此方法会破坏速率限制逻辑。
   func (t *ThrottledReader) Refill(amount int) {
       t.balance = min(t.balance + amount, t.limit)
   }

   // New 返回带有速率限制的 io.Reader。
   func New(r io.Reader, bytesPerSec int) io.Reader {
       return &ThrottledReader{
           source:     r,
           limit:      bytesPerSec,
           balance:    bytesPerSec, // 从满桶开始
           lastRefill: time.Now(),
       }
   }
   ```

   这自然引出一个问题：如果 `Refill` 危险，为什么要导出它？在复杂系统中，你经常需要内部编排。例如，`AggregateReader` 管理多个 `ThrottledReader` 值以确保所有流的总带宽保持在全局限制下。此协调器需要调用 Refill 来分发令牌，但处理数据的非高级用户不应看到该功能。

   **注意：** 在返回接口以隐藏实现之前，问："调用这些额外方法的用户真的会破坏系统的完整性或有意义地限制可维护性吗？"如果额外细节允许用户绕过安全检查，或者如果暴露具体类型使得以后在不进行破坏性更改的情况下无法更改底层提供者，你可以返回接口。不要无理由地机械封装。

2. **某些模式：** 如果函数设计为根据运行时做出的决策返回几个不同的具体类型之一，它必须返回接口。这在命令、链、工厂和[策略](https://en.wikipedia.org/wiki/Strategy_pattern)模式中很常见。考虑此代码根据请求的格式选择使用哪个编码器：

   ```go
   // Good:
   func NewWriter(format string) io.Writer {
       switch format {
       case "json":
           return &jsonWriter{}
       case "xml":
           return &xmlWriter{}
       default:
           return &textWriter{}
       }
   }
   ```

   下面的链 API 示例演示了返回接口如何启用多态行为。通过允许调用者使用 `client.Do(req)` 或 `client.WithAuth("token").Do(req)`，你可以交换实现而不破坏调用代码。

   ```go
   // Good:
   type Client interface {
       WithAuth(token string) Client
       Do(req *Request) error
   }
   ```

   这些模式是指导，不是规则。如果单个、健壮的具体类型可以在内部处理抽象，则避免强制使用接口。例如，标准 [database/sql](https://pkg.go.dev/database/sql#DB) 库导出单个具体的 `DB` 类型，而不是强制使用接口来处理 `MySQLDB` 和 `OracleDB` 等类型。

3. <span id="避免循环依赖">**避免循环依赖：**</span> 如果返回具体类型需要导入已经导入你当前包的包，你必须返回接口以打破循环依赖。

   例如：

   ```go
   // Bad:
   package app

   import "myproject/plugin"

   type Config struct {
       APIKey string
   }

   func Start() {
       p := plugin.New()
   }
   ```

   ```go
   // Bad:
   package plugin

   import "myproject/app"  // 错误：导入循环！

   func New() *app.Config {
       return &app.Config{APIKey: "secret"}
   }
   ```

   在这种情况下，`plugin` 的 `New` 不能返回 `*app.Config`，因为这会导致循环导入。为打破这一点，我们利用接口隐式满足的事实。我们将"契约"移动到中立位置或让生产者返回消费者已经理解的接口。

   如果 `plugin` 的 `New` 返回接口而不是具体的 `*app.Config` 结构体，它不再需要导入 `app` 包。

   ```go
   package plugin

   type Configurer interface {
       APIKey() string
   }

   type localConfig struct {
       key string
   }

   func (c localConfig) APIKey() string { return c.key }

   // New 返回接口 Configurer 而不是具体的 app.Config
   func New() Configurer {
       return &localConfig{key: "secret"}
   }
   ```

   ```go
   package app

   import "myproject/plugin"

   func Start() {
       conf := plugin.New()  // 'conf' 现在是 Configurer 接口
       fmt.Println(conf.APIKey())
   }
   ```

   **注意：** 仔细遵守关于[包大小](03-package-size.md)的指导。引入接口来打破依赖循环通常是包结构不当的信号。合并的包通常优于太多太小而无法独立存在的包。

[GoTip #78: Minimal Viable Interfaces]: https://google.github.io/styleguide/go/index.html#gotip
[GoTip #49: Accept Interfaces, Return Concrete Types]: https://google.github.io/styleguide/go/index.html#gotip
[测试 RPC]: https://codelabs.developers.google.com/grpc/getting-started-grpc-go#3
[测试替身]: https://abseil.io/resources/swe-book/html/ch13.html
[公共 API]: https://abseil.io/resources/swe-book/html/ch12.html#test_via_public_apis
