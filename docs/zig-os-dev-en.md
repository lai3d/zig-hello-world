# OS Development with Zig

[中文版](zig-os-dev-zh.md)

## Why Zig is Great for OS Development

- **No standard library dependency** — use `--freestanding` mode, no libc linking needed
- **No hidden memory allocations, no hidden control flow** — fully predictable behavior
- **Inline assembly support** — direct hardware manipulation
- **Precise memory layout control** — packed structs, alignment control
- **Cross-compilation out of the box** — easily build kernels for different architectures

## Notable Zig OS Projects

| Project | Description |
|---|---|
| [pluto](https://github.com/ZystemOS/pluto) | An x86 kernel written in Zig |
| [RetrOS-32](https://github.com/Renjian-bucworker/RetrOS-32) | A 32-bit operating system written in Zig |

Additionally, **the Linux kernel supports compiling kernel modules with Zig since version 6.1**, which speaks to Zig's standing in systems programming.

## Comparison with Rust for OS Development

| | **Zig** | **Rust** |
|---|---|---|
| Bare-metal experience | Naturally close to bare metal, very intuitive | Requires `#![no_std]` + heavy use of `unsafe` |
| Inline assembly | Concise, intuitive syntax | Stable but more complex syntax |
| C interop | Native support, zero friction | Requires FFI bindings |
| Safety guarantees | Relies on developer discipline | Borrow checker provides compile-time guarantees |
| Ecosystem | Smaller OS dev community | Mature projects like Redox OS |

**Summary:** Writing an OS in Zig feels more natural than in Rust, as Zig was designed from the ground up for close-to-hardware scenarios. Rust's advantage is that even in OS development, safe code sections still benefit from compiler guarantees.
