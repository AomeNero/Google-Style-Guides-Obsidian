---
title: "字符串"
category: "Python"
tags: [Google, Style Guide, Python, Strings, f-string]
---

# 3.10 字符串

使用 [f-string](https://docs.python.org/3/reference/lexical_analysis.html#f-strings)、`%` 运算符或 `format` 方法来格式化字符串，即使参数都是字符串。使用你的最佳判断来决定字符串格式化选项。单次使用 `+` 连接是可以的，但不要使用 `+` 进行格式化。

```python
Yes: x = f'name: {name}; score: {n}'
     x = '%s, %s!' % (imperative, expletive)
     x = '{}, {}'.format(first, second)
     x = 'name: %s; score: %d' % (name, n)
     x = 'name: %(name)s; score: %(score)d' % {'name':name, 'score':n}
     x = 'name: {}; score: {}'.format(name, n)
     x = a + b
```

```python
No: x = first + ', ' + second
    x = 'name: ' + name + '; score: ' + str(n)
```

避免在循环中使用 `+` 和 `+=` 运算符累积字符串。在某些条件下，使用加法累积字符串可能导致二次方而不是线性运行时间。尽管 CPython 可能会优化此类常见累积，但这是一个实现细节。优化适用的条件不易预测，并且可能会改变。相反，将每个子字符串添加到列表中，并在循环终止后使用 `''.join` 连接列表，或者将每个子字符串写入 `io.StringIO` 缓冲区。这些技术始终具有摊销线性运行时复杂度。

```python
Yes: items = ['<table>']
     for last_name, first_name in employee_list:
         items.append('<tr><td>%s, %s</td></tr>' % (last_name, first_name))
     items.append('</table>')
     employee_table = ''.join(items)
```

```python
No: employee_table = '<table>'
    for last_name, first_name in employee_list:
        employee_table += '<tr><td>%s, %s</td></tr>' % (last_name, first_name)
    employee_table += '</table>'
```

在文件内保持字符串引号字符的一致性。选择 `'` 或 `"` 并坚持使用。在字符串上使用另一个引号字符以避免需要反斜杠转义字符串内的引号字符是可以的。

```python
Yes:
  Python('Why are you hiding your eyes?')
  Gollum("I'm scared of lint errors.")
  Narrator('"Good!" thought a happy Python reviewer.')
```

```python
No:
  Python("Why are you hiding your eyes?")
  Gollum('The lint. It burns. It burns us.')
  Gollum("Always the great lint. Watching. Watching.")
```

多行字符串优先使用 `"""` 而不是 `'''`。项目可以选择对所有非 docstring 多行字符串使用 `'''`，当且仅当它们也对常规字符串使用 `'`。Docstring 必须使用 `"""`。

多行字符串不随程序其余部分的缩进流动。如果你需要避免在字符串中嵌入额外的空格，请使用连接的单行字符串或多行字符串配合 [`textwrap.dedent()`](https://docs.python.org/3/library/textwrap.html#textwrap.dedent) 来删除每行的初始空格：

```python
  No:
  long_string = """This is pretty ugly.
Don't do this.
"""
```

```python
  Yes:
  long_string = """This is fine if your use case can accept
      extraneous leading spaces."""
```

```python
  Yes:
  long_string = ("And this is fine if you cannot accept\n" +
                 "extraneous leading spaces.")
```

```python
  Yes:
  long_string = ("And this too is fine if you cannot accept\n"
                 "extraneous leading spaces.")
```

```python
  Yes:
  import textwrap

  long_string = textwrap.dedent("""\
      This is also fine, because textwrap.dedent()
      will collapse common leading spaces in each line.""")
```

请注意，在此处使用反斜杠并不违反[显式行连接](#line-length)的禁令；在这种情况下，反斜杠是[在字符串字面量中转义换行符](https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals)。

## 3.10.1 日志记录

对于期望模式字符串（带 %-占位符）作为第一个参数的日志记录函数：始终使用字符串字面量（不是 f-string！）作为第一个参数，模式参数作为后续参数调用它们。某些日志记录实现收集未展开的模式字符串作为可查询字段。它还防止花费时间渲染没有记录器配置为输出的消息。

```python
  Yes:
  import tensorflow as tf
  logger = tf.get_logger()
  logger.info('TensorFlow Version is: %s', tf.__version__)
```

```python
  Yes:
  import os
  from absl import logging

  logging.info('Current $PAGER is: %s', os.getenv('PAGER', default=''))

  homedir = os.getenv('HOME')
  if homedir is None or not os.access(homedir, os.W_OK):
    logging.error('Cannot write to home directory, $HOME=%r', homedir)
```

```python
  No:
  import os
  from absl import logging

  logging.info('Current $PAGER is:')
  logging.info(os.getenv('PAGER', default=''))

  homedir = os.getenv('HOME')
  if homedir is None or not os.access(homedir, os.W_OK):
    logging.error(f'Cannot write to home directory, $HOME={homedir!r}')
```

## 3.10.2 错误消息

错误消息（例如：`ValueError` 等异常上的消息字符串，或显示给用户的消息）应遵循三条准则：

1.  消息需要精确匹配实际错误条件。

2.  插值部分需要始终清楚地标识为插值。

3.  它们应允许简单的自动处理（例如 grep）。

```python
  Yes:
  if not 0 <= p <= 1:
    raise ValueError(f'Not a probability: {p=}')

  try:
    os.rmdir(workdir)
  except OSError as error:
    logging.warning('Could not remove directory (reason: %r): %r',
                    error, workdir)
```

```python
  No:
  if p < 0 or p > 1:  # PROBLEM: also false for float('nan')!
    raise ValueError(f'Not a probability: {p=}')

  try:
    os.rmdir(workdir)
  except OSError:
    # PROBLEM: Message makes an assumption that might not be true:
    # Deletion might have failed for some other reason, misleading
    # whoever has to debug this.
    logging.warning('Directory already was deleted: %s', workdir)

  try:
    os.rmdir(workdir)
  except OSError:
    # PROBLEM: The message is harder to grep for than necessary, and
    # not universally non-confusing for all possible values of `workdir`.
    # Imagine someone calling a library function with such code
    # using a name such as workdir = 'deleted'. The warning would read:
    # "The deleted directory could not be deleted."
    logging.warning('The %s directory could not be deleted.', workdir)
```
