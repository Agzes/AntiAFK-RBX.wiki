<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Custom Process Search</h1>
</div>

## Overview

By default AntiAFK-RBX targets `RobloxPlayerBeta.exe`. Custom Process Search redirects **everything** - anti-AFK clicks, key simulation, auto-mute, opacity, grid, FPS cap, reconnect checks - to processes/windows of your choice. Use it to keep other games or apps alive the same way.

> ⚠️ Enabling shows a warning first, because it changes what every action will touch.

## Where to configure

Tray: `Settings → Custom Process Search` →

- `Enable` (ID-gated confirmation)
- `Set Process Names...` - names separated by semicolons, e.g. `eurotrucks2.exe;Roblox;My Game Client`
- `Exclude Built-in Names` - stop targeting Roblox entirely

Main UI: **Advanced → Custom Process Search** (+ gear). CLI: `--custom-process-search on|off`, `--custom-process-names "<list>"`, `--custom-process-exclude-builtin`.

## Matching rules

```mermaid
flowchart TD
    A["Target entry from your list"] --> B{"looks like an .exe name?"}
    B -- "yes (auto-appends .exe)" --> C{"process exe equals entry? (case-insensitive)"}
    C -- "yes" --> HIT["window is targeted"]
    C -- "no" --> MISS
    B -- "no" --> D{"window title contains entry as substring? (case-insensitive)"}
    D -- "yes" --> HIT
    D -- "no" --> MISS["not targeted"]
```

- Entries are split on semicolons and trimmed.
- Matching merges with normal Roblox discovery unless _Exclude Built-in Names_ is on.
- The FPS capper uses the same process list; per-instance overrides resolve through each process's main window.

## Typical use cases

| Scenario                 | Example list                         |
| ------------------------ | ------------------------------------ |
| another game's idle kick | `mygame.exe`                         |
| cloud gaming session     | window title substring `GeForce NOW` |
| Roblox + a second game   | leave Exclude off: `mygame.exe`      |

## Notes

- Window-title matching means renaming a window (e.g. via [Instance Manager](Multi-Instance)) can change targeting.
- Everything downstream behaves identically - intervals, User-Safe, statistics, webhooks all apply to custom targets.

---

Related: [Multi-Instance](Multi-Instance) • [Anti-AFK Engine](AntiAFK-Core-Engine)
