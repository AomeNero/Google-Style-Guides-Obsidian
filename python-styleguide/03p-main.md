---
title: "Main"
category: "Python"
tags: [Google, Style Guide, Python, Main, Entry Point]
---

# 3.17 Main

在 Python 中，`pydoc` 以及单元测试要求模块可导入。如果文件打算用作可执行文件，其主要功能应在 `main()` 函数中，并且你的代码应始终在执行主程序之前检查 `if __name__ == '__main__'`，以便在模块导入时不执行它。

使用 [absl](https://github.com/abseil/abseil-py) 时，使用 `app.run`：

```python
from absl import app
...

def main(argv: Sequence[str]):
    # process non-flag arguments
    ...

if __name__ == '__main__':
    app.run(main)
```

否则，使用：

```python
def main():
    ...

if __name__ == '__main__':
    main()
```

导入模块时，顶层的所有代码都将被执行。注意不要调用函数、创建对象或执行在文件被 `pydoc` 处理时不应执行的其他操作。
