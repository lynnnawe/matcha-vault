---
tags: [matcha, home]
---

# Matcha Script Vault

This vault collects readable source code for **Matcha**, the external Roblox LuaVM, along with reference notes. It's meant for people and AI agents learning how Matcha scripts are written.

Built 2026-11-29 from public GitHub repositories and the official Matcha docs.

## Start here

- [[For AI Readers]]: how the vault is laid out, the frontmatter schema, and how to search it
- [[Matcha Capabilities]]: **everything Matcha can do**, by category, with tier (Buyer/Pro/Unsafe) and date added
- [[Gotchas & Verified Limits]]: what Matcha does **not** support (read this before writing code)
- [[Matcha API Index]]: one-screen cheat sheet, plus the wabisabi API pages
- [[Lua VM Changelog Timeline]]: when each Lua function was added or fixed
- [[Doc Sources]]: all 6 doc sources found online, how fresh each one is, and where they conflict

## Documentation (mirrored, 114 pages)

- `Docs/Official GitBook`: matcha-latte.gitbook.io, starting at [[GitBook - Getting Started]]
- `Docs/huoadf matcha-docs`: the newest: [[huoadf - Changelogs]], [[huoadf - UI Binding (Menu Binding)]], [[huoadf - GC modding guide]], [[huoadf - VM Limitations & API Differences]], [[huoadf - Frequently Asked Questions (FAQ)]], [[huoadf - Code Examples]]
- `Docs/xtvoo matcha-docs`: libraries, test suites, a dumper, desync examples
- `Docs/Matcha MCP (Viero1)`: [[MCP - matcha-luavm]] primer and the bridge for AI agents
- `Docs/MatchaAcademy (PEGGLE)`: beginner course, starting at [[Academy - Home]]
- `Reference/API`: the wabisabi docs

## Patterns (hand-written)

- [[ESP with Drawing]]
- [[Input & Keybinds]]
- [[Main Loop & Threading]]
- [[Config Save & Load]]
- [[Drawing UI Libraries]]
- [[Memory Reading & Writing]]: memory work: Address → Primitive → CFrame/velocity/flags, bytecode patching, keeping offsets current
- [[Memory & GC Editing]]: quick reference for memory and GC

## Indexes (generated)

- [[By Game]]: scripts grouped by the game they target
- [[By Feature]]: ESP, aimbot, autofarm, keybinds, config, memory, …
- [[Licenses]]: which repos carry a license
- [[Obfuscated & Locked]]: protected scripts, listed by name only

## What's in here

| | |
|---|---|
| Readable scripts | 225 |
| Lines of Lua/Luau | ~181,000 |
| Source repos | 76 |
| Obfuscated / loader-only (metadata only) | 41 |
| Mirrored documentation pages | 114 (from 6 sources) |

## What's not in here, and why

- **Obfuscated or key-locked scripts.** Their authors protected them on purpose, so they're listed in [[Obfuscated & Locked]] with no source.
- **Repos that distribute only `.exe` files** ("free Matcha", "cracked Matcha"). These are common malware lures, so none were cloned.
- **Exact duplicates.** Files whose content matches another file are recorded on the repo note only.

> [!warning] Licensing
> Only 10 of the source repos have a license (MIT, GPL-3.0 or Apache-2.0). The rest are public but **all rights reserved**: reading and learning from them is fine, republishing them is not. Every script note records its license and links back to the original.
