<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Troubleshooting</h1>
</div>

## Quick triage

```mermaid
flowchart TD
    P["Something does not work"] --> A{"App-level or in-game level?"}
    A -- "app won't start / no tray icon" --> B["See: App does not start"]
    A -- "starts, but feature misbehaves" --> C{"Which feature?"}
    C -- "no actions in game" --> D["See: Actions do nothing"]
    C -- "reconnect misses" --> E["See: Auto-Reconnect clicks wrong spot"]
    C -- "macros empty / partial" --> F["See: Macro problems"]
    C -- "multi-instance error" --> G["See: Mutex error dialog"]
```

## App does not start

**`MSVCP140.dll` / `VCRUNTIME140.dll` is missing**
Install [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) (x64) - see [Errors With Run](Errors-With-Run).

**Nothing appears at all (no window, no tray icon)**

- Check the system tray overflow area - the app starts minimized by design.
- Antivirus may quarantine input-simulation tools silently: add an exclusion for the exe or build from source ([How To Compile](How-To-Compile)).
- If Explorer crashed and the tray icon vanished, AntiAFK-RBX re-registers it automatically; worst case just restart the app.

## Actions do nothing

| Symptom                             | Cause                                                                                                                             | Fix                                                                                                         |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Character never moves               | Roblox is in **exclusive fullscreen**                                                                                             | switch the game to _Windowed_ / _Borderless_                                                                |
| Some windows skipped                | [Skip Active](Auto-Start-Features) sees recent keyboard input, or per-instance Anti-AFK off in [Instance Manager](Multi-Instance) | intended behavior; adjust toggles                                                                           |
| Keys land but game ignores them     | game keybinds remapped (`I/O` zoom, etc.)                                                                                         | pick another [action](AntiAFK-Actions)                                                                      |
| Works manually, not automatically   | Roblox running **as administrator**, app is not                                                                                   | Start shows an Elevated Roblox warning prompt; run both at the same elevation - Windows (UIPI) blocks input |
| Only 8 tiles visible, no 6-tab menu | [Simple Mode](Main-UI) is active (default)                                                                                        | click **Advanced Mode** in the top-right header                                                             |

## "Roblox window not found"

- **Roblox started before AntiAFK-RBX**: restart Roblox after the app, or press Start again.
- **Roblox minimized to its own tray**: such windows are deliberately excluded; restore them once.
- **[Custom Process Search](Custom-Process-Search) on with a typo** in names, or _Exclude Built-in Names_ enabled accidentally.

## Auto-Reconnect clicks wrong spot

The detector finds the kick dialog by sampling one pixel of known color (`RGB(57,59,61)`), so:

1. **Window Opacity 70% enabled** - translucent overlay shifts colors. Disable opacity (the app warns about this combination).
2. **Display scaling / HDR / night-light filters** change rendered colors.
3. Window too small - the centered 400x250 dialog must fit.
4. Custom themes/overlays drawing over the dialog.

Test instantly with the manual check button (refresh icon next to Auto-Reconnect).

## Macro problems

| Symptom                     | Fix                                                                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Recording produces nothing  | keys are only captured while the **target window is focused**; click into the game first                                        |
| Short key taps missing      | presses shorter than ~250 ms may be missed by polling - hold keys slightly longer while recording                               |
| Playback clicks wrong place | window was resized during recording? playback normalizes to 800x600 - avoid resizing mid-recording; re-record if layout changed |
| Hooks seem dead entirely    | elevation mismatch again: record and play with the same admin/non-admin level as the game                                       |

More on macros: [Macros](Macros), [Macro Triggers](Macro-Triggers).

## Multi-Instance mutex error

_"Failed to create Multi-Instance mutex"_ means something else owns Roblox's singleton lock:

- Roblox was launched **before** AntiAFK-RBX → close Roblox, retry (or use _Close Roblox & Try Again_).
- Another tool holds `ROBLOX_singletonEvent`: **FishStrap / VoidStrap / Roblox Account Manager** → launch clients through AntiAFK-RBX's bypass first, then through the launcher.
- Choosing **Ignore** silences the warning; protection still works, you just cannot open extra clients until the lock frees up. `Retry Multi-Instance` in the tray re-checks anytime.

Details: [Multi-Instance](Multi-Instance).

## FPS cap / RAM cleaner seem inactive

- The [FPS Capper](FPS-Capper) runs **only while Anti-AFK is active** (or via session override in tray `Utils`) - by design.
- A focused Roblox window is exempt when _Unlock FPS when focus_ is on.
- Per-instance overrides in the Instance Manager can disable capping for specific clients.
- The [RAM Cleaner](RAM-Cleaner) trims working sets - Task Manager may show memory return gradually, it is a hint to Windows, not a kill switch.

## Webhooks not arriving

Run through this list ([Discord Webhooks](Discord-Webhooks)):

1. Master toggle **Enable webhook** on?
2. Event-specific toggle (e.g. _Action_) on?
3. URL passes validation: `https://discord.com/api/webhooks/<digits>/<token>` (canary/ptb hosts allowed).
4. Use **Send Test** - it reports the exact HTTP error synchronously.
5. Corporate proxy blocking WinInet traffic.

## Misc quick fixes

| Issue                         | Answer                                                                                                                 |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Hotkey does nothing in-game   | combo grabbed by another app or the game; rebind, try adding `Win` to the combo - see [Global Hotkeys](Global-Hotkeys) |
| Statistics reset after reboot | counters flush on exit and every minute while Anti-AFK runs; still prefer tray **Exit** over Task Manager              |
| Screen saver will not close   | press `Esc`, `Win`, or the X corner - see [Screen Saver](Screen-Saver)                                                 |
| Grid made windows microscopic | disable _Force small window_, raise minimum sizes - see [Grid Snap](Grid-Snap)                                         |

---

Related: [FAQ](FAQ) • [Errors With Run](Errors-With-Run)
