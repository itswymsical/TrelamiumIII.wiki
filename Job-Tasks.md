> **Scope:** the `JobTask` model, `TaskList` stages, every built-in task, gathering and hand-in mechanics, and task visibility.
> **Not covered here:** how events reach tasks ([Job Events](Job-Events)), stage progression ([Job Lifecycle](Job-Lifecycle)), the two seed-bed tasks ([Silvian Jobs](Silvian-Jobs)).
> **Source:** `Job.Task.cs`

## The model

A `JobTask` is one line of a job's to-do list. It owns its progress and decides for itself which events count.

| Member | Purpose |
| --- | --- |
| `DescriptionKey` | Localization key under `Jobs.`. Also the **save key** ([Job Persistence](Job-Persistence)). |
| `Description` | Resolved at read time, so a language switch applies immediately. |
| `RequiredCount` / `Count` | Target and current progress. |
| `IsCompleted` | `Count >= RequiredCount`. Derived, never stored. |
| `Matches(GameEvent)` | Abstract. Does this event count toward the task? |
| `CreditFor(GameEvent)` | Value of a matching event. Default: `Math.Max(1, evt.Amount)`. |
| `Poll(JobContext)` | Progress read from the world each tick. Default: `0`. May be negative. |
| `Advance(int)` | Applies progress, clamped to `[0, RequiredCount]`. Returns true when it newly completed. |
| `IsVisible` / `VisibilityCheck` | Whether the UI shows the task ([Job Experience](Job-Experience)). |

Because completion is derived and `Advance` clamps at both ends, taking a delivered item back re-opens the task, and an oversized stack cannot bank credit against a later revoke.

`ForceComplete()` is internal and for debug commands only. Ordinary progress goes through `Job.UpdateProgress` so hooks fire.

## Stages

`TaskList` is one stage: a list of tasks, `IsCompleted` when all are, and `Reset()` clears them. A `Job` is built from `List<List<JobTask>>`, one inner list per stage.

## Built-in tasks

| Task | Constructor | Progress from | Credit per match |
| --- | --- | --- | --- |
| `BreakTileTask` | `key, tileType, count = 1` | `TileBreak` of that tile | Event amount (min 1) |
| `PlaceTileTask` | `key, tileType, count = 1` | `TilePlace` of that tile | Event amount (min 1) |
| `PickupItemTask` | `key, itemType, count = 1` | `ItemPickup` of that item | Event amount (min 1) |
| `CraftItemTask` | `key, itemType, count = 1` | `ItemCraft` of that item | Event amount (min 1) |
| `KillNPCTask` | `key, npcType, count = 1` | `NPCKill` of that NPC | Always 1 |
| `TalkToNPCTask` | `key, npcType` (count 1) | `NPCChat` with that NPC | Always 1 |
| `GatherItemTask` | `key, itemType, count = 1, consume = true` | Polled from inventory | n/a |
| `GatherAnyItemTask` | `key, Func<IReadOnlyList<int>>, count = 1, consume = true` | Polled from inventory | n/a |
| `HandInTask` | `key, promptKey = null` | `Job.TryHandIn` only | 1 |
| `PredicateTask` | `key, Func<GameEvent, bool>, count = 1` | Your predicate | Event amount (min 1) |

`KillNPCTask` and `TalkToNPCTask` pin credit to 1 so a future bulk event cannot clear a "kill 10" task in one go.

**Description formatting.** `PickupItemTask`, `CraftItemTask` and `GatherItemTask` format their localized text with `{0}` = item name and `{1}` = required count. `GatherAnyItemTask` uses the plain text.

Prefer a named subclass over `PredicateTask` when the same shape appears twice. `PredicateTask` is the escape hatch for a one-off.

## Gathering and hand-in

`GatherItemTask` mirrors the owner's inventory instead of listening for events:

- `Held(player)` is the matching count in the inventory, capped at the requirement. Equipped items do not count.
- `Poll` returns `Held - Count` (local player only), so `Count` tracks the inventory. Dropping items makes the poll negative and the task re-opens.
- `Matches` is always `false`.
- `Take(context)` removes the required items through `JobContext.Revoke`. It runs on hand-in when `Consumes` is true. With `consume: false` the items are only checked for, never taken.
- Without a `HandInTask` in the stage, simply holding the items completes the stage.

`GatherAnyItemTask` accepts any mix of the listed item types, counted and taken in list order. It takes a `Func` because mod item types are not assigned yet when jobs are registered; the list resolves on first use.

`HandInTask` never matches an event. Its visibility check shows it only once every other task in its stage is complete. `PromptKey` is the dialogue the provider opens while the hand-in is ready; leave it `null` when the NPC takes the hand-in another way, such as a chat button (the Jobber does, see [Jobber Requests](Jobber-Requests)).

The hand-in sequence itself is documented in [Job Lifecycle](Job-Lifecycle).

## Visibility

`Job` provides helpers to show or hide tasks by `(setIndex, taskIndex)`:

- `SetTaskVisibility(set, task, bool)` hides or shows a task outright.
- `SetTaskVisibilityCondition(set, task, condition)` makes visibility depend on job state at read time (`VisibilityCondition` is `bool (Job job)`).
- `ShowTaskAfterCompletion(set, taskToShow, dependencyTask)` shows a task only once another task in the same stage is done.

`ShouldBeVisible(job)` uses the condition when set, otherwise `IsVisible`.

## Writing a custom task

An illustrative polled task. Poll-based tasks must guard anything that reads local-only state with `IsLocal`.

```csharp
public sealed class StandInJungleTask(string key) : JobTask(key)
{
    public override bool Matches(GameEvent evt) => false; // progress comes from Poll

    public override int Poll(JobContext context)
        => context.IsLocal && context.Player.ZoneJungle && !IsCompleted ? 1 : 0;
}
```

If the task keeps state beyond `Count`, override `SaveData` and `LoadData` (call `base`) and clear it in `OnReset`.
