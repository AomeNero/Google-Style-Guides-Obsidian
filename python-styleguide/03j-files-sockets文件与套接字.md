---
title: "文件、套接字和类似有状态资源"
category: "Python"
tags: [Google, Style Guide, Python, Files, Sockets, Context Manager]
---

# 3.11 文件、套接字和类似有状态资源

使用完毕后显式关闭文件和套接字。此规则自然扩展到内部使用套接字的可关闭资源，如数据库连接，以及需要以类似方式关闭的其他资源。仅举几个例子，这也包括 [mmap](https://docs.python.org/3/library/mmap.html) 映射、[h5py File 对象](https://docs.h5py.org/en/stable/high/file.html)和 [matplotlib.pyplot 图形窗口](https://matplotlib.org/2.1.0/api/_as_gen/matplotlib.pyplot.close.html)。

不必要地保持文件、套接字或其他有状态对象打开有许多缺点：

-   它们可能消耗有限的系统资源，如文件描述符。处理许多此类对象的代码如果在使用后不及时将它们返回给系统，可能会不必要地耗尽这些资源。
-   保持文件打开可能阻止其他操作，如移动或删除它们，或卸载文件系统。
-   在程序中共享的文件和套接字可能在逻辑关闭后被无意中读取或写入。如果它们实际关闭，尝试从中读取或写入将引发异常，使问题更早被发现。

此外，虽然文件和套接字（以及一些行为类似的资源）在对象销毁时会自动关闭，但将对象的生命周期与资源状态耦合是不良做法：

-   无法保证运行时何时实际调用 `__del__` 方法。不同的 Python 实现使用不同的内存管理技术，如延迟垃圾回收，这可能任意且无限期地延长对象的生命周期。
-   对文件的意外引用（例如在全局变量或异常跟踪中）可能使其存在时间超过预期。

依赖终结器执行具有可观察副作用的自动清理，几十年来在多种语言中反复被发现会导致重大问题（参见例如 Java 的[这篇文章](https://wiki.sei.cmu.edu/confluence/display/java/MET12-J.+Do+not+use+finalizers)）。

管理文件和类似资源的首选方式是使用 [`with` 语句](http://docs.python.org/reference/compound_stmts.html#the-with-statement)：

```python
with open("hello.txt") as hello_file:
    for line in hello_file:
        print(line)
```

对于不支持 `with` 语句的类文件对象，使用 `contextlib.closing()`：

```python
import contextlib

with contextlib.closing(urllib.urlopen("http://www.python.org/")) as front_page:
    for line in front_page:
        print(line)
```

在极少数情况下，基于上下文的资源管理不可行时，代码文档必须清楚说明资源生命周期的管理方式。
