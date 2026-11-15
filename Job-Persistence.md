> **Scope:** the on-disk save format for a player's jobs, how tasks are matched on load, legacy-save migration, and what is saved elsewhere.
> **Not covered here:** item marks on disk ([Marked Items](Marked-Items)), Jobber request tags ([Jobber Requests](Jobber-Requests)).
> **Source:** `JobPlayer.cs`, `JobPlayer.Unlocks.cs`, `Job.Task.cs`

## Format

`JobPlayer.SaveData` writes two top-level keys:

| Key | Contents |
| --- | --- |
| `Jobs` | A list with one compound per job instance |
| `Flags` | Story flags as a list of strings ([Job Unlock Conditions](Job-Unlock-Conditions)) |

Each job compound:

| Key | Contents |
| --- | --- |
| `ID` | The job ID |
| `State` | `JobState` as an int |
| `Set` | `CurrentTaskSet` |
| `Tasks` | A list of stages, each `{ tasks: [ { key, ...task data } ] }` |
| `Custom` | Whatever the job's `SaveCustomData` wrote |

Only job instances that exist are saved. A job nobody unlocked has no instance and no entry.

## Loading

`LoadData` clears the list, loads flags, then for each saved entry:

1. `GetOrCreateJob(ID)`. An id nothing is registered under is skipped, which is why retired ids are safe to leave in old saves.
2. Reads the state (see migration below).
3. Restores `CurrentTaskSet`, clamped to the valid range.
4. Restores task progress.
5. Calls `LoadCustomData` with the `Custom` compound, or an empty one. Treat every key as optional: saves made before a job stored anything have none.

## Tasks are keyed, not positional

Tasks are stored per stage and matched by their **`DescriptionKey`**, not by index. Inserting a task into a stage therefore does not shift everyone's progress.

Consequences for authors:

- Treat a task's key as a stable save key. Renaming it drops its saved progress.
- Keep keys unique within a stage. A load takes the first saved task with a matching key.
- `JobTask.SaveData` writes `count`; `LoadData` clamps it to `[0, RequiredCount]`. Subclasses with more state override both and call `base`.

## Legacy migration

Old saves used two enums, `Progress {Inactive, Ongoing, Completed}` and `Status {Locked, Unlocked, Completed}`. When `State` is absent, `ReadState` maps them. `Progress` wins where they disagree, because the old dispatcher consulted it and it reflects what the player was experiencing.

| Legacy value | Result |
| --- | --- |
| `Progress` = Ongoing (1) | `Active` |
| `Progress` = Completed (2) | `Completed` |
| Otherwise `Status` = Unlocked (1) | `Available` |
| Otherwise `Status` = Completed (2) | `Completed` |
| Anything else | `Locked` |

Old saves also nested tasks under `Objs` with a resolved `Desc` and `Count`. These are matched by comparing `Desc` against each task's current resolved `Description`, then loaded through `LoadData`.

## Saved elsewhere

| Data | Where |
| --- | --- |
| Marked-item state | On each item: `jobId`, original `value` and `rare` ([Marked Items](Marked-Items)) |
| Jobber slot binding | The job's `Custom` compound: jobber id, name, world id, request ([Jobber Requests](Jobber-Requests)) |
