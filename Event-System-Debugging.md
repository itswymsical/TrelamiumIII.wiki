<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Event System: Debugging and Logging</h1>
<p>Back to <a href="https://claude.ai/chat/Event-System">Event System</a>. Source: <code>EventLog.cs</code>.</p>
<h2>Enabling</h2>
<p>Set <strong><code>DeveloperConfig.DebugMode</code></strong> to true. With it off, tracing costs effectively nothing.</p>
<pre><code class="language-csharp">public static bool Enabled =&gt; DeveloperConfig.Instance is { DebugMode: true };
</code></pre>
<p>The config instance is null-checked because it doesn't exist during the earliest part of mod load, and a diagnostic should never throw there.</p>
<h2>Why it's gated</h2>
<p>Every broadcast once wrote an unconditional <code>Logger.Info</code> line, so digging a tunnel produced one log entry per dirt tile with no way to switch it off. It is now opt-in.</p>
<h2>API</h2>

Member | Description
-- | --
EventLog.Enabled | True when DebugMode is on.
EventLog.Trace(string) | Writes to the mod logger at Info level if enabled.
EventLog.Describe(in GameEvent) | One-line human description of an event.
EventLog.TileName(int?), NpcName(int?), ItemName(int?) | Name(id) strings for vanilla and modded content.


<p><code>CaughtFish</code> is formatted with the item group; <code>FishingAttempt</code>, <code>TakeDamage</code> and <code>BiomeEnter</code> use the generic fallback line.</p>
<h2>Name helpers</h2>
<p>Each helper returns <code>"?"</code> for a null or negative id, <code>Name(id)</code> for vanilla content (via <code>TileID.Search</code>, <code>NPCID.Search</code>, <code>ItemID.Search</code>), and <code>ModName(id)</code> using the loaders for modded content, falling back to the literal text <code>modded</code>.</p>
<h2>Other tracing</h2>
<p>Other systems reuse <code>EventLog.Trace</code>:</p>
<ul>
<li><strong>Acts:</strong> <code>[Act] ...</code> lines show each act advancing, raw events banked toward a whole action, and tile footprints. See <a href="https://claude.ai/chat/Experiential-System-Acts">Acts</a>.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Event System: Debugging and Logging

Back to [[Event System](https://claude.ai/chat/Event-System)](Event-System). Source: `EventLog.cs`.

## Enabling

Set **`DeveloperConfig.DebugMode`** to true. With it off, tracing costs effectively nothing.

```csharp
public static bool Enabled => DeveloperConfig.Instance is { DebugMode: true };
```

The config instance is null-checked because it doesn't exist during the earliest part of mod load, and a diagnostic should never throw there.

## Why it's gated

Every broadcast once wrote an unconditional `Logger.Info` line, so digging a tunnel produced one log entry per dirt tile with no way to switch it off. It is now opt-in.

## API

| Member | Description |
|---|---|
| `EventLog.Enabled` | True when `DebugMode` is on. |
| `EventLog.Trace(string)` | Writes to the mod logger at **Info** level if enabled. |
| `EventLog.Describe(in GameEvent)` | One-line human description of an event. |
| `EventLog.TileName(int?)`, `NpcName(int?)`, `ItemName(int?)` | `Name(id)` strings for vanilla and modded content. |

**Why Info, not Debug?** The log is already opt-in, and Debug lines are easy to have filtered out of the log file just when someone enables tracing to read it.

**Check `Enabled` before calling `Describe`.** `Describe` formats a string and resolves content names. `BroadcastEvent` guards the call so that cost is only paid when the line will actually be written.

## Output format

| Event | Example line |
|---|---|
| Tile events | `[Event] TileBreak Copper(7) at 812,340 \| PlayerName` |
| NPC events | `[Event] NPCKill GreenSlime(1) \| amount 1 \| PlayerName` |
| Item / fish events | `[Event] ItemPickup CopperOre(12) x3 \| PlayerName` |
| Housing | `[Event] HousingChecked at 100,200 \| Room {X:98 Y:195} \| Valid True \| Occupied False \| Issue None \| Manual True \| PlayerName` |
| Anything else | `[Event] BiomeEnter \| amount 120 \| PlayerName` |

`CaughtFish` is formatted with the item group; `FishingAttempt`, `TakeDamage` and `BiomeEnter` use the generic fallback line.

## Name helpers

Each helper returns `"?"` for a null or negative id, `Name(id)` for vanilla content (via `TileID.Search`, `NPCID.Search`, `ItemID.Search`), and `ModName(id)` using the loaders for modded content, falling back to the literal text `modded`.

## Other tracing

Other systems reuse `EventLog.Trace`:

- **Acts:** `[Act] ...` lines show each act advancing, raw events banked toward a whole action, and tile footprints. See [Acts](Experiential-System-Acts).