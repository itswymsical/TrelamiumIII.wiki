> **Scope:** how game events reach jobs and tasks: the dispatch path, ordering guarantees, the three channels of progress, and the points where the jobs layer calls into the event system.
> **Not covered here:** how `GameEvent`s are raised or defined. Those types live in `TrelamiumIII.Core.Events` and were not part of the supplied source, so this page lists only the members the Jobs code uses. Experience-side reactions to progress are on [Job Experience](Job-Experience).
> **Source:** `JobPlayer.cs`, `Job.cs`, `Job.Task.cs`, `Jobs.Silvian.cs`

## The event contract used by jobs

The jobs layer reads these members of `GameEvent`: `Type`, `TileType`, `TileX`, `TileY`, `ItemType`, `NPCType`, `Amount`. A default `GameEvent` is passed to `OnTaskAdvanced` when progress did not come from an event.

| `GameEventType` | Read by |
| --- | --- |
| `TileBreak` | `BreakTileTask` |
| `TilePlace` | `PlaceTileTask`, `PlaceSeedBedTask`, `PlantInSeedBedTask` |
| `ItemPickup` | `PickupItemTask` |
| `ItemCraft` | `CraftItemTask` |
| `NPCKill` | `KillNPCTask` |
| `NPCChat` | `TalkToNPCTask` |

## Dispatch path

The event system calls `JobPlayer.OnGameEvent(evt)`. Which client calls it, and when, is decided outside the supplied source.

```mermaid
sequenceDiagram
    participant ES as Event system
    participant JP as JobPlayer
    participant J as Job (Active)
    participant T as JobTask
    ES->>JP: OnGameEvent(evt)
    loop each Active job (snapshot)
        JP->>J: Handle(evt)
        J->>J: OnEvent(evt)
        loop each task in current stage
            J->>T: IsCompleted? Matches(evt)?
            T-->>J: CreditFor(evt)
            J->>J: UpdateProgress(i, amount, evt)
            J->>J: OnTaskAdvanced, then AdvanceSet or Complete
        end
    end
    JP->>JP: InvalidateUnlocks()
```

1. `OnGameEvent` iterates a **snapshot** of the job list, because a job completing mid-dispatch can add or retire others. Only `Active` jobs handle the event.
2. `Job.Handle` runs the job's `OnEvent` first, then offers the event to each unfinished task of the **current stage only**.
3. A task that is not completed and whose `Matches` returns true is credited through `UpdateProgress(i, task.CreditFor(evt), evt)`.
4. After all jobs, the unlock rules are marked dirty ([Job Unlock Conditions](Job-Unlock-Conditions)), because anything at all may have moved a condition.

`Handle` returns `true` if any task took credit.

## Ordering guarantees

| Guarantee | Why it matters |
| --- | --- |
| `OnEvent` runs **before** any task is credited | A job can still see its state as it was before this event, enabling "you already showed me that room" |
| `OnTaskAdvanced` runs **before** the stage turns over | `taskIndex` still addresses the stage the task was in |
| The stage index is snapshotted for the pass | Crediting a task that finishes the stage does not credit the stage it just left |
| Finished tasks are skipped for positive credit | A completed task only accepts negative progress, which re-opens it |

## Three channels of progress

| Channel | Mechanism | Example |
| --- | --- | --- |
| Event credit | `Matches` then `CreditFor` | Breaking a tile |
| Polling | `JobTask.Poll(context)` each tick, applied as progress, may be negative | Gathering mirrors the inventory |
| Hand-in | `Job.TryHandIn()` credits the `HandInTask` once | Giving items to the provider |

Polling runs from `Job.Update` each tick, but only does anything for `Active` jobs, and only the *current stage's* tasks are polled. Because a poll can finish a stage, `PollTasks` uses the same stage-index snapshot as `Handle`.

## Event credit values

`CreditFor` decides how much one event is worth. The default is the event's `Amount` with a floor of 1, so picking up a stack of ten counts as ten. `KillNPCTask` and `TalkToNPCTask` override it to always return 1.

## Where jobs call into the event system

| Call | Purpose |
| --- | --- |
| `EventSystem.CreateJob(id)` | Builds a job instance for `GetOrCreateJob`; `null` for an unknown id |
| `EventSystem.TryGetJobInfo(id, out info)` | Looks up job info (such as `NameKey`) by id, used for marked-item tooltips |
| `EventNPC.InvalidateJobCache()` | Refreshes the NPC-side cache of job offers after a start, unlock, lock or completion |
| `WorldNPC.HasActiveJob` | Set on the provider when a job starts |

## Writing event-driven tasks

Keep matching inside the task. For a one-off, `PredicateTask` avoids a new type:

```csharp
new PredicateTask("MyJob.Tasks.Set0.obj0",
    evt => evt.Type == GameEventType.TileBreak && evt.TileType == TileID.Pots, count: 5)
```

Prefer a named subclass when the same shape appears twice.

`Matches` receives only the event, not the owning player. If a check needs the player (zone, inventory), either read it in `Poll` using the `JobContext`, or put the logic in the job's `OnEvent`, which has `Context`. Do not reach for `Main.LocalPlayer` ([Job Context](Job-Context)).
