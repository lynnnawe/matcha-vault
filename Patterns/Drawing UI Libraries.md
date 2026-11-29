---
tags: [matcha, pattern, ui]
---

# Drawing UI Libraries

Matcha has no `Instance.new`, so there are no ScreenGuis. Every menu is built from `Drawing` objects: `Square` for panels, `Text` for labels, `Line` for borders and `Circle` for knobs. The library also does its own hit-testing with the mouse position, `ismouse1pressed()`, and VK keys for keybinds.

Related: [[Drawing]] · [[UI Libraries]] (folder index) · [[ui-library]] (94 scripts) · [[Input & Keybinds]]

## Anatomy (common to almost all of them)

1. **Element tree.** A Window holds Tabs, which hold Sections, which hold widgets (Toggle, Slider, Dropdown, Keybind, ColorPicker, Button, Textbox).
2. **Layout pass.** Each widget has a fixed row height (often 20–36 px). The section stacks rows, and the window stores its position so it can be dragged.
3. **Render loop.** On `RenderStepped`, set each drawing's `Position`/`Visible` from the layout, and hide anything outside the active tab.
4. **Input pass.** Read the mouse position (`game.Players.LocalPlayer:GetMouse()`.X/Y), detect the click edge with `ismouse1pressed()`, and find which widget's rectangle contains the cursor.
5. **Text input.** Poll VK codes `0x30`–`0x5A` plus shift, since there are no TextBox instances.
6. **Callbacks and flags.** Widgets write to a `Flags` table and call `callback(value)`. SaveManager-style modules serialise `Flags`. See [[Config Save & Load]].

## Libraries in the vault

| Library | Note | Notes |
|---|---|---|
| insui | `insui (adorablewhale)` | Clean, documented API (`Repos/adorablewhale - insui` has `docs/api.md`) |
| Swangy / matchaUI | `Library (YoungSlaves)` | Repo ships an `LLM.md` usage guide for AI |
| Polarize | `Polarize (hodvfjcdssdcijjoids-dot)` | Drawing UI for Matcha LuaVM, with examples |
| PeggleUI | `PeggleLib (PEGGLE)` | Large widget set |
| Linoria-inspired | `example (Shoobie-code)` | Linoria-style API |
| Ghost UI | `loader (spook-py)`, `docs (spook-py)` | GPL-3.0 |
| Aincrad / Chrome Hearts | `aincrad_ui (9tmr)`, `chrome_hearts_ui (9tmr)` | Themed standalone UIs |
| MatchaLib | `matchalib`, `matchalibv2 (holasoywawijon-prog)`, `Library (NoctaliaLua)` | |
| HeatRelax UI | `Ui Library (HeatRelax)`, `Aimbot Library (HeatRelax)` | |
| Others | `Library (GeorgeRoblox)`, `Cactuslib (GrodiCode)`, `MatchaUI (CottonCandiii)`, `MatchaUI (shystemcito)`, `NovaUI`, `library (xposn)`, `library (catowice)`, `FSSHaxx`/`KeepHaxx (zuxity)` | |

If you're writing a new UI, start from **insui** or **Swangy**, since both have written API docs. Read `PeggleLib` if you want to see how a larger widget set is put together.
