---
title: "调用命令"
category: "Shell"
tags: [Google, Style Guide, Shell, Commands, Return Values, Builtins]
---

# 调用命令

## 检查返回值

<a id="checking-return-values"></a>

始终检查返回值，并提供有信息量的返回值。

对于非管道命令，使用 `$?` 或直接通过 `if` 语句检查以保持简洁。

示例：

```bash
if ! mv "${file_list[@]}" "${dest_dir}/"; then
  echo "Unable to move ${file_list[*]} to ${dest_dir}" >&2
  exit 1
fi

# Or
mv "${file_list[@]}" "${dest_dir}/"
if (( $? != 0 )); then
  echo "Unable to move ${file_list[*]} to ${dest_dir}" >&2
  exit 1
fi
```

Bash 还有 `PIPESTATUS` 变量，允许检查管道所有部分的返回码。如果只需要检查整个管道的成功或失败，以下写法是可接受的：

```bash
tar -cf - ./* | ( cd "${dir}" && tar -xf - )
if (( PIPESTATUS[0] != 0 || PIPESTATUS[1] != 0 )); then
  echo "Unable to tar files to ${dir}" >&2
fi
```

但是，由于 `PIPESTATUS` 会在你执行任何其他命令后被覆盖，如果你需要根据管道中错误发生的位置采取不同的行动，你需要在运行命令后立即将 `PIPESTATUS` 赋值给另一个变量（不要忘记 `[` 是一个命令，会清除 `PIPESTATUS`）。

```bash
tar -cf - ./* | ( cd "${DIR}" && tar -xf - )
return_codes=( "${PIPESTATUS[@]}" )
if (( return_codes[0] != 0 )); then
  do_something
fi
if (( return_codes[1] != 0 )); then
  do_something_else
fi
```

## 内置命令与外部命令

<a id="builtin-commands-vs-external-commands"></a>

在调用 Shell 内置命令和调用单独进程之间选择时，选择内置命令。

我们更倾向于使用内置命令，例如 `bash` 提供的 [*参数展开*](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameter-Expansion.html) 功能，因为它更高效、更健壮、更可移植（特别是与 `sed` 等工具相比）。另请参阅 [`=~` 操作符](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html#index-_005b_005b)。

示例：

```bash
# Prefer this:
addition="$(( X + Y ))"
substitution="${string/#foo/bar}"
if [[ "${string}" =~ foo:(\d+) ]]; then
  extraction="${BASH_REMATCH[1]}"
fi
```

```bash
# Instead of this:
addition="$(expr "${X}" + "${Y}")"
substitution="$(echo "${string}" | sed -e 's/^foo/bar/')"
extraction="$(echo "${string}" | sed -e 's/foo:\([0-9]\)/\1/')"
```
