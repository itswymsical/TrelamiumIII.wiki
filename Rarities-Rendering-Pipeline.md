How a `RarityStyle` actually reaches the screen: the order things draw in, how the `SpriteBatch` is switched and restored, how text is laid out and painted glyph by glyph, and how a shader gets onto the item sprite.

You do not need this page to *use* Rarities. Read it when a flair draws in the wrong place or order, when you are writing a name painter, or when you want to know what a style costs. For the user-level guide see [Rarities-Overview](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Overview).

---

## Contents

1. [Three draw jobs](#1-three-draw-jobs)
2. [The name pipeline](#2-the-name-pipeline)
3. [SpriteBatchState and RarityBatch](#3-spritebatchstate-and-raritybatch)
4. [GlyphLayout](#4-glyphlayout)
5. [TextPainter](#5-textpainter)
6. [TextStyle and TextOutline](#6-textstyle-and-textoutline)
7. [GlyphMotion](#7-glyphmotion)
8. [The sprite pipeline](#8-the-sprite-pipeline)
9. [Where fields plug in](#9-where-fields-plug-in)

---

## 1. Three draw jobs

| Job                  | Entry point                                                | Space                       | Flair hooks used                                      |
| -------------------- | ---------------------------------------------------------- | --------------------------- | ----------------------------------------------------- |
| **Name text**        | `PreDrawTooltipLine` (the `ItemName` line) or `RarityText.Draw` | The drawing batch's space, interface space for tooltips | `UnderName`, `PaintName`, `OverName` |
| **Slot sprite**      | `PreDrawInInventory` / `PostDrawInInventory`               | The slot's batch            | `UnderSprite`, `SpriteShader`, `OverSprite`           |
| **World sprite**     | `PreDrawInWorld` / `PostDrawInWorld`, plus `Update`        | The game view               | `UnderSprite`, `SpriteShader`, `OverSprite`, `UpdateWorldItem` |

All three follow the same shape: **behind, the thing itself, in front.**

## 2. The name pipeline

```mermaid
flowchart TD
    A["PreDrawTooltipLine<br/>ItemName line"] --> B{"flairs present<br/>or non-vanilla Text?"}
    B -- no --> V["vanilla draw"]
    B -- yes --> C["RarityText.Draw"]
    C --> U["Under pass<br/>flairs overriding UnderName"]
    U --> P{"style has a<br/>name painter?"}
    P -- yes --> PN["painter.PaintName"]
    P -- no --> DP["TextPainter.DrawPlain<br/>with style.Text"]
    PN --> O["Over pass<br/>flairs overriding OverName"]
    DP --> O
```

1. The renderer builds a `RarityNameContext` from the tooltip line: position, scale, rotation, origin, the line's colour (`OverrideColor ?? Color`), the shared `TooltipKey`, and the item. Building it fetches the string's [`GlyphLayout`](#4-glyphlayout) from the cache.
2. **Under pass.** For each flair, in list order, that overrides `UnderName`: switch the batch (see [§3](#3-spritebatchstate-and-raritybatch)), call it.
3. **Paint.** `RarityStyle.NamePainter` is the *first* flair with `PaintsName`. If there is one, it paints. Otherwise `TextPainter.DrawPlain` draws the name the way vanilla would, with the style's `Text`.
4. **Over pass.** The same walk with `OverName`.

Because every pass walks `Flairs` in list order, **earlier flairs sit further back** on both sides of the text.

A flavour line takes a shorter route: `PreDrawTooltipLine` hands a `RarityFlavor` line straight to `DrawPlain` with the style's `FlavorText`, and only if one is set.

### One pass in detail

```csharp
SpriteBatchState home = SpriteBatchState.Capture(spriteBatch);   // the caller's state
SpriteBatchState current = home;

foreach (RarityFlair flair in style.Flairs)
{
    if ((flair.Hooks & hook) == 0)
        continue;                                                 // doesn't override this hook

    RarityBatch.Switch(spriteBatch, ref current,
        flair.ManagesOwnBatch ? home : home.With(flair.Blend));

    flair.UnderName(ctx);                                         // or OverName
}

RarityBatch.Switch(spriteBatch, ref current, home);               // hand the batch back
```

## 3. SpriteBatchState and RarityBatch

Everything in Rarities that restarts a batch does it through two things: `SpriteBatchState` (from `TrelamiumIII.Core.Graphics`) and the internal helper `RarityBatch`.

`SpriteBatchState` is a value that captures everything a batch was begun with: sort mode, blend, sampler, depth, rasteriser, effect and transform. It supports `Capture(spriteBatch)`, `Begin(spriteBatch)`, `with` expressions and equality.

| `RarityBatch` member                                  | Does                                                                                                               |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `state.With(blend, sort = Deferred, effect = null, sampler = null)` | A copy of the state with a different blend, sort and effect. **The sampler is kept unless one is given.** The effect is **cleared** unless one is given. |
| `Restart(spriteBatch, state)`                         | `End()` the active batch and begin `state`.                                                                        |
| `Switch(spriteBatch, ref current, next)`              | `Restart` into `next` **unless it equals `current`**, then record it as current.                                   |

The equality check in `Switch` is what makes consecutive flairs with the same blend share a batch instead of restarting it.

> [!IMPORTANT]
> Every Rarities draw path ends by switching back to the state it **captured on entry**. A flair that restarts the batch itself (`ManagesOwnBatch`) must do the same, or everything drawn after it is silently drawn in the wrong state.

## 4. GlyphLayout

`GlyphLayout.For(font, text)` works out where every glyph of a string lands, **the way `DynamicSpriteFont` draws it**, plus two things the font's line box does not give: the **ink bounds** and the **baseline**. It is what lets a flair emit from the glyphs rather than from a rectangle.

| Member       | Meaning                                                                                       |
| ------------ | --------------------------------------------------------------------------------------------- |
| `Glyphs`     | `TextGlyph[]`: glyphs **with ink**, in string order. Whitespace and line breaks produce none. |
| `Size`       | The line box, as `MeasureString` reports it.                                                  |
| `InkMin`, `InkMax` | Top-left and bottom-right of the tightest box around all glyph ink.                     |
| `Baseline`   | Distance from the line-box top to the first line's baseline.                                  |

A `TextGlyph` carries `Character`, `Index` (its index **in the string**, whitespace included), `Texture` (the font page), `Source` (its rectangle in that page), `Position` (top-left of the glyph quad from the draw position, in unscaled font pixels), plus `Size` and `Center`.

How it is computed, mirroring `DynamicSpriteFont.InternalDraw`:

- A pen advances along the line. A glyph's quad sits at `pen + padding`; the pen then moves by the glyph's width and right bearing.
- **Character spacing** is added between glyphs, and a **negative left bearing is ignored at a line start**.
- `\n` moves the pen down a `LineSpacing` and back to the left; `\r` is skipped.
- A character the font lacks uses its default character data.
- The **baseline** is read off the letter `H` (its padding plus glyph height), because fonts carry no ascent metric. It falls back to `LineSpacing × 0.75`.
- If nothing has ink, the ink box collapses to the baseline across the line's width.

The `Index` is why per-character effects stay in phase across spaces: `GradientNameFlair` and `GlyphMotion` use `glyph.Index`, not the glyph's position in the `Glyphs` array.

**Cache.** Layouts are cached by `(font, text)`. At **128** entries the whole cache is cleared. It is also cleared on unload.

> [!NOTE]
> **Plain text only.** A layout treats every character literally. Colour codes and other chat tags are not interpreted. A name drawn by a **painter flair** therefore shows such tags as characters; the vanilla-style `DrawPlain` path handles them properly.

## 5. TextPainter

`TextPainter` draws text as an **outline pass, then a body pass**, glyph by glyph, each in its `TextStyle` blend, and puts the caller's batch back.

| Member                                                                 | Does                                                                                                                                  |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `Prepare(layout, color)`                                               | Returns a span of `GlyphDraw`, one per glyph, from a **shared buffer**, each set to `Scale = 1` and your colour. Draw before preparing again. |
| `Draw(ctx, draws, style, bodyEffect = null, parameters = null)`        | Draws a `RarityNameContext`'s text with per-glyph `draws`.                                                                            |
| `Draw(batch, layout, position, scale, rotation, origin, draws, style, …)` | The same without a context, for any batch.                                                                                         |
| `DrawPlain(batch, font, text, position, color, rotation, origin, scale, style)` | Draws a string as a vanilla tooltip line would, colour codes included, with the style's outline and blends.                  |

A painter flair's job is therefore small: **prepare, fill in each glyph's `GlyphDraw`, draw.**

```csharp
Span<GlyphDraw> draws = TextPainter.Prepare(ctx.Layout, Color.White);

for (int i = 0; i < draws.Length; i++)
{
    ref GlyphDraw draw = ref draws[i];
    int index = ctx.Layout.Glyphs[i].Index;

    draw.Color = /* per-glyph colour, times ctx.Color.A / 255f */;
    draw.Offset.Y += /* per-glyph motion */;
}

TextPainter.Draw(ctx, draws, Text ?? ctx.Style.Text);
```

> [!WARNING]
> `Prepare` hands out **one shared, non-reentrant buffer**. Fill it and draw it before anything else can call `Prepare`. The buffer starts at 64 glyphs and doubles when it has to grow.

### `GlyphDraw`

| Field      | Meaning                                                                             |
| ---------- | ----------------------------------------------------------------------------------- |
| `Offset`   | Added to the glyph's position, in the batch's pixels.                               |
| `Scale`    | Multiplies the text scale, **about the glyph's centre**.                            |
| `Rotation` | Radians about the glyph's centre, on top of the text's rotation.                    |
| `Color`    | Body colour. **The outline uses its alpha.**                                        |

### What a draw does

For each glyph the centre is `Transform(glyph.Center × scale, T) + position + draw.Offset`, where `T` is *translate by −origin × scale, then rotate by the text's rotation*: the same transform `DynamicSpriteFont` builds. The glyph quad is drawn about its own centre at `scale × draw.Scale` and `rotation + draw.Rotation`.

1. **Outline pass** (if the style has an outline): every glyph is drawn at every outline offset around its centre, in `OutlinePassBlend`, deferred, with the outline's colour times the glyph's alpha. No shader is bound.
2. **Body pass**: every glyph at its own centre in `BodyPassBlend`.
3. The caller's batch is restored.

### Per-glyph shaders

With a `bodyEffect` the body pass runs in **immediate mode**, so parameters can change **between glyphs**. Before each glyph the painter sets:

| Parameter       | Value                                                          |
| --------------- | -------------------------------------------------------------- |
| `uImageSize0`   | Size of the glyph's font page, in pixels.                      |
| `uSourceRect`   | The glyph's rectangle in that page: `(X, Y, Width, Height)`.   |
| `uGlyphPosition`| The glyph's top-left in text pixels.                           |

then calls your optional `GlyphParameters(effect, in glyph, in draw)`. The outline pass never uses the effect.

### `DrawPlain`

- A **vanilla** `TextStyle` goes straight to the game's own `ChatManager.DrawColorCodedStringWithShadow`.
- Anything else parses the string into snippets and draws it as an outline pass (the outline colour, ignoring snippet colours) then a body pass (snippet colours), switching blends as the style says.

## 6. TextStyle and TextOutline

`TextStyle` is a record: an optional outline pass under the body pass, each with its own blend.

| Property       | Default                    | Meaning                                                                          |
| -------------- | -------------------------- | -------------------------------------------------------------------------------- |
| `Outline`      | `TextOutline.Vanilla`      | `null` draws no outline.                                                         |
| `Blend`        | `BlendState.AlphaBlend`    | Blend for both passes unless overridden below.                                   |
| `OutlineBlend` | `null`                     | Overrides `Blend` for the outline pass.                                          |
| `BodyBlend`    | `null`                     | Overrides `Blend` for the body pass.                                             |

`TextStyle.Vanilla` is the default. `IsVanilla` is a record-equality test against it, so **a style you build that equals the defaults is treated as vanilla** and takes the cheap path.

`TextOutline` is also a record:

| Property     | Default | Meaning                                                                                                     |
| ------------ | ------- | ----------------------------------------------------------------------------------------------------------- |
| `Color`      | `Black` | Multiplied by the text's alpha.                                                                             |
| `Spread`     | `2`     | Distance of the outer ring in the batch's pixels. **Not** multiplied by the text scale.                     |
| `Directions` | `4`     | Copies per ring, clamped to 1 to 16.                                                                        |
| `Rings`      | `1`     | Rings evenly spaced out to `Spread`, clamped to 1 to 4. Above 1 fills the gaps a wide spread leaves.        |

**Directions.** `4` is vanilla's cardinal set. `8` adds the four diagonals at `(±1, ±1)`, pixel-aligned. Any other count is spaced evenly around a circle.

**Cost.** Each glyph is drawn `Directions × Rings` times for the outline, plus once for the body. The default is 4 + 1; the ceiling is 16 × 4 = **64** (`MAX_OFFSETS`) + 1. A long name at the ceiling is a lot of quads every frame, so widen with `Rings` only as far as the look needs.

## 7. GlyphMotion

A `GlyphMotion` record animates glyphs for painter flairs. **Each effect is off at zero.** A painter calls `Motion?.Apply(ref draw, index, time)` for each glyph.

| Effect    | Properties (defaults)                                                                                      | Formula                                                                                |
| --------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **Wave**  | `WaveAmplitude` (0), `WaveSpeed` (4), `WavePhasePerGlyph` (0.4)                                            | `Offset.Y += sin(time × WaveSpeed + index × WavePhasePerGlyph) × WaveAmplitude`        |
| **Shake** | `ShakeAmplitude` (0), `ShakeInterval` (0.05)                                                               | `Offset += (noise(index, step, 0), noise(index, step, 1)) × ShakeAmplitude`, where `step = floor(time / ShakeInterval)` |
| **Pulse** | `PulseAmplitude` (0), `PulseSpeed` (3), `PulsePhasePerGlyph` (0.5)                                         | `Scale *= 1 + sin(time × PulseSpeed + index × PulsePhasePerGlyph) × PulseAmplitude`    |

The shake noise is a **hash** of the character index, the step and the axis, mapped to −1..1, so a jitter **holds for its interval with no stored state**.

## 8. The sprite pipeline

```mermaid
sequenceDiagram
    participant G as Game
    participant R as RarityRenderer
    G->>R: PreDrawInInventory or PreDrawInWorld
    R->>R: Under pass, then bind the sprite shader if any
    R-->>G: true, so the game draws the sprite itself
    G->>G: vanilla sprite draw, through the shader
    G->>R: PostDrawInInventory or PostDrawInWorld
    R->>R: Restore the batch, then Over pass
```

### Pre

1. Run the **under-sprite pass** (`UnderSprite` flairs).
2. Mark the shader batch closed.
3. Look for the first flair with a `SpriteShader` (`RarityStyle.SpriteShaderSource`) and its `Asset.Value`. **If there is none, or the asset has not loaded, return `true` and leave the batch alone.**
4. Call that flair's `ApplySpriteShader(effect, ctx)` to fill in parameters.
5. Remember the current batch (`shaderHome`), restart into `home.With(AlphaBlend, Immediate, effect)`, mark the shader batch open, return `true`.

### Post

1. If the shader batch is open, restart into `shaderHome` and mark it closed.
2. Run the **over-sprite pass** (`OverSprite` flairs).

**Why the game still draws the sprite.** Both hooks return `true`, so the sprite is drawn by the game itself, through the bound effect. That keeps animation frames and world bobbing without Rarities having to reproduce either. The cost is that the batch binds the item's **whole texture**, so `uv` spans the sheet rather than the frame. `SpriteShaderFlair` supplies `uSourceRect` and `uImageSize0` so a shader can correct for it.

**Why the open flag is tracked, not derived.** A shader that is still loading opens no batch, so the post pass cannot infer from the style whether it has one to close. `RarityRenderer` is `InstancePerEntity`, so `shaderHome` and `shaderBatchOpen` are kept per item instance, and pre and post always see the same ones.

### The sprite contexts

| Surface   | `Center`                                                   | `SpriteSize`                                                                                                  | `Rotation` |
| --------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ---------- |
| **Slot**  | `position + (frame.Size / 2 − origin) × scale`: where vanilla puts the frame's centre for the origin it was given | `frame.Size × scale`                                       | `0`        |
| **World** | `item.Center − Main.screenPosition`                        | The drawn size of the item's **current animation frame** (or the whole sheet) `× scale`. `Entity.Size` is the hitbox, not the picture. | as drawn   |

## 9. Where fields plug in

Field flairs are ordinary flairs that override all four draw hooks (`UnderName`, `OverName`, `UnderSprite`, `OverSprite`) and choose one side per `InFront`. They also set `ManagesOwnBatch`, so they draw in the caller's state. Two extra hooks into the game make them work, both in `FlairFieldSystem`:

| Hook                                  | Does                                                                                         |
| ------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ModSystem.UpdateUI`                  | Advances `Ticks` and ticks every field: spawn, then update.                                  |
| `On_Main.CheckMonoliths` (after orig) | Advances `DrawFrame` and, outside the main menu, lets fields build render targets.           |

The full story is in [Rarities-Flair-Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Fields#3-the-frame-lifecycle). The gas fields' target format and world-anchoring in the world layer are covered by [Fields-Rendering-Pipeline](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Rendering-Pipeline).

---

**Next:** [Rarities-Reference](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Reference) · [Rarities-Flair-Authoring](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Authoring) · [Rarities-Flair-Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Fields)
