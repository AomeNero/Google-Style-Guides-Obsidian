---
title: "格式化"
category: "C++"
tags: [Google, Style Guide, C++, Formatting]
---

# 格式化

编码风格和格式化相当随意，但如果每个人都使用相同的风格，项目会更容易遵循。个人可能不同意格式化规则的每个方面，有些规则可能需要一些时间来适应，但重要的是所有项目贡献者都遵循风格规则，以便他们都能轻松阅读和理解彼此的代码。

为了帮助您正确格式化代码，我们创建了一个 emacs 设置文件。

## 行长度

代码中的每行文本最多应为 80 个字符。

我们认识到这条规则是有争议的，但已有如此多的现有代码遵循它，我们认为一致性很重要。

支持此规则的人认为强迫他们调整窗口大小是粗鲁的，而且不需要更长的任何东西。有些人习惯并排拥有多个代码窗口，因此无论如何都没有空间加宽他们的窗口。人们假设特定的最大窗口宽度来设置他们的工作环境，而 80 列一直是传统标准。为什么要改变它呢？

支持改变的人认为更宽的行可以使代码更具可读性。80 列限制是 1960 年代大型机的顽固遗留；现代设备有宽屏幕，可以轻松显示更长的行。

80 个字符是最大值。

如果行是以下情况，则可以超过 80 个字符：

- 注释行，如果不损害可读性、剪切粘贴的便利性或自动链接则无法拆分——例如，如果行包含超过 80 个字符的示例命令或字面 URL。
- 无法轻松在 80 列处换行的字符串字面量。这可能是因为它包含 URI 或其他语义关键部分，或者因为字面量包含嵌入式语言，或者因为它是换行符很重要的多行字面量，例如帮助消息。在这些情况下，拆分字面量会降低可读性、可搜索性、点击链接的能力等。除测试代码外，此类字面量应出现在命名空间范围内靠近文件顶部的位置。如果像 Clang-Format 这样的工具无法识别不可拆分的内容，请在必要时在内容周围禁用该工具。
- include 语句。
- 头文件保护宏。
- using 声明。

## 非 ASCII 字符

非 ASCII 字符应该很少，并且必须使用 UTF-8 格式。

您不应该在源代码中硬编码面向用户的文本，即使是英文，因此使用非 ASCII 字符应该很少。但是，在某些情况下，在代码中包含此类单词是合适的。例如，如果您的代码解析来自外部来源的数据文件，则将这些数据文件中使用的非 ASCII 字符串硬编码为分隔符可能是合适的。更常见的是，单元测试代码（不需要本地化）可能包含非 ASCII 字符串。在这种情况下，您应该使用 UTF-8，因为这是大多数能够处理不仅仅是 ASCII 的工具理解的编码。

十六进制编码也可以，在提高可读性的地方鼓励使用——例如，`"\xEF\xBB\xBF"`，或者更简单地说，`"﻿"`，是 Unicode 零宽度不换行空格字符，如果以纯 UTF-8 包含在源代码中，它将是不可见的。

如果可能，避免使用 `u8` 前缀。从 C++20 开始，它与 C++17 有显著不同的语义，产生 `char8_t` 数组而不是 `char`，并且在 C++23 中会再次更改。

您不应该使用 `char16_t` 和 `char32_t` 字符类型，因为它们用于非 UTF-8 文本。出于类似原因，您也不应该使用 `wchar_t`（除非您编写与 Windows API 交互的代码，该 API 广泛使用 `wchar_t`）。

## 空格与制表符

仅使用空格，每次缩进 2 个空格。

我们使用空格进行缩进。不要在代码中使用制表符。您应该将编辑器设置为在按 Tab 键时发出空格。

## 函数声明和定义

返回类型与函数名在同一行，参数在同一行（如果它们适合）。将不适合单行的参数列表换行，就像在函数调用中换行参数一样。

函数如下所示：

```cpp
ReturnType ClassName::FunctionName(Type par_name1, Type par_name2) {
  DoSomething();
  ...
}
```

如果您有太多文本无法放在一行上：

```cpp
ReturnType ClassName::ReallyLongFunctionName(Type par_name1, Type par_name2,
                                             Type par_name3) {
  DoSomething();
  ...
}
```

或者如果您甚至无法容纳第一个参数：

```cpp
ReturnType LongClassName::ReallyReallyReallyLongFunctionName(
    Type par_name1,  // 4 空格缩进
    Type par_name2,
    Type par_name3) {
  DoSomething();  // 2 空格缩进
  ...
}
```

需要注意的几点：

- 选择好的参数名称。
- 仅当参数在函数定义中未使用时，才可以省略参数名称。
- 如果您无法将返回类型和函数名放在一行上，请在它们之间换行。
- 如果您在函数声明或定义的返回类型后换行，请不要缩进。
- 开括号始终与函数名在同一行。
- 函数名和开括号之间永远没有空格。
- 括号和参数之间永远没有空格。
- 开花括号始终在函数声明的最后一行末尾，而不是下一行的开头。
- 闭花括号要么在最后一行单独一行，要么与开花括号在同一行。
- 闭括号和开花括号之间应该有一个空格。
- 如果可能，所有参数应该对齐。
- 默认缩进为 2 个空格。
- 换行的参数有 4 个空格的缩进。

从上下文明显的未使用参数可以省略名称：

```cpp
class Foo {
 public:
  Foo(const Foo&) = delete;
  Foo& operator=(const Foo&) = delete;
};
```

可能不明显的未使用参数应在函数定义中注释掉变量名：

```cpp
class Shape {
 public:
  virtual void Rotate(double radians) = 0;
};

class Circle : public Shape {
 public:
  void Rotate(double radians) override;
};

void Circle::Rotate(double /*radians*/) {}
```

```cpp
// 差 - 如果有人稍后想实现，不清楚变量的含义。
void Circle::Rotate(double) {}
```

属性和展开为属性的宏出现在函数声明或定义的最开头，在返回类型之前：

```cpp
ABSL_ATTRIBUTE_NOINLINE void ExpensiveFunction();
[[nodiscard]] bool IsOk();
```

## Lambda 表达式

像任何其他函数一样格式化参数和主体，像其他逗号分隔的列表一样格式化捕获列表。

对于按引用捕获，不要在 `&` 和变量名之间留空格。

```cpp
int x = 0;
auto x_plus_n = [&x](int n) -> int { return x + n; }
```

短 lambda 可以作为函数参数内联编写。

```cpp
absl::flat_hash_set<int> to_remove = {7, 8, 9};
std::vector<int> digits = {3, 9, 1, 8, 4, 7, 1};
digits.erase(std::remove_if(digits.begin(), digits.end(), [&to_remove](int i) {
               return to_remove.contains(i);
             }),
             digits.end());
```

## 浮点字面量

浮点字面量应始终有一个基数点，两边都有数字，即使它们使用指数表示法。如果所有浮点字面量都采用这种熟悉的形式，可读性会提高，因为这有助于确保它们不会被误认为是整数字面量，并且指数表示法的 `E`/`e` 不会被误认为是十六进制数字。用整数字面量初始化浮点变量是可以的（假设变量类型可以精确表示该整数），但请注意，指数表示法中的数字永远不是整数字面量。

```cpp
float f = 1.f;
long double ld = -.5L;
double d = 1248e6;
```

```cpp
float f = 1.0f;
float f2 = 1.0;  // 也可以
float f3 = 1;    // 也可以
long double ld = -0.5L;
double d = 1248.0e6;
```

## 函数调用

要么将调用全部写在一行上，要么在括号处换行参数，要么在新行上开始参数并缩进四个空格，然后在该 4 空格缩进处继续。在没有其他考虑的情况下，使用最少的行数，包括在适当时将多个参数放在每行上。

函数调用具有以下格式：

```cpp
bool result = DoSomething(argument1, argument2, argument3);
```

如果参数不能全部放在一行上，它们应该被分成多行，每个后续行与第一个参数对齐。不要在开括号后或闭括号前添加空格：

```cpp
bool result = DoSomething(averyveryveryverylongargument1,
                          argument2, argument3);
```

参数可以选择全部放在后续行上，缩进四个空格：

```cpp
if (...) {
  ...
  ...
  if (...) {
    bool result = DoSomething(
        argument1, argument2,  // 4 空格缩进
        argument3, argument4);
    ...
  }
}
```

将多个参数放在一行上以减少调用函数所需的行数，除非存在特定的可读性问题。有些人发现严格每行一个参数的格式更具可读性，并简化了参数的编辑。但是，我们优先考虑读者而不是编辑参数的便利性，大多数可读性问题最好用以下技术解决。

如果由于某些参数组成的表达式的复杂性或混淆性质，将多个参数放在一行上会降低可读性，请尝试创建变量，用描述性名称捕获这些参数：

```cpp
int my_heuristic = scores[x] * y + bases[x];
bool result = DoSomething(my_heuristic, x, y, z);
```

或者将令人困惑的参数放在自己的行上，带有解释性注释：

```cpp
bool result = DoSomething(scores[x] * y + bases[x],  // 分数启发式。
                          x, y, z);
```

如果仍然存在一个参数在自己的行上明显更具可读性的情况，那么就把它放在自己的行上。决定应该针对使更具可读性的特定参数，而不是一般策略。

有时参数形成对可读性很重要的结构。在这些情况下，请随意根据该结构格式化参数：

```cpp
// 用 3x3 矩阵变换小部件。
my_widget.Transform(x1, x2, x3,
                    y1, y2, y3,
                    z1, z2, z3);
```

## 花括号初始化列表格式

像格式化函数调用一样格式化花括号初始化列表。

如果花括号列表跟在名称后面（例如类型或变量名），请将 `{}` 格式化为具有该名称的函数调用的括号。如果没有名称，则假设零长度名称。

```cpp
// 单行花括号初始化列表的示例。
return {foo, bar};
functioncall({foo, bar});
std::pair<int, int> p{foo, bar};

// 当您必须换行时。
SomeFunction(
    {"assume a zero-length name before {"},
    some_other_function_parameter);
SomeType variable{
    some, other, values,
    {"assume a zero-length name before {"},
    SomeOtherType{
        "Very long string requiring the surrounding breaks.",
        some, other, values},
    SomeOtherType{"Slightly shorter string",
                  some, other, values}};
SomeType variable{
    "This is too long to fit all in one line"};
MyType m = {  // 这里，您也可以在 { 前换行。
    superlongvariablename1,
    superlongvariablename2,
    {short, interior, list},
    {interiorwrappinglist,
     interiorwrappinglist2}};
```

## 循环和分支语句

在高层次上，循环或分支语句由以下组件组成：

- 一个或多个语句关键字（例如 `if`、`else`、`switch`、`while`、`do` 或 `for`）。
- 一个条件或迭代说明符，在括号内。
- 一个或多个受控语句，或受控语句块。

对于这些语句：

- 语句的组件应由单个空格（不是换行符）分隔。
- 在条件或迭代说明符内，在每个分号和下一个标记之间放一个空格（或换行符），除非标记是右括号或另一个分号。
- 在条件或迭代说明符内，不要在开括号后或闭括号前放空格。
- 将任何受控语句放在块内（即使用花括号）。
- 在受控块内，在开花括号后立即放一个换行符，在闭花括号前立即放一个换行符。

```cpp
if (condition) {                   // 好 - 括号内没有空格，花括号前有空格。
  DoOneThing();                    // 好 - 2 空格缩进。
  DoAnotherThing();
} else if (int a = f(); a != 3) {  // 好 - 闭花括号在新行，else 在同一行。
  DoAThirdThing(a);
} else {
  DoNothing();
}

// 好 - 相同的规则适用于循环。
while (condition) {
  RepeatAThing();
}

// 好 - 相同的规则适用于循环。
do {
  RepeatAThing();
} while (condition);

// 好 - 相同的规则适用于循环。
for (int i = 0; i < 10; ++i) {
  RepeatAThing();
}
```

```cpp
if(condition) {}                   // 差 - `if` 后缺少空格。
else if ( condition ) {}           // 差 - 括号和条件之间有空格。
else if (condition){}              // 差 - `{` 前缺少空格。
else if(condition){}               // 差 - 缺少多个空格。

for (int a = f();a == 10) {}       // 差 - 分号后缺少空格。

// 差 - `if ... else` 语句没有到处使用花括号。
if (condition)
  foo;
else {
  bar;
}

// 差 - `if` 语句太长，不能省略花括号。
if (condition)
  // 注释
  DoSomething();

// 差 - `if` 语句太长，不能省略花括号。
if (condition1 &&
    condition2)
  DoSomething();
```

由于历史原因，我们允许但不鼓励对上述规则的一个例外：如果结果整个语句出现在单行上（在这种情况下，右括号和受控语句之间有空格）或两行上（在这种情况下，右括号后有换行符且没有花括号），则可以省略受控语句的花括号或花括号内的换行符。

```cpp
// OK - 适合一行。
if (x == kFoo) { return new Foo(); }

// OK - 在这种情况下花括号是可选的。
if (x == kFoo) return new Foo();

// OK - 条件适合一行，主体适合另一行。
if (x == kBar)
  Bar(arg1, arg2, arg3);
```

此例外不适用于多关键字语句，如 `if ... else` 或 `do ... while`。

```cpp
// 差 - `if ... else` 语句缺少花括号。
if (x) DoThis();
else DoThat();

// 差 - `do ... while` 语句缺少花括号。
do DoThis();
while (x);
```

仅当语句简短时才使用此风格，并考虑具有复杂条件或受控语句的循环和分支语句使用花括号可能更具可读性。有些项目始终要求花括号。

`switch` 语句中的 `case` 块可以有花括号也可以没有，取决于您的偏好。如果您确实包含花括号，它们应放置如下所示。

```cpp
switch (var) {
  case 0: {  // 2 空格缩进
    Foo();   // 4 空格缩进
    break;
  }
  default: {
    Bar();
  }
}
```

空循环体应使用空花括号对或不带花括号的 `continue`，而不是单个分号。

```cpp
while (condition) {}  // 好 - `{}` 表示没有逻辑。
while (condition) {
  // 注释也可以
}
while (condition) continue;  // 好 - `continue` 表示没有逻辑。
```

```cpp
while (condition);  // 差 - 看起来像 `do-while` 循环的一部分。
```

## 指针和引用表达式与类型

句点或箭头周围没有空格。指针运算符没有尾随空格。

以下是正确格式化的指针和引用表达式示例：

```cpp
x = *p;
p = &x;
x = r.y;
x = r->y;
```

请注意：

- 访问成员时，句点或箭头周围没有空格。
- 指针运算符在 `*` 或 `&` 后没有空格。

引用指针或引用（变量声明或定义、参数、返回类型、模板参数等）时，不得在星号/安培号前放置空格。使用空格将类型与声明的名称（如果存在）分隔开。

```cpp
// 这些都很好。
char* c;
const std::string& str;
int* GetPointer();
std::vector<char*>  // 注意 * 和 > 之间没有空格
```

允许（虽然不常见）在同一声明中声明多个变量，但如果其中任何一个有指针或引用修饰符，则不允许。此类声明容易被误读。

```cpp
// 如果有助于可读性则可以。
int x, y;
```

```cpp
int x, *y;  // 不允许多个声明中没有 & 或 *
int *x, *y;  // 不允许多个声明中没有 & 或 *
int *x;  // 不允许 & 或 * 必须在空格左边
char * c;  // 差 - * 两边都有空格
const std::string & str;  // 差 - & 两边都有空格
```

## 布尔表达式

当您有超过标准行长度的布尔表达式时，请保持拆分行的方式一致。

在此示例中，逻辑 AND 运算符始终在行末：

```cpp
if (this_one_thing > this_other_thing &&
    a_third_thing == a_fourth_thing &&
    yet_another && last_one) {
  ...
}
```

请注意，当代码在此示例中换行时，两个 `&&` 逻辑 AND 运算符都在行末。这在 Google 代码中更常见，尽管将所有运算符换行到行首也是允许的。可以明智地插入额外的括号，因为如果使用得当，它们对提高可读性非常有帮助，但要小心过度使用。另请注意，您应该始终使用标点运算符，如 `&&` 和 `~`，而不是单词运算符，如 `and` 和 `compl`。

## 返回值

不要不必要地用括号包围 `return` 表达式。

仅在 `x = expr;` 中使用括号的地方才在 `return expr;` 中使用括号。

```cpp
return result;                  // 简单情况下没有括号。
// 括号可以使复杂表达式更具可读性。
return (some_long_condition &&
        another_condition);
```

```cpp
return (value);                // 您不会写 var = (value);
return(result);                // return 不是函数！
```

## 变量和数组初始化

您可以在 `=`、`()` 和 `{}` 之间选择；以下都是正确的：

```cpp
int x = 3;
int x(3);
int x{3};
std::string name = "Some Name";
std::string name("Some Name");
std::string name{"Some Name"};
```

在具有 `std::initializer_list` 构造函数的类型上使用花括号初始化列表 `{...}` 时要小心。非空花括号初始化列表会尽可能优先使用 `std::initializer_list` 构造函数。请注意，空花括号 `{}` 是特殊的，如果可用，将调用默认构造函数。要强制使用非 `std::initializer_list` 构造函数，请使用括号而不是花括号。

```cpp
std::vector<int> v(100, 1);  // 包含 100 个项目的向量：全部为 1。
std::vector<int> v{100, 1};  // 包含 2 个项目的向量：100 和 1。
```

此外，花括号形式可以防止整数类型的缩窄。这可以防止某些类型的编程错误。

```cpp
int pi(3.14);  // OK -- pi == 3。
int pi{3.14};  // 编译错误：缩窄转换。
```

## 预处理器指令

开始预处理器指令的井号应始终在行首。

即使预处理器指令在缩进代码的主体内，指令也应从行首开始。

```cpp
// 好 - 指令在行首
  if (lopsided_score) {
#if DISASTER_PENDING      // 正确 -- 从行首开始
    DropEverything();
# if NOTIFY               // OK 但不是必需的 - # 后有空格
    NotifyClient();
# endif
#endif
    BackToNormal();
  }
```

```cpp
// 差 - 缩进的指令
  if (lopsided_score) {
    #if DISASTER_PENDING  // 错误！ "#if" 应该在行首
    DropEverything();
    #endif                // 错误！ 不要缩进 "#endif"
    BackToNormal();
  }
```

## 类格式

按 `public`、`protected` 和 `private` 顺序排列的部分，每个部分缩进一个空格。

类定义的基本格式（缺少注释，请参阅类注释了解需要什么注释）是：

```cpp
class MyClass : public OtherClass {
 public:      // 注意 1 个空格的缩进！
  MyClass();  // 常规 2 空格缩进。
  explicit MyClass(int var);
  MyClass(const MyClass& other);
  MyClass& operator=(const MyClass& other);
  ~MyClass() {}

  void SomeFunction();
  void SomeFunctionThatDoesNothing() {}

  void set_some_var(int var) { some_var_ = var; }
  int some_var() const { return some_var_; }

 private:
  bool SomeInternalFunction();

  int some_var_;
  int some_other_var_;
};
```

注意事项：

- 任何基类名称应与子类名称在同一行，受 80 列限制约束。
- `public:`、`protected:` 和 `private:` 关键字应缩进一个空格。
- 除第一个实例外，这些关键字前应有空行。此规则在小类中是可选的。
- 这些关键字后不要留空行。
- `public` 部分应放在第一位，然后是 `protected`，最后是 `private` 部分。
- 有关每个部分内声明排序的规则，请参阅声明顺序。

## 构造函数初始化列表

构造函数初始化列表可以全部在一行上，也可以后续行缩进四个空格。

初始化列表的可接受格式是：

```cpp
// 当所有内容适合一行时：
MyClass::MyClass(int var) : some_var_(var) {
  DoSomething();
}

// 如果签名和初始化列表不全在一行上，
// 您必须在冒号前换行并缩进 4 个空格：
MyClass::MyClass(int var)
    : some_var_(var), some_other_var_(var + 1) {
  DoSomething();
}

// 当列表跨多行时，将每个成员放在自己的行上
// 并对齐它们：
MyClass::MyClass(int var)
    : some_var_(var),             // 4 空格缩进
      some_other_var_(var + 1) {  // 对齐
  DoSomething();
}

// 与任何其他代码块一样，如果适合，闭花括号可以
// 与开花括号在同一行。
MyClass::MyClass(int var)
    : some_var_(var) {}
```

## 命名空间格式

命名空间的内容不缩进。

命名空间不会添加额外的缩进级别。例如，使用：

```cpp
namespace {

void foo() {  // 正确。命名空间内没有额外缩进。
  ...
}

}  // namespace
```

不要在命名空间内缩进：

```cpp
namespace {

  // 错误！不应该缩进。
  void foo() {
    ...
  }

}  // namespace
```

## 水平空白

水平空白的使用取决于位置。永远不要在行尾放置尾随空白。

### 通用

```cpp
int i = 0;  // 行尾注释前有两个空格。

void f(bool b) {  // 开花括号前应始终有一个空格。
  ...
int i = 0;  // 分号前通常没有空格。
// 花括号初始化列表中花括号内的空格是可选的。如果您使用它们，
// 请在两边都放上！
int x[] = { 0 };
int x[] = {0};

// 继承和初始化列表中冒号周围的空格。
class Foo : public Bar {
 public:
  // 对于内联函数实现，在花括号和实现本身之间放空格。
  Foo(int b) : Bar(), baz_(b) {}  // 空花括号内没有空格。
  void Reset() { baz_ = 0; }  // 花括号与实现之间的空格。
  ...
```

添加尾随空白可能会导致编辑同一文件的其他人在合并时产生额外工作，删除现有尾随空白也是如此。所以，不要引入尾随空白。如果您已经在更改该行，请删除它，或者在单独的清理操作中执行（最好在没有其他人在该文件上工作时）。

### 循环和条件

```cpp
if (b) {          // 条件和循环中关键字后的空格。
} else {          // else 周围的空格。
}
while (test) {}   // 括号内通常没有空格。
switch (i) {
for (int i = 0; i < 5; ++i) {
// 循环和条件在括号内可以有空格，但这很少见。保持一致。
switch ( i ) {
if ( test ) {
for ( int i = 0; i < 5; ++i ) {
// for 循环在分号后始终有一个空格。它们在分号前可以有空格，但这很少见。
for ( ; i < 5 ; ++i) {
  ...

// 基于范围的 for 循环在冒号前后始终有一个空格。
for (auto x : counts) {
  ...
}
switch (i) {
  case 1:         // switch case 中冒号前没有空格。
    ...
  case 2: break;  // 如果冒号后有代码，使用空格。
```

### 运算符

```cpp
// 赋值运算符周围始终有空格。
x = 0;

// 其他二元运算符周围通常有空格，但在因子周围
// 删除空格是可以的。括号内部不应有填充。
v = w * x + y / z;
v = w*x + y/z;
v = w * (x + z);

// 一元运算符与其参数之间没有空格。
x = -5;
++x;
if (x && !y)
  ...
```

### 模板和强制转换

```cpp
// 尖括号（< 和 >）内、< 前或强制转换中 >(
// 之间没有空格
std::vector<std::string> x;
y = static_cast<char*>(x);

// 类型和指针之间没有空格。
std::vector<char*> x;
```

## 垂直空白

谨慎使用垂直空白；不必要的空行会使查看整体代码结构变得更加困难。仅在空行有助于读者理解结构的地方使用空行。

不要在缩进已经提供清晰划分的地方添加空行，例如代码块的开头或结尾。使用空行将代码分成紧密相关的块，类似于散文中的段落分隔。在语句或声明内，通常仅插入换行符以保持在行长度限制内，或将注释仅附加到内容的一部分。

## 规则的例外

上述编码约定是强制性的。然而，像所有好的规则一样，这些有时有例外，我们在这里讨论。

### 现有不合规代码

在处理不符合此风格指南的代码时，您可以偏离规则。

如果您发现自己修改的代码是按照本风格指南以外的规范编写的，您可能需要偏离规则以保持与您正在修改的代码的一致性。

### Windows 代码

如果您正在编写在 Windows 上运行的代码，您可能可以遵守本指南中的大部分规则。但是，Windows 代码有一些需要注意的例外。

我们不赞成使用许多 Windows 特定的扩展，例如定义 `DWORD` 和 `HANDLE` 等基本类型的 `typedef`、使用 `__declspec` 进行属性规范以及使用 `#pragma` 进行一次性防御。除非在 Windows 编程中不可避免，否则应避免使用它们。但是，Windows 类型和 API 的使用是可以接受的。您可以使用 Windows 特定的宏来创建和销毁 COM 对象，例如 `CComPtr`。但是，使用 COM API 时请谨慎，并确保遵循 COM 规则。

不要使用 `#pragma hdrstop`，因为它不是所有编译器都支持的。

不要使用标准 C/C++ 库中不可用的函数或宏。如果必须使用 Windows 特定的函数，请将它们包装在一个可以从代码的其余部分轻松替换的层中。
