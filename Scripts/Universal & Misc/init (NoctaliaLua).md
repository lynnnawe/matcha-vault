---
title: "init.luau"
repo: "NoctaliaLua/MatchaLib"
author: "NoctaliaLua"
source: "https://github.com/NoctaliaLua/MatchaLib/blob/HEAD/init.luau"
path: "init.luau"
game: ""
category: "Universal & Misc"
license: "none (all rights reserved by default)"
lines: 5
features: []
tags: [matcha, script]
---

# init.luau

- **Repo:** [[NoctaliaLua - MatchaLib]] ([GitHub](https://github.com/NoctaliaLua/MatchaLib/blob/HEAD/init.luau))
- **Game:** universal / not game-specific
- **Features:** -
- **License:** none (all rights reserved by default)
- **Size:** 5 lines

## Source

```lua
return {
    Library = require("./noctalialibfork/Library"),
    SaveManager = require("./noctalialibfork/addons/SaveManager"),
    ThemeManager = require("./noctalialibfork/addons/ThemeManager")
}
```
