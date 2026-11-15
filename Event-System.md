# Event System

> **Namespace:** `TrelamiumIII.Core.Events` · **Source:** `EventSystem.cs`, `EventHandlers.cs`, `GameEvent.cs`, `EventLog.cs`

The Event System is the mod's internal message bus. Vanilla Terraria has dozens of separate hooks (tile kills, NPC hits, item pickups, fishing, and so on). The Event System collects the ones the mod cares about, converts each into a single uniform `GameEvent`, and hands that to every system that wants to react.

Anything that asks "did the player just *do X*?" is a listener on this bus, including the Job system and the [Experiential System's Acts](Experiential-System-Acts).

## At a glance

```mermaid
flowchart LR
    subgraph Raisers["Raisers (EventHandlers.cs)"]
        I[EventItem]
        N[EventNPC]
        T[EventTile]
        P[EventPlayer]
    end
    subgraph Bus["EventSystem (ModSystem)"]
        H[Handlers build a GameEvent]
        B[BroadcastEvent]
        HK[Detours: housing check, explosions]
    end
    I --> H
    N --> H
    T --> H
    P --> H
    HK --> B
    H --> B
    B --> J[JobPlayer.OnGameEvent]
    B --> A[ActTrackerPlayer.OnGameEvent]
    B --> L[EventLog.Trace]
```

| Stage | Who | Job |
|---|---|---|
| 1. Raise | `EventItem`, `EventNPC`, `EventTile`, `EventPlayer` | Sit on a tModLoader hook and fire a plain C# `static event`. |
| 2. Translate | `EventSystem` handlers | Subscribe to those static events and build a `GameEvent`. |
| 3. Broadcast | `EventSystem.BroadcastEvent` | Deliver the `GameEvent` to the player's listeners and the debug log. |

The raisers do no interpretation. The bus owns all the "what does this mean" logic.

## Page index

| Page | Covers |
|---|---|
| [Architecture](Event-System-Architecture) | The three stages, lifecycle, and how a single tile break travels end to end. |
| [Event Raisers](Event-System-Raisers) | Every hook, which static event it fires, and any filtering applied. |
| [GameEvent Reference](Event-System-GameEvent-Reference) | The `GameEvent` struct, the `GameEventType` enum, and which fields each type fills. |
| [Housing Checks](Event-System-Housing-Checks) | The reconstructed housing event, `HousingIssue`, debounce, and the scratch-state snapshot. |
| [Job Registry](Event-System-Job-Registry) | Auto-registration of jobs and the metadata API hosted by `EventSystem`. |
| [Debugging and Logging](Event-System-Debugging) | `EventLog`, the `DebugMode` toggle, and how to read the trace output. |
| [Extending the Bus](Event-System-Extending) | Step-by-step: add a new event type, raiser, or listener. |
| [Behavior Notes](Event-System-Behavior-Notes) | Quirks and sharp edges found while documenting the code. |

## File map

| File | Contains |
|---|---|
| `EventSystem.cs` | `EventSystem` (ModSystem), `JobInfo`, housing detours, job auto-registration, broadcast. |
| `EventHandlers.cs` | `EventItem` (GlobalItem), `EventNPC` (GlobalNPC), `EventTile` (GlobalTile), `EventPlayer` (ModPlayer). |
| `GameEvent.cs` | `GameEvent` struct and factories, `GameEventType`, `HousingIssue`. |
| `EventLog.cs` | `EventLog` static diagnostics and content-name helpers. |
