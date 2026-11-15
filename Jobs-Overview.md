> **Scope:** what the Jobs system is, how its parts fit together, and which page documents each part.
> **Not covered here:** component detail (follow the links) and the content of individual jobs.
> **Source:** `TrelamiumIII.Core.Jobs`, `TrelamiumIII.Content.Jobs`, `TrelamiumIII.Content.NPCs.WorldNPCs.Jobbers`

## What a job is

A **job** is a quest handed out by an NPC (its *provider*). It is an ordered chain of **stages**. Each stage is a set of **tasks** that must all finish before the next stage begins. A job also carries a list of **rewards**.

Every player owns their own instance of each job, with its own state and progress. Job state is saved per player and evaluated per client.

## Design in brief

- **Tasks decide what counts.** A task answers "is this event for me?" itself. The job never contains a routing ladder.
- **The job is the narrative layer.** Job overrides react to progress: what the provider says, what changes between stages.
- **Progress is derived.** A task is complete when `Count >= RequiredCount`, so progress can go *down* (a delivered item taken back, an item dropped) and the task genuinely re-opens.
- **Unlocking is declarative.** Jobs expose a composable `JobCondition`; the system re-reads every rule whenever something may have changed.
- **Jobs act through a context.** `JobContext` names the owning player explicitly, so a job can never act on the wrong player.

## How it fits together

```mermaid
flowchart TD
    GE["Game events (Core.Events)"] --> JP["JobPlayer.OnGameEvent"]
    JP --> J["Job.Handle (active jobs only)"]
    J --> T["JobTask.Matches / CreditFor"]
    T --> U["Job.UpdateProgress"]
    U --> S{"Stage complete?"}
    S -- "more stages" --> A["AdvanceSet / OnSetAdvanced"]
    S -- "last stage" --> C["Complete / OnJobComplete"]
    C --> R["Rewards + notification"]
    JP --> UL["Unlock re-evaluation"]
    UL --> REG["JobUnlockRegistry rules"]
```

## Where to look

| Topic | Page |
| --- | --- |
| Job states, transitions, stages, hooks, hand-in | [Job Lifecycle](Job-Lifecycle) |
| `JobTask`, `TaskList`, built-in tasks, gathering | [Job Tasks](Job-Tasks) |
| `JobCondition`, unlock rules, story flags | [Job Unlock Conditions](Job-Unlock-Conditions) |
| `JobReward` and payout | [Job Rewards](Job-Rewards) |
| Save/load format, legacy migration | [Job Persistence](Job-Persistence) |
| `JobContext`, `JobUtils` | [Job Context](Job-Context) |
| Reserving items for a job | [Marked Items](Marked-Items) |
| How game events reach jobs | [Job Events](Job-Events) |
| Dialogue, notifications, sidebar, rich text | [Job Experience](Job-Experience) |
| Jobber slot jobs and request pools | [Jobber Requests](Jobber-Requests) |
| Silvian's jobs and seed-bed tasks | [Silvian Jobs](Silvian-Jobs) |
| Writing a new job | [Authoring Jobs](Authoring-Jobs) |

## Job IDs

IDs are stored in saves, so they are **never reused**. ID 2 was `GoldMine` and stays retired.

| ID | Constant | Documented here |
| ---: | --- | --- |
| 0 | `None` | n/a |
| 1 | `HomeForager` | No (source not supplied) |
| 2 | *(retired)* | n/a |
| 3 | `HerbalForager` | [Silvian Jobs](Silvian-Jobs) |
| 4 | `BotanyBasics` | [Silvian Jobs](Silvian-Jobs) |
| 5 | `JobberSlot1` | [Jobber Requests](Jobber-Requests) |
| 6 | `JobberSlot2` | [Jobber Requests](Jobber-Requests) |
| 7 | `CrossingOver` | No (source not supplied) |
| 8 | `ExplosiveArchitecture` | No (source not supplied) |
| 9 | `MycologyHunt` | No (source not supplied) |
| 10 | `SporeSurvey` | No (source not supplied) |
| 11 | `Townhome` | No (source not supplied) |
| 12 | `CopperStandard` | No (source not supplied) |

`JobID.cs` also holds two commented-out placeholders for planned jobs (`GuideKingSlimeI`, `MerchantEyeOfCthulhuI`).

## Source file map

| File | Contents |
| --- | --- |
| `Job.cs` | `JobState`, abstract `Job` (state, hooks, progress, hand-in, speech) |
| `Job.Task.cs` | `JobTask`, `TaskList`, built-in tasks |
| `JobPlayer.cs` | Per-player job list, transitions, event dispatch, save/load, sidebar upkeep |
| `JobPlayer.Unlocks.cs` | Story flags and the unlock evaluation pass |
| `JobCondition.cs` | Composable unlock conditions |
| `JobUnlockRegistry.cs` | `JobUnlockRule` and the rule list |
| `JobContext.cs` | The owner-scoped API a job acts through |
| `JobUtils.cs` | Inventory removal and the red "-N item" popup |
| `JobReward.cs` | Vanilla and cross-mod rewards |
| `MarkedItem.cs` | Item reservation (`GlobalItem`, slot guard, sell guard) |
| `JobTextParser.cs` | Markup for animated description text |
| `JobID.cs` | ID constants |
| `Jobs.Silvian.cs` | `HerbalForager`, `BotanyBasics`, two seed-bed tasks |
| `JobberJob.cs`, `JobberRequest.cs` | Jobber slot jobs and request pools |
