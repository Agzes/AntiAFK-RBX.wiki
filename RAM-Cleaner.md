<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • RAM Cleaner</h1>
</div>

## Overview

Long-running Roblox clients accumulate working-set memory. The RAM Cleaner periodically asks Windows to trim each Roblox process (`EmptyWorkingSet`), pushing idle pages to the standby list. Memory is reclaimed safely - the OS returns pages instantly if the game needs them back.

## Modes

| Mode          | Registry value | Cleans when                                                                        |
| ------------- | -------------- | ---------------------------------------------------------------------------------- |
| `Time Cycle`  | 0              | every N seconds (default **120 s**, range 1 - 86400)                               |
| `Smart Clean` | 1              | any Roblox process exceeds the MB threshold (default **500 MB**, range 50 - 16384) |
| `Hybrid`      | 2              | time **or** threshold, whichever first                                             |

A background thread ticks every ~5 seconds and evaluates the rule.

```mermaid
flowchart TD
    A["RAM Cleaner thread (tick every 5 s)"] --> B{"Enabled?"}
    B -- "no" --> A
    B --> C{"Mode"}
    C -- "Time / Hybrid" --> D{"interval elapsed?"}
    C -- "Smart / Hybrid" --> E{"any process working set > limit?"}
    D -- "yes" --> F["EmptyWorkingSet() for every Roblox PID"]
    E -- "yes" --> F
    D -- "no" --> A
    E -- "no" --> A
    F --> G{"cleaned > 0?"}
    G -- "yes" --> H["optional Discord event: 'RAM Cleaner optimized N processes'"]
    G -- "no" --> A
    H --> A
```

## Where to configure

- Main UI: **Auto+Utils → RAM Cleaner** toggle (auto-start flag), gear icon opens the **RAM Cleaner** sub-window (mode dropdown, cycle time, RAM limit); broom button cleans immediately.
- Tray: `Settings → RAM Cleaner` - enable, auto-start with AntiAFK, mode radios, interval and limit dialogs.
- CLI: `--ram-cleaner on|off`, `--ram-cleaner-mode time|smart|hybrid|disabled`, `--ram-cleaner-interval <sec>`, `--ram-cleaner-limit <mb>`, one-shot `--ram-clean-now`.

Registry keys: `RamCleanerEnabled` (= _Auto-start with AntiAFK_), `RamCleanerMode`, `RamCleanerInterval`, `RamCleanerLimit`.

## Auto-start behavior

The saved switch means **"auto-enable when [Anti-AFK starts](AntiAFK-Core-Engine)"**: the cleaner runs only during protection sessions by default. The tray `Utils → Clean Roblox RAM Now` command works anytime.

## Notes

- `EmptyWorkingSet` is a hint, not a kill: worst case the game re-faults some pages (brief disk activity).
- Pair with the [FPS Capper](FPS-Capper): capped clients allocate far less over time.
- For 10+ client farms a Smart limit of ~400 MB keeps total memory flat.
