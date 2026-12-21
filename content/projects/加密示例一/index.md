---
title: "加密示例一"
date: 2026-12-21T13:32:49+08:00
lastmod: 2026-12-21T15:32:29+08:00
passwd: "example-a"
tags:
  - 示例
---

这是一个使用 `passwd` 字段保护的示例页面，密码为 `example-a`。

访问下面任一地址即可自动解锁：

- `/projects/加密示例一/?passwd=example-a`
- 或直接打开页面后输入密码

hell

<!--more-->

## 页面内容

只有输入正确密码后，才能看到这里的内容。

### 代码块

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"
```

### 数学公式

$$
\int_{-\infty}^{+\infty} e^{-x^2}\,\mathrm{d}x = \sqrt{\pi}
$$

### 列表

1. 页面正文在 `public/` 中是加密存储的。
2. 没有密码时只会看到输入密码的提示。
3. 密码不同的页面不能互相解锁。

{{< figure src="test.png" title="test" >}}
