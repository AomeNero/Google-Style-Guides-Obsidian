---
title: "命名"
category: "Python"
tags: [Google, Style Guide, Python, Naming]
---

# 3.16 命名

`module_name`, `package_name`, `ClassName`, `method_name`, `ExceptionName`, `function_name`, `GLOBAL_CONSTANT_NAME`, `global_var_name`, `instance_var_name`, `function_parameter_name`, `local_var_name`, `query_proper_noun_for_thing`, `send_acronym_via_https`。

名称应具有描述性。这包括函数、类、变量、属性、文件和任何其他类型的命名实体。

避免缩写。特别是，不要使用对项目外读者来说模糊或不熟悉的缩写，也不要通过删除单词内的字母来缩写。

始终使用 `.py` 文件名扩展名。永远不要使用连字符。

## 3.16.1 要避免的名称

-   单字符名称，除特别允许的情况外：

    -   计数器或迭代器（例如 `i`, `j`, `k`, `v` 等）
    -   `e` 作为 `try/except` 语句中的异常标识符。
    -   `f` 作为 `with` 语句中的文件句柄
    -   无约束的私有[类型变量](#typevars)（例如 `_T = TypeVar("_T")`, `_P = ParamSpec("_P")`）
    -   与参考论文或算法中既定符号匹配的名称（参见[数学符号](#math-notation)）

    请注意不要滥用单字符命名。一般来说，描述性应与名称的可见范围成正比。例如，`i` 对于 5 行代码块来说可能是好名称，但在多个嵌套作用域内，它可能过于模糊。

-   任何包/模块名称中的连字符（`-`）

-   `__double_leading_and_trailing_underscore__` 名称（Python 保留）

-   冒犯性术语

-   不必要地包含变量类型的名称（例如：`id_to_name_dict`）

## 3.16.2 命名约定

-   "内部"意味着模块内部，或类内受保护或私有。

-   前置单下划线（`_`）对保护模块变量和函数有一定支持（linters 会标记受保护成员访问）。请注意，单元测试可以访问被测试模块的受保护常量。

-   在实例变量或方法前前置双下划线（`__` 也称为 "dunder"）有效地使变量或方法对其类私有（使用名称修饰）；我们不鼓励使用它，因为它影响可读性和可测试性，并且不是*真正*私有的。优先使用单下划线。

-   将相关类和顶级函数放在一个模块中。与 Java 不同，不需要限制自己每个模块一个类。

-   对类名使用 CapWords，但对模块名使用 lower\_with\_under.py。尽管有一些名为 CapWords.py 的旧模块，但现在不鼓励这样做，因为当模块恰好以类命名时会造成混淆。（"等等——我写的是 `import StringIO` 还是 `from StringIO import StringIO`？"）

-   新的*单元测试*文件遵循 PEP 8 兼容的 lower\_with\_under 方法名，例如 `test_<method_under_test>_<state>`。为了与遵循 CapWords 函数名的遗留模块保持一致(\*)，可以在以 `test` 开头的方法名中使用下划线来分隔名称的逻辑组件。一种可能的模式是 `test<MethodUnderTest>_<state>`。

## 3.16.3 文件命名

Python 文件名必须有 `.py` 扩展名，且不得包含连字符（`-`）。这允许它们被导入和单元测试。如果你想让可执行文件在没有扩展名的情况下可访问，请使用符号链接或包含 `exec "$0.py" "$@"` 的简单 bash 包装器。

## 3.16.4 源自 [Guido](https://en.wikipedia.org/wiki/Guido_van_Rossum) 建议的指南

| 类型 | 公共 | 内部 |
|------|------|------|
| 包 | `lower_with_under` | |
| 模块 | `lower_with_under` | `_lower_with_under` |
| 类 | `CapWords` | `_CapWords` |
| 异常 | `CapWords` | |
| 函数 | `lower_with_under()` | `_lower_with_under()` |
| 全局/类常量 | `CAPS_WITH_UNDER` | `_CAPS_WITH_UNDER` |
| 全局/类变量 | `lower_with_under` | `_lower_with_under` |
| 实例变量 | `lower_with_under` | `_lower_with_under`（受保护） |
| 方法名 | `lower_with_under()` | `_lower_with_under()`（受保护） |
| 函数/方法参数 | `lower_with_under` | |
| 局部变量 | `lower_with_under` | |

## 3.16.5 数学符号

对于数学密集型代码，当短变量名称与参考论文或算法中既定符号匹配时，即使违反风格指南也优先使用。

使用基于既定符号的名称时：

1.  在注释或 docstring 中引用所有命名约定的来源，最好附带指向学术资源本身的超链接。如果来源不可访问，请清楚记录命名约定。
2.  对于公共 API，优先使用符合 PEP8 的 `descriptive_names`，因为它们更可能在上下文之外遇到。
3.  使用范围狭窄的 `pylint: disable=invalid-name` 指令来消除警告。对于少数几个变量，将指令用作每个变量的行尾注释；对于更多变量，在块的开头应用指令。
