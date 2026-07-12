---
title: "行长度"
category: "Python"
tags: [Google, Style Guide, Python, Line Length]
---

# 3.2 行长度

最大行长度为 *80 个字符*。

80 字符限制的明确例外：

-   长 import 语句。
-   注释中的 URL、路径名或长标志。
-   不包含空白的长字符串模块级常量，拆分到多行会不方便，如 URL 或路径名。
    -   Pylint 禁用注释。（例如：`# pylint: disable=invalid-name`）

不要使用反斜杠进行[显式行连接](https://docs.python.org/3/reference/lexical_analysis.html#explicit-line-joining)。

相反，利用 Python 的[括号、方括号和花括号内的隐式行连接](http://docs.python.org/reference/lexical_analysis.html#implicit-line-joining)。如有必要，你可以在表达式周围添加额外的一对括号。

请注意，此规则不禁止字符串内的反斜杠转义换行符（参见[下文](#strings)）。

```python
Yes: foo_bar(self, width, height, color='black', design=None, x='foo',
             emphasis=None, highlight=0)
```

```python
Yes: if (width == 0 and height == 0 and
         color == 'red' and emphasis == 'strong'):

     (bridge_questions.clarification_on
      .average_airspeed_of.unladen_swallow) = 'African or European?'

     with (
         very_long_first_expression_function() as spam,
         very_long_second_expression_function() as beans,
         third_thing() as eggs,
     ):
       place_order(eggs, beans, spam, beans)
```

```python
No:  if width == 0 and height == 0 and \
         color == 'red' and emphasis == 'strong':

     bridge_questions.clarification_on \
         .average_airspeed_of.unladen_swallow = 'African or European?'

     with very_long_first_expression_function() as spam, \
           very_long_second_expression_function() as beans, \
           third_thing() as eggs:
       place_order(eggs, beans, spam, beans)
```

当字面字符串无法放在单行上时，使用括号进行隐式行连接。

```python
x = ('This will build a very long long '
     'long long long long long long string')
```

优先在尽可能高的语法级别断行。如果你必须断行两次，请在相同的语法级别断行。

```python
Yes: bridgekeeper.answer(
         name="Arthur", quest=questlib.find(owner="Arthur", perilous=True))

     answer = (a_long_line().of_chained_methods()
               .that_eventually_provides().an_answer())

     if (
         config is None
         or 'editor.language' not in config
         or config['editor.language'].use_spaces is False
     ):
       use_tabs()
```

```python
No: bridgekeeper.answer(name="Arthur", quest=questlib.find(
        owner="Arthur", perilous=True))

    answer = a_long_line().of_chained_methods().that_eventually_provides(
        ).an_answer()

    if (config is None or 'editor.language' not in config or config[
        'editor.language'].use_spaces is False):
      use_tabs()
```

在注释中，如有必要，将长 URL 放在单独的行上。

```python
Yes:  # See details at
      # http://www.example.com/us/developer/documentation/api/content/v2.0/csv_file_name_extension_full_specification.html
```

```python
No:  # See details at
     # http://www.example.com/us/developer/documentation/api/content/\
     # v2.0/csv_file_name_extension_full_specification.html
```

注意上面行续行示例中元素的缩进；有关说明，请参见[缩进](#indentation)部分。

[Docstring](#docstrings) 摘要行必须保持在 80 字符限制内。

在所有其他行超过 80 个字符的情况下，如果 [Black](https://github.com/psf/black) 或 [Pyink](https://github.com/google/pyink) 自动格式化工具无法将行降至限制以下，则允许行超过此最大值。鼓励作者在合理的情况下按照上述说明手动拆分行。
