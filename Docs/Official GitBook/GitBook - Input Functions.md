---
tags: [matcha, docs, gitbook]
source: "https://matcha-latte.gitbook.io/matcha"
origin: "official Matcha GitBook (matcha-latte)"
fetched: 2026-11-29
---

> Source: https://matcha-latte.gitbook.io/matcha (official Matcha GitBook (matcha-latte), fetched 2026-11-29)

# Input Functions

List of key codes can be found here: https\://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes

### setrobloxinput

```lua
function setrobloxinput(state: boolean): nil
```

This function toggles sending inputs to the game.

### isrbxactive

```lua
function isrbxactive(): bool
```

This function will return if your current window is Roblox.

### setclipboard

```lua
function setclipboard(value: string): nil
```

### keyrelease

```lua
function keyrelease(keycode: int): nil
```

### keypress

```lua
function keypress(keycode: int): nil
```

### iskeypressed

```lua
function iskeypressed(keycode: int): bool
```

### ismouse1pressed

```lua
function ismouse1pressed(): bool
```

### ismouse2pressed

```lua
function ismouse2pressed(): bool
```

### mouse1press

```lua
function mouse1press(): nil
```

### mouse1release

```lua
function mouse1release(): nil
```

### mouse1click

```lua
function mouse1click(): nil
```

### mouse2press

```lua
function mouse2press(): nil
```

### mouse2release

```lua
function mouse2release(): nil
```

### mouse2click

```lua
function mouse2click(): nil
```

### mousemoveabs

```lua
function mousemoveabs(x: int, y: int): nil
```

### mousemoverel

```lua
function mousemoverel(x: int, y: int): nil
```

### mousescroll

```lua
function mousescroll(amount: int): nil
```
