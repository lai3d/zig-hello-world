# Zig Game Engines

[中文版](zig-game-engines-zh.md)

## Notable Projects

| Project | Description |
|---|---|
| [Mach](https://github.com/hexops/mach) | Most active Zig game engine, built on WebGPU, cross-platform |
| [Raylib-zig](https://github.com/Not-Nik/raylib-zig) | Zig bindings for Raylib, leveraging Zig's native C interop |
| [zig-gamedev](https://github.com/zig-gamedev/zig-gamedev) | A collection of Zig game development libraries (physics, audio, graphics, etc.) |

## Zig's Unique Value in Game Development

- `comptime` can generate game data structures at compile time with zero runtime overhead
- Native C interop makes integrating existing C/C++ game libraries (SDL, Vulkan, OpenGL) frictionless
- `zig cc` has exceptional cross-compilation capabilities; some projects use Zig to compile C/C++ game code
- No hidden memory allocations, ideal for performance-sensitive game scenarios

## Comparison with Rust Game Engines

Compared to Rust's [Bevy](https://bevyengine.org/) engine, Zig's game engine ecosystem is still in its early stages, but Mach is gaining momentum. Rust's advantage lies in its more mature ecosystem and stronger type safety, while Zig's advantage is a simpler mental model and better C interop.
