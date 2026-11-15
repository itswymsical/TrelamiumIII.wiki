> **Scope:** a practical checklist and example for writing a new job, plus the pitfalls the existing code is built to avoid.
> **Not covered here:** how jobs are discovered and registered at load, which happens in `EventSystem` (outside the supplied source). Confirm that step against `EventSystem` before relying on this page for it.
> **Source:** `Job.cs`, `Jobs.Silvian.cs`, `JobID.cs`

## Checklist

1. **Reserve an ID** in `JobID`. Never reuse an ID, including retired ones. Saves key jobs by ID.
2. **Add localization** under `Jobs.`: `{Name}.Name`, `{Name}.Description`, and one key per task. The Silvian jobs name task keys `{Job}.Tasks.Set{n}.obj{m}`.
3. **Subclass `Job`** with a parameterless constructor that calls `base(...)` with: ID, name key, description key, stages (`List<List<JobTask>>`), rewards, provider NPC type.
4. **Pick tasks** from [Job Tasks](Job-Tasks), or write one.
5. **Decide how it unlocks:** override `UnlockCondition` ([Job Unlock Conditions](Job-Unlock-Conditions)), or leave it `null` and call `UnlockJob` from dialogue or a command.
6. **Add narrative hooks:** `OnJobStart`, `OnSetAdvanced`, `GetChatEncounter`, `OnJobComplete` ([Job Lifecycle](Job-Lifecycle), [Job Experience](Job-Experience)).
7. **Declare rewards** ([Job Rewards](Job-Rewards)).

## Example (illustrative)

`JobID.Example` is a placeholder you would add in step 1.

```csharp
public sealed class ExampleJob : Job
{
    public ExampleJob() : base(
        JobID.Example, "Example.Name", "Example.Description",
        taskList:
        [
            [ new BreakTileTask("Example.Tasks.Set0.obj0", TileID.Copper, 10) ],
            [ new TalkToNPCTask("Example.Tasks.Set1.obj0", NPCID.Guide) ]
        ],
        rewards: [ new JobReward(ItemID.GoldCoin, 1) ],
        providerNPC: NPCID.Guide)
    { }

    public override JobCondition UnlockCondition =>
        JobCondition.AnyBossDowned & !JobCondition.Hardmode;

    public override void OnJobStart() => Context.Play("Example.Greeting", zoomIn: true);

    public override void OnJobComplete(bool giveRewards = true)
    {
        base.OnJobComplete(giveRewards);   // pays rewards and raises the notification
        Context.Play("Example.Complete");
    }
}
```

## Pitfalls

| Do | Because |
| --- | --- |
| Treat task `DescriptionKey`s as stable, unique save keys | Progress is matched by key on load ([Job Persistence](Job-Persistence)) |
| Act through `Context`, never `Main.LocalPlayer` | The job's owner is not necessarily the local player |
| Guard drawing, sound, dialogue and inventory reads with `Context.IsLocal` | Hooks run for every player on this client |
| Keep `UnlockCondition` read-only and free of per-player captures | It is read once off the prototype and re-run at any time |
| Call `base` in `OnJobComplete`, `Reset` and `Update` | They pay rewards, clear state, and drive polling and speech |
| Use `GatherAnyItemTask`'s `Func` or string `JobReward`s for mod items | Mod item types are not assigned when jobs are registered |
| Route progress through `UpdateProgress` | It fires the task, stage and completion hooks; `ForceComplete` is debug-only |
| Treat every key in `LoadCustomData` as optional | Older saves will not have it |
| Use `Speak` for reactive provider lines | It queues and rate-limits; direct `Play` from event handling can land on the wrong thread or frame |

## Worked references

- Single-stage gather and hand-in: `HerbalForager` ([Silvian Jobs](Silvian-Jobs))
- Multi-stage with per-stage chat: `BotanyBasics` ([Silvian Jobs](Silvian-Jobs))
- Instance-bound job with custom save data and overridden provider: `JobberJob` ([Jobber Requests](Jobber-Requests))
