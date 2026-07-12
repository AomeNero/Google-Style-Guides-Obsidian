---
title: "Go 风格指南 - 编程实践"
category: "Go"
tags: [Google, Style Guide, Go, Programming]
---

# Go 风格指南 - 编程实践

## 本地一致性

当风格指南对特定风格点没有意见时，作者可以自由选择他们喜欢的风格，除非附近的代码（通常在同一文件或包内，但有时在团队或项目目录内）在此问题上采取了一致的立场。

### 有效的本地风格考虑

- 使用 `%s` 或 `%v` 进行错误的格式化打印
- 使用缓冲 channel 代替互斥锁

### 无效的本地风格考虑

- 代码的行长度限制
- 使用基于断言的测试库

### 处理不一致

如果本地风格与风格指南不一致，但可读性影响仅限于一个文件，通常会在代码审查中被提出，其中一致的修复将超出该 CL 的范围。此时，提交 bug 来跟踪修复是合适的。

如果更改会使现有风格偏差恶化、在更多 API 表面中暴露它、扩展偏差存在的文件数量，或引入实际的 bug，那么本地一致性不再是违反风格指南新代码的有效理由。

## 代码组织

### 文件组织

- 每个文件应该专注于一个概念或功能
- 文件应该有清晰的开头和结尾
- 相关的类型和函数应该放在同一个文件中

### 包组织

- 包应该有清晰的职责
- 避免循环依赖
- 使用有意义的包名

## 错误处理

### 基本原则

- 总是检查错误
- 不要忽略错误返回值
- 提供有意义的错误消息

```go
// Good:
result, err := doSomething()
if err != nil {
    return fmt.Errorf("failed to do something: %w", err)
}
```

### 错误包装

使用 `%w` 包装错误以保留错误链：

```go
// Good:
if err := os.Open("file.txt"); err != nil {
    return fmt.Errorf("failed to open file: %w", err)
}
```

## 并发

### Goroutine 生命周期

当启动 goroutine 时，明确它们何时或是否退出。

```go
// Good:
func (w *Worker) Run(ctx context.Context) error {
    var wg sync.WaitGroup
    // ...
    for item := range w.q {
        // 处理在 context 取消时最多返回
        wg.Add(1)
        go func() {
            defer wg.Done()
            process(ctx, item)
        }()
    }
    // ...
    wg.Wait() // 防止启动的 goroutine 比此函数存活更久
}
```

### Channel 使用

- 指定 channel 方向以防止编程错误
- 使用 buffered channel 进行生产者-消费者模式
- 避免 goroutine 泄漏

```go
// Good:
func sum(values <-chan int) int {
    // ...
}
```

## 接口

### 设计原则

- 保持接口小
- 只在有[真正需求](#simplicity)时创建接口
- 消费者应该定义接口

```go
// Good:
// 消费者定义接口
type Reader interface {
    Read(p []byte) (n int, err error)
}
```

### 何时使用接口

- 有多个实现时
- 需要解耦包时
- 需要隐藏复杂性时

## 测试

### 测试原则

- 测试应该清晰、简洁、可维护
- 使用表驱动测试
- 提供有用的失败消息

```go
// Good:
func TestCompare(t *testing.T) {
    tests := []struct {
        a, b string
        want int
    }{
        {"", "", 0},
        {"a", "", 1},
        // ...
    }

    for _, test := range tests {
        got := Compare(test.a, test.b)
        if got != test.want {
            t.Errorf("Compare(%q, %q) = %v, want %v", test.a, test.b, got, test.want)
        }
    }
}
```

### 测试辅助函数

- 使用 `t.Helper()` 标记测试辅助函数
- 提供清晰的错误消息
- 避免在测试辅助函数中使用断言库

```go
// Good:
func readFile(t *testing.T, filename string) string {
    t.Helper()
    contents, err := os.ReadFile(filename)
    if err != nil {
        t.Fatal(err)
    }
    return string(contents)
}
```

## 性能

### 优化原则

- 首先使代码正确，然后使其快速
- 使用基准测试验证性能改进
- 避免过早优化

### 常见优化

- 预分配切片和映射
- 避免不必要的内存分配
- 使用适当的数据结构

```go
// Good:
// 预分配切片
result := make([]int, 0, expectedSize)
```

## 文档

### 文档原则

- 所有导出的名称都应该有文档注释
- 注释应该解释为什么，而不仅仅是什么
- 使用完整的句子

```go
// Good:
// Request 表示运行命令的请求。
type Request struct {
    // ...
}

// Encode 将 req 的 JSON 编码写入 w。
func Encode(w io.Writer, req *Request) {
    // ...
}
```

### 示例

提供可运行的示例来演示 API 的使用：

```go
// Good:
func ExampleConfig_WriteTo() {
    cfg := &Config{
        Name: "example",
    }
    if err := cfg.WriteTo(os.Stdout); err != nil {
        log.Exitf("Failed to write config: %s", err)
    }
    // Output:
    // {
    //   "name": "example"
    // }
}
```
