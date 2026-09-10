<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Macro Triggers</h1>
</div>

## Overview

A macro is only useful when something runs it. Every macro can carry up to three independent triggers, configured in the wizard's **Triggers** step or the macro list:

| Trigger             | Flag                 | Fires when                                                          |
| ------------------- | -------------------- | ------------------------------------------------------------------- |
| Run on AFK cooldown | `triggerOnCooldown`  | during each [Anti-AFK action cycle](AntiAFK-Core-Engine)            |
| Run on reconnect    | `triggerOnReconnect` | after [Auto-Reconnect](Auto-Reconnect) clicked the dialog (+ delay) |
| Run on interval     | `triggerOnInterval`  | every N seconds, even without Anti-AFK running                      |

## 1. AFK cooldown trigger

Two ways macros take over the cycle:

```mermaid
flowchart TD
    A["Action cycle reaches window"] --> B{"Per-instance macros assigned in Instance Manager?"}
    B -- "yes" --> C["Run ONLY those macros (built-in keys skipped)"]
    B -- "no" --> D{"Global action = Macros Only?"}
    D -- "yes" --> E["Run all global cooldown macros"]
    D -- "no" --> F["Built-in action plays, THEN global cooldown macros run too"]
```

- The **Macros Only** action (General → Action dropdown / tray `Set Action`) turns the whole program into a pure macro player.
- Interval-triggered macros are excluded here (they have their own clock).

## 2. Interval trigger

Runs a macro every _N_ seconds per window - e.g. collect an NPC reward every 5 minutes.

```mermaid
flowchart LR
    subgraph T1["IntervalMacroThread (works WITHOUT Anti-AFK)"]
    A1["tick every 250 ms"] --> A2["for each Roblox window: elapsed >= interval?"]
    A2 -- "yes" --> A3["restore > focus > pre-delay > play macro > re-minimize"]
    end
    subgraph T2["Inside AFK wait loop"]
        B1["same per-window check between action cycles"]
    end
```

- Set the interval in the Triggers step (_Set Macro Interval_, seconds).
- Toggle: clock icon next to the Macros row (**General** page), tray `Interval Macros`, webhook events `Interval Macros Started/Stopped`.
- The toggle is locked while Anti-AFK is running (the engine already drives interval macros then); enabling Anti-AFK with the toggle on starts them together.
- Each fired interval macro counts as an AFK action in [Statistics](Statistics).

## 3. Reconnect trigger

Fires after Auto-Reconnect successfully clicked the Reconnect button:

```mermaid
sequenceDiagram
    participant R as Auto-Reconnect
    participant P as Pending map
    participant M as Monitor pump (500 ms)
    R->>P: stamp window = now
    loop every 500 ms
        M->>P: age >= reconnect delay?
        P-->>M: due windows
    end
    M->>M: play "Run on reconnect" macros for window (resize 800x600, focus, replay)
```

- Delay before macros run: tray `Settings → Reconnect Macro Delay` (0 - 3600 s, default 60 s) - gives the client time to reload.
- Order of multiple reconnect macros is configurable (`ShowMacroOrderDialog → Reconnect`).

## Per-instance assignment

The [Instance Manager](Multi-Instance) can assign different macro sets per window (AFK-action set, reconnect set, interval set), overriding globals. Presets can store these assignments.

---

Related: [Macros](Macros) • [Auto-Reconnect](Auto-Reconnect) • [Multi-Instance](Multi-Instance)
