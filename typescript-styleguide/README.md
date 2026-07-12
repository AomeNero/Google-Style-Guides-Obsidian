# Google TypeScript 风格指南（简体中文翻译）

本目录包含 Google TypeScript Style Guide 的简体中文翻译版本，以 Obsidian 笔记库格式组织。

## 目录结构

```
typescript-styleguide/
├── 00-navigation.md          # 主导航页面
├── 01-introduction.md        # 简介
├── 02-source-file-basics.md  # 源文件基础
├── 03-source-file-structure.md # 源文件结构
├── 04-language-features.md   # 语言特性（变量、数组、对象）
├── 04b-classes-functions.md  # 类和函数
├── 04c-this-literals-control.md # this、字面量与控制结构
├── 04d-decorators-disallowed.md # 装饰器与禁止的特性
├── 05-naming.md              # 命名
├── 06-type-system.md         # 类型系统
├── 07-toolchain-requirements.md # 工具链要求
├── 08-comments-documentation.md # 注释与文档
└── 09-policies.md            # 策略
```

## 使用方法

1. 在 Obsidian 中打开此目录作为 vault
2. 从 `00-navigation.md` 开始浏览
3. 使用 Obsidian 的链接功能在章节间导航

## 翻译说明

- 源文件：`D:\Code\styleguide\tsguide.html`
- 翻译日期：2026-07-13
- 保留所有原始代码示例
- 专业术语保持英文（如 interface、type alias、generic 等）
- 代码块指定语言类型（```typescript 或 ```ts）

## 核心原则

1. **一致性优先**：在同一文件中保持一致的代码风格
2. **可读性优先**：代码应该易于理解和维护
3. **类型安全**：充分利用 TypeScript 的类型系统
4. **简洁性**：避免不必要的复杂性
