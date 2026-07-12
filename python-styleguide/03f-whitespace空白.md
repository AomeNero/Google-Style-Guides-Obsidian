---
title: "空白"
category: "Python"
tags: [Google, Style Guide, Python, Whitespace]
---

# 3.6 空白

遵循标点符号周围空格使用的标准排版规则。

括号、方括号或花括号内没有空格。

```python
Yes: spam(ham[1], {'eggs': 2}, [])
```

```python
No:  spam( ham[ 1 ], { 'eggs': 2 }, [ ] )
```

逗号、分号或冒号之前没有空格。在逗号、分号或冒号之后使用空格，除非在行尾。

```python
Yes: if x == 4:
         print(x, y)
     x, y = y, x
```

```python
No:  if x == 4 :
         print(x , y)
     x , y = y , x
```

在开始参数列表、索引或切片的开括号/方括号之前没有空格。

```python
Yes: spam(1)
```

```python
No:  spam (1)
```

```python
Yes: dict['key'] = list[index]
```

```python
No:  dict ['key'] = list [index]
```

没有尾随空格。

在赋值（`=`）、比较（`==, <, >, !=, <>, <=, >=, in, not in, is, is not`）和布尔（`and, or, not`）的二元运算符两侧各用一个空格包围。在算术运算符（`+`, `-`, `*`, `/`, `//`, `%`, `**`, `@`）周围插入空格时，使用你的最佳判断。

```python
Yes: x == 1
```

```python
No:  x<1
```

在传递关键字参数或定义默认参数值时，永远不要在 `=` 周围使用空格，有一个例外：[当存在类型注解时](#typing-default-values)，*确实*在默认参数值的 `=` 周围使用空格。

```python
Yes: def complex(real, imag=0.0): return Magic(r=real, i=imag)
Yes: def complex(real, imag: float = 0.0): return Magic(r=real, i=imag)
```

```python
No:  def complex(real, imag = 0.0): return Magic(r = real, i = imag)
No:  def complex(real, imag: float=0.0): return Magic(r = real, i = imag)
```

不要使用空格垂直对齐连续行上的标记，因为这会成为维护负担（适用于 `:`, `#`, `=` 等）：

```python
Yes:
  foo = 1000  # comment
  long_name = 2  # comment that should not be aligned

  dictionary = {
      'foo': 1,
      'long_name': 2,
  }
```

```python
No:
  foo       = 1000  # comment
  long_name = 2     # comment that should not be aligned

  dictionary = {
      'foo'      : 1,
      'long_name': 2,
  }
```
