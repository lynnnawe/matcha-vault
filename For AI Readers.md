---
tags: [matcha, meta]
---

# For AI Readers

## Layout

```
00 Home.md                  entry point
For AI Readers.md           this file
Reference/
  Matcha Capabilities.md    every function by category, with tier and date added
  Gotchas & Verified Limits.md
  Lua VM Changelog Timeline.md
  Doc Sources.md            which doc source to trust, and where they conflict
  Matcha API Index.md       one-screen cheat sheet
  API/*.md                  wabisabi docs, one page per section (mirrored)
Docs/<source>/*.md          every other doc source, mirrored page by page;
                            note names are prefixed GitBook / huoadf / xtvoo / MCP / Academy
Patterns/*.md               hand-written explanations with minimal examples
Scripts/<Game or Category>/<file> (<author>).md
                            one note per source file, full source in a ```lua block
Repos/<owner> - <repo>.md   README, extra docs and file list for each repo
Index/                      By Game, By Feature, per-game and per-feature lists,
                            Licenses, Obfuscated & Locked
```

## Script note schema

Every note in `Scripts/` starts with YAML frontmatter:

```yaml
title: "file.lua"          # original filename
repo: "owner/name"
author: "owner"            # GitHub owner, not necessarily the person who wrote it
source: "https://github.com/..."   # link to the original file
path: "dir/file.lua"       # path inside the repo
game: "Murder Mystery 2"   # empty if universal or unknown
category: "..."            # the folder the note lives in
license: "MIT License"     # or "none (all rights reserved by default)"
lines: 812
features: [esp, keybinds, config-save]
tags: [matcha, script, esp, ...]
```

The source follows a `## Source` heading in a fenced `lua` block. The fence gets longer (```` ```` ````) when the code itself contains triple backticks.

## How to use it

1. **Learn the API surface first.** Read [[Matcha Capabilities]] and [[Gotchas & Verified Limits]]. When sources disagree, [[Doc Sources]] says which one is newer. Many scripts here were written for other executors, or written by AI, and call functions Matcha doesn't have (`Instance.new`, `FireServer`, `Humanoid.WalkSpeed`, `task.delay`, …). Don't copy a pattern until you've checked it against the docs.
2. **Find examples by feature.** `Index/<feature>.md` lists every script that uses a feature, largest first. Feature tags come from keyword matching, so treat them as hints.
3. **Prefer the well-documented repos.** These include design notes beside their code:
   - `sinnerk/run-restaurant-matcha`: verified API notes, Luau gotchas, architecture docs
   - `adorablewhale/insui`: a UI library with a full API doc
   - `YoungSlaves/matchaUI`: a UI library with an `LLM.md` written for AI consumers
   - `phisch90/matchattax-library`: a library with a `CLAUDE.md` design guide
   - `PEGGLE/*`: the CFrame/flags, utility-register and PeggleUI repos
4. **Search with grep or ripgrep** over `Scripts/`. Notes are plain Markdown, so `rg -l "memory_read" Scripts` works.

## Caveats

- Scripts are kept exactly as their authors wrote them. Many are unfinished, buggy or game-version-specific. Nothing here was run or tested.
- Game assignment comes from file and repo names and can be wrong. `Universal & Misc` means no game was detected.
- `author` is the repo owner. Some repos re-upload other people's work and say so in their READMEs (see the notes in `Repos/`).
