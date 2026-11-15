# Experiential System: Behavior Notes

Back to [Experiential System](Experiential-System).

Observations made while documenting the source. Items marked **Verify** are worth confirming in-game.

## Stale comment

`Skill.cs` says the meter's capacity "spans 50 to 76,000". The current curve runs **100 to 500,000** (`BaseCapacity` to `PeakCapacity`). The comment predates a retune. Prices themselves are unaffected, since they derive from `Capacity()`.

## Source kinds with no producer in these files

`ExpSourceKind` defines `Tile`, `Item`, `Fish`, `Housing` and `Unknown`, each with an allowance and an `ExpSource` factory, but the files documented here only grant Exp from **NPC/Boss** kills and **Acts**. If other systems grant through those kinds, they live elsewhere. If not, those allowances are currently unused.

## Event dependencies

Acts inherit the behavior of the [Event System](Event-System-Behavior-Notes):

- **Attribution:** most events are credited to `Main.LocalPlayer`, and acts only run for `Main.myPlayer`. In multiplayer a teammate's tile break may therefore advance your acts. **Verify.**
- **Item pickup gating:** `ItemPickup` events are only raised while the player has an active job, so an act that listens for pickups won't advance otherwise.
- **Consume duplicates:** `ItemConsume` can be raised from multiple hooks for one use.
- **Biome repeats:** `BiomeEnter` re-fires every second in the same zone (its `Amount` is in ticks).

## Economy interactions

- **Bosses can hit the allowance.** Base boss fraction x max menace is 0.595, but first-encounter (x2.5) and grudge (up to x2.5) multiply on top in `Apply`, so a first kill of a hard boss is clamped by the 60% boss allowance. This is working as intended (it is the backstop) but means those multipliers are partly invisible on the hardest first kills.
- **Refund overflow is lost.** `Refund` is capped by free room in the meter. A full respec at a nearly full meter wastes Exp (documented in code, worth warning players about).
- **Spending can drop below the current Threshold's "earned" Exp.** Intentional. Threshold never falls.
- **`CarryOverflowOnAscend = false`** would burn overflow on ascend. It's a compile-time constant, so changing it means a rebuild.

## Multiplayer trust

`SkillPlayer.Receive` accepts a client's held-skill set after filtering to registered ids. It does not re-check Threshold, cost or prerequisites on the server, because Exp is client-owned. This fits the "owning client is authoritative" design, but means skill ownership is only as trustworthy as the client.

## Initialization order

`ActSets.HerbTiles` calls `GetContent<CustomHerb>()` in a static initializer, so touching `ActSets` before the mod's content is loaded would capture an empty or incomplete list. Likewise `ActUnits.MultiTileFootprint` must not be called before `TileObjectData` is populated (the registry avoids this by not reading `EventsPerAction` at load).

## Naming

`ActSets.JellyFih` is spelled that way in code (not `JellyFish`). The wiki preserves it so searches match.
