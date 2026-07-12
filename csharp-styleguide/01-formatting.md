---
title: "格式化规范"
category: "C#"
tags: [Google, Style Guide, C#, Formatting]
---

# 格式化规范

## 命名规则

命名规则遵循 [Microsoft C# 命名指南](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines)。在 Microsoft 命名指南未涉及的领域（例如私有变量和局部变量），规则取自 [CoreFX C# 编码指南](https://github.com/dotnet/runtime/blob/HEAD/docs/coding-guidelines/coding-style.md)。

规则概要：

### 代码

- 类、方法、枚举、公共字段、公共属性、命名空间的名称：`PascalCase`。
- 局部变量、参数的名称：`camelCase`。
- 私有、受保护、内部和受保护内部字段及属性的名称：`_camelCase`。
- 命名约定不受 `const`、`static`、`readonly` 等修饰符的影响。
- 对于大小写，"单词"是指不包含内部空格的任何内容，包括缩写词。例如，使用 `MyRpc` 而非 ~~`MyRPC`~~。
- 接口名称以 `I` 开头，例如 `IInterface`。

### 文件

- 文件名和目录名使用 `PascalCase`，例如 `MyFile.cs`。
- 在可能的情况下，文件名应与文件中主类的名称相同，例如 `MyClass.cs`。
- 通常，每个文件优先只包含一个核心类。

## 代码组织

- 修饰符按以下顺序出现：`public protected internal private new abstract virtual override sealed static readonly extern unsafe volatile async`。
- 命名空间的 `using` 声明放在最顶部，在任何命名空间之前。`using` 导入按字母顺序排列，但 `System` 的导入始终排在最前面。
- 类成员排序：
    - 按以下顺序分组类成员：
        - 嵌套类、枚举、委托和事件。
        - 静态、const 和 readonly 字段。
        - 字段和属性。
        - 构造函数和析构函数。
        - 方法。
    - 在每个分组内，元素应按以下顺序排列：
        - Public。
        - Internal。
        - Protected internal。
        - Protected。
        - Private。
    - 在可能的情况下，将接口实现集中分组。

## 空白规则

基于 Google Java 风格制定。

- 每行最多一条语句。
- 每条语句最多一个赋值。
- 缩进使用 2 个空格，不使用制表符。
- 列宽限制：100。
- 左大括号前不换行。
- 右大括号和 `else` 之间不换行。
- 即使可选也使用大括号。
- `if`/`for`/`while` 等关键字后加空格，逗号后加空格。
- 左括号后和右括号前不加空格。
- 一元运算符与其操作数之间不加空格。其他所有运算符与每个操作数之间加一个空格。
- 换行规则基于 Google C++ 风格指南，并做了少量修改以兼容 Microsoft 的 C# 格式化工具：
    - 通常，续行缩进 4 个空格。
    - 带大括号的换行（例如列表初始化器、lambda、对象初始化器等）不计为续行。
    - 对于函数定义和调用，如果参数不能全部放在一行上，则应将它们拆分到多行，后续行与第一个参数对齐。如果没有足够的空间，参数可以改为放在后续行上并缩进 4 个空格。下面的代码示例说明了这一点。

## 示例

```csharp
using System;                                       // `using` 放在最顶部，在命名空间外部。

namespace MyNamespace {                             // 命名空间使用 PascalCase。
                                                    // 命名空间内缩进。
  public interface IMyInterface {                   // 接口以 'I' 开头。
    public int Calculate(float value, float exp);   // 方法使用 PascalCase，
                                                    // 逗号后加空格。
  }

  public enum MyEnum {                              // 枚举使用 PascalCase。
    Yes,                                            // 枚举值使用 PascalCase。
    No,
  }

  public class MyClass {                            // 类使用 PascalCase。
    public int Foo = 0;                             // 公共成员变量使用 PascalCase。
    public bool NoCounting = false;                 // 推荐使用字段初始化器。
    private class Results {
      public int NumNegativeResults = 0;
      public int NumPositiveResults = 0;
    }
    private Results _results;                       // 私有成员变量使用 _camelCase。
    public static int NumTimesCalled = 0;
    private const int _bar = 100;                   // const 不影响命名约定。
    private int[] _someTable = {                    // 容器初始化器使用 2 个空格缩进。
      2, 3, 4,
    }

    public MyClass() {
      _results = new Results {
        NumNegativeResults = 1,                     // 对象初始化器使用 2 个空格缩进。
        NumPositiveResults = 1,
      };
    }

    public int CalculateValue(int mulNumber) {      // 左大括号前不换行。
      var resultValue = Foo * mulNumber;            // 局部变量使用 camelCase。
      NumTimesCalled++;
      Foo += _bar;

      if (!NoCounting) {                            // 一元运算符后不加空格，
                                                    // 'if' 后加空格。
        if (resultValue < 0) {                      // 即使可选也使用大括号，
                                                    // 比较运算符周围加空格。
          _results.NumNegativeResults++;
        } else if (resultValue > 0) {               // 右大括号和 else 之间不换行。
          _results.NumPositiveResults++;
        }
      }

      return resultValue;
    }

    public void ExpressionBodies() {
      // 对于简单的 lambda，尽可能放在一行上，不需要括号或大括号。
      Func<int, int> increment = x => x + 1;

      // 右大括号与包含左大括号的行的第一个字符对齐。
      Func<int, int, long> difference1 = (x, y) => {
        long diff = (long)x - y;
        return diff >= 0 ? diff : -diff;
      };

      // 如果在续行换行后定义，则缩进整个函数体。
      Func<int, int, long> difference2 =
          (x, y) => {
            long diff = (long)x - y;
            return diff >= 0 ? diff : -diff;
          };

      // 内联 lambda 参数也遵循这些规则。如果参数组包含 lambda，
      // 建议在参数组前添加换行。
      CallWithDelegate(
          (x, y) => {
            long diff = (long)x - y;
            return diff >= 0 ? diff : -diff;
          });
    }

    void DoNothing() {}                             // 空代码块可以简洁书写。

    // 如果可能，通过将新行与第一个参数对齐来换行参数。
    void AVeryLongFunctionNameThatCausesLineWrappingProblems(int longArgumentName,
                                                             int p1, int p2) {}

    // 如果将参数行与第一个参数对齐不合适，或者难以阅读，
    // 则将所有参数放在新行上并缩进 4 个空格。
    void AnotherLongFunctionNameThatCausesLineWrappingProblems(
        int longArgumentName, int longArgumentName2, int longArgumentName3) {}

    void CallingLongFunctionName() {
      int veryLongArgumentName = 1234;
      int shortArg = 1;
      // 如果可能，通过将新行与第一个参数对齐来换行参数。
      AnotherLongFunctionNameThatCausesLineWrappingProblems(shortArg, shortArg,
                                                            veryLongArgumentName);
      // 如果将参数行与第一个参数对齐不合适，或者难以阅读，
      // 则将所有参数放在新行上并缩进 4 个空格。
      AnotherLongFunctionNameThatCausesLineWrappingProblems(
          veryLongArgumentName, veryLongArgumentName, veryLongArgumentName);
    }
  }
}
```
