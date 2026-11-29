---
tags: [matcha, docs, code]
source: "https://github.com/Viero1/roblox-matcha-mcp/blob/HEAD/matcha-loader.luau"
origin: "Viero1/roblox-matcha-mcp (MIT)"
fetched: 2026-11-29
---

> Source: https://github.com/Viero1/roblox-matcha-mcp/blob/HEAD/matcha-loader.luau (Viero1/roblox-matcha-mcp (MIT), fetched 2026-11-29)

# MCP - matcha-loader.luau

```lua
-- Matcha MCP loader — see README.md
_G.MatchaMCP = _G.MatchaMCP or {}
_G.MatchaMCP.BridgeURL = _G.MatchaMCP.BridgeURL or "localhost:16385"
_G.MatchaMCP.MaxScriptMapping = _G.MatchaMCP.MaxScriptMapping or 700

loadstring(game:HttpGet("http://" .. _G.MatchaMCP.BridgeURL .. "/script.luau"))()
```
