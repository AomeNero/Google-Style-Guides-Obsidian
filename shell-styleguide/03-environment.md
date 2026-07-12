---
title: "环境"
category: "Shell"
tags: [Google, Style Guide, Shell, Environment, STDERR, STDOUT]
---

# 环境

## STDOUT 与 STDERR

<a id="stdout-vs-stderr"></a>

所有错误消息都应输出到 `STDERR`。

这使得区分正常状态信息和实际问题更加容易。

建议编写一个函数来打印错误消息以及其他状态信息。

```bash
err() {
  echo "[$(date +'%Y-%m-%dT%H:%M:%S%z')]: $*" >&2
}

if ! do_something; then
  err "Unable to do_something"
  exit 1
fi
```
