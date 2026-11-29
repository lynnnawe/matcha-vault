---
repo: "adorablewhale/insui"
url: "https://github.com/adorablewhale/insui"
license: "none (all rights reserved by default)"
updated: "2026-10-25T05:09:25Z"
stars: 0
tags: [matcha, repo]
---

# adorablewhale/insui

> a clean drawing-based ui library for matcha

- **GitHub:** https://github.com/adorablewhale/insui
- **License:** none (all rights reserved by default)

## Scripts

- [[insui (adorablewhale)]] — `insui.lua` (8131 lines)
- [[loader (adorablewhale)]] — `loader.lua` (90 lines)
- [[showcase (adorablewhale)]] — `showcase.lua` (211 lines)
- [[README (adorablewhale)]] — `helper/native/README.txt` (60 lines)
- [[source-code (adorablewhale)]] — `helper/native/source-code.txt` (1384 lines)
- [[test_cloud_cadence (adorablewhale)]] — `tests/test_cloud_cadence.lua` (25 lines)

## README

<div align="center">

<img src="assets/logo.png" width="72" alt="">

## insui

**a clean drawing-based ui library for matcha.**

<img src="assets/preview.png" width="640" alt="insui preview">

</div>

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/adorablewhale/insui/main/insui.lua"))()
local lib = _G.INSUI
```

#### what you get

- **real menus** — tabs, sections, toggles, sliders, dropdowns, color pickers, keybinds, search
- **settings that save** — configs, autosave and autoload per script
- **a hud** — floating boxes for live stats
- **autoexec** — pick which scripts run in which games from the gear tab
- **cloud dashboard** — check and change your script from your phone at adorablewhale.world; scripts can place it on their own online tab
- **update notices** — waits until you open the menu; closed-menu macros stay undisturbed
- **one clear agreement** — users see exactly what's shared before anything loads
- **clean unload** — reinject as often as you like, nothing is left behind

#### start

```lua
local win = lib:CreateWindow({ title = "my hub", menuKey = "p", autoSave = true })
win:AddSettingsTab("gear")

local main = win:Tab("main", "crosshair"):Section("aim", "Left")
main:Toggle("enabled", false, function(on) end):AddKeybind("f1", "Toggle")
main:Slider("fov", 120, 1, 10, 500, "px", function(v) end)
```

**p** opens the menu. full example in [showcase.lua](showcase.lua).

#### more

- [docs/api.md](docs/api.md) — every function and option
- [PATCHES.md](PATCHES.md) — what this fork fixes and adds
- [helper/](helper/) — the optional windows helper

#### something broke?

message me on [discord](https://discord.com/users/599705734002769920), it works way better than issues here. tell me what you were doing and what happened.

<sub>fork of [neaxusxgod-png/INS-ui](https://github.com/neaxusxgod-png/INS-ui) · made for matcha</sub>

---

<div align="center"><sub>🐳 <b>adorablewhale</b> · <a href="https://adorablewhale.world/me">website</a> · <a href="https://discord.com/users/599705734002769920">discord</a> · <a href="https://github.com/adorablewhale">other projects</a></sub></div>

## Doc: HANDOFF.md

#### october 25: github2.0.4

owner authorized GitHub publication with Tiltline5.3.6. shared Canvas rows and numpad bindings are included with the2.0.4 teardown fix: Destroy marks dead early, guards cleared drawing cache, resets counters and is idempotent. all7 Python checks/official compile/195 locals previously passed; running local copy verified. publish insui.lua and tests/test_destroy_pool.py; unrelated loader.lua edits remain local.

### october 9: cloud sync cadence for the free plan (pushed to main, no version bump)

- watched sync (someone has the dashboard open) is every 15 seconds, was 5. the cloudflare free plan caps requests at 100k a day, and 5 seconds per running script used most of it. normal sync stays 60 seconds.
- tests/test_cloud_cadence.lua expects 15 seconds and passes in matcha against this insui.lua.
- the public loader and FischHub bootstrap load insui from the main branch, so this change reaches players on their next load. nothing else changed in this file.
- loader.lua and tests/test_loader_recovery.py had earlier uncommitted work from another session; they were NOT committed here.

### october 8: quiet update notifier (j5cks-2.0.1 local, unpublished)

- owner: only alert about reinjection when the UI is open, to protect sleeping users' macros. background version polling now queues per-script offers without toast/dialog/input changes. `Fix.UpdateShow` delivers before the polling timer guard once the menu is open, expanded, focused and not editing/showing another popup. newest queued version replaces older pending version; seen only on presentation. no-url offers explain reinjection. only explicit reload executes downloaded code.
- update dialogs carry `UpdateNotice`; closing via `Fix.SetOpen` immediately dismisses only that dialog. frame check also removes it if hidden/minimized. unrelated dialogs remain intact.
- test_update_notice.py reproduces old closed-menu interruption and covers async download finishing after close, pending delivery before next poll, duplicate suppression, focus/editor/modal gates, latest version replacement, no-url notice and explicit reload. all 5 Python suites pass; compile and 193 locals pass.
- copied to C:/matcha/workspace/INSUI/insui.lua; FischHub reinjections confirm local j5cks-2.0.1 loaded. live actual-source notifier fixture stays silent while closed, renders on open, disappears on close (full-desktop screenshot in Fisch/FischHub/update-notice-preview.png). full live network release flow not invoked. final menu closed/auto fish off.
- public remains j5cks-2.0.0 (6793974). no commit/push/release; pre-existing loader.lua edits untouched. graph refresh explicitly deferred.

### insui 2.0 remake - 2026-10-08 (local, unpublished)

owner asked for the menu remade around fischhub's features in the website style (mockup: claude.ai/artifact/KnkS8d251WzRUmhxwenSy8, owner approved it). approach chosen by the owner: same library and API, new look. j5cks-2.0.0 is in insui.lua and C:/matcha/workspace/INSUI/insui.lua (local copy wins over github by version). details in PATCHES.md. backup of 1.4.9: git HEAD. NOT pushed: main is what every public FischHub/TiltLine user downloads, so publishing needs the owner's go. the owner's own config was reset to legacy once (backup INSUI/FischHub/fischhub.pre2.json) because an early test saved the old purple look under skin 2.

### menu focus and mouse hotfix - 2026-10-07

INSUI j5cks-1.4.9 supersedes the 1.4.8 keyboard fix below. Matcha's setrobloxinput(false) on menu hover caused in-game focus/AFK loss and the library then discarded its own clicks. Matcha now keeps Roblox input enabled, while real foreground guards remain in place. other executors retain the existing capture policy. IsInteracting() lets Fisch pause simulated casting/shaking and both reel buttons while the cursor/editor/popup is using the menu; real foreground focus stays intact. an open menu viewed from outside its window does not count as interaction (existing mouse-cast open-menu guard remains). synthetic releases use a polled grace deadline plus physical-up sample; Fisch reports release immediately rather than relying on task.delay. no input is sent to unfocused applications.

live: owner confirmed clicks work; actual mouse pulses changed tabs and toggled reel speed off/on, restored original true/x3.4; input true, isrbxactive true, AFK child absent. P/menu and V previously verified for the included 1.4.8 orphan-editor fix. actual-source tests cover release tail/late release/both buttons/repress, menu interaction, held dual-reel pause/resume, lost focus/owed release and hidden editor repair; old library fails release-tail case. official compile passes, 193 INSUI / 166 Fisch top-level locals. no purchases or teleports used. Matcha global input cannot selectively consume a menu click while keeping game focus: the input pass-through policy is intentional; automation yields via IsInteracting. beta2.6.5-beta.2 uses this exact reviewed dependency. loader recovery remains separate/unpublished.

### insui 1.4.8 input hotfix - 2026-10-07

live user bug: menu closed with State.Focus still the reel-speed Slider, suppressing P/menu and every feature bind. clearing it immediately restored P. source close/minimize/Toggle/SetOpen cleanup plus per-frame orphan repair now cancel hidden edits/captures while preserving active modal/spotlight editors. test_hidden_edit_focus.py fails original1.4.7 and passes fix; overlay/loader suites still pass, compile/193locals. patched live library reproduced stale-slider close: focus/Typing cleared, Value preserved; P opens after initial controller calibration; V started auto fish then Stop restored off. rollout: public INSUI1.4.8 and private beta2.6.5-beta.2 matching library. loader.lua recovery remains local/unpublished. older checkpoints below are historical.

### insui local checkpoint - 2026-10-07

- local j5cks-1.4.7: validated dragged keybind overlay position in PackConfig/ApplyConfig; legacy/malformed input ignored, drag cancelled on load. actual-source regression fails old copy and passes new; isolated live save/load round-trip passed. original config restored. post-reload saved config also restored 430,620/hidden and original config restored; visual drag check pending. source/runtime copies match; compile/193 locals pass.
- loader sources (this repo and kit Matcha/loader) match: disabled autoexec has actionable gear message, MatchaLoader.Run() one-session recovery and Enable() preserving saved scripts. eight source scenarios pass; existing disabled choice respected. real restart/root trigger not verified. installed candidate C:/matcha/autoexec/insui_loader.lua (directory previously empty); two live runs chose local Fisch2.6.5/INSUI1.4.7 and finished. actual game restart remains unverified. no public release; current public1.4.6.
- owner authorized graph refresh; local new work supersedes historical candidate references below. Fisch feature continuation: HANDOFF_FEATURES_2026-10-07.md.

### insui handoff - 2026-10-06

- j5cks-1.4.6 published at 1480449; anonymous public bytes match the release commit.
- normal cloud sync 60 seconds; watched sync is 15 seconds (was 5, changed 2026-10-09 for the cloudflare free plan's request limits; see the top section). quiet deferral stays
  capped at 45 seconds (normal maximum gap 105 seconds plus network time).
- tests/test_cloud_cadence.lua is an isolated Matcha scheduler regression, no network
  or consent writes. new code passes, old code fails. compile and 193 locals pass.
- candidate copied to C:/matcha/workspace/INSUI/insui.lua and loaded by FischHub
  2.6.3 in the live game. online (60-second sync), auto fish off.
- website migration 0013 and INSUI-only version notice deployed, Worker
  bcc3056f-577b-438e-a39b-3051e2722c69. FischHub public version stays 2.6.2.
  direct D1 metadata confirms one heartbeat write instead of two; live sessions recovered.
- context: website hit D1's 100k daily write limit; direct API returned 7500 and
  normal live reporting resumed at 00:00 UTC (7 pm Chicago, Oct 6). see the kit's
  HANDOFF_V2.md. graph is stale; refresh only on owner approval.

## Doc: PATCHES.md

### october 8: quiet update notifier (j5cks-2.0.1 local, unpublished)

- owner: only alert about reinjection when the UI is open, to protect sleeping users' macros. background version polling now queues per-script offers without toast/dialog/input changes. `Fix.UpdateShow` delivers before the polling timer guard once the menu is open, expanded, focused and not editing/showing another popup. newest queued version replaces older pending version; seen only on presentation. no-url offers explain reinjection. only explicit reload executes downloaded code.
- update dialogs carry `UpdateNotice`; closing via `Fix.SetOpen` immediately dismisses only that dialog. frame check also removes it if hidden/minimized. unrelated dialogs remain intact.
### What this fork changes

#### j5cks-2.0.2 (2026-10-08)

- dashboard: actions take optional `{hint, risk}` (`h:Action(id, label, fn, options)`) and keep the order they were added; rows send their tooltip as `desc` and `RowClass:SetQuick()` / `row.Quick` marks the few settings shown on the website home tab; `h.state.headline = {level, title, detail}` is synced as the one status line. older scripts keep working unchanged (actions without options still ask for confirmation).
- includes 2.0.1: update notices wait until the menu is open, focused and idle; closing the menu dismisses its own update dialog; reloading still needs a click.

#### j5cks-2.0.0 local candidate (2026-10-08)

new default look, matching the website (adorablewhale.world): ink on black, Geist-style hierarchy with Matcha fonts, mono labels. same API: every 1.x script runs unchanged.

- window: full-width top bar (title, version, live status, search, minimize/close), text tab list with a 2px ink marker and an optional mono meta, sub-tabs as an indented list, a footer line (script text + menu key). the sidebar stays open by default; "collapse sidebar" still gives the icon rail.
- sections: mono label + hairline, description under it, no cards. rows are separated by hairlines and show their tooltip as a description under the row (up to 3 lines); `SetDescriptions(false)` restores hover tooltips.
- controls: 30x16 pill switch, flat 16px checkbox with a tick, 1px slider track with an ink fill and rectangular thumb (value in mono, click to type), outlined buttons, raised fields, kbd-style key chips (a dot marks toggle/always), "risk" tag on risky toggles, flat notifications / tooltip / dialog (ink confirm button), thin scrollbar.
- performance: gradients, fade lines, glows and halos are gone (each fade line was 10-26 draw objects per frame).
- additive API: `lib:SetStatus(text|fn)`, `lib:SetFooter(text|fn)`, `lib:SetDescriptions(on)`, `tab:SetMeta(text)`.
- configs: saved with `skin = 2`. a pre-2.0 config still loads its rows, keys, size and menu key, but not its old accent / background / card alphas / sidebar switch, so the new look shows once; after that, presets and colours save as before.
- tests: the five existing suites pass; compile passes, 193 top-level locals. live: FischHub 2.6.5 loads it from INSUI/insui.lua.

#### j5cks-1.4.9 (2026-10-07)

Matcha menu hover preserves Roblox input/focus instead of entering AFK and dropping clicks. other executors retain input capture. IsInteracting() exposes active menu use so gameplay scripts yield simulated input without focus loss. synthetic releases expire through frame polling after a grace period and physical-up sample, avoiding release-tail clicks and stuck suppression. owner confirmed live clicks work; mouse tabs and reel-speed checkbox off/on verified with focus true/AFK absent. source regressions cover both buttons, delayed physical release, repress, interaction and legacy executor capture.

#### j5cks-1.4.8 (2026-10-07)

closing a menu while typing a slider/textbox or capturing a bind could leave edit focus behind. the menu key and all feature hotkeys then stayed blocked while the hud kept running. close/minimize/toggle/SetOpen share input cleanup; the frame loop repairs hidden orphaned editors/captures, preserving modal/spotlight editing. unfinished slider edits are cancelled without invoking their callback. the actual-source regression fails the old version and passes the fix; live P opens and V activates auto fish after reproducing a closed slider, then auto fish restored off. published library also includes the prior overlay-position and SyntheticMouse additions. loader recovery source remains a separate local candidate.

#### j5cks-1.4.7 local candidate (2026-10-07)

keybind overlay dragged position round-trips through configs, validates finite coordinates and cancels dragging on load. existing configs remain compatible. isolated live save/load and actual-source regression pass; post-reload config restores position/visibility; visual drag check pending. loader recovery exposes explicit one-session run and persistent enable without deleting files. public stays1.4.6.

also in the 1.4.7 candidate: `lib:SyntheticMouse("m1"|"m2", held)`. menus read the physical button state, so a script's own simulated clicks (auto casting, reel control) could toggle whatever row was under the cursor. while a script says it holds a button, the menu ignores that button. FischHub 2.6.5 local calls it from its Input layer. compile passes, 193 locals; not live-click-tested yet.

#### j5cks-1.4.6 (2026-10-06)

unwatched cloud sessions sync every 60 seconds instead of 30. watched dashboards
keep five-second controls. the existing 45-second quiet deferral bounds the normal
heartbeat gap to 105 seconds before request time, inside the server's 120-second
live window. fewer requests and database writes; consent and unload stay unchanged.
isolated scheduler regression passes in Matcha and fails on 1.4.5; compile passes,
193 top-level locals. live FischHub loads this local copy and reports online.
pair with dashboard migration 0013, which removes the frequently
updated heartbeat index; the combined normal heartbeat cost drops from two writes
per 30 seconds to one per 60 seconds.

Base: [neaxusxgod-png/INS-ui](https://github.com/neaxusxgod-png/INS-ui) at `506859d`
(`uilib.min.lua`, its only commit). The patched library is `insui.lua`.

These fixes were first made inside two Matcha scripts, TiltLine (vendored copy) and
FischHub (find/replace patches before `loadstring`, plus workarounds in the script).
They now live here, so a script can `HttpGet` this file and use it as is.

The fork's own changes are marked `-- FIX:` in `insui.lua`. Every one was checked live
in Matcha on 2026-09-30.

#### From TiltLine (vendored copy)

| # | Problem | Fix |
|---|---|---|
| 1 | A custom accent colour was never the one saved. `PackConfig` writes `State.BaseAccentA/B`, but the colour pickers only called `ApplyAccents()`. | `PickFirst` / `PickSecond` also set the base colour. |
| 2 | Same bug in `PickPreset`, for both the "Default" branch and the preset branch. | Both set the base colour. |
| 3 | `ListConfigs` couldn't split a Windows path, because `"([^/\]+)"` unescapes to `[^/]+`. Every config came back as its full path, and `_autoload` / `_autosave` showed up in the list. | The pattern is now `"([^/\\]+)"`. |
| 4 | `Drawing.Fonts` keys (SystemBold, Minecraft, Pixel, Fortnite) are nil on some executors, which gave `table index is nil` in `FontWidth`. | They fall back to System/UI/Mono. |
| 5 | `httpget` errors crashed avatar and picture loading. | `Fix.HttpGet` tries `game:HttpGet`, then `httpget`, then `request`, all under pcall. |
| 6 | `ismouse1pressed`, `ismouse2pressed` and `iskeypressed` could be missing or throw. | `Fix.Mouse1Down` / `Fix.Mouse2Down` and `ReadKeys` fall back to `UserInputService`. |
| 7 | Matcha can't read the mouse wheel, so long tabs could only be scrolled with the bar. | Hold the middle mouse button over the list and drag. The arrow and page keys still work. |
| 8 | `setrobloxinput` could be missing. | It's called under pcall. |

#### From FischHub (runtime source patches)

| # | Problem | Fix |
|---|---|---|
| 9 | The script couldn't reach INSUI's private `State`. | Exposed as `lib._state`. |
| 10 | Keys are registered as `F1`, `Enter`, `Space`... but binds are looked up lowercase, so only letter and digit binds ever fired. | Lowercase aliases for every key. |
| 11 | The keybind overlay listed a toggle only when it had a key bound. | It lists every enabled toggle with a bind slot, showing `on` when there's no key. |
| 12 | Ctrl+Space opened search, and Ctrl and Space are game keys. | The hotkey is gone; the search bar still opens with a click. The Ctrl+Space hints are gone too. |
| 13 | Minimize shrank the window to a draggable 3-line bubble. | Minimize hides the window, and the menu key brings it back. |

#### From FischHub (script workarounds, now fixed in the library)

| # | Problem | Fix |
|---|---|---|
| 14 | `row:SetVisible(false)` only set `Row.Hidden`, which the layout never read. FischHub rebuilt `section.Rows` by hand instead. | Section height and row drawing skip hidden rows (`Fix.VisibleRows`). |
| 15 | `autoSave` / the **Auto-save** toggle set a flag that nothing read, so nothing was saved. | `Fix.AutoSaveStep`: every 2 s, starting 3 s after `CreateWindow` so autoload lands first, the config is written when it changed. The first write happens only if the file doesn't exist yet. `Destroy()` saves once more. |
| 16 | `Destroy()` left the avatar, logo, icon, backdrop, settings gear and sub-tab icons frozen on screen. An avatar download that finished after Destroy stayed there too. | `Fix.DropPictures` removes them all, and a late avatar is dropped as soon as it lands. |

#### Found while building this fork

| # | Problem | Fix |
|---|---|---|
| 17 | `SectionClass:Paragraph`, `:Progressbar` and `:Space` called `AddRow` before it was declared, so all three errored. The `Progress` and `Space` row kinds also had no height and no drawer. | They are defined after `AddRow`. `Paragraph` is an Info row. `Progressbar(name, v)` is a live text bar on a Label row (`row:Set(0..1)` moves it). `Space(h)` is an empty row. |
| 18 | The README says box lines accept a function, but the function itself got printed as text ("function: 0x..."). | `Fix.BoxValue` calls it every frame, for Text, Stat and Bar lines. |

#### Added by the fork

| # | What | How |
|---|---|---|
| 19 | Everything INSUI writes was scattered over the workspace root (`INSui_<title>/`, `INSui_av_*.dat`, `INSui_img_*.dat`). | It all lives under `INSUI/`: `INSUI/<title or configFolder>/` for configs, `INSUI/cache/` for pictures. `configFolder` may be nested (`"INSUI/MyHub"`), and each part is cleaned on its own. Parent folders are created as needed. |
| 20 | No way to control which scripts auto-execute. | `lib:RegisterAutoexec{ name, label, games, places, source, url }` writes `INSUI/autoexec.json`. The settings tab gets an **Auto-execute** section with a master switch and one toggle per registered script. `loader.lua` goes in Matcha's autoexec folder and runs the enabled scripts whose universe id (`games`) or place id (`places`) matches the game you join. |

#### Housekeeping

- The fork's helpers live on one `Fix` table. Matcha refuses a chunk with more than
  200 top-level locals; upstream has 192 and this file has 193.
- `InsUi.Version = "j5cks-1.1.1"`. Bump it with every change.

#### Not in the upstream README's code

`sec:Image`, `win:Unload` and `win:autoloadConfig` are listed in upstream's README, but
they don't exist in the library. Use `lib:Destroy()` and `lib:SetAutoLoad(name)`.

#### Checking a change

```bash
luau-compile --null insui.lua     # must compile (github.com/luau-lang/luau releases)
```

Then count top-level locals with `luau-ast` (keep them under 200), load the file in
Matcha, build a window, and take a full-desktop screenshot. Matcha's overlay doesn't
show up in a Roblox-window capture.

#### j5cks-1.2.0 (local candidate, 2026-09-30)

Universal lib:Helper client and helper/matcha-helper.bat: per-script dashboard/commands, heartbeat availability, relay edits/screenshots, watchdog, checked AFK focus, HTTP/clipboard/files/loader tools. All new library internals live on Fix; 193 top-level locals. See helper/README.md. Not committed or published.

#### j5cks-1.4.1 (2026-10-01)

Window stuck off-screen on autoexec. INSUI captured `workspace.CurrentCamera` once at load and
centred the window on its `ViewportSize`. Under autoexec, right after joining, the viewport can
read ~0 (the camera isn't ready, or Roblox swaps in a new one), so the window landed at about
`(-W/2, -H/2)`. Its drag bar was off-screen, and `ClampWindow` only ran while dragging, so it
couldn't be moved until the VM was reset.
- `Camera.ViewportSize` is read live from the current camera. A size under 320x240 falls back
  to the last good one (1920x1080 before any).
- `ClampWindow()` runs every frame, so a window placed against a bad viewport, or a saved
  off-screen position, comes back on screen.
Still 193 top-level locals.

One agreement (terms `2026-10-01.1`). The separate terms, cloud and reporting prompts are now a
single agreement. It lists everything kept for 30 days: Roblox name/ID, script/version, game,
launch time, whether a script is running and session length, and dashboard status/counters/
settings. It says the owner sees this on an admin page.
- "Disagree" is shown in red ("If you disagree, the script will not load."). The dialog is modal:
  only the buttons or Esc decide.
- `lib:Dialog` gained `warning` (red bold lines) and `modal`.
- Turning data sharing off (Cloud tab), deleting your data (Cloud tab or website), or turning it
  off on the website calls `Fix.AccessRevoke`. It forgets the agreement, shows a red notice,
  unloads every helper's `_G[name].Unload()` and destroys the UI. The next load asks again.
- The server accepts the old version so older copies keep syncing; live/session data only appears
  for launches under the new wording.

#### j5cks-1.4.2 (2026-10-01)

Update notices. A minute after load and then every 15 minutes, INSUI downloads
`adorablewhale.world/versions.json` (no-store, so it doesn't share GitHub's raw-cache lag). If INSUI
or a running script (`lib:Helper` name/version) is older than the list, it shows one notice and
offers "Reload now", which runs the script's registered autoexec URL. It waits until 6 minutes after
the list's `published` time so GitHub's raw copy has caught up. Nothing is uploaded.
Release step: `python Matcha/tools/versions.py`, then deploy the dashboard.

#### j5cks-1.4.3 (2026-10-01)

- `H:Rejoin(target)` asks the matcha helper (1.3.0+) to relaunch Roblox into your private server, or any public
  server when only a place id is given. `H:Shot()` asks it to upload a picture of the Roblox window to the dashboard.
- `H:Notify("update", ...)` refreshes that picture first, so the Discord stats message shows the game.
- Dashboard / Discord actions return their own message (`return ok, "why"`) instead of a bare "done".
- `loader.lua`: a local INSUI or script whose version is higher than the published one wins (dev PCs);
  everyone else keeps getting the release.

## Doc: docs/api.md

### INSUI (adorablewhale fork)

![preview](../assets/preview.png)

A Drawing-based UI library for the **Matcha** executor. This is a fork of
[neaxusxgod-png/INS-ui](https://github.com/neaxusxgod-png/INS-ui) with the fixes from
TiltLine and FischHub built in: keybinds for F-keys, saving that actually saves,
`SetVisible`, a clean `Destroy`, working `Paragraph`/`Progressbar`/`Space`, live box
lines, and more. See **[PATCHES.md](../PATCHES.md)** for the full list.

#### Universal helper (local j5cks-1.2.0 candidate)

`lib:Helper({name, version, features})` connects a script to `helper/matcha-helper.bat` for its dashboard,
commands, webhooks, watchdog and checked AFK focus. See [helper/README.md](../helper/README.md).
The helper-aware fork and helper are tested local changes; the public URL still serves the prior release.

#### Load

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/adorablewhale/insui/main/insui.lua"))()
local Lib = _G.INSUI
```

Matcha's `loadstring` drops a chunk's return value, so read the library from
`_G.INSUI` (also `_G.INSui`). `Lib.Version` is `"j5cks-..."`.

#### Start

```lua
local win = Lib:CreateWindow({ title = "My Hub", size = Vector2.new(700, 540), menuKey = "p",
    configFolder = "MyHub_ui", configName = "myhub", autoSave = true, gameInput = true })
win:AddSettingsTab("gear")

local tab = win:Tab("Combat", "crosshair")
local sec = tab:Section("Aimbot", "Left")

sec:Toggle("Enabled", false, function(on) end):AddKeybind("f1", "Toggle")
sec:Slider("FOV", 120, 1, 10, 500, "px", function(v) end)
```

P opens and closes the menu. Full example: [showcase.lua](../showcase.lua)

#### Window

```lua
Lib:CreateWindow({
    title       = "My Hub",
    subtitle    = "v1",                 -- or "auto" for the game name
    size        = Vector2.new(700, 540),
    position    = Vector2.new(40, 40),  -- default centred
    menuKey     = "p",
    theme       = { accent = Color3.fromRGB(255, 120, 160) },
    accentA     = Color3.fromRGB(122, 134, 255),
    accentB     = Color3.fromRGB(189, 130, 255),
    font        = "Proxima",
    logo        = "https://site.com/logo.png",
    logoSize    = 30,
    icon        = "https://site.com/icon.png",
    opacity     = 0.95,
    rounding    = 1,
    rowLines    = true,
    checkboxStyle = true,
    keybindOverlay = true,
    backgroundEffect = "Rain",
    backgroundEffectColor = Color3.fromRGB(160, 90, 255),
    spotlight   = true,               -- false turns search off entirely (no Ctrl+Space hotkey in this fork)
    configName  = "myhub",
    configFolder = "myhub",
    autoSave    = true,               -- works in this fork: saves within ~2 s of a change
    smartFps    = true,
    gameInput   = true,               -- see "Game input" below
    startOpen   = true,
})
```

`win:AddSettingsTab("gear")` adds the built-in settings tab. `win:SettingsSection("Mine", "Right")`
puts your own card in it.

Callable on `win` or `Lib`:

```lua
win:SetOpen(false)   win:IsOpen()      win:SetSize(800, 560)   win:SetPos(40, 40)
win:Center()         win:SetTitle("X") win:SetMenuKey("rightshift")
win:Destroy()        Lib:SetAutoLoad("myhub")   Lib:GetAutoLoad()
```

#### Tabs and sections

```lua
Lib:Category("VISUALS")
local tab = win:Tab("Visuals", "eye")
local left = tab:Section("Player ESP", "Left", "see players through walls")
local full = tab:Section("Notes", "Full")

local world = win:Tab("World", "globe")
world:Sub("Players", "users"):Section("List", "Left"):Toggle("Names", true)
```

Sides are `Left`, `Right`, `Full`. Click a section header to fold it. `Lib:SetLayout("top")`
moves the tabs to the top.

#### Widgets

```lua
sec:Toggle("God mode", false, function(on) end, "tooltip")
sec:Slider("Walk speed", 16, 1, 16, 250, "", function(v) end, "tooltip")
sec:RangeSlider("Distance", 25, 75, 1, 0, 100, "m", function(lo, hi) end)
sec:Dropdown("Mode", {"Closest"}, {"Closest", "Random"}, false, function(v) end)  -- v is a list: v[1]
sec:Colorpicker("ESP color", Color3.fromRGB(122, 134, 255), function(c, a) end, 0.5)
sec:Textbox("Name", "", function(text) end)
sec:Keybind("Panic", "k", function(key) end)          -- fires on rebind only, not on press
sec:Button("Rejoin", function() end):AddButton("Hop", function() end)
sec:Label("Status: idle")
sec:Label(function() return "live: " .. os.clock() end)  -- re-read every frame
sec:Info("longer help text that wraps")
sec:Paragraph("Title", "body text")
sec:Progressbar("Loading", 0.3)                        -- :Set(0..1) moves it
sec:Space(10)
sec:Divider("Advanced")
```

`Checkbox` is the same as `Toggle`. Dropdowns take `multi`, `tooltip`, `searchable` and
`maxSelections` as the 4th to 8th arguments. Pass a function instead of a list for a
dropdown that refreshes itself:

```lua
sec:Dropdown("Player", {}, function() return getNames() end, false, function(v) end)
```

#### Handles

```lua
local aim = sec:Toggle("Aimbot", false, function(on) end)
aim:AddKeybind("e", "Hold")                 -- key drives the toggle (Hold / Toggle / Always)
aim:AddKeybind("e", "Hold", function(on) end)  -- with a callback: its own hotkey, the toggle is untouched
aim:AddColorpicker("FOV color", Color3.fromRGB(120, 255, 140), function(c, a) end)
aim:SetRisk()

local wall = sec:Toggle("Wall check", true)
sec:Toggle("Visible only", false):DependsOn(wall)
```

```lua
h:Set(v)   h:Get()      h:Reset()      h:IsActivated()
h:SetText("New")        h:Tooltip("info")
h:SetColor(color)       h:SetRisk(true)   h:SetLocked(true)
h:SetVisible(false)     -- works in this fork
h.NoSave = true         -- keep a row out of INSUI's config (your script saves it itself)
```

Dropdown handles also take `UpdateChoices`, `AddChoice`, `RemoveChoice`, `ClearChoices`,
`SetSearchable`, `SetMaxSelections`, `SetRefresh` and `Refresh`. Set `h.Value = { "x" }`
to change the selection without firing the callback.

Keybind chips: left-click to rebind (Esc clears), right-click for the mode. The key names
are lowercase: `"f1"`, `"enter"`, `"space"`, `"a"`, `"leftshift"` and so on.

#### Values

```lua
Lib:GetValue("Combat.Aimbot.Enabled")      -- "Tab.Section.Row"
Lib:SetValue("Combat.Aimbot.FOV", 90)      -- sets and fires the callback
```

#### Notifications and dialogs

```lua
Lib:Notify("Aimbot", "enabled", 3, "success")    -- success / warning / error / info (shown lowercase)

Lib:Dialog({
    title = "Unload?",
    text = "Remove the menu?",
    confirm = "Unload",
    onConfirm = function() Lib:Destroy() end,
})
```

#### Floating boxes (HUD)

```lua
local box = Lib:CreateBox({ title = "Stats", position = Vector2.new(20, 140), width = 200 })
local kills = box:Text("kills: 0")
box:Stat("State | FARMING")      -- "Label | value" is drawn as two columns
box:Bar(0.5)
box:Text(function() return "fps: " .. getFps() end)   -- live, works in this fork
kills.Value = "kills: 3"          -- lines are tables: change .Value / .Color
box:SetTitle("Session")   box:SetVisible(false)   box:Clear()   box:Remove()
```

The box can be dragged by its title while the menu is open, and `box.X` / `box.Y` hold
its position.

#### 2.0 additions

```lua
lib:SetStatus("fishing · 34 caught")        -- live text in the top bar (or a function, called each frame)
lib:SetFooter(function() return "world  night · clear" end) -- mono line along the bottom
lib:SetDescriptions(false)                   -- row tooltips on hover instead of under each row
fishingTab:SetMeta("on")                     -- short mono note to the right of a tab's name
```

Row tooltips (the last argument of Toggle, Slider, Dropdown, Textbox, Button, Keybind) show as a
description under the row by default.

#### Look

```lua
Lib:ApplyThemePreset("Indigo")
Lib:SetAccent(Color3.fromRGB(122, 134, 255), Color3.fromRGB(189, 130, 255))
Lib:SetTheme({ accent = Color3.fromRGB(255, 120, 160) })
Lib:SetFont("Minecraft")
Lib:SetLayout("top")
Lib:SetOpacity(0.9)      Lib:SetRounding(1.5)     Lib:SetRowLines(true)
Lib:SetPerformance(true) Lib:SetCheckboxStyle(true)
Lib:SetKeybindOverlay(false)
Lib:SetBackgroundEffect("Snow")
Lib:SetBackgroundEffectColor(Color3.fromRGB(120, 200, 255))
Lib:SetBackgroundImage("https://site.com/pic.png", 0.5)
Lib:OpenSettings()       Lib:OpenSpotlight()
Lib:SetSpotlight(false)  Lib:SetGameInput(true)
```

Presets: Indigo NeverBlox Lemon Mono Sunset Mint Rose Gold Crimson Ocean Toxic Lavender Aqua
Ember Cyber Bubblegum Forest Slate Cherry Aurora Sky Magma Grape Steel Peach Neon Waifu.

Fonts: Default Bold Proxima Proggy Minecraft JetBrains Pixel Fortnite.

Effects: Off Snow Matrix Rain.

#### Configs

```lua
Lib:SaveConfig("pvp")   Lib:LoadConfig("pvp")   Lib:DeleteConfig("pvp")
Lib:ListConfigs()       Lib:ExportConfig()      Lib:ImportConfig(code)
Lib:SetAutoLoad("pvp")  -- load this config at every launch (writes <folder>/_autoload.json)
```

Everything with a value is saved: widgets, keybinds, theme, font, layout and appearance.
Configs go in `<configFolder>/<name>.json`, or `INSUI/<title>/` without a `configFolder`.
Keys are `"Tab.Section.Row"`, so renaming a row loses its saved value.

#### Game input

While the cursor is over the menu, INSUI calls `setrobloxinput(false)`, which also swallows
**simulated** `keypress` / `mouse1press` from your script. Before sending input, do this:

```lua
local function toGame(fn)
    pcall(setrobloxinput, true)
    local ok, err = pcall(fn)
    pcall(function() Lib:SetGameInput(true) end)   -- let INSUI re-apply its own state
    return ok, err
end
toGame(function() keypress(0x45) end)
```

`gameInput = false` holds input back the whole time the menu is open. `true` releases it
whenever the cursor leaves the window and no popup is open. `"always"` never holds it back.

On Matcha, all three settings keep Roblox input enabled: its global blocker makes
Roblox lose in-game focus and marks the player AFK. Use `Lib:IsInteracting()` to
yield simulated mouse/key input while the cursor is over the open menu, an editor
is active, or a popup/dialog is open. Real foreground focus guards still apply.
Other executors retain the capture policies above.

#### Search

Click the box in the title bar and type to jump to any widget in any tab. This fork has no
Ctrl+Space hotkey. `Lib:SetSpotlight(false)` turns search off entirely.

#### Icons

Names only, all built in:

```
alert bell book book-closed box bug calendar camera cart check chevron-large-left
chevron-large-right chevron-small-down chevron-small-up circle-i circle-question clock close
cloud code cog compass controller crosshair crosshairs crown delete discord edit email envelope
eye fire flag flame folder gamepad gauge gear gift-box globe globe-simplified grid hash hashtag
headphones heart home house image info key layers leaf lightning lightning-bolt location-pin
location-pin-map lock lock-closed magnifying-glass mail map menu mic microphone minus minus-small
monitor moon notification pause pause-small pencil pencil-square people person phone photo-camera
pin play play-small plus plus-small question robux rocket search settings shield shield-check
shopping-cart skull sliders sound speaker speed speedometer star stop stop-small sun sword swords
tag target three-bars-horizontal three-dots-horizontal three-sliders-horizontal time trash
trash-can triangle-exclamation trophy two-people two-stacked-squares user users volume wallet
warning world x zap
```

`logo`, `icon` and the background take a URL, a file from the workspace folder, or raw PNG bytes.

#### Auto-execute (loader)

Put [loader.lua](loader.lua) in Matcha's auto-execute folder (`C:/matcha/autoexec`) once. Then, in each
script, after the window is built:

```lua
Lib:RegisterAutoexec({
    name   = "MyHub",
    label  = "Some Game",                  -- shown next to the toggle
    games  = { 1234567890 },               -- universe ids (game.GameId): every place of the game
    places = { 9876543210 },               -- and/or exact place ids
    source = "Some Game/MyHub/myhub.lua",  -- workspace path the loader reads
    url    = "https://raw.githubusercontent.com/you/myhub-loader/main/MyHub.lua",  -- used when source is missing
})
```

The list lives in `INSUI/autoexec.json`. Every INSUI script's settings tab shows an **Auto-execute** section
with a master switch and one toggle per script, and a new entry starts on. The loader waits for the game to
load, then runs each enabled script whose `games` or `places` match.

#### Files

Everything INSUI writes is under `INSUI/` in the workspace: `INSUI/<configFolder or title>/` for configs
(pass `configFolder = "INSUI/MyHub"`), `INSUI/cache/` for pictures, and `INSUI/autoexec.json`.

#### Unload cleanly

```lua
Lib:Destroy()   -- removes every drawing and picture, saves the config if autoSave is on,
                -- calls setrobloxinput(true) and clears _G.INSUI
```

Upstream's README also lists `sec:Image`, `win:Unload` and `win:autoloadConfig`, but they
don't exist in the library.

#### Cloud dashboard section

```lua
Lib:AddCloudTab(win)                -- a separate cloud dashboard tab
local online = win:Tab("online", "cloud")
Lib:AddCloudTab(win, online)        -- dashboard section in this tab's right column (1.4.4)
```

the section provides masked key display, copy/replace controls and data-sharing/deletion actions.
pass a tab belonging to the same window. the optional tab argument preserves existing one-argument callers.
windows helper features remain a separate opt-in; cloud controls do not require the helper.

#### Credit

The original library is by [neaxusxgod-png](https://github.com/neaxusxgod-png/INS-ui). This fork
only adds fixes, and each one is listed in [PATCHES.md](../PATCHES.md).

## Doc: helper/README.md

### Matcha helper

Download [installer.exe](https://adorablewhale.world/downloads/installer.exe) from
Account or [the stable GitHub release](https://github.com/adorablewhale/matcha-helper/releases/latest).
Open it, choose the Matcha workspace and press Install. No unzipping or administrator
rights. Search **Matcha helper** in Windows to open the status window; optional
Startup starts it in the tray. Close hides the window; tray Quit stops the backend.

Helper 1.2.0 checks signed stable GitHub releases at startup/every four hours and
applies them while sleeping. A pinned RSA key verifies metadata; the ZIP digest,
size, exact file list and binary version are checked before installation. Pause
delays updates. Turn automatic updates off or check manually in the window/tray.
Network or verification failure leaves the installed helper working. Workspace,
startup and script settings survive updates.

Canonical source is `Matcha/tools/helper` and public `adorablewhale/matcha-helper`.
This `native/` folder is a generated readable distribution copy; edit canonical
source and refresh the mirror. `source-code.txt` contains the complete app, updater,
installer and build tools. Signing material is private outside Git. See
native/README.txt for builds, tests and approved release publication.

The installed files live under `%LOCALAPPDATA%/matcha-helper`. Uninstall from the
tray or the package's uninstall.cmd. It stops only verified helper processes and
recycles managed files and Start menu/Startup shortcuts, preserving script settings
and unknown files. Shutdown validates the real EXE/backend path and creation time
even when process.json is stale. The backend accepts UTF-8 JSON with or without a BOM.

The manual BAT remains available: double-click and keep its window open. Use one
helper on localhost port 47210. Features are optional per script; `windows=false`
never wakes it. Fresh accepted local state wakes the native helper, and stale/unloaded
scripts put it to sleep. Sleep does no automatic focus/input/screenshots. Pause
stops Windows features; cloud dashboards/Discord continue without the helper.

AFK is off by default, waits for user idle time, checks focus before O/I and restores
the previous window. Generic AFK uses the configured background interval. A separately
armed local watchdog may send its one disconnect alert after a stall.

The listener binds only to 127.0.0.1 with Host/Origin checks and a per-start local
token. File writes use canonical workspace/autoexec paths and reject linked paths
and alternate streams. Screenshots capture Roblox only. Never publish token.txt,
webhook URLs or private workspace configuration. FischHub's Discord settings live
on the hosted website, with encrypted URLs never returned to the script.

`lib:Helper({name,version,windows,features})` supplies state, Log, Watch, NeedFocus,
Action, Enabled, Up, Request, Clipboard, Open and WriteFile. Up reads the heartbeat;
it does not block Matcha with an HTTP probe. INSUI writes state every two seconds,
validates commands, rejects preexisting commands and marks unload on Destroy.

Evidence: the Matcha kit's VERIFICATION.md and HANDOFF_V2.md. Future publication and
Discord announcements require the owner's respective authorization.
