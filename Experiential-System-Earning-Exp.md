Back to [Experiential System](Experiential-System). Source: `ExperientialPlayer.cs`, `ExpSource.cs`.

## Routes into the meter

| Route | Producer | Page |
|---|---|---|
| Killing NPCs and bosses | `ExperientialNPC` | [Combat and Menace](Experiential-System-Combat-and-Menace) |
| Completing act tiers | `ActTrackerPlayer` | [Acts](Experiential-System-Acts) |
| Other sources (tile, item, fish, housing) | Defined as `ExpSource` kinds with allowances | see below |

Every route funnels through one pair of methods on `ExperientialPlayer`.

```csharp
int GrantFraction(float meterFraction, in ExpSource source)   // preferred; fraction of one meter
int Grant(int amount, in ExpSource source)                     // flat amount
```

Both return the Exp **actually granted** after the allowance clamp.

```mermaid
flowchart LR
    A[GrantFraction fraction x Capacity] --> B[Grant amount]
    B --> C[Allowance.Clamp<br/>trim to what source may still pay]
    C --> D{granted > 0?}
    D -- no --> X[return 0]
    D -- yes --> E[Allowance.Record]
    E --> F[Bank: add, popup, ascend]
```

> Every content path must use `Grant` or `GrantFraction`. `GrantUnmetered` exists for debug only, because the allowance is what stops one source carrying a Threshold.

## ExpSource

An `ExpSource` is a `(Kind, Id)` pair identifying *what* paid out, at the granularity the allowance is metered.

```csharp
public readonly record struct ExpSource(ExpSourceKind Kind, int Id)
```

| Factory | Kind | Id |
|---|---|---|
| `ExpSource.Of(npc)` | `Boss` if `npc.boss`, else `Npc` | NPC type |
| `ExpSource.Tile(type)` | `Tile` | Tile type |
| `ExpSource.Item(type)` | `Item` | Item type |
| `ExpSource.Fish(type)` | `Fish` | Item type |
| `ExpSource.Act(actId)` | `Act` | Stable hash of the act's string id |
| `ExpSource.Housing()` | `Housing` | 0 |

**Why a custom hash?** Act ids are strings, and `string.GetHashCode()` is randomised per process. That would scramble saved allowance between sessions, so ids are hashed with **FNV-1a** (`StableHash`), which is stable.

## Source allowance

A hard ceiling on how much of **one Threshold** a single source may supply, as a fraction of that Threshold's meter. It forces variety *inside* a Threshold (familiarity forces it across a whole run).

| Source kind | Allowance (of the meter) |
|---|---|
| `Boss` | 60% |
| `Npc` | 25% |
| `Tile` | 15% |
| `Item` | 15% |
| `Fish` | 20% |
| `Act` | 100% (sanity bound only) |
| `Housing` | 15% |
| `Unknown` | 20% |

Acts get 100% because they are already capped for life at 10 payouts each. A lower per-Threshold cap on top was found to clamp every tier past the sixth to the same number, flattening exactly the rungs the curve exists to make feel big.

### SourceAllowanceLedger

| Method | Purpose |
|---|---|
| `Remaining(source, capacity)` | `capacity * allowanceFraction - alreadyGranted`, floored at 0. |
| `Clamp(source, amount, capacity)` | Trims an award to what's left. Does not record. |
| `Record(source, amount)` | Books the award. |
| `Reset()` | Clears everything. Called on every ascend. |
| `Save` / `Load` | Written as three parallel lists (`Kinds`, `Ids`, `Amounts`). |

The ledger is wiped each ascend, which re-opens every source for the new Threshold and also keeps saved state bounded no matter how long a world runs. A truncated or hand-edited tag costs the player their allowance record, not their save.

## Meter popup

`Bank` calls `ExpPopupSystem.Show(granted)` for the local player. Because every route lands in `Bank`, no caller has to remember to announce itself and no two can announce the same Exp differently.
