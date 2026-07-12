---
title: "类型注解"
category: "Python"
tags: [Google, Style Guide, Python, Type Annotations, Type Hints, Typing]
---

# 3.19 类型注解

## 3.19.1 通用规则

*   熟悉[类型提示](https://docs.python.org/3/library/typing.html)。

*   通常不需要注解 `self` 或 `cls`。如果需要适当的类型信息，可以使用 [`Self`](https://docs.python.org/3/library/typing.html#typing.Self)，例如

    ```python
    from typing import Self

    class BaseClass:
      @classmethod
      def create(cls) -> Self:
        ...

      def difference(self, other: Self) -> float:
        ...
    ```

*   类似地，不要觉得有必要注解 `__init__` 的返回值（`None` 是唯一有效的选项）。

*   如果任何其他变量或返回类型不应被表达，请使用 `Any`。

*   你不需要注解模块中的所有函数。

    -   至少注解你的公共 API。
    -   使用判断力在安全性和清晰度与灵活性之间取得良好平衡。
    -   注解容易出现类型相关错误的代码（以前的 bug 或复杂性）。
    -   注解难以理解的代码。
    -   在代码从类型角度稳定时注解代码。在许多情况下，你可以在成熟代码中注解所有函数而不会失去太多灵活性。

## 3.19.2 换行

尝试遵循现有的[缩进](#indentation)规则。

注解后，许多函数签名将变成"每行一个参数"。为确保返回类型也单独占一行，可以在最后一个参数后放置逗号。

```python
def my_method(
    self,
    first_var: int,
    second_var: Foo,
    third_var: Bar | None,
) -> int:
  ...
```

始终优先在变量之间换行，而不是在变量名和类型注解之间。但是，如果所有内容都在同一行上，请就这样做。

```python
def my_method(self, first_var: int) -> int:
  ...
```

如果函数名、最后一个参数和返回类型的组合太长，请在新行中缩进 4 个空格。使用换行时，优先将每个参数和返回类型放在单独的行上，并将闭括号与 `def` 对齐：

```python
Yes:
def my_method(
    self,
    other_arg: MyLongType | None,
) -> tuple[MyLongType1, MyLongType1]:
  ...
```

可选地，返回类型可以放在与最后一个参数相同的行上：

```python
Okay:
def my_method(
    self,
    first_var: int,
    second_var: int) -> dict[OtherLongType, MyLongType]:
  ...
```

`pylint` 允许你将闭括号移到新行并与开括号对齐，但这可读性较差。

```python
No:
def my_method(self,
              other_arg: MyLongType | None,
             ) -> dict[OtherLongType, MyLongType]:
  ...
```

如上面的示例所示，优先不要拆分类型。但是，有时它们太长，无法放在单行上（尝试保持子类型不被拆分）。

```python
def my_method(
    self,
    first_var: tuple[list[MyLongType1],
                     list[MyLongType2]],
    second_var: list[dict[
        MyLongType3, MyLongType4]],
) -> None:
  ...
```

如果单个名称和类型太长，请考虑使用类型的[别名](#type-aliases)。最后的手段是在冒号后换行并缩进 4 个空格。

```python
Yes:
def my_function(
    long_variable_name:
        long_module_name.LongTypeName,
) -> None:
  ...
```

```python
No:
def my_function(
    long_variable_name: long_module_name.
        LongTypeName,
) -> None:
  ...
```

## 3.19.3 前向声明

如果你需要使用尚未定义的类名（来自同一模块）——例如，如果你需要在该类声明中使用类名，或者你使用在代码后面定义的类——请使用 `from __future__ import annotations` 或使用字符串作为类名。

```python
Yes:
from __future__ import annotations

class MyClass:
  def __init__(self, stack: Sequence[MyClass], item: OtherClass) -> None:

class OtherClass:
  ...
```

```python
Yes:
class MyClass:
  def __init__(self, stack: Sequence['MyClass'], item: 'OtherClass') -> None:

class OtherClass:
  ...
```

## 3.19.4 默认值

根据 [PEP-008](https://peps.python.org/pep-0008/#other-recommendations)，*仅*对同时具有类型注解和默认值的参数在 `=` 周围使用空格。

```python
Yes:
def func(a: int = 0) -> int:
  ...
```

```python
No:
def func(a:int=0) -> int:
  ...
```

## 3.19.5 NoneType

在 Python 类型系统中，`NoneType` 是"一等"类型，出于类型目的，`None` 是 `NoneType` 的别名。如果参数可以是 `None`，则必须声明！你可以使用 `|` 联合类型表达式（在新的 Python 3.10+ 代码中推荐），或旧的 `Optional` 和 `Union` 语法。

使用显式的 `X | None` 而不是隐式的。早期版本的类型检查器允许将 `a: str = None` 解释为 `a: str | None = None`，但这不再是首选行为。

```python
Yes:
def modern_or_union(a: str | int | None, b: str | None = None) -> str:
  ...
def union_optional(a: Union[str, int, None], b: Optional[str] = None) -> str:
  ...
```

```python
No:
def nullable_union(a: Union[None, str]) -> str:
  ...
def implicit_optional(a: str = None) -> str:
  ...
```

## 3.19.6 类型别名

你可以声明复杂类型的别名。别名的名称应为 CapWorded。如果别名仅在此模块中使用，则应为 \_Private。

请注意，`: TypeAlias` 注解仅在 3.10+ 版本中支持。

```python
from typing import TypeAlias

_LossAndGradient: TypeAlias = tuple[tf.Tensor, tf.Tensor]
ComplexTFMap: TypeAlias = Mapping[str, _LossAndGradient]
```

## 3.19.7 忽略类型

你可以使用特殊注释 `# type: ignore` 在一行上禁用类型检查。

`pytype` 有针对特定错误的禁用选项（类似于 lint）：

```python
# pytype: disable=attribute-error
```

## 3.19.8 类型化变量

### 注解赋值

如果内部变量的类型难以或无法推断，请使用注解赋值指定其类型——在变量名和值之间使用冒号和类型（与具有默认值的函数参数相同）：

```python
a: Foo = SomeUndecoratedFunction()
```

### 类型注释

虽然你可能会看到它们残留在代码库中（在 Python 3.6 之前它们是必需的），但不要在行尾添加任何更多 `# type: <type name>` 注释：

```python
a = SomeUndecoratedFunction()  # type: Foo
```

## 3.19.9 元组与列表

类型化列表只能包含单一类型的对象。类型化元组可以具有单一重复类型或一组不同类型的元素。后者通常用作函数的返回类型。

```python
a: list[int] = [1, 2, 3]
b: tuple[int, ...] = (1, 2, 3)
c: tuple[int, str, float] = (1, "2", 3.5)
```

## 3.19.10 类型变量

Python 类型系统有[泛型](https://docs.python.org/3/library/typing.html#generics)。类型变量（如 `TypeVar` 和 `ParamSpec`）是使用它们的常见方式。

示例：

```python
from collections.abc import Callable
from typing import ParamSpec, TypeVar
_P = ParamSpec("_P")
_T = TypeVar("_T")
...
def next(l: list[_T]) -> _T:
  return l.pop()

def print_when_called(f: Callable[_P, _T]) -> Callable[_P, _T]:
  def inner(*args: _P.args, **kwargs: _P.kwargs) -> _T:
    print("Function was called")
    return f(*args, **kwargs)
  return inner
```

`TypeVar` 可以被约束：

```python
AddableType = TypeVar("AddableType", int, float, str)
def add(a: AddableType, b: AddableType) -> AddableType:
  return a + b
```

`typing` 模块中常见的预定义类型变量是 `AnyStr`。将其用于可以是 `bytes` 或 `str` 且必须全部是同一类型的多个注解。

```python
from typing import AnyStr
def check_length(x: AnyStr) -> AnyStr:
  if len(x) <= 42:
    return x
  raise ValueError()
```

类型变量必须具有描述性名称，除非它满足以下所有条件：

*   不对外可见
*   未被约束

```python
Yes:
  _T = TypeVar("_T")
  _P = ParamSpec("_P")
  AddableType = TypeVar("AddableType", int, float, str)
  AnyFunction = TypeVar("AnyFunction", bound=Callable)
```

```python
No:
  T = TypeVar("T")
  P = ParamSpec("P")
  _T = TypeVar("_T", int, float, str)
  _F = TypeVar("_F", bound=Callable)
```

## 3.19.11 字符串类型

> 不要在新代码中使用 `typing.Text`。它仅用于 Python 2/3 兼容性。

对字符串/文本数据使用 `str`。处理二进制数据的代码使用 `bytes`。

```python
def deals_with_text_data(x: str) -> str:
  ...
def deals_with_binary_data(x: bytes) -> bytes:
  ...
```

如果函数的所有字符串类型始终相同，例如上面代码中的返回类型与参数类型相同，请使用 [AnyStr](#typevars)。

## 3.19.12 类型导入

对于来自 `typing` 或 `collections.abc` 模块的符号（包括类型、函数和常量），用于支持静态分析和类型检查，始终导入符号本身。这使常见注解更简洁，并与世界各地使用的类型化实践匹配。你被明确允许从 `typing` 和 `collections.abc` 模块在一行中导入多个特定符号。例如：

```python
from collections.abc import Mapping, Sequence
from typing import Any, Generic, cast, TYPE_CHECKING
```

鉴于这种导入方式会将项添加到本地命名空间，`typing` 或 `collections.abc` 中的名称应类似于关键字处理，不应在你的 Python 代码中定义（无论是否类型化）。如果类型与模块中的现有名称冲突，请使用 `import x as y` 导入它。

```python
from typing import Any as AnyType
```

注解函数签名时，优先使用抽象容器类型（如 `collections.abc.Sequence`）而不是具体类型（如 `list`）。如果需要使用具体类型（例如，带类型元素的 `tuple`），优先使用内置类型（如 `tuple`）而不是 `typing` 模块的参数化类型别名（例如 `typing.Tuple`）。

```python
from typing import List, Tuple

def transform_coordinates(original: List[Tuple[float, float]]) ->
    List[Tuple[float, float]]:
  ...
```

```python
from collections.abc import Sequence

def transform_coordinates(original: Sequence[tuple[float, float]]) ->
    Sequence[tuple[float, float]]:
  ...
```

## 3.19.13 条件导入

仅在类型检查所需的额外导入必须在运行时避免的特殊情况下使用条件导入。不鼓励这种模式；应优先选择重构代码以允许顶层导入等替代方案。

仅用于类型注解的导入可以放在 `if TYPE_CHECKING:` 块内。

-   条件导入的类型需要作为字符串引用，以便与 Python 3.6 向后兼容，在那里注解表达式实际上是被求值的。
-   此处应仅定义仅用于类型的实体；这包括别名。否则将是运行时错误，因为模块不会在运行时导入。
-   该块应紧跟在所有正常导入之后。
-   类型化导入列表中不应有空行。
-   将此列表排序为常规导入列表。

```python
import typing
if typing.TYPE_CHECKING:
  import sketch
def f(x: "sketch.Sketch"): ...
```

## 3.19.14 循环依赖

由类型化引起的循环依赖是代码异味。此类代码是重构的良好候选者。尽管技术上可以保持循环依赖，但各种构建系统不允许这样做，因为每个模块都必须依赖另一个模块。

用 `Any` 替换创建循环依赖导入的模块。设置具有有意义名称的[别名](#type-aliases)，并使用此模块中的真实类型名称（`Any` 的任何属性都是 `Any`）。别名定义应与最后一次导入间隔一行。

```python
from typing import Any

some_mod = Any  # some_mod.py imports this module.
...

def my_method(self, var: "some_mod.SomeType") -> None:
  ...
```

## 3.19.15 泛型

注解时，优先在参数列表中为[泛型](https://docs.python.org/3/library/typing.html#generics)类型指定类型参数；否则，泛型的参数将被假定为 [`Any`](https://docs.python.org/3/library/typing.html#the-any-type)。

```python
# Yes:
def get_names(employee_ids: Sequence[int]) -> Mapping[int, str]:
  ...
```

```python
# No:
# This is interpreted as get_names(employee_ids: Sequence[Any]) -> Mapping[Any, Any]
def get_names(employee_ids: Sequence) -> Mapping:
  ...
```

如果泛型的最佳类型参数是 `Any`，请明确表示，但请记住在许多情况下 [`TypeVar`](#typevars) 可能更合适：

```python
# No:
def get_names(employee_ids: Sequence[Any]) -> Mapping[Any, str]:
  """Returns a mapping from employee ID to employee name for given IDs."""
```

```python
# Yes:
_T = TypeVar('_T')
def get_names(employee_ids: Sequence[_T]) -> Mapping[_T, str]:
  """Returns a mapping from employee ID to employee name for given IDs."""
```
