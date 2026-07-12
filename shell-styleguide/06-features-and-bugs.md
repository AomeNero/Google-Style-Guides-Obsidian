---
title: "特性与陷阱"
category: "Shell"
tags: [Google, Style Guide, Shell, ShellCheck, Arrays, Eval, Arithmetic]
---

# 特性与陷阱

## ShellCheck

<a id="shellcheck"></a>

[ShellCheck 项目](https://www.shellcheck.net/) 可以识别 Shell 脚本中的常见 bug 和警告。建议对所有脚本使用，无论大小。

## 命令替换

<a id="command-substitution"></a>

使用 `$(command)` 而非反引号。

嵌套反引号需要使用 `\ ` 对内部反引号进行转义。`$(command)` 格式在嵌套时不会改变，且更易阅读。

示例：

```bash
# This is preferred:
var="$(command "$(command1)")"
```

```bash
# This is not:
var="`command \`command1\``"
```

## 测试、`[ … ]` 和 `[[ … ]]`

<a id="tests"></a>

`[[ … ]]` 优于 `[ … ]`、`test` 和 `/usr/bin/[`。

`[[ … ]]` 减少了错误，因为在 `[[` 和 `]]` 之间不会进行路径名展开或单词分割。此外，`[[ … ]]` 允许模式匹配和正则表达式匹配，而 `[ … ]` 不支持。

```bash
# This ensures the string on the left is made up of characters in
# the alnum character class followed by the string name.
# Note that the RHS should not be quoted here.
if [[ "filename" =~ ^[[:alnum:]]+name ]]; then
  echo "Match"
fi

# This matches the exact pattern "f*" (Does not match in this case)
if [[ "filename" == "f*" ]]; then
  echo "Match"
fi
```

```bash
# This gives a "too many arguments" error as f* is expanded to the
# contents of the current directory. It might also trigger the
# "unexpected operator" error because `[` does not support `==`, only `=`.
if [ "filename" == f* ]; then
  echo "Match"
fi
```

有关详细信息，请参阅 [Bash FAQ](http://tiswww.case.edu/php/chet/bash/FAQ) 中的 E14。

## 字符串测试

<a id="testing-strings"></a>

尽可能使用引号而非填充字符。

Bash 足够智能，可以处理测试中的空字符串。因此，鉴于代码更易阅读，请使用空/非空字符串测试或空字符串测试，而非填充字符。

```bash
# Do this:
if [[ "${my_var}" == "some_string" ]]; then
  do_something
fi

# -z (string length is zero) and -n (string length is not zero) are
# preferred over testing for an empty string
if [[ -z "${my_var}" ]]; then
  do_something
fi

# This is OK (ensure quotes on the empty side), but not preferred:
if [[ "${my_var}" == "" ]]; then
  do_something
fi
```

```bash
# Not this:
if [[ "${my_var}X" == "some_stringX" ]]; then
  do_something
fi
```

为避免混淆测试目的，显式使用 `-z` 或 `-n`。

```bash
# Use this
if [[ -n "${my_var}" ]]; then
  do_something
fi
```

```bash
# Instead of this
if [[ "${my_var}" ]]; then
  do_something
fi
```

为清晰起见，使用 `==` 进行相等性比较，而非 `=`，尽管两者都有效。前者鼓励使用 `[[`，而后者可能与赋值混淆。但是，在 `[[ … ]]` 中使用 `<` 和 `>` 时要小心，它执行的是字典序比较。使用 `(( … ))` 或 `-lt` 和 `-gt` 进行数值比较。

```bash
# Use this
if [[ "${my_var}" == "val" ]]; then
  do_something
fi

if (( my_var > 3 )); then
  do_something
fi

if [[ "${my_var}" -gt 3 ]]; then
  do_something
fi
```

```bash
# Instead of this
if [[ "${my_var}" = "val" ]]; then
  do_something
fi

# Probably unintended lexicographical comparison.
if [[ "${my_var}" > 3 ]]; then
  # True for 4, false for 22.
  do_something
fi
```

## 文件名通配符展开

<a id="wildcard-expansion-of-filenames"></a>

在进行文件名通配符展开时使用显式路径。

由于文件名可以以 `-` 开头，使用 `./*` 而非 `*` 来展开通配符要安全得多。

```bash
# Here's the contents of the directory:
# -f  -r  somedir  somefile

# Incorrectly deletes almost everything in the directory by force
psa@bilby$ rm -v *
removed directory: `somedir'
removed `somefile'
```

```bash
# As opposed to:
psa@bilby$ rm -v ./*
removed `./-f'
removed `./-r'
rm: cannot remove `./somedir': Is a directory
removed `./somefile'
```

## Eval

<a id="eval"></a>

应避免使用 `eval`。

`eval` 在用于变量赋值时会混淆输入，并且可以在无法检查设置了哪些变量的情况下设置变量。

```bash
# What does this set?
# Did it succeed? In part or whole?
eval $(set_my_variables)

# What happens if one of the returned values has a space in it?
variable="$(eval some_function)"
```

## 数组

<a id="arrays"></a>

Bash 数组应用于存储元素列表，以避免引号相关的复杂性。这尤其适用于参数列表。数组不应用于构建更复杂的数据结构（参见上方[何时使用 Shell](01-background.md#when-to-use-shell)）。

数组存储有序的字符串集合，可以安全地展开为命令或循环的单独元素。

应避免使用单个字符串作为多个命令参数，因为这不可避免地导致作者使用 `eval` 或尝试在字符串中嵌套引号，这不会产生可靠或可读的结果，并导致不必要的复杂性。

```bash
# An array is assigned using parentheses, and can be appended to
# with +=( … ).
declare -a flags
flags=(--foo --bar='baz')
flags+=(--greeting="Hello ${name}")
mybinary "${flags[@]}"
```

```bash
# Don't use strings for sequences.
flags='--foo --bar=baz'
flags+=' --greeting="Hello world"'  # This won't work as intended.
mybinary ${flags}
```

```bash
# Command expansions return single strings, not arrays. Avoid
# unquoted expansion in array assignments because it won't
# work correctly if the command output contains special
# characters or whitespace.

# This expands the listing output into a string, then does special keyword
# expansion, and then whitespace splitting.  Only then is it turned into a
# list of words.  The ls command may also change behavior based on the user's
# active environment!
declare -a files=($(ls /directory))

# The get_arguments writes everything to STDOUT, but then goes through the
# same expansion process above before turning into a list of arguments.
mybinary $(get_arguments)
```

### 数组的优点

<a id="arrays-pros"></a>

*   使用数组可以在不混淆引号语义的情况下处理列表。反之，不使用数组会导致在字符串中错误地嵌套引号。
*   数组可以安全地存储任意字符串的序列/列表，包括包含空格的字符串。

### 数组的缺点

<a id="arrays-cons"></a>

使用数组可能会增加脚本的复杂度。

### 数组的决策

<a id="arrays-decision"></a>

数组应用于安全地创建和传递列表。特别是在构建命令参数集时，使用数组以避免混淆的引号问题。使用引号展开 – `"${array[@]}"` – 来访问数组。但是，如果需要更高级的数据操作，应完全避免使用 Shell 脚本；参见上方[何时使用 Shell](01-background.md#when-to-use-shell)。

## 管道与 While

<a id="pipes-to-while"></a>

优先使用进程替换或 `readarray` 内置命令（bash4+），而非管道到 `while`。管道会创建子 Shell，因此在管道内修改的任何变量都不会传播到父 Shell。

管道到 `while` 中的隐式子 Shell 可能引入难以追踪的微妙 bug。

```bash
last_line='NULL'
your_command | while read -r line; do
  if [[ -n "${line}" ]]; then
    last_line="${line}"
  fi
done

# This will always output 'NULL'!
echo "${last_line}"
```

使用进程替换也会创建子 Shell。但是，它允许从子 Shell 重定向到 `while`，而无需将 `while`（或任何其他命令）放在子 Shell 中。

```bash
last_line='NULL'
while read line; do
  if [[ -n "${line}" ]]; then
    last_line="${line}"
  fi
done < <(your_command)

# This will output the last non-empty line from your_command
echo "${last_line}"
```

或者，使用 `readarray` 内置命令将文件读入数组，然后遍历数组内容。注意（出于与上述相同的原因）你需要使用进程替换配合 `readarray`，而非管道，但其优势在于循环的输入生成位于循环之前，而非之后。

```bash
last_line='NULL'
readarray -t lines < <(your_command)
for line in "${lines[@]}"; do
  if [[ -n "${line}" ]]; then
    last_line="${line}"
  fi
done
echo "${last_line}"
```

> 注意：使用 for 循环遍历输出时要小心，如 `for var in $(...)`，因为输出是按空格分割的，而非按行。有时你知道这是安全的，因为输出不包含任何意外的空格，但在不明显或不能提高可读性的情况下（例如 `$(...)` 中的长命令），`while read` 循环或 `readarray` 通常更安全、更清晰。

## 算术运算

<a id="arithmetic"></a>

始终使用 `(( … ))` 或 `$(( … ))`，而非 `let` 或 `$[ … ]` 或 `expr`。

绝不使用 `$[ … ]` 语法、`expr` 命令或 `let` 内置命令。

`<` 和 `>` 在 `[[ … ]]` 表达式中不执行数值比较（它们执行字典序比较；参见[字符串测试](#testing-strings)）。建议完全不在 `[[ … ]]` 中进行数值比较，而是使用 `(( … ))` 代替。

建议避免将 `(( … ))` 用作独立语句，否则要注意其表达式求值为零的情况 – 特别是在启用 `set -e` 时。例如，`set -e; i=0; (( i++ ))` 会导致 Shell 退出。

```bash
# Simple calculation used as text - note the use of $(( … )) within
# a string.
echo "$(( 2 + 2 )) is 4"

# When performing arithmetic comparisons for testing
if (( a < b )); then
  …
fi

# Some calculation assigned to a variable.
(( i = 10 * j + 400 ))
```

```bash
# This form is non-portable and deprecated
i=$[2 * 10]

# Despite appearances, 'let' isn't one of the declarative keywords,
# so unquoted assignments are subject to globbing wordsplitting.
# For the sake of simplicity, avoid 'let' and use (( … ))
let i="2 + 2"

# The expr utility is an external program and not a shell builtin.
i=$( expr 4 + 4 )

# Quoting can be error prone when using expr too.
i=$( expr 4 '*' 4 )
```

除了风格考虑之外，Shell 的内置算术运算比 `expr` 快很多倍。

使用变量时，`${var}`（和 `$var`）形式在 `$(( … ))` 中不是必需的。Shell 知道为你查找 `var`，省略 `${…}` 会产生更简洁的代码。这与之前关于始终使用花括号的规则略有矛盾，因此这只是一个建议。

```bash
# N.B.: Remember to declare your variables as integers when
# possible, and to prefer local variables over globals.
local -i hundred="$(( 10 * 10 ))"
declare -i five="$(( 10 / 2 ))"

# Increment the variable "i" by three.
# Note that:
#  - We do not write ${i} or $i.
#  - We put a space after the (( and before the )).
(( i += 3 ))

# To decrement the variable "i" by five:
(( i -= 5 ))

# Do some complicated computations.
# Note that normal arithmetic operator precedence is observed.
hr=2
min=5
sec=30
echo "$(( hr * 3600 + min * 60 + sec ))" # prints 7530 as expected
```

## 别名

<a id="aliases"></a>

虽然在 `.bashrc` 文件中常见，但在脚本中应避免使用别名。正如 [Bash 手册](https://www.gnu.org/software/bash/manual/html_node/Aliases.html)所指出的：

> 对于几乎所有用途，Shell 函数都优于别名。

别名使用起来很麻烦，因为它们需要仔细地引用和转义其内容，而且错误可能很难被发现。

```bash
# this evaluates $RANDOM once when the alias is defined,
# so the echo'ed string will be the same on each invocation
alias random_name="echo some_prefix_${RANDOM}"
```

函数提供了别名功能的超集，应始终优先使用。

```bash
random_name() {
  echo "some_prefix_${RANDOM}"
}

# Note that unlike aliases function's arguments are accessed via $@
fancy_ls() {
  ls -lh "$@"
}
```
