---
tags: [matcha, docs, gitbook]
source: "https://matcha-latte.gitbook.io/matcha"
origin: "official Matcha GitBook (matcha-latte)"
fetched: 2026-11-29
---

> Source: https://matcha-latte.gitbook.io/matcha (official Matcha GitBook (matcha-latte), fetched 2026-11-29)

# Miscellaneous Functions

### run\_secure

```lua
function run_secure(text: string)
```

Run protected code.

> [!warning]
Code protection is not available to the public!


### Set Fast Flag <a href="#set-fast-flag" id="set-fast-flag"></a>

```lua
function setfflag(FFlag: string, value: string)
```

Sets `FFlag` with `Value`.&#x20;

> [!warning]
This function is not complete!


### Get Fast Flag <a href="#set-fast-flag" id="set-fast-flag"></a>

```lua
function getfflag(FFlag: string)
```

Sets `FFlag` with `Value`.&#x20;

> [!warning]
This function is not complete!


### require

> [!info]
Require only accepts files ending with `.lua` and `.luau`


```lua
function require(path: string): table
```

### wait

```lua
function wait(time: number)
```

### spawn

```lua
function spawn(target: function): nil
```

### task.spawn

```lua
function task.spawn(target: function): nil
```

### task.wait

```lua
function task.wait(time: number)
```
