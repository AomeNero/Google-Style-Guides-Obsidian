---
title: "Import 格式"
category: "Python"
tags: [Google, Style Guide, Python, Imports Formatting]
---

# 3.13 Import 格式

Imports 应在单独的行上；[`typing` 和 `collections.abc` imports 有例外](#typing-imports)。

例如：

```python
Yes: from collections.abc import Mapping, Sequence
     import os
     import sys
     from typing import Any, NewType
```

```python
No:  import os, sys
```

Imports 始终放在文件顶部，紧跟在任何模块注释和 docstring 之后，在模块全局变量和常量之前。Imports 应从最通用到最不通用分组：

1.  Python future import 语句。例如：

    ```python
    from __future__ import annotations
    ```

    有关更多信息，请参见[上文](#modern-python)。

2.  Python 标准库 imports。例如：

    ```python
    import sys
    ```

3.  [第三方](https://pypi.org/)模块或包 imports。例如：

    ```python
    import tensorflow as tf
    ```

4.  代码仓库子包 imports。例如：

    ```python
    from otherproject.ai import mind
    ```

5.  **已弃用：** 与本文件属于同一顶级子包的应用程序特定 imports。例如：

    ```python
    from myproject.backend.hgwells import time_machine
    ```

    你可能会发现旧的 Google Python Style 代码这样做，但这不再是必需的。**鼓励新代码不要这样做。** 简单地将应用程序特定的子包 imports 视为其他子包 imports。

在每个分组内，imports 应按字典序排序，忽略大小写，根据每个模块的完整包路径（`from path import ...` 中的 `path`）。代码可以选择在 import 部分之间放置空行。

```python
import collections
import queue
import sys

from absl import app
from absl import flags
import bs4
import cryptography
import tensorflow as tf

from book.genres import scifi
from myproject.backend import huxley
from myproject.backend.hgwells import time_machine
from myproject.backend.state_machine import main_loop
from otherproject.ai import body
from otherproject.ai import mind
from otherproject.ai import soul

# Older style code may have these imports down here instead:
#from myproject.backend.hgwells import time_machine
#from myproject.backend.state_machine import main_loop
```
