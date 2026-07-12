---
title: "缩进"
category: "Python"
tags: [Google, Style Guide, Python, Indentation]
---

# 3.4 缩进

使用 *4 个空格*缩进代码块。

永远不要使用制表符。隐式行连接应垂直对齐换行元素（参见[行长度示例](#line-length)），或使用悬挂 4 空格缩进。闭合括号（圆括号、方括号或花括号）可以放在表达式的末尾，或在单独的行上，但应缩进与对应开括号相同的量。

```python
Yes:   # Aligned with opening delimiter.
       foo = long_function_name(var_one, var_two,
                                var_three, var_four)
       meal = (spam,
               beans)

       # Aligned with opening delimiter in a dictionary.
       foo = {
           'long_dictionary_key': value1 +
                                  value2,
           ...
       }

       # 4-space hanging indent; nothing on first line.
       foo = long_function_name(
           var_one, var_two, var_three,
           var_four)
       meal = (
           spam,
           beans)

       # 4-space hanging indent; nothing on first line,
       # closing parenthesis on a new line.
       foo = long_function_name(
           var_one, var_two, var_three,
           var_four
       )
       meal = (
           spam,
           beans,
       )

       # 4-space hanging indent in a dictionary.
       foo = {
           'long_dictionary_key':
               long_dictionary_value,
           ...
       }
```

```python
No:    # Stuff on first line forbidden.
       foo = long_function_name(var_one, var_two,
           var_three, var_four)
       meal = (spam,
           beans)

       # 2-space hanging indent forbidden.
       foo = long_function_name(
         var_one, var_two, var_three,
         var_four)

       # No hanging indent in a dictionary.
       foo = {
           'long_dictionary_key':
           long_dictionary_value,
           ...
       }
```

## 3.4.1 序列项中的尾随逗号？

仅当闭合容器标记 `]`、`)` 或 `}` 不与最后一个元素出现在同一行时，以及对于只有一个元素的元组，才推荐在序列项中使用尾随逗号。尾随逗号的存在也被用作我们的 Python 代码自动格式化工具 [Black](https://github.com/psf/black) 或 [Pyink](https://github.com/google/pyink) 的提示，以指示它在最后一个元素后存在 `,` 时自动将容器格式化为每行一个项。

```python
Yes:   golomb3 = [0, 1, 3]
       golomb4 = [
           0,
           1,
           4,
           6,
       ]
```

```python
No:    golomb4 = [
           0,
           1,
           4,
           6,]
```
