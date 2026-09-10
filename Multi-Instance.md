<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Multi-Instance</h1>
</div>

## Overview

Roblox normally allows only one client (`ROBLOX_singletonEvent` mutex). Multi-Instance bypass creates/holds that mutex name first, so you can open as many clients as your PC handles - and AntiAFK-RBX then manages all of them.

## The bypass lifecycle

```mermaid
flowchart TD
    A["App start (or toggle ON)"] --> B{"Create / acquire ROBLOX_singletonEvent"}
    B -- "created" --> OK["Bypass active tray icon gets MULTI badge"]
    B -- "already exists" --> C{"Can we acquire it?"}
    C -- "yes" --> OK
    C -- "no" --> D{"Any Roblox already running?"}
    D -- "yes" --> OK2["treat as active (bypass effectively present)"]
    D -- "no" --> ERR["banner: 'Mutex registration failed'"]
    ERR --> E{"Retry loop: 5 attempts x 500 ms"}
    E -- "success" --> OK
    E -- "fail" --> F["Error dialog with options"]
    F --> G["Try Again / Close Roblox & Try Again / Ignore"]
    H["Every AFK cycle"] -.->|"self-heal: re-acquire if lost"| B
```

- Status chip on the General page shows mutex state at a glance; clicking it opens the retry dialog.
- `Ignore` silences the warning for the session (`Retry Multi-Instance` in tray re-enables checking).
- Anti-AFK works even without the bypass - the banner only warns about _new_ clients.
- Toggle: **General → Multi-Instance bypass**, CLI `--multi-instance on|off`. Registry: `MultiSupport`.

> Note: this is about Roblox's own single-instance lock. The program's own single-instance behavior is separate: launching a second copy of AntiAFK-RBX brings the running instance's window to the front (restoring it if minimized) and shows an "already running" message unless you pass `--force` (restarts it; `--force` aborts safely if the running copy cannot be closed).

## Multi-Instance Delay

When one action cycle visits several windows back-to-back, this adds a pause **between windows** (not between launches). Configure it in its own sub-window: gear icon on the **General** page Multi-Instance row, or tray `Settings → Multi-Instance Delay`:

| Preset             | Value                         |
| ------------------ | ----------------------------- |
| Minimum            | 0 ms (default)                |
| 1 / 3 / 5 / 10 sec | 1000 / 3000 / 5000 / 10000 ms |
| Custom             | 50 - 60000 ms                 |

Useful to look less bot-like on farms of many clients. Registry `MultiInstanceInterval`; CLI `--multi-instance-interval <ms>`.

## Instance Manager

The per-window control center (**General → Instance Manager**, tray `Settings → Instance manager`, CLI n/a). Live list of every detected client; multi-select supported.

```mermaid
flowchart LR
    subgraph IM["Instance Manager window"]
        L["Live client list (auto-refresh 500 ms)"] --> S["select one or many"]
        S --> T["apply settings"]
    end
    T --> O1["Toggles: Anti-AFK, Mute, Opacity, Hide, FPS cap, Reconnect, Reset, Macros"]
    T --> O2["Preset dropdown: Default / All off / All on / custom + Create New Preset"]
    T --> O3["Buttons: Show / Hide / Geometry / Rename / Close Client"]
```

- **Per-instance overrides** beat global settings: e.g. farm 5 clients while actively playing the 6th (disable its Anti-AFK), or give one client its own [macro set](Macro-Triggers).
- **Geometry** opens an X/Y/W/H dialog that positions selected clients pixel-exact.
- **Rename** changes window titles so you can tell instances apart.
- Custom presets are stored in Registry as `InstancePreset<i>` strings (up to 32) - they persist across restarts and travel inside settings [exports](Settings-Import-Export).
- Per-instance reconnect opt-out also gates the reconnect monitor.

---

Related: [Grid Snap](Grid-Snap) • [Window Management](Window-Management) • [Macros](Macros)
