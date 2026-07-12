---
title: "Go 风格决策 - 导入"
category: "Go"
tags: [Google, Style Guide, Go, Decisions, Imports]
---

# Go 风格决策 - 导入

## 导入重命名

包导入通常不应重命名，但在必须重命名或重命名可提高可读性的情况下除外。

导入包的本地名称必须遵循[关于包命名](02-naming.md#包名)的指导，包括禁止使用下划线和大写字母。通过始终为同一导入的包使用相同的本地名称来尝试保持[一致](../guide/01-introduction.md#consistency)。

导入的包*必须*被重命名以避免与其他导入的名称冲突。（这的一个推论是[好的包名](02-naming.md#包名)不应需要重命名。）在名称冲突的情况下，优先重命名最本地或项目特定的导入。

生成的协议缓冲区包*必须*被重命名以从其名称中删除下划线，并且其本地名称必须有 `pb` 后缀。有关更多信息，请参阅[proto 和 stub 最佳实践](../best-practices#import-protos)。

```go
// Good:
import (
    foosvcpb "path/to/package/foo_service_go_proto"
)
```

最后，导入的非自动生成包*可以*被重命名，如果它有无信息量的名称（例如 `util` 或 `v1`）。应谨慎执行此操作：如果使用包周围的代码传达了足够的上下文，则不要重命名包。如果可能，优先使用更合适的名称重构包本身。

```go
// Good:
import (
    core "github.com/kubernetes/api/core/v1"
    meta "github.com/kubernetes/apimachinery/pkg/apis/meta/v1beta1"
)
```

如果你需要导入一个名称与你想要使用的常见本地变量名冲突的包（例如 `url`、`ssh`），并且你希望重命名该包，首选方法是使用 `pkg` 后缀（例如 `urlpkg`）。注意可以用本地变量遮蔽包；仅当此类变量在作用域内时仍需要使用该包时，才需要此重命名。

## 导入分组

导入应按以下顺序组织到以下组中：

1. 标准库包
2. 其他（项目和供应商）包
3. 协议缓冲区导入（例如，`fpb "path/to/foo_go_proto"`）
4. 为[副作用](https://go.dev/doc/effective_go#blank_import)的导入（例如，`_ "path/to/package"`）

```go
// Good:
package main

import (
    "fmt"
    "hash/adler32"
    "os"

    "github.com/dsnet/compress/flate"
    "golang.org/x/text/encoding"
    "google.golang.org/protobuf/proto"

    foopb "myproj/foo/proto/proto"

    _ "myproj/rpc/protocols/dial"
    _ "myproj/security/auth/authhooks"
)
```

## 导入 "blank" (`import _`)

仅为副作用导入的包（使用语法 `import _ "package"`）只能在 main 包中导入，或在需要它们的测试中导入。

此类包的一些示例包括：

- [time/tzdata](https://pkg.go.dev/time/tzdata)
- 图像处理代码中的 [image/jpeg](https://pkg.go.dev/image/jpeg)

避免在库包中使用空白导入，即使库间接依赖于它们。将副作用导入限制在 main 包中有助于控制依赖，并使编写依赖于不同导入的测试成为可能，而不会发生冲突或浪费构建成本。

以下是此规则的唯一例外：

- 你可以使用空白导入来绕过 [nogo 静态检查器]中不允许导入的检查。
- 你可以在使用 `//go:embed` 编译器指令的源文件中使用 [embed](https://pkg.go.dev/embed) 包的空白导入。

**提示：** 如果你创建了一个在生产中间接依赖于副作用导入的库包，请记录预期用法。

[nogo 静态检查器]: https://github.com/bazelbuild/rules_go/blob/master/go/nogo.rst

## 导入 "dot" (`import .`)

`import .` 形式是一种语言特性，允许将从另一个包导出的标识符带到当前包而无需限定。有关更多信息，请参阅[语言规范](https://go.dev/ref/spec#Import_declarations)。

在 Google 代码库中**不要**使用此特性；它使功能来源更难辨别。

```go
// Bad:
package foo_test

import (
    "bar/testutil" // 也导入 "foo"
    . "foo"
)

var myThing = Bar() // Bar 在包 foo 中定义；不需要限定。
```

```go
// Good:
package foo_test

import (
    "bar/testutil" // 也导入 "foo"
    "foo"
)

var myThing = foo.Bar()
```
