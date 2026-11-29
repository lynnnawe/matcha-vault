---
tags: [matcha, docs, mirror]
source: "https://github.com/xtvoo/matcha-docs/blob/HEAD/LuaU-Environment/MemoryFunctions.md"
origin: "xtvoo/matcha-docs"
fetched: 2026-11-29
---

> Source: https://github.com/xtvoo/matcha-docs/blob/HEAD/LuaU-Environment/MemoryFunctions.md (xtvoo/matcha-docs, fetched 2026-11-29)

# Memory Functions

## `memory_write`

```luau
function memory_write(type: string, address: number, value: any)
```

Writes a value to a specific memory address.

- `type`: The type of value to write (e.g., `"float"`, `"double"`, `"int"`).
- `address`: The memory address to write to.
- `value`: The value to write.

## `memory_read`

```luau
function memory_read(type: string, address: number): any
```

Reads a value from a specific memory address.

- `type`: The type of value to read (e.g., `"float"`, `"double"`, `"int"`).
- `address`: The memory address to read from.
