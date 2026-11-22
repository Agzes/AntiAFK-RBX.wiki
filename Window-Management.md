<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Window Management</h1>
</div>

## Overview

Everything on the **Auto+Utils** / **Misc** pages that manipulates Roblox windows: hiding, opacity, muting, focus restoration, sleep blocking and mass-close. These utilities can run manually (tray `Utils`) and/or automatically with Anti-AFK sessions.

## How Roblox windows are found

```mermaid
flowchart TD
    A["Toolhelp snapshot: PIDs of RobloxPlayerBeta.exe"] --> B["EnumWindows filter"]
    B --> C["has non-empty title?"]
    B --> D["not an IME helper window (Default IME / MSCTFIME UI)"]
    B --> E["belongs to a found PID"]
    C --> F["deduplicate by PID"]
    D --> F
    E --> F
    F --> G["window list (hidden windows included when needed)"]
```

[Custom Process Search](Custom-Process-Search) can extend or replace this targeting for other games.

## Hide / Show Roblox

- **Hide all**: every Roblox window disappears from screen and taskbar; the program remembers its own hidden set.
- **Show all**: restores exactly those windows.
- Windows that Roblox _itself_ put into **its tray** (Roblox has a built-in minimize-to-tray feature) are detected and never touched - the program distinguishes "closed by user" from "closed to Roblox's tray".
- `Auto-Hide Roblox` hides clients automatically while Anti-AFK runs (stealth mode).
- CLI: `--auto-hide on|off`, utilities `--utils-hide-all` / `--utils-show-all`.

## Opacity (70%)

Makes background clients translucent (`SetLayeredWindowAttributes`, alpha 180).

- Manual toggle, session override, or `Auto Opacity` during sessions.
- Per-instance override in the [Instance Manager](Multi-Instance).
- ⚠️ Can conflict with [Auto-Reconnect](Auto-Reconnect) pixel detection - the app warns about this combination.

## Auto-Mute + Unmute on focus

Silences Roblox audio sessions (per-process volume = 0, Windows Core Audio APIs):

| Option            | Behavior                                                                              |
| ----------------- | ------------------------------------------------------------------------------------- |
| `Mute Roblox`     | mute all current + future Roblox processes                                            |
| `Unmute on focus` | while muted: the client you focus becomes audible, previously focused one is re-muted |

Per-instance mute override available. CLI: `--auto-mute on|off`, `--unmute-on-focus on|off`.

## Restore Window methods

After acting on windows the engine returns focus to whatever you were doing:

| Method                    | Registry | Mechanism                                                                                               |
| ------------------------- | -------- | ------------------------------------------------------------------------------------------------------- |
| `Off`                     | 0        | do nothing                                                                                              |
| `SetForeground` (default) | 1        | Win32 foreground restore with thread-input attachment                                                   |
| `Alt+Tab (Legacy)`        | 2        | one synthetic Alt+Tab                                                                                   |
| `Smart Alt+Tab`           | 3        | Alt+Tab walked N steps where N = number of Roblox windows - skips **all** of them and lands on your app |

CLI: `--restore-window off|foreground|alttab|smart`.

## Do Not Sleep

Prevents Windows from sleeping/idling the display while farming in **Advanced Mode** (paused while Simple Mode is active):

- ON -> `PowerCreateRequest` / `PowerSetRequest` (`PowerRequestSystemRequired` + `PowerRequestDisplayRequired`)
- OFF -> `PowerClearRequest`
- Toggle only; no scheduling. Registry `DoNotSleep`; CLI `--do-not-sleep on|off`.

Note: `Hide/Show Roblox`, `Opacity (70%)`, `Auto-Mute Roblox`, and `Do Not Sleep` are paused while **Simple Mode** is active (saved settings are preserved).

## Close All Roblox

Tray `Utils → Close All Roblox` (+ Main UI row): asks confirmation, sends `WM_CLOSE` to every client, waits ~0.8 s, then force-terminates survivors after ~1.5 s. CLI: `--utils-close-all`.

---

Related: [Grid Snap](Grid-Snap) • [Multi-Instance](Multi-Instance) • [FPS Capper](FPS-Capper)
