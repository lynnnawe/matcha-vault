---
repo: "catowice/p"
url: "https://github.com/catowice/p"
license: "none (all rights reserved by default)"
updated: "2026-08-09T16:47:23Z"
stars: 16
tags: [matcha, repo]
---

# catowice/p

> my little matcha ui library

- **GitHub:** https://github.com/catowice/p
- **License:** none (all rights reserved by default)

## Scripts

- [[library (catowice)]] — `library.lua` (1572 lines)

## README

## Preview (after running `UILib:ShowDemoMenu()`)

![preview](https://files.kokot.club/files/uploads/ya5jm6o)



> [!NOTE]
> This UI library is intended to be used with Matcha software

## Doc: DOCS.md

quick docs

```lua
loadstring(game:HttpGet('https://raw.githubusercontent.com/catowice/p/refs/heads/main/library.lua'))() -- returns Menu
UILib:ShowDemoMenu()
```

### Menu
```lua
Menu:SetWatermarkEnabled(watermarkEnabled: boolean)
Menu:SetMenuTitle(newTitle: string)
Menu:SetMenuSize(newSize: Vector2)
Menu:SetMenuPosition(newPos: Vector2)
Menu:CenterMenu()
Menu:Tab(tabName: string) -> Tab
Menu:Notification(text: string, duration: number)
Menu:RegisterActivity(callback: function) -> Activity
Menu:CreateSettingsTab(customName: string) -> settingsTab: Tab, menuSection: Section, themingSection: Section
Menu:ShowDemoMenu()
Menu:Unload()
```

### Activity
```lua
Activity:Remove()
```

### Tab
```lua
Menu:Section(sectionName: string) -> Section
```

### Section
```lua
Section:Toggle(label: string, value: boolean, callback: function, unsafe: bool, tooltip: str) -> Item
Section:Slider(label: string, value: number, step: number, min: number, max: number, suffix: string, callback: function) -> Item
Section:Dropdown(label: string, value: table, choices: table, multi: boolean, callback: function) -> Item
Section:Button(label: string, callback: function) -> Item
Section:Textbox(label: string, value: boolean, callback: function) -> Item
```

### Item
```lua
-- supports: Toggle
Item:AddColorpicker(label: string, value: Color3, callback: function) -> Item
Item:AddKeybind(value: string, mode: string, canChange: boolean, callback: function) -> Item

-- supports: Dropdown
Item:UpdateChoices(newChoices: table)

-- if item takes in a value
Item:Set(value: any)
```
