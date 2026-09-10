<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Global Hotkeys</h1>
</div>

## Overview

Two system-wide hotkeys work from any app, any game, any fullscreen:

| Hotkey     | Default         | Action                                           |
| ---------- | --------------- | ------------------------------------------------ |
| Start/Stop | `Ctrl+Shift+F1` | toggles [Anti-AFK](AntiAFK-Core-Engine)          |
| Grid Snap  | `Ctrl+Shift+F2` | arranges Roblox windows into a [grid](Grid-Snap) |

## Changing a hotkey

Press the pencil icon (**Advanced** page / tray menu) → status bar shows _"Press new hotkey combination..."_ → press any combo.

```mermaid
flowchart LR
    A["Change Hotkey clicked"] --> B["unregister current combo + start capture mode"]
    B --> C["low-level keyboard hook: collect Ctrl/Shift/Alt/Win state"]
    C --> D{"non-modifier key pressed?"}
    D -- "no" --> C
    D -- "yes" --> E["save modifier mask + key swallow the event"]
    E --> F["re-register if enabled + save to Registry"]
    F --> G["status bar shows new combo"]
```

Supported keys: `A-Z`, `0-9`, `F1-F12`, Space, Enter, Tab, Esc, Backspace, Del, Ins, Home, End, PgUp/PgDn, arrows, Num0-9 and common OEM punctuation. Display order is always `Ctrl+Shift+Alt+Win+<key>`.

## Enable / disable

Each hotkey has its own on/off switch (inline toggle in the UI; tray `Settings → Hotkey`). Disabled hotkeys are unregistered so other apps can use the combo.

## Storage & CLI

- Registry: `HotkeyEnabled`, `HotkeyModifiers`, `HotkeyVk`, `GridHotkeyEnabled`, `GridHotkeyModifiers`, `GridHotkeyVk`.
- CLI: `--hotkey on|off`, `--hotkey-bind "Ctrl+Alt+F9"` (sets bind and enables it).
- Both hotkeys re-register automatically after settings [import](Settings-Import-Export).

> Tip: if a game grabs F-keys exclusively, pick a Win-modified combo - games rarely intercept those.

---

Related: [Anti-AFK Engine](AntiAFK-Core-Engine) • [Grid Snap](Grid-Snap)
