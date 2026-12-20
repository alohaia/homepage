---
title: "基础语法"
date: 2026-11-25T18:55:33+08:00
lastmod: 2026-12-11T20:39:59+08:00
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

Zig 中的命名空间由[结构体](#结构体)、[枚举](#枚举)、[联合体](#联合体)和[不透明类型](#不透明类型)（opaque）创建。它们拥有命名空间级的变量、函数声明，以及[编译期](#编译期)块（TODO，comptime blocks？）。

> [!NOTE]
> 每个 Zig 源文件都是一个隐式的结构体，省略了 `struct` 关键字和花括号。

> [!WARNING]
> 命名空间一般用花括号 `{ ... }` 包围，但注意不要跟[块](#块)和函数体搞混了。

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

<https://ziglang.org/documentation/master/#String-Literals-and-Unicode-Code-Point-Literals>

Zig 中使用 `\\` 便捷创建多行字符串。每一行的行尾换行不会被包括，但如果下一行也以 `\\` 开头，那么会在前者末尾添加换行。

```zig
const hello_world_in_c =
    \\#include <stdio.h>
    \\
    \\int main(int argc, char **argv) {
    \\    printf("hello world\n");
    \\    return 0;
    \\}
;
```

## 赋值 {alias="Assignment"}

`const` 关键字用于声明常量，它对目标标识符的直接地址包含的所有字节起作用，指针有单独的 `const` 规则。`var` 则用于声明可变变量。


```zig
const print = @import("std").debug.print;

pub fn main() void {
    var y: i32 = 5678;

    y += 1;

    print("{d}", .{y});
}
```

### 变量初始化

**变量在声明时必须初始化**，不过可以初始化为 `undefined`。

```zig
const print = @import("std").debug.print;

pub fn main() void {
    var x: i32 = undefined;
    x = 1;
    print("{d}", .{x});
}
```

`undefined` 可以被转换为任何类型，被转换之后（比如赋值）就无法再检验是否是 `undefined` 了。

> `undefined` means "Not a meaningful value. Using this value would be a bug. The value will be unused, or overwritten before being used."

> [!WARNING]
> 在 `debug` 和 `safe` 模式，Zig 会用 `0xaa` 填充未定义的内存，这是为了方便调试，实际使用不应该依赖这一行为。

### 解析 {alias="Destructuring"}

解析赋值用于分离可索引聚合类型（元组、[数组](#数组)、向量）的元素：

```zig
const print = @import("std").debug.print;

pub fn main() void {
    var x: u32 = undefined;
    var y: u32 = undefined;
    var z: u32 = undefined;

    const tuple = .{ 1, 2, 3 };

    x, y, z = tuple;  // destructuring expression

    print("tuple: x = {}, y = {}, z = {}\n", .{ x, y, z });

    const array = [_]u32{ 4, 5, 6 };

    x, y, z = array;

    print("array: x = {}, y = {}, z = {}\n", .{ x, y, z });

    const vector: @Vector(3, u32) = .{ 7, 8, 9 };

    x, y, z = vector;

    print("vector: x = {}, y = {}, z = {}\n", .{ x, y, z });
}
```
解析表达式左侧列表的元素也可以未声明的变量：

```zig
const print = @import("std").debug.print;

pub fn main() void {
    var x: u32 = undefined;

    const tuple = .{ 1, 2, 3 };

    x, var y: u32, const z = tuple;

    print("x = {}, y = {}, z = {}\n", .{ x, y, z });

    // y is mutable
    y = 100;

    // You can use _ to throw away unwanted values.
    _, x, _ = tuple;

    print("x = {}\n", .{x});
}
```

解析表达式可以以 `comptime` 开头，这样整个解析表达式会在编译时求值，且所有声明的 `var` 都会是 `comptime var`。

## Zig 测试

Zig 标准库的 `testing` 命名空间中包含了许多有用的测试工具。`zig test` 包含几个影响编译的命令行参数。完整列表请参见 `zig test --help`。

```zig
const std = @import("std");

test "expect addOne adds one to 41" {

    // The Standard Library contains useful functions to help create tests.
    // `expect` is a function that verifies its argument is true.
    // It will return an error if its argument is false to indicate a failure.
    // `try` is used to return an error to the test runner to notify it that the test failed.
    try std.testing.expect(addOne(41) == 42);

    // However, in most cases it is more convenient to use a more specific function like `expectEqual`.
    // This gives you much clearer and more helpful error messages when a test fails.
    try std.testing.expectEqual(42, addOne(41));
}

test addOne {
    // A test name can also be written using an identifier.
    // This is a doctest, and serves as documentation for `addOne`.
    try std.testing.expectEqual(42, addOne(41));
}

/// The function `addOne` adds one to the number given as its argument.
fn addOne(number: i32) i32 {
    return number + 1;
}
```

```zig
const std = @import("std");

test "expectEqual demo" {
    const expected: i32 = 42;
    const actual = 42;

    // The first argument to `expectEqual` is the known, expected, result.
    // The second argument is the result of some expression.
    // The actual's type is casted to the type of expected.
    try std.testing.expectEqual(expected, actual);
}

test "expectError demo" {
    const expected_error = error.DemoError;
    const actual_error_union: anyerror!void = error.DemoError;

    // `expectError` will fail when the actual error is different than
    // the expected error.
    try std.testing.expectError(expected_error, actual_error_union);
}
```

`zig test` 默认使用 Zig 标准库提供的测试运行器（`lib/compiler/test_runner.zig`）来构建和运行可执行文件。


每个测试运行时都有提示信息，这些信息会输出到标准错误中，不过提示信息会在测试成功时被移除：

    1/2 testing_introduction.test.expect addOne adds one to 41...OK
    2/2 testing_introduction.decltest.addOne...OK


### 测试声明 {alias="Test declarations"}

使用 `test` 关键字创建测试声明，后面接一个可选的名称，可以是字符串字面值或者标识符，再后面接一个块，其中包含任意可以写在函数体中的有效代码。

测试声明是顶层声明，所以顺序没有关系，写在待测试代码之前或之后都可以。


### 文档测试 {alias="Doctests"}

使用标识符作为名称的测试声明即为文档测试。文档测试与文档测试类似，会出现在该声明的自动生成的文档中。

### 测试失败

默认测试运行器会检查测试返回值，当后者返回错误时，该测试被视为失败，测试信息会被写入到标准错误中。

```zig
const std = @import("std");

test "expect this to fail" {
    try std.testing.expect(false);
}

test "expect this to succeed" {
    try std.testing.expect(true);
}
```

    1/2 zig_test_failure.test.expect this to fail...FAIL (TestUnexpectedResult)
    /usr/lib/zig/std/testing.zig:584:14: 0x124ee29 in expect (std.zig)
        if (!ok) return error.TestUnexpectedResult;
                ^
    /data/Workbench/_Learn/learn_zig/a2_test/zig_test_failure.zig:4:5: 0x124ef19 in test.expect this to fail (zig_test_failure.zig
    )
        try std.testing.expect(false);
        ^
    1 passed; 0 skipped; 1 failed.
    error: the following test command failed with exit code 1:
    /home/qihuan/.cache/zig/o/6a02a650080fa12ed3624afe5550d3f8/test --seed=0xfa1ef167


### 跳过测试

使用命令行参数 `--test-filter [text]` 可以筛选名称中包含指定文本的测试，不过**无名测试仍然会运行**。

此外，让一个测试返回 `error.SkipZigTest`，可以让默认测试运行器认为其被跳过。

```zig
test "this will be skipped" {
    return error.SkipZigTest;
}
```
    > zig test zig_test_skip.zig
    1/1 zig_test_skip.test.this will be skipped...SKIP
    0 passed; 1 skipped; 0 failed.


### 测试内存泄漏

在测试中使用 `std.testing.allocator` 分配内存时，测试运行器会报告使用该分配器时发现的任何内存泄漏：

```zig
const std = @import("std");

test "detect leak" {
    const gpa = std.testing.allocator;
    var list: std.ArrayList(u21) = .empty;
    // missing `defer list.deinit(gpa);`
    try list.append(gpa, '☔');

    try std.testing.expectEqual(1, list.items.len);
}
```

    > zig test zig_test_leak.zig
    [SafeAllocator] (err): leaked [addr: 7f4d91292010, len: 132 (0x84) align: 4] allocated at: 
    /usr/lib/zig/std/array_list.zig:1375:56: 0x124ffb1 in ensureTotalCapacityPrecise (std.zig)
                    const new_memory = try gpa.alignedAlloc(T, alignment, new_capacity);
                                                        ^
    /usr/lib/zig/std/array_list.zig:1349:51: 0x124fbf9 in ensureTotalCapacity (std.zig)
                return self.ensureTotalCapacityPrecise(gpa, growCapacity(new_capacity));
                                                    ^
    /usr/lib/zig/std/array_list.zig:1406:41: 0x124f1dd in addOne (std.zig)
                try self.ensureTotalCapacity(gpa, newlen);
                                            ^
    /usr/lib/zig/std/array_list.zig:1027:49: 0x124f077 in append (std.zig)
                const new_item_ptr = try self.addOne(gpa);
                                                    ^
    /data/Workbench/_Learn/learn_zig/a2_test/zig_test_leak.zig:7:20: 0x124eed8 in test.detect leak (zig_test_leak.zig)
        try list.append(gpa, '☔');
                    ^
    /usr/lib/zig/compiler/test_runner.zig:295:25: 0x1202e61 in mainTerminal (test_runner.zig)
            if (test_fn.func()) |_| {
                            ^
    /usr/lib/zig/compiler/test_runner.zig:74:28: 0x1202642 in main (test_runner.zig)
            return mainTerminal(init);
                            ^
    (additional stack frames may have been skipped...)

    All 1 tests passed.
    1 errors were logged.
    1 tests leaked memory.
    error: the following test command failed with exit code 1:
    /home/qihuan/.cache/zig/o/6a37c3bb832e28ef77df5ec27d4e959c/test --seed=0xc12e9142


### 检测测试构建 {alias="Detecting Test Build"}

使用[编译变量](#编译变量)`@import("builtin").is_test` 可以让代码在运行时检测自己是否处于测试构建。

```zig
const std = @import("std");
const builtin = @import("builtin");
const expect = std.testing.expect;

test "builtin.is_test" {
    try expect(isATest());
}

fn isATest() bool {
    return builtin.is_test;
}
```

## 变量作用域和生命周期

> [!WARNING]
> Zig 中变量不允许遮蔽来自外层的标识符。

### 外部变量 {alias="extern export"}

`extern` 或 `@extern` 内置函数，以及 `export` 或 `@export` 内置函数分别用于在链接是（link time）链接从另一对象中导出的变量或者将一个变量暴露给其他对象。

### 命名空间级变量 {alias="Namespace\_Level\_Variables 全局变量"}

命名空间级变量是在[命名空间](#命名空间)内声明、而不是函数内部的变量，具有**全局生命周期**，且与顺序无关，会被延迟分析。命名空间级变量的**初始化值**（不是变量本身）隐式 `comptime` 的（会在编译期求值，因为命名空间自身不能在运行时初始化）。`const` 命名空间级变量的值是 **`comptime` 已知**的；否则其值就需要到运行时才会确定（可能会发生编译器无法确定的修改）。

> [!NOTE] `comptime` 已知
> `comptime` 已知的值不一定来自显式声明的 `comptime` 变量。例如，命名空间级 `const` 变量的初始值是隐式 `comptime` 的，而且初始化后不可重新赋值，因此其值是 `comptime` 已知的。
> 
> `comptime` 已知的的变量可以参与编译期的计算，例如指定固定长度数组的长度，并且不一定占用运行时内存。编译期变量可以是 `var`，表示变量在编译期求值，且允许在编译期修改其值。

### 局部作用域全局变量 {alias="Locally-Scoped\_Global\_Variables"}

可以在函数内部使用命名空间，来创建具有全局生命周期的局部变量。

```zig
const std = @import("std");
const expectEqual = std.testing.expectEqual;

test "static local variable" {
    try expectEqual(1235, foo());
    try expectEqual(1236, foo());
}

fn foo() i32 {
    const S = struct {
        var x: i32 = 1234;
    };
    S.x += 1;
    return S.x;
}
```

> [!IMPORTANT] `const` 类型
> ```zig
>     const S = struct {
>         var x: i32 = 1234;
>     };
> ```
> 
> 其中 `S` 不是变量，而仅仅是一个类型名。Zig 中规定**类型只存在于编译期**，而 `var` 的含义是在*运行时*分配一块内存来储存这个值，因此 `const` 是唯一能绑定类型的普通写法。
> 
> ```zig
> var T: type = i32;
> // error: variable of type 'type' must be const or comptime
> // note: types are not available at runtime
> ```

> [!IMPORTANT] 结构体中的字段（成员变量）和变量声明
> 
> 
> ```zig
> const std = @import("std");
> const print = std.debug.print;
> 
> const S = struct {
>     m_a: i32 = 0,
>     m_b: i32 = 0,
> 
>     var shared: i32 = 1234;
> };
> 
> pub fn main() !void {
>     print("S.shared: {d}\n", .{ S.shared });
> 
>     const x: S = .{};
>     const y: S = .{ .m_a = 10, .m_b = 10 };
>     print("x.m_a:    {d}\n", .{ x.m_a });
>     print("y.m_b:    {d}\n", .{ y.m_b });
> }
> ```
> 
>     S.shared: 1234
>     x.m_a:    0
>     y.m_b:    10
> 
> 其中 `m_a` 和 `m_b` 是类型 `S` 的字段（成员变量），而带有 `var` 的 `shared` 并不属于 `S`，它只是恰好声明在 `S` 命名空间内部。`shared` 不需要 `S` 实例化（例如 `x`、`y`）就可以访问，且 `S` 实例化时 `shared` 不会重新初始化（[命名空间级变量](#命名空间级变量)的的初始化发生在编译期）。注意两者的访问方式不一样。

### 线程局部变量 {alias="Thread\_Local\_Variables threadlocal"}

使用 `threadlocal` 创建线程局部变量，这样每个线程都会有该变量的独立实例：

```zig
const std = @import("std");
const assert = std.debug.assert;

threadlocal var x: i32 = 1234;

test "thread local storage" {
    const thread1 = try std.Thread.spawn(.{}, testTls, .{});
    const thread2 = try std.Thread.spawn(.{}, testTls, .{});
    testTls();
    thread1.join();
    thread2.join();
}

fn testTls() void {
    assert(x == 1234);
    x += 1;
    assert(x == 1235);
}
```

线程局部变量必须声明在命名空间内，对于单线程构建，所有线程局部变量被视为常规的命名空间级变量。

### 局部变量

局部变量出现在[函数](#函数)、`comptime` 块，以及带标签的[块](#块)中。

如果 `const` 局部变量的初始化值是 `comptime` 已知的，那么该变量也是 `comptime` 已知的（和命名空间级 `const` 变量一样）。

使用 `comptime` 关键字限定局部变量可以使其值变为 `comptime` 已知的，并且该变量的所有加载和存储（loads and stores）都在程序的语义分析阶段进行，而不是在运行时。在 `comptime` 表达式中声明的所有变量都是隐式的 `comptime` 变量。

```zig
const std = @import("std");
const expectEqual = std.testing.expectEqual;

test "comptime vars" {
    var x: i32 = 1;
    comptime var y: i32 = 1;

    x += 1;
    y += 1;

    try expectEqual(2, x);
    try expectEqual(2, y);

    if (y != 2) {
        // This compile error never triggers because y is a comptime variable,
        // and so `y != 2` is a comptime value, and this if is statically evaluated.
        @compileError("wrong y value");
    }
}
```

## 整数 {alias="Integers"}

### 整数字面值 {alias="Integer\_Literals"}

```zig
const decimal_int = 98222;
const hex_int = 0xff;
const another_hex_int = 0xFF;
const octal_int = 0o755;
const binary_int = 0b11110000;

// underscores may be placed between two digits as a visual separator
const one_billion = 1_000_000_000;
const binary_mask = 0b1_1111_1111;
const permissions = 0o7_5_5;
const big_address = 0xFF80_0000_0000_0000;
```
整数字面量**没有大小限制**。

### 运行时整数值 {alias="Runtime\_Integer\_Values"}

如果无法在编译期确定整数值，那它就必须具有指定的大小，并且可能会触发[非法行为](#非法行为)。

```zig
fn divide(a: i32, b: i32) i32 {
    return a / b;
}
```

`+`、`-` 等操作如果造成整数溢出就会造成非法行为。Zig 中提供了环绕算术运算符 `+%`、`-%` 和饱和算术运算符 `+|`、`-|`。

```zig
// wrapping arithmetic
const a: u8 = 255;
const b = a +% 1; // 0

const c: u8 = 0;
const d = c -% 1; // 255

// saturating arithmetic
const a: u8 = 255;
const b = a +| 1; // 255

const c: u8 = 0;
const d = c -| 1; // 0
```

Zig 支持最多 `65535` 位宽的整数值，见[原始类型](#原始类型)。

## 浮点数 {alias="Floats"}

Zig 支持这些浮点数类型：

- `f16` - IEEE-754-2008 binary16
- `f32` - IEEE-754-2008 binary32
- `f64` - IEEE-754-2008 binary64
- `f80` - IEEE-754-2008 80-bit extended precision
- `f128` - IEEE-754-2008 binary128
- `c_longdouble` - matches long double for the target C ABI

### 浮点数字面值 {alias="Float\_Literals"}

浮点数字面值的类型是 `comptime_float`，此类型保证其具有与最大的其他浮点数类型（也就是 `f128`）相同的精度和运算能力。

浮点数字面值会转换为任意浮点数类型，当没有小数部分时则转换为任意整数类型。

```zig
const floating_point = 123.0E+77;
const another_float = 123.0;
const yet_another = 123.0e+77;

const hex_floating_point = 0x103.70p-5;  // p-5: multiplied by 2^-5
const another_hex_float = 0x103.70;
const yet_another_hex_float = 0x103.70P-5;

// underscores may be placed between two digits as a visual separator
const lightspeed = 299_792_458.000_000;
const nanosecond = 0.000_000_001;
const more_hex = 0x1234_5678.9ABC_CDEFp-10;
```

对于 NaN、无穷大或负无穷大，没有对应的语法。对于这些特殊值，必须使用标准库：

```zig
const std = @import("std");

const inf = std.math.inf(f32);
const negative_inf = -std.math.inf(f64);
const nan = std.math.nan(f128);
```

### 浮点数运算 {alias="Floating Point Operations"}

浮点数运算默认使用 `.strict` 模式，可以使用 `@setFloatMode(.optimized);` 按块切换到 `.optimized` 模式：

```zig
const std = @import("std");
const big = @as(f64, 1 << 40);

export fn foo_strict(x: f64) f64 {
    return x + big - big;
}

export fn foo_optimized(x: f64) f64 {
    @setFloatMode(.optimized);
    return x + big - big;
}
```
    > zig build-obj float_mode_obj.zig -O fast

```zig
const print = @import("std").debug.print;

extern fn foo_strict(x: f64) f64;
extern fn foo_optimized(x: f64) f64;

pub fn main() void {
    const x = 0.001;
    print("optimized = {}\n", .{foo_optimized(x)});
    print("strict = {}\n", .{foo_strict(x)});
}
```
    > zig build-obj float_mode_obj.zig -O fast
    > zig build-exe float_mode_exe.zig float_mode_obj.o -O fast
    > ./float_mode_exe
    optimized = 0.001
    strict = 0.0009765625

这里分成了两个文件，在不启用跨文件优化的条件下，可以避免在严格模式下运行的优化器在在编译期就按严格模式计算出了所有值。

## 运算符 {alias="Operators"}

完整的运算符列表见 <https://ziglang.org/documentation/master/#Table-of-Operators>。

Zig 追求显式、可预测的语义，因此**没有运算符重载**。

### 运算符优先级

在 Zig 中，两个运算符之间不一定有不同的优先级，当可能有歧义时，编译期会要求显式用括号消除歧义。

前缀运算符、后缀运算符等运算符的优先级明显高于其他运算符，它们的优先级如下：

```zig
x() x[] x.y x.* x.?
a!b                        // Error Union Type
x{}                        // Container Initialization
!x -x -%x ~x &x ?x try
// lower precedence operators omitted
```

对于其他运算符，简化的运算符优先级表如下（各组之间不比较）：

```zig
// Arithmetic operators
* / *% *| %
+ - +% -% +| -|
== != < > <= >=
and or

// Bitwise operators
<< <<| >> & ^ |
== != < > <= >=
and or

// Null and error recovery operators
catch orelse

// Error set operators
||

// concatenation operators
++
```

完整的运算符优先级见官方文档的[语法](https://ziglang.org/documentation/master/#Grammar)部分，以及其中的[运算符优先级流程图](https://ziglang.org/documentation/master/#Operator-Precedence-Flowchart)。

## 数组 {alias="Arrays"}

数组的基本语法如下所示：

```zig
const expectEqual = @import("std").testing.expectEqual;
const assert = @import("std").debug.assert;
const mem = @import("std").mem;

// array literal
const message = [_]u8{ 'h', 'e', 'l', 'l', 'o' };

// alternative initialization using result location
const alt_message: [5]u8 = .{ 'h', 'e', 'l', 'l', 'o' };

comptime {
    assert(mem.eql(u8, &message, &alt_message));
}

// get the size of an array
comptime {
    assert(message.len == 5);
}

// A string literal is a single-item pointer to an array.
const same_message = "hello";

comptime {
    assert(mem.eql(u8, &message, same_message));
}

test "iterate over an array" {
    var sum: usize = 0;
    for (message) |byte| {
        sum += byte;
    }
    try expectEqual('h' + 'e' + 'l' * 2 + 'o', sum);
}

// modifiable array
var some_integers: [100]i32 = undefined;

test "modify an array" {
    for (&some_integers, 0..) |*item, i| {
        item.* = @intCast(i);
    }
    try expectEqual(10, some_integers[10]);
    try expectEqual(99, some_integers[99]);
}

// array concatenation works if the values are known
// at compile time
const part_one = [_]i32{ 1, 2, 3, 4 };
const part_two = [_]i32{ 5, 6, 7, 8 };
const all_of_it = part_one ++ part_two;
comptime {
    assert(mem.eql(i32, &all_of_it, &[_]i32{ 1, 2, 3, 4, 5, 6, 7, 8 }));
}

// remember that string literals are arrays
const hello = "hello";
const world = "world";
const hello_world = hello ++ " " ++ world;
comptime {
    assert(mem.eql(u8, hello_world, "hello world"));
}

// initialize an array to zero
const all_zero: [10]u16 = @splat(0);

comptime {
    assert(all_zero.len == 10);
    assert(all_zero[5] == 0);
}

// use compile-time code to initialize an array
var fancy_array = init: {
    var initial_value: [10]Point = undefined;
    for (&initial_value, 0..) |*pt, i| {
        pt.* = Point{
            .x = @intCast(i),
            .y = @intCast(i * 2),
        };
    }
    break :init initial_value;
};
const Point = struct {
    x: i32,
    y: i32,
};

test "compile-time array initialization" {
    try expectEqual(4, fancy_array[4].x);
    try expectEqual(8, fancy_array[4].y);
}

// call a function to initialize an array
var more_points: [10]Point = @splat(makePoint(3));
fn makePoint(x: i32) Point {
    return Point{
        .x = x,
        .y = x * 2,
    };
}
test "array initialization with function calls" {
    try expectEqual(3, more_points[4].x);
    try expectEqual(6, more_points[4].y);
    try expectEqual(10, more_points.len);
}
```

### 多维数组 {alias="Multidimensional\_Arrays"}

```zig
const std = @import("std");
const expectEqual = std.testing.expectEqual;

const mat4x5 = [4][5]f32{
    // dim1   0    1    2    3    4    // dim2
    [_]f32{ 1.0, 0.0, 0.0, 0.0, 0.0 }, //    0
    [_]f32{ 0.0, 1.0, 0.0, 1.0, 0.0 }, //    1
    [_]f32{ 0.0, 0.0, 1.0, 0.0, 0.0 }, //    2
    [_]f32{ 0.0, 0.0, 0.0, 1.0, 9.9 }, //    3
};
test "multidimensional arrays" {
    // mat4x5 itself is a one-dimensional array of arrays.
    try expectEqual(mat4x5[1], [_]f32{ 0.0, 1.0, 0.0, 1.0, 0.0 });

    // Access the 2D array by indexing the outer array, and then the inner array.
    try expectEqual(9.9, mat4x5[3][4]);

    // Here we iterate with for loops.
    for (mat4x5, 0..) |row, row_index| {
        for (row, 0..) |cell, column_index| {
            if (row_index == column_index) {
                try expectEqual(1.0, cell);
            }
        }
    }

    // Initialize a multidimensional array to zeros.
    const all_zero: [4][5]f32 = @splat(@splat(0));
    try expectEqual(0, all_zero[0][0]);
}
```

### 哨兵终止数组 {alias="Sentinel-Terminated\_Arrays"}

语法 `[N:x]T` 描述了一个数组，这个数组长度为 N，并且在长度对应的索引（`N-1`）处有值为 `x` 的哨兵元素。

```zig
const std = @import("std");
const expectEqual = std.testing.expectEqual;

test "0-terminated sentinel array" {
    const array = [_:0]u8{ 1, 2, 3, 4 };

    try expectEqual([4:0]u8, @TypeOf(array));
    try expectEqual(4, array.len);
    try expectEqual(0, array[4]);
}

test "extra 0s in 0-terminated sentinel array" {
    // The sentinel value may appear earlier, but does not influence the compile-time 'len'.
    const array = [_:0]u8{ 1, 0, 0, 4 };

    try expectEqual([4:0]u8, @TypeOf(array));
    try expectEqual(4, array.len);
    try expectEqual(0, array[4]);
}
```

### 解析数组 {alias="Destructuring\_Arrays"}

数组可以被[解析](#解析)：

```zig
const print = @import("std").debug.print;

fn swizzleRgbaToBgra(rgba: [4]u8) [4]u8 {
    // readable swizzling by destructuring
    const r, const g, const b, const a = rgba;
    return .{ b, g, r, a };
}

pub fn main() void {
    const pos = [_]i32{ 1, 2 };
    const x, const y = pos;
    print("x = {}, y = {}\n", .{ x, y });

    const orange: [4]u8 = .{ 255, 165, 0, 255 };
    print("{any}\n", .{swizzleRgbaToBgra(orange)});
}
```

## 向量 {alias="Vectors"}

向量是一组布尔值、整数、浮点数或指针，它们可被并行操作，如有可能则使用 SIMD（Single Instruction, Multiple Data，单指令多数据）指令。Zig 中使用内置函数 `@Vector` 创建向量类型。

向量通常支持与底层基本类型相同的内置运算符，除了布尔向量的 `and` 和 `or` 运算符，因为这些运算符用于控制流，而向量不能用于控制流。其他运算都是逐元素进行的，并返回与输入向量等长的向量。

禁止混合标量和向量来使用运算符。Zig 提供了内置的 `@splat`，可以将标量转换为向量；还有 `@reduce` 和数组索引语法，可以将向量转换成标量。向量可以用于向已知固定长度的数组赋值。

```zig
const std = @import("std");
const expectEqual = std.testing.expectEqual;

test "Basic vector usage" {
    // Vectors have a compile-time known length and base type.
    const a = @Vector(4, i32){ 1, 2, 3, 4 };
    const b = @Vector(4, i32){ 5, 6, 7, 8 };

    // Math operations take place element-wise.
    const c = a + b;

    // Individual vector elements can be accessed using array indexing syntax.
    try expectEqual(6, c[0]);
    try expectEqual(8, c[1]);
    try expectEqual(10, c[2]);
    try expectEqual(12, c[3]);

    // The length of a vector can be accessed using ".len"
    try expectEqual(4, a.len);

    // Vectors can be concatenated with "++"
    const d = a ++ b;
    try expectEqual(@Vector(8, i32), @TypeOf(d));
    try expectEqual(@Vector(8, i32){ 1, 2, 3, 4, 5, 6, 7, 8 }, d);
}

test "Conversion between vectors, arrays, and slices" {
    // Vectors can be coerced to arrays, and vice versa.
    const arr1: [4]f32 = [_]f32{ 1.1, 3.2, 4.5, 5.6 };
    const vec: @Vector(4, f32) = arr1;
    const arr2: [4]f32 = vec;
    try expectEqual(arr1, arr2);

    // You can also assign from a slice with comptime-known length to a vector using .*
    const vec2: @Vector(2, f32) = arr1[1..3].*;

    const slice: []const f32 = &arr1;
    var offset: u32 = 1; // var to make it runtime-known
    _ = &offset; // suppress 'var is never mutated' error
    // To extract a comptime-known length from a runtime-known offset,
    // first extract a new slice from the starting offset, then an array of
    // comptime-known length
    const vec3: @Vector(2, f32) = slice[offset..][0..2].*;
    try expectEqual(slice[offset], vec2[0]);
    try expectEqual(slice[offset + 1], vec2[1]);
    try expectEqual(vec2, vec3);
}
```

> TODO talk about C ABI interop
> TODO consider suggesting std.MultiArrayList

### 向量与数组

向量和数组都具有明确定义的**位布局**（bit layout），因此支持彼此间的 `@bitCast`。强制类型转换隐式地执行 `@bitCast`。

数组具有明确定义的**字节布局**（byte layout），而向量则没有，所以在它们之间进行 `@ptrCast` 属于非法行为。

### 解析向量

同样，向量可以被[解析](#解析)：

```zig
const print = @import("std").debug.print;

// emulate punpckldq
pub fn unpack(x: @Vector(4, f32), y: @Vector(4, f32)) @Vector(4, f32) {
    const a, const c, _, _ = x;
    const b, const d, _, _ = y;
    return .{ a, b, c, d };
}

pub fn main() void {
    const x: @Vector(4, f32) = .{ 1.0, 2.0, 3.0, 4.0 };
    const y: @Vector(4, f32) = .{ 5.0, 6.0, 7.0, 8.0 };
    print("{}", .{unpack(x, y)});
}
```
    > zig build-exe destructuring_vectors.zig && ./destructuring_vectors
    { 1, 5, 2, 6 }

## 指针 {alias="Pointers"}

- `*T`
    - 支持解引用（deref）语法：`ptr.*`
    - 支持切片语法：`ptr[0..1]`
    - 支持指针减法：`ptr - ptr`

### 单元素指针 {alias="Single-item Pointers"}

使用 `&x` 获取单元素指针：


## 编译变量 {alias="Compile\_Variables"}

Compile variables are accessible by importing the "builtin" package, which the compiler makes available to every Zig source file. It contains compile-time constants such as the current target, endianness, and release mode.
