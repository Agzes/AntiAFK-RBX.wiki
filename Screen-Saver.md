<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Screen Saver</h1>
</div>

## Overview

A fun DVD-logo-style screen saver built into the app: a bouncing, rainbow-cycling "AntiAFK-RBX • Screen Saver" label on every monitor. Handy while farming - your screens look alive without showing anything sensitive.

## Behavior

```mermaid
stateDiagram-v2
    [*] --> Active : Start (tray / Misc row / --screen-saver on)
    Active --> Active : bounce + hue shift every 16 ms
    Active --> HintShown : mouse moved / key pressed
    HintShown --> Active : 240 frames (~4 s) no activity
    Active --> [*] : X button / Esc / Win key
```

Details:

- One topmost overlay per connected monitor; the cursor is hidden.
- Movement: classic diagonal bounce off edges; color cycles through the full hue wheel.
- A hint panel (_"press X / Esc / Win to close"_) appears at start and after any input, then auto-hides.
- `Always show Text` keeps the bouncing label visible permanently without fading (`SsAlwaysShowText`).
- `Always show Hint & Close` keeps the center hint and top-right **X** close button visible permanently (`SsAlwaysShowHintUI`).
- Any real input just reveals the hint - only **Esc**, **Win** or clicking **X** stops it (low-level keyboard hook swallows those keys so they don't leak into apps).

## Where to find

- Main UI: **Misc → Screen Saver** row with `start`/`stop` button and settings sub-window.
- Tray: `Settings → Screen Saver` (`Always show Text`, `Always show Hint & Close`).
- CLI: `--screen-saver on|off`, `--screen-saver-always-show-exit`.

## Notes

- The saver is purely cosmetic - Anti-AFK keeps running underneath.
- It does not replace Windows' power plan: combine with [Do Not Sleep](Window-Management) if you also want to block system sleep.

---

Related: [Window Management](Window-Management) • [System Tray](System-Tray)
