---
title: "命名规范"
category: "C++"
tags: [Google, Style Guide, C++, Naming]
---

# 命名规范

最重要的一致性规则是那些管理命名的规则。名称的风格立即告诉我们被命名的实体是什么类型：类型、变量、函数、常量、宏等，而无需我们搜索该实体的声明。我们大脑中的模式匹配引擎在很大程度上依赖于这些命名规则。

关于命名的风格规则相当随意，但我们认为一致性比个人偏好更重要，因此无论您是否觉得它们合理，规则就是规则。

就以下命名规则而言，"单词"是您在英语中不会在内部加空格写的东西。单词要么全部小写，单词之间用下划线分隔（"snake_case"），要么混合大小写，每个单词的首字母大写（"camelCase" 或 "PascalCase"）。

## 选择名称

给事物起一个能让新读者理解其目的或意图的名称，即使是不同团队的人。不要担心节省水平空间，因为让新读者立即理解您的代码要重要得多。

考虑名称将被使用的上下文。即使名称在远离使其可用的代码的地方使用，它也应该具有描述性。但是，名称不应通过重复当前上下文中存在的信息来分散读者的注意力。通常，这意味着描述性应与名称的可见范围成比例。在头文件中声明的自由函数可能应该提到头文件的库，而局部变量可能不应该解释它在哪个函数中。

尽量减少使用项目外的人可能不知道的缩写（尤其是首字母缩写词）。不要通过删除单词内的字母来缩写。使用缩写时，优先将其大写为单个"单词"，例如 `StartRpc()` 而不是 `StartRPC()`。根据经验，如果缩写列在维基百科中，那它可能是可以的。请注意，某些众所周知的缩写是可以的，例如 `i` 用于循环索引，`T` 用于模板参数。

您最频繁看到的名称与大多数名称不同；少量"词汇"名称被广泛重用，因此它们始终在上下文中。这些名称往往是短的甚至缩写的，它们的完整含义来自显式的长篇文档，而不仅仅是来自它们定义和名称中单词的注释。例如，`absl::Status` 在开发者指南中有专门的页面，记录其正确使用。您可能不会经常定义新的词汇名称，但如果您这样做，请获得额外的设计审查以确保所选名称在广泛使用时效果良好。

```cpp
class MyClass {
 public:
  int CountFooErrors(const std::vector<Foo>& foos) {
    int n = 0;  // 在有限的范围和上下文中含义清晰
    for (const auto& foo : foos) {
      ...
      ++n;
    }
    return n;
  }
  // 函数注释不需要解释这在失败时返回非 OK，
  // 因为这由 `absl::Status` 返回类型暗示，
  // 但它可能记录某些特定代码的行为。
  absl::Status DoSomethingImportant() {
    std::string fqdn = ...;  // 完全限定域名的知名缩写
    return absl::OkStatus();
  }
 private:
  const int kMaxAllowedConnections = ...;  // 在上下文中含义清晰
};
```

```cpp
class MyClass {
 public:
  int CountFooErrors(const std::vector<Foo>& foos) {
    int total_number_of_foo_errors = 0;  // 在有限的范围和上下文中过于冗长
    for (int foo_index = 0; foo_index < foos.size(); ++foo_index) {  // 使用惯用的 `i`
      ...
      ++total_number_of_foo_errors;
    }
    return total_number_of_foo_errors;
  }
  // 没有广泛教育的话，通用名称的返回类型不清楚。
  Result DoSomethingImportant() {
    int cstmr_id = ...;  // 删除了内部字母
  }
 private:
  const int kNum = ...;  // 在广泛范围内含义不清楚
};
```

## 文件名

文件名应全部小写，可以包含下划线（`_`）或短划线（`-`）。遵循您的项目使用的约定。如果没有一致的本地模式可遵循，优先使用 `_`。

可接受的文件名示例：

- `my_useful_class.cc`
- `my-useful-class.cc`
- `myusefulclass.cc`
- `myusefulclass_test.cc`

C++ 文件应具有 `.cc` 文件扩展名，头文件应具有 `.h` 扩展名。依赖于在特定点文本包含的文件应以 `.inc` 结尾。

不要使用 `/usr/include` 中已存在的文件名，例如 `db.h`。

通常，使您的文件名非常具体。例如，使用 `http_server_logs.h` 而不是 `logs.h`。一个非常常见的情况是有一对文件，例如 `foo_bar.h` 和 `foo_bar.cc`，定义一个名为 `FooBar` 的类。

## 类型名

类型名以大写字母开头，每个新单词都有大写字母，没有下划线：`MyExcitingClass`、`MyExcitingEnum`。

所有类型的名称——类、结构体、类型别名、枚举和类型模板参数——具有相同的命名约定。类型名应以大写字母开头，每个新单词都有大写字母。没有下划线。例如：

```cpp
// 类和结构体
class UrlTable { ...
class UrlTableTester { ...
struct UrlTableProperties { ...

// typedefs
typedef hash_map<UrlTableProperties*, std::string> PropertiesMap;

// using 别名
using PropertiesMap = hash_map<UrlTableProperties*, std::string>;

// 枚举
enum class UrlTableError { ...
```

## 概念名

概念名遵循与类型名相同的规则。

## 变量名

变量（包括函数参数）和数据成员的名称使用 `snake_case`（全部小写，单词之间用下划线分隔）。类（但不是结构体）的数据成员另外有尾部下划线。例如：`a_local_variable`、`a_struct_data_member`、`a_class_data_member_`。

### 普通变量名

例如：

```cpp
std::string table_name;  // OK - snake_case。
```

```cpp
std::string tableName;   // 差 - 混合大小写。
```

### 类数据成员

类的数据成员，包括静态和非静态，命名方式与普通非成员变量相同，但有尾部下划线。例外是静态常量类成员，应遵循命名常量的规则。

```cpp
class TableInfo {
 public:
  ...
  static const int kTableVersion = 3;  // OK - 常量命名。
  ...
 private:
  std::string table_name_;             // OK - 末尾有下划线。
  static Pool<TableInfo>* absl_nullable pool_;       // OK。
};
```

### 结构体数据成员

结构体的数据成员，包括静态和非静态，命名方式与普通非成员变量相同。它们没有类数据成员的尾部下划线。

```cpp
struct UrlTableProperties {
  std::string name;
  int num_entries;
  static Pool<UrlTableProperties>* absl_nullable pool;
};
```

有关何时使用结构体与类的讨论，请参阅结构体与类。

## 常量名

声明为 `constexpr` 或 `const` 且值在程序持续期间固定的变量，以"k"开头，后跟混合大小写。在大写不能用于分隔的罕见情况下，可以使用下划线作为分隔符。例如：

```cpp
const int kDaysInAWeek = 7;
const int kAndroid8_0_0 = 24;  // Android 8.0.0
```

所有具有静态存储持续时间的此类变量（即静态变量和全局变量）都应以此方式命名，包括那些是静态常量类数据成员的变量以及模板中模板的不同实例化可能具有不同值的变量。对于其他存储类的变量（例如自动变量），此约定是可选的；否则适用通常的变量命名规则。例如：

```cpp
void ComputeFoo(absl::string_view suffix) {
  // 以下两种都可以接受。
  const absl::string_view kPrefix = "prefix";
  const absl::string_view prefix = "prefix";
  ...
}
```

```cpp
void ComputeFoo(absl::string_view suffix) {
  // 差 - ComputeFoo 的不同调用给 kCombined 不同的值。
  const std::string kCombined = absl::StrCat(kPrefix, suffix);
  ...
}
```

## 函数名

通常，函数遵循 PascalCase：以大写字母开头，每个新单词都有大写字母。

```cpp
AddTableEntry()
DeleteUrl()
OpenFileOrDie()
```

相同的命名规则适用于作为 API 一部分公开且旨在看起来像函数的类和命名空间范围常量，因为它们是对象而不是函数这一事实是不重要的实现细节。

访问器和修改器（get 和 set 函数）可以像变量一样命名，使用 `snake_case`。这些通常对应于实际的成员变量，但这不是必需的。例如，`int count()` 和 `void set_count(int count)`。

## 命名空间名

命名空间名使用 `snake_case`（全部小写，单词之间用下划线分隔）。

为命名空间选择名称时，请注意在命名空间外部的头文件中使用时必须完全限定，因为未限定的别名通常是被禁止的。

顶级命名空间必须是全局唯一和可识别的，因此每个命名空间应由单个项目或团队拥有，名称基于该项目或团队的名称。通常，命名空间中的所有代码应在一个或多个与命名空间同名的目录下。

嵌套命名空间应避免使用知名顶级命名空间的名称，特别是 `std` 和 `absl`，因为在 C++ 中，嵌套命名空间不能防止与其他命名空间中的名称冲突。

## 枚举器名

枚举器（对于有作用域和无作用域枚举）应像常量一样命名，而不是像宏一样命名。即，使用 `kEnumName` 而不是 `ENUM_NAME`。

```cpp
enum class UrlTableError {
  kOk = 0,
  kOutOfMemory,
  kMalformedInput,
};
```

```cpp
enum class AlternateUrlTableError {
  OK = 0,
  OUT_OF_MEMORY = 1,
  MALFORMED_INPUT = 2,
};
```

直到 2009 年 1 月，风格是像宏一样命名枚举值。这导致了枚举值和宏之间的名称冲突问题。因此，更改为优先使用常量风格命名。新代码应使用常量风格命名。

## 模板参数名

模板参数应遵循其类别的命名风格：类型模板参数应遵循类型命名规则，非类型模板参数应遵循变量或常量命名规则。

## 宏名

您不是真的要定义宏，是吗？如果您这样做，它们是这样的：`MY_MACRO_THAT_SCARES_SMALL_CHILDREN_AND_ADULTS_ALIKE`。

请参阅宏的描述；通常不应使用宏。但是，如果绝对需要，则应使用全大写和下划线命名，并带有项目特定前缀。

```cpp
#define MYPROJECT_ROUND(x) ...
```

## 别名

别名的名称遵循与任何其他新名称相同的原则，应用于定义别名的上下文，而不是原始名称出现的上下文。

## 命名规则的例外

如果您命名的东西类似于现有的 C 或 C++ 实体（或通过互操作的 Rust 实体），那么您可以遵循现有的命名约定方案。

- `bigopen()` - 函数名，遵循 `open()` 的形式
- `uint` - `typedef`
- `bigpos` - `struct` 或 `class`，遵循 `pos` 的形式
- `sparse_hash_map` - 类 STL 实体；遵循 STL 命名约定
- `LONGLONG_MAX` - 常量，如 `INT_MAX`
