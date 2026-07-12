---
title: "Go 最佳实践 - 导入"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Imports]
---

# Go 最佳实践 - 导入

## 协议缓冲区消息和存根

Proto 库导入与标准 Go 导入不同，因为它们的跨语言性质。重命名 proto 导入的约定基于生成包的规则：

- `pb` 后缀通常用于 `go_proto_library` 规则
- `grpc` 后缀通常用于 `go_grpc_library` 规则

通常使用描述包的单个词：

```go
// Good:
import (
    foopb "path/to/package/foo_service_go_proto"
    foogrpc "path/to/package/foo_service_go_grpc"
)
```

遵循[包名](../decisions/02-naming.md#包名)的风格指导。优先使用完整单词。短名称很好，但避免歧义。有疑问时，使用带 pb 后缀的 proto 包名直到 _go：

```go
// Good:
import (
    pushqueueservicepb "path/to/package/push_queue_service_go_proto"
)
```

**注意：** 以前的指导鼓励非常短的名称，如 "xpb" 甚至只是 "pb"。新代码应优先使用更具描述性的名称。使用短名称的现有代码不应用作示例，但不需要更改。

## 导入顺序

参见 [Go 风格决策：导入分组](../decisions/04-imports.md#导入分组)。
