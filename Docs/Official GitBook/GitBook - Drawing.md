---
tags: [matcha, docs, gitbook]
source: "https://matcha-latte.gitbook.io/matcha"
origin: "official Matcha GitBook (matcha-latte)"
fetched: 2026-11-29
---

> Source: https://matcha-latte.gitbook.io/matcha (official Matcha GitBook (matcha-latte), fetched 2026-11-29)

# Drawing

#### Example code

The following snippet will display a red square on the user's screen for 5 seconds.

```lua
local square = Drawing.new("Square")
square.Filled = true
square.Color = Color3.fromRGB(255, 0, 0)
square.Position = Vector2.new(20, 20)
square.Size = Vector2.new(200, 200)
square.Visible = true
square.Corner = 20
wait(5)
square:Remove()
```
