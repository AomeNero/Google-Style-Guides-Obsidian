---
title: "Go 最佳实践 - 函数参数"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Function Arguments]
---

# Go 最佳实践 - 函数参数

不要让函数的签名太长。随着更多参数添加到函数中，单个参数的角色变得不太清楚，相邻的相同类型参数更容易混淆。具有大量参数的函数不太容易记住，在调用点更难阅读。

设计 API 时，考虑将签名日益复杂的高度可配置函数拆分为几个更简单的函数。如果需要，它们可以共享一个（未导出的）实现。

当函数需要许多输入时，考虑为某些参数引入[选项结构](#选项结构)或采用更高级的[可变选项](#可变选项)技术。选择哪种策略的主要考虑因素应该是函数调用在所有预期用例中的样子。

下面的建议主要适用于导出的 API，它们比未导出的 API 持有更高的标准。这些技术对你的用例可能不必要。运用你的判断，平衡[清晰性]和[最少机制]原则。

另请参阅：[Go Tip #24: Use Case-Specific Constructions](https://google.github.io/styleguide/go/index.html#gotip)

[清晰性]: ../guide/01-introduction.md#clarity
[最少机制]: ../guide/01-introduction.md#least-mechanism

## 选项结构

选项结构是一种结构体类型，收集函数或方法的部分或全部参数，然后作为最后一个参数传递给函数或方法。（该结构体应仅在用于导出函数时才导出。）

使用选项结构有许多好处：

- 结构体字面量包含字段和每个参数的值，这使得它们自文档化且更难交换。
- 无关或"默认"字段可以省略。
- 调用者可以共享选项结构并编写辅助函数来操作它。
- 结构体提供比函数参数更清晰的逐字段文档。
- 选项结构可以随时间增长而不会影响调用点。

以下是可能改进的函数示例：

```go
// Bad:
func EnableReplication(ctx context.Context, config *replicator.Config, primaryRegions, readonlyRegions []string, replicateExisting, overwritePolicies bool, replicationInterval time.Duration, copyWorkers int, healthWatcher health.Watcher) {
    // ...
}
```

上面的函数可以用选项结构重写如下：

```go
// Good:
type ReplicationOptions struct {
    Config              *replicator.Config
    PrimaryRegions      []string
    ReadonlyRegions     []string
    ReplicateExisting   bool
    OverwritePolicies   bool
    ReplicationInterval time.Duration
    CopyWorkers         int
    HealthWatcher       health.Watcher
}

func EnableReplication(ctx context.Context, opts ReplicationOptions) {
    // ...
}
```

然后可以在不同的包中调用该函数：

```go
// Good:
func foo(ctx context.Context) {
    // 复杂调用：
    storage.EnableReplication(ctx, storage.ReplicationOptions{
        Config:              config,
        PrimaryRegions:      []string{"us-east1", "us-central2", "us-west3"},
        ReadonlyRegions:     []string{"us-east5", "us-central6"},
        OverwritePolicies:   true,
        ReplicationInterval: 1 * time.Hour,
        CopyWorkers:         100,
        HealthWatcher:       watcher,
    })

    // 简单调用：
    storage.EnableReplication(ctx, storage.ReplicationOptions{
        Config:         config,
        PrimaryRegions: []string{"us-east1", "us-central2", "us-west3"},
    })
}
```

**注意：** [Context 从不包含在选项结构中](../decisions/07-common-libraries.md#context)。

当以下某些情况适用时，通常首选此选项：

- 所有调用者需要指定一个或多个选项。
- 大量调用者需要提供许多选项。
- 选项在用户将调用的多个函数之间共享。

## 可变选项

使用可变选项，创建导出函数，这些函数返回可以传递给函数的[可变（`...`）参数]的闭包。函数接受选项的值（如果有）作为其参数，返回的闭包接受可变引用（通常是结构体类型的指针），将根据输入进行更新。

[可变（`...`）参数]: https://golang.org/ref/spec#Passing_arguments_to_..._parameters

使用可变选项可以提供许多好处：

- 当不需要配置时，选项在调用点不占用空间。
- 选项仍然是值，因此调用者可以共享它们、编写辅助函数并累积它们。
- 选项可以接受多个参数（例如 `cartesian.Translate(dx, dy int) TransformOption`）。
- 选项函数可以返回命名类型以在 godoc 中将选项分组。
- 包可以允许（或阻止）第三方包定义（或不定义）自己的选项。

**注意：** 使用可变选项需要大量额外代码（参见以下示例），因此应仅在优势超过开销时使用。

以下是可能改进的函数示例：

```go
// Bad:
func EnableReplication(ctx context.Context, config *placer.Config, primaryCells, readonlyCells []string, replicateExisting, overwritePolicies bool, replicationInterval time.Duration, copyWorkers int, healthWatcher health.Watcher) {
  ...
}
```

上面的示例可以用可变选项重写如下：

```go
// Good:
type replicationOptions struct {
    readonlyCells       []string
    replicateExisting   bool
    overwritePolicies   bool
    replicationInterval time.Duration
    copyWorkers         int
    healthWatcher       health.Watcher
}

// ReplicationOption 配置 EnableReplication。
type ReplicationOption func(*replicationOptions)

// ReadonlyCells 添加应额外包含数据只读副本的额外单元格。
//
// 多次传递此选项将添加额外的只读单元格。
//
// 默认值：无
func ReadonlyCells(cells ...string) ReplicationOption {
    return func(opts *replicationOptions) {
        opts.readonlyCells = append(opts.readonlyCells, cells...)
    }
}

// ReplicateExisting 控制已存在于主单元格中的文件是否将被复制。否则，只有新添加的文件将是复制的候选。
//
// 再次传递此选项将覆盖较早的值。
//
// 默认值：false
func ReplicateExisting(enabled bool) ReplicationOption {
    return func(opts *replicationOptions) {
        opts.replicateExisting = enabled
    }
}

// ... 其他选项 ...

// DefaultReplicationOptions 控制在应用传递给 EnableReplication 的选项之前的默认值。
var DefaultReplicationOptions = []ReplicationOption{
    OverwritePolicies(true),
    ReplicationInterval(12 * time.Hour),
    CopyWorkers(10),
}

func EnableReplication(ctx context.Context, config *placer.Config, primaryCells []string, opts ...ReplicationOption) {
    var options replicationOptions
    for _, opt := range DefaultReplicationOptions {
        opt(&options)
    }
    for _, opt := range opts {
        opt(&options)
    }
}
```

然后可以在不同的包中调用该函数：

```go
// Good:
func foo(ctx context.Context) {
    // 复杂调用：
    storage.EnableReplication(ctx, config, []string{"po", "is", "ea"},
        storage.ReadonlyCells("ix", "gg"),
        storage.OverwritePolicies(true),
        storage.ReplicationInterval(1*time.Hour),
        storage.CopyWorkers(100),
        storage.HealthWatcher(watcher),
    )

    // 简单调用：
    storage.EnableReplication(ctx, config, []string{"po", "is", "ea"})
}
```

当以下许多情况适用时，首选此选项：

- 大多数调用者不需要指定任何选项。
- 大多数选项很少使用。
- 有大量选项。
- 选项需要参数。
- 选项可能失败或设置错误（在这种情况下，选项函数返回 `error`）。
- 选项需要大量难以放入结构体的文档。
- 用户或其他包可以提供自定义选项。

此样式的选项应接受参数而不是使用存在来表示其值；后者会使参数的动态组合变得更加困难。例如，二进制设置应接受布尔值（例如 `rpc.FailFast(enable bool)` 优于 `rpc.EnableFailFast()`）。枚举选项应接受枚举常量（例如 `log.Format(log.Capacitor)` 优于 `log.CapacitorFormat()`）。替代方案使必须编程选择传递哪些选项的用户更加困难；这些用户被迫更改参数的实际组成，而不仅仅是更改选项的参数。不要假设所有用户都会静态知道完整的选项集。

一般来说，选项应按顺序处理。如果有冲突或非累积选项被多次传递，最后一个参数应获胜。

选项函数的参数在此模式中通常是未导出的，以限制选项仅在包本身内定义。这是一个好的默认值，尽管有时允许其他包定义选项可能是合适的。

参见 [Rob Pike 的原始博客文章]和 [Dave Cheney 的演讲]，更深入地了解如何使用这些选项。

[Rob Pike 的原始博客文章]: http://commandcenter.blogspot.com/2014/01/self-referential-functions-and-design.html
[Dave Cheney 的演讲]: https://dave.cheney.net/2014/10/17/functional-options-for-friendly-apis
