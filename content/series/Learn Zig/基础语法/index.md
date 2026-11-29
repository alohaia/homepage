---
title: "基础语法"
date: 2026-11-25T18:55:33+08:00
lastmod: 2026-11-28T18:08:27+08:00
comments: true
weight: 1
tags:
    - Zig
---


```zig
const std = @import("std");

pub fn main(init: std.process.Init) !void {
    try std.Io.File.stdout().writeStreamingAll(init.io, "Hello, World!\n");
    // std.debug.print("Hello, {s}!\n", .{"World"});  // simple print, use this normally
}
```

```bash
zig build-exe hello.zig && ./hello
```

    Hello, World!

<!--more-->


## 注释 {alias="Comments"}

Zig 没有多行注释，在 Zig 中，**每一行都能被单独解析**。

### 文档注释 {alias="Doc\_Comments"}

文档注释以**正好 3 个**斜杠（`///`）开头，连续的多个文档注释会被合并在一起，形成一条文档注释。文档注释标注紧接在其后的任意内容。

```zig
/// A structure for storing a timestamp, with nanosecond precision (this is a
/// multiline doc comment).
const Timestamp = struct {
    /// The number of seconds since the epoch (this is also a doc comment).
    seconds: i64, // signed so we can represent pre-1970 (not a doc comment)
    /// The number of nanoseconds past the second (doc comment again).
    nanos: u32,

    /// Returns a `Timestamp` struct representing the Unix epoch; that is, the
    /// moment of 1970 Jan 1 00:00:00 UTC (this is a doc comment too).
    pub fn unixEpoch() Timestamp {
        return Timestamp{
            .seconds = 0,
            .nanos = 0,
        };
    }
};
```

将文档注释放在不适当的位置，比如普通注释前面、文档末尾、或表达式中间，会触发编译错误。


### 顶级文档注释 {alias="Top-Level\_Doc\_Comment"}

顶级文档注释以两个斜杠加一个感叹号（`//!`）开头。顶级文档注释标注拥有该[命名空间](#命名空间)的类型。

```zig
//! Provides functions for retrieving the current date and time with varying
//! degrees of precision and accuracy.

const S = struct {
    //! Top level comments are allowed inside namespaces other than the
    //! implicit struct created by files, but it is not very useful. Currently,
    //! when producing the package documentation, these comments are ignored.
};
```

顶级文档注释必须放在命名空间最开始的位置（不一定是文件开头），否则会触发编译错误。

## 命名空间 {alias="Namespace"}

Zig 中的命名空间由[结构体](#结构体)、[枚举](#枚举)、[联合体](#联合体)和[不透明类型](#不透明类型)（opaque）创建。它们拥有命名空间级的变量、函数声明，以及[编译期](#编译期)块（TODO，comptime blocks）。

> [!WARNING]
> 命名空间一般用花括号 `{ ... }` 包围，但注意不要跟[块](#块)和函数体搞混了。

> [!NOTE]
> 每个 Zig 源文件都是一个隐式的结构体，省略了 `struct` 关键字和花括号。

## 标识符 {alias="Identifiers"}

和大多数语言一样，Zig 中的标识符也只能以字母或下划线开头，可以包含字母、下划线和数字，且不能使用保留关键字。

## 值 {alias="Values"}

### 原始类型 {alias="Primitive\_Types"}

Zig 提供了多种宽度的原始类型（详见[官方文档](https://ziglang.org/documentation/master/#Primitive-Types)），如 `i8`、`i16`、`u8`、`u16`、`f32`（`float`）和 `f64`（`double`）以及为了与 C 语言的 ABI（应用二进制接口）兼容性而设计的 `c_char`、`c_int` 等类型。

> [!TIP]
> 在 Zig 中，对于整数，不仅有整数比特大小的类型。使用 `i` 或 `u` 接位数（最大支持 `65535` 位），就可以使用任意位宽的类型，如 `i7`、`u1234`。

### 原始值 {alias="Primitive\_Values"}

1. `true` 和 `false`
2. `null`：用于将可选类型（optional type）设置为 `null`
3. `undefined`：用于将一个值留空为未定义

### 字符串字面值和 Unicode 码点字面值 {alias="String\_Literals\_and\_Unicode\_Code\_Point\_Literals"}
