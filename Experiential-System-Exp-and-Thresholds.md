Back to [Experiential System](Experiential-System). Source: `ExperientialPlayer.cs`, `ExperientialConstants.cs`.

## The meter

`ExperientialPlayer` (a `ModPlayer`) owns the two numbers the whole system turns on:

| Property | Description |
|---|---|
| `Exp` | Exp currently in the meter. Spendable, and consumed by crossing a Threshold. |
| `Threshold` | Highest Threshold reached. **Monotonic**: spending never gives it back. |
| `Capacity` | Exp the meter holds at the current Threshold. |
| `MeterFill` | `Exp / Capacity`, clamped 0 to 1, for the UI. |
| `AtMaxThreshold` | True at Threshold 50. |
| `Allowance` | The per-Threshold [source allowance ledger](Experiential-System-Earning-Exp#source-allowance). |
| `OnThresholdGained` | Event raised on the owning client with the new Threshold. |

The meter is both a **wallet** and a **gate**. Exp accumulates in it; when it fills, the Threshold rises permanently and the meter empties into a larger capacity.

## Ascending

`Bank(granted)` is the *only* place the meter moves upward, so nothing can add Exp without the popup and the Threshold check.

```mermaid
flowchart TD
    A[Bank granted Exp] --> B[Exp += granted]
    B --> C[Show Exp popup<br/>local player only]
    C --> D{Not at max<br/>and Exp >= Capacity?}
    D -- yes --> E[Ascend]
    E --> D
    D -- no --> F{At max<br/>and Exp > Capacity?}
    F -- yes --> G[Clamp Exp to Capacity]
    F -- no --> H[Done]
    G --> H
```

`Ascend()`:

1. Reads the capacity being crossed **before** the Threshold moves (the old meter is what is spent).
2. `Exp = CarryOverflowOnAscend ? Exp - spent : 0`. Overflow carries into the next Threshold by default, so one big award never feels wasted.
3. `Threshold++`.
4. `Allowance.Reset()`. Every source's budget re-opens.
5. Raises `OnThresholdGained`.
6. Plays the [Threshold burst](Experiential-System-Feedback-Effects). There is deliberately no panel or banner: crossing a Threshold is meant to be *felt and then asked about*, not read.

The `while` loop means a large award can cross several Thresholds in one go.

At **max Threshold** the meter stops being a gate and becomes a pure skill budget. It keeps filling but is capped at `Capacity` (500,000).

## Spending and refunds

| Method | Behavior |
|---|---|
| `CanAfford(amount)` | `amount >= 0 && Exp >= amount`. |
| `TrySpend(amount)` | Deducts from the live meter. **Threshold is untouched**, so the player may hold a Threshold their current Exp wouldn't re-earn. That is the intended feel. |
| `Refund(amount)` | Returns Exp on a respec, **capped at free room in the meter**. Refunding into a nearly full meter wastes the overflow, so un-picking skills can never grant a free Threshold. |
| `GrantUnmetered(amount)` | Debug only. Bypasses the allowance. |

## The capacity curve

Capacity grows exponentially between two authored anchors:

```
Capacity(t) = BaseCapacity * ratio ^ t        ratio = (PeakCapacity / BaseCapacity) ^ (1 / MaxThreshold)
```

| Anchor | Value |
|---|---|
| `MinThreshold` | 0 |
| `MaxThreshold` | 50 |
| `BaseCapacity` | 100 |
| `PeakCapacity` | 500,000 |
| Ratio | about 1.1857 per Threshold |

Values are rounded to a coarse grid so they read as hand-authored (100, 120, 140, 165 rather than 100, 118.6, 140.6, 166.7): step 1 below 100, 5 below 1,000, 50 below 10,000, 500 above. Both anchors are then pinned exactly. **To retune, change the anchors, not the ratio.** `Capacity(t)` clamps out-of-range inputs instead of throwing.

`TotalExpToMaxThreshold` is the sum of capacities for Thresholds 0 to 49: **2,692,010 Exp**. The final Threshold's capacity is a wallet, not a gate, so it isn't counted.

### Full table

| T | Capacity | T | Capacity | T | Capacity | T | Capacity |
|---|---|---|---|---|---|---|---|
| 0 | 100 | 13 | 915 | 26 | 8,400 | 39 | 77,000 |
| 1 | 120 | 14 | 1,100 | 27 | 9,950 | 40 | 91,000 |
| 2 | 140 | 15 | 1,300 | 28 | 12,000 | 41 | 108,000 |
| 3 | 165 | 16 | 1,550 | 29 | 14,000 | 42 | 128,000 |
| 4 | 200 | 17 | 1,800 | 30 | 16,500 | 43 | 151,500 |
| 5 | 235 | 18 | 2,150 | 31 | 19,500 | 44 | 180,000 |
| 6 | 280 | 19 | 2,550 | 32 | 23,500 | 45 | 213,500 |
| 7 | 330 | 20 | 3,000 | 33 | 27,500 | 46 | 253,000 |
| 8 | 390 | 21 | 3,600 | 34 | 33,000 | 47 | 300,000 |
| 9 | 465 | 22 | 4,250 | 35 | 39,000 | 48 | 355,500 |
| 10 | 550 | 23 | 5,050 | 36 | 46,000 | 49 | 421,500 |
| 11 | 650 | 24 | 5,950 | 37 | 54,500 | 50 | 500,000 |
| 12 | 770 | 25 | 7,050 | 38 | 64,500 | | |

`ExperientialConstants.CapacityTable` exposes the whole array for tooling and debug commands.

## Why awards are fractions

Awards travel as a **fraction of one meter**, not as a raw Exp number. A fraction is Threshold-independent, so the server can size an award without knowing the recipient's Threshold, and it stays correct if the player ascends between the kill and the packet arriving. The receiving client multiplies by its own `Capacity` in `GrantFraction`.
