<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Grid Snap</h1>
</div>

## Overview

Grid Snap arranges all Roblox client windows into a tidy grid - essential for multi-client farms. Trigger it manually (button / [hotkey](Global-Hotkeys) / tray) or let **Auto Grid** re-arrange automatically whenever the set of windows changes.

## Layout modes

| Mode                                         | Behavior                                                      |
| -------------------------------------------- | ------------------------------------------------------------- |
| `Auto (fit to screen)` (default)             | brute-force search of columns x rows that maximizes cell area |
| `Fixed window size`                          | cells exactly W x H, grid fills as many as fit                |
| `Fixed columns` / `Fixed rows`               | you pin one dimension, the other is computed                  |
| `Fixed window width` / `Fixed window height` | pin width or height only                                      |

## Placement pipeline

```mermaid
flowchart TD
    A["Collect candidate windows"] --> B["filter: no owner, not toolwindow, title not IME, min size ok, not hung, not closed-to-tray"]
    B --> C["restore minimized / maximized / unhide (temporarily, no focus steal)"]
    C --> D["sort top-to-bottom, left-to-right"]
    D --> E{"Use all monitors?"}
    E -- "yes" --> F["distribute windows across monitors (even split + capacity cap)"]
    E -- "no" --> G["use monitor of Main UI / cursor"]
    F --> H["compute cell rects per mode 4:3 clamp if 'Keep aspect ratio' preferred size 800x600"]
    G --> H
    H --> I["SetWindowPos with DWM border compensation (extended frame bounds vs rect insets), clamped to work area"]
    I --> J{"Force small window?"}
    J -- "yes" --> K["temporarily add WS_THICKFRAME to bypass Windows min-size clamp (down to 220x165)"]
    K --> L
    J -- "no" --> L["focus cascade: bring each window to front in order"]
```

Details worth knowing:

- **DWM compensation** means windows visually touch edge-to-edge even though Win32 rect math includes invisible borders.
- **Force small window** defeats the system-wide 800x600 minimum for `WS_OVERLAPPED`-style windows - tiny grids are possible.
- Spacing between windows and from screen borders is configurable in pixels.
- Auto Grid re-snaps only when the _set_ of windows changes (signature = HWND + process id), so it never fights you moving windows by hand - and reused window handles are not confused with old clients.
- Windows that are **not responding** are skipped entirely (a frozen game cannot be moved safely), and maximized/fullscreen windows are restored first so their placement does not corrupt.

## Where to configure

- Main UI: **Auto+Utils → Grid Roblox*** toggle + gear opens the Grid Settings panel.
- Tray: `Settings → Auto Grid Roblox*` + `Grid settings...`; manual snap in `Utils`.
- CLI: `--auto-grid on|off`, one-shot `--utils-grid-snap`.
- Registry keys: `AutoGrid`, `GridMode`, `GridForceSmall`, `GridAllMonitors`, `GridKeepAspectRatio`, `GridFixedWinW/H`, `GridFixedCols/Rows`, `GridSpacingBetween`, `GridSpacingBorders`.

Ranges: fixed W/H 100 - 4000 px, cols/rows 1 - 20, spacing 0 - 200 px.

---

Related: [Window Management](Window-Management) • [Multi-Instance](Multi-Instance)
