---
title: "命名规范"
category: "Shell"
tags: [Google, Style Guide, Shell, Naming, Functions, Variables, Constants]
---

# 命名规范

## 函数名

<a id="function-names"></a>

小写字母，使用下划线分隔单词。使用 `::` 分隔库名。函数名后必须有括号。关键字 `function` 是可选的，但在项目中必须一致使用。

如果你在编写单个函数，使用小写字母并用下划线分隔单词。如果你在编写包，使用 `::` 分隔包名。但是，用于交互式使用的函数可能选择避免使用冒号，因为它会混淆 Bash 自动补全。

花括号必须与函数名在同一行（与 Google 的其他语言一样），函数名和括号之间没有空格。

```bash
# Single function
my_func() {
  …
}

# Part of a package
mypackage::my_func() {
  …
}
```

当函数名后有 `()` 时，`function` 关键字是多余的，但它有助于快速识别函数。

## 变量名

<a id="variable-names"></a>

与函数名相同。

循环变量的命名应与你正在遍历的变量类似。

```bash
for zone in "${zones[@]}"; do
  something_with "${zone}"
done
```

## 常量、环境变量和只读变量

<a id="constants-and-environment-variables"></a>

常量和任何导出到环境的变量应使用大写字母，用下划线分隔，并在文件顶部声明。

```bash
# Constant
readonly PATH_TO_FILES='/some/path'

# Both constant and exported to the environment
declare -xr ORACLE_SID='PROD'
```

为清晰起见，建议使用 `readonly` 或 `export`，而非等效的 `declare` 命令。你可以一个接一个地使用，例如：

```bash
# Constant
readonly PATH_TO_FILES='/some/path'
export PATH_TO_FILES
```

可以在运行时或条件语句中设置常量，但之后应立即将其设为只读。

```bash
ZIP_VERSION="$(dpkg --status zip | sed -n 's/^Version: //p')"
if [[ -z "${ZIP_VERSION}" ]]; then
  ZIP_VERSION="$(pacman -Q --info zip | sed -n 's/^Version *: //p')"
fi
if [[ -z "${ZIP_VERSION}" ]]; then
  handle_error_and_quit
fi
readonly ZIP_VERSION
```

## 源文件名

<a id="source-filenames"></a>

小写字母，如果需要可以用下划线分隔单词。

这是为了与 Google 的其他代码风格保持一致：`maketemplate` 或 `make_template`，但不要使用 `make-template`。

## 使用局部变量

<a id="use-local-variables"></a>

使用 `local` 声明函数专用变量。

通过在声明时使用 `local` 确保局部变量仅在函数及其子函数中可见。这避免了污染全局命名空间，以及无意中设置可能在函数外部有意义的变量。

当赋值由命令替换提供时，声明和赋值必须是分开的语句；因为 `local` 内置命令不会传播命令替换的退出码。

```bash
my_func2() {
  local name="$1"

  # Separate lines for declaration and assignment:
  local my_var
  my_var="$(my_func)"
  (( $? == 0 )) || return

  …
}
```

```bash
my_func2() {
  # DO NOT do this:
  # $? will always be zero, as it contains the exit code of 'local', not my_func
  local my_var="$(my_func)"
  (( $? == 0 )) || return

  …
}
```

## 函数位置

<a id="function-location"></a>

将所有函数放在文件中常量的下方。不要在函数之间隐藏可执行代码。这样做会使代码难以跟踪，并在调试时产生意外的惊喜。

如果你有函数，将它们全部放在文件顶部附近。只有 `include`、`set` 语句和设置常量可以在声明函数之前完成。

## main

<a id="main"></a>

对于足够长（至少包含一个其他函数）的脚本，需要一个名为 `main` 的函数。

为了方便找到程序的起始位置，将主程序放在名为 `main` 的函数中，作为最底部的函数。这与代码库的其余部分保持一致，同时允许你将更多变量定义为 `local`（如果主代码不是函数则无法做到）。文件中最后一个非注释行应该是对 `main` 的调用：

```bash
main "$@"
```

显然，对于只是线性流程的短脚本，`main` 是不必要的，因此不要求使用。
