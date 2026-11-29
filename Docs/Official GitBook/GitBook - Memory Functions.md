---
tags: [matcha, docs, gitbook]
source: "https://matcha-latte.gitbook.io/matcha"
origin: "official Matcha GitBook (matcha-latte)"
fetched: 2026-11-29
---

> Source: https://matcha-latte.gitbook.io/matcha (official Matcha GitBook (matcha-latte), fetched 2026-11-29)

# Memory Functions

> [!warning]
&#x20;You must allow unsafe LuaU execution before using these functions


### Memory Types

<table><thead><tr><th valign="middle">Memory Types</th><th>Returns</th></tr></thead><tbody><tr><td valign="middle">int</td><td>int</td></tr><tr><td valign="middle">float</td><td>number</td></tr><tr><td valign="middle">double</td><td>number</td></tr><tr><td valign="middle">byte</td><td>int</td></tr><tr><td valign="middle">string</td><td>string</td></tr><tr><td valign="middle">uintptr_t</td><td>int</td></tr></tbody></table>

### getbase <a href="#set-fast-flag" id="set-fast-flag"></a>

```lua
function getbase(): int
```

Return `RobloxPlayerBeta.exe` base address.

### memory\_write

> [!warning]
Ensure both memory address and address value are the correct type before writing to it. Improper usage may cause unexpected and dangerous behavior


```lua
memory_write(memoryType: string, address: int, value: Any): nil
```

### memory\_read

```lua
memory_read(memoryType: string, address: int): Any
```
