Back to [Experiential System](Experiential-System). Source: `Skills/Skill.cs`, `SkillRegistry.cs`, `SkillPlayer.cs`.

A **Skill** is a permanent, purchasable change to how some piece of content behaves: a pickaxe that mines differently, bullets that interact with tiles, an accessory effect made intrinsic.

## Two gates

| Gate | Question it answers | Spent? |
|---|---|---|
| **Threshold** (`UnlockThreshold`) | How far into the world must you be before this skill exists for you? | No. Never re-checked once unlocked. |
| **Cost** (Exp) | What are you willing to postpone? | Yes, out of the live meter. |

*Engagement buys the right to buff, and buffing costs progress.*

## Defining a skill

Subclass `Skill` (parameterless constructor for auto-discovery) or yield skills from an `ISkillProvider` for families that differ only by data.

| Member | Default | Notes |
|---|---|---|
| `ID` | required | Stable id (`skill.<name>`). **Saved to disk.** Renaming orphans a player's unlock. |
| `Name`, `Description` | localized | Under `Mods.TrelamiumIII.SkillLang.<id without "skill.">`; missing keys are stubbed, not silently shown as the id. |
| `RequiredThreshold` | required | The Threshold the skill is *authored* at. |
| `UnlockThreshold` | derived | `Clamp(max(RequiredThreshold, FirstSkillThreshold=5), 0, 50)`. Below 5, `RequiredThreshold` only orders skills within the opening band. |
| `Group` | `Unaligned` | `Movement`, `Construction`, `Excavation`, `Ballistics`, `Alchemy`, `Husbandry`, `Communion`. UI grouping and branch-wide respec rules. |
| `ParentID` | null | Makes this a child of another skill. |
| `ExclusiveWithSiblings` | false | Buying this drops any held sibling, so the parent's children are a single choice. |
| `Space` | null | Position in tree space (origin at centre, 1 unit per node spacing). Null auto-places on the ring owned by `UnlockThreshold`. |
| `CostFraction` | 0.4 | Price as a fraction of the meter **at `UnlockThreshold`**. |
| `Cost` | `round(Capacity(UnlockThreshold) * CostFraction)` | Override only for a skill needing a flat number. |
| `RefundRate` | 0.75 | Below 1 so respeccing is a real decision. |
| `RefundValue` | `round(Cost * RefundRate)` | |
| `IsAvailableTo(player)` | true | Extra gate (downed boss, visited biome). Return false to leave it visible but unbuyable. |
| `OnUnlock` / `OnRefund` | no-op | One-shot changes only. |
| `Apply(player)` | no-op | Ongoing effects, called **every tick** while held. |

> **Author cost with `CostFraction`, not a literal.** A fixed price is unaffordable at low Thresholds and free at high ones. A fraction is worth the same thing everywhere on the curve. At Threshold 5 (capacity 235) the default 0.4 costs 94 Exp; at Threshold 20 (capacity 3,000) it costs 1,200.

### Why `Apply` runs every tick

`SkillPlayer.ResetEffects` re-applies every held skill from scratch each tick, the same way vanilla rebuilds accessory effects. A respec takes effect immediately with no bookkeeping: removing the skill id from the set is all it takes to drop its effect. Nothing a skill does should outlive the tick unless `OnUnlock` made it permanent.

## The skill tree

- Skills with a `ParentID` are drawn around their parent and need it held.
- Refunding a parent **cascades**: its held children are refunded first.
- The tree is **one level deep**. A child whose parent is missing, or is itself a child, is dropped at load with an error.
- Authoring a child at its parent's Threshold is expected. A mismatch logs a warning.

## Buying

`SkillPlayer.CanUnlock(skill)` returns a `SkillPurchaseResult`, checked in this order:

| Result | Meaning |
|---|---|
| `UnknownSkill` | Null or unregistered. |
| `AlreadyOwned` | |
| `ThresholdTooLow` | `Threshold < UnlockThreshold`. |
| `MissingParent` | Parent not held. |
| `Unavailable` | `IsAvailableTo` returned false. |
| `CannotAfford` | Meter below `Cost`. |
| `Success` | |

`TryUnlock(skill)` re-runs the check, spends through `ExperientialPlayer.TrySpend`, refunds any held siblings if `ExclusiveWithSiblings`, adds the id, then calls `OnUnlock`.

## Refunding

- `Refund(skill)` removes the skill, recursively refunds children, calls `OnRefund`, and returns `RefundValue` to the meter **capped by free room in the meter**. Returns the Exp that actually landed.
- `RefundAll()` refunds everything held.
- Because the meter caps what comes back, a full respec at high Threshold will usually **lose some of the total**. Worth surfacing in the UI before the player confirms.
- `TotalRefundValue` gives the pre-clamp total.

## Queries

`Has(id)`, `Has(skill)`, `Has<T>()` (for one-off skills, by class), `Unlocked`, `UnlockedSkills`.

## SkillRegistry

A `ModSystem` that discovers, validates and indexes every skill at load.

**Validation** (errors drop the skill; nothing throws):

| Condition | Outcome |
|---|---|
| No `ID` | Dropped. |
| Duplicate `ID` | Later one dropped (ids are save keys). |
| `RequiredThreshold` above 50 | Dropped. `SkillGate` would clamp it to 50, making it buyable at max instead of never. |
| `Cost < 0` | Dropped. |
| `Cost` above the meter at its unlock Threshold | **Warning**: it can't be bought on the Threshold that opens it. |

**Ordering:** by `UnlockThreshold`, then `Group`, then `Cost`, then `ID` (ordinal), so the list is stable between loads even though reflection promises no type order. The ladder the player climbs and the order the UI lists are the same thing.

**Lookups:**

| Method | Returns |
|---|---|
| `Get(id)` | A skill by id. |
| `Get<T>()` | The shared instance of a one-off skill. For provider families only the **first** is reachable by type, so tell members apart by id. |
| `ChildrenOf(id)`, `InGroup(group)`, `AtThreshold(t)` | Indexed lists. |
| `UnlockableAt(t)` | Skills whose gate has opened, affordable or not. |
| `Bands`, `NextBandAfter(t)` | Thresholds that open at least one skill; next such Threshold, or -1. |

## Persistence and sync

See [Saving and Multiplayer](Experiential-System-Saving-and-Multiplayer).
