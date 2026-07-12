---
title: "Exceptions"
category: "Python"
tags: [Google, Style Guide, Python, Exceptions]
---

# 2.4 Exceptions

允许使用异常，但必须谨慎使用。

## 2.4.1 定义

异常是跳出正常控制流以处理错误或其他异常条件的手段。

## 2.4.2 优点

正常操作代码的控制流不会被错误处理代码弄乱。它还允许控制流在发生特定条件时跳过多个帧，例如，一步从 N 个嵌套函数返回，而无需通过错误代码传递。

## 2.4.3 缺点

可能导致控制流令人困惑。在进行库调用时容易遗漏错误情况。

## 2.4.4 决策

异常必须遵循某些条件：

-   在合理的情况下使用内置异常类。例如，引发 `ValueError` 以指示编程错误，如违反先决条件，这可能在验证函数参数时发生。

-   不要使用 `assert` 语句代替条件语句或验证先决条件。它们不得对应用程序逻辑至关重要。一个试金石测试是，即使移除 `assert`，代码也不会中断。`assert` 条件[不保证](https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement)会被求值。对于基于 [pytest](https://pytest.org) 的测试，`assert` 是可以的，并且预期用于验证期望。例如：

    ```python
    Yes:
      def connect_to_next_port(self, minimum: int) -> int:
        """Connects to the next available port.

        Args:
          minimum: A port value greater or equal to 1024.

        Returns:
          The new minimum port.

        Raises:
          ConnectionError: If no available port is found.
        """
        if minimum < 1024:
          # Note that this raising of ValueError is not mentioned in the doc
          # string's "Raises:" section because it is not appropriate to
          # guarantee this specific behavioral reaction to API misuse.
          raise ValueError(f'Min. port must be at least 1024, not {minimum}.')
        port = self._find_next_open_port(minimum)
        if port is None:
          raise ConnectionError(
              f'Could not connect to service on port {minimum} or higher.')
        # The code does not depend on the result of this assert.
        assert port >= minimum, (
            f'Unexpected port {port} when minimum was {minimum}.')
        return port
    ```

    ```python
    No:
      def connect_to_next_port(self, minimum: int) -> int:
        """Connects to the next available port.

        Args:
          minimum: A port value greater or equal to 1024.

        Returns:
          The new minimum port.
        """
        assert minimum >= 1024, 'Minimum port must be at least 1024.'
        # The following code depends on the previous assert.
        port = self._find_next_open_port(minimum)
        assert port is not None
        # The type checking of the return statement relies on the assert.
        return port
    ```

-   库或包可以定义自己的异常。这样做时，它们必须继承自现有的异常类。异常名称应以 `Error` 结尾，不应引入重复（`foo.FooError`）。

-   永远不要使用捕获一切的 `except:` 语句，也不要捕获 `Exception` 或 `StandardError`，除非你正在

    -   重新引发异常，或
    -   在程序中创建一个隔离点，其中异常不被传播而是被记录和抑制，例如通过保护线程的最外层块来防止线程崩溃。

    Python 在这方面非常宽容，`except:` 确实会捕获所有内容，包括拼写错误的名称、sys.exit() 调用、Ctrl+C 中断、unittest 失败以及你根本不想捕获的各种其他异常。

-   最小化 `try`/`except` 块中的代码量。`try` 的主体越大，由你未预期会引发异常的代码行引发异常的可能性就越大。在这些情况下，`try`/`except` 块隐藏了真正的错误。

-   使用 `finally` 子句执行代码，无论 `try` 块中是否引发异常。这对于清理（即关闭文件）通常很有用。
