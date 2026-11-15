> **Scope:** the `JobState` machine, the methods that move a job between states, stage progression, hand-in, and the overridable hooks on `Job`.
> **Not covered here:** what individual tasks count ([Job Tasks](Job-Tasks)), unlock rules ([Job Unlock Conditions](Job-Unlock-Conditions)), dialogue and notifications ([Job Experience](Job-Experience)).
> **Source:** `Job.cs`, `JobPlayer.cs`

## States

| State | Meaning |
| --- | --- |
| `Locked` | Exists, but the player cannot see or take it yet. A job with no instance reads as `Locked`. |
| `Available` | Offered. Appears on the provider's board and puts an indicator over their head. |
| `Active` | Taken and underway. |
| `Completed` | Finished and paid out. |

```mermaid
stateDiagram-v2
    [*] --> Locked
    Locked --> Available: UnlockJob (rule met or explicit)
    Available --> Locked: LockJob (revocable rule unmet)
    Available --> Active: StartJob
    Active --> Completed: Complete (all stages done)
    Active --> Available: Reset
    Completed --> Available: Reset
```

`Reset()` (used by `/job reset`) returns *any* state to `Available` at the first stage. Jobber slot jobs additionally have `Release()`, which resets and then forces `Locked` ([Jobber Requests](Jobber-Requests)).

## Transitions

All transitions go through `JobPlayer`, except `Job.Complete()`.

| Method | From | To | Side effects |
| --- | --- | --- | --- |
| `UnlockJob(id)` | `Locked` | `Available` | `OnUnlocked()`; invalidates job cache and unlock rules |
| `LockJob(id)` | `Available` | `Locked` | Invalidates job cache and unlock rules. Never touches an `Active` job. |
| `StartJob(id, provider?)` | `Available` | `Active` | `OnJobStart()`; invalidates caches. On the local client only: marks the provider NPC `HasActiveJob` and raises an accept notification. |
| `CompleteJob(id)` / `Job.Complete()` | `Active` | `Completed` | Only if **every** stage is complete; otherwise nothing changes. Runs `OnJobComplete()`, then invalidates unlock rules. |

`StartJob` finds the provider by searching the world for a matching NPC when none is passed. `GetOrCreateJob(id)` builds the player's instance on first use and returns `null` for an unregistered id.

`CompleteJob` returns `true` only if the job ended up `Completed`. It does not force completion.

## Stages and progress

- A job has a list of `TaskList` stages; `CurrentTaskSet` is the index of the one underway and `CurrentSet` is that stage (or `null` if the index ran off the end).
- Progress is applied through `UpdateProgress(taskIndex, amount, cause = default)`. It is the single place that moves progress, and `AdvanceSet()` is the single place the stage index moves forward.
- `UpdateProgress` returns `true` when progress actually changed, not only when a stage turned over.
- A completed task refuses positive progress but accepts negative progress, which re-opens it.
- Handling is guarded by a snapshot of the stage index so one credit that finishes a stage cannot spill onto the next stage in the same pass.

### Order of events when a task is credited

1. The task's `Advance(amount)` clamps its count between 0 and `RequiredCount`.
2. If it newly completed (positive amount, local player), the task-complete sound plays.
3. `OnTaskAdvanced(task, taskIndex, cause)` fires, while `taskIndex` still addresses the current stage.
4. If the whole stage is complete, `AdvanceSet()` runs: `OnSetAdvanced(previous, new)` for a next stage, otherwise `Complete()`.
5. `Complete()` sets `Completed`, runs `OnJobComplete()` (rewards plus notification), then invalidates unlock rules so jobs gated on this one open.

## Hand-in

A stage can contain one `HandInTask` plus any number of `GatherItemTask`s ([Job Tasks](Job-Tasks)).

- `CanHandIn()` is true when the job is `Active`, the current stage has a `HandInTask`, every *other* task in it is complete, and every `GatherItemTask` in it is still covered by the inventory.
- `TryHandIn()` first polls tasks (gather counts can trail the inventory by a tick), re-checks `CanHandIn`, takes the items of every consuming gather task, then credits the `HandInTask` once. It takes nothing and returns `false` if the check fails.
- The default `GetChatEncounter` plays the hand-in task's `PromptKey` while `CanHandIn` is true ([Job Experience](Job-Experience)).

## Hooks

Override these on a `Job` subclass. Hooks marked **call base** have default behaviour you must keep.

| Hook | When it runs |
| --- | --- |
| `OnUnlocked()` | Each time the job goes on offer, including a returning revoked offer |
| `OnJobStart()` | Once, when the player takes the job on |
| `OnEvent(GameEvent)` | Every event while `Active`, **before** tasks see it |
| `OnTaskAdvanced(task, index, evt)` | After a task took credit; `evt` is `default` for non-event progress |
| `OnSetAdvanced(prev, new)` | When the last task of a stage finishes and a next stage exists |
| `OnJobComplete(giveRewards = true)` | On completion. **Call base** to award rewards and raise the notification. |
| `GetChatEncounter(npc, player)` | Each time the player talks to the provider while `Active` |
| `Update()` | Each tick for `Active` and `Available` jobs. **Call base.** |
| `Reset()` | On `/job reset`. **Call base.** |
| `SaveCustomData` / `LoadCustomData` | Job-level state beyond task progress ([Job Persistence](Job-Persistence)) |

Other overridable members: `UnlockCondition`, `RevokeWhenUnmet`, `IsProvidedBy(npc)`, `ProviderName`, `Description`, `SpeechCooldown`.

## Provider and lookups

- `ProviderNPC` is an NPC *type*. `IsProvidedBy(NPC)` matches by type by default; override it to tie a job to one NPC instance (the Jobber does).
- `JobPlayer` exposes `ActiveJobs()`, `AvailableJobs()`, `GetAllJobs()`, `AvailableJobsFrom(npcType)`, `AvailableJobsFrom(NPC)`, `HasAvailableJobs()`, `NPCHasAvailableJob(npcType)` and `StateOf(id)`.

## Per-tick upkeep

`JobPlayer.PostUpdate` runs, in order: the unlock pass ([Job Unlock Conditions](Job-Unlock-Conditions)), `Update()` on every `Active` or `Available` job, then (local player only) a sidebar refresh ([Job Experience](Job-Experience)). `Job.Update` polls the current stage's tasks and drains queued speech.
