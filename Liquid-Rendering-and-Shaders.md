How custom liquids are drawn: the tint pipeline, the animated surface system, and the shader techniques in `LiquidSurface.fx` / `LiquidPatterns.fxh`. For the data model see [Liquid Overview](Liquid-Overview).

## Contents

1. [Two layers](#two-layers)
2. [Layer 1: tint](#layer-1-tint)
3. [Layer 2: animated surfaces](#layer-2-animated-surfaces)
4. [The LiquidSurface record](#the-liquidsurface-record)
5. [Opting a liquid into a surface](#opting-a-liquid-into-a-surface)
6. [How the surface system draws](#how-the-surface-system-draws)
7. [Shader reference: LiquidSurface.fx](#shader-reference-liquidsurfacefx)
8. [Shader reference: LiquidPatterns.fxh](#shader-reference-liquidpatternsfxh)
9. [Writing a new technique](#writing-a-new-technique)
10. [Pocket rendering](#pocket-rendering)
11. [Performance notes and gotchas](#performance-notes-and-gotchas)

---

## Two layers

| Layer | Always on? | Mechanism |
|---|---|---|
| **Tint** | Yes | Grayscale liquid textures multiplied by `InternalLiquid.Tint` |
| **Animated surface** | Opt-in | A pixel shader drawn over the composited water every frame |

A liquid needs no art to look distinct: pick a tint. Add a surface when you want motion, bubbles, strands or sheen.

---

## Layer 1: tint

The tint is applied in every place Terraria draws liquid:

| Where | How |
|---|---|
| Normal liquid quads | IL patch on `LiquidRenderer.DrawNormalLiquids` (`LiquidInternalSystem.TintNormalLiquids`) inserts a call after `Lighting.GetCornerColors`, which multiplies the four vertex colours by the tile's internal liquid tint. |
| Slopes | `CustomLiquid.PreSlopeDraw` (or `VanillaConditionGlobalLiquid.PreSlopeDraw` for vanilla types). |
| Retro liquid style | `RetroDrawEffects` multiplies `drawData.liquidColor`. |
| Waterfalls | One `InternalLiquidfall` (`ModWaterfallStyle`) per internal liquid, whose `ColorMultiplier` multiplies RGB by the tint. |
| Map | `MapColor` (tint x grey 150 by default), one map entry per static internal liquid. |
| Light | `ModifyLight` takes the per-channel maximum of the existing light and `InternalLiquid.Light`. |

The multiply is component-wise on RGB and keeps the original alpha (`CustomLiquid.Multiply`). Because of that:

- Author liquid textures in **grayscale**.
- A very dark tint produces a very dark liquid. Tune it against `LiquidRenderer.DEFAULT_OPACITY[Type]` and `SlopeOpacity`.
- If the IL patch can't find its target (a game update changed the method), the log shows *"Could not patch LiquidRenderer.DrawNormalLiquids; liquid conditions will draw untinted."* and tint silently stops working for normal quads.

The tile used for a half block or slope may hold no liquid of the type. `InternalLiqAt` then borrows the tint of a neighbouring liquid tile so edges don't flash the default colour.

---

## Layer 2: animated surfaces

### Interfaces

```csharp
public interface ILiquidSurface
{
    LiquidSurface Surface { get; }
    Color SurfaceTint(int i, int j) => Color.White;   // the shader's Tint at this tile
    bool HasSurface(int i, int j) => true;            // skip some tiles entirely
}

public interface IInternalLiquidSurface : ILiquidSurface
{
    LiquidSurface? SurfaceAt(int i, int j);           // per-tile surface, or null for none
}
```

| Use... | When |
|---|---|
| `ILiquidSurface` | Every internal liquid of the type shares one surface. |
| `IInternalLiquidSurface` | Each internal liquid has its own look. Typically returns `InternalLiquid.Surface` at the tile, with `ILiquidSurface.Surface` as the fallback. |

Either interface can be put on a `ModLiquid` **or** on a `CustomLiquidSet` subclass of a vanilla liquid. `LiquidSurfaceSystem.PostSetupContent` builds a per-type lookup array, checking the `ModLiquid` first and then the `CustomLiquidSet`.

`HasSurface` is useful when only some tiles should draw (for example one internal liquid without a surface).

---

## The LiquidSurface record

```csharp
public sealed record LiquidSurface(string Technique)
{
    public Vector3 ColorA   { get; init; } = Vector3.One;
    public Vector3 ColorB   { get; init; } = Vector3.Zero;
    public float   Scale    { get; init; } = 1f;
    public float   Speed    { get; init; } = 1f;
    public float   Strength { get; init; } = 1f;
}
```

| Field | Effect |
|---|---|
| `Technique` | Name of a technique in `LiquidSurface.fx`: `Brine`, `Oil`, `Acid`, `Ripple`. |
| `ColorA`, `ColorB` | Look-specific palette (RGB 0 to 1). Meaning depends on the technique. |
| `Scale` | Pattern size multiplier. `1` is the authored size. |
| `Speed` | Animation speed multiplier. |
| `Strength` | Overall opacity multiplier. |

It is a **record**, so two surfaces with equal values are equal. The system batches draws by `(Surface, Tint)`, so identical surfaces share a draw call.

Example from the acid liquid:

```csharp
public LiquidSurface Surface { get; } = new("Acid") { Strength = 0.8f };
public Color SurfaceTint(int i, int j) => InternalLiqAt(i, j).Tint;
```

The acid technique multiplies its bubbles and web by `Tint`, so every acid variant gets its own colour from one shared surface.

---

## Opting a liquid into a surface

1. Implement `ILiquidSurface` (or `IInternalLiquidSurface`) on your `CustomLiquid`.
2. Give it a `LiquidSurface` naming an existing technique.
3. Return a `SurfaceTint` if the look should follow the internal liquid colour.

That's it. `LiquidSurfaceGlobalLiquid.PostDraw` feeds the system every visible liquid tile, so no other registration is needed.

---

## How the surface system draws

Vanilla re-renders the water target only every fourth frame, but the animation must update every frame. `LiquidSurfaceSystem` handles that in three steps.

**1. Collect (during vanilla's water render).**
`On_Main.DrawWaters` clears the batches at the start of each non-background pass. For every liquid tile drawn, `LiquidSurfaceGlobalLiquid.PostDraw` calls `LiquidSurfaceSystem.Collect`, which:

- Ignores background draws and types with no surface or `HasSurface == false`.
- Picks the surface (`SurfaceAt` for `IInternalLiquidSurface`, else `Surface`).
- De-duplicates by tile position, because liquids draw once per active water style.
- Skips empty source rectangles.
- Records the **visible world rectangle** (tile origin plus the cache's `LiquidOffset`, sized to the cache's source rectangle) and an opacity byte, into a batch keyed by `(surface, tint)`.

**2. Draw (every frame).**
`IL_Main.DoDraw` is patched in two places so `DrawSurfaces` runs right after the water target is drawn and after the direct-to-screen `DrawWaters(false)` call. For each batch it:

- Selects the technique and sets `Tint`, `ColorA`, `ColorB`, `Scale`, `Speed`, `Strength`.
- Begins a sprite batch with `LinearWrap` sampling and the effect.
- Draws the **Perlin noise texture** into each rectangle. The source rectangle is the quad's *world* rectangle, so `uv * NoiseSize` equals world position and patterns stay locked to the world as the camera moves.
- Passes light and edge opacity through the vertex colour: **RGB = `Lighting.GetColor` of the tile (read at draw time), A = the liquid's edge opacity**.

**3. Restore.**
It nulls the cell texture parameter (see gotchas) and restarts the batch with default state.

Global shader parameters set per frame: `Time` (`Main.GlobalTimeWrappedHourly`), `NoiseSize` (noise texture width), `PixelSize = 2`, and `uCellTex` (the Voronoi noise).

Quads off screen (view padded by 32 px) are skipped.

If an IL target isn't found, a warning is logged (*"Could not find the water target draw..."* or *"...draw-to-screen DrawWaters call..."*) and surfaces won't draw in that path.

---

## Shader reference: LiquidSurface.fx

One pixel shader per technique, all `ps_3_0`.

### Parameters

| Name | Type | Meaning |
|---|---|---|
| `NoiseSampler` (s0) | `sampler2D` | Wrapping Perlin noise. Red channel is the value. Bound by the sprite batch draw. |
| `uCellTex` / `CellSampler` | `texture2D`, wrap + linear | Voronoi cell noise (used by `Acid`). |
| `Time` | float | Seconds (`GlobalTimeWrappedHourly`). |
| `NoiseSize` | float | Pixels across the noise texture. |
| `PixelSize` | float | World pixels per output cell. `2` matches the art grid. |
| `Scale`, `Speed`, `Strength` | float | From `LiquidSurface`. |
| `Tint` | float3 | From `ILiquidSurface.SurfaceTint`. |
| `ColorA`, `ColorB` | float3 | From `LiquidSurface`. |

### Helpers

| Helper | Description |
|---|---|
| `World(uv)` | `floor(uv * NoiseSize / PixelSize) * PixelSize`: the world position snapped to the 2 px art grid. Gives the chunky pixel-art look. |
| `N(p)` | Red channel of the noise at `p`. |
| `Output(rgb, alpha, vertex)` | `alpha = saturate(alpha * Strength * vertex.a)`; returns **premultiplied** `float4(rgb * vertex.rgb * alpha, alpha)`. So every technique is lit by the tile's light and faded by edge opacity automatically. |

### Techniques

| Technique | Look | Uses | Notes |
|---|---|---|---|
| `Brine` | Thin drifting salt strands with occasional crystal glints. | `ColorA` (strand), `ColorB` (background blend). Calls `BrineStrands`. | `Tint` is not used. |
| `Oil` | Thick, slow, heavily warped swirls with a muted thin-film (iridescent) sheen on the crests. | `ColorA`, `ColorB`, `Tint`. | Pattern scale 1400. Alpha about `0.3 * body + 0.22 * sheen`. |
| `Acid` | A drifting web of caustic contour lines plus rising bubbles with rim, faint body and highlight. | `Tint * ColorA` for the base; bubbles blend toward white. | Samples **`CellSampler`** twice for the web. Bubble columns are 16 px wide with a per-column rise speed. |
| `Ripple` | Soft broad ripples: crest lines over a faint body. | `ColorA`, `ColorB`, `Tint`. | Pattern scale 546. Alpha about `body * 0.15 + ripple * 0.65`. |

#### How `Acid` works

- **Web:** two layers of the cell texture at different scales (260 and 190) drift in opposite directions. Contour lines are taken where the cell value is near `0.6`, squared for sharper lines.
- **Bubbles:** the world X is divided into 16 px columns. Each column has a hash-derived rise speed (16 to 44 px/s). Rows are 36 px tall. A hash per `(column, row)` decides presence (`h > 0.6`, about 40%), radius (2.5 to 6), and horizontal position, plus a slight sine wobble. Each bubble draws a 2 px rim, a faint fill, and a small offset highlight.
- **Alpha:** `caustic * 0.5 + rim * 0.85 + fill * 0.2 + spot`.

---

## Shader reference: LiquidPatterns.fxh

A shared header included by `LiquidSurface.fx` (world surfaces) and by `BottleLiquid.fx` (item sprites; not part of this documentation set). Keeping patterns here guarantees a bottle and the pool it came from look identical.

| Function | Signature | Returns |
|---|---|---|
| `Hash` | `float Hash(float2 p)` | Pseudo-random 0 to 1 from a classic sine hash. |
| `BrineStrands` | `float BrineStrands(sampler2D noise, float2 w, float time, float speed, float scale)` | Strand coverage 0 to 1. |

`BrineStrands` builds iso-lines through **two warped noise layers**, stretches them flat (pattern size `900 x 420`), drifts them slowly, and breaks them up with a smooth mask so they read as strands rather than full contours. A `Hash`-based step adds the odd glint of a crystal, re-rolled every 2/3 s (`floor(time * 1.5)`). The sampler is passed in so the same function works with whichever noise binding the calling shader uses.

`w` is a position in pixels and `scale 1` is the world size.

---

## Writing a new technique

1. **Add the pixel function** to `LiquidSurface.fx`. Use `World(uv)` for position and finish with `Output(...)` so light, edge opacity and `Strength` all work:

   ```hlsl
   float4 MercuryPass(float4 vertex : COLOR0, float2 uv : TEXCOORD0) : COLOR0
   {
       float2 w = World(uv);
       float t = Time * Speed;
       float n = N(w / (Scale * 600.0) + float2(t * 0.01, 0.0));
       float sheen = 1.0 - saturate(abs(n - 0.55) * 10.0);
       return Output(lerp(ColorB, ColorA, sheen) * Tint, sheen * 0.6, vertex);
   }
   ```

2. **Declare the technique** at the bottom of the file:

   ```hlsl
   technique Mercury
   {
       pass MercurySurface
       {
           PixelShader = compile ps_3_0 MercuryPass();
       }
   }
   ```

3. **Reference it:** `new LiquidSurface("Mercury") { ... }`.

If you want the pattern on bucket sprites as well, put the reusable math in `LiquidPatterns.fxh` and call it from both shaders (as `BrineStrands` is).

Tips:

- Keep outputs **premultiplied**. `Output` does this.
- Keep everything a function of `World(uv)` and `Time`, never of screen position, or patterns will slide with the camera.
- Stay within `ps_3_0` instruction limits. The `Acid` pass is a reasonable upper bound.
- Always scale divisors by `Scale` so authors can tune pattern size without editing the shader.

---

## Pocket rendering

`SubmergedLiquidField` (a `FieldLayer`, `LoadOrder 60`) rebuilds its nodes **every tick** from `SubmergedLiquidSystem.Pockets`:

- Skips pockets outside the view (padded by 64 px).
- Per pocket: one large pinned centre node (radius x 1.3) and **3 lobes** orbiting at `0.45 to 0.6` of the radius, with a slow sine wobble, so the blob breathes.
- `InsideHost` shifts the drawn centre down from the liquid surface and up from the floor so the blob reads as held *inside* the liquid; where the host is too shallow for both, it centres between them.
- Uses the `CheckerField` shader with a **placeholder pink palette** (`ColorA 1, 0.25, 0.85`, etc.). This is deliberate placeholder art.

---

## Performance notes and gotchas

- **Batches key on `(surface, tint)`.** Many different tints means many draw calls (one sprite batch begin/end each). Acid's seven-plus variants all share one surface but each tint is its own batch.
- Collection **de-duplicates by position per frame** (`collected` set), which is what keeps multi-water-style draws from doubling work.
- Quads are stored across frames, with **light read at draw time**, because quads outlive the vanilla water render that collected them.
- **FNA rebinds texture parameters on every `Apply` without checking for disposal.** Both `LiquidSurfaceSystem` and `BucketItem` therefore set texture parameters back to `null` after drawing (`uCellTex`, `uNoiseTex`, `uGlassTex`). Do the same for any texture you bind, or a disposed texture will crash later.
- Surfaces are drawn inside `DoDraw`'s world batch, which the system ends and restarts with default state afterwards.
- Both IL patches fail soft with a log warning. If surfaces or tint vanish after a tModLoader update, check the log first.
