---
tags: [matcha, reference, docs]
---

# Doc Sources

Every Matcha documentation source found online (fetched 2026-11-29) and where it lives in this vault. The sources **disagree** in places because they were written at different times. When they conflict, trust the newest dated changelog entry, then test in game.

| Source | Vault folder | Freshness | Strengths |
|---|---|---|---|
| **Official GitBook**: https://matcha-latte.gitbook.io/matcha | `Docs/Official GitBook` (32 pages) | Official, but lags behind the changelog | Class-by-class pages, Fonts list |
| **doc.wabisabi.mom/matcha**: AI-friendly rewrite of the GitBook | `Reference/API` (12 pages) | ~Oct 2026 | Behaviour notes (task.delay no-op, error doesn't raise) |
| **huoadf/matcha-docs**: https://huoadf.github.io/matcha-docs | `Docs/huoadf matcha-docs` (18 pages) | **Newest** (Roblox build `2c6fd5e09aaf4cfa`, 11/17/26) | Full **changelog**, UI Binding, GC guide, VM limitations, FAQ, Hybrid/Pro features |
| **xtvoo/matcha-docs** | `Docs/xtvoo matcha-docs` (21 notes) | Older | Libraries (`bit32`, `buffer`, `utf8`, `vector`, `debug`), test suites, dumper, desync/void examples |
| **Viero1/roblox-matcha-mcp** (MIT) | `Docs/Matcha MCP (Viero1)` (7 notes) | ~2026 | A LuaVM primer for AI, an HTTP-polling bridge design, a working connector script |
| **PEGGLE/MatchaAcademy**: beginner course | `Docs/MatchaAcademy (PEGGLE)` (24 pages) | 2026 | Lua and Roblox fundamentals written for Matcha |
| **sinnerk/run-restaurant-matcha** `docs/` | the [[sinnerk - run-restaurant-matcha]] repo note | Oct 2026 | Verified-in-practice API notes and Luau gotchas |
| docingest.com mirror of the GitBook | not imported (duplicate) | | |

## Known conflicts

| Topic | Says yes | Says no / different |
|---|---|---|
| `UI.AddTab` / `UI.GetValue` menu binding | huoadf (full API), changelog "Support UI integration with lua" (03/18/26) | sinnerk: "Not in Matcha, dies on load" |
| `workspace:Raycast`, `Ray`, `UDim2` | changelog 07/16/26, huoadf | wabisabi docs and sinnerk (older) |
| `gethwid` | changelog 07/16/26 | sinnerk: "not in the docs" |
| `RemoteEvent:FireServer` | changelog 07/20/26, **Pro Hybrid only** | everyone else (non-Pro) |
| `game:HttpGet` | GitBook, MCP primer, 67 vault scripts | huoadf limitations: "not hooked, use `httpget`" |
| `loadstring` on a syntax error | xtvoo: returns `nil, err` | wabisabi, huoadf, sinnerk: always returns a function (newer, so trust these) |
| `getgamename` vs `getgetname` | wabisabi/huoadf: `getgamename` | GitBook/xtvoo: `getgetname` (looks like a typo that was later fixed) |
| `Players.PlayerAdded` | documented | sinnerk: unreliable in practice, so poll instead |

The pages above are mirrors. Re-fetch the live sites for anything after 2026-11-29. The huoadf mirror links its pages at `/<page>/` and publishes `llms-full.txt`. The GitBook offers `llms.txt` and an MCP endpoint at `/matcha/~gitbook/mcp`.
