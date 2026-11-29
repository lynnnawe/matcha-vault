---
repo: "sinnerk/run-restaurant-matcha"
url: "https://github.com/sinnerk/run-restaurant-matcha"
license: "none (all rights reserved by default)"
updated: ""
stars: 0
tags: [matcha, repo]
---

# sinnerk/run-restaurant-matcha

> 

- **GitHub:** https://github.com/sinnerk/run-restaurant-matcha
- **License:** none (all rights reserved by default)

## Scripts

- [[RunRestaurant (sinnerk)]] — `dist/RunRestaurant.lua` (3390 lines)
- [[RunRestaurant_Matcha_v3 (sinnerk)]] — `legacy/RunRestaurant_Matcha_v3.lua` (597 lines)
- [[00_boot (sinnerk)]] — `src/00_boot.lua` (381 lines)
- [[10_caps (sinnerk)]] — `src/10_caps.lua` (417 lines)
- [[12_keymap (sinnerk)]] — `src/12_keymap.lua` (252 lines)
- [[15_input (sinnerk)]] — `src/15_input.lua` (169 lines)
- [[20_move (sinnerk)]] — `src/20_move.lua` (318 lines)
- [[25_world (sinnerk)]] — `src/25_world.lua` (471 lines)
- [[30_act (sinnerk)]] — `src/30_act.lua` (551 lines)
- [[35_jobs (sinnerk)]] — `src/35_jobs.lua` (132 lines)
- [[40_ui (sinnerk)]] — `src/40_ui.lua` (310 lines)
- [[50_jobs_world (sinnerk)]] — `src/50_jobs_world.lua` (123 lines)
- [[60_main (sinnerk)]] — `src/60_main.lua` (229 lines)
- [[spec (sinnerk)]] — `tests/spec.luau` (595 lines)
- [[stub (sinnerk)]] — `tests/stub.luau` (251 lines)
- [[DumpScripts (sinnerk)]] — `tools/DumpScripts.lua` (229 lines)
- [[Recon (sinnerk)]] — `tools/Recon.lua` (409 lines)

## README

## Run a Restaurant! — Matcha toolkit

**v5.1.0** · Matcha LuaVM · place `121042`

A module-based automation toolkit for *Run a Restaurant!*, built only on APIs that Matcha
actually exposes. It is a foundation with real, working pieces and clearly-marked gaps —
not a finished bot that pretends to be one.

```
dist/RunRestaurant.lua   <- paste this into Matcha and execute
```

Press **INSERT** for the menu.

---

### Status in one table

| Area | State |
|---|---|
| Capability probe (what works in this build) | done |
| Focus-gated input | done |
| Movement: position write **and** walk-mode fallback | done |
| Sliced world scan (64k instances, no freeze) | done |
| Prompt / ClickDetector / GUI-button interaction | done |
| Prompt activation observed (`ProximityPromptService`) | done, falls back to camera geometry |
| Correct `KeyCode` → VK translation | done (v5.0.0 pressed numpad keys) |
| Job scheduler with weights and backoff | done |
| Drawing menu | done |
| Passive jobs: quests, spin, harvest, shops, fisherman, corn maze, gnome | done, names confirmed from the live place |
| Restaurant state machine (seat / cook / serve / clean / cash) | **blocked — see below** |
| Economy, fishing, pets, market | **blocked — see below** |

---

### Why the restaurant part is not written yet

The previous versions (v1–v3, kept in `legacy/`) were built on `UI.AddTab`, `UI.GetValue`
and `remote:FireServer(...)`. None of those exist in Matcha. v3 was a 22 KB file that threw
on line 472 and never executed a single farm tick.

This version starts from measurement instead. Scanning the live place turned up something
that changes the whole design:

> The entire workspace contains **20 ProximityPrompts**, and not one of them is a stove,
> pot, sink, table or customer. There is also exactly **one RemoteEvent** in the whole map
> (`__THINGS.__REMOTES.__INTRO`).

So cooking cannot be automated by firing a remote (they do not exist / are not emulated) and
cannot be driven by a station prompt that is visible at scan time (there is none). The
interaction almost certainly lives in the **Backpack** (tools) or **PlayerGui**, neither of
which the original scan touched.

Two tools close that gap, in this order:

**1. `tools/DumpScripts.lua`** — decompiles the client's own scripts. `getscripts()` +
`decompile()` returns the LocalScripts and ModuleScripts that handle prompts, tools and
menus, which is exactly where "how do I cook" is answered. It writes
`scripts/findings.txt`: object names, remote names, key codes and class names, with no
source code in it, so that one file is safe to commit. The `.lua` files it also writes
stay on your machine — decompiled game code is not ours to publish.

**2. `tools/Recon.lua`** — behavioural fallback if script source is not available. Run it
in-game for 90 seconds while you play a normal round, then commit the output:

```powershell
## after Matcha writes recon.txt to its workspace folder
copy "<matcha workspace>\recon.txt" diagnostics\recon.txt
git add diagnostics/recon.txt
git commit -m "diagnostics: live recon capture"
git push
```

With either file, the restaurant modules get written against real names — the same way the
eight world jobs already are.

---

### What runs today

On load the toolkit:

1. **probes the environment** — executor, place id, missing globals, whether
   `HumanoidRootPart.Position` writes survive the server, whether prompts expose
   `KeyboardKeyCode` / `HoldDuration` / `Exclusivity`, whether `ReplicatedStorage`,
   `Backpack` and `PlayerGui` are reachable, what tools are in the bag, and which GUI
   buttons are visible
2. **scans the world** in 7 ms slices, indexing every prompt and click detector
3. **observes prompt activation** — if `ProximityPromptService` is exposed, the toolkit
   knows which prompt is active and whether a press actually triggered it
4. **starts the job loop** — quests, spin wheel, harvest minigame, harvest shop, shop,
   fisherman, corn maze door, secret gnome

Movement picks itself: if position writes stick it teleports, otherwise it holds `W` and
steers the camera with right-mouse drag until `WorldToScreen` puts the target in the middle
of the screen. That fallback is why this should survive places that reject position writes.

Prompts are pressed with their own key code, translated from Roblox's ASCII-flavoured
`Enum.KeyCode` to the Windows VK the OS expects (`E` is 101 in Roblox, `0x45` to Windows).
A prompt with a real hold duration gets a real hold, and a press only counts as successful
when the engine confirms it.

Every key press and click is gated on `isrbxactive()`. If you alt-tab, the bot stops
pressing things instead of typing into Discord.

---

### Menu

```
Status          live world / movement / interaction / job counters
Job toggles     one switch per job
Movement        allow position writes vs walk only
System          focus gate, log to file
Actions         rescan, run probe, write report, save config, stop
```

`Write report file` produces `runrestaurant_report.txt` in the Matcha workspace: capability
report, movement and interaction stats, per-job results, every live prompt with coordinates,
and the log tail. That file is the fastest way to tell what is wrong.

---

### Repository layout

```
dist/RunRestaurant.lua        built single-file release (the thing you run)
src/                          the modules, concatenated in filename order
  00_boot.lua                 namespace, log, config, utilities, GUI geometry
  10_caps.lua                 capability probe (prompts, tools, backpack, PlayerGui)
  12_keymap.lua               Enum.KeyCode -> Windows virtual-key
  15_input.lua                keyboard/mouse, focus gate, screen-space clicks
  20_move.lua                 writes, walking, camera steering, unstuck
  25_world.lua                sliced world snapshot + name matching + GUI buttons
  30_act.lua                  prompts, click detectors, GUI clicks, activation watch
  35_jobs.lua                 scheduler
  40_ui.lua                   Drawing menu
  50_jobs_world.lua           the eight confirmed jobs
  60_main.lua                 boot, loops, report
tests/                        Luau suite: stub, spec, generated build
tools/DumpScripts.lua         decompile client scripts, extract findings (run this first)
tools/Recon.lua               behavioural recon fallback
docs/MATCHA-API.md            verified API surface — read before writing code
docs/ROBLOX-ENGINE.md         prompts, detectors, tools, GUI, streaming — engine facts
docs/LUAU-NOTES.md            language traps that shaped the code
docs/GAME-MODEL.md            what the place contains, from the dump
docs/ARCHITECTURE.md          module contracts, roadmap, known weak points
legacy/                       v1-v3, kept for reference, does not run
diagnostics/                  recon output goes here
```

Build, check and test:

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1     # src -> dist
powershell -ExecutionPolicy Bypass -File check.ps1     # parse every file as Lua 5.1
node tools\lint.js                                     # forbidden APIs + silent globals
powershell -ExecutionPolicy Bypass -File run-tests.ps1 # execute src in Luau, 48 assertions
```

`check.ps1` parses with a Lua 5.1 grammar and `tools/lint.js` fails the build on
`Instance.new`, `FireServer`, `WorldToViewportPoint`, `task.delay`, `task.defer`,
`CharacterAdded`, `gethwid`, on any assignment to an undeclared global, and on a combined
chunk that gets too close to Lua's 200-local limit.

`run-tests.ps1` runs the real modules in a real Luau VM (0.744) against
`tests/spec.luau`, with `tests/stub.luau` standing in for Roblox. Set `LUAU_EXE` if the
CLI is not at `%USERPROFILE%\tools\luau\luau.exe`. A pass there means the key mapping,
projection, prompt-flag reading, exclusivity logic and GUI click routing actually compute
the right answers — not just that the files parse.

---

### Rules this codebase follows

1. **Verified API only.** If it is not in `docs/MATCHA-API.md`, it does not go in `src/`.
   The doc has a "things that do NOT exist" table for a reason.
2. **Probe, do not assume.** Anything build- or place-dependent is measured at startup.
3. **No silent failures.** A job returns `true` only when something changed; otherwise it
   returns a string that shows up in the menu and the report.
4. **Never block the render path.** Drawing and scanning run on `RenderStepped`; work that
   waits runs on a worker thread.
5. **This repo is public.** The pre-commit hook blocks secrets, personal paths, emails and
   files over 2 MB. Run `tools/scan-history.ps1` before making anything public elsewhere.
6. **`src/` is a Lua 5.1 subset.** `check.ps1` gates on a 5.1 parser, so no `continue`, `+=`,
   `//`, string interpolation or generalized iteration — even though the Luau CLI used by the
   tests accepts them. `docs/LUAU-NOTES.md` lists the rest of the traps.
7. **A press that is not confirmed is a failure.** Every interaction either observes the
   result or reports `false, reason`; nothing returns `true` because a call did not throw.

---

### Changelog

| Version | Notes |
|---|---|
| v5.1.0 | Fixes the prompt key bug (`Enum.KeyCode` is ASCII, not VK — v5.0.0 pressed numpad keys). Adds `12_keymap`, prompt activation observed through `ProximityPromptService`, exclusivity-aware presses, held camera drag during walks, GUI button scanning and clicking, a Luau test suite (48 assertions), `tools/DumpScripts.lua`, and the engine/language notes. |
| v5.0.0 | Module rewrite. Capability probe, dual-mode movement, sliced world scan, scheduler, Drawing menu, eight confirmed world jobs. Restaurant logic deliberately not faked. |
| v4.2.0 | Separate repo (`sinnerk/roblox-matcha-autofarm`). Prompt-first targeting, drawn GUI, capability probe, telemetry. Superseded by this repo. |
| v3.0 | `UI.AddTab` based, threw on load. Kept in `legacy/`. |
| v2.0 / v1.0 | Earlier attempts, same fatal assumptions. `legacy/`. |

## Doc: diagnostics/README.md

### diagnostics

Output from `tools/Recon.lua` goes here.

```
copy "<matcha workspace>\recon.txt" diagnostics\recon.txt
```

The capture is a few hundred KB of action surfaces (prompts, click detectors, tools, GUI
text, values, nearby parts) — not the 64k-instance tree. It is the difference between
guessing at cooking and writing the restaurant module against real names.

Commit it. It is game data, contains no personal information, and the pre-commit hook still
scans it.

## Doc: docs/ARCHITECTURE.md

### Architecture

Three audiences for this file: me in six months, another model picking this up cold, and
whoever is debugging at 2am. It explains what each module guarantees, why it is built the
way it is, and where the remaining game knowledge has to come from.

---

#### 1. The constraint that shapes everything

Matcha is an external emulator, not an injector. From the official docs
(`doc.wabisabi.mom/matcha`, verified 2026-10-25):

> Matcha **is not an executor** — it does not hook any functions in the Roblox engine.
> Instead it emulates them externally ... it has no direct access to internal Roblox API
> functions.

Concretely, that removes four things every normal autofarm assumes:

| Assumed capability | Reality | Consequence for the design |
|---|---|---|
| `Instance.new` | absent | every pixel is `Drawing` or an existing instance |
| `RemoteEvent:FireServer` | not emulated | no packet-level automation, ever |
| `Humanoid:MoveTo` / `.WalkSpeed` | absent (only `Health`, `MaxHealth`) | movement is either a position write or injected keys |
| `Camera:WorldToViewportPoint` | absent | `WorldToScreen(pos) -> (Vector2, bool)` |

The place itself reinforces this: the entire workspace contains **one** `RemoteEvent`
(`__THINGS.__REMOTES.__INTRO`). There is no cooking remote to fire even if firing worked.

So every job must reach its goal through one of four doors:

1. **walk there and press the prompt's own key** (`ProximityPrompt`)
2. **walk there and click the part** (`ClickDetector`)
3. **equip a hotbar tool and press its number** (only if the tool is already in the hotbar)
4. **click the button the player would click** (`PlayerGui`, via `AbsolutePosition`)

Anything that cannot be expressed as one of those is not automatable in this build, and the
modules below say so out loud instead of failing silently.

---

#### 2. Module map

Build order matters — `build.ps1` concatenates these in filename order into one file.

| Module | Owns | Guarantee |
|---|---|---|
| `00_boot` | namespace, logging, config, utilities | nothing throws at the top level; config persists across runs |
| `10_caps` | capability probe | every later module reads facts, not assumptions |
| `12_keymap` | `Enum.KeyCode` → VK translation | a prompt's key is pressed on the key the engine meant, not the ASCII value |
| `15_input` | keyboard/mouse injection | no input leaves the process unless Roblox is foreground |
| `20_move` | locomotion | reaches a target with writes *or* walking, and says which |
| `25_world` | world snapshot | the place never freezes, even at 64k instances |
| `30_act` | interaction | a prompt press is confirmed or reported as unconfirmed |
| `35_jobs` | scheduler | highest-value ready job runs; failures back off |
| `40_ui` | menu | usable without `Instance.new`; reads input only |
| `50_jobs_world` | the proven jobs | each target exists in the place by name |
| `60_main` | wiring | render path never blocks on game work |

##### Why the probe exists (`10_caps`)

v1–v3 died because someone assumed an API existed. The probe answers the dangerous
questions once, at startup, and records the answers:

- does a position write **stick**, or does the server snap the character back?
- does `HumanoidRootPart.Position` exist as a writable field at all?
- is `Camera.CFrame` readable (needed for anything camera-relative)?
- are `ProximityPrompt` fields readable (`KeyboardKeyCode`, `HoldDuration`,
  `MaxActivationDistance`)?
- is `ReplicatedStorage` populated? is there a `Backpack`? a `PlayerGui`?

The position-write test is deliberate: it moves the character up 3 studs, waits 220 ms,
reads it back, then restores. If the write survives, write-mode movement is safe to use. If
not, the bot silently switches to walking. That single measurement is the difference
between a tool that works in one game and a tool that works generally.

##### Why movement has two modes (`20_move`)

Write mode is instant and silent, but a place with server-side position checks will revert
it — and the revert is invisible unless you read the position back afterwards. So
`Move.writePosition` always verifies, and `Move.goto` falls through to `Move.walkTo` when
writes do not stick.

Walk mode steers the way a human does, using only documented calls:

```
mouse2press()                      -- hold right mouse to look
WorldToScreen(target) -> screen xy
mousemoverel((screenX - cx) * k, (screenY - cy) * k)
hold W until distance <= tol
```

Off-screen targets (behind camera) return `(0,0), false`, so the loop sweeps sideways in
fixed steps until the target projects, rather than spinning blindly. Progress is tracked and
`Move.unstick` jumps and strafes after 900 ms of no movement.

##### Why the snapshot is sliced (`25_world`)

`GetDescendants()` on this workspace returns ~64,000 instances. Reading `ClassName` on all
of them in one frame drops the client to single-digit FPS or freezes it outright. The
scanner therefore builds a queue and processes ~7 ms per frame, so the menu keeps drawing
while the map is indexed.

Roots are `Workspace`, `ReplicatedStorage`, `ReplicatedFirst`, `Backpack`, `PlayerGui` and
the local `Character`. The last three matter because tools and on-screen state are how a
restaurant game usually communicates, and a workspace-only scan cannot see them.

##### Why prompts are re-read live (`World.livePrompts`)

A prompt attached to a customer moves. A cached `Position` from scan time would send the bot
to where that customer was thirty seconds ago. `livePrompts()` re-reads the anchor position
per call; with 20 prompts that is free.

##### Why there is a key-code table (`12_keymap`)

`Enum.KeyCode` is not a virtual-key code. It reuses ASCII, so `Enum.KeyCode.E.Value` is
`101`, and `keypress(101)` presses numpad-5 — the prompt never opens and nothing in the log
says why. `12_keymap` maps Roblox codes onto VK codes and prefers `.Name` over `.Value`
because the name is authoritative. The same table feeds movement keys, so `15_input` and
`30_act` cannot drift apart.

##### Why activation is observed, not assumed (`Act.watch`)

Roblox shows at most one prompt per key (`OnePerButton`) or one in total
(`OneGlobally`), and decides by camera direction. A press aimed at the wrong prompt is
swallowed without an error. `ProximityPromptService.PromptShown` / `PromptHidden` /
`PromptTriggered` turn that into events: when the service is exposed, "is mine active"
and "did the press land" stop being heuristics. When it is not, `Act.competitors` answers
the same question from camera geometry, and `strict` mode refuses to press at all rather
than trigger a neighbour.

##### Why GUI buttons are a first-class surface (`World.guiButtons`, `Act.clickGui`)

`PlayerGui` is where the game keeps everything with no part and no prompt: shops, cooking
menus, upgrades. `GuiObject.AbsolutePosition` and `AbsoluteSize` are already in screen
pixels, which is the same space `mousemoveabs` uses, so a button can be clicked at
`centre = AbsolutePosition + AbsoluteSize/2`. Visibility is checked up the whole ancestor
chain (`Util.guiShown`), because a button's own `Visible` stays `true` inside a hidden
frame or a disabled `ScreenGui`. This is the only path that reaches GUI-driven systems.

##### Why the scheduler separates weight from cooldown (`35_jobs`)

Weight is "how much does this matter right now", cooldown is "how often may it run". A job
that finds nothing returns a string and retries in under a second; a job that acted gets its
full cooldown. Failures multiply the cooldown by up to 6× so a broken job cannot starve the
others by spinning.

---

#### 3. What is proven, and what is not

**Proven by the place dump:** the 20 prompts, the 18 click detectors, the 4 restaurants, the
named NPCs, the shops, the one RemoteEvent.

**Proven by the docs:** the API surface in `MATCHA-API.md`.

**Proven by execution:** `src/` is parsed as Lua 5.1 by `check.ps1` (13 files), linted by
`tools/lint.js` (forbidden APIs, silent globals, chunk-local budget), and the seven
client-independent modules are executed in a real Luau VM by `run-tests.ps1` — 48
assertions covering key mapping, projection, prompt flags, exclusivity, GUI geometry,
click routing and observed prompt activation. A green run means the logic is correct, not just parseable.

**Not yet proven:** none of it has run inside Roblox. `10_caps` exists to convert the
remaining assumptions into facts on the first launch.

**Not known:** how cooking, serving, seating and cleaning are actually triggered. See
`GAME-MODEL.md`. `tools/DumpScripts.lua` is the intended answer — `getscripts()` +
`decompile()` returns the client's own interaction code, which is where the prompt
handlers and GUI wiring live. Until that or `diagnostics/recon.txt` exists, any
"restaurant job" would be fiction, so there isn't one.

---

#### 4. How to add a job

```lua
RR.Jobs.add({
  id       = "restaurant.cook",
  label    = "cook",
  weight   = 9,                    -- higher runs first
  cooldown = 1.5,                  -- seconds
  enabled  = function()            -- optional; defaults to config toggle
    return RR.Cfg.get("job.cook", true) == true
  end,
  run      = function()
    local p = findPrompt("Stove")   -- must return an entry from World.livePrompts
    if not p then return "no stove" end
    local ok, why = RR.Act.prompt(p, { tol = 5 })
    return ok and true or ("failed: " .. why)
  end,
})
```

Rules that keep jobs honest:

- return `true` only when something actually changed; return a **string** otherwise and it
  lands in the job table and the report
- never `wait` longer than the job's cooldown budget
- never assume a name exists — `find` returns `{}`, `nearest` returns `nil`
- never call `World.scan()` from inside a job; use the rescan job

---

#### 5. Roadmap: the modules that make it beat the game

Ordered by dependency, not by importance. Each one lists the evidence needed before it can
be written truthfully.

##### 5.1 Restaurant state machine — *blocked on recon*

The four restaurants (`Restaurant_42`, `_58`, `_68`, `_69`) each carry an `Entities` folder.
Empirically confirmed entities: `Cash Register`, `Rusty Fridge`, `Piano`, `Trading Booth`,
`Pirate Trading Booth`, `Basement Guy`. **No cooking station prompts exist**, which means
either the station prompts spawn with a tool equipped, or cooking happens through the
backpack tool, or through GUI buttons.

Needed from recon: the tool list, the PlayerGui text while standing at a stove, and any
prompt that appears mid-order. `tools/DumpScripts.lua` answers all three faster than
behavioural capture, because the client's own prompt handlers and GUI wiring are in the
source.

##### 5.2 Identity: which restaurant is mine

A job must never cook in someone else's plot. Candidate signals: a `StringValue`/`ObjectValue`
holding the player's plot, a `Highlight` on the owned model, or the plot whose `Entities`
folder already contains this player's name. Recon captures values and highlights for exactly
this reason.

##### 5.3 Customer lifecycle

Seat → order → cook → serve → clean → cash is a state machine per customer, not a loop of
independent actions. The scheduler model above is deliberately *stateless per tick*, so
this module keeps its own table keyed by customer instance address, with a "last seen"
timeout. Without remote access there is no event to subscribe to, so state is derived from
position and prompt presence.

##### 5.4 Passive systems (already partly live)

Daily quests, harvest minigame, shops, fisherman, spin wheel, corn maze, secret gnome — the
prompt jobs in `50_jobs_world.lua` already cover these, because the names are confirmed.

##### 5.5 Economy systems — *blocked on recon*

`Shop`, `StationsMerchant`, `BaitMerchant`, `PetMerchant`, `BlackMarket`, `GlobalMarket`,
`LimitedItemStands`, `FireworkNodes`. None of these expose prompts in the dump. Either
case is now covered: `Act.clickDetector` for a stand, `World.findGui` +
`Act.clickGuiNamed` for a menu. The remaining unknown is *when* a menu is open, which is
what `Caps.probe`'s GUI section reports (screen names and button labels) on first run.

##### 5.6 Fishing — *partially unblocked*

`DeepFishingLocations` (19) and `Spots` (19) exist as parts. `BaitMerchant` sells bait.
The cast action is unknown; if it is a tool, the tool name from recon finishes it.

##### 5.7 Pets — *partially unblocked*

`Pets` (116 instances) plus `PetMerchant` and click detectors on `Pets.Model`. Click-to-equip
is plausible and testable today.

##### 5.8 Anti-idle and session hygiene

`isrbxactive` gating already prevents input leaking. A long session also needs: re-anchor
after teleport, rescan on `WorldZones` change, and a watchdog that stops the toolkit if the
character has not moved for 60 s with jobs enabled.

---

#### 6. Known weak points

1. `Move.lookAt` assumes right-mouse drag rotates the camera the default way. `CameraType`
   is reported by the probe now, but a place that locks first-person still defeats manual
   steering; walk mode then fails instead of looping forever.
2. A prompt press is only meaningful when the target owns the input slot. `strict` mode and
   `Act.watch` cover that, but without `ProximityPromptService` the geometry fallback can be
   wrong when two prompts project to nearly the same pixel.
3. GUI clicks do not model occlusion. If a modal covers the button, the click lands on the
   modal; `verify` is the only defence.
4. The scheduler runs one job per 60 ms slice; a job that blocks for 10 s starves the rest.
   That is acceptable now, not forever.
5. `World.maxItems = 90000` is above the current 64k, so a bigger place would truncate
   silently. It logs the queue size at scan start, which is the tell.
6. Config values are flat strings; there is no schema or migration.
7. `PlayerGui` is re-read on demand rather than cached, because client scripts rebuild menus
   constantly. That is correct, but it means `World.findGui` is O(descendants) and must not
   be called in a tight loop.

---

#### 7. Verification pipeline

```powershell
.\build.ps1        # src/*.lua -> dist/RunRestaurant.lua, one module per file, in order
.\check.ps1        # luaparse 5.1 syntax gate on every src file, dist and tools
node tools\lint.js # forbidden APIs, undeclared globals, chunk-local budget
.\run-tests.ps1    # executes src in Luau 0.744 against tests/spec.luau
```

`run-tests.ps1` concatenates `tests/stub.luau` (a minimal fake Roblox: clock, Vector2/3,
CFrame, Drawing, services, a PlayerGui with one visible and one hidden button), the seven
client-independent modules, and `tests/spec.luau`. The stub shadows `_G` with a plain
table because the Luau CLI freezes the real one; every module resolves `_G` to that table
exactly as Matcha's loader would.

A module belongs in the suite only if it loads without a live client. `35_jobs`, `40_ui`,
`50_jobs_world` and `60_main` need services the stub does not pretend to provide, so they
are covered by `check.ps1` and `lint.js` only.

## Doc: docs/GAME-MODEL.md

### Game model — what the place actually contains

Evidence source: `[121042] === REMOTE SCANNER ===.txt`, 64,056 lines captured from the live
server on 2026-10-21 at 12:10. Paths below are quoted verbatim with the `_<guid>` suffixes
stripped.

This file is the map. If a module disagrees with it, the module is wrong.

---

#### 1. Top-level layout

`Workspace.__THINGS` holds the world; `Workspace.__DEBRIS` holds loose NPCs.

| Node | Instances | What it is |
|---|---:|---|
| `Restaurants` | 45,938 | the playable plots |
| `Shop` | 5,649 | main store |
| `CornMazeEntrance` | 591 | maze + leaderboard board |
| `FlowerBedGeneration` | 385 | generated farming plots |
| `BaitMerchant` | 307 | fishing bait vendor |
| `StationsMerchant` | 184 | station upgrades |
| `Gnomes` | 151 | collectible secret gnomes (ClickDetector) |
| `Pets` | 116 | pets (ClickDetector) |
| `FireworkNodes` | 41 | firework event |
| `PetMerchant` | 39 | pet vendor |
| `WorldZones` | 21 | zone volumes |
| `DeepFishingLocations` | 19 | deep-water fishing spots |
| `Spots` | 19 | generic interaction spots |
| `LimitedItemStands` | 14 | rotating stock |
| `QuestNPCSpots` | 10 | quest NPC anchors |
| `ExternalNodes` | 9 | out-of-plot nodes |
| `BlackMarketNodes` / `BlackMarket` | 7 / 7 | black market |
| `SpinWheel` | 6 | daily spin |
| `GlobalMarketNPCSpots` / `GlobalMarketScreens` | 5 / 5 | player market |
| `FlowerBedBlueprint` | 5 | farming blueprint |
| `FireworkCrateSpots` | 2 | firework crates |
| `__REMOTES` | 2 | **one** RemoteEvent: `__INTRO` |
| `RestaurantCollisionFloor` | 1 | plot floor |

That is roughly a dozen progression systems. The v3 autofarm only ever touched one of them.

---

#### 2. The plots

Four restaurants exist in the server at once:

| Plot | Instances |
|---|---:|
| `Restaurant_42` | 20,329 |
| `Restaurant_58` | 15,308 |
| `Restaurant_69` | 5,955 |
| `Restaurant_68` | 4,345 |

Each has an `Entities` folder. The counts differ by a factor of five, which means the folders
are not a fixed template — a developed plot carries far more content than a fresh one. That
is useful: **the player's own plot is likely identifiable by content or by a value, not by
index.**

Confirmed entities across all four plots:

```
Cash Register            Interact.ProximityPrompt
Rusty Fridge             Root.ProximityPrompt
Piano                    Root.InteractAttachment.ProximityPrompt
Trading Booth            Interact.ProximityPrompt
Pirate Trading Booth     Interact.ProximityPrompt
Basement Guy             UpperTorso.ProximityPrompt
```

Notably absent: any stove, grill, pot, sink, table, or customer prompt. See §4.

---

#### 3. Complete interaction inventory

##### ProximityPrompts — 20 unique paths in the entire place

```
__DEBRIS.DailyQuestNPC.HumanoidRootPart.ProximityPrompt
__DEBRIS.FishermanNPC.HumanoidRootPart.ProximityPrompt
__DEBRIS.HarvestMiniGameNPC.HumanoidRootPart.ProximityPrompt
__DEBRIS.HarvestShopNPC.HumanoidRootPart.ProximityPrompt
__DEBRIS.ShopNPC.HumanoidRootPart.ProximityPrompt
__DEBRIS.1..4.HumanoidRootPart.ProximityPrompt
__DEBRIS.Part.ProximityPrompt
__THINGS.CornMazeEntrance.Door.ProximityPrompt
__THINGS.SpinWheel.Interact.ProximityPrompt
__THINGS.Restaurants.Restaurant_42.Entities.Basement Guy.UpperTorso.ProximityPrompt
__THINGS.Restaurants.Restaurant_42.Entities.Trading Booth.Interact.ProximityPrompt
__THINGS.Restaurants.Restaurant_58.Entities.Basement Guy.UpperTorso.ProximityPrompt
__THINGS.Restaurants.Restaurant_58.Entities.Piano.Root.InteractAttachment.ProximityPrompt
__THINGS.Restaurants.Restaurant_58.Entities.Pirate Trading Booth.Interact.ProximityPrompt
__THINGS.Restaurants.Restaurant_68.Entities.Cash Register.Interact.ProximityPrompt
__THINGS.Restaurants.Restaurant_68.Entities.Rusty Fridge.Root.ProximityPrompt
__THINGS.Restaurants.Restaurant_69.Entities.Basement Guy.UpperTorso.ProximityPrompt
__THINGS.Restaurants.Restaurant_69.Entities.Trading Booth.Interact.ProximityPrompt
```

##### ClickDetectors — 18

- `__THINGS.Gnomes.Gnome.__SecretGnomeClickDetector` (repeated instances)
- `__THINGS.Pets.Model.ClickDetector`

##### Everything else

- `RemoteEvent`: **1** (`__THINGS.__REMOTES.__INTRO`)
- `Tool` in workspace: **0** — because tools live in `Player.Backpack` until equipped, and the
  scan never touched `Backpack`. `Caps.probe` now reads `Backpack` and the character and
  records the tool names; any tool in there is an interaction the dump could not see.
- `LocalScript`: 4 · `BindableFunction`: 4 · `ImageButton`: 8 · `SurfaceGui`: 29
- `TextLabel`: 240 · `Frame`: 5,055 · `BillboardGui`: 64

Those 8 `ImageButton`s are inside `SurfaceGui`s **in the workspace**, not in `PlayerGui`:
they are drawn on the surface of a part, so they are clicked through the part, not through
`AbsolutePosition`. `Act.clickPart` hits the part's centre, which is not necessarily where
the button is on its face — a targeted offset is needed once the surface is identified.

The 5,055 `Frame`s and 240 `TextLabel`s are also workspace UI (billboards and surfaces).
`PlayerGui` is a separate tree that the dump never saw; `Caps.probe` reports it now.

---

#### 4. The open question

**Cooking, serving, seating and cleaning produce no prompts in the dump.**

Three explanations, all testable:

1. **Tool-gated.** The station prompts are created, or enabled, only while the player holds
   the relevant tool. The scan ran with no tools equipped in `Workspace`.
2. **GUI-driven.** `PlayerGui` was never scanned (it is not in `Workspace`), and 8
   `ImageButton`s exist inside `SurfaceGui`s. A station menu could be entirely on-screen.
3. **Proximity to NPC.** Prompts appear when a customer is seated nearby, and the scan caught
   the server between waves.

Distinguishing these needs one of two captures:

1. **`tools/DumpScripts.lua`** (preferred) — `getscripts()` + `decompile()` returns the
   client's own LocalScripts and ModuleScripts. Whatever handles a stove is in there, along
   with the GUI wiring and the remote names. `scripts/findings.txt` is the derived summary
   (names, key codes, classes, quoted labels) and is safe to commit; the decompiled `.lua`
   files are not.
2. **`tools/Recon.lua`** — behavioural fallback. Watches `Backpack`, `PlayerGui` and the
   prompt set for 90 seconds while you play a round, and writes `diagnostics/recon.txt`.

Until one of them exists, a "cook" job would be written against names nobody has seen, which
is exactly how v1–v3 failed.

---

#### 5. What can be automated today, with zero new information

These are confirmed by name and reachable by prompt:

| Job | Target | Weight |
|---|---|---:|
| quests | `DailyQuestNPC` | 8 |
| spinwheel | `SpinWheel.Interact` | 7 |
| harvest | `HarvestMiniGameNPC` | 7 |
| harvestshop | `HarvestShopNPC` | 4 |
| shop | `ShopNPC` | 4 |
| fisherman | `FishermanNPC` | 4 |
| cornmaze | `CornMazeEntrance.Door` | 3 |
| gnome | `Gnomes.Gnome.__SecretGnomeClickDetector` | 2 |

The four `__DEBRIS.1..4` prompts have no descriptive name and were not guessed at; they show
up in the world scan and can be inspected live from the report menu.

---

#### 6. Numbers worth remembering

- 64,056 scanned lines, 63,984 of them under `Workspace`.
- 39,181 `Part`, 6,738 `Model`, 6,434 `MeshPart` — the place is geometry-heavy, so any
  per-tick `GetDescendants()` is fatal.
- 5,055 `Frame` and 240 `TextLabel` **inside the workspace**, i.e. billboard and surface UI,
  not `PlayerGui`.
- 351 `Motor6D`, 208 `Bone`, 22 `Humanoid` — enough animated NPCs that prompt anchors move.

## Doc: docs/HISTORY.md

### History — why v5 looks like this

#### v1 → v3: built on APIs that do not exist

v3.0 (`legacy/RunRestaurant_Matcha_v3.lua`) called `UI.AddTab("Restaurant", ...)` at line 472
and `UI.GetValue("farmSpeed")` at line 559.

There is no `UI` table in Matcha. The call threw on load, the menu block died, and the farm
thread was killed by the first `UI.GetValue` before it ran a single tick. Every
`remote:FireServer(...)` in the file was wrapped in `pcall`, so those calls "succeeded" while
doing nothing at all — the remote scanner, the remote map and the server hop button were
dead weight from the first line.

That is the failure mode this repo is now built to prevent: a script that looks complete,
parses fine, and does nothing.

#### Why v4 lived in a second repo

`sinnerk/roblox-matcha-autofarm` holds v4.2.0, a working rewrite that switched to a drawn
GUI and ProximityPrompt targeting. It was produced after the v3 failure and is the version
that proved which primitives actually work in this VM.

This repo (`run-restaurant-matcha`) was created afterwards and initially contained only a
README describing v3 — i.e. the design that had already been proven dead. That mismatch is
why `docs/MATCHA-API.md` now exists: so a future reader can check a claim against the real
docs instead of trusting a hand-written summary.

#### What v5 changed

1. **Merged the two repos' truths.** The working primitives from v4.2.0 (focus gate, prompt
   targeting, drawn GUI) plus the verified API list.
2. **Measurement before code.** `10_caps` probes position-write persistence, prompt field
   readability and storage reachability at startup. Nothing is assumed about the build.
3. **Two movement modes.** v4 wrote `HumanoidRootPart.Position` and hoped. v5 verifies the
   write and falls back to camera-steered walking, which does not need an anti-cheat bypass.
4. **Sliced scanning.** A 64k-instance workspace cannot be walked in one frame.
5. **Honest scope.** Eight jobs with confirmed names ship; restaurant logic does not,
   because the place shows no cooking prompts and no cook remote. See `GAME-MODEL.md`.

#### What v5.1 changed

The v5.0.0 build had a bug that would have made every prompt press miss: it read
`Enum.KeyCode.Value` and passed it to `keypress`, but Roblox KeyCodes are ASCII-flavoured
(`E = 101`) while the OS wants virtual-key codes (`E = 0x45`). Every press landed on the
numpad. That bug is the reason this version exists, and it is the reason the code is now
executed rather than reviewed:

1. **`12_keymap`** translates `Enum.KeyCode` → VK and is unit-tested against every letter,
   digit, arrow and function key.
2. **`tests/` + `run-tests.ps1`** run the real modules in a real Luau VM (48 assertions).
   Parsing was never proof; now arithmetic, exclusivity and click routing are checked.
3. **Activation is observed.** `Act.watch` connects to `ProximityPromptService` when the
   build exposes it, so "the prompt triggered" replaces "the key was pressed".
4. **Exclusivity is respected.** A press is spent on the prompt the camera has selected, and
   `strict` mode refuses to press when a neighbour would win.
5. **The camera drag is held** across a walk instead of pressed and released every frame.
6. **GUI buttons became a first-class surface.** `PlayerGui` is scannable and clickable at
   `AbsolutePosition + AbsoluteSize/2`, which reaches every menu-driven system the workspace
   scan could not see.
7. **`tools/DumpScripts.lua`** decompiles the client's own scripts and extracts names, keys
   and classes — the fastest route to the restaurant logic that `GAME-MODEL.md` still lists
   as unknown.

#### Decisions on record

- **This repo owns the code.** `roblox-matcha-autofarm` is frozen at v4.2.0 as a reference.
- **No fabricated targets.** A job name is either in the scan dump or it waits for
  `diagnostics/recon.txt`.
- **The repo is public.** Every commit passes `.githooks/pre-commit` (secrets, personal
  paths, emails, >2 MB files). `tools/scan-history.ps1` covers the history, not just HEAD.
- **Legacy is kept, not deleted.** `legacy/RunRestaurant_Matcha_v3.lua` stays as the concrete
  example of the mistake.

## Doc: docs/LUAU-NOTES.md

### Lua / Luau notes that changed this code

Two interpreters are in play and they are not the same one:

| Where | What runs |
|---|---|
| `dist/RunRestaurant.lua` inside Roblox | Matcha's Lua VM (Lua 5.1-shaped, no Roblox API internals) |
| `src/*.lua` under `run-tests.ps1` | Luau CLI 0.744 at `%USERPROFILE%\tools\luau` |
| `src/*.lua` under `check.ps1` | luaparse with `luaVersion: 5.1` — syntax gate only |

Because the gate is 5.1, **`src/` stays inside a Lua 5.1 subset**: no `continue`, no
`+=`, no `//`, no string interpolation, no generalized iteration (`for i, v in t`), no
`table.clone`/`string.split`/`math.clamp` (the code has its own `Util.split`,
`Util.clamp`, `Util.round`). The Luau-only forms were confirmed to work in the CLI and
are still banned in `src/`, because the CLI is not the runtime.

Everything below was executed, not recalled: `luau-facts.luau` and `luau-sort.luau`
against Luau 0.744 on 2026-10-26. Where Lua 5.1 differs, it says so.

---

#### 1. Multiple returns

```lua
string.gsub("aXbXc", "X", "-")            --> "a-b-c", 2
"[" .. string.gsub("aXb", "X", "-") .. "]" --> "[a-b]"
```

`gsub` returns `(string, count)`. A call is trimmed to one value everywhere except the
last position of an argument list or a `return`. The bug is always the same shape:

```lua
local body = string.gsub(src, "x", "y")       -- fine
RR.log(string.gsub(src, "x", "y"))            -- logs the count too
```

Rule: bind `gsub` to a local, or parenthesise it `(string.gsub(...))`, whenever the
result is not alone on the right-hand side.

`select("#", ...)` returned `3` for `select("#", 1, nil, 3)`. `{...}` truncates at the
first `nil`, so count varargs before packing.

#### 2. `#` on a table with holes is not a length

`#{1, 2, nil, 4}` returned `4` in this build. That is a legal answer, not a promise —
the border is implementation-defined, and Lua 5.1 may return `1`. Any code that trims
or indexes by `#` assumes a dense array.

That is why `World.state` keeps `itemCount`, `promptCount`, `clickCount` next to the
arrays: the scan fills arrays by index and can leave gaps when an instance is filtered
out, and `#` would then lie. Use the counter, or `table.remove`/`table.insert` so the
array stays dense.

#### 3. Sorting needs a consistent comparator

```lua
table.sort(t, function(a, b) return a > b end)        -- descending, correct
table.sort(t, function(a, b) return a >= b end)       -- returns true for equals
```

An inconsistent comparator (`return true`, `return math.random() < 0.5`) raised
`invalid order function for sorting` at n=50 and n=200. `>=` did *not* raise at
n=500 — it just sorts wrongly when duplicates exist, which is worse because it is
silent. Comparators that tie-break must be total:

```lua
table.sort(hits, function(a, b)
  if a.score ~= b.score then return a.score > b.score end
  return a.name < b.name
end)
```

#### 4. Numbers

| Expression | Result | Note |
|---|---|---|
| `-1 % 3` | `2` | sign follows the divisor, not the dividend |
| `-7 // 3` | `-3` | floor division |
| `math.fmod(-1, 3)` | `-1` | C-style remainder |
| `1 // 0` | `inf` | no error, no NaN |
| `math.floor(-0.5)` | `-1` | |
| `t[1.0]` with `t[1] = "a"` | `"a"` | float and integer keys are the same key |
| `0/0 == 0/0` | `false` | NaN never equals itself |
| `x ~= x` | `true` for NaN | the only reliable NaN test |
| `string.format("%d", 3.5)` | `3` | truncates, no error in this build |
| `tonumber("0x45")` | `69` in Luau, **`nil` in Lua 5.1** | never parse hex from input |

Angle wrapping in camera code must use `%`, never `math.fmod` — the signs differ and
the camera turns the long way round. `Input.clickScreen` uses the NaN trick
(`x ~= x`) to reject a projection that produced NaN instead of clicking at (0/0).

#### 5. Patterns are not regex

```lua
string.find("a-b", "-")      --> 2   (leading '-' is literal)
string.find("axb", "a-b")    --> 3   ('-' in the middle is a lazy quantifier!)
string.find("a.b", "%.")     --> 2
```

A bare `-` is magic when it follows something. `World.find` receives user typing like
`"!broken"`, and its exclusion test uses `string.find(text, needle, 1, true)` — the
fourth argument is the plain-text flag. Every search for a literal needle in this
codebase passes `true`; only the deliberate pattern work in `DumpScripts.lua` uses
patterns.

#### 6. Errors are values, and Matcha does not raise

`pcall` returns `false, err`, and `err` is only a string if you passed a string:

```lua
pcall(function() error({ code = 7 }) end)  --> false, table
tostring(err)                              --> "table: 0x7ffe958bb0"
```

Matcha's own documentation says `error()` prints and does not raise, so an `error`-based
assertion inside this toolkit silently continues. Neither the modules nor the tests use
`error` for control flow: every function returns `false, reason`, and `reason` is always
a string built by the caller. `RR.err` renders unknown error objects through `tostring`
so a table error cannot crash the log path.

`string.format("%s", nil)` raised `string expected, got nil` — every value interpolated
into a log line is wrapped in `tostring` first, including `nil`s.

#### 7. One chunk, 200 locals

`dist/RunRestaurant.lua` is concatenated into a single script, and Matcha loads it as
one chunk. All 11 modules' top-level `local`s share one function's register budget
(200 in Lua 5.1 and Luau). It is currently **44/200** and `tools/lint.js` now counts it
on every run, failing at 190 and warning at 160 — this failure otherwise appears as a
nonsense syntax error at load time.

The counter also means `local RR = _G.RR` at the top of every module is not just style:
a global lookup is a hash read, a local is a register. In the `RenderStepped` loop that
difference is the whole point.

#### 8. Strings and tables in hot paths

- `s = s .. x` in a loop is O(n²). Every report builder in this repo appends to a
  table and calls `table.concat` once (`RR.dumpReport`, `Caps.format`).
- `table.concat` accepts numbers directly (`1,2,3`), so no `tostring` pass is needed
  for numeric status output.
- `pairs` order was `delta,beta,alpha,gamma` for a four-key table and is not stable
  between runs. Anything that must be deterministic (the findings file, the report,
  the tests) iterates an ordered array instead — `DumpScripts.lua` keeps a parallel
  `foundOrder` list for exactly this reason.
- `("abc"):sub(-1)` returns `"c"`; `sub(0)` behaves like `sub(1)` rather than returning
  an empty string. `Util.cleanName` relies on the negative-index form to strip GUID
  suffixes.

#### 9. Coroutines are not workers

`coroutine.resume` on a function that errors returns `false, err` and leaves the
coroutine dead — the error does not propagate into the caller. There is no scheduler:
`task.delay` and `task.defer` are documented no-ops in this build, so anything
deferred must be a `wait(t)` inside `task.spawn`, or a deadline checked by the worker
loop in `60_main.lua`.

---

#### Checklist for new code in `src/`

1. Does it parse as Lua 5.1? (`check.ps1` will tell you.)
2. Does it use a multiple-return call in the middle of an expression? Bind it first.
3. Does it index or size an array by `#` where the array can have gaps? Use the
   explicit counter.
4. Does every interpolated value pass through `tostring`?
5. Does it search for a literal needle with `string.find(..., true)`?
6. Does it use `%` (not `math.fmod`) for angles?
7. Does a new top-level `local` still leave the chunk under 200?
8. Is the behaviour covered by a `check(...)` in `tests/spec.luau` that runs in Luau?

## Doc: docs/MATCHA-API.md

### Matcha API — verified reference

Source: <https://doc.wabisabi.mom/matcha/llms-full.txt> (fetched 2026-10-25).
This file exists because a pasted "official Matcha docs" document circulated earlier
that contained functions which **do not exist** in Matcha (`UI.AddTab`, `UI.GetValue`,
`gethwid`, `fire0/fire1/fire2`, `Workspace:Raycast`, `Ray`, `UDim`, `UDim2`).
Anything not listed here should be treated as unverified until it runs in-game.

Matcha is **not an executor**. It emulates Roblox APIs externally. It does not hook the
engine, so it has no access to internal Roblox API functions. That single fact drives
most of the limitations below.

---

#### Globals

| Function | Notes |
|---|---|
| `loadstring(chunk, name?)` / `load` | Syntax errors still return a function; the error only prints when called. Never `nil, msg`. |
| `decompile(script)` | LocalScript / ModuleScript / Script → source string. |
| `getscripthash(script)` | FNV-1a 64-bit of the bytecode, decimal string. |
| `getscriptbytecode(script)` | Raw bytecode as a binary string. |
| `getscripts()` | Every loaded script — large on a real place. |
| `WorldToScreen(v3)` | → `(Vector2, bool)`. Off-screen/behind camera returns `(0,0), false`. |
| `notify(msg, title, secs)` | |
| `identifyexecutor()` | → two strings: name, version. |
| `getgamename()` | Place title. |
| `base64encode(s)` | **Stops at the first `\0`.** |
| `base64decode(s)` | |
| `GetPingValue()` | ms. |
| `tick()` | **Monotonic clock**, not a Unix timestamp. |
| `typeof(v)` | Returns `Vector3`, `CFrame`, `Instance`, `Drawing`, … |
| `getfenv` / `setfenv` | |
| `run_secure(b64)` | Requires a protected base64 payload. Not usable publicly. |
| `setfflag` / `getfflag` | Documented as incomplete; `getfflag` returns 0 for everything. |
| `require(path)` | `.lua` / `.luau` only, resolved from a module root **separate** from the `writefile` workspace. `writefile` a module then `require` it does **not** work. |

`gethwid` is **not** in the docs. Do not ship anything that calls it.

#### Console & input

`print` / `printl` / `warn` / `error` / `errorl`, `setrobloxinput`, `isrbxactive`,
`setclipboard`, `keypress` / `keyrelease` / `iskeypressed` (Windows VK codes),
`ismouse1pressed` / `ismouse2pressed`, `mouse1press` / `mouse1release` / `mouse1click`,
`mouse2press` / `mouse2release` / `mouse2click`, `mousemoveabs(x,y)`, `mousemoverel(x,y)`,
`mousescroll(n)`.

`error()` **prints, it does not raise**. Use `assert(false, msg)` for a catchable fault.

`mousemoveabs` uses the same pixel space as `WorldToScreen` and `Camera.ViewportSize`,
so a projection can be fed straight into it — and the same space as
`GuiObject.AbsolutePosition`, so GUI buttons can be clicked directly (see
`Input.clickScreen`).

##### KeyCode is not a VK code

`keypress` / `keyrelease` take **Windows virtual-key codes**. A Roblox
`Enum.KeyCode` is not one: it reuses ASCII, so `Enum.KeyCode.E.Value == 101`, while
`VK_E == 69`. Pressing `101` hits numpad-5. Letters are `97..122` (`'a'..'z'`) and map
to VK `65..90`; digits are identical (`48..57`); arrows are `273..276` → `0x26/0x28/
0x27/0x25`; `F1..F12` are `282..293` → `0x70..0x7B`. `src/12_keymap.lua` owns the
conversion, and `KeyMap.resolve` prefers `.Name` over `.Value` because the name is
authoritative.

#### Instance property reads — probed, not assumed

Only the classes listed below are documented. A `ProximityPrompt`, `ClickDetector`,
`Tool` or `ScreenGui` is *not* in that list, so no property of one is guaranteed. The
rule in this project is:

1. read every property inside `pcall`,
2. fall back to the **engine default** when the read fails (E, 0 s hold, 10 studs,
   `RequiresLineOfSight = true`, `Exclusivity = OnePerButton`),
3. record what was actually readable in the capability report so the first run tells
   you the truth.

`10_caps.lua` follows that pattern for prompts, tools and `PlayerGui`. An absent
service (`ProximityPromptService`, `Backpack`) is treated as "not exposed" and every
caller has a fallback path, so a build that exposes less still works.

#### Scheduler

| | |
|---|---|
| `spawn(f)` | New thread, runs immediately. |
| `task.spawn(f)` | Synchronous until `f` yields. **Does not forward extra args** — use a closure. |
| `task.defer(f)` | **No-op in this build.** |
| `task.delay(t, f)` | **No-op in this build.** Use `wait(t)` inside `task.spawn`. |
| `wait(t)` / `task.wait(t?)` | Both return **nothing**. |

#### Memory (needs "unsafe LuaU execution" allowed)

`getbase()` → base address of `RobloxPlayerBeta.exe`.
`memory_read(type, addr)` / `memory_write(type, addr, value)`.
Types: `int`, `float`, `double`, `byte`, `string`, `uintptr_t`.
Reading unmapped memory returns `0`; `string` reads until the first non-printable byte.

#### Garbage collector

`getgc(name | {names})` → array of `{ key, value, type, addr }`.
`setgc(key, value)` / `setgc({k=v})` → count changed. Only same-type values are replaced.
`applygc(cache, key, value)` — reuse a `getgc` cache instead of rescanning.
`setgc` scans the heap on every call: never call it in a loop, use `applygc`.

#### Filesystem

`writefile` `readfile` `appendfile` `makefolder` `isfile` `isfolder` `listfiles` `delfile` `delfolder`.
Extensions allowed: `.txt .lua .luau .json .cfg .dat .ini`. Binary-safe — use `.dat`.
Paths are relative to the Matcha workspace and case-insensitive; `/` and `\` are interchangeable.

#### HTTP

`httpget(url, headers?)`, `httppost(url, body, contentType?, headers?)`.
Both are **synchronous** and **never raise**: an error status returns the body, a
connection failure returns `""`. Guard on `body ~= ""`.

---

#### Classes that exist

- **BasePart** — `Size`, `Position`, `Transparency`, `Color`, `Velocity`, `AssemblyLinearVelocity`, `CanCollide`
- **Camera** — `ViewportSize`, `FieldOfView`, `Position`, `lookAt(at, lookAt)`
- **DataModel** — `PlaceId`, `GameId`, `JobId`, `GetService`, `HttpGet`, `HttpPost`
- **HttpService** — `JSONEncode`, `JSONDecode`, `GenerateGUID`
- **Humanoid** — **`Health` and `MaxHealth` only**
- **Model** — `PrimaryPart`
- **Workspace** — `CurrentCamera`
- **Instance** — `Name`, `ClassName`, `Parent`, `Address`; `FindFirstChild`, `FindFirstChildOfClass`, `FindFirstChildWhichIsA`, `GetChildren`, `GetDescendants`, `IsA`, `IsDescendantOf`, `GetFullName`, `GetAttribute(s)`, `SetAttribute`, `WaitForChild`
- **Mouse** — `X`, `Y`
- **Players** — `LocalPlayer`, `GetPlayers()`, `PlayerAdded`, `PlayerRemoving`
- **Player** — `Character`, `Team`, `GetMouse()`
- **UserInputService** — `InputBegan`, `InputEnded`
- **RunService** — `RenderStepped`, `Heartbeat`, `Stepped`; all three pass **`deltaTime` only**
- **ValueBase** — `Value`
- **GuiObject** — `AbsoluteSize`, `AbsolutePosition`
- **TextLabel** — `Text`
- **MeshPart** — `TextureId`, `MeshId`

#### Things that do NOT exist

| Call | Reality |
|---|---|
| `Instance.new(...)` | Not available. Draw the UI with `Drawing`, or reuse existing instances. |
| `UI.AddTab` / `UI.GetValue` / any `UI.*` | Not in Matcha. Any script built on it dies on load. |
| `remote:FireServer(...)` / `InvokeServer` | Not emulated. RemoteTargeting is dead — target `ProximityPrompt`s with injected input instead. |
| `Humanoid:MoveTo` / `.Jump` / `.WalkSpeed` / `.StateChanged` | Not exposed. `Humanoid` only has health. |
| `Camera:WorldToViewportPoint` | Use `WorldToScreen`. |
| `Workspace:Raycast` | Not documented. |
| `Lighting` | Not exposed as a class. |
| `Player.CharacterAdded` | Not documented — poll `Player.Character` instead. |
| `Ray`, `UDim`, `UDim2` | Not implemented datatypes. |
| `ProximityPromptService` | Not documented. `Act.watch()` tries it via `game:GetService` and falls back to geometry when the call fails. |
| `Tool.Activate` | Not documented. `10_caps` reports whether the method exists on a backpack tool. |
| `ProximityPrompt:InputHoldBegin()` | Class method exists in the engine; whether an emulated client turns it into a trigger is **unverified**, so it is an opt-in path. |

Datatypes that do exist: **Vector3, CFrame, Vector2, Color3**. Nothing else is documented.
There is no `CFrame.lookAt` / `CFrame.LookAt` constructor; `Camera:lookAt` is the only
look-at in the API.

#### Drawing

`Drawing.new("Square" | "Line" | "Circle" | "Text" | "Triangle" | "Image")`, `:Remove()`.

Base: `Color`, `Transparency`, `Visible`, `Position`, `ZIndex`.
Square: `Size`, `Filled` (plus `Corner` in the official example, undocumented).
Line: `From`, `To`, `Thickness`. Circle: `Radius`, `NumSides`, `Thickness`.
Text: `Text`, `Outline`, `Center`, `Font`, `FontSize`.

---

#### Practical rules for this project

1. Input is injected at the OS level — it goes to **whatever window is focused**. Check
   `isrbxactive()` before pressing keys, or the bot types into the user's desktop.
2. `Players.PlayerAdded` exists but has been unreliable in practice; poll instead.
3. `Instance:GetDescendants()` on `workspace` is far too slow to call per tick — cache it
   and throttle.
4. There is no `Instance:Destroy`, so anything spawned must be reused or hidden.
5. `pcall` around a remote fire always "succeeds" because the method is missing, not the
   call failing. Verify by observing game state, not by the return value.

## Doc: docs/ROBLOX-ENGINE.md

### Roblox engine notes for an external client

Matcha is **not** in the engine. It is a Lua VM outside the Roblox process that can
*read* the DataModel and *send* input, but cannot create instances, cannot fire a
`RemoteEvent`, cannot call `Humanoid:MoveTo`, and cannot use
`Camera:WorldToViewportPoint`. Everything this toolkit does is built out of three
things an ordinary player also has: a camera, a keyboard, and a mouse.

That is not a limitation to work around — it is the mechanism. Input injected at the
OS level is indistinguishable from the player's own input, so the game's **own client
scripts** receive it and perform the interaction with full authority: they fire their
remotes, they update their UI, they tell the server. A prompt press goes
prompt UI → client script → remote → server, exactly as a human press would.

Sources: `create.roblox.com/docs/reference/engine/classes/{ProximityPrompt,
ProximityPromptService, ClickDetector, Tool, Camera, Humanoid, BasePart}`,
`/docs/ui/proximity-prompts`, `/docs/workspace/streaming`, plus the observed
instance dump of place 121042 (`diagnostics/`).

---

#### 1. Interaction surfaces, ranked

| Surface | Reachable externally | How | Confidence |
|---|---|---|---|
| `ProximityPrompt` | yes | walk in range, aim, send its key for its hold time | documented |
| `ClickDetector` | yes | aim, click the part's pixels | documented |
| GUI button (`TextButton`/`ImageButton`) | yes | click `AbsolutePosition + AbsoluteSize/2` | `AbsolutePosition` is documented; click path is documented |
| `Tool` in hotbar | yes | press its number key, then click | documented |
| `ProximityPrompt:InputHoldBegin()` | maybe | direct method call | **unverified** — opt-in only |
| `RemoteEvent:FireServer` | no | — | not emulated |
| server-only state (`ServerStorage`, `DataStore`) | no | — | never replicated |
| `Humanoid:MoveTo`, `WalkSpeed` writes | no / fragile | walks with `W` instead | position write is a fallback mode |

Anything not in that table needs a different approach, and usually the honest answer is
"reach it through the GUI the player would use".

---

#### 2. ProximityPrompt

A prompt is an `Instance` parented to a `BasePart`, `Attachment`, or `Model` (with a
`PrimaryPart`). It is a **client-side UI object**: the server creates it, the client
shows it, the client's input triggers it, and `Triggered` fires on both sides.

##### Properties that decide whether a press lands

| Property | Default | Why it matters here |
|---|---|---|
| `MaxActivationDistance` | 10 studs | the server's prompt UI hides it beyond this; `Act.prompt` stops at 75% of it |
| `RequiresLineOfSight` | `true` | the client raycasts from the camera; an occluder hides the prompt even at 2 studs. This is why `Act.prompt` aims before pressing |
| `HoldDuration` | 0 | seconds the key must stay down. `0` fires on key-down; `1.5` needs a real 1.5 s hold, and releasing early resets progress |
| `KeyboardKeyCode` | `E` | an `Enum.KeyCode`, **not** a VK code — see `docs/MATCHA-API.md` and `src/12_keymap.lua` |
| `ClickablePrompt` | `false` | when true the prompt's own UI is a button that can be mouse-clicked as an alternative to the key |
| `Exclusivity` | `OnePerButton` | which prompt owns the key when several are in range |
| `Enabled` | `true` | a disabled prompt is invisible and inert |
| `ActionText` / `ObjectText` | `""` | the two halves of the on-screen label; `ObjectText` is usually the object's name |
| `UIOffset` | `(0,0)` | where the label sits relative to the anchor, in pixels |

##### Exclusivity — the detail that silently eats presses

- `OnePerButton` (0): one prompt **per key**. Two `E` prompts in range → only the one
  nearest the camera centre is shown and triggerable.
- `OneGlobally` (1): one prompt **in total**, whatever its key.
- `AlwaysShow` (2): this prompt is always visible; pressing its key triggers **every
  visible prompt with that keycode**, not just this one.

So "walk up and press E" is only correct when the target is the prompt the client has
actually selected. `Act.competitors` answers "who would win right now" from camera
geometry, and when `ProximityPromptService` is observable, `Act.isActive` answers it
authoritatively. `Act.prompt(..., { strict = true })` refuses to press into a losing
contest instead of firing the wrong thing.

##### Lifecycle events

Client-side, `ProximityPromptService` emits:

- `PromptShown(prompt)` — this prompt just became the visible one
- `PromptHidden(prompt)` — it stopped being visible
- `PromptTriggered(prompt, player)` — the press **worked**

If Matcha surfaces those connections (the capability probe reports this on first run),
activation stops being a guess: `Act.watch()` records the active prompt and the last
triggered prompt, and `Act.prompt` returns `true, "triggered"` only when the engine
said so. If they are not exposed, the code falls back to camera-centre geometry.

##### Hold semantics

The default UI sends `InputHoldBegin()` on key-down, runs a progress ring for
`HoldDuration`, then `InputHoldEnd()`. Matcha can call those methods directly, but
whether an externally-emulated client turns that signal into a trigger is
build-dependent — the methods are on the class, not on the documented emulated surface.
`Act.promptHold` is therefore opt-in (`method = "hold"`) and always paired with a
verification step. The default is the real key path.

---

#### 3. ClickDetector

`ClickDetector.MaxActivationDistance` defaults to **32 studs**. `MouseClick` fires
server-side with the player who clicked, but only when the click ray actually hits the
part — the engine raycasts from the cursor into the 3D scene, so:

- the part must be unoccluded at that pixel,
- `CanQuery = false` parts are ignored by the ray,
- a GUI element under the cursor swallows the click,
- `ClickDetector.Enabled = false` makes it inert while the part stays visible.

`ClickDetector` also has `CursorIcon` and `MouseHoverEnter`/`MouseHoverLeave`, which is
useful as a free hover test: move the cursor over the part, see whether the cursor
changed, then click. `Act.clickDetector` walks into range, aims, and clicks the part's
centre; `Act.clickPart` is the primitive underneath.

Place 121042 has **18 ClickDetectors** (gnomes, pet pickups) and **zero** prompts on
cooking stations, so detectors are load-bearing, not a corner case.

---

#### 4. Tools and the hotbar

A `Tool` lives in `Player.Backpack` and moves into `Player.Character` when equipped.
The default hotbar binds the first nine tools to keys `1`–`9` (and `0` for slot ten);
clicking a hotbar slot does the same. `Tool.Activated` fires on a click while equipped,
and `Tool:Activate()` exists server-side.

Consequences:

- Equipping is `Input.tap(VK.DIGIT1)` — a real key press, not an instance move.
- The interaction that matters is usually `Activated`, so "equip, then click" is the
  general recipe, and `10_caps` reports `canActivate` by checking that the method
  exists on a backpack tool.
- `Tool.RequiresHandle` defaults to `true`; a tool without a `Handle` still equips but
  may not weld to the hand.
- Tools are invisible to a workspace scan while in the backpack, which is why the
  original dump found none. `Caps.probe` now reads `Backpack` and the character
  directly and records the names — those names are the game's own vocabulary for its
  tools and are worth as much as the prompt list.

---

#### 5. GUI — the surface a workspace scan cannot see

`Player.PlayerGui` is populated by client scripts. Shop menus, cooking menus, upgrade
panels and most "systems with no prompt and no part" are `ScreenGui` → `Frame` →
`TextButton` trees in there.

The two properties that make this clickable from outside:

- `GuiObject.AbsolutePosition` — the button's top-left corner **in screen pixels**
- `GuiObject.AbsoluteSize` — its size **in screen pixels**

Both are computed by the engine from the `UDim2` scale/offset chain, so no layout maths
is needed. Center is `AbsolutePosition + AbsoluteSize/2`, and Matcha documents
`mousemoveabs` as using the same pixel space as `WorldToScreen` and
`Camera.ViewportSize` — which is that same space.

Visibility has to be checked up the whole ancestor chain: a button's own `Visible` can
be `true` while its parent `Frame` is hidden or its `ScreenGui.Enabled` is `false`.
`Util.guiShown` walks up to `PlayerGui` and stops at the first `Visible == false` or
`Enabled == false`.

Occlusion is not modelled: if two buttons overlap, the top one (by `ZIndex` /
`DisplayOrder`) gets the click. `Act.clickGui` clicks the best *matching* button, so a
modal covering the screen would swallow it — verify after clicking rather than assuming.

This is the highest-value unexplored surface in this game: the browser scan found
`Shop`, `StationsMerchant`, `BaitMerchant`, `PetMerchant`, `BlackMarket`,
`GlobalMarket`, `LimitedItemStands` as systems with no prompt. If they are GUI-driven,
`World.findGui("Buy")` + `Act.clickGuiNamed("Buy")` reaches them.

---

#### 6. Camera and steering

- `Camera.CameraType` defaults to `Custom`, where the right mouse button rotates the
  camera around `CameraSubject` (the humanoid). Mouse drag does nothing when it is
  `Scriptable`, so `Caps.probe` records the type and `Move.lookAt` reports failure
  instead of spinning.
- First person (`Camera.CameraSubject` + `Player.CameraMode = LockFirstPerson`) makes
  the character face the camera; third person does not. Aiming the camera is still what
  selects the active prompt either way.
- `WorldToScreen(v3)` is the only projection available. It returns `(Vector2, bool)`;
  the bool is "in front of the camera", and a false must be treated as "not visible",
  not as `(0,0)`.
- Mouse deltas are applied at the OS level, so the drag has to be **held** across a walk
  (`Move.aimBegin` / `Move.aimEnd`). Press/release per frame makes the camera stutter
  and the character wander.

---

#### 7. Character movement

The client's `ControlModule` writes `Humanoid.MoveDirection` every frame from the keys
it sees. That is why:

- `Humanoid:MoveTo` from outside is pointless — nothing calls it, and the control
  module overwrites the result,
- `WalkSpeed` writes are re-read or reverted by the server in most games,
- writing `HumanoidRootPart.CFrame` does move the local character (the client owns its
  own character), and it is the fastest way to travel, but a server-side check can snap
  it back and no game tolerates it forever.

`Move.goto` therefore has three modes and picks with the capability probe:
`position` (fast, works until it doesn't), `velocity`, and `walk` (hold `W`, steer the
camera, verify distance each tick). `Move.goto` always **verifies arrival** rather than
trusting the write — a silent revert is otherwise indistinguishable from success.

Stuck detection is distance-based, not time-based: under 0.35 studs of progress in
0.9 s triggers `Move.unstick` (strafe + jump), because a character pressed against a
wall looks identical to one that is moving in place.

---

#### 8. What the client can and cannot see

Replicated to the client: `Workspace`, `ReplicatedStorage`, `Players`, `PlayerGui`,
`Lighting`, `SoundService`, `StarterGui` (as a template), `TextChatService`.

Never replicated: `ServerStorage`, `ServerScriptService`, and anything parented under
them. If a system's logic lives there, the client only ever sees its **effects** — a
prompt appearing, a GUI opening, a value changing. That is a hard ceiling, and the
mitigation is behavioural recon (`tools/Recon.lua`) rather than more tree scanning.

`StreamingEnabled` makes `Workspace` a **partial** view: parts outside the streamed
radius are absent from the client entirely, and models arrive as the player moves.
Defaults are `StreamingMinRadius = 64` and `StreamingTargetRadius = 1024` studs. This
is why the original dump found only 4 of the place's restaurants — the other geometry
had never been replicated. Practical rules:

- a one-shot scan is wrong; `World.scan` is sliced across frames and `World.step`
  keeps merging,
- results are keyed by full name, so a second pass updates rather than duplicates,
- an absent object means "not streamed yet", not "does not exist".

`Instance:GetDescendants()` on `Workspace` is far too slow to call per frame (Matcha's
own docs say so); the scan walks a bounded slice per tick and records `buildMs` so the
cost is visible in the report.

---

#### 9. Timing

- `wait(t)` / `task.wait(t)` block for at least `t`, quantised to the frame
  (~1/60 s). Both return nothing — never use the return value.
- `task.delay` and `task.defer` are **no-ops** in this build. Deferred work is
  `task.spawn(function() wait(t) ... end)`.
- `task.spawn(f)` runs synchronously until `f` yields, and does not forward arguments;
  wrap in a closure.
- `tick()` is a monotonic clock, not a Unix timestamp. Use it for deadlines and
  differences only. Wall-clock time for reports is `os.date`.
- `RenderStepped` is for drawing and snapshot work that must not yield; everything that
  can block for seconds runs in the worker thread (`60_main.lua`).

A prompt press therefore costs `HoldDuration + ~0.09 s`, and `Act.prompt` waits another
`~0.08 s` before verifying. Pressing faster than that produces presses the client has
not finished processing, which look exactly like a wrong key.

---

#### 10. Verification protocol

Every interaction in `Act` accepts a `verify` callback and polls it for `verifyMs`
(default 900 ms). The rule that came out of this project:

> A press that returns without confirmation is a **failure**, not a success.

The cheapest verifications, in order of preference:

1. `ProximityPromptService.PromptTriggered` observed (`Act.watch`)
2. a world change: the prompt disappears, a part's `Transparency`/`Position` changes
3. a GUI change: a label's `Text` changes, a frame becomes visible
4. a backpack change: a new `Tool` appears
5. a humanoid/stat change: `Humanoid.Health`, a `NumberValue` in the character

If none of those is available, the interaction is not yet understood well enough to
automate — which is the correct time to run `tools/DumpScripts.lua` and read what the
client script actually does.
