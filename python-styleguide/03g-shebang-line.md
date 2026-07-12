---
title: "Shebang 行"
category: "Python"
tags: [Google, Style Guide, Python, Shebang]
---

# 3.7 Shebang 行

大多数 `.py` 文件不需要以 `#!` 行开头。程序的主文件以 `#!/usr/bin/env python3`（以支持 virtualenv）或 `#!/usr/bin/python3` 开头，按照 [PEP-394](https://peps.python.org/pep-0394/)。

此行被内核用于查找 Python 解释器，但在导入模块时被 Python 忽略。它仅在打算直接执行的文件上才需要。
