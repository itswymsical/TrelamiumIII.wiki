A practical walkthrough for adding content to the liquid system. For the concepts behind each step, see [Liquid Overview](Liquid-Overview).

## Contents

1. [Anatomy of a CustomLiquid](#anatomy-of-a-customliquid)
2. [Step by step: a new liquid](#step-by-step-a-new-liquid)
3. [Defining internal liquids](#defining-internal-liquids)
4. [Mixes, reactions and corrosion](#mixes-reactions-and-corrosion)
5. [Item reactions](#item-reactions)
6. [Contact effects](#contact-effects)
7. [Static defaults you should set](#static-defaults-you-should-set)
8. [Textures](#textures)
9. [Localization](#localization)
10. [Recipe conditions and bottles](#recipe-conditions-and-bottles)
11. [Placing liquids from code](#placing-liquids-from-code)
12. [Dynamic internal liquids](#dynamic-internal-liquids)
13. [Reacting with other liquid types](#reacting-with-other-liquid-types)
14. [Checklist](#checklist)

---

## Anatomy of a CustomLiquid

`CustomLiquid` extends ModLiquidLib's `ModLiquid` and seals the parts that make the system work. What you implement or may override:

| Member | Kind | Purpose |
|---|---|---|
| `DefineLiquidTypes()` | **abstract** | Add internal liquids, mixes, reactions, corrosion. Runs from `Load()`. The **first** internal liquid added is the default (index 0). |
| `DefineItemReactions()` | virtual | Add item reactions. Runs from `SetStaticDefaults()` after item types exist. |
| `OnPlayerContact` / `OnNPCContact` | virtual | Effects while an entity is in the liquid. |
| `Mix(byte, byte)` | virtual | Replace the mix rules entirely. |
| `BottledItem(InternalLiquid)` | virtual | Which bottle item a pocket of an internal liquid yields. |
| `CreateDynamic(string)` | virtual | Build an internal liquid on demand from a name. |
| `TextureBase` | virtual | Path of the liquid texture sheet (default is the shared grayscale `BaseLiquid`). |
| `MapColor(InternalLiquid)` | virtual | Map colour (default: tint x mid grey). |

Helpers available inside the class: `AddInternalLiquid`, `AddMix`, `AddReaction` (two overloads), `AddCorrosion`, `AddItemReaction`. Public lookups: `Get(index)`, `Find(name)`, `Resolve(name)`, `InternalLiqAt(i, j)`, `Default`, `InternalLiquids`.

Sealed members you **cannot** override: `Texture`, `BlockTexture`, `SlopeTexture`, `OnPlayerCollision`, `OnNPCCollision`. Use `OnPlayerContact` / `OnNPCContact` instead.

---

## Step by step: a new liquid

This example is illustrative and not part of the codebase. It defines a "Quicksilver" liquid with two internal liquids, a reaction, an item reaction, and an animated surface.

```csharp
using TrelamiumIII.Core.Liquids;

namespace TrelamiumIII.Content.Liquids;

public sealed class QuicksilverLiquids : CustomLiquid, ILiquidSurface
{
    public static QuicksilverLiquids Instance { get; private set; } = null!;

    public InternalLiquid Quicksilver { get; private set; } = null!;
    public InternalLiquid Amalgam     { get; private set; } = null!;

    // ILiquidSurface: one surface for every internal liquid of this type.
    public LiquidSurface Surface { get; } = new("Ripple")
    {
        ColorA = new Vector3(0.9f, 0.95f, 1f),
        ColorB = new Vector3(0.4f, 0.45f, 0.55f),
        Strength = 0.7f,
    };

    public Color SurfaceTint(int i, int j) => InternalLiqAt(i, j).Tint;

    public override void Load()
    {
        base.Load();            // runs DefineLiquidTypes and creates waterfalls
        Instance = this;
    }

    public override void Unload()
    {
        Instance = null!;
        base.Unload();          // clears the registry
    }

    protected override void DefineLiquidTypes()
    {
        Quicksilver = AddInternalLiquid(new InternalLiquid("Quicksilver") { Tint = new Color(210, 220, 235) }); // default
        Amalgam     = AddInternalLiquid(new InternalLiquid("Amalgam")     { Tint = new Color(170, 160, 120), Strength = 0.5f });

        // Quicksilver next to gold ore tiles becomes amalgam (the tile is untouched).
        AddReaction(Quicksilver, Amalgam, TileID.Gold, TileID.Platinum);
    }

    protected override void DefineItemReactions()
    {
        AddItemReaction(Quicksilver, new ItemReaction(ItemID.GoldDust)
        {
            From = Quicksilver,
            Amount = 10,
            Ticks = 90,
            Spent = 32,
            Becomes = Amalgam,
        });
    }

    public override void SetStaticDefaults()
    {
        base.SetStaticDefaults();   // REQUIRED: registers the set, runs DefineItemReactions, adds map entries
        // ...your liquid defaults here (opacity, splash, etc.)
    }

    protected override void OnPlayerContact(Player player, InternalLiquid liquid)
    {
        if (player.whoAmI != Main.myPlayer)
            return;

        player.AddBuff(BuffID.Slow, (int)(60 + 120 * liquid.Strength));
    }
}
```

Things to notice:

- **Always call `base.Load()`, `base.SetStaticDefaults()` and `base.Unload()`** when you override them. Skipping `SetStaticDefaults` means the set is never registered and the liquid does nothing.
- Keep a static `Instance` (as `AcidicLiquids` does) so buckets, recipes and other content can reach the internal liquids.
- Reactions that reference modded tiles must use the **predicate** overload (see below).

---

## Defining internal liquids

```csharp
Acid = AddInternalLiquid(new InternalLiquid("Acid")
{
    Tint     = new Color(170, 255, 70),         // multiplies the grayscale textures
    Light    = ElementProfile.Caustic.EmittedLight, // Vector3 RGB light, or omit for none
    Strength = 0.5f,                            // 0..1 scale for contact effects
});
```

| Property | Notes |
|---|---|
| `Name` | **Save key**, unique within the liquid. Never rename a shipped one or old worlds lose it (they fall back to the default). It is also the localization key. |
| `Tint` | Multiplies the grayscale texture, slopes, falls, retro draw and map colour. Because it multiplies, **dark tints go very dark**. Pick them against the grayscale sheet. |
| `Light` | `Vector3` of 0 to 1. Combined with `Math.Max` per channel, so it never stacks. Scale it per variant (gold solution scales with potency). |
| `Strength` | Default `1`. Contact code can scale by it. |
| `Surface` | Per-internal-liquid animated surface; only used if the liquid implements `IInternalLiquidSurface`. |
| `Near` | Auto-created recipe condition. |
| `Index` | Assigned in order by `AddLiquid`. The first added is `0`. |

**Order is a compatibility contract for gameplay code even though saves remap by name.** For example `AcidicLiquids` decides "nitric" contact with `condition.Index >= AquaFortis.Index`, which only works because Aqua Fortis, Aqua Regia and the gold solutions are added last, in that order. If you add a variant that should behave differently, mind where you insert it.

You can create internal liquids in a loop, as the gold solutions do:

```csharp
for (int level = 0; level < GoldSolution.Length; level++)
{
    float potency = (level + 1f) / GoldSolution.Length;

    GoldSolution[level] = AddInternalLiquid(new InternalLiquid($"GoldSolution{level + 1}")
    {
        Tint     = Color.Lerp(AquaRegia.Tint, new Color(255, 215, 70), potency),
        Light    = new Vector3(0.45f, 0.35f, 0.08f) * potency,
        Strength = AquaRegia.Strength,
    });
}
```

Limit: **256 internal liquids per liquid type** (`AddLiquid` throws past that).

---

## Mixes, reactions and corrosion

```csharp
// Two internal liquids flowing together make a third (symmetric):
AddMix(AquaFortis, SpiritOfSalt, AquaRegia);

// Liquid beside a tile becomes another internal liquid:
AddReaction(Acid, BlueVitriol, TileID.Copper, TileID.Tin);                       // fixed list
AddReaction(Acid, OilOfVitriol, type => type == ModContent.TileType<SulfurTile>()); // predicate for modded tiles

// Liquid eats tiles (liquid unchanged):
AddCorrosion(AquaRegia, type => type is TileID.Gold or TileID.Platinum);
AddCorrosion(AquaFortis, type => type == TileID.Dirt, becomes: TileID.Mud);      // convert instead of dissolve
```

Guidelines:

- Pass `null` as `from` to match any internal liquid.
- **Use the predicate overload for modded tiles.** `ModContent.TileType<T>()` is not valid yet during `Load()`, but a predicate is only evaluated later, at runtime.
- Reactions are checked **in registration order, first match wins**. Register the most specific rule first.
- Corrosion can't also change the liquid. If you need both, register an `AddReaction` for the liquid change.
- Reactions fire from random tile updates, so they are probabilistic and slow by design. Don't rely on them being instant.
- Mixes only apply where liquid is **flowing** into a pool, not between resting pools.

---

## Item reactions

See the full property table in [Liquid Overview](Liquid-Overview#item-reactions). To make a multi-stage process (like gold solution), chain reactions where each stage's `Becomes` is the next stage's `From`:

```csharp
protected override void DefineItemReactions()
{
    InternalLiquid from = AquaRegia;

    foreach (InternalLiquid level in GoldSolution)
    {
        AddItemReaction(from, new ItemReaction(ItemID.GoldOre)
        {
            From = from, Amount = 30, Ticks = 120,
            Spent = SubmergedLiquidSystem.BottleVolume,
            Becomes = level,
        });

        from = level;
    }
}
```

> `AddItemReaction(InternalLiquid? from, ItemReaction reaction)` takes a `from` argument for readability, but **only `reaction.From` is actually used** for matching. Always set `From` on the reaction itself.

To produce an item, set `Product` (and `ProductStack`). Products automatically float at the liquid's surface.

---

## Contact effects

```csharp
protected override void OnPlayerContact(Player player, InternalLiquid condition)
{
    if (player.whoAmI != Main.myPlayer)   // buffs are applied by the owning client
        return;

    int ticks = (int)(60 + 120 * condition.Strength);
    player.AddBuff(ModContent.BuffType<AcidDebuff>(), ticks);
}

protected override void OnNPCContact(NPC npc, InternalLiquid condition)
{
    if (npc.dontTakeDamage || npc.immortal)
        return;

    npc.AddBuff(ModContent.BuffType<AcidDebuff>(), (int)(60 + 120 * condition.Strength));
}
```

- Player contact should be guarded with `player.whoAmI == Main.myPlayer`; NPC contact should not.
- `condition` is the internal liquid with the **greatest volume in the hitbox**.
- These run repeatedly while an entity is in contact (expect every tick), so keep the work light and refresh buffs rather than stacking them.

---

## Static defaults you should set

`AcidicLiquids.SetStaticDefaults` shows the usual set. Call `base.SetStaticDefaults()` first.

```csharp
public override void SetStaticDefaults()
{
    base.SetStaticDefaults();

    LiquidRenderer.DEFAULT_OPACITY[Type] = 0.75f;  // liquid body opacity
    SlopeOpacity = 0.7f;                           // opacity on slopes
    SplashDustType = DustID.BubbleBurst_Green;
    SplashSound = SoundID.Splash with { Pitch = -.07f };

    ChecksForDrowning = true;       // can the player drown in it
    AllowEmitBreathBubbles = false; // no breath bubbles
}
```

`LiquidMerge(int i, int j, int otherLiquid)` returns the tile type created when this liquid meets another **if the merge is allowed to run**. `AcidicLiquids` returns Obsidian for lava and Stone otherwise. Whether a merge runs at all is decided in `PreLiquidMerge`; see [Liquid Acids](Liquid-Acids#cross-liquid-rules).

---

## Textures

The default `TextureBase` is the shared grayscale `BaseLiquid` sheet, which means most liquids need **no art at all**: the tint does the work.

If you override `TextureBase`, the system expects a sibling set beside it:

| File | Used for |
|---|---|
| `<TextureBase>` | Liquid body |
| `<TextureBase>_Block` | Block texture |
| `<TextureBase>_Slope` | Slope texture |
| `<TextureBase>fall` | Waterfall (note: **no underscore**) |

Keep art grayscale. The tint multiplies it, so coloured art would be tinted twice.

---

## Localization

Internal liquid display names come from the owning liquid's localization:

```csharp
owner.GetLocalization("Liquids." + internalType.Name, () => internalType.Name)
```

That is the key `Liquids.<InternalLiquidName>` on the liquid's own entry. If the key is missing the internal name is shown. Confirm the exact path in your generated `.hjson` (it follows ModLiquidLib's localization category for the liquid).

Other keys the system uses:

| Key | Used for |
|---|---|
| `Mods.TrelamiumIII.Conditions.NearLiquid` | Recipe "near liquid" text. Takes the display name as its format argument. |
| `LiquidTooltips.LiquidTooltip0` / `LiquidTooltip1` | Bucket tooltip lines (see [Liquid Buckets](Liquid-Buckets)). |

Map entries are created for each static internal liquid, named by `CreateMapEntryName()` and the per-tile display name.

---

## Recipe conditions and bottles

```csharp
// Recipe: must be standing by this internal liquid
recipe.AddCondition(MyLiquids.Instance.Amalgam.Near);

// Static convenience, as AcidicLiquids does:
public static Condition NearAcid => Instance.Acid.Near;
```

To let an empty Bottle draw a dose of an internal liquid from a pocket, map it to an item:

```csharp
CustomLiquidSet.SetBottledItem(Amalgam, ModContent.ItemType<AmalgamBottle>());
// or override CustomLiquid.BottledItem(InternalLiquid) for custom logic.
// Call it from DefineItemReactions or later: modded item types aren't assigned during Load.
```

---

## Placing liquids from code

```csharp
LiquidInternalSystem.Place(i, j, liquidType, "Amalgam", amount: 255);
```

- Works from any side. On a client it sends a `Place` packet and the **server resolves the name**, so runtime internal liquids keep the server's index.
- Pass `null` or `""` for the default internal liquid.
- Buckets call `LiquidUtils.PlaceLiquid(player, item, liquidType, internalName)` on hold.
- To change just the internal liquid of an existing tile, call `LiquidInternalSystem.Set(i, j, index)`. **Never** assign `tile.InternalLiquid()` yourself in networked code.
- After editing a tile's `LiquidAmount` or `LiquidType` yourself, call `Liquid.AddWater(i, j)` so it flows, and `NetMessage.sendWater(i, j)` on the server. The mixing code does exactly this.

---

## Dynamic internal liquids

Override `CreateDynamic(string name)` to build a variant from its saved name:

```csharp
protected override InternalLiquid? CreateDynamic(string name)
    => name.StartsWith("Brew_") ? new InternalLiquid(name) { Tint = TintFromName(name) } : null;
```

Then `liquidSet.Resolve("Brew_Swiftness")` finds or creates it. Rules:

- Clients never create these; they receive them from the server (`Palette` packet).
- Cleared with the world. Persist them by **name** only.
- 256 total cap still applies.
- Use `Describe(name)` when you only need to *read* the look and effects.

---

## Reacting with other liquid types

ModLiquidLib only asks **one** of the two liquids' hooks per contact, so a rule stored on a `ModLiquid` fires or not depending on which tile updated. For rules that need both sides, add a branch to `LiquidMixingGlobalLiquid.PreLiquidMerge`. See [Liquid Acids](Liquid-Acids#cross-liquid-rules) for the pattern and the existing rules.

---

## Checklist

- [ ] `base.Load()`, `base.SetStaticDefaults()`, `base.Unload()` called
- [ ] Default internal liquid added **first**
- [ ] Internal liquid names unique and never renamed after release
- [ ] Modded tiles referenced through predicates
- [ ] Specific reactions registered before general ones
- [ ] Item reaction `From` set on the reaction
- [ ] Player contact guarded by `whoAmI == Main.myPlayer`
- [ ] Tile changes go through `LiquidInternalSystem.Set` / `Place`
- [ ] Server paths call `NetMessage.sendWater` after raw liquid edits
- [ ] Localization keys added for every internal liquid
- [ ] If anything uses `Index` comparisons, the add order still satisfies them
