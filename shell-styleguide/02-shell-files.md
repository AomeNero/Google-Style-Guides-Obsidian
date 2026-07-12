---
title: "Shell 文件与解释器调用"
category: "Shell"
tags: [Google, Style Guide, Shell, File Extensions, SUID, SGID]
---

# Shell 文件与解释器调用

## 文件扩展名

<a id="file-extensions"></a>

可执行文件应使用 `.sh` 扩展名或不使用扩展名。

-   如果可执行文件将有一个构建规则来重命名源文件，则优先使用 `.sh` 扩展名。
    这使你可以使用推荐的命名约定，源文件如 `foo.sh`，构建规则名为 `foo`。
-   如果可执行文件将直接添加到用户的 `PATH` 中，则优先不使用扩展名。执行程序时无需知道其编写语言，且 Shell 不要求扩展名，因此我们倾向于不对用户直接调用的可执行文件使用扩展名。同时，考虑是否更适合部署构建规则的输出，而非直接部署源文件。
-   如果以上两种情况都不适用，则两种选择均可接受。

库文件必须使用 `.sh` 扩展名，且不应具有可执行权限。

## SUID/SGID

<a id="suid-sgid"></a>

Shell 脚本*禁止*使用 SUID 和 SGID。

Shell 存在太多安全问题，几乎不可能足够安全地允许 SUID/SGID。虽然 Bash 确实使运行 SUID 变得困难，但在某些平台上仍然可行，这就是我们明确禁止它的原因。

如果需要提升权限，请使用 `sudo`。
