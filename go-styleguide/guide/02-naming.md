---
title: "Go 风格指南 - 命名规范"
category: "Go"
tags: [Google, Style Guide, Go, Naming]
---

# Go 风格指南 - 命名规范

## 核心指南

这些指南收集了所有 Go 代码都应遵循的 Go 风格最重要的方面。我们期望这些原则在获得可读性之前被学习和遵循。这些不期望经常更改，新添加必须达到很高的标准。

下面的指南扩展了 [Effective Go] 中的建议，该建议为整个社区的 Go 代码提供了共同的基线。

[Effective Go]: https://go.dev/doc/effective_go

## 格式化

所有 Go 源文件必须符合 `gofmt` 工具输出的格式。此格式在 Google 代码库中通过预提交检查强制执行。[生成的代码] 通常也应该被格式化（例如，通过使用 [`format.Source`]），因为它也在代码搜索中可浏览。

[生成的代码]: https://docs.bazel.build/versions/main/be/general.html#genrule
[`format.Source`]: https://pkg.go.dev/go/format#Source

## MixedCaps

Go 源代码在编写多词名称时使用 `MixedCaps` 或 `mixedCaps`（驼峰命名法）而不是下划线（蛇形命名法）。

即使这会破坏其他语言的约定也适用。例如，如果导出，常量是 `MaxLength`（不是 `MAX_LENGTH`），如果未导出，则是 `maxLength`（不是 `max_length`）。

本地变量在选择首字母大写时被视为[未导出]。

[未导出]: https://go.dev/ref/spec#Exported_identifiers

## 行长度

Go 源代码没有固定的行长度。如果一行感觉太长，优先重构而不是拆分它。如果它已经尽可能短了，应该允许该行保持长。

不要拆分：

- 在[缩进更改]之前（例如，函数声明、条件语句）
- 为了使长字符串（例如 URL）适合多个较短的行

[缩进更改]: ../decisions#indentation-confusion

## 命名

命名更多是艺术而非科学。在 Go 中，名称往往比许多其他语言更短，但相同的[通用指南]适用。名称应该：

- 使用时不会感觉[重复](../decisions#repetition)
- 考虑上下文
- 不重复已经清晰的概念

你可以在[风格决策](../decisions#naming)中找到更具体的命名指导。

[通用指南]: https://testing.googleblog.com/2017/10/code-health-identifiernamingpostforworl.html

## 本地一致性

当风格指南对特定风格点没有意见时，作者可以自由选择他们喜欢的风格，除非附近的代码（通常在同一文件或包内，但有时在团队或项目目录内）在此问题上采取了一致的立场。

**有效的**本地风格考虑示例：

- 使用 `%s` 或 `%v` 进行错误的格式化打印
- 使用缓冲 channel 代替互斥锁

**无效的**本地风格考虑示例：

- 代码的行长度限制
- 使用基于断言的测试库

如果本地风格与风格指南不一致，但可读性影响仅限于一个文件，通常会在代码审查中被提出，其中一致的修复将超出该 CL 的范围。此时，提交 bug 来跟踪修复是合适的。

如果更改会使现有风格偏差恶化、在更多 API 表面中暴露它、扩展偏差存在的文件数量，或引入实际的 bug，那么本地一致性不再是违反风格指南新代码的有效理由。在这些情况下，作者在同一 CL 中清理现有代码库、在当前 CL 之前执行重构，或找到至少不会使本地问题恶化的替代方案是合适的。
