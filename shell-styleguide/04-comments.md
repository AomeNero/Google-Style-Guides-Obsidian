---
title: "注释"
category: "Shell"
tags: [Google, Style Guide, Shell, Comments, Header, TODO]
---

# 注释

## 文件头

<a id="file-header"></a>

每个文件都应以描述其内容的注释开头。

每个文件必须有一个顶层注释，包含其内容的简要概述。版权通知和作者信息是可选的。

示例：

```bash
#!/bin/bash
#
# Perform hot backups of Oracle databases.
```

## 函数注释

<a id="function-comments"></a>

任何非显而易见且非简短的函数都必须有函数头注释。库中的任何函数，无论长度或复杂度如何，都必须有函数头注释。

其他人应该能够仅通过阅读注释（以及自助文档，如果提供了的话）来了解如何使用你的程序或库中的函数，而无需阅读代码。

所有函数头注释应使用以下格式描述预期的 API 行为：

*   函数描述。
*   Globals：使用和修改的全局变量列表。
*   Arguments：接受的参数。
*   Outputs：输出到 STDOUT 或 STDERR 的内容。
*   Returns：除最后一个命令的默认退出状态之外的返回值。

示例：

```bash
#######################################
# Cleanup files from the backup directory.
# Globals:
#   BACKUP_DIR
#   ORACLE_SID
# Arguments:
#   None
#######################################
function cleanup() {
  …
}

#######################################
# Get configuration directory.
# Globals:
#   SOMEDIR
# Arguments:
#   None
# Outputs:
#   Writes location to stdout
#######################################
function get_dir() {
  echo "${SOMEDIR}"
}

#######################################
# Delete a file in a sophisticated manner.
# Arguments:
#   File to delete, a path.
# Returns:
#   0 if thing was deleted, non-zero on error.
#######################################
function del_thing() {
  rm "$1"
}
```

## 实现注释

<a id="implementation-comments"></a>

对代码中棘手的、非显而易见的、有趣的或重要的部分进行注释。

这遵循 Google 通用的编码注释实践。不要注释所有内容。如果有复杂算法或你在做非常规操作，添加简短的注释即可。

## TODO 注释

<a id="todo-comments"></a>

对临时代码、短期解决方案或"足够好但不完美"的代码使用 TODO 注释。

这与 [C++ 风格指南](https://google.github.io/styleguide/cppguide.html#TODO_Comments) 中的约定一致。

`TODO` 应包含全大写的字符串 `TODO`，后跟对 `TODO` 所引用问题最有上下文的人的姓名、电子邮件地址或其他标识符。主要目的是有一个一致的 `TODO` 格式，可以通过搜索来获取更多细节。`TODO` 并不意味着被引用的人承诺会修复该问题。因此，当你创建 `TODO` 时，几乎总是给出你自己的名字。

示例：

```bash
# TODO(mrmonkey): Handle the unlikely edge cases (bug ####)
```
