<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Auto-Reconnect</h1>
</div>

## Overview

Roblox shows a dark "Disconnected" dialog with a **Reconnect** button when the connection drops. Auto-Reconnect detects that dialog and clicks the button for you - so long farming sessions survive network hiccups and server kicks.

## Detection principle

The dialog is found by **pixel sampling**, no OCR involved: the centered 400x250 kick panel has a known background color `RGB(57,59,61)`.

```mermaid
flowchart TD
    A["Check window"] --> B["Compute panel origin: x = (width-400)/2 , y = (height-250)/2"]
    B --> C["Sample pixel at +10,+10"]
    C --> D{"Color == RGB(57,59,61)?"}
    D -- "no" --> E["No disconnect - nothing to do"]
    D -- "yes" --> F["Aim at Reconnect button 161 x 34 px, bottom-right of panel"]
    F --> G["Move cursor with eased path (20 steps / 80 ms)"]
    G --> H["Click with randomized timing (30-50 ms pre, 40-70 ms hold)"]
    H --> I["Restore original cursor position"]
    I --> J["reconnects++ , schedule reconnect macros"]
```

The click point is randomized inside the button and mouse travel is eased - the input looks human.

## When checks run

| Mode                              | Behavior                                                                          |
| --------------------------------- | --------------------------------------------------------------------------------- |
| `Off (main cycle)` (default)      | checked once per window during every [Anti-AFK action cycle](AntiAFK-Core-Engine) |
| `Every 30 sec` ... `Every 10 min` | a dedicated monitor thread sweeps all windows in addition                         |
| `Custom`                          | any value up to 86400 s (24 h)                                                    |

```mermaid
flowchart LR
    subgraph MonitorThread["Reconnect monitor thread (when interval > 0)"]
        M1["every N seconds: sweep all windows without stealing focus"] --> M2{"kick dialog found?"}
        M2 -- "yes" --> M3["restore if hidden > probe pixel > click > re-hide"]
        M3 --> M4["cooldown 30 s for this window"]
    end
    MonitorThread -.->|"pump every 500 ms"| P["Run due reconnect macros after configured delay"]
```

Additional safety:

- Per-window **30-second cooldown** prevents click spamming.
- Hidden/minimized windows are temporarily restored for the check and re-hidden afterwards.
- Windows that Roblox itself closed to its tray are skipped.

## Reconnect macros

After a successful reconnect click, macros flagged **Run on reconnect** are executed after a configurable delay (`Reconnect Macro Delay`, default 60 s, range 0 - 3600 s) to let the client load. During playback the window is resized to 800x600 so recorded coordinates match. See [Macro Triggers](Macro-Triggers).

## Where to configure

| Setting          | Place                                                                                                                                     |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Master toggle    | **Auto+Utils → Auto-Reconnect** / tray `Settings → Auto Reconnect`                                                                        |
| Check interval   | gear icon next to the toggle opens the **Reconnect Interval** sub-window: `Off (main cycle)` / 30 s / 1 / 2 / 5 / 10 min / custom seconds |
| Manual check now | refresh-style button next to toggle / tray `Manual Reconnect Check` / CLI `--reconnect-manual-check`                                      |
| Macro delay      | tray `Settings → Reconnect Macro Delay`                                                                                                   |

Registry keys: `AutoReconnect`, `ReconnectCheckInterval`, `ReconnectMacroDelaySec`. CLI: `--auto-reconnect on|off`, `--reconnect-interval <sec>`.

## Notifications

Each triggered reconnect increments [Statistics](Statistics), shows the status-bar overlay _"Auto-Reconnect triggered"_, and can post a Discord `Auto Reconnect` webhook event (toggleable).

> ⚠️ **Known conflict:** the 70% window opacity feature can obscure the sampled pixel. If reconnect clicks start failing while opacity is enabled, disable opacity - the program warns about this combination.

---

Related: [Macros](Macros) • [Discord Webhooks](Discord-Webhooks) • [Window Management](Window-Management)
