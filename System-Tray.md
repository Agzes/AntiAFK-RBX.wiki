<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • System Tray</h1>
</div>

## Overview

The tray icon is the always-present control center: start/stop, quick utilities and (in Legacy mode) the entire configuration UI.

## Icon states

| State           | Icon                 | Meaning                       |
| --------------- | -------------------- | ----------------------------- |
| Stopped         | gray logo            | protection off                |
| Running         | colored logo         | Anti-AFK active               |
| Running (Multi) | colored logo + badge | active with 2+ Roblox clients |

Tooltip: _"AntiAFK-RBX • Click right mouse button for menu"_.

## Mouse behavior

```mermaid
flowchart LR
    A["Tray icon click"] --> B{"Button?"}
    B -- "Left" --> C{"Legacy UI mode?"}
    C -- "no (modern)" --> D["Open Main UI window"]
    C -- "yes" --> E["nothing"]
    B -- "Right" --> F["Dark context menu at cursor"]
```

If Explorer crashes and restarts, the icon re-registers itself automatically (`TaskbarCreated` handler with retries).

## Menu structure

**Modern mode (`!UseLegacyUi`):**

- `AntiAFK-RBX by Agzes` submenu (`About AntiAFK-RBX`, `What's New in v4`, `Show Welcome Tour`, links) -> status label -> announcement title (if active) -> `Start Anti-AFK` / `Stop Anti-AFK` -> `Open AntiAFK-RBX`.
- **In Simple Mode (default):** shows a compact `Settings` submenu (`Multi-Instance Bypass`, `Auto-Reconnect`, `FPS Capper`, `RAM Cleaner`, `Skip Active`, `Switch to Advanced Mode`), hiding `Instance Manager`, `Macros...`, `Windows`, `Utils`, and `Hotkeys`.
- **In Advanced Mode:** also exposes `Instance Manager`, `Macros...`, `Windows` submenu (`Show/Hide/Opacity/Set Opacity %/Grid` + Auto toggles), `Settings` submenu (`Auto-Start`, `Auto Reconnect`, `Auto Reset`, `Do Not Sleep`, `Simple Mode`), `Utils` submenu, and `Hotkeys` submenu.
- Bottom items: `Use Legacy UI (Tray)` -> `Update Available` (if found) -> `Exit`.

**Legacy mode (`UseLegacyUi = 1`).** With the Main UI disabled, the tray becomes the complete configuration surface:

- **In Simple Mode (default):** flat essential menu containing `Use Legacy UI (Tray)`, `Simple Mode`, `Start` / `Stop`, `Set Interval`, `Set Action` (without `Macros Only`), `Multi-Instance Bypass`, `Auto-Reconnect`, `FPS Capper`, `RAM Cleaner`, `Skip Active`, and `User-Safe Mode`.
- **In Advanced Mode:** `Use Legacy UI (Tray)` and `Simple Mode` toggles followed by 6 submenus:
    - **Anti-AFK**: `Start`/`Stop`, `Test Anti-AFK move`, `Set Interval`, `Set Action` (+ `Macros Only`), `Action Delays & Repeats`
    - **Windows**: `Show/Hide/Opacity/Grid`, `Auto Reset`, `Auto-Hide/Opacity/Grid`, `Grid Settings...`, `Instance Manager`, `Restore Window Method`, `Custom Process Search`
    - **Macros**: `Macros...`, `Interval Macros`, `Import Macro...`
    - **Automation**: `Auto-Start`, `Auto Reconnect` (+ interval presets/custom, macro delay, manual check), `I Can Forget`, `Skip Active`, `Auto-Mute`/`Unmute on Focus`, `Unlock FPS on Focus`, `Do Not Sleep`, `User-Safe Mode`, `FPS Capper`, `RAM Cleaner`, `Screen Saver` (`Always show Text` / `Always show Hint & Close`), `User Interface` (+ `Hide "Next action in"` / `Hide "Instances"` / `Hide Simple Mode Switch`)
    - **Integrations**: `Update/Announcement Checker`, `Status Bar` (+ monitor, position, content, events), `Hotkeys`, `Discord Webhook` (URL, event toggles, mention target, heartbeat, test, last error), `Multi-Instance Bypass` (+ delay, `Retry Multi-Instance`)
    - **Diagnostics**: `Import Settings...`, `Export Settings...`, `Reset Settings`, `Utils` (session-only overrides & bulk actions), `Statistics` (counters, `Current Timings...`, `Reset Statistics`)

Every command row carries a Segoe MDL2 glyph rendered as a menu bitmap, and the whole menu is dark-themed.

## Notifications

Balloon tips are used sparingly and can be silenced with `--no-notifications`: reminders ("18 minutes inactive"), auto-start/auto-stop events, errors, update availability, integration problems, multi-instance failures.

---

Related: [Main UI](Main-UI) • [Global Hotkeys](Global-Hotkeys) • [Screen Saver](Screen-Saver)
