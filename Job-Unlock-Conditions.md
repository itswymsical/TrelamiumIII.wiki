> **Scope:** `JobCondition` (the composable yes/no rules), `JobUnlockRegistry`, story flags, and the evaluation pass that unlocks and revokes jobs.
> **Not covered here:** the state machine ([Job Lifecycle](Job-Lifecycle)), unlocking by dialogue or command beyond what is noted below.
> **Source:** `JobCondition.cs`, `JobUnlockRegistry.cs`, `JobPlayer.Unlocks.cs`, `Job.cs`

## Overview

A job goes on offer when its `UnlockCondition` holds. Each job declares the condition; the system re-reads every rule whenever something may have changed.

On `Job`:

- `UnlockCondition` returns a `JobCondition`, or `null` when nothing unlocks the job on its own. Such a job waits for an explicit `JobPlayer.UnlockJob` from dialogue or a command.
- `RevokeWhenUnmet` (default `false`) withdraws the offer again when the condition stops holding. Most gates are milestones that do not un-happen. A job the player has already accepted is **never** taken back.
- `OnUnlocked()` runs each time the job goes on offer.

The condition is read once, off the prototype built at load, so it must not close over per-player state. The player arrives as the argument to `IsMet`.

## Writing conditions

A condition only **reads**. Nothing it touches may change because it was asked; that is what lets every rule be re-run at any time. Conditions compose:

```csharp
public override JobCondition UnlockCondition =>
    JobCondition.BloodMoon & JobCondition.MaxLifeAtMost(200) & !JobCondition.AnyBossDowned;
```

### Sources

| Member | Reads |
| --- | --- |
| `From(Func<JobPlayer, bool>)` | Whole job list. Widest, least readable. |
| `ForPlayer(Func<Player, bool>)` | Player only: zones, stats, inventory, buffs |
| `World(Func<bool>)` | World state only |
| `Always`, `Never` | Constants |

### Composition

`All(...)`, `Any(...)`, `Not(...)`, and the operators `&` (and), `|` (or), `!` (not).

### Built-ins

| Group | Members |
| --- | --- |
| Progression | `WorldDay(day)`, `JobIs(id, state)`, `JobCompleted(id)`, `JobActive(id)`, `JobStarted(id)`, `Flag(name)` |
| World | `Hardmode`, `BloodMoon`, `Eclipse`, `Daytime`, `Nighttime`, `AnyBossDowned`, `NPCPresent(npcType)` |
| Player | `InZone(Func<Player, bool>)`, `InBiome<T>()`, `MaxLifeAtLeast(n)`, `MaxLifeAtMost(n)`, `HasItem(type, stack = 1)` |

Notes:

- `WorldDay(day)` is true once `WorldTimeSystem.TotalDaysElapsed >= day`. Day 0 is the day the world is made.
- `JobIs` on a job the player never touched reads as `Locked`, so nothing has to be built to answer it. `JobCompleted` is the chaining condition.
- `JobStarted` is true for `Active` or `Completed`.
- `AnyBossDowned` counts Slime King, Eye of Cthulhu (`downedBoss1`), `downedBoss2`, `downedBoss3`, Queen Bee, Deerclops, and treats Hardmode as proof of the Wall of Flesh.

## Story flags

Flags are named strings a player carries, for anything the game has no reading of. Raise one from wherever the moment happens and the gate opens on the next evaluation.

- `HasFlag(flag)`, `Flags` (read-only collection)
- `SetFlag(flag)` returns `true` if it was not already set; `ClearFlag(flag)` returns `true` if it was set
- Both invalidate the unlock rules. Flags are saved ([Job Persistence](Job-Persistence)).

## The registry

`JobUnlockRule(JobID, Condition, Revocable)` is a record struct. `JobUnlockRegistry` holds the list (`Register`, `Clear`, indexed `All`). It lives apart from player job instances so a gate can be evaluated for a job nobody has unlocked, instead of building every job for every player.

Rules are registered at load from each job's prototype. That loading code is outside the supplied source.

## The evaluation pass

`JobPlayer.UpdateUnlocks()` runs every tick from `PostUpdate`.

```mermaid
flowchart TD
    A["PostUpdate"] --> B{"Local player on a client?"}
    B -- "no" --> X["return"]
    B -- "yes" --> C{"Dirty, or poll interval elapsed?"}
    C -- "no" --> X
    C -- "yes" --> D["Clear dirty flag, schedule next poll"]
    D --> E["For each rule in JobUnlockRegistry"]
    E --> F{"Condition met?"}
    F -- "yes, state Locked" --> G["UnlockJob"]
    F -- "no, Revocable and Available" --> H["LockJob"]
```

- **Dirty flag.** `InvalidateUnlocks()` marks the rules worth re-reading. It starts `true` so the first tick evaluates. Anything that could change an answer sets it: any game event, `StartJob`, `UnlockJob`, `LockJob`, `CompleteJob`, `Job.Complete`, `SetFlag`, `ClearFlag`, loading flags, and `OnEnterWorld`.
- **Polling.** With nothing dirty, the pass still runs every 20 ticks, because conditions read live state (a blood moon rising is nobody's event).
- **Order.** The dirty flag is cleared *before* the pass, so a rule that sets a flag from `OnUnlocked` leaves the list dirty for the next tick.
- **Local only.** Job state is per player on each client, so each client evaluates only its own player (never on a dedicated server).
- **Entering a world** re-reads every rule from scratch rather than replaying events, so a gate that opened while the player was elsewhere is caught on the way in.
