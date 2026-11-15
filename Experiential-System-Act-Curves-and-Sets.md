# Experiential System: Act Curves and Sets

Back to [Experiential System](Experiential-System). Source: `Acts/ActSets.cs`.

Two static helper classes keep act definitions short and consistent.

## ActCurves: shared ladders

Every act runs exactly 10 rungs, so the *payout shape* is decided once (see [Acts](Experiential-System-Acts#payout)). A curve only says **how much doing counts as one rung**.

| Curve | Intended for | Tier 1 | Tier 5 | Tier 10 |
|---|---|---|---|---|
| `Ore` | A single ore type | 20 | 380 | 2,500 |
| `OreGroup` | An ore group fed by every member | 100 | 1,700 | 11,000 |
| `Bulk` | Things broken by the thousand (dirt, stone, snow) | 100 | 3,000 | 27,000 |
| `Craft` | Crafting, where one action often yields a stack | 30 | 700 | 5,200 |
| `Fishing` | Fishing catches | 10 | 85 | 500 |
| `Coins` | Coin amounts | 1,000 | 100,000 | 500,000,000 |
| `Combat` | Ordinary enemy kills, per family | 20 | 380 | 2,800 |
| `CombatDamage` | Total damage dealt | 200 | 2,200 | 16,500 |
| `Scavenge` | Loot containers smashed in passing | 15 | 290 | 2,000 |
| `Deliberate` | Slower acts: planting a herb, felling a tree | 8 | 165 | 1,200 |

<details>
<summary>Full ladders</summary>

```
Ore          [20, 55, 120, 220, 380, 600, 900, 1300, 1800, 2500]
OreGroup     [100, 260, 550, 1000, 1700, 2700, 4000, 5800, 8000, 11000]
Bulk         [100, 300, 700, 1500, 3000, 5200, 8500, 13000, 19000, 27000]
Craft        [30, 90, 200, 400, 700, 1150, 1750, 2600, 3800, 5200]
Fishing      [10, 25, 40, 60, 85, 110, 175, 225, 360, 500]
Coins        [1000, 5000, 7500, 10000, 100000, 250000, 500000, 7500000, 25000000, 500000000]
Combat       [20, 50, 110, 210, 380, 620, 950, 1400, 2000, 2800]
CombatDamage [200, 450, 700, 1250, 2200, 4250, 7600, 9500, 10200, 16500]
Scavenge     [15, 40, 90, 170, 290, 460, 700, 1020, 1450, 2000]
Deliberate   [8, 22, 50, 95, 165, 270, 420, 620, 880, 1200]
```
</details>

### Sizing rule

> Set tier 10 near the top of what a **dedicated playthrough actually reaches**, not beyond it.

The payout curve peaks at the last rung, so tiers 8 to 10 carry about 51% of an act's total Exp. An unreachable top rung doesn't make an act aspirational; it silently throws away half its value. `Scavenge`, for instance, is sized well below `Bulk` because a world generates only a few thousand pots in total.

All ladders are first-pass estimates, and the obvious thing to adjust once there is playtest data.

## ActSets: shared content lists

Content id lists that an individual act and its group act share, so membership is written down **exactly once**. A group act whose list drifts from its single acts would leave a member the player can never cover.

### Tiles

| Set | Contents |
|---|---|
| `PreHardmodeMetalOre` | Copper, Tin, Iron, Lead, Silver, Tungsten, Gold, Platinum. **Both alternates of each tier are included**; a world generates only one, so full coverage is a two-world or trade-driven goal on purpose. |
| `HardmodeMetalOre` | Cobalt, Palladium, Mythril, Orichalcum, Adamantite, Titanium. Chlorophyte and Luminite are left out: they aren't part of the ore-tier ladder, and gating coverage behind Moon Lord would stall it for a whole hardmode. |
| `ExoticOre` | Demonite, Crimtane, Meteorite, Hellstone, Chlorophyte. |
| `GemTiles` | Amethyst, Topaz, Sapphire, Emerald, Ruby, Diamond. **Amber is absent**: it has no natural tile (it comes from an Extractinator), and `AmberStoneBlock` is the crafted block, which would credit player-placed tiles. |
| `HerbTiles` | Vanilla immature/mature/blooming herbs plus every modded `CustomHerb`. |

### Items

| Set | Contents |
|---|---|
| `Bars` | Every smeltable bar from Copper to Lunar (23 entries). |

### NPCs

| Set | Contents |
|---|---|
| `Slimes` | Slime variants across biomes. |
| `Undead` | Zombies, skeletons, eyes, ghosts, cursed skulls and relatives. |
| `Eyes` | Demon eyes and variants, Eye of Cthulhu, Retinazer, Spazmatism, Wall of Flesh eye, and relatives. |

### Fish (item ids)

`AllFish`, `CommonFish`, `UncommonFish`, `RareFish`, `JellyFih` (sic), `EvilBiomeFish`, `HallowFish`, `LegendaryFish`.

> `HerbTiles` reads `TrelamiumIII.Instance.GetContent<CustomHerb>()` in a static initializer, so it must not be touched before the mod instance and its content have loaded.
