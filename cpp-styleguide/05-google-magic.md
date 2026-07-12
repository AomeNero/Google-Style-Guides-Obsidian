---
title: "Google 特有功能"
category: "C++"
tags: [Google, Style Guide, C++, Google-Specific Magic]
---

# Google 特有功能

我们使用各种技巧和工具来使 C++ 代码更加健壮，以及我们使用 C++ 的各种方式可能与您在其他地方看到的不同。

## cpplint

使用 `cpplint.py` 检测风格错误。

`cpplint.py` 是一个读取源文件并识别许多风格错误的工具。它并不完美，既有误报也有漏报，但它仍然是一个有价值的工具。

有些项目有关于如何从项目工具运行 `cpplint.py` 的说明。如果您贡献的项目没有，您可以单独下载 `cpplint.py`。
