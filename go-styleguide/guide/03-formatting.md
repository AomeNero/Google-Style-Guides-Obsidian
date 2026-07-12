---
title: "Go 风格指南 - 格式化"
category: "Go"
tags: [Google, Style Guide, Go, Formatting]
---

# Go 风格指南 - 格式化

## 格式化要求

所有 Go 源文件必须符合 `gofmt` 工具输出的格式。此格式在 Google 代码库中通过预提交检查强制执行。

### gofmt

`gofmt` 是 Go 语言官方提供的格式化工具，它会自动格式化 Go 代码以符合社区标准。使用 `gofmt` 可以：

- 确保代码风格一致性
- 减少代码审查中的风格争论
- 使代码更易于阅读和理解

### 生成的代码

[生成的代码] 通常也应该被格式化（例如，通过使用 [`format.Source`]），因为它也在代码搜索中可浏览。

```go
// 使用 format.Source 格式化生成的代码
formatted, err := format.Source(rawCode)
if err != nil {
    // 处理错误
}
```

[生成的代码]: https://docs.bazel.build/versions/main/be/general.html#genrule
[`format.Source`]: https://pkg.go.dev/go/format#Source

## MixedCaps

Go 源代码在编写多词名称时使用 `MixedCaps` 或 `mixedCaps`（驼峰命名法）而不是下划线（蛇形命名法）。

### 规则

- 导出名称以大写字母开头：`MaxLength`
- 未导出名称以小写字母开头：`maxLength`
- 不使用下划线分隔单词

### 示例

```go
// Good:
const MaxPacketSize = 512
const maxLength = 1024

// Bad:
const MAX_PACKET_SIZE = 512
const max_length = 1024
```

### 特殊情况

即使这会破坏其他语言的约定也适用。例如：

- 常量：`MaxLength`（不是 `MAX_LENGTH`）
- 本地变量在选择首字母大写时被视为未导出

## 行长度

Go 源代码没有固定的行长度限制。

### 原则

- 如果一行感觉太长，优先重构而不是拆分它
- 如果它已经尽可能短了，应该允许该行保持长

### 不要拆分的情况

1. **在缩进更改之前**

   ```go
   // Bad:
   // 函数声明后的缩进变化会使拆分的行看起来像函数体的一部分
   func (r *SomeType) SomeLongFunctionName(foo1, foo2, foo3 string,
       foo4, foo5, foo6 int) {
       foo7 := bar(foo1)
       // ...
   }
   ```

2. **为了使长字符串适合多行**

   ```go
   // Bad:
   // 不要为了行长度而拆分 URL 或其他长字符串
   url := "https://example.com/very/long/path/" +
       "that/continues/here"
   ```

### 可以拆分的情况

当拆分有助于理解代码时，可以拆分长行：

```go
// Good:
// 按语义分组拆分参数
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

## 缩进

使用标准的 Go 缩进（通常是 tab 字符）。`gofmt` 会自动处理缩进。

### 缩进混淆

避免引入换行符，如果它会使行的其余部分与缩进的代码块对齐。如果这不可避免，留一个空格将块中的代码与换行的行分开。

```go
// Bad:
if longCondition1 && longCondition2 &&
    // 条件 3 和 4 与 if 内的代码具有相同的缩进
    longCondition3 && longCondition4 {
    log.Info("all conditions met")
}
```

## 空白

### 函数之间

在函数定义之间使用一个空行。

### 逻辑块之间

在逻辑块之间使用空行分隔：

```go
// Good:
func process() {
    // 初始化
    data := loadData()

    // 处理
    result := transform(data)

    // 输出
    save(result)
}
```

### 注释

在注释和代码之间使用空行：

```go
// Good:
// 这是一个重要的函数
// 它处理所有业务逻辑

func importantFunction() {
    // ...
}
```
