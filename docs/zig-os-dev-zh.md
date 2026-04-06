# 用 Zig 开发操作系统

[English Version](zig-os-dev-en.md)

## 为什么 Zig 适合写 OS

- **无标准库依赖** —— 可以用 `--freestanding` 模式，不链接 libc
- **无隐藏内存分配、无隐藏控制流** —— 行为完全可预测
- **内联汇编支持** —— 直接操作硬件
- **精确控制内存布局** —— packed struct、对齐控制
- **交叉编译开箱即用** —— 轻松为不同架构构建内核

## 知名的 Zig OS 项目

| 项目 | 说明 |
|---|---|
| [pluto](https://github.com/ZystemOS/pluto) | 用 Zig 写的 x86 内核 |
| [RetrOS-32](https://github.com/Renjian-bucworker/RetrOS-32) | Zig 写的 32 位操作系统 |

此外，**Linux 内核从 6.1 开始支持用 Zig 编译内核模块**，侧面说明了 Zig 在系统编程领域的地位。

## 与 Rust 写 OS 的对比

| | **Zig** | **Rust** |
|---|---|---|
| 裸机开发体验 | 天生接近裸机，非常自然 | 需要 `#![no_std]` + 大量 `unsafe` |
| 内联汇编 | 语法简洁直观 | 稳定但语法较复杂 |
| C 互操作 | 原生支持，零摩擦 | 需要 FFI 绑定 |
| 安全保证 | 依赖开发者自律 | 借用检查器提供编译期保障 |
| 生态 | OS 开发社区较小 | 有 Redox OS 等成熟项目 |

**总结：** Zig 写 OS 比 Rust 更自然流畅，因为它天生就是为接近硬件的场景设计的。Rust 的优势在于即使在 OS 开发中，安全代码部分仍然有编译器保障。
