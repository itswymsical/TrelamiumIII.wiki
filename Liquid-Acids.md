`AcidicLiquids` is the system's reference implementation: one liquid type with twelve internal liquids, a reaction web, corrosion, a multi-stage item reaction, an animated surface, and cross-liquid rules. It is a good template for your own liquids. Concepts are explained in [Liquid Overview](Liquid-Overview); this page documents the acid content itself.

## Contents

1. [Summary](#summary)
2. [The internal liquids](#the-internal-liquids)
3. [How each acid is made](#how-each-acid-is-made)
4. [Tile reactions](#tile-reactions)
5. [Mixing](#mixing)
6. [Corrosion](#corrosion)
7. [Gold solution](#gold-solution)
8. [Contact effects](#contact-effects)
9. [Cross-liquid rules](#cross-liquid-rules)
10. [Liquid properties](#liquid-properties)
11. [Appearance](#appearance)
12. [Recipe conditions and buckets](#recipe-conditions-and-buckets)
13. [Extending the acids](#extending-the-acids)
14. [Notes](#notes)

---

## Summary

- **Plain acid** is the base (default, index 0). The world contains plain acid.
- **Vitriols and named acids** come from plain acid touching ore, sulfur or salt.
- **Aqua regia** comes from mixing aqua fortis with spirit of salt.
- **Gold solution** (5 potencies) comes from dropping gold ore into aqua regia.
- Every acid **dissolves water and honey**, **neutralises alkalis into brine**, and turns **lava into obsidian**.
- Aqua fortis and aqua regia **corrode ore tiles**.

```mermaid
flowchart TD
    Acid["Acid (default)"] -->|"next to Copper / Tin"| Blue["Blue Vitriol"]
    Acid -->|"next to Iron / Lead"| Green["Green Vitriol"]
    Acid -->|"next to Sulfur tile"| Oil["Oil of Vitriol"]
    Acid -->|"next to Rock Salt tile"| Spirit["Spirit of Salt"]
    Fortis["Aqua Fortis"] -->|"flows with Spirit of Salt"| Regia["Aqua Regia"]
    Spirit -->|"flows with Aqua Fortis"| Regia
    Regia -->|"30 Gold Ore per step"| G1["Gold Solution 1"]
    G1 -->|"30 Gold Ore"| G2["Gold Solution 2"]
    G2 --> G3["... up to potency 5"]
```

Aqua fortis is not produced by any rule in the supplied files. It is only an ingredient (in the mix) and a corrosive. It must be obtained elsewhere (for example from items or recipes).

---

## The internal liquids

Order is the registration order, so it is also the `Index`.

| # | Name | Tint (RGB) | Strength | Light | Notes |
|---|---|---|---|---|---|
| 0 | `Acid` | 170, 255, 70 | 0.50 | `ElementProfile.Caustic.EmittedLight` | **Default.** Glows. |
| 1 | `OilOfVitriol` | 255, 225, 140 | 0.75 | none | Sulfur product |
| 2 | `BlueVitriol` | 70, 160, 255 | 0.35 | none | Copper/tin product |
| 3 | `GreenVitriol` | 120, 235, 160 | 0.35 | none | Iron/lead product |
| 4 | `SpiritOfSalt` | 235, 250, 190 | 0.70 | none | Rock salt product |
| 5 | `AquaFortis` | 255, 221, 149 | 0.85 | none | Silver/tungsten corrosive |
| 6 | `AquaRegia` | 255, 130, 50 | 1.00 | none | Gold/platinum corrosive |
| 7 to 11 | `GoldSolution1` to `GoldSolution5` | `Lerp(AquaRegia.Tint, (255,215,70), potency)` | 1.00 | `(0.45, 0.35, 0.08) * potency` | `potency = level / MAX` |

`SolutePotency.MAX` is not in the supplied files. The tooltip on `GoldOrePerPotency` says 150 ore makes a fully potent solution at 30 ore per step, which means **MAX = 5**. The index numbers above assume that.

Because gold solution is added last and in order, `condition.Index >= AquaFortis.Index` is true for aqua fortis, aqua regia and **every** gold solution. Contact effects rely on this.

---

## How each acid is made

| Product | Recipe in the system |
|---|---|
| Blue Vitriol | Acid beside a **Copper** or **Tin** tile |
| Green Vitriol | Acid beside an **Iron** or **Lead** tile |
| Oil of Vitriol | Acid beside a **Sulfur tile** (`SulfurTile`) |
| Spirit of Salt | Acid beside a **Rock Salt tile** (`RockSaltTile`) |
| Aqua Regia | **Aqua Fortis** flows into **Spirit of Salt**, or the reverse |
| Gold Solution 1 | **30 Gold Ore** submerged in **Aqua Regia** for 120 ticks |
| Gold Solution N+1 | **30 Gold Ore** submerged in **Gold Solution N** |

---

## Tile reactions

```csharp
AddReaction(Acid, BlueVitriol,  TileID.Copper, TileID.Tin);
AddReaction(Acid, GreenVitriol, TileID.Iron,   TileID.Lead);
AddReaction(Acid, OilOfVitriol, type => type == ModContent.TileType<SulfurTile>());
AddReaction(Acid, SpiritOfSalt, type => type == ModContent.TileType<RockSaltTile>());
```

- All four have `from = Acid`, so they only convert **plain acid**. Already-converted acid doesn't change again.
- The two modded tiles use the predicate overload because their type IDs aren't known at `Load()`.
- These fire from the ore tile's random update. Reaction is gradual and spreads from the contact point to up to 48 connected acid tiles.
- The tile is not consumed.

---

## Mixing

```csharp
AddMix(AquaFortis, SpiritOfSalt, AquaRegia);
```

When aqua fortis and spirit of salt **flow** into each other, the receiving tile becomes aqua regia (when it gains at least half its own volume). Entries are symmetric. Every other pairing uses the default rule: acid (index 0) is overridden by anything, and any non-default keeps itself.

> Because "the default never dilutes anything", pouring a non-default acid into plain acid turns the receiving tiles into the non-default acid, but not the other way round.

---

## Corrosion

```csharp
AddCorrosion(AquaFortis, type => type is TileID.Silver or TileID.Tungsten);
AddCorrosion(AquaRegia,  type => type is TileID.Gold   or TileID.Platinum);
```

- Aqua fortis dissolves **Silver** and **Tungsten** tiles.
- Aqua regia dissolves **Gold** and **Platinum** tiles.
- Dissolving uses `KillTile(noItem: true)`, so **the ore is destroyed with no drop**.
- Gold solution is a different internal liquid from aqua regia, so it **does not** corrode (corrosion matches only `from = AquaRegia`).
- The liquid is unchanged.

---

## Gold solution

```csharp
protected override void DefineItemReactions()
{
    InternalLiquid from = AquaRegia;

    foreach (InternalLiquid level in GoldSolution)
    {
        AddItemReaction(from, new ItemReaction(ItemID.GoldOre)
        {
            From = from,
            Amount = GoldOrePerPotency,                       // 30
            Ticks = 120,
            Spent = SubmergedLiquidSystem.BottleVolume,       // 64
            Becomes = level,
        });

        from = level;
    }
}
```

Each step needs a stack of **at least 30 gold ore** dropped in the body, **120 ticks** (2 seconds) submerged, and **64 units of liquid** available in that connected body (taken from the surface down). A successful step:

1. Removes 30 ore and 64 units of liquid.
2. Converts up to 48 connected tiles of the old liquid to the next potency, outward from the stack.
3. Plays the fizz effect.

Stacking a large pile (for example 150) steps through all five potencies one after another, 2 seconds each, as long as enough liquid remains. If the body holds less than 64 units, nothing happens. There is no product item: the **liquid itself** is the result.

Gold solution gets brighter and more golden the higher its potency, because both its tint and its light scale with potency.

---

## Contact effects

```csharp
protected override void OnPlayerContact(Player player, InternalLiquid condition)
{
    if (player.whoAmI != Main.myPlayer) return;

    int ticks = (int)(60 + 120 * condition.Strength);

    player.AddBuff(condition.Index >= AquaFortis.Index
        ? ModContent.BuffType<NitricAcidDebuff>()
        : ModContent.BuffType<AcidDebuff>(), ticks);

    if (condition.Strength >= 0.6f)
        player.AddBuff(BuffID.Ichor, ticks);
}
```

NPCs get the same buffs, and in addition a `ChemicalPayload.Contact(...)` with `ElementProfile.Caustic` scaled by the liquid's strength. NPCs that are `dontTakeDamage` or `immortal` are skipped entirely.

| Internal liquid | Strength | Duration (ticks) | Debuff | Ichor |
|---|---|---|---|---|
| Acid | 0.50 | 120 | Acid | no |
| Blue / Green Vitriol | 0.35 | 102 | Acid | no |
| Spirit of Salt | 0.70 | 144 | Acid | yes |
| Oil of Vitriol | 0.75 | 150 | Acid | yes |
| Aqua Fortis | 0.85 | 162 | Nitric Acid | yes |
| Aqua Regia, Gold Solutions | 1.00 | 180 | Nitric Acid | yes |

Pockets of acid trigger the same player contact effect (see [Liquid Overview](Liquid-Overview#submerged-pockets-and-bottling)).

---

## Cross-liquid rules

Contact between *different* liquid types is handled in `LiquidMixingGlobalLiquid` (a `GlobalLiquid`) rather than on the liquids themselves. ModLiquidLib asks only **one** liquid's hook per contact, so a rule stored on a `ModLiquid` would fire or not depending on which tile happened to update. The global hook sees both sides: `(liquidX, liquidY)` always holds `type`, and a neighbour holds `otherLiquid`.

`PreLiquidMerge` returns `true` to let the normal merge proceed (which calls the liquid's `LiquidMerge` to pick a tile) or `false` to cancel it.

### Rule order

| Order | Case | Result |
|---|---|---|
| 1 | Either liquid is a **Muddled Brew** or **Solvent** | The brew/solvent **submerges** into whatever it met: its tile becomes the host liquid and a pocket is created. Returns `false`. |
| 2 | Either liquid is **acid** and the other is **alkali** | **Neutralise**: the alkali becomes **brine** (same volume) and the acid is reduced. Returns `false`. |
| 3 | Either is **acid** and the other is **water or honey** | **Dissolve**: the water/honey is emptied and the acid is reduced. Returns `false`. |
| 4 | Either is **acid** and the other is **lava** | Returns `true`, so the merge runs and `AcidicLiquids.LiquidMerge` yields **Obsidian** (see below). |
| 5 | Either is **acid** and the other is anything else | Returns `false`: the liquids sit beside each other. |
| 6 | Either is **alkali** and the other is anything but lava | Returns `false`. Alkalis **only merge with lava**. |
| 7 | Anything else | Returns `true` (default behaviour). |

`AcidicLiquids.LiquidMerge(i, j, otherLiquid)` returns `TileID.Obsidian` for lava and `TileID.Stone` for anything else. Rule 5 stops it being reached for non-lava, so the Stone result is effectively a fallback.

### The reactions

Constant: `AcidSpentPerUnit = 0.5`.

| Reaction | Effect on the other liquid | Effect on the acid | Extras |
|---|---|---|---|
| **Neutralise** | Tile type becomes `Water`, internal liquid becomes `WaterLiquids.Instance.Brine`, volume unchanged | `LiquidAmount -= ceil(alkaliAmount * 0.5)`, floored at 0 | Fizz effect, both tiles re-queued for flow, synced on server |
| **Dissolve** | `LiquidAmount = 0` | `LiquidAmount -= ceil(dissolvedAmount * 0.5)`, floored at 0 | Fizz effect, both tiles re-queued for flow, synced on server |
| **Submerge** | Brew/solvent tile becomes the host's liquid type; the brew's volume becomes a **pocket** at the tile centre | n/a | The host keeps the internal liquid of the neighbouring host tile. Re-queued and synced. |

Each reaction is applied once per neighbouring target tile found next to the active tile (4-neighbourhood). Acid is therefore consumed at **half a unit per unit dissolved or neutralised**, and a small amount of acid can neutralise or dissolve a larger volume until it runs out.

---

## Liquid properties

From `SetStaticDefaults`:

| Setting | Value |
|---|---|
| `LiquidRenderer.DEFAULT_OPACITY[Type]` | 0.75 |
| `SlopeOpacity` | 0.7 |
| `SplashDustType` | `DustID.BubbleBurst_Green` |
| `SplashSound` | Vanilla splash, pitch -0.07 |
| `ChecksForDrowning` | true |
| `AllowEmitBreathBubbles` | false |

---

## Appearance

- **Surface:** `new LiquidSurface("Acid") { Strength = 0.8f }` (the caustic web with rising bubbles). `SurfaceTint(i, j)` returns the internal liquid's tint at the tile, so each acid recolours the same shader. See [Liquid Rendering and Shaders](Liquid-Rendering-and-Shaders#shader-reference-liquidsurfacefx).
- **Tint, light, waterfalls:** from the internal liquid data as for any `CustomLiquid`. A waterfall style per acid is created automatically.
- **Light:** only plain acid and the gold solutions emit light.

---

## Recipe conditions and buckets

Static properties on `AcidicLiquids`:

```csharp
AcidicLiquids.NearAcid
AcidicLiquids.NearNitric          // aqua fortis
AcidicLiquids.NearRegia
AcidicLiquids.NearOilVitriol
AcidicLiquids.NearBlueVitriol
AcidicLiquids.NearGreenVitriol
AcidicLiquids.NearSpiritOfSalt
AcidicLiquids.NearGoldSolution    // Condition[]: one per potency
```

Each is "standing near this liquid" and needs more than 200 units of that exact internal liquid nearby.

Seven buckets exist (Acid, Aqua Fortis, Aqua Regia, Blue Vitriol, Green Vitriol, Spirit of Salt, Oil of Vitriol). See the table in [Liquid Buckets](Liquid-Buckets#the-acid-buckets).

---

## Extending the acids

**Add a new named acid**

1. Add `public InternalLiquid MyAcid { get; private set; }` and an `AddInternalLiquid(...)` call in `DefineLiquidTypes()`.
2. Add `AddReaction(Acid, MyAcid, ...)` for how it is made.
3. Pick its position carefully. If it should count as "nitric" for contact, it must come **at or after `AquaFortis`**; otherwise place it before.
4. Add localization, a `Near...` condition, and optionally a bucket class.

**Add a new ore corrosion:** `AddCorrosion(AquaRegia, type => type == TileID.Palladium)`. Reactions are ordered, so add it before any broader rule on the same liquid.

**Add a new liquid that reacts with acid:** add a branch in `LiquidMixingGlobalLiquid.PreLiquidMerge` before the final `return true`. Follow the `ForNeighbours` pattern so the effect works no matter which tile updated.

---

## Notes

- **Brine is water-type.** Neutralisation creates `Water` with the `Brine` internal liquid. By the rules above, acid will then **dissolve that brine like any water** if it meets it later.
- **Plain acid is the world's.** Variants only appear through reactions, not worldgen (as far as these files show).
- **Gold ore is consumed in whole steps.** A stack under 30 does nothing, and leftover ore below a step's amount is untouched.
- **`SolutePotency`** (referenced for the length of `GoldSolution`) is defined elsewhere in the project.
- **Contact uses the strongest internal liquid in the hitbox** (`InternalLiqIn`), so a player straddling two acids gets the effect of whichever has more volume at their body.
