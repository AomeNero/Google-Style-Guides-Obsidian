---
title: "Go 风格指南概述"
category: "Go"
tags: [Google, Style Guide, Go]
---

# Go 风格指南概述

## 关于

Go 风格指南及其配套文档规范了当前编写可读且符合 Go 语言习惯的代码的最佳方法。遵循风格指南并非绝对要求，这些文档也永远不会详尽无遗。我们的目标是最大限度地减少编写可读 Go 代码时的猜测工作，使语言新手能够避免常见错误。风格指南还用于统一 Google 内部审查 Go 代码时提供的风格指导。

| 文档 | 链接 | 主要受众 | 规范性 | 权威性 |
|------|------|----------|--------|--------|
| **风格指南** | [guide](guide) | 所有人 | 是 | 是 |
| **风格决策** | [decisions](decisions) | 可读性导师 | 是 | 否 |
| **最佳实践** | [best-practices](best-practices) | 有兴趣的人 | 否 | 否 |

### 文档说明

1. **[风格指南](guide)** 概述了 Google 内部 Go 风格的基础。该文档具有决定性，是风格决策和最佳实践中建议的基础。

2. **[风格决策](decisions)** 是一份更详细的文档，总结了特定风格点的决策，并在适当之处讨论了决策背后的原因。

   这些决策可能会根据新数据、新语言特性、新库或新兴模式而偶尔发生变化，但不期望 Google 内部的个别 Go 程序员能跟上该文档的最新状态。

3. **[最佳实践](best-practices)** 记录了一些随时间演变的模式，这些模式解决了常见问题、可读性好且对代码维护需求具有鲁棒性。

   这些最佳实践并非权威性的，但鼓励 Google 内部的 Go 程序员尽可能使用它们，以保持代码库的统一和一致。

### 文档目标

这些文档旨在：

- 就权衡不同风格的原则达成一致
- 规范已确定的 Go 风格问题
- 为 Go 习惯用法提供权威示例
- 记录各种风格决策的优缺点
- 帮助最大限度地减少 Go 可读性审查中的意外
- 帮助可读性导师使用一致的术语和指导

这些文档**不**旨在：

- 成为可读性审查中可以给出的所有评论的详尽列表
- 列出所有人期望随时记住和遵循的所有规则
- 替代在使用语言特性和风格时的良好判断
- 为消除风格差异而进行大规模更改提供理由

不同的 Go 程序员之间以及不同团队的代码库之间总会存在差异。然而，让我们的代码库尽可能一致符合 Google 和 Alphabet 的最大利益。（有关一致性的更多信息，请参阅[风格指南](guide#consistency)。）为此，请在认为合适时自由进行风格改进，但不需要对你发现的每一个违反风格指南的地方都吹毛求疵。特别是，这些文档可能会随时间变化，这不应成为在现有代码库中引起额外变动的理由；使用最新的最佳实践编写新代码并随时间处理附近的问题就足够了。

重要的是要认识到风格问题本质上是个人化的，总是存在固有的权衡。这些文档中的许多指导都是主观的，但就像 `gofmt` 一样，它们提供的一致性具有重要价值。因此，风格建议不会在没有适当讨论的情况下被更改，鼓励 Google 内部的 Go 程序员即使在可能不同意的地方也遵循风格指南。

## 定义

以下词语在整个风格文档中使用，在此定义：

- **权威性 (Canonical)**：建立规范性和持久性规则

  在这些文档中，"权威性"用于描述被认为是一个标准的东西，所有代码（旧的和新的）都应该遵循，并且预计不会随时间发生重大变化。权威性文档中的原则应该被作者和审查者 alike 理解，因此权威性文档中包含的所有内容都必须达到高标准。因此，权威性文档通常比非权威性文档更短，规定的风格元素更少。

- **规范性 (Normative)**：旨在建立一致性

  在这些文档中，"规范性"用于描述 Go 代码审查者商定的风格元素，以便建议、术语和理由保持一致。这些元素可能会随时间变化，这些文档将反映这些变化，以便审查者能够保持一致和最新。不期望 Go 代码的作者熟悉规范性文档，但这些文档将经常被审查者在可读性审查中用作参考。

- **符合习惯 (Idiomatic)**：常见且熟悉

  在这些文档中，"符合习惯"用于指在 Go 代码中普遍存在的东西，已成为易于识别的熟悉模式。一般来说，如果两者在上下文中服务于相同的目的，应该优先选择符合习惯的模式，因为这将是对读者最熟悉的。

## 附加参考

本指南假设读者熟悉 [Effective Go]，因为它为整个 Go 社区的 Go 代码提供了共同的基线。

以下是一些额外的资源，适合那些希望自学 Go 风格的人，以及希望在审查中提供进一步可链接上下文的审查者。Go 可读性流程的参与者不需要熟悉这些资源，但它们可能会在可读性审查中作为上下文出现。

[Effective Go]: https://go.dev/doc/effective_go

### 外部参考

- [Go 语言规范](https://go.dev/ref/spec)
- [Go FAQ](https://go.dev/doc/faq)
- [Go 内存模型](https://go.dev/ref/mem)
- [Go 数据结构](https://research.swtch.com/godata)
- [Go 接口](https://research.swtch.com/interfaces)
- [Go 格言](https://go-proverbs.github.io/)

### 相关的 Testing-on-the-Toilet 文章

- [TotT: 标识符命名](https://testing.googleblog.com/2017/10/code-health-identifiernamingpostforworl.html)
- [TotT: 测试状态 vs 测试交互](https://testing.googleblog.com/2013/03/testing-on-toilet-testing-state-vs.html)
- [TotT: 有效测试](https://testing.googleblog.com/2014/05/testing-on-toilet-effective-testing.html)
- [TotT: 风险驱动测试](https://testing.googleblog.com/2014/05/testing-on-toilet-risk-driven-testing.html)
- [TotT: 变更检测器测试被认为是有害的](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html)

### 其他外部文章

- [Go and Dogma](https://research.swtch.com/dogma)
- [Less is exponentially more](https://commandcenter.blogspot.com/2012/06/less-is-exponentially-more.html)
- [Esmerelda's Imagination](https://commandcenter.blogspot.com/2011/12/esmereldas-imagination.html)
- [Regular expressions for parsing](https://commandcenter.blogspot.com/2011/08/regular-expressions-in-lexing-and.html)
- [Gofmt's style is no one's favorite, yet Gofmt is everyone's favorite](https://www.youtube.com/watch?v=PAAkCSZUG1c&t=8m43s) (YouTube)
