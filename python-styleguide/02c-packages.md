---
title: "Packages"
category: "Python"
tags: [Google, Style Guide, Python, Packages]
---

# 2.3 Packages

使用模块的完整路径名位置导入每个模块。

## 2.3.1 优点

避免模块名称冲突或由于模块搜索路径不是作者预期而导致的错误导入。使查找模块更容易。

## 2.3.2 缺点

使部署代码变得更困难，因为你必须复制包层次结构。对于现代部署机制来说，这并不是真正的问题。

## 2.3.3 决策

所有新代码都应通过完整的包名导入每个模块。

Import 应如下所示：

```python
Yes:
  # Reference absl.flags in code with the complete name (verbose).
  import absl.flags
  from doctor.who import jodie

  _FOO = absl.flags.DEFINE_string(...)
```

```python
Yes:
  # Reference flags in code with just the module name (common).
  from absl import flags
  from doctor.who import jodie

  _FOO = flags.DEFINE_string(...)
```

*（假设此文件位于 `doctor/who/`，其中 `jodie.py` 也存在）*

```python
No:
  # Unclear what module the author wanted and what will be imported.  The actual
  # import behavior depends on external factors controlling sys.path.
  # Which possible jodie module did the author intend to import?
  import jodie
```

不应假设主二进制文件所在目录在 `sys.path` 中，尽管在某些环境中会发生这种情况。因此，代码应假设 `import jodie` 指的是名为 `jodie` 的第三方或顶层包，而不是本地的 `jodie.py`。
