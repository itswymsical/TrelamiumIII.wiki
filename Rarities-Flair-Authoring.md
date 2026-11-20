A **flair** is one visual behaviour of a [`RarityStyle`](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Overview#6-raritystyle-in-brief): a halo, a gradient, a shader, drifting leaves. This page covers what a flair is allowed to do, how the renderer calls it, the built-ins, recipes for common looks, and how to write your own.

If you have not read [Rarities-Overview](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Overview) yet, start there. For gas, metaballs and particles specifically, see [Rarities-Flair-Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Fields).

---

## Contents

1. [What a flair is](#1-what-a-flair-is)
2. [The members](#2-the-members)
3. [How hooks are detected](#3-how-hooks-are-detected)
4. [Batches and blends](#4-batches-and-blends)
5. [Contexts](#5-contexts)
6. [Built-in flairs](#6-built-in-flairs)
7. [Recipes](#7-recipes)
8. [Worked example: a sprite halo](#8-worked-example-a-sprite-halo)
9. [Author's checklist](#9-authors-checklist)

---

## 1. What a flair is

`RarityFlair` is an abstract class. **Every hook is a no-op by default**, so a flair overrides only what it draws. A flair can decorate:

- the **name**: the item name on the tooltip, or any text drawn through `RarityText`,
- the **sprite in a slot**,
- the **sprite in the world** (a dropped item).

Two things shape how you write one.

**Flairs are shared.** A `RarityStyle` is a singleton, so its flairs are too: one instance serves every item that resolves to that style. Any state a flair keeps is shared by all of them. That is the right shape for stateful content like a gas field (only one tooltip is ever on screen, so one field per rarity rather than one per item), and the wrong shape for anything you would want per item.

**Prefer stateless.** `DriftFlair` is the model: its motion is a *pure function of time and index* with no stored state. That makes it identical on every machine, lets it survive a tooltip closing and reopening without a restart, and costs nothing to keep alive for a rarity nobody is hovering.

## 2. The members

| Member                                         | Kind                 | When it runs                                                                                          | Default            |
| ---------------------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------- | ------------------ |
| `Blend`                                        | virtual property     | The blend the renderer opens around this flair's under and over draws.                                | `BlendState.Additive` |
| `PaintsName`                                   | virtual property     | Whether this flair draws the glyphs itself. Only the first such flair in a style runs.                | `false`            |
| `ManagesOwnBatch`                              | virtual property     | Whether the renderer leaves the batch in the caller's state instead of opening `Blend`.               | `false`            |
| `UnderName(in RarityNameContext)`              | hook                 | Behind the name text.                                                                                 | no-op              |
| `PaintName(in RarityNameContext)`              | hook                 | In place of the vanilla glyph draw. Requires `PaintsName`.                                            | no-op              |
| `OverName(in RarityNameContext)`               | hook                 | In front of the name text.                                                                            | no-op              |
| `UnderSprite(in RaritySpriteContext)`          | hook                 | Behind the item sprite, in a slot or in the world.                                                    | no-op              |
| `OverSprite(in RaritySpriteContext)`           | hook                 | In front of the item sprite, in a slot or in the world.                                               | no-op              |
| `SpriteShader`                                 | virtual property     | An `Asset<Effect>?` bound while the game draws the sprite itself. First flair with one wins.          | `null`             |
| `ApplySpriteShader(Effect, in RaritySpriteContext)` | hook            | Fills in the effect's parameters for this draw. Requires `SpriteShader`.                              | no-op              |
| `UpdateWorldItem(Item)`                        | hook                 | Per tick for an item lying in the world. Clients only.                                                | no-op              |
| `Unload()`                                     | hook                 | Once, on mod unload. Release anything you allocated.                                                  | no-op              |

> [!IMPORTANT]
> `PaintName` only runs if `PaintsName` is `true`, and `ApplySpriteShader` only runs if `SpriteShader` is non-null. Overriding the method without the property is the most common reason a new flair "does nothing".

## 3. How hooks are detected

The renderer does not call every hook on every flair. Each flair gets a `FlairHooks` mask, worked out **once by reflection** and cached, that records which of `UnderName`, `OverName`, `UnderSprite` and `OverSprite` the flair's type overrides. A pass skips flairs whose bit is not set.

What that means for you:

- **Overriding is the whole registration.** There is nothing to subscribe to.
- The mask covers only those four draw hooks. `PaintName`, `SpriteShader`, `ApplySpriteShader`, `UpdateWorldItem` and `Unload` are reached through other routes (the `PaintsName` flag, the first-wins search, the world update).
- A flair that draws on nothing is free on every surface.

## 4. Batches and blends

The renderer owns the `SpriteBatch` while your hook runs. For each pass it captures the caller's state (`home`), then for every flair with the right hook bit it switches the batch:

| `ManagesOwnBatch` | The batch your hook receives                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------------ |
| `false` (default) | `home` with your `Blend`, deferred, **no effect**, and the caller's sampler. Just draw.                            |
| `true`            | `home` exactly. You may restart the batch, but **you must hand it back in that state**, as `PaintName` always must. |

Consecutive flairs that want the same blend **share one batch**. `RarityBatch.Switch` compares the current and wanted state and does nothing when they are equal. After the last flair the batch is switched back to `home`.

> [!NOTE]
> Because the default state drops any effect, a flair never inherits a shader that was bound by the caller. If you need one, bind it yourself and set `ManagesOwnBatch`.

Pick the blend for the job. The default **additive** suits glows, halos and motes (and is why `GhostNameFlair` is quiet by design: its copies *sum*). Return `BlendState.AlphaBlend` for anything that should occlude.

## 5. Contexts

### `RarityNameContext` (name hooks)

Everything is in the **drawing batch's space**: interface space for tooltips.

| Member                         | Meaning                                                                                              |
| ------------------------------ | ---------------------------------------------------------------------------------------------------- |
| `SpriteBatch`, `Style`, `Font` | The active batch, the style being drawn, and the font.                                               |
| `Text`                         | The string.                                                                                          |
| `Layout`                       | A [`GlyphLayout`](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Rendering-Pipeline#4-glyphlayout): per-glyph placement, ink bounds and baseline. |
| `Position`                     | The draw position, as passed to `DrawString`.                                                        |
| `Scale`, `Rotation`, `Origin`  | As passed to `DrawString`.                                                                           |
| `Color`                        | The colour the text resolved to, **alpha included**.                                                 |
| `Key`                          | Identifies this text to fields that keep per-text content.                                           |
| `Item`                         | The item the text belongs to, or `null`.                                                             |
| `TopLeft`                      | `Position - Origin * Scale`: top-left of the line box.                                               |
| `Size`, `Center`, `Bounds`     | The line box with scale applied.                                                                     |
| `InkMin`, `InkMax`             | Top-left and bottom-right of the **glyph ink**. Ignore `Rotation`.                                   |
| `BaselineY`                    | Y of the first line's baseline.                                                                      |
| `Time`                         | Seconds, wrapping hourly (`Main.GlobalTimeWrappedHourly`).                                           |

### `RaritySpriteContext` (sprite hooks)

In the active batch's space: a slot's, or the game view's.

| Member                        | Meaning                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------- |
| `Item`, `SpriteBatch`, `Style` | The item, the batch and the style.                                                           |
| `Center`                      | Where the sprite's centre lands.                                                              |
| `SpriteSize`                  | The drawn size of the sprite's **frame**, scale included.                                     |
| `DrawColor`                   | The colour the game is drawing the sprite with.                                               |
| `Rotation`, `Scale`           | As drawn. `Rotation` is `0` in a slot.                                                        |
| `InWorld`                     | `true` for a dropped item, `false` for an inventory slot.                                     |
| `Time`                        | Seconds, wrapping hourly.                                                                     |
| `Matrix`                      | The transform of the batch the sprite is drawn in.                                            |

**Alpha convention.** Tooltips fade, and slots dim. Name flairs multiply their colour by `ctx.Color.A / 255f`; sprite flairs by `ctx.DrawColor.A / 255f`. Every built-in flair does.

## 6. Built-in flairs

| Flair                | Surfaces                       | Role                                                                                                   |
| -------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `GradientNameFlair`  | Name (paints)                  | Paints the name glyph by glyph through a two-colour ramp that scrolls. Ping-pongs, so no seam.         |
| `FbmNameFlair`       | Name (paints)                  | Paints the name through `TextFbm.fx`: drifting FBM noise through a three-colour ramp. Presets: `Arcane`, `Molten`, `Frost`. |
| `ShaderNameFlair`    | Name (paints)                  | Paints the name through any pixel shader, with per-glyph parameters supplied for you.                  |
| `GhostNameFlair`     | Name (under)                   | A ring of offset additive copies of the name under the glyphs, so it reads as lit from behind.         |
| `DriftFlair`         | Name (over), slot, world       | Sprites drifting across the name and orbiting the item sprite: leaves, embers, motes, ash.             |
| `SpriteShaderFlair`  | Slot, world (shader)           | Binds an effect while the game draws the item sprite, keeping animation frames and world bobbing.      |
| `FieldFlair`         | Name, slot, world              | Places a `FlairField` (metaballs, particles) on the item. See [Rarities-Flair-Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Fields). |

Property tables with defaults: [Rarities-Reference](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Reference#3-name-flairs).

Two rules that trip people up:

- **One name painter.** `GradientNameFlair`, `FbmNameFlair` and `ShaderNameFlair` all set `PaintsName`. Put two in one style and only the **first** paints; the second is outranked. It can still contribute under or over the name.
- **Name painters and tags.** Painters lay out the string glyph by glyph as **plain text**. Colour tags in the string are not interpreted when a flair paints it.

## 7. Recipes

### Restyle a vanilla tier

`RarityStyles` is keyed by the rarity integer, so vanilla tiers work. Register from any load-time hook; there is no `ModRarity` to wait for.

```csharp
RarityStyles.Register(ItemRarityID.Quest, new RarityStyle
{
    Color = new Color(255, 175, 0),
    Flairs =
    [
        new GradientNameFlair { From = new Color(255, 175, 0), To = Color.White, Speed = 0.2f },
    ],
});
```

> [!NOTE]
> Without a painter flair the name keeps the colour the game gave it. To recolour a vanilla tier's name you need a flair that paints the glyphs, as above.

### Share one look between rarities

Register the same `RarityStyle` under several keys. Its flairs are shared, and `RarityStyles.Clear` de-duplicates on unload so each is released once.

```csharp
var shared = BuildCommonLook();
RarityStyles.Register(ModContent.RarityType<AshRarity>(), shared);
RarityStyles.Register(ModContent.RarityType<CinderRarity>(), shared);
```

### Paint the name through noise

```csharp
new FbmNameFlair
{
    Look = FbmLook.Molten with { Bands = 3f },       // FbmLook is a record: start from a preset
    Motion = new GlyphMotion { ShakeAmplitude = 0.5f },
}
```

### Paint the name through your own shader

The painter sets the standard per-glyph and per-draw parameters for you (see [shader parameters](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Reference#7-shader-parameter-contracts)); `Apply` sets your own, once per draw.

```csharp
new ShaderNameFlair
{
    Shader = static () => Assets.Shaders.YourNameShader.Asset,   // lazily resolved
    Apply = static (effect, ctx) =>
    {
        effect.Parameters["uColor"]?.SetValue(ctx.Style.Color.ToVector3());
        effect.Parameters["uSecondaryColor"]?.SetValue(ctx.Style.GlowColor.ToVector3());
    },
}
```

While the shader is not loaded (or on a server) the name draws **plainly in the text colour** instead of vanishing.

### Put a shader on the item sprite

The game still draws the sprite itself, so animation frames and world bobbing are kept. The flair only supplies the effect and its parameters.

```csharp
new SpriteShaderFlair
{
    Shader = static () => Assets.Shaders.YourSpriteShader.Asset,
    Primary = new Color(120, 255, 200),    // uColor, defaults to the style's Color
    Secondary = null,                      // uSecondaryColor, defaults to the style's GlowColor
    Intensity = 0.8f,
    TimeScale = 0.5f,
}
```

> [!IMPORTANT]
> The batch binds the item's **whole texture**, so `uv` spans the sheet, not the frame. For an animated item a shader keying off `uv` sees the strip. Declare `uSourceRect` (and `uImageSize0`) and the flair fills them in so you can correct for it.

### A thicker outline on a plain name

When no flair paints the name, `RarityStyle.Text` decides how it is drawn.

```csharp
Text = new TextStyle
{
    Outline = new TextOutline { Color = new Color(20, 0, 30), Spread = 3f, Directions = 8, Rings = 2 },
},
```

See [TextStyle and TextOutline](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Rendering-Pipeline#6-textstyle-and-textoutline) for what those numbers cost.

### Gas off the name

Place a field flair. The full treatment, including how it ties into [Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Overview), is in [Rarities-Flair-Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Fields#9-recipes).

## 8. Worked example: a sprite halo

A soft additive glow behind the item sprite, in slots and in the world, that breathes slowly.

```csharp
using ReLogic.Content;
using TrelamiumIII.Core.Rarities;

public sealed class SpriteHaloFlair : RarityFlair
{
    /// <summary>Halo diameter as a multiple of the sprite's larger side.</summary>
    public float Size { get; init; } = 1.6f;

    public float Intensity { get; init; } = 0.5f;

    // Blend is inherited: additive, which is what a glow wants.

    public override void UnderSprite(in RaritySpriteContext ctx)
    {
        if (Main.dedServ || Assets.Textures.VFX.RadialGradient.Asset is not { Value: { } glow })
            return;

        float breath = 0.85f + 0.15f * MathF.Sin(ctx.Time * 2f);
        float diameter = MathF.Max(ctx.SpriteSize.X, ctx.SpriteSize.Y) * Size;

        // Read GlowColor, never Glow: it falls back to Color when the style does not care.
        Color tint = ctx.Style.GlowColor * (Intensity * breath * (ctx.DrawColor.A / 255f));

        ctx.SpriteBatch.Draw(glow, ctx.Center, null, tint, 0f, glow.Size() * 0.5f, diameter / glow.Width,
            SpriteEffects.None, 0f);
    }
}
```

Use it like any other flair:

```csharp
Flairs = [new SpriteHaloFlair { Intensity = 0.4f }, new GhostNameFlair()],
```

What the example gets right, and why:

- It overrides **one hook**, so the renderer skips it on every other surface.
- It runs on both **slot and world** drops because `UnderSprite` is called for both. Check `ctx.InWorld` if you want only one.
- It takes the texture from an `Asset` **at draw time**, with a null check, so it cannot lose a load-order race.
- It is **stateless**: a function of `ctx.Time` and the context.
- It leaves the batch alone. The renderer opened additive for it and restores the caller's state after.

## 9. Author's checklist

- [ ] Override only the hooks you draw on.
- [ ] If you override `PaintName`, set `PaintsName => true`. If you override `ApplySpriteShader`, return a `SpriteShader`.
- [ ] Take assets as `Func<Asset<…>>` or resolve them lazily in the hook, and null-check `.Value`.
- [ ] Guard graphics work with `Main.dedServ`. `UpdateWorldItem` is already client-only, but `Unload` is not.
- [ ] Multiply colours by the context's alpha.
- [ ] Use `GlowColor`, not `Glow`.
- [ ] If `ManagesOwnBatch` is `true`, hand the batch back in the state you were given.
- [ ] Remember `ctx.Time` **wraps hourly**: motion that is not periodic over 3600 seconds will hop once an hour. (`GradientNameFlair`'s default `Speed` of `0.35` is a whole number of cycles per hour, so it does not.)
- [ ] Keep per-frame allocations out of hooks; they run every draw, for every styled item on screen.
- [ ] Release anything you allocate in `Unload()`. It is called once, de-duplicated, even if your flair sits in several styles.

---

**Next:** [Rarities-Flair-Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Fields) · [Rarities-Rendering-Pipeline](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Rendering-Pipeline) · [Rarities-Reference](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Reference)
