# Zig 游戏引擎

[English Version](zig-game-engines-en.md)

## 主要项目

| 项目 | 说明 |
|---|---|
| [Mach](https://github.com/hexops/mach) | 最活跃的 Zig 游戏引擎，基于 WebGPU，跨平台 |
| [Raylib-zig](https://github.com/Not-Nik/raylib-zig) | Raylib 的 Zig 绑定，利用了 Zig 原生 C 互操作的优势 |
| [zig-gamedev](https://github.com/zig-gamedev/zig-gamedev) | 一套 Zig 游戏开发库集合（物理、音频、图形等） |

## Zig 在游戏开发中的独特价值

- `comptime` 可以在编译期生成游戏数据结构，零运行时开销
- 原生 C 互操作让接入现有的 C/C++ 游戏库（SDL、Vulkan、OpenGL）毫无摩擦
- `zig cc` 的交叉编译能力极强，一些项目用 Zig 来编译 C/C++ 游戏代码
- 无隐藏内存分配，适合对性能敏感的游戏场景

## 与 Rust 游戏引擎对比

相比 Rust 的 [Bevy](https://bevyengine.org/) 引擎，Zig 的游戏引擎生态还比较早期，但 Mach 的发展势头不错。Rust 的优势在于更成熟的生态和更强的类型安全，而 Zig 的优势在于更简单的心智模型和更好的 C 互操作。
