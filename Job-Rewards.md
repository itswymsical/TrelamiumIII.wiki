> **Scope:** `JobReward`, how vanilla and cross-mod rewards are declared and resolved, and when rewards are paid.
> **Not covered here:** the reward-granting helper `RewardBag` (outside the supplied source), Jobber coin payouts ([Jobber Requests](Jobber-Requests)).
> **Source:** `JobReward.cs`, `Job.cs`

## Declaring rewards

A job passes a `List<JobReward>` to its base constructor. There are two constructors:

```csharp
new JobReward(ItemID.GoldCoin, 1);                    // vanilla item type + stack
new JobReward("TrelamiumIII/SeedBedItem_Dirt", 3);    // "ModName/ItemName" + stack
```

Use the string form for mod items, **including this mod's own**. Item types are not assigned yet when jobs are registered, so a string identifier is resolved later instead.

## Resolution

| Member | Behaviour |
| --- | --- |
| `GetItem()` | Returns the reward `Item`. For a string reward, resolves on first call. |
| `IsResolved` | `true` once resolution has been attempted (also set after a failure). |
| `IsValid` | `true` when the item exists and its type is above `ItemID.None`. |

Resolution of a string reward splits on `/`:

- Not exactly two parts: logs an error and gives up.
- Mod not loaded, or item not found: logs a warning and gives up.
- Found: builds `new Item(type, stack)` and logs a debug line.

A failed string reward leaves the item `null`, so callers should check `IsValid` before using `GetItem()`.

## When rewards are paid

`Job.OnJobComplete(giveRewards = true)` calls `RewardBag.Award(Context.Player, this)` and, for the local player, raises a completion notification. Overrides must **call base** to keep both. Pass `giveRewards: false` to complete without paying out.

`JobContext.Grant` hands items to the player, preferring the inventory and dropping only the overflow ([Job Context](Job-Context)).

## Examples in the codebase

| Job | Rewards |
| --- | --- |
| `HerbalForager` | Herb Bag, 3x `SeedBedItem_Dirt`, `BotanistGlove` |
| `BotanyBasics` | Herb Bag, 1 gold coin, 5x `MagnoliaSeedsItem` |
| Jobber slots | Rebuilt per request as coin stacks ([Jobber Requests](Jobber-Requests)) |
