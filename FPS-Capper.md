<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • FPS Capper (CPU Limiter)</h1>
</div>

## Overview

Background Roblox clients burn CPU rendering frames nobody sees. The FPS Capper cuts that cost by periodically **suspending all threads of the Roblox process** and releasing them in a precise duty cycle - the same approach as the classic BES tool. It works on any client, no injector needed.

> The capper can run together with **[Anti-AFK](AntiAFK-Core-Engine)** or standalone:
>
> - **Auto FPS Capper**: The main toggle on Page 1 (`Auto+Utils`) saves your setting in registry. When enabled, it automatically engages the capper whenever Anti-AFK starts, and disengages it when Anti-AFK stops.
> - **Toggle FPS Capper (Session / Compact)**: The compact icon button next to the settings gear (and the tray item `Utils → Session FPS Capper`) is an independent runtime toggle. Clicking it immediately starts or stops capping Roblox without touching your saved Auto settings and without needing Anti-AFK to be active.

## Two capping modes

| Mode                      | How it limits                                               | Settings                                                                  |
| ------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------- |
| `FPS Target` - default    | freezes threads so the game renders ~N FPS                  | target 0-60 FPS; presets **3 / 5 / 7 / 10 / 15** or custom                |
| `CPU Limit % (BES-style)` | BES-style: active for `period * pct / 100`, freeze the rest | CPU % 1-99 (default **90%**), cycle period 10-200 ms (default **100 ms**) |

```mermaid
flowchart TD
    A["FpsCapperThread loop"] --> B{"Should run? (session override ON, or Auto enabled + AFK active)"}
    B -- "no" --> A
    B -- "yes" --> C["Compute duty cycle"]
    C --> D{"Mode?"}
    D -- "FPS" --> E["frame = 1000 / fps work = clamp(0.1*frame, 4..15 ms) freeze = frame - work"]
    D -- "CPU %" --> F["freeze = period * (1 - pct / 100) work = period - freeze"]
    E --> G["Refresh target list every >= 300 ms: all RobloxPlayerBeta.exe processes (respect per-instance overrides, skip focused window if Unlock-on-Focus)"]
    F --> G
    G --> H["timeBeginPeriod(1)"]
    H --> I["SuspendThread ALL game threads -> PreciseSleep(freeze) -> ResumeThread ALL -> PreciseSleep(work)"]
    I --> A
```

Timing precision uses a hybrid sleep (`PreciseSleepMs`): coarse `Sleep()` plus a query-performance-counter spin for the last ~1.5 ms, so a "5 FPS" cap is actually near 5 FPS.

## Where to configure

- Main UI: in **Simple Mode**, the **FPS Capper** tile toggles auto-start on Anti-AFK sessions and its gear button opens a quick settings popup (mode switch, CPU % presets `5%-50%` or FPS presets, `Unlock FPS on focus`, `More settings...`). In **Advanced Mode**, **Auto+Utils -> FPS Capper (CPU Limiter)** configures automatic activation, the compact button toggles capping immediately for the current session, and the gear icon opens the full settings panel.
- Tray: `Settings -> FPS Capper (CPU Limiter)` for the saved configuration (enable, mode, presets, CPU values); the separate session-only toggle in `Utils -> Session FPS Capper` toggles it standalone.
- CLI: `--set-fps-limit <0-60>`, `--fps-cap-mode fps|cpu`, `--fps-cap-cpu-percent <1-99>`, `--fps-cap-cpu-period <10-200>`, `--unlock-fps-on-focus [on|off]`.

Registry keys: `FpsLimit`, `CpuLimitMode`, `CpuLimitPercent`, `CpuLimitPeriod`, `UnlockFpsOnFocus`.

## Options explained

| Option                    | Meaning                                                                                                                                 |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `Unlock FPS when focus`   | disables the cap automatically while you actually play a Roblox window in foreground                                                    |
| Per-instance FPS override | [Instance Manager](Multi-Instance) can enable/disable capping per window                                                                |
| Session toggle (Utils)    | separate session-only switch: launches the capper on its own for this app session, without touching saved settings (no Anti-AFK needed) |

## Coordination with Anti-AFK

Suspended game threads cannot receive simulated input. Before every action batch the engine therefore **pauses the capper up to 1.5 s in advance** and resumes it afterwards:

```mermaid
sequenceDiagram
    participant E as Engine
    participant C as FPS Capper
    E->>C: PauseFpsCapperBeforeAction(1500 ms)
    Note over C: paused - threads run free
    E->>E: focus windows + send actions + resets
    E->>C: ResumeFpsCapperAfterAction()
```

The same pause wraps the manual _Test action_ and _Reset All_ utilities.

## Tips & troubleshooting

- Start with **3-5 FPS** per background client; visually nothing changes but CPU/GPU load drops dramatically.
- If input actions start failing, do not lower `Cycle Period` below ~50 ms.
- The hard clamp of 60 FPS exists because suspending threads at high rates can stutter the whole system.

---

Related: [RAM Cleaner](RAM-Cleaner) • [Multi-Instance](Multi-Instance)
