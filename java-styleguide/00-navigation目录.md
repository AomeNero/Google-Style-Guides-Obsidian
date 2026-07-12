---
title: "Java 风格指南导航"
category: "Java"
tags: [Google, Style Guide, Java, Navigation]
---

# Google Java 风格指南

本导航页提供 Google Java 风格指南的完整目录结构。

## 章节列表

| 文件 | 章节 | 描述 |
|------|------|------|
| [[01-introduction简介]] | 1. 简介 | 术语说明、指南说明 |
| [[02-source-file-basics源文件基础]] | 2. 源文件基础 | 文件名、文件编码、特殊字符 |
| [[03-source-file-structure源文件结构]] | 3. 源文件结构 | 版权信息、package 声明、import、类声明、模块声明 |
| [[04-formatting格式化]] | 4. 格式化 | 花括号、缩进、行宽、空白、特定构造格式 |
| [[05-naming命名规范]] | 5. 命名规范 | 标识符命名规则、驼峰命名法 |
| [[06-programming-practices编程实践]] | 6. 编程实践 | @Override、异常处理、静态成员、终结器 |
| [[07-javadoc文档注释]] | 7. Javadoc | 格式化、摘要片段、使用场景 |

## 快速参考

### 核心规则

- **文件编码**: UTF-8
- **列宽限制**: 100 字符
- **缩进**: 2 个空格
- **花括号**: K&R 风格

### 命名约定

| 类型 | 风格 | 示例 |
|------|------|------|
| 包名 | 全小写 | `com.example.deepspace` |
| 类名 | UpperCamelCase | `ImmutableList` |
| 方法名 | lowerCamelCase | `sendMessage` |
| 常量名 | UPPER_SNAKE_CASE | `MAX_VALUE` |
| 变量名 | lowerCamelCase | `computedValues` |

### 代码组织

```
1. 许可证/版权信息（如有）
2. Package 声明
3. Import 语句
4. 唯一的顶级类声明
```

## 相关资源

- [Google Java Style Guide 官方文档](https://google.github.io/styleguide/javaguide.html)
- [google-java-format](https://github.com/google/google-java-format)
