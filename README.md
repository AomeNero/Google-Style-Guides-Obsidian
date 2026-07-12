---
title: Google 开源风格指南 - 中文版
description: Google 开源项目风格指南的中文翻译笔记库，可直接导入 Obsidian 使用
tags:
  - Google
  - StyleGuide
  - Index
  - Obsidian
created: 2026-07-13
---

# Google 开源风格指南 - 中文版

> 本笔记库是 [Google Style Guide](https://google.github.io/styleguide/) 的中文翻译版本，专为 Obsidian 设计，支持双向链接和图谱视图。

## 📖 语言指南导航

| 语言 | 导航链接 | 说明 |
|------|----------|------|
| **C++** | [[cpp-styleguide/00-navigation目录\|C++ 风格指南]] | Google C++ 编码规范 |
| **Java** | [[java-styleguide/00-navigation目录\|Java 风格指南]] | Google Java 编码规范 |
| **Python** | [[python-styleguide/00-navigation目录\|Python 风格指南]] | Google Python 编码规范 |
| **JavaScript** | [[javascript-styleguide/00-navigation目录\|JavaScript 风格指南]] | Google JavaScript 编码规范 |
| **TypeScript** | [[typescript-styleguide/00-navigation目录\|TypeScript 风格指南]] | Google TypeScript 编码规范 |
| **Go** | [[go-styleguide/00-navigation目录\|Go 风格指南]] | Google Go 编码规范 |
| **Shell** | [[shell-styleguide/00-navigation目录\|Shell 风格指南]] | Google Shell 编码规范 |
| **Objective-C** | [[objc-styleguide/00-navigation目录\|Objective-C 风格指南]] | Google Objective-C 编码规范 |
| **C#** | [[csharp-styleguide/00-navigation目录\|C# 风格指南]] | Google C# 编码规范 |
| **R** | [[r-styleguide/00-navigation目录\|R 风格指南]] | Google R 编码规范 |
| **HTML/CSS** | [[htmlcss-styleguide/00-navigation目录\|HTML/CSS 风格指南]] | Google HTML/CSS 编码规范 |
| **AngularJS** | [[angularjs-styleguide/00-navigation目录\|AngularJS 风格指南]] | Google AngularJS 编码规范 |
| **文档** | [[doc-styleguide/00-navigation目录\|文档编写指南]] | Google 技术文档编写规范 |

## 📊 翻译统计

| 语言 | 文件数 | 说明 |
|------|--------|------|
| C++ | 10 | 头文件、作用域、类、函数、命名、格式化等 |
| Python | 43 | 语言规则、风格规则、类型注解等 |
| Java | 8 | 源文件结构、格式化、命名、Javadoc 等 |
| JavaScript | 10 | 源文件结构、语言特性、JSDoc 等 |
| TypeScript | 14 | 类型系统、类与函数、装饰器等 |
| Go | 28 | 核心指南、风格决策、最佳实践 |
| Shell | 10 | 文件规范、格式化、命名规范等 |
| Objective-C | 12 | Cocoa 特性、OC++、格式化等 |
| C# | 3 | 格式化、编码规范 |
| R | 2 | R 风格指南 |
| HTML/CSS | 6 | 通用规范、HTML 规范、CSS 规范 |
| AngularJS | 2 | AngularJS 风格指南 |
| 文档指南 | 6 | 理念、风格、README 指南、最佳实践 |
| **总计** | **154** | **约 946 KB** |

## 📁 目录结构

```
Google-Style-Guides-Obsidian/
├── README.md                              # 本文件 - 总索引
├── cpp-styleguide/                        # C++ 风格指南
│   ├── 00-navigation目录.md               # 本地导航
│   ├── 01-header-files头文件.md
│   ├── 02-scoping作用域.md
│   ├── 03-classes类.md
│   └── ...                                # 共 10 个文件
├── python-styleguide/                     # Python 风格指南 (43 文件)
│   ├── 00-navigation目录.md
│   ├── 02a-lint代码检查.md
│   ├── 02b-imports导入.md
│   └── ...
├── java-styleguide/                       # Java 风格指南 (8 文件)
├── javascript-styleguide/                 # JavaScript 风格指南 (10 文件)
├── typescript-styleguide/                 # TypeScript 风格指南 (14 文件)
├── go-styleguide/                         # Go 风格指南 (28 文件)
│   ├── guide/                             # 核心指南
│   ├── decisions/                         # 风格决策
│   └── best-practices/                    # 最佳实践
├── shell-styleguide/                      # Shell 风格指南 (10 文件)
├── objc-styleguide/                       # Objective-C 风格指南 (12 文件)
├── csharp-styleguide/                     # C# 风格指南 (3 文件)
├── r-styleguide/                          # R 风格指南 (2 文件)
├── htmlcss-styleguide/                    # HTML/CSS 风格指南 (6 文件)
├── angularjs-styleguide/                  # AngularJS 风格指南 (2 文件)
└── doc-styleguide/                        # 文档编写指南 (6 文件)
```

## 🏷️ 标签说明

| 标签 | 用途 |
|------|------|
| `Google` | Google 来源 |
| `Style Guide` | 风格指南 |
| `Navigation` | 导航文件 |
| 各语言名 | 如 `C++`、`Python` 等 |
| 主题标签 | 如 `Naming`、`Formatting`、`Comments` 等 |

## 🔗 使用方法

1. **克隆仓库**
   ```bash
   git clone https://github.com/AomeNero/Google-Style-Guides-Obsidian.git
   ```

2. **用 Obsidian 打开**
   - 打开 Obsidian → 打开另一个库 → 选择克隆的文件夹

3. **开始浏览**
   - 从本文件点击链接跳转到各语言指南
   - 使用 Obsidian 图谱视图查看各指南间的关联
   - 利用标签系统进行跨语言主题检索

## 📝 翻译说明

- 本翻译基于 Google 官方开源风格指南
- 专业术语尽量保留英文原词
- 代码示例保留原样，注释翻译为中文
- 长文档按逻辑章节拆分，便于阅读和引用
- 文件名采用 `编号-英文名中文翻译` 格式，便于排序和理解

---

> **来源**: [Google Style Guide](https://google.github.io/styleguide/)
> **翻译日期**: 2026-07-13
> **格式**: Obsidian Markdown
> **仓库**: [GitHub](https://github.com/AomeNero/Google-Style-Guides-Obsidian)
