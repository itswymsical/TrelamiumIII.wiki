# Event System: Architecture

Back to [Event System](Event-System).

## Design goals

- **One shape for everything.** Listeners receive a `GameEvent` and decide for themselves whether it matters. The dispatcher never needs to know who is listening or why.
- **Raisers stay dumb.** Hook classes only forward what vanilla told them. Interpretation lives in `EventSystem`.
- **Zero cost when idle.** The debug log is gated so no string is built unless tracing is on.

## Lifecycle

`EventSystem` is a `ModSystem`, so everything is wired up in `Load()` and torn down in `Unload()`.

**On `Load()`**

1. `RegisterJobs()` discovers every concrete `Job` subclass (see [Job Registry](Event-System-Job-Registry)).
2. `SubscribeToEvents()` attaches a handler to each static event on the four raiser classes.
3. Three On-hook detours are installed:
   - `On_WorldGen.StartRoomCheck` for [housing checks](Event-System-Housing-Checks)
   - `On_WorldGen.MoveTownNPC` to flag player-initiated checks
   - `On_Projectile.ExplodeTiles` to flag tile breaks caused by explosions

**On `Unload()`** the mirror image: unsubscribe every handler, clear the job tables, `JobUnlockRegistry`, housing cooldowns and room scratch set, and remove the detours.

## Worked example: breaking a tile

```mermaid
sequenceDiagram
    participant V as Terraria
    participant ET as EventTile (GlobalTile)
    participant ES as EventSystem
    participant JP as JobPlayer
    participant AT as ActTrackerPlayer
    participant EL as EventLog

    V->>ET: KillTile(i, j, type, ref fail, ref effectOnly, ...)
    Note over ET: Skips if in the main menu,<br/>or if fail / effectOnly is set
    ET->>ES: OnTileBreak(i, j, type) (static event)
    ES->>ES: GameEvent.TileBreak(..., Main.LocalPlayer,<br/>explosiveType = isExploding ? 1 : null)
    ES->>JP: OnGameEvent(evt)
    ES->>AT: OnGameEvent(evt)
    ES->>EL: Trace(Describe(evt)) (only if DebugMode)
```

## BroadcastEvent

```csharp
private static void BroadcastEvent(GameEvent evt)
{
    if (evt.Player == null) return;

    evt.Player.GetModPlayer<JobPlayer>()?.OnGameEvent(evt);
    evt.Player.GetModPlayer<ActTrackerPlayer>()?.OnGameEvent(evt);

    if (EventLog.Enabled)
        EventLog.Trace(EventLog.Describe(evt));
}
```

- An event with no player is dropped silently.
- Delivery goes to the **player's own** ModPlayers, in a fixed order: Jobs, then Acts.
- `EventLog.Enabled` is checked *before* `Describe` so a disabled log never pays to format a string.
- To add a new listener, add one more line here. See [Extending the Bus](Event-System-Extending).

## Who receives events

| Listener | Role |
|---|---|
| `JobPlayer.OnGameEvent` | Advances job tasks. |
| `ActTrackerPlayer.OnGameEvent` | Advances [Acts](Experiential-System-Acts). Ignores events when `Player.whoAmI != Main.myPlayer`. |
| `EventLog` | Developer trace. |

## Explosion tagging

`HookExplodeTiles` wraps vanilla's `Projectile.ExplodeTiles` and raises a private `isExploding` flag around it. Any `TileBreak` raised while the flag is up carries `ExplosiveType = 1` ("generic explosive"). Listeners can use this to exclude, or specifically reward, blast mining.

## Player attribution

Most handlers attribute the event to `Main.LocalPlayer` (tile, NPC, fishing attempt, craft). Item pickup, item consume, biome, caught-fish and taken-damage events are attributed to the player the hook actually provided. See [Behavior Notes](Event-System-Behavior-Notes).
