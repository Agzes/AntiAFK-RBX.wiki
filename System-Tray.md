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

**Modern mode - compact menu:** About/links submenu → status label (`Running (Multi) • v4…`) → announcement title (if any) → `Start` / `Stop` → window utilities (Show/Hide/Opacity/Grid Snap; hidden in Simple Mode) → `Open AntiAFK-RBX` → hotkey rows → `Use Legacy UI (Tray)` → update item → `Exit`.

**Legacy mode - full menu.** With the Main UI disabled, the tray becomes the complete configuration surface:

- **Status & test**: status label, mutex banner, `Test Anti-AFK move`, Start/Stop
- **Task**: `Set Interval • N min` (presets + custom), `Set Action • <name>` (+ Macros Only), `Macros...`, `Interval Macros`, `Import Macro...`
- **Windows**: Show / Hide / Opacity 70% / Grid Snap (unless Simple Mode)
- **Settings** submenu: update checker, Status Bar (+monitor, position, content, events), Auto-Start, Auto Reconnect (+ interval presets/custom, macro delay, manual check), Auto Reset, Auto-Hide/Opacity/Grid (+ grid settings), Instance manager, Bloxstrap integration, I can forget, Skip active, AutoMute + Unmute on focus, Unlock FPS on focus, Do not sleep, User-Safe Mode (Off/Legacy/Beta), Restore Window Method, FPS Capper submenu (mode, CPU %, period, FPS presets), RAM Cleaner submenu (enable, auto-start, modes, interval, limit), Action Delays & Repeats, Custom Process Search, Screen Saver, Import/Export/Reset settings, Retry Multi-Instance, Hotkeys (enable/change for both hotkeys)
- **Utils** submenu (session-only overrides): Show/Hide All, Grid Snap, Session Opacity, Session Mute, Session FPS Capper, Clean Roblox RAM Now, Test Action, Reset All, Close All
- **Statistics** submenu: all counters + Current Timings + Reset Statistics
- **Discord Webhook** submenu: URL management, enable, every event toggle, mention target, name/avatar/timestamp, heartbeat, test
- Multi-instance bypass + delay, Simple Mode note, Legacy UI switch

Every command row carries a Segoe MDL2 glyph rendered as a menu bitmap, and the whole menu is dark-themed.

## Notifications

Balloon tips are used sparingly and can be silenced with `--no-notifications`: reminders ("18 minutes inactive"), auto-start/auto-stop events, errors, update availability, integration problems, multi-instance failures.

---

Related: [Main UI](Main-UI) • [Global Hotkeys](Global-Hotkeys) • [Screen Saver](Screen-Saver)
