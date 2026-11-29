---
tags: [matcha, docs, gitbook]
source: "https://matcha-latte.gitbook.io/matcha"
origin: "official Matcha GitBook (matcha-latte)"
fetched: 2026-11-29
---

> Source: https://matcha-latte.gitbook.io/matcha (official Matcha GitBook (matcha-latte), fetched 2026-11-29)

# UserInputService

## UserInputService

```luau
local UserInputService = game:GetService("UserInputService")
```

## InputBegan

```luau
 UserInputService.InputBegan:Connect(function(input: InputObject, gameProcessed: boolean))
```

## InputEnded

```luau
UserInputService.InputEnded:Connect(function(input: InputObject, gameProcessed: boolean))
```
