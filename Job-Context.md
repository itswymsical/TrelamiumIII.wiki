> **Scope:** `JobContext`, the owner-scoped API a job acts through, and the `JobUtils` helpers behind it.
> **Not covered here:** what marking an item does ([Marked Items](Marked-Items)), dialogue content ([Job Experience](Job-Experience)).
> **Source:** `JobContext.cs`, `JobUtils.cs`

## Why it exists

Jobs used to reach for `Main.LocalPlayer`, even inside `UpdateProgress`, which runs while iterating a *specific* player's jobs. That is only right in single player on the local client. `JobContext` names the owner explicitly, so a job physically cannot act on the wrong player.

`JobPlayer.GetOrCreateJob` assigns `Job.Context` when it creates the job, so it is never `null` on a job in the player's list.

## API

| Member | Description |
| --- | --- |
| `Player` | The owning player |
| `Jobs` | The owning `JobPlayer` |
| `IsLocal` | `true` when this player belongs to this client and it is not a dedicated server |
| `Grant(Item)` | Hands over an item, preferring the inventory and dropping only the overflow |
| `Grant(int itemType, int stack = 1)` | Same, for a type; ignores non-positive stacks and `ItemID.None` |
| `Revoke(int itemType, int amount = 1)` | Takes items back and returns how many were actually there |
| `RevokeMarked(int jobId)` | Takes back everything marked for that job; returns the count |
| `Mark(Item, int jobId)` | Reserves an item for the job ([Marked Items](Marked-Items)) |
| `Play(key, zoomIn, letterbox, music)` | Opens a dialogue line on the local client; returns `false` otherwise |

Granted items use an `EntitySource_Misc("Job")` source.

`Revoke` can return less than asked. A job that revokes fewer items than it requested should treat the shortfall as the player having spent them.

### `IsLocal` rule

Anything that draws, plays a sound, opens dialogue or reads inventory directly must check `IsLocal`. `Play` already does. Poll-based tasks and `GatherItemTask.Poll` do the same, because inventories of remote players are not known on this client.

## JobUtils

Static helpers that `JobContext` calls, so the owner stays explicit.

| Method | Behaviour |
| --- | --- |
| `TakePlayerItems(player, itemType, amount)` | Removes up to `amount` from `player.inventory`, turning emptied stacks to air. Returns the count taken and reports the loss. |
| `TakeMarkedJobItems(player, jobId)` | Unmarks and removes every stack marked for that job. Returns the total. Scoped to one job so two jobs asking for the same item each recover their own stacks. |
| `ReportLoss(player, itemType, amount)` | Red floating text `-N Item Name` for 90 frames, plus the grab sound. Local player only. |

`TakePlayerItems` removes by item type from the inventory array and does not look at marks. It does not touch banks, chests or equipment.
