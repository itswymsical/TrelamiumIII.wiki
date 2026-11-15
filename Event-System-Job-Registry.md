# Event System: Job Registry

Back to [Event System](Event-System).

Besides routing events, `EventSystem` is also the **registry for Jobs**. This is historical: jobs are the primary consumer of the bus, so discovery lives next to it. (The Job system itself is documented in its own wiki pages.)

## Auto-registration

On `Load()`, `RegisterJobs()` reflects over `Mod.Code.GetTypes()` for every non-abstract subclass of `Job`:

1. Build **one** instance with `Activator.CreateInstance`.
2. If `instance.ID` is already claimed, log an error and ignore the later class.
3. Store the type in `JobTypes[id]`.
4. Store a lightweight `JobInfo(NameKey, DescriptionKey, ProviderNPC)` in `JobMetadata[id]`.
5. If the job has an `UnlockCondition`, register a `JobUnlockRule(id, condition, RevokeWhenUnmet)` in `JobUnlockRegistry`.

A failure in any one job is caught and logged and does not stop the others. A summary line (`Auto-registered N Jobs`) is logged at the end.

**Why metadata exists:** answering "what is job 2 called?" used to mean constructing a whole `Job` (task lists, reward lists) and discarding it. Unlock rules are kept for the same reason: a gate must be answerable for a job no player has an instance of yet, which is every job before the one that opens it.

## Public API

| Member | Purpose |
|---|---|
| `CreateJob(int jobId)` | A fresh, **unowned** instance, or `null` if unregistered. The caller must give it a `Job.Context` before use. `JobPlayer.GetOrCreateJob` is the normal path. |
| `TryGetJobInfo(int jobId, out JobInfo info)` | Name key, description key and provider NPC, without constructing a job. |
| `IsJobRegistered(int jobId)` | Whether the id exists. |
| `RegisteredJobIds` | All ids, in registration order. |
| `GetAllAvailableJobs(JobPlayer player)` | Shortcut to `player.AvailableJobs()`. Used by the NPC indicator cache. |

## `JobInfo`

```csharp
public readonly record struct JobInfo(string NameKey, string DescriptionKey, int ProviderNPC);
```

## Adding a job

Create a non-abstract subclass of `Job` with a **unique `ID`** and a parameterless constructor. Nothing else is required, and discovery is automatic. A duplicate ID is logged and the second job is ignored.
