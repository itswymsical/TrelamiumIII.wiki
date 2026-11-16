Buckets are items that hold **one internal liquid** of a `CustomLiquid`. They place it into the world, pick it back up, and draw themselves with the liquid's colours. All of that lives in `BucketItem` (`Content/Liquids/BucketItem.cs`). This page also lists the seven acid buckets in `AcidBuckets.cs`.

## Contents

1. [Overview](#overview)
2. [Making a bucket](#making-a-bucket)
3. [Members of BucketItem](#members-of-bucketitem)
4. [Templates](#templates)
5. [Palettes and the baked sprite](#palettes-and-the-baked-sprite)
6. [Using the bucket in the world](#using-the-bucket-in-the-world)
7. [Optional animated surface](#optional-animated-surface)
8. [Tooltips and defaults](#tooltips-and-defaults)
9. [The acid buckets](#the-acid-buckets)
10. [Gotchas](#gotchas)

---

## Overview

A bucket subclass supplies three things: **which liquid and internal liquid it holds**, **which sprite template to use**, and **a colour palette**. The base class then:

1. Takes the template's empty-bucket art and a separate liquid mask, recolours the mask with the palette, and composites it into a single texture at load. No per-bucket art is needed.
2. Places the liquid when held and used (`HoldItem` -> `LiquidUtils.PlaceLiquid`).
3. Hooks `Player.ItemCheck_UseBuckets` so an empty bucket used on this internal liquid returns **this** bucket instead of a water bucket.
4. Optionally draws an animated shader pattern over the liquid in the inventory and in the world.

---

## Making a bucket

```csharp
public class AcidBucket : BucketItem
{
    public override CustomLiquid Liquid => AcidicLiquids.Instance;
    public override InternalLiquid LiquidType => Liquid.Get(AcidicLiquids.Instance.Acid.Index);

    protected override BucketTemplate Template => BucketTemplate.Honey;

    protected override LiquidPalette Palette =>
        new(new Color(0, 128, 0), new Color(157, 226, 29), new Color(217, 244, 121));

    protected override LiquidSurface Surface => null!;   // no animated pattern
}
```

Checklist for a new bucket:

- [ ] A class deriving from `BucketItem` (one class per internal liquid).
- [ ] `Liquid` and `LiquidType` point at your `CustomLiquid.Instance` and the internal liquid.
- [ ] A `Template` and a `Palette`.
- [ ] Localization for the item's name and tooltip (see [Tooltips and defaults](#tooltips-and-defaults)).
- [ ] A texture file is **not** needed: `Texture` is the template's bucket art.

`LiquidType` is resolved from the liquid's `Index` with `Liquid.Get(...)`, so it follows the internal liquid's registration order.

---

## Members of BucketItem

| Member | Kind | Description |
|---|---|---|
| `Liquid` | `abstract CustomLiquid` | The liquid type the bucket holds. |
| `LiquidType` | `abstract InternalLiquid` | The internal liquid. Its `Name` is passed to the placement call, and its `Index` is compared when picking liquid up. |
| `Template` | `protected abstract BucketTemplate` | Empty-bucket art plus liquid mask. |
| `Palette` | `protected abstract LiquidPalette` | Shadow, body and highlight colours for the mask. |
| `Surface` | `protected virtual LiquidSurface?` | Technique for an animated pattern. `null` means none. |
| `SurfaceIsLiquid` | `protected virtual bool` | `true` if the technique draws the **whole liquid** rather than a pattern over the baked one. |
| `Texture` | `override` | Returns `Template.Bucket`. |

`Palette` is typed `LiquidPalette` (from `TrelamiumIII.Core.Alchemy`), shared with bottles. The file also contains `BucketLiquidPalette`, a near-identical bucket-local record (see [Gotchas](#gotchas)).

---

## Templates

```csharp
public sealed record BucketTemplate(string Bucket, string Liquid)
```

| Template | Bucket art | Liquid mask | Use for |
|---|---|---|---|
| `BucketTemplate.Standard` | `Bucket_Empty` | `Bucket_Liquid` | Standard bucket (the default empty-bucket art) |
| `BucketTemplate.Lava` | `Bucket_Empty_Lava` | `Bucket_Liquid2` | Lava-style bucket (uses the lava bucket's art and liquid mask) |
| `BucketTemplate.Honey` | `Bucket_Empty_Honey` | `Bucket_Liquid3` | Honey-style bucket (uses the honey bucket's art and liquid mask) |

- **Bucket** is the glass/metal art drawn on top. It is also the item's texture.
- **Liquid** is a grayscale mask in the shape of the liquid inside. Its red channel (shade) is what the palette maps colour onto.

Add your own by creating a `BucketTemplate` with two texture keys.

---

## Palettes and the baked sprite

A palette is three colours: **Shadow**, **Body**, **Highlight**. The mask's darkest shade maps to Shadow and its lightest to Highlight, with Body **40% of the way up**.

```csharp
new LiquidPalette(shadow, body, highlight)

// Using the internal liquid's own tint as the highlight, as several acid buckets do:
new(new Color(21, 34, 70), new Color(31, 135, 169), LiquidType.Tint)
```

### How the bake works

`AutoStaticDefaults` requests both textures, creates a placeholder `Asset<Texture2D>` and swaps it into `TextureAssets.Item[Type]`, then queues `Bake` on the main thread (it needs the GPU). `Bake`:

1. Loads the bucket art and liquid mask and reads their pixels.
2. Scans the mask for its **darkest and lightest** shade (`R / A`), and its **bounding box**. These are saved as `MaskMetrics` for the shader.
3. For each mask pixel, maps its normalised shade through the palette and scales by the mask alpha.
4. Composites **premultiplied glass over premultiplied liquid**, then uploads the result as the item's texture.

The asset is disposed on `Unload`. Nothing is baked on a dedicated server.

Choosing colours:

- Shadow should be the same hue, darker. `BucketLiquidPalette.Around(color)` shows the intended rule: shadow is value x 0.7 and saturation x 1.35, highlight is value x 1.2 and saturation x 0.4.
- The acid buckets pick palettes by hand to match their liquid's tint.

---

## Using the bucket in the world

### Placing

```csharp
public override void HoldItem(Player player)
    => LiquidUtils.PlaceLiquid(player, Item, Liquid.Type, LiquidType.Name);
```

The named internal liquid is placed, which resolves through `LiquidInternalSystem.Place` and is therefore multiplayer-safe (see [Liquid Overview](Liquid-Overview#saving-and-multiplayer)).

### Picking up

`Load()` installs a detour on `Player.ItemCheck_UseBuckets`. For an **empty bucket** used on a tile that holds *this bucket's* liquid type **and** internal liquid index:

1. It temporarily sets `LiquidID_TLmod.Sets.CreateLiquidBucketItem[Liquid.Type]` to this bucket's item type.
2. It lets the original method run, so the vanilla code gives back **this** bucket.
3. It restores the previous value in a `finally`.

After the original runs, if the tile's liquid amount *increased* and the type is a `CustomLiquidSet`, the tile's internal liquid is reset to `0`. This stops a vanilla-style placement from leaving stale internal-liquid data behind.

Every bucket subclass installs its own copy of the detour, and each one only acts when the targeted tile matches its own liquid and internal liquid.

---

## Optional animated surface

Override `Surface` to draw a technique from **`BottleLiquid.fx`** over the liquid in the inventory slot and for dropped items. (That shader isn't included in this documentation set; `LiquidPatterns.fxh` is shared with it, see [Liquid Rendering and Shaders](Liquid-Rendering-and-Shaders).)

```csharp
protected override LiquidSurface? Surface => new("Brine") { ColorA = ..., ColorB = ... };
```

| `SurfaceIsLiquid` | Draw order |
|---|---|
| `false` (default) | The baked sprite draws normally, then the pattern is drawn **over** it (`PostDraw...`). |
| `true` | The technique **replaces** the liquid. It draws first (`PreDraw...` returns false when it drew), then the bare glass is drawn on top. The technique may leave cells empty. |

Shader inputs set by `DrawSurface`:

| Parameter | Value |
|---|---|
| `uNoiseTex` | Perlin noise |
| `uGlassTex` | The bare bucket art |
| `Time` | `GlobalTimeWrappedHourly + Type * 3.7 % 60`, offset per item type so neighbouring buckets don't animate in lockstep |
| `TextureSize` | Mask size |
| `PixelSize` | `2` |
| `Scale`, `Speed`, `Strength`, `ColorA`, `ColorB` | From the `LiquidSurface` |
| `Shadow`, `Body`, `Highlight` | From the palette |
| `ShadeRange` | `(darkest, range)` from the bake |
| `LiquidBounds` | `(minX, minY, maxX, maxY)` of the mask |

`DrawSurface` returns `false` (so the normal sprite draws) whenever anything isn't ready: no surface, assets not loaded, metrics missing, the effect or technique not found. A missing technique therefore degrades silently to the plain baked bucket.

For dropped items it positions the mask so it lines up with how `Main.DrawItem` places the sprite. After drawing it nulls the noise and glass textures on the effect (the FNA disposal gotcha described in [Liquid Rendering and Shaders](Liquid-Rendering-and-Shaders#performance-notes-and-gotchas)).

---

## Tooltips and defaults

**Defaults set by `SetDefaults`:** 20 x 24, `maxStack = Item.CommonMaxStack`, `useTurn`, `autoReuse`, `consumable`, `useAnimation 15`, `useTime 10`, `useStyle = Swing`.

**`SetStaticDefaults`:**

- `IsLavaImmuneRegardlessOfRarity` (so a dropped bucket survives lava)
- `AlsoABuildingItem`
- `DuplicationMenuToolsFilter`
- Journey mode sacrifice count of **5**
- (A shimmer transform to a "Bottomless Bucket" is present but commented out.)

**Tooltip:** `ModifyTooltips` removes the standard "Consumable" line and adds two lines:

| Line | Text |
|---|---|
| `LiquidTooltip0` | Localized `LiquidTooltips.LiquidTooltip0` followed by the internal liquid's display name |
| `LiquidTooltip1` | Localized `LiquidTooltips.LiquidTooltip1` |

Add both localization keys, and an item name/tooltip entry per bucket class.

---

## The acid buckets

Defined in `AcidBuckets.cs`, all in `TrelamiumIII.Content.Liquids`. Palettes are Shadow / Body / Highlight.

| Item class | Internal liquid | Template | Shadow | Body | Highlight |
|---|---|---|---|---|---|
| `AcidBucket` | Acid | Honey | (0, 128, 0) | (157, 226, 29) | (217, 244, 121) |
| `AquaFortisBucket` | Aqua Fortis | Lava | (96, 74, 9) | (128, 102, 0) | (203, 184, 95) |
| `AquaRegiaBucket` | Aqua Regia | Lava | (111, 46, 21) | (208, 132, 38) | (225, 135, 36) |
| `BlueVitriolBucket` | Blue Vitriol | Lava | (21, 34, 70) | (31, 135, 169) | liquid tint |
| `GreenVitriolBucket` | Green Vitriol | Lava | (0, 60, 0) | (19, 159, 132) | liquid tint |
| `SpiritOfSaltBucket` | Spirit of Salt | Standard | (175, 167, 90) | (220, 206, 141) | liquid tint |
| `OilOfVitriolBucket` | Oil of Vitriol | Lava | (87, 75, 38) | (209, 193, 120) | (224, 215, 184) |

All seven set `Surface => null!`, so none draw an animated pattern. **There are no buckets for the gold solutions**; those are made by item reaction.

---

## Gotchas

- **`Surface => null!`.** The base property is `LiquidSurface?` and returns `null` by default. The acid buckets override it with a non-nullable `LiquidSurface` and `null!`, which compiles but is redundant. You can delete those overrides.
- **Two palette types.** `BucketItem.cs` defines `BucketLiquidPalette` (with `Water` and `Around(...)` helpers), but `Palette` uses `LiquidPalette` from `Core.Alchemy`. The bucket-local record is currently unused by `BucketItem`. Its XML doc still refers to `BottleTemplate`, from when it was shared with bottles.
- **`ModifyTooltips` assumes a "Consumable" line.** It calls `FindIndex` then `RemoveAt` without checking for `-1`. If an item ever lacks that line (for example `consumable` is turned off), `RemoveAt(-1)` throws. A guard (`if (index >= 0)`) fixes it.
- **Baking is client only and deferred.** Until `Bake` runs, the item texture is a loading-state asset. Don't read `TextureAssets.Item[Type]` early.
- **One liquid type per item type.** The pickup swap only changes the bucket for the *current* `Liquid.Type`, so each internal liquid needs its own bucket class to be pickable as itself.
