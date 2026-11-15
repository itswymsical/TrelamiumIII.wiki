Back to [Event System](Event-System).

Observations made while documenting the source. None of these are necessarily bugs. They are things a contributor is likely to trip over, so they are written down. Items marked **Verify** are worth confirming in-game before relying on them.

## Attribution

**Most events are credited to `Main.LocalPlayer`.** Tile, NPC, fishing-attempt, craft and housing handlers all use it rather than the player involved in the hook. In singleplayer this is identical. In multiplayer, hooks such as `KillTile` run on every client for everybody's actions, so a teammate's block break may be credited to the local player. Acts tie progress to `Main.myPlayer`, which does not filter this out. **Verify** in a two-player session if multiplayer correctness matters.

Pickup, consume, biome, caught-fish and taken-damage events use the player supplied by the hook.

## Item events

**Pickup is gated on active jobs.** `EventItem.OnPickup` raises `OnItemPickup` only when `JobPlayer.ActiveJobs().Any()` is true. This means **any non-job listener of `ItemPickup`, including Acts, receives nothing while the player has no active job.** If an act is meant to count pickups independently of jobs, that gate needs to be lifted.

**Consume can be raised more than once.** `ConsumeItem`, `OnConsumeItem` and (for bags) `RightClick` each raise `OnItemConsume`. Depending on how tModLoader sequences these for a given item, one use may produce more than one `ItemConsume` event. **Verify** with `DebugMode` on for the item types you care about.

## Biome events

**`BiomeEnter` repeats.** `hasFiredThisZone` is read but never set to `true`, so the event fires at every 60-tick multiple while the player stays in the same zone state, not once on arrival.

**`seconds` holds ticks.** `GameEvent.seconds` and `Amount` are set from `continuousTime`, which counts ticks. At the firing points it is 60, 120, 180, and so on, not 1, 2, 3.

## Explosions

`isExploding` is a plain flag set around `ExplodeTiles` without `try/finally`. If vanilla throws mid-explosion the flag stays set until the next successful call. `ExplosiveType` is only ever `1`.

## Fishing

`FishingAttempt` receives `ref` parameters (`itemDrop`, `npcSpawn`, `sonar`, `sonarPosition`) but the factory only reads `itemDrop` and `npcSpawn` as values, so listeners **observe** attempts and cannot modify the catch through the event.

## Logging

`EventLog.Describe` has dedicated formats for tile, NPC, item/fish and housing events. `BiomeEnter`, `FishingAttempt` and `TakeDamage` use the generic fallback line.

## Housing

Housing events are only raised while `Main.LocalPlayer` is non-null and active, and are debounced per room for 60 ticks. Fast successive checks of the same room produce one event.
