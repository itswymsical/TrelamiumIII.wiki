Back to [Experiential System](Experiential-System). Source: `ExperientialConstants.cs`.

Every tunable number lives in one static class. Constants marked **TUNING** are the ones intended to be moved during playtesting.

## Threshold curve

| Constant | Value | Notes |
|---|---|---|
| `MinThreshold` | 0 | Starting Threshold. |
| `MaxThreshold` | 50 | The meter still fills here but stops ascending. |
| `BaseCapacity` | 100 | Meter capacity at Threshold 0. |
| `PeakCapacity` | 500,000 | Capacity at Threshold 50. Doubles as the endgame skill budget. |
| `CarryOverflowOnAscend` | `true` | **TUNING.** Exp past capacity carries into the next Threshold instead of being burned. |
| `CapacityRatio` | about 1.1857 | Derived. Retune the anchors, not this. |

See the [full capacity table](Experiential-System-Exp-and-Thresholds#full-table).

## Skills

| Constant | Value |
|---|---|
| `FirstSkillThreshold` | 5 |
| `SkillGate(required)` | `clamp(max(required, 5), 0, 50)` |

## Award sizing

| Constant | Value | Notes |
|---|---|---|
| `KillsPerThreshold` | 40 | **TUNING.** Dead-even kills to fill an empty meter. Base kill award is `1/40` of a meter. |
| `BossKillFraction` | 0.17 | **TUNING.** Keep `0.17 * 3.5 = 0.595` just under the boss allowance (0.60). |
| `FirstEncounterBonus` | 2.5 | **TUNING.** First kill of any NPC type. |

## Menace

| Constant | Value | Notes |
|---|---|---|
| `MenaceParity` | 1 | Dead-even trade. |
| `MenaceCeiling` | 25 | Clamp on the raw ratio. |
| `MenaceFloorMultiplier` | 0.15 | Award against something utterly outclassed. Never zero. |
| `MenaceUnderShape` | 0.75 | Below parity the penalty bites later. |
| `MenaceOverGain` | 2.5 | Max bonus above parity (3.5x overall). |
| `MenaceOverScale` | 1.5 | How fast the bonus saturates. |
| `MenaceTrivialBelow` / `EvenBelow` / `DangerousBelow` | 0.5 / 1.5 / 3.5 | Tier boundaries. |

## Stat board

| Constant | Value |
|---|---|
| `PlayerHitCadenceSeconds` | 1 |
| `DefenseFactor` | 0.75 in Expert/Master, else 0.5 |
| `MinimumHitFraction` | 0.1 |
| `MinimumDps` | 1 |
| `SummonUptime` | 0.75 |
| `PlayerDpsFloor` | 5 |
| `StatBoardCacheTicks` | 30 |

## Combat ledger

| Constant | Value |
|---|---|
| `FamiliarityFloor` | 0.08 |
| `FamiliarityScale` | 30 kills |
| `GrudgeMax` | 1.5 (so up to 2.5x) |
| `GrudgeScale` | 2.5 deaths |
| `GrudgeSpentPerKill` | 1 |

## Source allowance

| Kind | Fraction |
|---|---|
| Boss | 0.60 |
| Npc | 0.25 |
| Tile | 0.15 |
| Item | 0.15 |
| Fish | 0.20 |
| Act | 1.00 |
| Housing | 0.15 |
| Unknown | 0.20 |

## Act tiers

| Constant | Value | Notes |
|---|---|---|
| `ActPayoutTiers` | 10 | Lifetime payouts per act. |
| `ActPayoutFirstTier` | 0.02 | **TUNING.** |
| `ActPayoutFinalTier` | 0.60 | **TUNING.** |
| `ActPayoutCurvature` | -0.25 | **TUNING.** Positive = low then spike; 0 = linear; negative = front-loaded. A true exponential puts tier 3 at 7 to 10%, missing the authored 16%. |
| `GroupActMultiplier` | 1.25 | |
| `GroupCoverageFloor` | 0.5 | Set to 1 to disable coverage scaling. |
| `HardmodeFloorTierIndex` | 2 | |

## Difficulty

| Mode | Multiplier |
|---|---|
| Creative | 0.75 |
| Classic | 1.00 |
| Expert | 1.05 |
| Master | 1.10 |
| `getGoodWorld` | x1.10 |
| `zenithWorld` | x1.15 |

## Worked examples

**Standard kill, first time, even matchup (menace 1, Classic):**
`0.025 * 1.0 * 1.0 * 1.0 = 2.5%` of a meter, then x2.5 first encounter, so **6.25%** (if under the NPC allowance of 25%).

**Same enemy, 30 kills in:**
familiarity 0.418, no first-encounter bonus, so `0.025 * 0.418` is about **1.0%**.

**Trivial kill (menace 0.25), 100 kills in:**
`0.025 * 0.451 * 0.113` is about **0.13%**, a trickle by design.

**Boss, menace 3.5, first kill:**
`0.17 * 3.03 = 51.5%`, x2.5 first encounter would be 129%, so the **60% boss allowance** clamps it.
