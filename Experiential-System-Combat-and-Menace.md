# Experiential System: Combat and Menace

Back to [Experiential System](Experiential-System). Source: `Combat/ExperientialNPC.cs`, `Combat/StatBoard.cs`.

Kills pay Exp sized by **how dangerous the fight was for this particular player**. That danger is reduced to one dimensionless number: **menace**.

## Menace

```
menace = secondsToKillNpc / secondsToDie
```

- Above 1 the NPC out-paces the player. Below 1 the player out-paces the NPC.
- It is a *ratio*, so it needs no "NPC level". Expert and Master inflate NPC health and damage, which raises menace on its own. Better gear lowers it on its own.
- A boss is not a special category. It is just a very high menace and a larger base fraction.
- Clamped to `[0, MenaceCeiling = 25]` so one-shots and unkillables can't produce infinity.

### Stat boards

| Board | Fields | Source |
|---|---|---|
| `PlayerStatBoard` | `PerHit`, `AttacksPerSecond`, `MaxLife`, `Defense`, `DamageReduction` | Built from the player's best weapon plus stats. Cached per player for 30 ticks (`StatBoardCacheTicks`). |
| `NpcStatBoard` | `MaxLife`, `ContactDamage`, `Defense`, `IsBoss` | Read directly off the live NPC, so difficulty scaling is already baked in. |

`StatBoard.Invalidate(playerIndex)` drops a player's cache when gear changes in a way that should read immediately.

### Scoring the player's weapon

`ScoreBestWeapon` scans the held item and the whole inventory and keeps the weapon with the best sustained DPS ("potential damage").

- Damage uses `GetWeaponDamage`, with expected crit: `hit = damage * (1 + critChance)`.
- Rate is `60 / (useAnimation / attackSpeed)` attacks per second.
- **Summons:** `hit *= max(maxMinions, 1) * SummonUptime (0.75)`, so a summoner holding a whip doesn't read as unarmed.
- Floor: `PlayerDpsFloor = 5`.
- Deliberately shallow: it doesn't model piercing, homing, multi-hit or true melee, so such builds read weaker than they play.

### Damage exchange

**Player to NPC:** per-hit damage minus `npc.Defense * DefenseFactor` (0.5 classic, 0.75 Expert/Master), never below 10% of the raw hit, times attacks per second, minimum 1 DPS.

**NPC to player:** the NPC's *contact damage* minus `player.Defense * DefenseFactor` (same 10% floor), times `(1 - DamageReduction)` (clamped to 0.9), divided by the 1-second hit cadence, minimum 1 DPS.

> Contact damage understates bosses that fight with projectiles. It's used because it is the one damage figure every NPC carries. A projectile-aware estimate would need a per-boss table.

## Menace to award multiplier

`StatBoard.MenaceMultiplier(menace)`:

- **At or below parity (1):** `0.15 + 0.85 * menace^0.75`. A soft falloff, so trivial kills still tick over.
- **Above parity:** `1 + 2.5 * (1 - e^(-(menace - 1) / 1.5))`. A saturating bonus, capped at **3.5x**, so an unwinnable target can't be farmed for unbounded Exp.

| Menace | Multiplier |
|---|---|
| 0 | 0.150 |
| 0.25 | 0.451 |
| 0.5 | 0.655 |
| 1 | 1.000 |
| 1.5 | 1.709 |
| 2 | 2.216 |
| 3.5 | 3.028 |
| 5 | 3.326 |
| 10 | 3.494 |
| 25 | 3.500 |

### Menace tiers (for icons and nameplates)

| Tier | Menace | Reads as |
|---|---|---|
| `Trivial` | below 0.5 | Outclassed. |
| `Even` | 0.5 to 1.5 | A fair trade. |
| `Dangerous` | 1.5 to 3.5 | It's winning, but the fight is takeable. |
| `Overwhelming` | 3.5 and up | It kills you several times over in the time you need to kill it. |

`ExperientialNPC.MenaceFor(npc, player)` and `TierFor(npc, player)` expose these for UI.

## Kill award pipeline

`ExperientialNPC` is a `GlobalNPC` with `InstancePerEntity`.

```mermaid
flowchart TD
    H[Hit by item / projectile] --> D[Track damage per player]
    K[NPC OnKill] --> N{Multiplayer client?}
    N -- yes --> R1[Reset, server does the work]
    N -- no --> S{Skip? or no contributors}
    S -- yes --> R2[Reset]
    S -- no --> F[For each contributing player:<br/>fraction = base x menace x difficulty x share]
    F --> DEL{Server?}
    DEL -- yes --> PKT[SendExperientialGrant to owning client]
    DEL -- no --> AP[Apply locally]
    PKT --> AP2[Client: Apply]
    AP --> G[CombatLedger multiplier, then GrantFraction]
    AP2 --> G
```

**Fraction per player:**

```
fraction = baseFraction * MenaceMultiplier(menace) * DifficultyModifier() * damageShare
baseFraction = boss ? BossKillFraction (0.17) : 1 / KillsPerThreshold (1/40 = 0.025)
```

Then, on the owning client, `Apply` multiplies by the [Combat Ledger](Experiential-System-Combat-Ledger) multiplier and calls `GrantFraction`, which trims to the [allowance](Experiential-System-Earning-Exp#source-allowance).

### Damage attribution

- Each hit's damage is tracked per player index (items, and projectiles via `projectile.owner`).
- Immortal NPCs are ignored.
- **Damage share:** a player who dealt at least **90%** of the total gets full credit (solo and near-solo kills). Otherwise they get `damageDealt / totalDamage`. This stops a stray hit from a passing player docking the one who did the work.
- **Boss fallback:** multi-segment bosses (Eater of Worlds, Destroyer, Brain of Cthulhu) often die on a segment that never took a direct hit. If nobody has damage recorded, the **nearest active, living player** is credited so the award isn't dropped.

### What never pays

`ShouldSkipExperience` rejects: immortal, friendly, critters, statue spawns, town-NPC-like, target dummies, and non-bosses with `value <= 0`. **Bosses bypass the value check** because many boss segments carry a value of 0.

### Difficulty modifier

Deliberately close to 1, because menace already absorbs health and damage scaling. Treat these as intent, not mechanism.

| Condition | Multiplier |
|---|---|
| Creative | 0.75 |
| Expert | 1.05 |
| Master | 1.10 |
| Get Fixed Boi (`getGoodWorld`) | x1.10 |
| Zenith world | x1.15 |

### Boss tuning invariant

`BossKillFraction * (1 + MenaceOverGain)` should stay **just under** `AllowanceFor(Boss)`. At 0.17 that's 0.595 against a 0.60 wall, so the whole menace range stays expressive. Raising it further makes every boss harder than a mild threat pay the identical clamped amount, which is the flattening this model exists to avoid.

## Multiplayer authority

The **server** sizes the raw award (it can see NPC stats and damage attribution) and sends the owning client a *fraction*. The client applies its own ledger and allowance. See [Saving and Multiplayer](Experiential-System-Saving-and-Multiplayer).
