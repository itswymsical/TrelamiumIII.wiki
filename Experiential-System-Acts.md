<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Experiential System: Acts</h1>
<p>Back to <a href="https://claude.ai/chat/Experiential-System">Experiential System</a>. Source: <code>Acts/Act.cs</code>, <code>ActRegistry.cs</code>, <code>DataActs.cs</code>, <code>ActUnits.cs</code>, <code>ActTrackerPlayer.cs</code>.</p>
<p>An <strong>Act</strong> is a tracked, repeatable player action with a <strong>ladder of tiers</strong>. Each tier crossed pays Exp <strong>once</strong>. After 10 payouts (<code>ActPayoutTiers</code>) the act is <strong>exhausted for good</strong>. One event may feed several acts (for example a single-ore act and its ore-group act).</p>
<p>Acts are fed by the <a href="https://claude.ai/chat/Event-System">Event System</a>: every broadcast <code>GameEvent</code> reaches <code>ActTrackerPlayer.OnGameEvent</code>.</p>
<h2>Anatomy of an act</h2>

Member | Purpose
-- | --
ID | Stable string id. Saved to disk and hashed into an ExpSource. Renaming one resets progress. Convention: act.<name>.
Name, Description | Localized under Mods.TrelamiumIII.ActLang.<id without "act.">. Missing strings are stubbed into the language file.
Category | ActCategory: Obstruction, Combat, Exploration, Crafting, Fishing, Building, Collection. Drives UI grouping only.
Thresholds / Ladder | Progress counts at which each tier pays. Must strictly ascend. Ladder is a snapshot taken on first read.
EventsPerAction | Raw event amount per player-recognizable action (default 1). E.g. 4 tile breaks per 2x2 pot.
Matches(evt) | Whether this event moves this act's progress.
ListensFor | The single GameEventType this act can match, used for bucketing. null means "test every event".
Members, MemberFor(evt) | For group acts: the distinct content ids, and which one an event belongs to.
ExpMultiplier | Multiplier on everything the act pays. Defaults to 1.25 for groups, else 1.
IsHardmodeContent | Applies the hardmode tier floor.


<p>A fully mastered act pays about <strong>3.21 meters</strong> in total (before multipliers), and tiers 8 to 10 carry roughly 51% of that. This is why the top rung of each ladder must be reachable (see <a href="https://claude.ai/chat/Experiential-System-Act-Curves-and-Sets">Act Curves</a>).</p>
<h3>Group acts and coverage</h3>
<p>A group act spans a <strong>family</strong> of content (for example all pre-hardmode ores) and pays <code>GroupActMultiplier = 1.25x</code> at full breadth.</p>
<p><code>CoverageMultiplier = 0.5 + 0.5 * (membersSeen / totalMembers)</code></p>
<p>So an act with no members touched pays at 50% and reaches 100% once every member is engaged with. This makes group acts about <strong>breadth rather than volume</strong>: five thousand copper can't master "pre-hardmode metals" without ever touching tin. Set <code>GroupCoverageFloor</code> to 1 to disable this and pay purely on volume.</p>
<h3>Hardmode floor</h3>
<p>For <code>IsHardmodeContent</code> acts while <code>Main.hardMode</code> is on, the tier index used for payout is floored at <code>HardmodeFloorTierIndex = 2</code>. Hardmode content is reachable deep into a run, when a 2% token rung would be negligible, so a fresh hardmode act pays as though already partway up its ladder. Tiers past the paying range stay put.</p>
<h2>Multi-tile objects (<code>ActUnits</code>)</h2>
<p><code>ActUnits.MultiTileFootprint(tileType, style, fallback)</code> returns how many tile breaks one object produces, read from <code>TileObjectData</code> (width x height) and cached, falling back to <code>fallback</code> when there is no entry. Constants: <code>AverageTreeTiles = 6</code>, <code>TwoByTwo = 4</code>. Do not call it before tile object data exists. The cache is cleared on unload.</p>
<h2>Queries</h2>
<p><code>ActTrackerPlayer</code> exposes <code>Find</code>, <code>ProgressOf</code>, <code>TiersPaidFor</code>, <code>CoverageOf(act)</code> (1 for non-groups), and <code>IsExhausted(act)</code>.</p>
<h2>Debugging</h2>
<p>With <code>DeveloperConfig.DebugMode</code> on, each advance logs <code>[Act] id +N raw -&gt; ...</code> lines showing banked partials and completed actions. Smash one pot to confirm the <code>EventsPerAction</code> divisor. See <a href="https://claude.ai/chat/Event-System-Debugging">Event System: Debugging</a>.</p></body></html><!--EndFragment-->
</body>
</html># Experiential System: Acts

Back to [[Experiential System](https://claude.ai/chat/Experiential-System)](Experiential-System). Source: `Acts/Act.cs`, `ActRegistry.cs`, `DataActs.cs`, `ActUnits.cs`, `ActTrackerPlayer.cs`.

An **Act** is a tracked, repeatable player action with a **ladder of tiers**. Each tier crossed pays Exp **once**. After 10 payouts (`ActPayoutTiers`) the act is **exhausted for good**. One event may feed several acts (for example a single-ore act and its ore-group act).

Acts are fed by the [[Event System](https://claude.ai/chat/Event-System)](Event-System): every broadcast `GameEvent` reaches `ActTrackerPlayer.OnGameEvent`.

## Anatomy of an act

| Member | Purpose |
|---|---|
| `ID` | **Stable string id.** Saved to disk and hashed into an `ExpSource`. Renaming one resets progress. Convention: `act.<name>`. |
| `Name`, `Description` | Localized under `Mods.TrelamiumIII.ActLang.<id without "act.">`. Missing strings are stubbed into the language file. |
| `Category` | `ActCategory`: Obstruction, Combat, Exploration, Crafting, Fishing, Building, Collection. Drives UI grouping only. |
| `Thresholds` / `Ladder` | Progress counts at which each tier pays. Must strictly ascend. `Ladder` is a snapshot taken on first read. |
| `EventsPerAction` | Raw event amount per player-recognizable action (default 1). E.g. 4 tile breaks per 2x2 pot. |
| `Matches(evt)` | Whether this event moves this act's progress. |
| `ListensFor` | The single `GameEventType` this act can match, used for bucketing. `null` means "test every event". |
| `Members`, `MemberFor(evt)` | For group acts: the distinct content ids, and which one an event belongs to. |
| `ExpMultiplier` | Multiplier on everything the act pays. Defaults to 1.25 for groups, else 1. |
| `IsHardmodeContent` | Applies the hardmode tier floor. |

### Tier maths helpers

`TierCount`, `PaidTierCount`, `TiersReached(progress)`, `ThresholdOf(tier)`, `BandStart(tier)`, `BandProgress(tier, progress)`. These let the UI draw "how far through this tier" bars.

## Defining acts

### Option 1: a class

Subclass `Act` with a parameterless constructor. Discovery is automatic.

### Option 2: data (`DataAct`) via an `IActProvider`

Most acts are data. An `IActProvider` is instantiated by reflection and yields many acts:

```csharp
public sealed class OreActs : IActProvider
{
    public IEnumerable<Act> Provide()
    {
        yield return new DataAct("act.mine_copper", ActCategory.Obstruction,
                                 GameEventType.TileBreak, ActCurves.Ore)
        { Ids = [TileID.Copper] };

        yield return new DataAct("act.mine_premetals", ActCategory.Obstruction,
                                 GameEventType.TileBreak, ActCurves.OreGroup)
        { Ids = ActSets.PreHardmodeMetalOre };   // group act: 8 members
    }
}
```

`DataAct` options:

| Property | Meaning |
|---|---|
| `Ids` | Content ids that match. **Also the group's members** when there is more than one. |
| `Test` | `Func<int,bool>` matching by logic instead of `Ids`. An act with `Test` has no members. |
| `Hardmode` | Marks hardmode-only content. |
| `Multiplier` | Overrides the default `ExpMultiplier`. |
| `Events` | `Func<int>` for events-per-action, read per event so it can depend on `TileObjectData`. |

`DataAct` finds the content id from the event by type: tile events use `TileType`, NPC events use `NPCType`, everything else uses `ItemType`. Thresholds are cloned so the registry's sort never edits a shared curve.

## Registration (`ActRegistry`)

A `ModSystem` that, on load, finds every non-abstract `Act` with a parameterless constructor plus every `IActProvider`, then validates each act. Errors are logged and never thrown.

| Check | Outcome |
|---|---|
| No `ID` | Dropped. |
| Duplicate `ID` | Later one dropped (ids are save and Exp keys, a collision would merge progress). |
| Empty ladder | Dropped. |
| Ladder not strictly ascending | Warning, sorted in place. |
| Duplicate member in a group | Warning (coverage can never reach 100%). |

**Bucketing:** acts are indexed by id, by `ActCategory`, and by `ListensFor` event type. Acts with no `ListensFor` go to an `Unbucketed` list tested against every event. `CollectMatches(evt, list)` returns every act an event advances, checking only that event type's bucket plus the unbucketed list.

> `EventsPerAction` is intentionally **not** read during validation, because `TileObjectData` isn't populated during `Mod.Load`.

## Tracking (`ActTrackerPlayer`)

Per-character state lives in `ActProgress`:

| Field | Meaning |
|---|---|
| `Count` | Completed **actions** (pots smashed, trees felled), not raw events. |
| `Partial` | Raw events banked toward the next whole action. Persisted so quitting mid-tree doesn't lose it. |
| `TiersPaid` | How many tiers have paid. Never decreases. |
| `Members` | Distinct group members engaged with (null for non-groups). |

`TiersPaid` is a **count**, not a set of flags. Because thresholds ascend, it says everything a per-tier flag set would, and it is self-correcting under retuning: lower a threshold and the next event pays the newly reachable tiers; raise one and nothing double-pays. There is no desync-repair pass.

### What happens on an event

```mermaid
flowchart TD
    E[GameEvent] --> L{Local player?}
    L -- no --> X[ignore]
    L -- yes --> C{TileBreak of a<br/>player-placed tile?}
    C -- yes --> X
    C -- no --> M[ActRegistry.CollectMatches]
    M --> A[Advance each matching act]
    A --> G[Record group member]
    G --> F[Fold raw events into whole actions]
    F --> Q{Count changed?}
    Q -- no --> Z[return]
    Q -- yes --> R[TiersReached]
    R --> P{New tiers?}
    P -- no --> MS[Report milestone]
    P -- yes --> PAY[PayTier for each, one popup]
```

- **Local only.** Acts are personal progression in the save file; nothing is computed server-side or synced.
- **Anti-farm:** a `TileBreak` is ignored if `PlacedTileTracker.WasPlacedByPlayer(x, y)`. Otherwise "place copper ore, break it, repeat" would farm any tile act. The check *reads without forgetting*, because the Harvest brew consumes the same mark from `GlobalTile.Drop`, which resolves after `KillTile` has already broadcast.
- **Group membership** is recorded *before* the partial-action fold, so meeting a member counts even if the event only banks a fraction of an action.
- **Folding:** `banked = Partial + max(Amount, 1)`; `Count += banked / perAction`; `Partial = banked % perAction`.
- **Multiple tiers at once:** one event can cross several rungs (a big craft, or after a retune). Every rung pays, but they're announced as **one** completion for the highest rung.

### Feedback

- Paying anything fires the small green burst (`ThresholdAscendEffect.PlayActTier`) *before* the tracker UI check, so disabling the panel leaves the moment intact.
- If `ActTrackerManager.Wanted`, a tier-complete card is shown.
- Between tiers, **milestone** notices appear when progress through a band crosses 10%, 25%, 33%, 50%, 66% or 75%.

## Payout

```
PayoutFraction(tier, distinctMembersSeen) =
      ActPayoutFor(EffectiveTier(tier)) * ExpMultiplier * CoverageMultiplier(membersSeen)
```

The fraction is passed to `ExperientialPlayer.GrantFraction`, which applies the current Threshold's capacity and the allowance.

### Base curve

10 tiers, from 2% to 60% of a meter, using an exponential interpolation with curvature `-0.25` (nearly linear, slightly decelerating, chosen to hit the authored "2% at tier 1, about 16% by tier 3, 60% at tier 10").

| Tier | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Meter fraction | 2.0% | 9.2% | 16.2% | 23.0% | 29.6% | 36.0% | 42.3% | 48.3% | 54.3% | 60.0% |

A fully mastered act pays about **3.21 meters** in total (before multipliers), and tiers 8 to 10 carry roughly 51% of that. This is why the top rung of each ladder must be reachable (see [[Act Curves](https://claude.ai/chat/Experiential-System-Act-Curves-and-Sets)](Experiential-System-Act-Curves-and-Sets)).

### Group acts and coverage

A group act spans a **family** of content (for example all pre-hardmode ores) and pays `GroupActMultiplier = 1.25x` at full breadth.

`CoverageMultiplier = 0.5 + 0.5 * (membersSeen / totalMembers)`

So an act with no members touched pays at 50% and reaches 100% once every member is engaged with. This makes group acts about **breadth rather than volume**: five thousand copper can't master "pre-hardmode metals" without ever touching tin. Set `GroupCoverageFloor` to 1 to disable this and pay purely on volume.

### Hardmode floor

For `IsHardmodeContent` acts while `Main.hardMode` is on, the tier index used for payout is floored at `HardmodeFloorTierIndex = 2`. Hardmode content is reachable deep into a run, when a 2% token rung would be negligible, so a fresh hardmode act pays as though already partway up its ladder. Tiers past the paying range stay put.

## Multi-tile objects (`ActUnits`)

`ActUnits.MultiTileFootprint(tileType, style, fallback)` returns how many tile breaks one object produces, read from `TileObjectData` (width x height) and cached, falling back to `fallback` when there is no entry. Constants: `AverageTreeTiles = 6`, `TwoByTwo = 4`. Do not call it before tile object data exists. The cache is cleared on unload.

## Queries

`ActTrackerPlayer` exposes `Find`, `ProgressOf`, `TiersPaidFor`, `CoverageOf(act)` (1 for non-groups), and `IsExhausted(act)`.

## Debugging

With `DeveloperConfig.DebugMode` on, each advance logs `[Act] id +N raw -> ...` lines showing banked partials and completed actions. Smash one pot to confirm the `EventsPerAction` divisor. See [[Event System: Debugging](https://claude.ai/chat/Event-System-Debugging)](Event-System-Debugging).