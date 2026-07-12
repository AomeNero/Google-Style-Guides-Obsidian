---
title: "格式化"
category: "Shell"
tags: [Google, Style Guide, Shell, Formatting, Indentation, Quoting]
---

# 格式化

虽然你应该遵循所修改文件的已有风格，但以下规则对任何新代码都是必需的。

## 缩进

<a id="indentation"></a>

缩进 2 个空格。不使用制表符。

使用空行分隔代码块以提高可读性。缩进为两个空格。无论怎么做，都不要使用制表符。对于已有文件，保持现有的缩进风格。

**例外：** 唯一允许使用制表符的情况是 `<<-` 制表符缩进的 [here-document](https://www.gnu.org/software/bash/manual/html_node/Redirections.html#Here-Documents) 的正文。

## 行长与长字符串

<a id="line-length-and-long-strings"></a>

最大行长为 80 个字符。

如果必须编写超过 80 个字符的字面字符串，应尽可能使用 [here document](https://www.gnu.org/software/bash/manual/html_node/Redirections.html#Here-Documents) 或嵌入换行符。

超过 80 个字符且无法合理拆分的长单词是可以接受的，但尽可能将这些项放在单独的行上，或提取到变量中。例如文件路径和 URL，特别是在对其进行字符串匹配（如 `grep`）对维护很有价值的情况下。

```bash
# DO use 'here document's
cat <<END
I am an exceptionally long
string.
END

# Embedded newlines are ok too
long_string="I am an exceptionally
long string."

long_file="/i/am/an/exceptionally/loooooooooooooooooooooooooooooooooooooooooooooooooooong_file"

long_string_with_long_file="i am including an exceptionally \
/very/long/file\
 in this long string."

# Long file converted into a shorter variable name with cleaner line breaking.
long_string_alt="i am an including an exceptionally ${long_file} in this long\
 string"
```

```bash
# Just because a line contains an exception doesn't mean the rest of the
# line shouldn't be wrapped like usual.

bad_long_string_with_long_file="i am including an exceptionally /very/long/file in this long string."
```

## 管道

<a id="pipelines"></a>

如果管道无法全部放在一行上，则应每行一个管道段。

如果管道可以全部放在一行上，则应放在一行上。

如果不行，应在每个管道符处分行，管道符放在新行上，管道的下一段缩进 2 个空格。应一致地使用 `\ ` 来表示行续接。这适用于使用 `|` 连接的命令链，以及使用 `||` 和 `&&` 的逻辑组合。

```bash
# All fits on one line
command1 | command2

# Long commands
command1 \
  | command2 \
  | command3 \
  | command4
```

这有助于在区分管道和普通长命令续接时提高可读性，特别是在一行中同时使用两者时。

注释需要放在整个管道之前。如果注释和管道都很大且复杂，那么值得考虑使用辅助函数将低级细节移出。

## 控制流

<a id="control-flow"></a>

将 `; then` 和 `; do` 放在与 `if`、`for` 或 `while` 同一行上。

Shell 中的控制流语句有些不同，但我们遵循与声明函数时使用花括号相同的原则。即：`; then` 和 `; do` 应与 `if`/`for`/`while`/`until`/`select` 在同一行上。`else` 应独占一行，结束语句（`fi` 和 `done`）应独占一行，并与开始语句垂直对齐。

示例：

```bash
# If inside a function remember to declare the loop variable as
# a local to avoid it leaking into the global environment:
local dir
for dir in "${dirs_to_cleanup[@]}"; do
  if [[ -d "${dir}/${SESSION_ID}" ]]; then
    log_date "Cleaning up old files in ${dir}/${SESSION_ID}"
    rm "${dir}/${SESSION_ID}/"* || error_message
  else
    mkdir -p "${dir}/${SESSION_ID}" || error_message
  fi
done
```

虽然可以在 for 循环中[省略 `in "$@"`](https://www.gnu.org/software/bash/manual/html_node/Looping-Constructs.html#index-for)，但我们建议始终包含它以保持清晰。

```bash
for arg in "$@"; do
  echo "argument: ${arg}"
done
```

## Case 语句

<a id="case-statement"></a>

*   缩进各分支 2 个空格。
*   单行分支需要在模式的右括号后和 `;;` 前各有一个空格。
*   长的或多命令分支应分成多行，模式、操作和 `;;` 各占一行。

匹配表达式相对于 `case` 和 `esac` 缩进一级。多行操作再缩进一级。通常，匹配表达式不需要加引号。模式表达式前不应有左括号。避免使用 `;&` 和 `;;&` 标记。

```bash
case "${expression}" in
  a)
    variable="…"
    some_command "${variable}" "${other_expr}" …
    ;;
  absolute)
    actions="relative"
    another_command "${actions}" "${other_expr}" …
    ;;
  *)
    error "Unexpected expression '${expression}'"
    ;;
esac
```

简单命令可以与模式和 `;;` 放在同一行上，只要表达式保持可读即可。这通常适用于单字母选项处理。当操作无法放在一行上时，将模式单独放在一行，然后是操作，然后 `;;` 也单独放在一行。当与操作在同一行时，在模式的右括号后使用一个空格，在 `;;` 前使用另一个空格。

```bash
verbose='false'
aflag=''
bflag=''
files=''
while getopts 'abf:v' flag; do
  case "${flag}" in
    a) aflag='true' ;;
    b) bflag='true' ;;
    f) files="${OPTARG}" ;;
    v) verbose='true' ;;
    *) error "Unexpected option ${flag}" ;;
  esac
done
```

## 变量展开

<a id="variable-expansion"></a>

优先级顺序：与已有代码保持一致；给变量加引号；优先使用 `"${var}"` 而非 `"$var"`。

这些是强烈推荐的指导原则，而非强制性规定。然而，推荐而非强制并不意味着可以轻视或低估它们的重要性。

它们按优先级顺序列出。

*   与已有代码的风格保持一致。
*   给变量加引号，参见下方[引号](#quoting)章节。
*   不要对单字符 Shell 特殊变量/位置参数使用花括号，除非绝对必要或为避免严重混淆。

对所有其他变量优先使用花括号。

```bash
# Section of *recommended* cases.

# Preferred style for 'special' variables:
echo "Positional: $1" "$5" "$3"
echo "Specials: !=$!, -=$-, _=$_. ?=$?, #=$# *=$* @=$@ \$=$$ …"

# Braces necessary:
echo "many parameters: ${10}"

# Braces avoiding confusion:
# Output is "a0b0c0"
set -- a b c
echo "${1}0${2}0${3}0"

# Preferred style for other variables:
echo "PATH=${PATH}, PWD=${PWD}, mine=${some_var}"
while read -r f; do
  echo "file=${f}"
done < <(find /tmp)
```

```bash
# Section of *discouraged* cases

# Unquoted vars, unbraced vars, brace-delimited single letter
# shell specials.
echo a=$avar "b=$bvar" "PID=${$}" "${1}"

# Confusing use: this is expanded as "${1}0${2}0${3}0",
# not "${10}${20}${30}
set -- a b c
echo "$10$20$30"
```

注意：在 `${var}` 中使用花括号*不是*一种引号形式。还*必须*使用"双引号"。

## 引号

<a id="quoting"></a>

*   始终给包含变量、命令替换、空格或 Shell 元字符的字符串加引号，除非需要仔细的不加引号展开，或者是 Shell 内部整数（见下一点）。
*   使用数组来安全地引用元素列表，特别是命令行标志。参见下方[数组](06-features-and-bugs.md#arrays)章节。
*   可选择性地给 Shell 内部的只读[特殊变量](https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html)加引号，这些变量被定义为整数：`$?`、`$#`、`$$`、`$!`。为保持一致性，优先给"命名的"内部整数变量加引号，例如 PPID 等。
*   优先给作为"单词"的字符串加引号（相对于命令选项或路径名）。
*   注意 `[[ … ]]` 中模式匹配的引号规则。参见下方[测试、`[ … ]` 和 `[[ … ]]`](06-features-and-bugs.md#tests)章节。
*   使用 `"$@"`，除非你有特定理由使用 `$*`，例如只是将参数附加到消息或日志的字符串中。

```bash
# 'Single' quotes indicate that no substitution is desired.
# "Double" quotes indicate that substitution is required/tolerated.

# Simple examples

# "quote command substitutions"
# Note that quotes nested inside "$()" don't need escaping.
flag="$(some_command and its args "$@" 'quoted separately')"

# "quote variables"
echo "${flag}"

# Use arrays with quoted expansion for lists.
declare -a FLAGS
FLAGS=( --foo --bar='baz' )
readonly FLAGS
mybinary "${FLAGS[@]}"

# It's ok to not quote internal integer variables.
if (( $# > 3 )); then
  echo "ppid=${PPID}"
fi

# "never quote literal integers"
value=32
# "quote command substitutions", even when you expect integers
number="$(generate_number)"

# "prefer quoting words", not compulsory
readonly USE_INTEGER='true'

# "quote shell meta characters"
echo 'Hello stranger, and well met. Earn lots of $$$'
echo "Process $$: Done making \$\$\$."

# "command options or path names"
# ($1 is assumed to contain a value here)
grep -li Hugo /dev/null "$1"

# Less simple examples
# "quote variables, unless proven false": ccs might be empty
git send-email --to "${reviewers}" ${ccs:+"--cc" "${ccs}"}

# Positional parameter precautions: $1 might be unset
# Single quotes leave regex as-is.
grep -cP '([Ss]pecial|\|?characters*)$' ${1:+"$1"}

# For passing on arguments,
# "$@" is right almost every time, and
# $* is wrong almost every time:
#
# * $* and $@ will split on spaces, clobbering up arguments
#   that contain spaces and dropping empty strings;
# * "$@" will retain arguments as-is, so no args
#   provided will result in no args being passed on;
#   This is in most cases what you want to use for passing
#   on arguments.
# * "$*" expands to one argument, with all args joined
#   by (usually) spaces,
#   so no args provided will result in one empty string
#   being passed on.
#
# Consult
# https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html and
# https://mywiki.wooledge.org/BashGuide/Arrays for more

(set -- 1 "2 two" "3 three tres"; echo $#; set -- "$*"; echo "$#, $@")
(set -- 1 "2 two" "3 three tres"; echo $#; set -- "$@"; echo "$#, $@")
```
