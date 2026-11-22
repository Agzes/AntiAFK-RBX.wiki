<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Actions & Delays</h1>
</div>

## Overview

Every cycle the engine "touches" each Roblox window with a harmless in-game action. You choose **which** action, **how many times** it repeats, and **how fast** it plays.

## Available actions

| Action              | What is sent                                        | Notes                                                                         |
| ------------------- | --------------------------------------------------- | ----------------------------------------------------------------------------- |
| `<- / ->` (default) | `VK_LEFT` press, then `VK_RIGHT` press              | taps Left then Right arrows; minimal in-game impact                           |
| `Space (Jump)`      | `VK_SPACE` press                                    | classic jump                                                                  |
| `W/S`               | `W` press, then `S` press                           | walks forward/back - character stays in place                                 |
| `Zoom (I/O)`        | `I` then `O` presses                                | camera zoom-in + zoom-out                                                     |
| `Random`            | one of Space / W/S / Zoom / Arrows, chosen randomly | a new pick per window per cycle; avoids repeating the same pick consecutively |
| `Macros Only`       | runs your cooldown [macros](Macros) instead of keys | Advanced Mode only; see guard note below                                      |

- UI: **Simple Mode / General -> Action** dropdown, tray `Set Action`, or CLI `--set-action space|ws|zoom|arrows|random|macros`.
- Keys are sent with `keybd_event` including the scancode, to the **focused** window only - the engine focuses each window right before acting, and always sends `KEYEVENTF_KEYUP` for a pressed key even if focus changes mid-press.

```mermaid
flowchart TD
    A["AntiAFK_Action called for window W"] --> B{"Action setting"}
    B -- "Arrows (<- / ->)" --> AR["LEFT down/up > delay > RIGHT down/up"]
    B -- "Space" --> C["SPACE down > wait key delay > SPACE up"]
    B -- "W/S" --> D["W down/up > W-S gap > S down/up"]
    B -- "Zoom" --> E["I down/up > O down/up"]
    B -- "Random" --> F["Pick Space / W/S / Zoom / Arrows once per window"]
    B -- "Macros Only" --> G["Execute cooldown macros (no key presses)"]
```

> **Macros Only** does nothing by itself: it replays macros whose trigger is _Run on AFK cooldown_. Starting with no such macros raises a confirmation dialog.

## Action Delays & Repeats

Open via **General → Action → gear icon**, or **Advanced → Action Delays & Repeats**.

| Setting                                   | Default | Allowed range | Meaning                                 |
| ----------------------------------------- | ------- | ------------- | --------------------------------------- |
| Delay Before Action (`PreActionDelay`)    | 55 ms   | 0 - 10000 ms  | settle time after the window gets focus |
| Key Press Delay (`KeyPressDelay`)         | 25 ms   | 1 - 5000 ms   | how long each key stays held            |
| Delay After Action (`PostActionDelay`)    | 55 ms   | 0 - 10000 ms  | pause before minimizing the window      |
| Action Repeat Count (`ActionRepeatCount`) | 3       | 1 - 100       | repeats per window per cycle            |

### Presets

| Preset                           | Pre         | Key         | Post        | Repeats    |
| -------------------------------- | ----------- | ----------- | ----------- | ---------- |
| `Default`                        | 55 ms       | 25 ms       | 55 ms       | 3          |
| `Safe` (slower, less noticeable) | 100 ms      | 50 ms       | 100 ms      | 5          |
| `Custom`                         | your values | your values | your values | your value |

Editing any value manually switches the preset to **Custom** automatically. CLI: `--action-preset default|safe|custom`, or set delays directly with `--action-delay-pre/key/post` and `--action-repeat`.

## Auto Reset ("Reset in all", Esc+R+Enter)

Optionally the engine also sends Roblox's reset sequence **Esc → R → Enter** after the action, which respawns your character.

```mermaid
sequenceDiagram
    participant E as Engine
    participant W as Roblox window
    E->>W: focus + pre-delay
    E->>W: ESC down/up
    Note over E,W: 100 ms
    E->>W: R down/up
    Note over E,W: 100 ms
    E->>W: ENTER down/up
    E->>W: post-delay, re-minimize
```

- Toggle: **Auto+Utils → Reset in all**; run-once button sends it immediately to every window.
- Per-instance override available in the [Instance Manager](Multi-Instance).
- The reset is aborted if the window cannot be focused (keys are never sprayed into another app).
- Manual utility: tray `Utils → Reset All Roblox`; CLI `--utils-reset-all`.
- Registry: `AutoReset`. CLI toggle: `--auto-reset on|off`.

## Test action

The play button next to the Interval dropdown (and tray `Utils → Test Anti-AFK Action`) performs one full test pass:

1. Requires Anti-AFK to be **running**.
2. For every visible Roblox window: restore, focus (up to 3 attempts, skip if focus fails), pre-delay, action × 3, post-delay, restore original state.
3. The FPS capper is paused during the test so suspended threads receive input.
4. CLI equivalent: `--utils-test-action` (runs and exits).

## Tips

- If your game ignores inputs, check that no fullscreen-exclusive mode blocks focus stealing; borderless/windowed works best.

---

Related: [Anti-AFK Engine](AntiAFK-Core-Engine) • [Macros](Macro-Triggers) • [User-Safe Mode](User-Safe-Mode)
