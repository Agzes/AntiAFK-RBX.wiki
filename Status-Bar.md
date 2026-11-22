<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Status Bar</h1>
</div>

## Overview

The Status Bar is a small unobtrusive overlay pill that briefly appears to tell you what the program is doing - without stealing focus, without taskbar noise. It is fully click-through.

## What it looks like

- Rounded dark acrylic pill (34 dp high), centered horizontally on the monitor work area, **14 dp from the bottom** edge by default (switchable to top).
- Content: optional app icon (mirrors running/multi state) + bold "AntiAFK-RBX" + event text.
- Smooth frame-rate-independent fade in/out; minimum display 700 ms; typical messages last ~1.8 s.
- Pinned to the **primary monitor** optionally; otherwise it follows the monitor of the anchor window / cursor.

```mermaid
flowchart LR
    A["Feature raises an event"] --> B{"Status Bar enabled? event type allowed?"}
    B -- "no" --> X["skip"]
    B -- "yes" --> C["Show pill: fade in, position on monitor"]
    C --> D{"Persistent message?"}
    D -- "yes (e.g. macro recording)" --> E["stays until replaced"]
    D -- "no" --> F["hide timer (1800 ms default)"]
    F --> G["fade out"]
    C --> H["in-place text update without re-animating"]
```

## Event categories & filters

Each message belongs to a category you can mute individually (**Advanced → Status Bar → gear icon**):

| Category             | Example messages                                                              |
| -------------------- | ----------------------------------------------------------------------------- |
| `Start && Stop`      | "Anti-AFK started", "Anti-AFK stopped", "Auto-stopped: Roblox not found"      |
| `Actions`            | "Performing anti-AFK action", "Waiting for inactivity…", countdown updates    |
| `Auto-Reconnect`     | "Auto-Reconnect triggered", "Manual reconnect check..."                       |
| `Macros`             | "Macro saved: …", "Recording stopped", "Test run complete"                    |
| `Interface feedback` | everything else: settings confirmations, import results, hotkey capture hints |

Session-type action messages are suppressed while Anti-AFK is not running.

## Where to configure

- Main UI: **Advanced → Status Bar** toggle + inline buttons: pin-to-primary-monitor, top/bottom position, gear for the content panel (`App icon`, `Program name`, five `Events:` toggles). In **Simple Mode**, Status Bar enforces basic defaults (Follow Cursor, Top placement, all elements and events enabled).
- Tray (legacy menu): `Settings → Status Bar` with the same sub-options.
- CLI: `--status-bar on|off`.
- Registry keys: `StatusBarEnabled`, `StatusBarPrimaryMonitor`, `StatusBarPositionBottom`, `StatusBarShowIcon`, `StatusBarShowBrand`, `StatusBarEventSession/Action/Reconnect/Macro/Ui`.

> The status bar never accepts mouse input and never appears in Alt+Tab or screen captures of windows below it.

---

Related: [Main UI](Main-UI) • [Discord Webhooks](Discord-Webhooks)
