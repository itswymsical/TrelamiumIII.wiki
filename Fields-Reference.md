Lookup tables and troubleshooting for the Fields system: API cheat sheet, every constant, the type index, a symptom-to-fix table, known quirks in the current source, the reasoning behind key design decisions, external dependencies and a glossary.

For explanations see [Fields-Overview](Fields-Overview), [Fields-Layer-Authoring](Fields-Layer-Authoring) and [Fields-Rendering-Pipeline](Fields-Rendering-Pipeline).

## Contents

1. [API cheat sheet](#api-cheat-sheet)
2. [Constants and defaults](#constants-and-defaults)
3. [Type index](#type-index)
4. [Troubleshooting](#troubleshooting)
5. [Known quirks](#known-quirks)
6. [Design decisions](#design-decisions)
7. [Out-of-scope dependencies](#out-of-scope-dependencies)
8. [Glossary](#glossary)

---

## API cheat sheet

### Finding and using layers

```csharp
FieldSystem.Layers                      // IReadOnlyList<FieldLayer>, composite order
FieldSystem.GetLayer<T>()               // T? : first layer of type T, or null

layer.NodeCount                         // live nodes
layer.ClearNodes()                      // drop all nodes now
```

### Spawning

```csharp
layer.SpawnNode(
    Vector2 worldPosition, Vector2 velocity, float radius, float life,
    float density = -1f, float viscosity = -1f, float temperature = -1f,   // negative = layer default
    int owner = FieldNode.NoOwner, ChemicalPayload? payload = null,
    bool pinned = false, byte variant = 0);

layer.SpawnAnchoredNode(
    Entity host, Vector2 worldPosition, Vector2 velocity, float radius, float life, int anchorTicks,
    float density = -1f, float viscosity = -1f, float temperature = -1f,
    int owner = FieldNode.NoOwner, ChemicalPayload? payload = null, byte variant = 0);
```

### Overridable members of `FieldLayer`

```csharp
// identity / compositing
public virtual int LoadOrder => 100;
protected abstract Asset<Effect> Shader { get; }
protected abstract string TexturePath { get; }
protected virtual BlendState CompositeBlendState => BlendState.AlphaBlend;
protected internal virtual SamplerState StampSampler => SamplerState.PointClamp;
protected virtual GasLook? Look => null;

// node defaults
protected virtual float DefaultDensity => 0.25f;
protected virtual float DefaultViscosity => 0.15f;
protected virtual float DefaultTemperature => 20f;

// physics / lifetime
protected virtual float BuoyancyForce => 0.055f;
protected virtual float GravityScale => 0.07f;
protected virtual float Drag => 0.984f;
protected virtual float LifeDecay => 1f;
protected virtual float EnclosedLifePenalty => 2f;
protected virtual bool PoolsOnFloor => false;
protected virtual int BaseMaxNodes => 400;
protected virtual bool SimulatesHeadless => false;

// encoding
protected virtual Vector2 TemperatureRange => new(0f, 1200f);
protected virtual float FlowReferenceSpeed => 6f;
protected virtual float StampStretch => 0f;
protected virtual float NodeBind(in FieldNode node);       // 1 if anchored or pinned, else 0
protected virtual float NodeVariant(in FieldNode node);    // 0
protected virtual float NodeWeight(in FieldNode node);     // alpha squared
protected virtual void EncodeNode(in FieldNode node, out Color field, out Color attributes);

// lifecycle and hooks
public virtual void Load();
public virtual void Unload();
public virtual void Update();
protected virtual void OnNodeSpawn(ref FieldNode node);
protected virtual void UpdateNode(ref FieldNode node, int index);
protected virtual void ApplyLighting(ref FieldNode node);
protected virtual void OnTileContact(ref FieldNode node, int tileX, int tileY, Tile tile);
protected virtual void OnLiquidContact(ref FieldNode node, int tileX, int tileY, Tile tile);
protected virtual void OnEnclosed(ref FieldNode node);

// composite hooks
protected virtual void ApplyShaderParameters(Effect effect);
protected virtual void BindAdditionalTextures(GraphicsDevice device);
protected virtual void DrawOverlay(SpriteBatch spriteBatch);
```

### Protected helpers

```csharp
Vector3 SampleAverageLight(int samples = 32)               // instance
static bool IsSolidTile(int tileX, int tileY)              // protected internal; out of bounds = solid
static bool HasLineOfSight(Vector2 from, int tileX, int tileY)
static bool HasLiquid(int tileX, int tileY)                // out of bounds = false
```

### `FieldNode` members

```csharp
const int NoOwner = -1;
bool IsAnchored { get; }        // AnchorHost != null && AnchorTicks > 0
float Alpha { get; }            // Life / MaxLife, or 0 if MaxLife <= 0
bool Active { get; }            // Life > 0
bool IsOwnedBy(Player player)   // Owner == player.whoAmI
```

### `FieldStamp` (public static)

```csharp
const float Gain = 1.25f;                 // overdrive; applied by the shader, not by stamps
const float DepthRange = 1f;
float Brightness(Vector2 worldPosition);
Color Lit(Vector2 worldPosition, float coverage);
Color Flat(float coverage);               // for interface-space stamps
float Weight(float alpha);                // alpha squared
Color Field(float weight, float brightness, float temperature, float age);
Color Attributes(float weight, Vector2 flow, float bind, float variant);
```

## Constants and defaults

### Physics and collision (`FieldLayer`)

| Constant | Value | Meaning |
|---|---|---|
| `MAX_STEP` | `8` px | Longest distance between collision tests (half a tile). |
| `MAX_STEPS` | `8` | Cap on substeps per tick. |
| `MAX_SPEED` | `64` px/tick | `MAX_STEP × MAX_STEPS`; velocity is clamped to this. |
| `TILE_SIZE` | `16` px | |
| `RESTITUTION` | `0.02` | Bounce on contact. Gas settles, it doesn't patter. |
| `SPREAD_BASE` | `0.40` | Lateral spread force on floor/ceiling contact, times `(1 − Viscosity)`. |
| Ejection speed | `0.8` px/tick | Vertical speed assigned to a node found inside a solid tile. |
| Viscous drag factor | `0.96` | `Drag` is multiplied by this at `Viscosity = 1`. |
| Pocket jitter | `0.07` | Sideways jitter when blocked left and right. Also costs 1 life. |
| Anchor offset damping | `0.9` | Per-tick multiplier on an anchored node's velocity. |
| Release inheritance | `0.35` | Fraction of host velocity a node takes when it releases. |
| `IDLE_TICKS_BEFORE_RELEASE` | `300` | Empty ticks before the targets are freed. |
| Default `BaseMaxNodes` | `400` | Before the config multiplier. |
| `HasLineOfSight` step | `8` px | Within 8 px of the target returns true immediately. |
| `SampleAverageLight` samples | `32` | |

### Rendering

| Constant | Value | Where | Meaning |
|---|---|---|---|
| `FieldStamp.Gain` | `1.25` | `FieldStamp` | Overdrive so neighbours fuse. |
| `FieldStamp.DepthRange` | `1` | `FieldStamp` | Default field units from threshold to full interior. |
| `PixelScale` | `2` | `FieldTargetContent` | World pixels per field texel. |
| `BOUNDS_MARGIN_TEXELS` | `4` | `FieldLayer` | Slack around node bounds. |
| Minimum geometry capacity | `64` quads | `FieldLayer` | Then doubles. |
| Vertex size | `28` bytes | `FieldStampVertex` | 12 + 4 + 4 + 8. |
| Target format | `HdrBlendable` | `FieldSurface` | |
| Default `BodyAlphaFloor` | `0.75` | `ApplyScreenParameters`, `GasLook` | |

### Presets (`GasLook`)

| | `Threshold` | `NoiseStrength` | `Drift` | `Bands` | `OutlineAlpha` | `BodyAlpha` |
|---|---|---|---|---|---|---|
| Defaults / `Smoke` | 0.22 | 0.32 | (0.05, −0.09) | 4 | 0.75 | 0.68 |
| `Flame` | 0.2 | 0.45 | (0.03, −0.28) | 3 | 0.9 | 0.8 |
| `Spore` | 0.24 | 0.32 | (0.04, −0.06) | 4 | 0.75 | 0.68 |
| `Frost` | 0.2 | 0.28 | (0.05, −0.11) | 4 | 0.7 | 0.68 |

## Type index

| Type | Namespace | Visibility | Kind | File |
|---|---|---|---|---|
| `FieldSystem` | `…Graphics.Fields` | public | `sealed class : ModSystem` | `FieldSystem.cs` |
| `FieldLayer` | `…Graphics.Fields` | public | `abstract class` | `FieldLayer.cs` |
| `FieldNode` | `…Graphics.Fields` | public | `struct` | `FieldNode.cs` |
| `FieldTargetContent` | `…Graphics.Fields` | internal | `sealed class : ARenderTargetContentByRequest` | `FieldTargetContent.cs` |
| `FieldStampVertex` | `…Graphics.Fields` | internal | `struct : IVertexType` | `FieldStampVertex.cs` |
| `GasLook` | `…Graphics.Fields` | public | `sealed record` | `GasLook.cs` |
| `SporeField` | `…Graphics.Fields.Layers` | public | `sealed class : FieldLayer` | `SporeField.cs` |
| `FieldStamp` | `…Graphics` | public | `static class` | `FieldStamp.cs` |
| `FieldSurface` | `…Graphics` | internal | `static class` | `FieldSurface.cs` |
| `Blends` | `…Graphics` | internal | `static class` | `Blends.cs` |
| `WorldFieldTarget` | `…Graphics` | internal | `sealed class : ARenderTargetContentByRequest` | `WorldFieldTarget.cs` |

(`…` = `TrelamiumIII.Core`.)

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **Nothing renders at all** | Stamp texture or shader asset not loaded yet; nodes all off-screen; at the main menu; or a dedicated-server instance | Check `StampTexture`/`Shader` load, `NodeCount > 0`, that nodes are in view. Nothing is stamped until assets finish loading. |
| **Layer isn't picked up** | Class is abstract, has no accessible parameterless constructor, or is outside the mod assembly | `FieldSystem` instantiates non-abstract `FieldLayer` subclasses from `Mod.Code`. |
| **Cloud reads as separate circles** | Gain missing or folded into stamps; `Threshold` too high; nodes too sparse | Gain belongs to the shader (`FieldGain`). Lower `Threshold`, raise radius, or spawn denser. |
| **Silhouette fully clamped / flat when blobs overlap** | An 8-bit (back-buffer format) target | Allocate through `FieldSurface.Ensure` (`HdrBlendable`). |
| **Noise or texture slides when the camera pans or zooms** | `Zoom`/`WorldOffset` not set through `ApplyGrid` | Make sure `ApplyGrid` runs after `ApplyScreenParameters` (the stock composite does). |
| **Field re-cuts or jitters while zooming** | Target sized to the zoomed view, or grid anchored to the screen | Size to the unzoomed screen; anchor origin to the world grid. |
| **Seam along the right/bottom edge** | Odd screen size rounded down | Use `Ceiling` when computing target size (`FieldSurface.ScreenSize`). |
| **Whole field shifted by half a cell** | Stamp projection includes a half-pixel offset; or bounds not snapped to whole texels | No half-pixel correction under FNA; snap bounds outward to whole texels. |
| **Flow looks like a constant push toward the top-left** | Attribute sampler unbound (zero recovers as flow `(−1, −1)`) | Leave `FlowStrength` and `TemperatureBlend` at `0` on layers that don't have the attribute target. |
| **Crash / access violation after a layer idles** | A freed texture left bound to a shared effect | Null `uAttrTex` after the composite (the stock composite does). Don't hold sampler parameters past `Free()`. |
| **Filtering choice ignored on stamps** | `SamplerStates[0]` set before `pass.Apply()` | Set it **after** `Apply`. |
| **Cloud detaches from a walking NPC or player** | Anchored to `Center` instead of the visual centre | Use `SpawnAnchoredNode`; it rides `Center + gfxOffY`. |
| **Gas flies through walls** | Velocity above `MAX_SPEED`, or substepping bypassed | Keep terminal speed under 64 px/tick; don't move nodes yourself in hooks. |
| **Embedded nodes drill out the far side** | Only vertical velocity replaced on ejection | The stock code replaces the whole vector. Don't keep horizontal velocity in `OnEnclosed`. |
| **Index-out-of-range / skipped nodes when spawning in a hook** | Mutating `nodes` during iteration | Use `SpawnNode` (queued during update) instead of touching the list. |
| **Visual-only layer spawns on the server** | `SimulatesHeadless` set unintentionally | Only layers that change world state should set it. |
| **Weapon owner is hurt by their own gas** | `Owner` not passed on spawn | Pass `owner: player.whoAmI`, and check `IsOwnedBy` in hooks. |
| **UI-space field samples the wrong light** | `FieldStamp.Lit` used with a screen coordinate | Use `FieldStamp.Flat`. |
| **Frame time spikes with a huge budget** | Node count or radius too high; many layers visible | Lower `BaseMaxNodes`, radius or spawn rate; remember the config multiplier scales every layer. |
| **GPU memory kept after one-off use** | Targets live until 300 idle ticks | This is by design; `Unload` frees immediately. |

## Known quirks

Observations about the code **as it stands in this archive**. They are not necessarily bugs, but they are worth knowing before you build on top of them.

1. **Left/right contact hooks receive the opposite tile.** In `ResolveStep`, a node moving left into a solid tile calls `OnTileContact(ref node, cx + 1, cy, …)`, and moving right calls it with `cx − 1`. The floor (`cy + 1`) and ceiling (`cy − 1`) pass the tile that was actually hit, but the wall cases pass the mirrored coordinate. If a hook reads the `tile`/coordinates for a wall contact (for example to scorch or react to tile type), it currently sees the tile on the *other* side of the node. Worth confirming and fixing, or accounting for it in your hook.
2. **Two different `PixelScale`s.** `FieldTargetContent.PixelScale` is *world pixels per texel*. `WorldFieldTarget.PixelScale` is a *divisor on screen resolution*. They coincide only at zoom 1.
3. **`WorldFieldTarget` uses the vanilla allocator.** It still calls `PrepareARenderTarget_AndListenToEvents`, whose format is the back buffer's, which `FieldSurface`'s remarks say clamps overlapping sums. Fine for masks; not for HDR accumulation.
4. **`SporeField` doesn't use `GasLook.Spore`.** The preset is green; `SporeField` defines an amber look inline. If you want the green one, use the preset explicitly.
5. **`OnEnclosed` velocity changes are overwritten.** The hook runs *before* the ejection velocity replaces `Velocity`.
6. **Contact flags aren't refreshed for anchored or pinned nodes.** `OnFloor`/`OnCeiling`/`OnWall` are reset inside `ResolveTileCollision`, which anchored and pinned nodes never reach.
7. **Floor contact snaps position; ceiling and wall contact don't.** Only the floor case sets `Position.Y`.
8. **Idle release re-fires.** After `Free()` the idle counter resets to 0 and the (now empty) target wrapper remains, so `Free()` runs again every 300 empty ticks. This is harmless (it is null-safe), just redundant.
9. **`MaxNodes` reads config on every call.** It calls `ModContent.GetInstance<VFXConfig>()` each time it is evaluated (once per non-deferred spawn). Cheap, but cache it if you ever call it in a tight loop.
10. **Budget trimming drops by list order.** "Oldest" means earliest inserted, not lowest remaining life.
11. **Dedicated server:** layer instances exist and are updated, but a purely visual layer never loads its assets and refuses to spawn. `FieldSystem.GetLayer<T>()` still returns the instance.

## Design decisions

| Decision | Reason |
|---|---|
| **One `FieldSystem`** instead of two | Two systems meant two sets of the same hooks with no defined order between them; sorting a single list by `LoadOrder` makes composite order answerable. |
| **One `FieldNode`** (union of metaball and gas nodes) | The simulation and renderer were the same code in both; carrying the extras costs about 16 bytes per node at a 400-node budget, not worth a second type. |
| **Nodes are not entities** | No damage, no immunity frames, no netcode. The *layer* acts on the world through hooks; the node only says who fired it. |
| **Custom vertex with two colours** | One sprite colour is four channels, and coverage and brightness already used two. Both colours ride one vertex, so both targets get identical weights. |
| **Multiple render target, single draw** | Two separate passes could disagree (sampler, dropped node, stale budget) and the recovery would be silently wrong. |
| **Plain additive blend; falloff in the stamp shader** | `SourceAlpha, One` weights every channel by alpha (alpha couldn't hold data, and coverage accumulated squared). |
| **HDR target format** | The 8-bit back-buffer format clamps sums the moment two blobs overlap. |
| **Divide-by-coverage to read values back** | The only correct way to read an average out of an additive sum. |
| **Overdrive (`Gain`) in the shader** | Neighbours must sum past the cut in the gap between them; baking it into stamps is the documented mistake. |
| **World-anchored grid, unzoomed target size** | Pans and zooms never re-cut the field or jitter; zoom upscales it with everything else. |
| **Composite reads `BuiltOrigin`/`BuiltSize`** | A grid recomputed later in the frame is wrong if the camera moved in between. |
| **Bounds-clipped composite** | `discard` doesn't refund texture fetches; off-screen clouds must not rasterise. |
| **Idle release after 300 ticks** | Burst weapons don't thrash a screen-sized surface; one-off layers don't hold memory for the session. |
| **Spawn queue during update** | Trimming mid-iteration shifts indices. |
| **Substepped collision (≤ 8 px)** | Layers with high terminal velocity (thermite settles near 27 px/tick) would otherwise cross walls. |
| **Whole-vector ejection from solids** | Keeping the horizontal component let embedded nodes drill through. |
| **Anchored to the visual centre** | `gfxOffY` smoothing makes `Center` drift from the drawn position while walking over slopes. |
| **`PoolsOnFloor` on the layer, not the node** | It describes the material (liquid vs gas), not one blob. |
| **Per-layer `TemperatureRange` and `FlowReferenceSpeed`** | One channel holds a position between two bounds; the useful span differs per material. |
| **Attribute features default off** | An unbound attribute sampler reads zero, which decodes as flow `(−1, −1)`; opt-in keeps old layers unaffected. |
| **`FieldSurface` replaces the vanilla allocator** | Format control, and FNA/OpenGL never raises `ContentLost`. |

## Out-of-scope dependencies

Referenced by the files in this archive but defined elsewhere. What is documented here is only what the source reveals.

| Dependency | Referenced by | What the source tells us |
|---|---|---|
| `GasField` | `FieldLayer`, `FieldNode` remarks | The "acting" subclass: adds emitters, entity contact sweeps, ownership, an accumulated tile field (residues, liquid conversion, scorching). Defines `GasTypeID` used for `FieldNode.TypeId`. |
| `ChemicalPayload` (`TrelamiumIII.Common.ChemicalClass`) | `FieldNode.Payload`, `SpawnNode` | The chemical release a node belongs to. Read only by chemical layers. |
| `VFXConfig` (`TrelamiumIII.Common.Configs`) | `FieldLayer.MaxNodes` | Exposes `MetaballCountMultiplier`. |
| `GasFbm.fx` | `GasLook`, `ApplyScreenParameters` | The default composite shader: FBM-eroded threshold cut with banding, outline, optional flow, temperature blend, liquid highlight. |
| `FieldStamp.fx` | `FieldTargetContent` | The accumulate shader; applies the radial falloff; writes two targets. |
| `Assets.Shaders.*`, `Assets.Textures.*` | `SporeField`, `GasLook`, `FieldTargetContent` | Generated asset accessors (`GasFbm`, `FieldStamp`, `VFX.RadialGradient`, `Noise.Milky_2`, `Noise.LiquidNoise`). |
| `Rgb(r, g, b)` | `GasLook` presets | Colour helper; judging by usage, 0..255 in, 0..1 `Vector3` out. |
| `ARenderTargetContentByRequest` | `FieldTargetContent`, `WorldFieldTarget` | Vanilla Terraria base: `Request()`, `PrepareRenderTarget`, `IsReady`, `GetTarget()`, `Reset()`, `_target`, `_wasPrepared`. |
| Terraria/tModLoader/FNA types | everywhere | `ModSystem`, `On_Main.CheckMonoliths`, `On_Main.DrawDust`, `Lighting`, `WorldGen.SolidTile`, `Framing`, `Main.QueueMainThreadAction`, etc. |

## Glossary

| Term | Meaning |
|---|---|
| **Node** | One simulated blob (`FieldNode`). |
| **Layer** | One family of nodes with its own physics, targets and shader (`FieldLayer`). |
| **Field / density field** | The additive sum of all stamps in a target. |
| **Stamp** | One node drawn as a soft radial quad into the targets. |
| **Texel** | One pixel of the field target. At the default, 2×2 world pixels. |
| **Coverage** | The red channel of the density target: summed weight. The denominator for recovery. |
| **Weight** | A node's worth to the field, default `alpha²`. Every channel is scaled by it. |
| **Alpha** | `Life / MaxLife`: 1 at spawn, 0 at expiry. |
| **Gain / overdrive** | The `1.25` factor the shader applies so neighbouring blobs fuse. |
| **Threshold** | The field level above which the material exists after noise erosion. |
| **Composite** | The full draw of the thresholded field to the screen. |
| **Overlay** | Extra drawing after the composite (glints, embers). |
| **Anchor / host** | A node pinned at an offset to an NPC or player for a number of ticks. |
| **Pinned** | A node held at its spawn point for its whole life. |
| **Pool / creep** | Liquid pools (life drains on landing); gas creeps (spreads along the surface). |
| **Headless** | Simulating with no screen (dedicated server). |
| **MRT** | Multiple render target: one draw writing to two surfaces. |
| **Bias encoding** | Mapping −1..1 to 0..1 via `v × 0.5 + 0.5` so it fits an unsigned channel. |
| **Built origin / size** | The grid the current target contents were drawn from. |

---

**Back to:** [Fields-Overview](Fields-Overview) · [Fields-Layer-Authoring](Fields-Layer-Authoring) · [Fields-Rendering-Pipeline](Fields-Rendering-Pipeline)
