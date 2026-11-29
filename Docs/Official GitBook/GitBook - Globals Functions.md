---
tags: [matcha, docs, gitbook]
source: "https://matcha-latte.gitbook.io/matcha"
origin: "official Matcha GitBook (matcha-latte)"
fetched: 2026-11-29
---

> Source: https://matcha-latte.gitbook.io/matcha (official Matcha GitBook (matcha-latte), fetched 2026-11-29)

# Globals Functions

### loadstring / load

```lua
function loadstring(chunk: string, chunkname: string)
```

Loads `chunk` as a Lua function and returns it if compilation is successful. Otherwise, if an error has occurred during compilation, nil followed by the error message will be returned.

### decompile

```lua
function decompile(script: Instance): string
```

Decompiles `Script` and returns the decompiled script. If the decompilation fails, then notify an error message.

### WorldToScreen

```lua
function WorldToScreen(position: Vector3): (Vector2, boolean)
```

### notify

```lua
function notify(message: string, title: string, duration: number)
```

Sends a Matcha notification with a message, title, and duration in seconds

### identifyexecutor

```lua
function identifyexecutor(): string
```

Returns "Matcha" and version

### getscripthash

```lua
function getscripthash(script: Instance): string
```

Returns FNV-1a 64-bit hash of bytecode

### getgetname

```lua
function getgetname(): string
```

Returns the game name

### getscripts

```lua
function getscripts(): { Scripts }
```

Returns all script instances

### getscriptbytecode

```lua
function getscriptbytecode(script: Instance): string
```

Returns the raw bytecode of a script

### base64encode

```lua
function base64encode(data: string): string
```

Encodes a string to Base64 format

### base64decode

```lua
function base64decode(data: string): string
```

Decodes a Base64 string back to normal string
