# Experiential System: Combat Ledger

Back to [Experiential System](Experiential-System). Source: `Combat/CombatLedger.cs`.

`CombatLedger` (a `ModPlayer`) is the player's **history with each NPC type**: kills of it, and deaths to it. Two exponential curves come out of that history and multiply every NPC award.

## Familiarity: diminishing returns

```
Familiarity(kills) = 0.08 + 0.92 * e^(-kills / 30)
```

The first kill is worth the most, each later kill worth less, and it never reaches zero (`FamiliarityFloor = 0.08`), so a farmed enemy pays a trickle rather than nothing.

| Kills of the type | Familiarity |
|---|---|
| 0 | 1.000 |
| 1 | 0.970 |
| 5 | 0.859 |
| 10 | 0.739 |
| 30 | 0.418 |
| 60 | 0.205 |
| 100 | 0.113 |

`FamiliarityScale = 30` is the number of kills for the decay to fall by 1/e. Lower it and grinding dries up faster.

## Grudge: unfinished business

```
Grudge(deaths) = 1 + 1.5 * (1 - e^(-deaths / 2.5))
```

Dying to a type makes avenging yourself pay more, **saturating** at `1 + GrudgeMax` (2.5x).

| Deaths to the type | Grudge |
|---|---|
| 0 | 1.000 |
| 1 | 1.495 |
| 2 | 1.826 |
| 3 | 2.048 |
| 5 | 2.297 |
| 10 | 2.473 |

**Grudge is spent.** Each avenging kill clears `GrudgeSpentPerKill = 1` death. This is deliberate: without it a single death would inflate every future kill of that type forever, and dying on purpose would become the best Exp strategy in the game.

## First encounter

The first time a character kills a given type, the award is multiplied by `FirstEncounterBonus = 2.5`. `IsFirstEncounter(type)` is true until a kill has been booked for that type.

## Combined multiplier

```
RewardMultiplier(type) = Familiarity * Grudge * (firstEncounter ? 2.5 : 1)
```

It is read **before** the kill is booked, so the kill being paid for isn't already discounting itself. `ExperientialNPC.Apply` then calls `RegisterKill(type)` **whether or not the kill paid**, because the kill happened either way and counts against familiarity.

## Recording

| Method | Behavior |
|---|---|
| `RegisterKill(type)` | Increments kills; subtracts `GrudgeSpentPerKill` from deaths (removing the entry at zero). |
| `RegisterDeath(type)` | Increments deaths. |
| `Kill(...)` (ModPlayer hook) | Books the death against the NPC that landed the killing blow. |

The death hook ignores PvP, ignores the dedicated server (where `Main.myPlayer` is 255 and no save file is in play), and ignores any player that isn't the owning client. Only the owner records.

## Saving

Two dictionaries are written as parallel lists (`ledgerKillTypes/Counts`, `ledgerDeathTypes/Counts`), since `TagCompound` has no dictionary form. Mismatched list lengths, which indicate a truncated or hand-edited save, drop the tail rather than throwing. This is personal save data and is **never computed server-side**.
