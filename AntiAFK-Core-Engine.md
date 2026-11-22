<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Anti-AFK Engine</h1>
</div>

## Overview

The engine is the heart of the program: a dedicated thread (`main_thread`) that loops forever and, while **Anti-AFK is running**, performs a protection _cycle_ on every detected Roblox window, then waits for the configured **interval** before repeating. Nothing is injected into Roblox - only public WinAPI input simulation is used.

**States:**

```mermaid
stateDiagram-v2
    [*] --> Stopped
    Stopped --> Running : Start (button / hotkey / auto-start)
    Running --> Running : cycle -> wait interval -> cycle ...
    Running --> Stopped : Stop (manual / auto-stop when Roblox closes)
    note right of Running
        Tray icon = ON (or MULTI with 2+ clients)
    end note
```

## Starting and stopping

| Method        | Path                                                           |
| ------------- | -------------------------------------------------------------- |
| Main window   | big **Start / Stop** button (blue = start, red = stop)         |
| Tray menu     | `Start Anti-AFK` / `Stop Anti-AFK`                             |
| Global hotkey | default `Ctrl+Shift+F1` - see [Global Hotkeys](Global-Hotkeys) |
| CLI           | `--start-afk`                                                  |
| Automatically | [Auto-Start Features](Auto-Start-Features)                     |

On **start**: checks if any Roblox window is running elevated while AntiAFK-RBX is not (showing an Elevated Roblox UIPI warning prompt), starts the session timer, switches the tray icon to "running", engages auto-enabled utils (when in Advanced Mode), starts interval macros (in Advanced Mode), and queues a `Started` webhook event (when enabled and not in Simple Mode).

On **stop**: the session is finalized into [Statistics](Statistics) (`Total AFK Time`, longest/last session), utils revert, and a webhook `Stopped` event is queued.

> **"Macros Only" guard:** starting with action _Macros Only_ and zero enabled cooldown macros shows a confirmation dialog, because nothing else would be sent to the game.
>
> **Focus & input safety:** `TryActivateRobloxWindow` waits `50 ms` after `SW_RESTORE` for minimized windows and falls back to `SwitchToThisWindow` if `SetForegroundWindow` fails; failed windows enter a `pendingFocusRetries` retry queue (with higher pre-action delay on retries). Once a key-down is sent in `AntiAFK_Action`, `KEYEVENTF_KEYUP` is always sent even if focus is lost mid-press. In **Simple Mode**, repeats are forced to `1`, and cooldown/per-instance macros and `AutoReset` are skipped.

## The main cycle

```mermaid
flowchart TD
    A["Cycle begins"] --> B["Collect Roblox windows (minus minimized-to-tray)"]
    B --> C{"Any windows?"}
    C -- "No" --> D["Finalize session + auto-stop + webhook: 'Stopped: Roblox not found.'"]
    C -- "Yes" --> E["Refresh opacity / re-apply grid"]
    E --> F{"User-Safe mode > Off?"}
    F -- "Yes" --> G["Hold until user is idle 3 s + force after 60 s max"]
    G --> H
    F -- "No" --> H["Pause FPS capper (up to 1.5 s) + status: 'Performing anti-AFK action' 2 s lead-in"]
    H --> I["Self-heal Multi-Instance mutex"]
    I --> J["For each window: focus it"]
    J --> K["Pre-action delay"]
    K --> L{"Auto-Reconnect on? + kick dialog visible?"}
    L -- "yes" --> M["Click Reconnect button"]
    L -- "no" --> N
    M --> N["Run action x repeat count + cooldown macros"]
    N --> O{"Auto Reset enabled?"}
    O -- "yes" --> P["Send Esc > R > Enter"]
    O -- "no" --> Q
    P --> Q["Post-action delay"]
    Q --> R{"Was minimized?"}
    R -- "yes" --> S["Minimize again"]
    S --> T{"More windows?"}
    T -- "yes" --> U["Multi-instance delay gap"] --> J
    T -- "no" --> V["Restore your foreground app (method from settings)"]
    V --> W["Stats++ , webhook Action"]
    W --> X["Wait interval (500 ms slices)"]
    X --> A
```

During the wait phase the loop keeps servicing light tasks every ~500 ms: **interval macros**, opacity/grid refresh, **unmute-on-focus** rotation, and the Discord **heartbeat** timer.

## Interval

The interval is how often each window receives its action.

| Preset                  | Value | Preset     | Value                 |
| ----------------------- | ----- | ---------- | --------------------- |
| 3 minutes               | 180 s | 13 minutes | 780 s                 |
| 6 minutes               | 360 s | 15 minutes | 900 s                 |
| **9 minutes** (default) | 540 s | 18 minutes | 1080 s                |
| 11 minutes              | 660 s | Custom     | 1 - 1200 s via dialog |

- UI: **General → Interval** dropdown, or tray `Set Interval`.
- Changing the interval mid-wait breaks the sleep immediately and applies at once.
- Stored in Registry as `SelectedTime` (`HKCU\Software\Agzes\AntiAFK-RBX`).

> Roblox kicks after ~20 minutes of true idle; 9 minutes leaves a safe margin even if one cycle fails.

## Auto-stop when Roblox closes

If the window list becomes empty while running, the session always stops itself:

| Condition           | Webhook                                  | Tray notification            |
| ------------------- | ---------------------------------------- | ---------------------------- |
| Auto-start enabled  | `Stopped` - "Stopped: Roblox not found." | "AntiAFK-RBX • Auto-Stopped" |
| Auto-start disabled | `Error` - "Roblox not found."            | "AntiAFK-RBX • Error"        |

See [Auto-Reconnect](Auto-Reconnect) if you want disconnections to be survived instead of stopped.

## Technical details (for contributors)

- Entry point: `main_thread()`; per-window input injection lives in `AntiAFK_Action()`.
- Sleeps are interruptible (`InterruptibleSleepMs`) so Stop reacts instantly.
- The FPS capper is paused around every action batch by an RAII guard (`FpsCapperPauseGuard`, 1500 ms lead) so suspended game threads can receive input.
- Session counters are finalized in `FinalizeAfkSession()`.
- Related registry values: `SelectedTime`, `SelectedAction`, `ActionPreset`, `PreActionDelay`, `KeyPressDelay`, `PostActionDelay`, `ActionRepeatCount`.

---

Related: [Actions & Delays](AntiAFK-Actions) • [User-Safe Mode](User-Safe-Mode) • [Statistics](Statistics)
