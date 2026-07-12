---
title: "Go 风格决策 - 命名"
category: "Go"
tags: [Google, Style Guide, Go, Decisions, Naming]
---

# Go 风格决策 - 命名

有关命名的总体指导，请参阅[核心风格指南](../guide/02-naming.md)中的命名部分。以下部分对命名中的特定领域提供进一步澄清。

## 下划线

Go 中的名称通常不应包含下划线。此原则有三个例外：

1. 仅由生成代码导入的包名可以包含下划线。有关如何选择多词包名的更多详细信息，请参阅[包名](#包名)。
2. `*_test.go` 文件中的测试、基准测试和示例函数名可以包含下划线。
3. 与操作系统或 cgo 互操作的底层库可以重用标识符，如 [`syscall`] 中所做的那样。在大多数代码库中，这种情况预计非常罕见。

**注意：** 源代码的文件名不是 Go 标识符，不必遵循这些约定。它们可以包含下划线。

[`syscall`]: https://pkg.go.dev/syscall#pkg-constants

## 包名

在 Go 中，包名必须简洁，只使用小写字母和数字（例如，[`k8s`]、[`oauth2`]）。多词包名应保持完整且全部小写（例如，[`tabwriter`] 而不是 `tabWriter`、`TabWriter` 或 `tab_writer`）。

避免选择可能被常用本地变量名[遮蔽]的包名。例如，`usercount` 是比 `count` 更好的包名，因为 `count` 是常用的变量名。

Go 包名不应有下划线。如果你需要导入名称中确实有下划线的包（通常来自生成的或第三方代码），必须在导入时将其重命名为适合在 Go 代码中使用的名称。

一个例外是仅由生成代码导入的包名可以包含下划线。具体示例包括：

- 使用 `_test` 后缀用于仅测试包导出 API 的单元测试（`testing` 包称这些为["黑盒测试"](https://pkg.go.dev/testing)）。例如，包 `linkedlist` 必须在名为 `linkedlist_test` 的包中定义其黑盒单元测试（不是 `linked_list_test`）
- 使用下划线和 `_test` 后缀用于指定功能或集成测试的包。例如，链表服务集成测试可以命名为 `linked_list_service_test`
- 使用 `_test` 后缀用于[包级文档示例](https://go.dev/blog/examples)

[`tabwriter`]: https://pkg.go.dev/text/tabwriter
[`k8s`]: https://pkg.go.dev/k8s.io/client-go/kubernetes
[`oauth2`]: https://pkg.go.dev/golang.org/x/oauth2
[遮蔽]: ../best-practices#shadowing

避免使用无信息量的包名，如 `util`、`utility`、`common`、`helper`、`model`、`testhelper` 等，这些名称会引诱包的用户在导入时[重命名](#导入重命名)。参见：

- [关于所谓"实用工具包"的指导](../best-practices#util-packages)
- [Go Tip #97: 名称中的内容](https://google.github.io/styleguide/go/index.html#gotip)
- [Go Tip #108: 好包名的力量](https://google.github.io/styleguide/go/index.html#gotip)

当导入的包被重命名时（例如 `import foopb "path/to/foo_go_proto"`），包的本地名称必须遵守上述规则，因为本地名称决定了文件中包的符号如何被引用。如果给定的导入在多个文件中被重命名，特别是在相同或附近的包中，应尽可能使用相同的本地名称以保持一致性。

参见：[Go 博客文章关于包名](https://go.dev/blog/package-names)。

## Receiver 名称

[Receiver] 变量名称必须：

- 简短（通常一两个字母长）
- 是类型本身的缩写
- 一致地应用于该类型的每个 receiver
- 不是下划线；如果未使用则省略名称

| 长名称 | 更好的名称 |
|--------|------------|
| `func (tray Tray)` | `func (t Tray)` |
| `func (info *ResearchInfo)` | `func (ri *ResearchInfo)` |
| `func (this *ReportWriter)` | `func (w *ReportWriter)` |
| `func (self *Scanner)` | `func (s *Scanner)` |

[Receiver]: https://golang.org/ref/spec#Method_declarations

## 常量名称

常量名称必须像 Go 中的所有其他名称一样使用 [MixedCaps]。（[导出]的常量以大写字母开头，而未导出的常量以小写字母开头。）即使这会破坏其他语言的约定也适用。常量名称不应是其值的派生词，而应解释该值表示什么。

```go
// Good:
const MaxPacketSize = 512

const (
    ExecuteBit = 1 << iota
    WriteBit
    ReadBit
)
```

[MixedCaps]: ../guide/02-naming.md#mixedcaps
[导出]: https://tour.golang.org/basics/3

不要使用非 MixedCaps 常量名称或带有 `K` 前缀的常量。

```go
// Bad:
const MAX_PACKET_SIZE = 512
const kMaxBufferSize = 1024
const KMaxUsersPergroup = 500
```

根据常量的角色而非其值来命名常量。如果常量除了其值之外没有角色，则将其定义为常量是不必要的。

```go
// Bad:
const Twelve = 12

const (
    UserNameColumn = "username"
    GroupColumn    = "group"
)
```

## 缩写词

名称中是缩写词或首字母缩略词（例如 `URL` 和 `NATO`）的单词应具有相同的大小写。`URL` 应显示为 `URL` 或 `url`（如 `urlPony` 或 `URLPony`），永远不要是 `Url`。作为一般规则，标识符（例如 `ID` 和 `DB`）也应像其在英语散文中的用法一样大写。

- 在具有多个缩写词的名称中（例如 `XMLAPI`，因为它包含 `XML` 和 `API`），给定缩写词内的每个字母应具有相同的大小写，但名称中的每个缩写词不需要具有相同的大小写。
- 在包含小写字母的缩写词的名称中（例如 `DDoS`、`iOS`、`gRPC`），缩写词应按其在标准散文中的形式出现，除非你需要为[导出性]更改第一个字母。在这些情况下，整个缩写词应为相同的大小写（例如 `ddos`、`IOS`、`GRPC`）。

[导出性]: https://golang.org/ref/spec#Exported_identifiers

| 英语用法 | 作用域 | 正确 | 不正确 |
|----------|--------|------|--------|
| XML API | 导出 | `XMLAPI` | `XmlApi`, `XMLApi`, `XmlAPI`, `XMLapi` |
| XML API | 未导出 | `xmlAPI` | `xmlapi`, `xmlApi` |
| iOS | 导出 | `IOS` | `Ios`, `IoS` |
| iOS | 未导出 | `iOS` | `ios` |
| gRPC | 导出 | `GRPC` | `Grpc` |
| gRPC | 未导出 | `gRPC` | `grpc` |
| DDoS | 导出 | `DDoS` | `DDOS`, `Ddos` |
| DDoS | 未导出 | `ddos` | `dDoS`, `dDOS` |
| ID | 导出 | `ID` | `Id` |
| ID | 未导出 | `id` | `iD` |
| DB | 导出 | `DB` | `Db` |
| DB | 未导出 | `db` | `dB` |
| Txn | 导出 | `Txn` | `TXN` |

## Getter

函数和方法名称不应使用 `Get` 或 `get` 前缀，除非底层概念使用"get"一词（例如 HTTP GET）。优先直接以名词开头命名，例如使用 `Counts` 而不是 `GetCounts`。

如果函数涉及执行复杂计算或执行远程调用，可以使用不同的词（如 `Compute` 或 `Fetch`）代替 `Get`，以向读者明确函数调用可能需要时间并可能阻塞或失败。

## 变量名称

一般经验法则是，名称的长度应与其作用域的大小成正比，与其在该作用域内使用的次数成反比。在文件作用域创建的变量可能需要多个词，而仅限于单个内部块的变量可以是单个词甚至只是一两个字符，以保持代码清晰并避免多余信息。

以下是粗略基线。这些数字指导不是严格规则。根据上下文、[清晰性]和[精炼性]应用判断。

- 小作用域是执行一两个小操作的地方，比如 1-7 行
- 中作用域是几个小操作或一个大操作，比如 8-15 行
- 大作用域是一个或几个大操作，比如 15-25 行
- 非常大的作用域是跨越超过一页的任何内容（比如超过 25 行）

[清晰性]: ../guide/01-introduction.md#clarity
[精炼性]: ../guide/01-introduction.md#concision

在小作用域中可能完全清晰的名称（例如 `c` 表示计数器）在较大作用域中可能不够，需要澄清以提醒读者其在代码中的目的。具有许多变量或表示相似值或概念的变量的作用域可能需要比作用域建议的更长的变量名。

概念的特异性也有助于保持变量名简洁。例如，假设只使用单个数据库，像 `db` 这样的短变量名通常保留给非常小的作用域，即使作用域非常大也可能保持完全清晰。在这种情况下，基于作用域大小，单个词 `database` 可能是可接受的，但不是必需的，因为 `db` 是该词的非常常见的缩写，几乎没有其他解释。

本地变量的名称应反映其包含的内容以及在当前上下文中的使用方式，而不是值的来源。例如，通常最好的本地变量名与结构体或协议缓冲区字段名不同。

一般来说：

- 像 `count` 或 `options` 这样的单个词名称是很好的起点
- 可以添加额外的词来消除相似名称的歧义，例如 `userCount` 和 `projectCount`
- 不要简单地省略字母以节省输入。例如 `Sandbox` 优于 `Sbx`，特别是对于导出名称
- 从大多数变量名中省略[类型和类词]
- 省略从[周围上下文]中清晰的词

[类型和类词]: #repetitive-with-type
[周围上下文]: #repetitive-in-context

### 单字母变量名

单字母变量名可以是最大限度减少[重复](#repetition)的有用工具，但也可能使代码不必要地不透明。将其使用限制在完整词显而易见且出现会重复的情况。

一般来说：

- 对于[方法 receiver 变量]，优先使用一个字母或两个字母的名称
- 对常见类型使用熟悉的变量名通常很有帮助：
  - `r` 用于 `io.Reader` 或 `*http.Request`
  - `w` 用于 `io.Writer` 或 `http.ResponseWriter`
- 单字母标识符可接受作为整数循环变量，特别是对于索引（例如 `i`）和坐标（例如 `x` 和 `y`）
- 当作用域较短时，缩写词可以是可接受的循环标识符，例如 `for _, n := range nodes { ... }`

[方法 receiver 变量]: #receiver-names

## 重复

Go 源代码应避免不必要的重复。一个常见的来源是重复的名称，通常包含不必要的词或重复其上下文或类型。如果相同或相似的代码段在附近多次出现，代码本身也可能不必要地重复。

重复命名可以有多种形式，包括：

### 包 vs 导出符号名

命名导出符号时，包名始终在包外部可见，因此应减少或消除两者之间的冗余信息。如果包仅导出一个类型并以包本身命名，构造函数的规范名称是 `New`（如果需要的话）。

> **示例：** 重复名称 -> 更好名称
>
> - `widget.NewWidget` -> `widget.New`
> - `widget.NewWidgetWithName` -> `widget.NewWithName`
> - `db.LoadFromDatabase` -> `db.Load`
> - `goatteleportutil.CountGoatsTeleported` -> `gtutil.CountGoatsTeleported` 或 `goatteleport.Count`
> - `myteampb.MyTeamMethodRequest` -> `mtpb.MyTeamMethodRequest` 或 `myteampb.MethodRequest`

### 变量名 vs 类型

编译器始终知道变量的类型，在大多数情况下，读者通过其使用方式也能清楚变量的类型。只有当变量的值在同一作用域中出现两次时，才需要澄清其类型。

| 重复名称 | 更好名称 |
|----------|----------|
| `var numUsers int` | `var users int` |
| `var nameString string` | `var name string` |
| `var primaryProject *Project` | `var primary *Project` |

如果值以多种形式出现，可以通过额外的词（如 `raw` 和 `parsed`）或通过底层表示来澄清：

```go
// Good:
limitRaw := r.FormValue("limit")
limit, err := strconv.Atoi(limitRaw)
```

```go
// Good:
limitStr := r.FormValue("limit")
limit, err := strconv.Atoi(limitStr)
```

### 外部上下文 vs 本地名称

包含来自周围上下文的信息的名称通常会产生额外的噪音而没有益处。包名、方法名、类型名、函数名、导入路径甚至文件名都可以提供自动限定其中所有名称的上下文。

```go
// Bad:
// 在包 "ads/targeting/revenue/reporting" 中
type AdsTargetingRevenueReport struct{}

func (p *Project) ProjectName() string
```

```go
// Good:
// 在包 "ads/targeting/revenue/reporting" 中
type Report struct{}

func (p *Project) Name() string
```

```go
// Bad:
// 在包 "sqldb" 中
type DBConnection struct{}
```

```go
// Good:
// 在包 "sqldb" 中
type Connection struct{}
```

```go
// Bad:
// 在包 "ads/targeting" 中
func Process(in *pb.FooProto) *Report {
    adsTargetingID := in.GetAdsTargetingID()
}
```

```go
// Good:
// 在包 "ads/targeting" 中
func Process(in *pb.FooProto) *Report {
    id := in.GetAdsTargetingID()
}
```

重复通常应在符号用户的上下文中进行评估，而不是孤立地进行。例如，以下代码有许多在某些情况下可能没问题但在上下文中冗余的名称：

```go
// Bad:
func (db *DB) UserCount() (userCount int, err error) {
    var userCountInt64 int64
    if dbLoadError := db.LoadFromDatabase("count(distinct users)", &userCountInt64); dbLoadError != nil {
        return 0, fmt.Errorf("failed to load user count: %s", dbLoadError)
    }
    userCount = int(userCountInt64)
    return userCount, nil
}
```

相反，关于从上下文或使用中清晰的名称的信息通常可以省略：

```go
// Good:
func (db *DB) UserCount() (int, error) {
    var count int64
    if err := db.Load("count(distinct users)", &count); err != nil {
        return 0, fmt.Errorf("failed to load user count: %s", err)
    }
    return int(count), nil
}
```
