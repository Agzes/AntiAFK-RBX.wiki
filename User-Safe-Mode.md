<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • User-Safe Mode</h1>
</div>

## Overview

**User-Safe** is the signature feature of AntiAFK-RBX: it makes sure the program never sends its simulated actions while _you_ are actively using the computer, so the anti-AFK input never interrupts real gameplay.

## Modes

| Mode                             | Registry value | Detects                                               | Behavior                              |
| -------------------------------- | -------------- | ----------------------------------------------------- | ------------------------------------- |
| `Off`                            | 0              | nothing                                               | actions always run on schedule        |
| `Legacy` (Keys/Clicks)           | 1              | held keys and mouse buttons (`GetAsyncKeyState` scan) | pauses while any key/button is held   |
| `Beta` (All Input) - **default** | 2              | any input incl. mouse movement (`GetLastInputInfo`)   | pauses while the PC sees any activity |

- UI: **Simple Mode** tile (`User-Safe` dropdown), **Advanced -> User-Safe Mode** dropdown, tray `Settings -> User-Safe Mode`, CLI `--user-safe off|legacy|beta`.

## How the gate works

A background monitor polls at 100 ms. Before each cycle the engine waits until the user is idle:

```mermaid
flowchart TD
    A["Cycle ready to act"] --> B{"User-Safe mode?"}
    B -- "Off" --> F["Act immediately"]
    B -- "Legacy / Beta" --> C["Status bar: 'Waiting 3s inactivity - force in Xs'"]
    C --> D{"User idle for 3 s? (USER_INACTIVITY_WAIT)"}
    D -- "No" --> E{"60 s elapsed? (MAX_WAIT_TIME force limit)"}
    E -- "No" --> D
    E -- "Yes" --> F
    D -- "Yes" --> F
```

The **60-second force limit** guarantees the anti-AFK promise: even if you never stop moving the mouse, the action still fires eventually instead of being skipped forever (additionally bounded by `GetMaxSafeWaitMs` so it never pushes past the 19:50 AFK deadline).

## Activity detection internals

```mermaid
flowchart LR
    subgraph Monitor["Activity monitor thread (100 ms)"]
    A["GetLastInputInfo tick"] --> B{"last-input changed?"}
    B -- "yes" --> ACTIVE["userActive = true"]
    B -- "no" --> C{"idle >= 3 s?"}
    C -- "yes" --> IDLE["userActive = false"]
    C -- "no" --> KEEP["keep previous state"]
    end
    subgraph LegacyExtra["Legacy mode extra"]
        K["Scan VK 1..255 GetAsyncKeyState held?"] --> ACTIVE2["userActive = true"]
    end
```

The same monitor also powers [I can forget](Auto-Start-Features) (18-min reminder / 19-min auto-start) and [Skip Active](Auto-Start-Features); it starts only when at least one of these three features needs it.

## Notes & troubleshooting

- In **Beta**, simply moving your mouse delays the action up to the 60 s force cap - that is by design.
- Very brief key taps (< ~250 ms) can slip past detection; this is a polling limitation, not a bug.
- If actions seem to never fire, check that another app is not generating constant synthetic input (some macro keyboards do).

---

Related: [Anti-AFK Engine](AntiAFK-Core-Engine) • [Auto-Start Features](Auto-Start-Features)
