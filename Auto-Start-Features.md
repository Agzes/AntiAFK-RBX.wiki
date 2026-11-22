<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Auto-Start Features</h1>
</div>

Three related features automate _when_ Anti-AFK turns itself on. **Auto-Start** lives on the **Auto+Utils** page, "I can forget" and "Skip active" on the **Misc** page (all also in tray `Settings`).

## 1. Auto-Start (`Auto-start AntiAFK`)

Starts protection automatically whenever Roblox appears.

```mermaid
flowchart TD
    subgraph AtLaunch["At app launch"]
        A["App started"] --> B{"Roblox window already open?"}
        B -- "yes" --> C["Start immediately webhook: 'Started on launch.'"]
        B -- "no" --> D["Splash note: 'Roblox not found for auto-start.'"]
    end
    subgraph WhileIdle["While app is idle"]
        E["Polling (1 s)"] --> F{"New Roblox window set?"}
        F -- "yes" --> G["Was this PID manually stopped?"]
        G -- "no / new PID" --> H["Start automatically webhook: 'Started automatically.'"]
        G -- "same PIDs you pressed Stop on" --> I["Stay off"]
    end
```

**Manual-stop memory:** pressing **Stop** records the currently running Roblox processes (PIDs). Auto-start will not re-engage for those same processes - but launching a _new_ Roblox client clears that memory and starts protection again.

- Registry: `AutoStartAfk`. CLI: `--auto-start on|off`.
- `--start-afk` is different: it starts protection **once, right now**, at CLI launch.

## 2. "I can forget" (smart auto-start, `I can forget`)

For players who forget to press Start: it watches your Roblox activity and arms itself.

| Time                                        | What happens                                                                                                |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **18 min** without input in a Roblox window | tray reminder: _"A Roblox window has been inactive for 18 minutes. Starting AFK prevention soon."_          |
| **19 min**                                  | Anti-AFK **starts automatically**: _"No Roblox activity detected for 19 minutes. Starting AFK prevention."_ |

```mermaid
flowchart LR
    A["Track keyboard input only while a Roblox window is foreground"] --> B{"Window idle >= 18 min?"}
    B -- "yes, once" --> C["Tray reminder balloon"]
    B -- "still idle at 19 min" --> D["Auto-start Anti-AFK"]
    E["Any real user input"] -.->|"resets both timers"| A
```

Important details:

- Inactivity is measured **per Roblox window** and only by keyboard input into Roblox - typing in Discord or moving the mouse over other apps does **not** pause the timer.
- Any real global input resets the countdown.
- Very short key taps (< ~250 ms) may not be detected.
- Registry: `AfkReminder`. CLI: `--i-can-forget on|off`.

## 3. Skip Active (`Skip active`)

The little brother of User-Safe, working per-window inside the cycle: windows where you typed within the last **3 seconds** are skipped entirely (no focus steal, no action, no reset).

```mermaid
flowchart LR
    W["Engine visits window"] --> Q{"Input in THIS window within last 3 s?"}
    Q -- "yes" --> S["Skip window completely"]
    Q -- "no" --> N["Act normally"]
```

Useful in multi-instance setups when you play one client while others are farmed. Registry: `SkipActive`. CLI: `--skip-active on|off`.

## Where to find

| Feature      | Main UI                                | Tray                            |
| ------------ | -------------------------------------- | ------------------------------- |
| Auto-start   | Auto+Utils -> Auto-start Anti-AFK      | Settings -> Auto-Start Anti-AFK |
| I can forget | Misc -> I can forget                   | Settings -> I can forget        |
| Skip active  | Simple Mode tile / Misc -> Skip active | Settings -> Skip active         |

`Skip active` remains available in [Simple Mode](Main-UI) (as a grid tile and in the Simple Mode tray menu), while `Auto-start` and `I can forget` are **Advanced Mode** features (paused while Simple Mode is active).

---

Related: [User-Safe Mode](User-Safe-Mode) • [Anti-AFK Engine](AntiAFK-Core-Engine)
