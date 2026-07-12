---
title: "Google R 风格指南"
category: "R"
tags: [Google, Style Guide, R]
source: "https://google.github.io/styleguide/Rguide.html"
created: 2026-07-13
---

# Google R 风格指南

R 是一种高级编程语言，主要用于统计计算和图形绘制。R 编程风格指南的目标是使我们的 R 代码更易于阅读、分享和验证。

Google R 风格指南是 Hadley Wickham 的 [Tidyverse Style Guide](https://style.tidyverse.org/) 的一个分支，遵循 [CC BY-SA 2.0 许可协议](https://creativecommons.org/licenses/by-sa/2.0/)。Google 的修改内容是与内部 R 用户社区协作开发的。本文档的其余部分将说明 Google 与 Tidyverse 指南的主要差异，以及这些差异存在的原因。

## 语法

### 命名约定

Google 倾向于使用 `BigCamelCase` 来标识函数，以便将函数与其他对象明确区分开来。

```r
# 正确示例
DoNothing <- function() {
  return(invisible(NULL))
}
```

私有函数的名称应以点号开头。这有助于传达函数的来源及其预期用途。

```r
# 正确示例
.DoNothingPrivately <- function() {
  return(invisible(NULL))
}
```

我们之前推荐使用 `dot.case` 来命名对象。现在正在逐步放弃这种做法，因为它会与 S3 方法产生混淆。

### 不要使用 attach()

使用 `attach()` 可能导致大量错误。

## Pipe

### 右赋值

我们不支持使用右赋值。

```r
# 错误示例
iris %>%
  dplyr::summarize(max_petal = max(Petal.Width)) -> results
```

这种约定与其他语言的实践差异很大，且使代码中对象的定义位置更难查找。例如，搜索 `foo <-` 比同时搜索 `foo <-` 和 `-> foo`（可能分布在多行）更加方便。

### 使用显式返回

不要依赖 R 的隐式返回特性。最好明确使用 `return()` 来返回对象。

```r
# 正确示例
AddValues <- function(x, y) {
  return(x + y)
}

# 错误示例
AddValues <- function(x, y) {
  x + y
}
```

### 限定 namespace

用户应为所有外部函数显式限定 namespace。

```r
# 正确示例
purrr::map()
```

我们不鼓励使用 `@import` Roxygen 标签将所有函数导入 NAMESPACE。Google 拥有非常庞大的 R 代码库，导入所有函数会带来过高的名称冲突风险。

虽然使用 `::` 会带来少量性能损失，但它使代码中的依赖关系更易于理解。此规则有一些例外情况：

- 中缀函数（`%name%`）始终需要导入。
- 某些 `rlang` 代词，特别是 `.data`，需要导入。
- 来自默认 R 包的函数，包括 `datasets`、`utils`、`grDevices`、`graphics`、`stats` 和 `methods`。如有需要，可以 `@import` 整个包。

导入函数时，请将 `@importFrom` 标签放置在使用外部依赖的函数上方的 Roxygen 头部注释中。

## 文档

### 包级别文档

所有包都应包含一个包文档文件，存放在 `packagename-package.R` 文件中。
