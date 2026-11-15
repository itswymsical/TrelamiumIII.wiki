# Event System: Raisers

Back to [Event System](Event-System). Source: `EventHandlers.cs`.

A **raiser** is a tModLoader `Global*` or `ModPlayer` class whose only job is to re-announce a vanilla hook as a static C# event. `EventSystem` subscribes to these and builds the [`GameEvent`](Event-System-GameEvent-Reference).

## Summary

| Raiser | Base class | Static events |
|---|---|---|
| `EventItem` | `GlobalItem` | `OnItemCreated`, `OnItemPickup`, `OnItemConsume` |
| `EventNPC` | `GlobalNPC` | `OnNPCChat`, `OnNPCKill`, `OnNPCHit` |
| `EventTile` | `GlobalTile` | `OnTileBreak`, `OnTilePlace`, `OnTileInteract` |
| `EventPlayer` | `ModPlayer` | `OnBiomeEnter`, `OnTakenDamage`, `OnFishingAttempt`, `OnCaughtFish` |

## EventItem

| tModLoader hook | Static event | Becomes | Filtering |
|---|---|---|---|
| `OnCreated` | `OnItemCreated(item, context)` | `ItemCraft` | None. |
| `OnPickup` | `OnItemPickup(item, player)` | `ItemPickup` | Only raised when the player has **at least one active job**. |
| `ConsumeItem` | `OnItemConsume(item, player)` | `ItemConsume` | None. |
| `OnConsumeItem` | `OnItemConsume(item, player)` | `ItemConsume` | None. |
| `RightClick` | `OnItemConsume(item, player)` | `ItemConsume` | Only for items in `ItemID.Sets.OpenableBag`. |

Pickups are deliberately **not** de-duplicated by item identity. World item slots reuse the same `Item` instance indefinitely, so an identity filter used to swallow the second copper ore to land in a slot. Whether a pickup counts is each job's own decision.

## EventNPC

| tModLoader hook | Static event | Becomes | Notes |
|---|---|---|---|
| `GetChat` | `OnNPCChat(npc, ref chat)` | `NPCChat` | |
| `OnHitByItem` | `OnNPCHit(npc, damageDone)` | `NPCHit` | Also records the weapon's `DamageClass`. |
| `OnHitByProjectile` | `OnNPCHit(npc, damageDone)` | `NPCHit` | Also records the projectile's `DamageClass`. |
| `OnKill` | `OnNPCKill(npc, damageClass)` | `NPCKill` | Skipped for `npc.immortal`. Passes the last recorded `DamageClass`. |

`EventNPC` uses `InstancePerEntity`, so each NPC remembers the `DamageClass` of whatever hit it most recently. That is how a kill event can say "this was a ranged kill".

`CanChat` is also overridden here: friendly non-critter NPCs, talkable NPCs and town NPCs can all be chatted to.

### Job indicators

`EventNPC` also owns the floating marker above NPCs that are offering jobs.

- Runs in **`PostAI`**, not `AI`. An NPC driven by an `NPCDirector` script vetoes its tick from `PreAI`, which makes tModLoader skip every AI hook (globals included) but still run `PostAI`. Using `AI` meant director-driven providers never got an indicator.
- A static cache (`NPC type -> List<Job>`) is rebuilt every **30 ticks** from `EventSystem.GetAllAvailableJobs`. It holds a *list* because an NPC can offer several jobs at once.
- The indicator is stored on the NPC's own instance (`jobIndicator`), so it lives and dies with the NPC and no side table is needed.
- Call `EventNPC.InvalidateJobCache()` when a job is accepted, completed, or unlocked to force an immediate rebuild.
- Skipped on dedicated servers.

## EventTile

| tModLoader hook | Static event | Becomes | Filtering |
|---|---|---|---|
| `KillTile` | `OnTileBreak(i, j, type)` | `TileBreak` | Skipped in the main menu, and when `fail` or `effectOnly` is set. |
| `PlaceInWorld` | `OnTilePlace(i, j, type)` | `TilePlace` | Skipped in the main menu. |
| `RightClick` | `OnTileInteract(i, j, type)` | `TileInteract` | Skipped in the main menu. |

> `PlaceInWorld` does not fire for every kind of placement (for example block swaps). Systems that must know about *all* player placements, such as the anti-farm check in [Acts](Experiential-System-Acts), use `PlacedTileTracker` instead.

## EventPlayer

| tModLoader hook | Static event | Becomes |
|---|---|---|
| `PostUpdate` (biome tracking) | `OnBiomeEnter(player, timeSpent)` | `BiomeEnter` |
| `CatchFish` | `OnFishingAttempt(attempt, ref itemDrop, ref npcSpawn, ref sonar, ref sonarPosition)` | `FishingAttempt` |
| `ModifyCaughtFish` | `OnCaughtFish(player, fish)` | `CaughtFish` |
| `OnHitByNPC` | `OnTakenDamage(player, damage)` | `TakeDamage` |
| `OnHitByProjectile` | `OnTakenDamage(player, damage)` | `TakeDamage` |

### Biome dwell tracking

Every tick `PostUpdate` snapshots `zone1` to `zone5`. If the snapshot differs from the last one, the counter resets. Otherwise the counter increments, and on every multiple of 60 ticks (`CheckInterval`, once a second) `OnBiomeEnter` fires with the continuous tick count. `GetContinuousTime()` exposes the counter.
