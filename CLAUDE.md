# CLAUDE.md

## Project Overview

A simple Zig hello world project for learning and comparing Zig with Rust.

## Build & Run

```bash
zig build        # Build the project
zig build run    # Build and run
```

## Project Structure

```
src/main.zig     # Entry point
build.zig        # Build configuration
docs/            # Zig vs Rust comparison docs (zh/en)
```

## Conventions

- Zig source files go in `src/`
- Documentation goes in `docs/`
- Build artifacts are in `zig-out/` and `.zig-cache/` (gitignored)
