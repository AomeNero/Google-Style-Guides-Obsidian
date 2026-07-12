---
title: "Go 最佳实践 - 字符串拼接"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, String Concatenation]
---

# Go 最佳实践 - 字符串拼接

在 Go 中有几种拼接字符串的方式。一些示例包括：

- "+" 运算符
- `fmt.Sprintf`
- `strings.Builder`
- `text/template`
- `safehtml/template`

虽然没有一刀切的规则来选择哪一种，但以下指导概述了何时首选每种方法。

## 简单情况优先使用 "+"

拼接少量字符串时优先使用 "+"。此方法在语法上最简单，不需要导入。

```go
// Good:
key := "projectid: " + p
```

## 格式化时优先使用 `fmt.Sprintf`

当使用格式构建复杂字符串时优先使用 `fmt.Sprintf`。使用许多 "+" 运算符可能模糊最终结果。

```go
// Good:
str := fmt.Sprintf("%s [%s:%d]-> %s", src, qos, mtu, dst)
```

```go
// Bad:
bad := src.String() + " [" + qos.String() + ":" + strconv.Itoa(mtu) + "]-> " + dst.String()
```

**最佳实践：** 当字符串构建操作的输出是 `io.Writer` 时，不要使用 `fmt.Sprintf` 构建临时字符串只是为了将其发送到 Writer。相反，使用 `fmt.Fprintf` 直接发出到 Writer。

当格式化更复杂时，适当优先使用 [`text/template`] 或 [`safehtml/template`]。

[`text/template`]: https://pkg.go.dev/text/template
[`safehtml/template`]: https://pkg.go.dev/github.com/google/safehtml/template

## 逐步构建字符串时优先使用 `strings.Builder`

逐步构建字符串时优先使用 `strings.Builder`。`strings.Builder` 采取摊销线性时间，而 "+" 和 `fmt.Sprintf` 在顺序调用形成更大字符串时采取二次时间。

```go
// Good:
b := new(strings.Builder)
for i, d := range digitsOfPi {
    fmt.Fprintf(b, "the %d digit of pi is: %d\n", i, d)
}
str := b.String()
```

**注意：** 有关更多讨论，请参阅 [GoTip #29: Building Strings Efficiently](https://google.github.io/styleguide/go/index.html#gotip)。

## 常量字符串

构建常量多行字符串字面量时优先使用反引号（`）。

```go
// Good:
usage := `Usage:

custom_tool [args]`
```

```go
// Bad:
usage := "" +
  "Usage:\n" +
  "\n" +
  "custom_tool [args]"
```
