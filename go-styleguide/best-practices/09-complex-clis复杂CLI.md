---
title: "Go 最佳实践 - 复杂 CLI"
category: "Go"
tags: [Google, Style Guide, Go, Best Practices, Complex CLIs]
---

# Go 最佳实践 - 复杂 CLI

一些程序希望向用户提供丰富的命令行界面，包括子命令。例如，`kubectl create`、`kubectl run` 和许多其他子命令都由程序 `kubectl` 提供。至少有以下常用库可以实现这一点。

如果你没有偏好或其他考虑相同，推荐 [subcommands]，因为它是最简单且易于正确使用。但是，如果你需要它不提供的不同功能，请选择其他选项之一。

- **[cobra]**

  - 标志约定：getopt
  - 在 Google 代码库外常见。
  - 许多额外功能。
  - 使用中的陷阱（见下文）。

- **[subcommands]**

  - 标志约定：Go
  - 简单且易于正确使用。
  - 如果不需要额外功能则推荐。

**警告**：cobra 命令函数应使用 `cmd.Context()` 获取 context，而不是使用 `context.Background` 创建自己的根 context。使用 subcommands 包的代码已经作为函数参数接收正确的 context。

你不必将每个子命令放在单独的包中，通常也不需要这样做。像任何 Go 代码库一样应用关于包边界的相同考虑。如果你的代码既可以作为库也可以作为二进制文件使用，通常将 CLI 代码和库分开是有益的，使 CLI 只是它的另一个客户端。（这不仅限于具有子命令的 CLI，但在此提及是因为这是经常出现的地方。）

[subcommands]: https://pkg.go.dev/github.com/google/subcommands
[cobra]: https://pkg.go.dev/github.com/spf13/cobra
