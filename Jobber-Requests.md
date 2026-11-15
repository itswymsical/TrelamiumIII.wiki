> **Scope:** the Jobber's slot jobs (`JobberJob`), how a request is bound to a slot, `JobberRequest`, the weighted request pools, and payment.
> **Not covered here:** the `Jobber` NPC itself and `JobberPlayer` (outside the supplied source), generic job mechanics ([Job Lifecycle](Job-Lifecycle)).
> **Source:** `JobberJob.cs`, `JobberRequest.cs`

## Overview

The Jobber hands out gathering requests ("bring me N of X for a payment"). Unlike a normal job, a Jobber job is bound to **one Jobber instance** rather than an NPC type. Each player has one job per slot:

| Slot job | ID |
| --- | ---: |
| `JobberSlot1Job` | 5 |
| `JobberSlot2Job` | 6 |

`JobberJob.Slots` lists both IDs. `JobberPlayer` (not supplied) binds and frees the slots.

Each slot job has one stage with two tasks:

| Index | Task | Notes |
| ---: | --- | --- |
| 0 | `JobberGatherTask` | A `GatherItemTask` whose item and count are set per request |
| 1 | `JobberHandInTask` | Taken through the Jobber's chat button, so it has no prompt dialogue |

The job's rewards are empty until a request is bound.

## Binding

| Member | Behaviour |
| --- | --- |
| `Bind(jobber, request)` | Stores the Jobber's id, given name and the world's unique id, then applies the request |
| `Apply(request)` | Sets `Request`, the gather task's `ItemType` and `RequiredCount`, the hand-in's `JobberName`, and replaces `Rewards` with `request.Rewards()` |
| `Release()` | Resets the job, forces `Locked`, clears id, name, world id, request and rewards |
| `Abandon()` | For an active job whose Jobber no longer exists. Shows a localized "Abandoned" message (local client) and calls `Release()`. |

State queries: `JobberId` (0 while free), `JobberName`, `Request`, `IsBound`, `Held`, `Remaining` (`Request.Count - Held`), and `InBoundWorld` (true in the main world the bound Jobber lives in, not inside a subworld, where its absence means it is gone).

Overrides that tie the job to one NPC:

- `IsProvidedBy(npc)` is true only if the job is bound and `npc` is a `Jobber` with the same `JobberId`.
- `ProviderName` is the bound Jobber's name.
- `Description` is `Jobs.Jobber.Requests.{Kind}` formatted with `{0}` = count and `{1}` = item name, once bound.
- `OnJobStart` calls `Claim()` on the Jobber; `OnJobComplete` calls base (payout) then `CompleteRequest()`.
- `JobberJob.ActiveFor(player, jobber)` finds a player's active job from a given Jobber.

Persistence writes `jobber`, `jobberName`, `world` and the request into the job's `Custom` compound ([Job Persistence](Job-Persistence)). Loading is skipped unless a Jobber id and a valid request are present.

## JobberRequest

```csharp
readonly record struct JobberRequest(JobberRequestKind Kind, int ItemType, int Count, int Payment)
```

`Payment` is in copper. `Kind` is one of `MaterialItem`, `ResourceItems`, `Gem`, `Block`, `Accessory`.

| Member | Behaviour |
| --- | --- |
| `ItemName` | Localized item name |
| `Rewards()` | Splits `Payment` into coin stacks, largest first: platinum (1,000,000), gold (10,000), silver (100), copper (1) |
| `Save` / `Load` | Tag form (`reqKind`, `reqItem`, `reqCount`, `reqPay`). `Load` returns `null` without a valid item and clamps count to at least 1. |
| `Write` / `Read` | Network form, with a leading "has value" bool |

## Rolling a request

`JobberRequests.Roll()`:

1. Builds a weighted pick over the kinds that have at least one currently available entry.
2. Picks a random available entry from that kind's pool.
3. Picks a count uniformly in `[min, max]`.
4. Returns a request with `Payment = BasePayment + value * count`.

`BasePayment` is 1,000 copper. Entry `value` is copper per item. Entry conditions are evaluated at roll time, and the request then persists. The source marks all values as **provisional**.

| Kind | Weight |
| --- | ---: |
| `MaterialItem` | 30 |
| `ResourceItems` | 25 |
| `Block` | 20 |
| `Gem` | 17 |
| `Accessory` | 8 |

Worked example: 30 Copper Ore at 30 copper each is 1,000 + 900 = 1,900 copper, paid as 19 silver.

## Pools

Columns: item, count range, copper per item, availability condition.

### MaterialItem

| Item | Count | Value | Available |
| --- | --- | ---: | --- |
| Copper Ore, Tin Ore | 20-35 | 30 | Always |
| Iron Ore, Lead Ore | 15-30 | 50 | Always |
| Silver Ore | 12-25 | 60 | Always |
| Tungsten Ore | 12-25 | 70 | Always |
| Gold Ore | 10-20 | 90 | Always |
| Platinum Ore | 10-20 | 95 | Always |
| Sulfur | 6-20 | 80 | Always |
| Cinnabar | 6-20 | 100 | Always |
| Pure Salt | 7-14 | 50 | Always |
| Potash | 4-10 | 5 | Always |
| Niter | 6-13 | 20 | Always |
| Demonite Ore, Crimtane Ore | 10-20 | 105 | `NPC.downedBoss1` |
| Cobalt Ore, Palladium Ore | 10-20 | 250 | Hardmode |
| Mythril Ore, Orichalcum Ore | 8-16 | 320 | Hardmode |
| Adamantite Ore | 6-12 | 400 | Hardmode |
| Titanium Ore | 6-12 | 420 | Hardmode |

Sulfur, Cinnabar, Pure Salt, Potash and Niter come from `SoluteID` (alchemy reagents).

### ResourceItems

| Item | Count | Value | Available |
| --- | --- | ---: | --- |
| Wood | 40-80 | 10 | Always |
| Clay Block | 30-60 | 6 | Always |
| Slush Block | 30-60 | 2 | Always |
| Silt Block | 65-110 | 2 | Always |
| Rope | 45-95 | 8 | Always |
| Vine Rope | 45-110 | 3 | Always |
| Seashell | 3-12 | 55 | Always |
| Ebonstone Block | 25-50 | 20 | World is not Crimson |
| Crimstone Block | 25-50 | 20 | World is Crimson |
| Pearlstone Block | 25-50 | 100 | Hardmode |

### Gem

| Item | Count | Value | Available |
| --- | --- | ---: | --- |
| Amethyst | 4-8 | 1,300 | Always |
| Topaz | 4-8 | 1,500 | Always |
| Sapphire | 3-6 | 1,800 | Always |
| Emerald | 3-6 | 1,900 | Always |
| Ruby | 2-5 | 2,200 | Always |
| Amber | 2-5 | 2,400 | Always |
| Diamond | 2-4 | 3,000 | Always |
| Crystal Shard | 9-18 | 5,000 | Hardmode |

### Block

| Item | Count | Value |
| --- | --- | ---: |
| Stone Block | 50-100 | 10 |
| Sand, Mud, Snow Block | 40-80 | 5 |
| Clay Block, Ice Block | 30-60 | 3 |
| Marble, Granite | 30-60 | 4 |
| Silt Block, Glass | 20-40 | 5 |
| Obsidian | 15-30 | 10 |

All Block entries are always available.

### Accessory

Always a single item (count 1). Values are chosen so totals land on round coin amounts once `BasePayment` is added.

| Item | Value | Total payment |
| --- | ---: | --- |
| Aglet, Shackle, Climbing Claws, Radar | 9,500 | 1 gold 5 silver |
| Band of Regeneration | 14,500 | 1 gold 55 silver |
| Hermes Boots, Flurry Boots, Sailfish Boots, Cloud in a Bottle | 22,500 | 2 gold 35 silver |
| Anklet of the Wind | 33,500 | 3 gold 45 silver |
| Lucky Horseshoe | 45,500 | 4 gold 65 silver |

Clay Block and Silt Block appear in both the ResourceItems and Block pools with different values and counts.
