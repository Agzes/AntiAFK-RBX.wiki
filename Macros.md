<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Macros</h1>
</div>

## Overview

Macros let you replace the simple built-in actions with your own recorded input sequences: re-join a private server, collect rewards, reset a quest - anything you can do with mouse and keyboard. Recorded playback is **humanized**: clicks land with jitter, eased cursor travel and randomized press timing.

> Macros are a **preview** feature (marked `PREVIEW` in the UI).

## Creating a macro (wizard)

The wizard lives in the main window: **General → Macros → open → + Create New Macro**.

```mermaid
stateDiagram-v2
    [*] --> Name : "+ Create New Macro"
    Name --> Record : enter name + pick target window
    Record --> Recording : press Record
    Recording --> Review : stop (button or Ctrl+Shift+R)
    Review --> Triggers : Next
    Review --> Record : "Re-record Macro"
    Triggers --> [*] : Save
```

| Step        | What you do                                                                                        |
| ----------- | -------------------------------------------------------------------------------------------------- |
| 1. Name     | macro name (up to 63 chars) + target window (cycle through Roblox windows or pick the focused one) |
| 2. Record   | optional toggle _Record mouse movements_; recording auto-prepares the window                       |
| 3. Review   | step list preview (`Move`, `Click`, `Key`, `Wheel` + delay before each step)                       |
| 4. Triggers | choose when it runs: **Run on AFK cooldown**, **Run on reconnect**, and interval settings          |

## Recording

```mermaid
flowchart TD
    A["Start recording"] --> B["Restore + ensure window inside monitor work area (away from taskbar) + resize to 800 x 600, focus it, center cursor"]
    B --> C["Install low-level mouse + keyboard hooks + raw input movement sampler"]
    C --> D["Capture relative to Roblox client area: clicks, wheel, X-buttons, key down/up, drag movement paths (flushed every 8 ms)"]
    E{"Stop condition"}
    D --> E
    E -- "Ctrl+Shift+R" --> F
    E -- "floating STOP button" --> F
    E -- "Stop in UI" --> F["Unhook, flush final moves, restore original window position"]
    F --> G["Build step timeline with inter-event delays"]
    G --> H["Save to macros.json"]
```

Notes:

- All cursor coordinates, clicks and movement trajectories are recorded strictly relative to the **Roblox client area** (`(0, 0)` at the window's inner edge), guaranteeing accurate playback even if the window is moved to another position or monitor later.
- If the Roblox window is positioned near the edge of the screen or partially underneath the Windows taskbar, AntiAFK-RBX automatically shifts it safely inside the monitor's work area before recording or playback, and restores its exact original coordinates upon finish.
- Keyboard capture only records keys typed while the target window is focused.
- Auto-repeat of held keys is de-duplicated into one key-down / key-up pair.
- While a button is held, the full cursor path is recorded for realistic drag replay; disable _Record mouse movements_ to store clicks/keys only.

## Playback

```mermaid
sequenceDiagram
    participant E as Engine / Trigger
    participant M as Macro player
    participant W as Target window
    E->>M: ExecuteMacro(window)
    M->>W: restore if hidden, resize to 800x600, focus
    loop each step
        M->>M: wait scheduled delay (precise sleep)
        M->>W: humanized click / key / wheel / move path
    end
    M->>W: release all buttons + modifiers
    M->>W: restore original size + position, restore cursor
    opt real run (not test)
        M->>E: status bar + Discord webhook event
    end
```

Humanization details: click point jitter up to ±2 px, cosine-eased absolute mouse travel, randomized pre-click and hold durations. Playback aborts cleanly on app shutdown or when Anti-AFK is stopped mid-run.

## Managing macros

From the macro list (**General → Macros → open**):

| Action          | How                                                                               |
| --------------- | --------------------------------------------------------------------------------- |
| Rename          | pencil button                                                                     |
| Re-record       | wizard review step                                                                |
| Test run        | play button - executes once without trigger requirements, no webhook spam         |
| Export / Import | share macros as JSON files between machines                                       |
| Delete          | trash button (asks confirmation)                                                  |
| Step order      | `ShowMacroOrderDialog` per trigger type (AFK Action / Reconnect / Interval order) |

Editing is metadata-level (name, triggers, delays, order); to change steps, re-record.

## Storage

- File: `%APPDATA%\AntiAFK-RBX\macros.json`
- Human-readable JSON (with a `version` field for future schema evolution), one object per macro with its action list and trigger flags. Export/import uses the same format.
- Writes are atomic (temp file + replace) and a corrupt file is never overwritten - a `.bad` backup is kept instead and saving is refused until you fix or remove it.

---

Related: [Macro Triggers](Macro-Triggers) • [Actions & Delays](AntiAFK-Actions)
