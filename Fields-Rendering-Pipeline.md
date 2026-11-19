How a list of nodes becomes pixels: stamp geometry, multi-target accumulation, channel packing, HDR surfaces, the world-anchored grid, bounds culling, the composite pass, and the supporting surfaces (`WorldFieldTarget`, `Blends`).

This is the internals page. For using the system, see [Fields-Overview](Fields-Overview) and [Fields-Layer-Authoring](Fields-Layer-Authoring). Lookups are in [Fields-Reference](Fields-Reference).

## Contents

1. [Pipeline at a glance](#1-pipeline-at-a-glance)
2. [Stage 1: stamp geometry](#2-stage-1-stamp-geometry)
3. [Stage 2: accumulation](#3-stage-2-accumulation)
4. [Channel layout and recovery](#4-channel-layout-and-recovery)
5. [Surfaces and their lifetime](#5-surfaces-and-their-lifetime)
6. [The world-anchored grid](#6-the-world-anchored-grid)
7. [Bounds and culling](#7-bounds-and-culling)
8. [The composite pass](#8-the-composite-pass)
9. [Shader contracts](#9-shader-contracts)
10. [Supporting surfaces: WorldFieldTarget and Blends](#10-supporting-surfaces-worldfieldtarget-and-blends)
11. [FNA and OpenGL notes](#11-fna-and-opengl-notes)

---

## 1. Pipeline at a glance

```mermaid
flowchart TD
    N["List of FieldNode"] --> G["FieldLayer.BuildStampGeometry<br/>4 FieldStampVertex per node"]
    G --> A["FieldTargetContent.HandleUseReqest<br/>one indexed draw, FieldStamp.fx<br/>additive, multiple render target"]
    A --> D["Density target<br/>coverage, brightness, temperature, age"]
    A --> T["Attribute target<br/>flow x, flow y, bind, variant"]
    D --> C["FieldLayer.CompositeToScreen<br/>sub-rectangle only, GasFbm.fx or custom"]
    T --> C
    C --> S["Screen<br/>then DrawOverlay"]
```

| Stage | Called from | Hook in frame | Cost scales with |
|---|---|---|---|
| Geometry | `AccumulateField` → `HandleUseReqest` | `CheckMonoliths` | Node count |
| Accumulate | same | `CheckMonoliths` | Node count × stamp area |
| Composite | `CompositeToScreen` | `DrawDust` | **Visible rectangle** the nodes cover |

## 2. Stage 1: stamp geometry

`FieldLayer.BuildStampGeometry()` writes one quad per node into `StampVertices` and returns the vertex count. (A count of 0 means "nothing to draw": no nodes, or the stamp texture hasn't loaded.)

### Why a custom vertex

The stamp pass used to go through `SpriteBatch`. A sprite vertex carries **one colour**, which is four channels. Coverage and brightness already used two, so anything else a layer wanted the shader to know had nowhere to go. `FieldStampVertex` carries **two colours**, doubling the budget, and because both ride the *same* vertex they reach the two targets under *identical weight*. That is what makes dividing one by the other a valid way to recover a value (see [section 4](#4-channel-layout-and-recovery)). The reduction in draw calls (one per layer instead of one per node) is real but incidental.

### Vertex layout (28 bytes, `LayoutKind.Sequential`)

| Field | Type | Offset | Element usage | Contents |
|---|---|---|---|---|
| `Position` | `Vector3` | 0 | `Position 0` | Screen position, in pixels (`world − Main.screenPosition`). |
| `Field` | `Color` | 12 | `Color 0` | Coverage plus the channels that ride the density target. |
| `Attributes` | `Color` | 16 | `Color 1` | The second target's channels, under the same weight. |
| `TextureCoordinate` | `Vector2` | 20 | `TextureCoordinate 0` | Quad uv. |

Eight bits per channel is enough: every quantity is a 0..1 fraction read back **above the shader's threshold**, where coverage is solid and the recovering division is nowhere near the fringe that would amplify a quantisation step.

### Quad construction

For each node: `centre = node.Position − screenPosition`, plus two half-extent vectors `along` and `across`:

| Corner | Position | uv |
|---|---|---|
| 0 | `centre − along − across` | (0, 0) |
| 1 | `centre + along − across` | (1, 0) |
| 2 | `centre + along + across` | (1, 1) |
| 3 | `centre − along + across` | (0, 1) |

Triangles are `(0,1,2)` and `(0,2,3)` per quad. Without stretch, `along = (r, 0)` and `across = (0, r)`: an axis-aligned square of side `2r`. With `StampStretch`, the axes are rotated to the node's heading and rescaled area-preservingly (see [Layer-Authoring §6](Fields-Layer-Authoring#6-temperature-flow-stretch-variant-bind)).

### Buffers

- `StampVertices` and `StampIndices` grow in **powers of two** (min 64 quads) and are reallocated only when too small.
- The index pattern never changes, so it is written once per growth rather than per frame.
- Indices are 16-bit (`short`), so one layer's stamp buffer tops out at 65,536 vertices (16,384 quads), far above any realistic budget.

## 3. Stage 2: accumulation

`FieldLayer.AccumulateField()` (from `CheckMonoliths`) first bails if there is no target, no nodes, the game is at the menu, or this is a dedicated server. It then bails if **nothing is visible** (see [section 7](#7-bounds-and-culling)). Otherwise it calls `target.Request()` and `target.PrepareRenderTarget(...)`, which runs `FieldTargetContent.HandleUseReqest`:

1. Resolve the stamp shader (`Assets.Shaders.FieldStamp`, cached statically) and the layer's stamp texture; return silently if either hasn't loaded.
2. Compute `Size()` and `Origin()` for this frame.
3. `FieldSurface.Ensure` both targets (density and attribute), same size, HDR format.
4. `BuildStampGeometry()`. If zero vertices: mark not prepared and return.
5. `SetRenderTargets(density, attributes)`: a **multiple render target**. `Clear(Color.Transparent)`: targets preserve contents between frames, so each build starts clean.
6. Blend = `Accumulate` (below), no depth, `CullNone`.
7. Set `uWorldViewProjection` (see [section 6](#6-the-world-anchored-grid)) and `uStamp`.
8. For each pass: `pass.Apply()`, **then** `device.SamplerStates[0] = layer.StampSampler`, then `DrawUserIndexedPrimitives` of all quads in one call.
9. `SetRenderTargets(null)`; record `BuiltOrigin` and `BuiltSize`; mark prepared.

### Why one draw into two targets

Drawing the nodes twice into two separately bound surfaces *would* encode the same numbers, but only if nothing ever made the passes disagree (a different sampler, a dropped node, a stale budget). An attribute recovered by dividing against a coverage from a **different** pass is *silently wrong rather than visibly broken*. A single draw makes both targets the same blob by construction.

### The accumulate blend

```
ColorSourceBlend = One,  ColorDestinationBlend = One,  ColorBlendFunction = Add
AlphaSourceBlend = One,  AlphaDestinationBlend = One,  AlphaBlendFunction = Add
```

A **plain sum**, with no source-alpha multiply. `BlendState.Additive` is `SourceAlpha, One`, which weights every channel by the stamp's own alpha. That is why alpha could never hold data, and why the field used to accumulate the *square* of a node's coverage. The texture falloff therefore lives in `FieldStamp.fx`, leaving the blend a straight sum of what the shader wrote.

### Sampler ordering

`pass.Apply()` restores the sampler state declared in the effect's own `sampler_state` block. Setting `StampSampler` **after** `Apply` is what makes the layer's filtering choice stick.

## 4. Channel layout and recovery

Everything stamped by a node is multiplied by its **weight** `w`. Default: `w = FieldStamp.Weight(alpha) = clamp(alpha, 0, 1)²`, where `alpha = Life / MaxLife`. A node therefore contributes less as it ages, and fades faster than linearly.

### Density target (`FieldStamp.Field`)

| Channel | Value | Meaning |
|---|---|---|
| **R** | `w` | **Coverage.** The denominator for recovering everything else. |
| **G** | `w × brightness` | World light at the node, 0..1 (max of `Lighting.GetSubLight` RGB, clamped). |
| **B** | `w × temperature01` | Temperature normalised across the layer's `TemperatureRange`. |
| **A** | `w × age` | `age = 1 − alpha`: 0 at spawn, 1 at expiry. |

### Attribute target (`FieldStamp.Attributes`)

| Channel | Value | Meaning |
|---|---|---|
| **R** | `w × (flow.x × 0.5 + 0.5)` | Velocity X, normalised by `FlowReferenceSpeed`, clamped −1..1, **bias-encoded** to 0..1. |
| **G** | `w × (flow.y × 0.5 + 0.5)` | Velocity Y, same encoding. |
| **B** | `w × bind` | 0..1 hold strength (`NodeBind`). Free-drifting is 0. |
| **A** | `w × variant` | 0..1 sub-material (`NodeVariant`). |

Bias-encoding happens inside `FieldStamp.Attributes`, so there is exactly one place the convention lives.

### Recovering a value

Because every channel of every overlapping stamp carries the same weight (and the same falloff), the sums are *coverage-weighted averages*. To read a quantity back, **divide its channel by coverage**:

```
temperature01 = Density.B / Density.R
brightness    = Density.G / Density.R
age           = Density.A / Density.R
flow.x        = 2 × (Attr.R / Density.R) − 1
flow.y        = 2 × (Attr.G / Density.R) − 1
```

An additive sum can't be read back any other way: a bare `B` would increase simply because more nodes overlap.

> [!WARNING]
> **An unbound attribute sampler reads zero, and zero recovers as flow `(−1, −1)`**, not "no flow". This is why `FlowStrength` and `TemperatureBlend` default to `0` and why a layer that hasn't opted in must not reach the attribute sampler at all.

### The overdrive (`FieldStamp.Gain = 1.25`)

Gain makes neighbouring blobs fuse: a node reaching exactly 1.0 at its centre and falling off from there never sums past the cut in the gap to the next one, so the silhouette would separate into circles. Gain is **applied by the shader (`FieldGain` uniform)** and must **not** be folded into stamps. `FieldStamp.Lit`'s `coverage` parameter documents this: passing Gain there is the mistake the constant's remarks describe.

### Other stamp helpers

| Helper | Returns | Use |
|---|---|---|
| `FieldStamp.Brightness(worldPos)` | 0..1 | Max RGB of the sub-light at a world position, clamped. |
| `FieldStamp.Lit(worldPos, coverage)` | `(1, brightness, 0, 1) × coverage` | Vertex colour for world-space stamps (coverage R, brightness G). |
| `FieldStamp.Flat(coverage)` | `(1, 1, 0, 1) × coverage` | Stamps **not** standing in the world (interface-space fields). Brightness pinned open. Passing `Lit` a screen coordinate would sample whatever tile sits at those numbers in world space: wrong in a way that changes as the player walks. |
| `FieldStamp.Weight(alpha)` | `alpha²` | A node's worth. |
| `FieldStamp.Field(...)`, `Attributes(...)` | `Color` | The two channel packers above. |

## 5. Surfaces and their lifetime

### Format: `FieldSurface.Ensure`

```csharp
FieldSurface.Ensure(ref RenderTarget2D? target, GraphicsDevice device, int width, int height)
```

Rebuilds the target if it is missing, disposed, or the wrong size; otherwise leaves it. The target is created with:

| Setting | Value | Why |
|---|---|---|
| Format | `SurfaceFormat.HdrBlendable` | Sums must exceed 1.0 without clamping. |
| Mip maps | off | |
| Depth | `DepthFormat.None` | |
| MSAA | `0` | |
| Usage | `RenderTargetUsage.PreserveContents` | |

The vanilla helper this replaces (`ARenderTargetContentByRequest.PrepareARenderTarget_AndListenToEvents`) takes its format from `PresentationParameters.BackBufferFormat`, **8-bit, which clamps these sums flat the moment two blobs overlap**. It also subscribes to `ContentLost`, a D3D9 lost-device notification **never raised under the OpenGL backend FNA runs here**; the size check in `Ensure` is what actually rebuilds the surfaces.

`FieldSurface.ScreenSize(pixelScale)` returns `(ceil(screenW / scale), ceil(screenH / scale))` for fields that cover the screen. The ceiling matters: an odd size would otherwise drop the last row or column and leave a seam down the edge.

### Freeing: `FieldTargetContent.Free()`

`ARenderTargetContentByRequest.Reset` only drops the reference. The vanilla allocator hung disposal off graphics-device events; `FieldSurface` doesn't, so the layer must hand the surfaces back itself. `Free()` grabs both targets, calls `Reset()`, nulls the attribute reference, and **queues `Dispose` on the main thread** (`Main.QueueMainThreadAction`) for each.

It is called from `FieldLayer.Unload()` and from **idle release** (300 consecutive ticks without nodes).

## 6. The world-anchored grid

The field's texels are tied to the **world**, not the screen. `PixelScale` (default `2`) is **world pixels per texel**.

> [!NOTE]
> `WorldFieldTarget.PixelScale` is a different thing: a divisor on *screen* resolution. See [section 10](#10-supporting-surfaces-worldfieldtarget-and-blends).

**Why world-anchored.** A texel tied to the screen stays the same size as the camera zooms while the tiles around it grow, so at full zoom the field resolves finer than the art around it. And a grid anchored to the screen sits still while the world slides under it, so every pan and every frame of a zoom would change which cell each world point falls in, re-cutting the silhouette. Tied to the world, the zoom simply upscales the field with everything else.

### Formulas

Let `scale = max(PixelScale, 1)`, `half = (screenW, screenH) / 2`, `zoom = GameViewMatrix.Zoom`.

| Quantity | Formula |
|---|---|
| **Target size** | `texel = min(zoom, 1) × scale`; `width = ceil(screenW / texel.x) + 1`, `height = ceil(screenH / texel.y) + 1` |
| **View top-left (world)** | `screenPosition + half − half / zoom` |
| **Origin** (a world texel) | `floor(viewTopLeft / scale)` |
| **World → texel** | `world / scale − origin` |
| **Texel → screen** | `((origin + texel) × scale − screenPosition − half) × zoom + half` |
| **Texel size on screen** | `zoom × scale` |

**Why the size ignores zoom (when ≥ 1).** A size that follows the zoom steps a whole texel at a time while the zoom eases continuously, and every step resizes every texel at once: the field would re-cut on each frame of a zoom and jitter. Zooming in only shows *less* of the world, so the unzoomed size always covers it; texels beyond the view are clipped by the bounds test and cost nothing. For zoom below 1 (not in vanilla, possible with a camera mod) the `min(zoom, 1)` term enlarges the target so the edge isn't cut off.

**Why `+ 1`.** Flooring the view corner onto the grid can start the target up to a texel before the screen does.

**`BuiltOrigin` / `BuiltSize`.** The grid the current contents were actually drawn from. The composite reads **these**, never a freshly computed origin: a grid recomputed later in the frame matches only if nothing moved the camera or zoom in between, and when something has, the whole field slides by the difference.

### Stamp projection (`FieldTargetContent.Transform`)

```
offset  = screenPosition − origin × scale          // folded into one value first
matrix  = Translate(offset) · Scale(1/scale) · OrthographicOffCenter(0, width, height, 0, -1, 1)
```

- No zoom appears here: the target holds the world at `scale` world px per texel; the composite applies zoom when placing it on screen.
- `screenPosition` and `origin` are each large deep in a world; their difference is small and exact. Folding before building the matrix keeps float precision.
- It matches what `SpriteBatch` builds itself: a plain off-centre orthographic with **no half-pixel correction** (FNA targets APIs that don't want one). Half a texel of disagreement would shift every cell the shader quantises to by half a cell.

### Telling the shader about the grid (`ApplyGrid`)

`GasFbm.fx` reconstructs world position from uv as:

```
world = (uv × aspect − half) / Zoom + half + WorldOffset
```

That was written for a target covering exactly the screen. This target covers a world-anchored rectangle instead, but the map is still **affine in uv**, so solving for the `Zoom` and `WorldOffset` that land on the same world position keeps the noise locked to the world with no shader change:

```
halfN       = (screenW / screenH, 1) × 0.5
Zoom        = (screenW / (width × scale), screenH / (height × scale))
WorldOffset = origin × scale / screenH + halfN / Zoom − halfN
FieldTexel  = (1 / width, 1 / height)
```

`ApplyGrid` must run **after** `ApplyScreenParameters`, which writes the screen-covering values.

## 7. Bounds and culling

`FieldBounds(origin, size)` returns the sub-rectangle of the field target that live nodes can possibly cover, in texels, or `Rectangle.Empty`.

Algorithm:

1. For every node: centre in texels (`WorldToTexel`), extent `Radius × (1 + StampStretch) / PixelScale`. Widened by the stretch, or an elongated node would be clipped by a rectangle measured as if round.
2. Take the min/max of all node boxes.
3. Snap outward to **whole texels** (`floor` min, `ceil` max) and add a **4-texel margin**. A half-texel offset here would shift every cell decision by half a cell.
4. **Clip to the view** (not just the target): the target is sized for the unzoomed screen, so zoomed in most of it is off screen.
5. Clip to `[0, width] × [0, height]`. If the result has no area, return `Rectangle.Empty`.

**The margin.** The shader reads one texel out from each cell for its outline test, and the FBM erosion moves the cut line by a fraction of a texel on top of that. Two texels would do; four costs almost nothing and means a tuning change to `NoiseStrength` can't clip the rim.

**What it saves.** The composite used to be a full-screen quad regardless of the cloud. A wisp twenty pixels across paid a screen-wide four-octave FBM plus five field taps per pixel; `discard` ends the shader early but doesn't refund the texture fetches before it, so the only way not to pay was not to rasterise. Now a cloud entirely off-screen costs **nothing** (no accumulate, no composite).

**Two call sites, two grids:**

| Caller | Grid used | Question answered |
|---|---|---|
| `AccumulateField` | `Origin()` / `Size()`, the grid *about to be built* | Is there anything visible worth building? |
| `CompositeToScreen` | `BuiltOrigin` / `BuiltSize`, the grid *last built* | Which part of what I built should I draw? |

Culling applies to the **composite rectangle**. Accumulation still stamps *all* nodes' quads (cheap), but only when at least one is visible.

## 8. The composite pass

`FieldLayer.CompositeToScreen()` (from `DrawDust`):

1. **Guards.** Needs a target, a loaded shader value, and nodes. Needs `target.IsReady` and a non-null `GetTarget()`. Computes `source = FieldBounds(BuiltOrigin, BuiltSize)`; returns if empty.
2. `ApplyScreenParameters(effect, target.TexelSize())`: default uniforms.
3. `target.ApplyGrid(effect)`: overrides `FieldTexel`, `Zoom`, `WorldOffset`.
4. If an attribute target exists, `uAttrTex` is set to it.
5. `Look?.Apply(effect)`.
6. `ApplyShaderParameters(effect)`: the layer's last word.
7. `spriteBatch.Begin(Immediate, CompositeBlendState, PointClamp, DepthStencilState.None, CullNone)`.
8. `BindAdditionalTextures(device)`, then `effect.CurrentTechnique.Passes[0].Apply()`.
9. Draw the **sub-rectangle** `source` of the density target at `target.TexelToScreen(source.TopLeft(), origin)` with scale `target.TexelSize()`.
10. `spriteBatch.End()`; set `uAttrTex` back to **null**; call `DrawOverlay(spriteBatch)`.

**Point sampling** because the field is deliberately half-res and the shader snaps its decisions to the grid; filtering it up would soften exactly the chunky edge intended.

**Position and scale, not a destination rectangle.** A zoomed texel isn't a whole number of pixels, and rounding each edge would stretch the draw off the grid. `SpriteBatch` builds texcoords from the source rectangle against the *whole* texture, so the uv the shader reads is still absolute, and its world reconstruction and neighbour taps need no adjustment for the smaller draw.

**Why `uAttrTex` is nulled.** The effect is shared with draws that never set `uAttrTex`, and FNA binds a sampler parameter's texture on every pass `Apply` **without an `IsDisposed` check**. Held past `Free()`, it hands FNA3D a freed texture: an access violation.

### Default uniforms (`ApplyScreenParameters`)

Called before `Look` and `ApplyShaderParameters`, which may override any of it. Defaults exist because **the effect is shared and an unset parameter keeps the last value written**. A zero `FieldGain` discards every pixel, a zero `NoiseStretch` flattens the FBM, a zero `DepthRange` flattens the body.

| Uniform | Value written | Notes |
|---|---|---|
| `Time` | `Main.timeForVisualEffects / 60` | Seconds. |
| `Aspect` | `screenW / screenH` | |
| `WorldOffset` | `screenPosition / screenH` | Overridden by `ApplyGrid`. |
| `FieldTexel` | `texelSize / (screenW, screenH)` | Overridden by `ApplyGrid`. |
| `Zoom` | `GameViewMatrix.Zoom` | Overridden by `ApplyGrid`. The field bakes zoom into its transform, so a shader reading world position from a screen uv must undo it. |
| `FieldGain` | `1.25` | `FieldStamp.Gain`. |
| `DepthRange` | `1` | `FieldStamp.DepthRange`; `GasLook` may override. |
| `NoiseStretch` | `(1, 1)` | Isotropic noise: gas. A liquid layer sets it. |
| `HighlightAlpha` | `0` | No surface line: gas. |
| `BodyAlphaFloor` | `0.75` | |
| `FlowStrength` | `0` | Both attribute consumers default **off**, so adding them is safe. |
| `TemperatureBlend` | `0` | |

Two `internal static` overloads exist: `ApplyScreenParameters(Effect, int pixelScale)` and `ApplyScreenParameters(Effect, Vector2 texelSize)`. The comments show the shader is also used by an interface-space field that has no attribute target, which is why attribute use must stay opt-in.

## 9. Shader contracts

The `.fx` sources are not part of this folder, so this section documents only what the C# side shows. Treat anything marked *inferred* as such.

### `FieldStamp.fx` (the accumulate pass)

| Item | Set by | Notes |
|---|---|---|
| `uWorldViewProjection` | `FieldTargetContent` | Matrix from [section 6](#stamp-projection-fieldtargetcontenttransform). |
| `uStamp` | `FieldTargetContent` | The layer's radial falloff texture. |
| Vertex inputs | `FieldStampVertex.Declaration` | Position, Color 0 (field), Color 1 (attributes), TexCoord 0. |
| Outputs | | Two render targets (density, attribute). The falloff is applied in this shader. |

### `GasFbm.fx` (the default composite)

| Item | Set by | Notes |
|---|---|---|
| Density target | `SpriteBatch.Draw` | *Inferred:* arrives as the sprite texture (sampler 0). |
| `uAttrTex` | `CompositeToScreen` | Attribute target; only read when flow or temperature is enabled. |
| `uNoiseTex` | `GasLook.Apply` | Tiling noise for erosion. The FBM sampler can't take a null texture, so it is only set once the asset is loaded. |
| Screen/grid uniforms | `ApplyScreenParameters`, `ApplyGrid` | See the table above. |
| Material uniforms | `GasLook.Apply` | See [Layer-Authoring §5](Fields-Layer-Authoring#5-gaslook-reference). |
| `WorldLight` | `GasLook.Apply` (optional) | A layer may also set it per frame from `SampleAverageLight()`. |

A layer with a **different** shader supplies its own parameters in `ApplyShaderParameters`. Because every write goes through `Parameters[...]?`, parameters the effect doesn't declare are skipped silently.

## 10. Supporting surfaces: WorldFieldTarget and Blends

### `WorldFieldTarget`

A general **single-target, sprite-based** accumulator, the surface half of any effect that must know about more than one pixel at a time: a metaball sum thresholded later, a lens that differentiates a mask to find its normal, a glow that blurs. A sprite draw only ever sees the fragment it's on, so none of those can be done from one.

| Member | Default | Meaning |
|---|---|---|
| `PixelScale` | `2` | **Divisor on screen resolution** (1 = full size). Differs from `FieldTargetContent.PixelScale`. |
| `Blend` | `BlendState.Additive` | Note: source-alpha weighted (see [section 3](#3-stage-2-accumulation)). |
| `Sampler` | `PointClamp` | |
| `StampEffect` | `null` | An effect the accumulation is drawn *through*. See below. |
| `Field` | | The finished surface, or `null` until one has been built. |
| `Build()` | | Call from `CheckMonoliths`. Skips on server and menu. Requests and prepares the target. |

**Construction:** `new WorldFieldTarget(Action<SpriteBatch> drawContents)`: the callback draws whatever should accumulate.

**Behaviour.** Each build allocates at `ceil(screen / scale)`, clears to transparent (so an emitter that has just stopped leaves an empty field, not its last), begins a batch with `Immediate` sorting and a custom view matrix, runs `drawContents`, ends and restores the target.

**`StampEffect`.** What goes into the surface isn't always what a sprite looks like. A coverage mask stamped from tile sprites wants the sprite's *alpha* (the true silhouette of a slope or half block), and emphatically not its *colour* (dirt brown, stone grey, which would be read back as data). Replacing the sampled colour with the vertex colour frees the field's colour channels to carry something per stamp. That is the whole mechanism behind **per-tile heat**: the burn needs no second surface, only permission to stop drawing the block's own pigment into the one it has.

**View matrix.** `Main.GameViewMatrix` is built for a full-size surface, so using it directly would put the zoom pivot off-centre and the field would drift from the world as the player zooms. The matrix is rebuilt as `Translate(−screenCentre) · Scale(zoom / scale) · Translate(targetCentre)`. The target centre comes from the target's **real** dimensions, not `screen / scale`: the surface is sized by a ceiling, so where the scale doesn't divide evenly (an odd width at half scale suffices) the two differ by up to half a texel, which is a whole screen pixel of drift at scale 2.

> [!WARNING]
> `WorldFieldTarget` still allocates through the vanilla `PrepareARenderTarget_AndListenToEvents`, i.e. the **back-buffer format**. Per the `FieldSurface` remarks, that clamps sums when stamps overlap. It suits coverage masks; if you need HDR headroom, build the surface through `FieldSurface.Ensure`.

### `Blends`

| State | Colour | Alpha | Use |
|---|---|---|---|
| `PremultipliedAdditive` | `One + One` (Add) | `One + One` (Add) | Straight additive on premultiplied data. Equivalent to `FieldTargetContent`'s private `Accumulate`. |
| `AdditiveColor` | `One + One` (Add) | `Zero + One` (Add): **leaves destination alpha as it was** | Light drawn into a transparent target still adds when that target is later composited premultiplied. |

## 11. FNA and OpenGL notes

Collected from the source comments; each one caused a real bug.

- **No `ContentLost`.** It's a D3D9 lost-device event; FNA's OpenGL backend never raises it. Rebuild by size check instead (`FieldSurface.Ensure`).
- **Sampler state after `Apply`.** Applying a pass restores the effect's own sampler state. Set the layer's filter afterwards.
- **Freed textures stay bound.** FNA binds a sampler's texture on every `Apply` without an `IsDisposed` check. Null out `uAttrTex` after the composite, and dispose targets on the main thread.
- **No half-pixel offset.** FNA targets APIs that don't need one; the stamp projection deliberately omits it.
- **HDR format.** Use `SurfaceFormat.HdrBlendable`; the back-buffer format clamps sums.
- **Rendering state at the hook.** `CheckMonoliths` is the safe place to bind your own targets. After the scene begins, a target change means stealing the current one and restoring it.

---

**Back:** [Fields-Overview](Fields-Overview) · [Fields-Layer-Authoring](Fields-Layer-Authoring) · **Next:** [Fields-Reference](Fields-Reference)
