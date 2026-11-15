> **Scope:** reserving an item for a job, what a marked item can no longer do, how marks persist and sync, and how they look.
> **Not covered here:** job hand-in and `GatherItemTask` ([Job Tasks](Job-Tasks)).
> **Source:** `MarkedItem.cs`

## What it does

A marked item stays in the player's hands but cannot be spent, worn, fired, sold, researched, reforged, trashed or stored until the job releases it. The mark records **which job** reserved it, so two jobs wanting the same item each recover only their own stacks.

Jobs reach it through `JobContext`:

```csharp
Context.Mark(item, JobID.SomeJob);        // reserve
Context.RevokeMarked(JobID.SomeJob);      // take back everything reserved for that job
```

None of the job files in the current source set call `Mark`; it is available for jobs that hand the player a quest item.

## Marking and unmarking

| Call | Effect |
| --- | --- |
| `MarkedItem.MarkFor(item, jobId)` | Records the original `value` and `rare` (only if not already marked), stores the job id, sets `value` to 0 and `rare` to Quest |
| `MarkedItem.Unmark(item)` | Restores the recorded `value` and `rare`, clears the mark |
| `IsMarkedForJob(item)` | Marked by any job |
| `IsMarkedFor(item, jobId)` | Marked by that specific job |
| `MarkedJobId(item)` | The job id, or `JobID.None`. Null-tolerant, since it is reached from a detour on vanilla slot code. |

The original value and rarity are remembered so unmarking never leaves an item permanently worthless. `MarkedItem` is a `GlobalItem` with per-entity instances, attached to every item.

## What is blocked, and where

| Exit | Mechanism |
| --- | --- |
| Using the item | `CanUseItem` returns false |
| Chosen as ammo / consumed as ammo | `CanBeChosenAsAmmo` returns false; `CanBeConsumedAsAmmo` returns false. Both test the *ammo* argument, since the instance running the hook may belong to the weapon. |
| Equipping as an accessory | `CanEquipAccessory` returns false |
| Research | `CanResearch` returns false |
| Reforging | `CanReforge` returns false |
| Selling | `MarkedItemPlayer.CanSellItem` returns false |
| Stacking | `CanStack` / `CanStackInWorld`: marked stacks merge only with stacks marked by the **same** job |
| Splitting a stack | `Clone` copies the mark, so half a delivery does not become spendable |
| Storage and equipment slots | A detour on `ItemSlot.PickItemMovementAction` (see below) |

### The slot guard

tModLoader has no "can this item be stored" hook. Every move into a chest, bank, armor slot or trash is decided by `ItemSlot.PickItemMovementAction`, where a return of `-1` means the slot refuses the item. `MarkedItemSlotGuard` detours it and returns `-1` for a marked item in these contexts:

`ChestItem`, `BankItem`, `VoidItem`, `TrashItem`, `EquipArmor`, `EquipArmorVanity`, `EquipAccessory`, `EquipAccessoryVanity`, `EquipDye`, `ShopItem`

Shift-click and quick-stack route through the same call, so one detour covers them. The player's own inventory and hotbar are deliberately **not** guarded: marking restricts what can be done *with* an item, not where it sits in the backpack.

There is intentionally no `CanRightClick` override. tModLoader ORs that hook across globals, so returning false could not veto anything. Jobs should not reserve openable containers.

## Presentation

- A tooltip line (`JobMarked`) names the job via `Jobs.MarkedItem.ForJob`, or `Jobs.MarkedItem.Generic` if the id no longer resolves (a job removed after the save). A second line (`JobMarkedLock`) explains the item is locked.
- The tooltip color is a slow gold pulse, so reserved stacks stand out in a full inventory.
- `PreDrawInInventory` draws a soft gold seal **behind** the icon so the item stays readable.

## Saving and syncing

| Channel | Data |
| --- | --- |
| Save (`SaveData` / `LoadData`) | `jobId`, original `value`, original `rare`, written only when marked |
| Network (`NetSend` / `NetReceive`) | A bool, then the job id only if marked, so unmarked items cost one byte |
