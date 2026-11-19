Everything you need to write, tune and style a `FieldLayer`: the full property and hook reference, physics tuning, `GasLook`, per-node channels (temperature, flow, stretch, variant), and a complete walkthrough of the shipped `SporeField`.

New to Fields? Start with [Fields-Overview](Fields-Overview). Rendering internals live in [Fields-Rendering-Pipeline](Fields-Rendering-Pipeline); lookups and troubleshooting in [Fields-Reference](Fields-Reference).

## Contents

1. [Anatomy of a layer](#1-anatomy-of-a-layer)
2. [Property reference](#2-property-reference)
3. [Hook and helper reference](#3-hook-and-helper-reference)
4. [Tuning physics](#4-tuning-physics)
5. [GasLook reference](#5-gaslook-reference)
6. [Temperature, flow, stretch, variant, bind](#6-temperature-flow-stretch-variant-bind)
7. [Worked example: SporeField](#7-worked-example-sporefield)
8. [Emitter patterns](#8-emitter-patterns)
9. [Authoring checklist](#9-authoring-checklist)

---

## 1. Anatomy of a layer

```csharp
public sealed class MyField : FieldLayer           // non-abstract, parameterless ctor = auto-registered
{
    // REQUIRED
    protected override Asset<Effect> Shader => ...;       // composite effect
    protected override string TexturePath => ...;         // soft radial falloff texture

    // COMMON
    public override int LoadOrder => 70;                  // composite order
    protected override GasLook Look { get; } = new() { ... };   // for GasFbm.fx

    // PHYSICS / LIFETIME (all optional, see tables)
    protected override float BuoyancyForce => 0.06f;
    ...

    // BEHAVIOUR HOOKS (all optional)
    protected override void OnTileContact(ref FieldNode node, int tx, int ty, Tile tile) { ... }

    // PUBLIC EMITTER API (convention, not required)
    private static MyField? Layer => FieldSystem.GetLayer<MyField>();
    public static void Burst(Vector2 position) { ... }
}
```

Only `Shader` and `TexturePath` are abstract. `Look` is optional, but a `GasFbm.fx` layer almost always wants one: without it, the material parameters keep whatever values the shared effect last held (see [`ApplyScreenParameters`](Fields-Rendering-Pipeline#8-the-composite-pass), which only defaults a subset of them).

## 2. Property reference

All are `protected virtual` unless noted. Units: **pixels**, **ticks** (60 per second), **Celsius**.

### Identity and compositing

| Property | Default | Meaning |
|---|---|---|
| `LoadOrder` (`public`) | `100` | Composite order, low first = drawn underneath. Ties fall back to discovery order. |
| `Shader` (abstract) | | The effect used to cut and draw the field. |
| `TexturePath` (abstract) | | Asset key of the soft radial falloff stamped once per node. Anything with a smooth edge works. |
| `CompositeBlendState` | `BlendState.AlphaBlend` | Blend used when drawing the composite to the screen. |
| `StampSampler` (`protected internal`) | `SamplerState.PointClamp` | Filtering applied to the stamp texture while nodes are summed. Point = chunky, matches the shader's grid. Linear = softer, smoother silhouette before thresholding. |
| `Look` | `null` | A `GasLook` for `GasFbm.fx` layers. Applied before `ApplyShaderParameters`. |

### Node defaults

| Property | Default | Meaning |
|---|---|---|
| `DefaultDensity` | `0.25` | Density for nodes that pass a negative value. 0 = buoyant, 1 = dense. |
| `DefaultViscosity` | `0.15` | Viscosity for nodes that pass a negative value. 0 = free, 1 = sluggish. |
| `DefaultTemperature` | `20` | Temperature (°C) for nodes that pass a negative value. |

### Physics

| Property | Default | Meaning |
|---|---|---|
| `BuoyancyForce` | `0.055` | Upward acceleration at `Density = 0`. Positive = force toward −Y. |
| `GravityScale` | `0.07` | Downward acceleration at `Density = 1`. Positive = force toward +Y. |
| `Drag` | `0.984` | Per-tick velocity multiplier (air resistance). At full viscosity it becomes `Drag × 0.96`. |
| `LifeDecay` | `1` | Life subtracted per tick. |
| `EnclosedLifePenalty` | `2` | Extra life lost per tick while inside solid tiles, and on floor landing if `PoolsOnFloor`. |
| `PoolsOnFloor` | `false` | `true` = liquid: reaching the floor costs `EnclosedLifePenalty`, so it starts going away. `false` = gas: spreads along the floor and carries on. A statement about the *material*, not one blob. |

### Budget and headless

| Property | Default | Meaning |
|---|---|---|
| `BaseMaxNodes` | `400` | Node budget before the config multiplier. |
| `MaxNodes` (non-virtual) | | `(int)(BaseMaxNodes × VFXConfig.MetaballCountMultiplier)`. |
| `SimulatesHeadless` | `false` | `true` for layers that change world state and so must simulate on a dedicated server. |

### Per-node channel encoding

| Property | Default | Meaning |
|---|---|---|
| `TemperatureRange` | `(0, 1200)` | Celsius at each end of the 0..1 temperature encoding. Set per material (frost vs thermite). |
| `FlowReferenceSpeed` | `6` | Pixels per tick that encode as full-strength flow (±1). |
| `StampStretch` | `0` | How far the stamp elongates along heading at `FlowReferenceSpeed`, as a fraction of radius. `0` = round. |

### Public inspection

| Member | Meaning |
|---|---|
| `NodeCount` | Number of live nodes. |
| `ClearNodes()` | Drop all nodes now (also clears the deferred-spawn queue). |

## 3. Hook and helper reference

### Spawning

| Method | Notes |
|---|---|
| `SpawnNode(...)` | Free node. Negative density/viscosity/temperature mean "use default". See [Overview §8](Fields-Overview#8-spawning-nodes). |
| `SpawnAnchoredNode(host, ...)` | Node that rides an `Entity` for `anchorTicks`. |
| `OnNodeSpawn(ref FieldNode node)` | Called on the finished node before it joins the list. Adjust it here. |

### Simulation hooks

| Hook | When it fires | Typical use | Caveats |
|---|---|---|---|
| `UpdateNode(ref FieldNode node, int index)` | Once per node per tick. Default moves it and applies `LifeDecay`. | Custom movement, temperature drift, ageing rules. | **Call `base.UpdateNode`** unless you replace movement and decay on purpose. `index` is the list index; don't mutate the list. |
| `ApplyLighting(ref FieldNode node)` | After `UpdateNode`, per node. Default does nothing. | `Lighting.AddLight` so a cloud glows. | Scale light by `node.Alpha` so it fades. |
| `OnTileContact(ref node, int tileX, int tileY, Tile tile)` | When a node hits a surface (ceiling, floor, left/right wall). | Thicken, slow, scorch, react to tile type. | Stepping stops at the first contact, so each surface fires at most once per tick. See the [wall-hook quirk](Fields-Reference#known-quirks) on tile coordinates. |
| `OnLiquidContact(ref node, int tileX, int tileY, Tile tile)` | For each of the node's own tile, the tile above and the tile below that holds liquid. | Quench, slow, drain life, convert. | May fire up to three times per step. |
| `OnEnclosed(ref FieldNode node)` | When the node is inside a solid tile, **before** the ejection velocity is applied. | Count suffocation, react to being buried. | Changes to `Velocity` here are overwritten by the ejection. Use `EnclosedTicks` for thresholds. |

### Rendering hooks

| Hook | Purpose |
|---|---|
| `EncodeNode(in node, out Color field, out Color attributes)` | Override to put something else in a channel. **The weighting must not change** (see the [encoding rules](Fields-Rendering-Pipeline#4-channel-layout-and-recovery)). |
| `NodeWeight(in node)` | What a node is worth, 0..1. Default `FieldStamp.Weight(alpha)` = `alpha²`. Every channel is scaled by this. |
| `NodeBind(in node)` | 0..1 hold strength. Default `1` when anchored or pinned, else `0`. |
| `NodeVariant(in node)` | 0..1 sub-material selector. Default `0`. |
| `ApplyShaderParameters(Effect effect)` | Per-frame uniforms after `Look` (animated colours, custom shader parameters). |
| `BindAdditionalTextures(GraphicsDevice device)` | Bind extra textures after the effect parameters are set but before the pass is applied. |
| `DrawOverlay(SpriteBatch spriteBatch)` | Draw over the finished composite for what a threshold cannot make: specular glints, embers. The composite batch has already ended, so open your own. In world space, apply `Main.GameViewMatrix`, because the field target baked zoom in and an overlay does not. |

### Helpers (protected, static unless noted)

| Helper | Meaning |
|---|---|
| `SampleAverageLight(int samples = 32)` (instance) | Average `Lighting.GetSubLight` over a sample of nodes; `Vector3.One` if empty. Cost is flat however large the cloud. Useful because the composite is one draw and gets one light value. |
| `IsSolidTile(int x, int y)` (`protected internal`) | `WorldGen.SolidTile`, with **out-of-bounds counting as solid**. |
| `HasLineOfSight(Vector2 from, int tileX, int tileY)` | True when no solid tile lies on a straight line from `from` to the tile's centre. **Destination excluded**: answers "can the gas reach this surface", not "is it open". Stepped at half a tile. |
| `HasLiquid(int x, int y)` | Any liquid in the tile; out of bounds is false. |

## 4. Tuning physics

**Net vertical acceleration** for a node:

```
a = Lerp(-BuoyancyForce, GravityScale, Density)
  = -BuoyancyForce + (BuoyancyForce + GravityScale) × Density
```

- `a < 0` rises, `a > 0` sinks.
- The **neutral density** (where it hovers) is `BuoyancyForce / (BuoyancyForce + GravityScale)`.

**Effective drag** is `Lerp(Drag, Drag × 0.96, Viscosity)`.

**Terminal vertical speed** under constant `a` and drag `d` (with the tick order "add acceleration, then multiply by drag"):

```
v_terminal = a × d / (1 − d)
```

This matters: velocity is clamped to **64 px/tick** (`MAX_STEP × MAX_STEPS`), and collision substepping only guarantees no tunnelling up to that. A layer whose gravity-over-drag settles above 64, or a node handed a wild inherited velocity, would otherwise cross walls untested. (The source notes one layer's terminal speed settles near 27.)

### Comparison of the two documented configurations

| | Base `FieldLayer` defaults | `SporeField` |
|---|---|---|
| Density / viscosity | 0.25 / 0.15 | 0.28 / 0.55 |
| Buoyancy / gravity | 0.055 / 0.07 | 0.075 / 0.03 |
| Drag | 0.984 | 0.982 |
| Neutral density (hover point) | 0.44 | ≈ 0.714 |
| Net `a` at default density | ≈ −0.0238 (rises) | ≈ −0.0456 (rises) |
| Effective drag | ≈ 0.9781 | ≈ 0.9604 |
| Terminal speed | ≈ 1.06 px/tick upward | ≈ 1.11 px/tick upward |
| Floor behaviour | creeps | creeps (`PoolsOnFloor` false) |

### Rules of thumb

| You want | Set |
|---|---|
| Smoke / mist that drifts up | Low `DefaultDensity`, high `BuoyancyForce`, low `GravityScale` |
| A liquid that falls and pools | High density (near 1), `PoolsOnFloor = true`, higher `EnclosedLifePenalty`, higher viscosity |
| A gas that hugs the ground | Density above neutral, `PoolsOnFloor = false` |
| Thick, slow, clinging material | High `DefaultViscosity` (also reduces landing spread), lower `Drag` |
| A cloud that thins quickly in rock | Raise `EnclosedLifePenalty` |
| A long-lived cloud | Lower `LifeDecay` (e.g. `0.5` doubles lifetime), or give nodes a larger `life` |

## 5. GasLook reference

`GasLook` is a `public sealed record` that carries the **material** of a layer drawn through `GasFbm.fx`. Create one directly, or start from a preset with a `with` expression.

```csharp
protected override GasLook Look { get; } = GasLook.Frost with
{
    Threshold = 0.18f,
    NoiseStrength = 0.35f,
};
```

### Properties

| Property | Default | Meaning |
|---|---|---|
| `Shadow` | rgb(40,40,46) | Sparse edge of the colour ramp. |
| `Body` | rgb(90,90,100) | The bulk of the body. |
| `Core` | rgb(150,150,160) | Densest centre. |
| `Outline` | rgb(24,24,28) | Outline colour. |
| `OutlineAlpha` | `0.75` | Outline opacity. |
| `BodyAlpha` | `0.68` | Opacity of the body. |
| `BodyAlphaFloor` | `0.75` | Alpha of the thinnest band as a fraction of `BodyAlpha`. |
| `Threshold` | `0.22` | Field level at which the material exists, *after* noise erosion. Lower merges into broader sheets. |
| `DepthRange` | `FieldStamp.DepthRange` (`1`) | Field units from the threshold to a fully shaded interior. |
| `NoiseScale` | `0.2` | Scale of the erosion noise. |
| `NoiseStrength` | `0.32` | How hard noise eats the field edge. `0` leaves clean metaballs. |
| `Drift` | `(0.05, -0.09)` | Noise scroll, in uv per second. |
| `NoiseStretch` | `(1, 1)` | Noise anisotropy. Below 1 on y streaks it vertically, for liquids. |
| `Bands` | `4` | Posterisation steps in the body shade. 3 to 4 reads as vanilla. |
| `FlowStrength` | `0` | How far node flow advects the noise. `0` locks noise to the world. **Requires the attribute target** (it is always built for `FieldLayer`s). |
| `WorldLight` | `null` | Ambient light floor the palette is multiplied by; `null` leaves the caller's value. |
| `Highlight` | white | Colour of the liquid surface line. |
| `HighlightAlpha` | `0` | Strength of the liquid surface line. `0` for gas. |
| `TemperatureBlend` | `0` | How far node temperature blends the ramp toward the hot colours. `0` disables it. |
| `HotShadow`, `HotBody`, `HotCore` | zero | The hot ramp. Only used when `TemperatureBlend > 0`. |
| `Noise` | `Noise.Milky_2` | `Func<Asset<Texture2D>>` returning the tiling noise texture used for erosion. |

> [!NOTE]
> The `Rgb(r, g, b)` helper used by the presets is defined outside the files in this folder. Judging from the preset values and from `SporeField` using raw `0..1` vectors, it takes 0..255 channels and returns a 0..1 `Vector3`.

### Presets

All are static properties returning a fresh record each time.

| Preset | Shadow / Body / Core | Outline | Notable overrides |
|---|---|---|---|
| `Smoke` | defaults (greys) | defaults | None. Equivalent to `new()`. |
| `Flame` | rgb(120,30,10) / (230,110,30) / (255,230,150) | rgb(255,190,90), alpha `0.9` | `BodyAlpha 0.8`, `Threshold 0.2`, `NoiseStrength 0.45`, `Drift (0.03, -0.28)`, `Bands 3` |
| `Spore` | rgb(40,70,30) / (110,160,70) / (190,220,140) | rgb(30,45,25) | `Threshold 0.24`, `Drift (0.04, -0.06)` |
| `Frost` | rgb(120,150,200) / (185,210,240) / white | white, alpha `0.7` | `Threshold 0.2`, `NoiseStrength 0.28`, `Drift (0.05, -0.11)` |

> [!NOTE]
> The shipped `SporeField` does **not** use the `GasLook.Spore` preset (which is green). It defines its own amber/orange look. See [section 7](#7-worked-example-sporefield).

### How a look reaches the shader

`GasLook.Apply(Effect)` writes each property to the matching shader parameter (`Threshold`, `DepthRange`, `NoiseScale`, `NoiseStrength`, `NoiseDrift`, `NoiseStretch`, `FlowStrength`, `Bands`, `BodyAlpha`, `BodyAlphaFloor`, `ShadowColor`, `BodyColor`, `CoreColor`, `OutlineColor`, `OutlineAlpha`, `HighlightColor`, `HighlightAlpha`, `TemperatureBlend`, `HotShadowColor`, `HotBodyColor`, `HotCoreColor`, optionally `WorldLight`, and the noise texture `uNoiseTex` if loaded). All writes use null-conditional `?.`, so absent parameters are ignored. The full ordering is in [Fields-Rendering-Pipeline §8](Fields-Rendering-Pipeline#8-the-composite-pass).

## 6. Temperature, flow, stretch, variant, bind

These are the extra per-node values the shader can read back. Each has a layer-level knob, a node-level value, and a shader-level strength.

| Channel | Node value | Layer knob | Shader strength (`GasLook`) | Notes |
|---|---|---|---|---|
| **Temperature** | `node.Temperature` (°C) | `TemperatureRange`, `DefaultTemperature` | `TemperatureBlend` + `Hot*` colours | Normalised into 0..1 across `TemperatureRange`. Base physics ignores it; only hooks and the shader use it. Set a range that spans the material's *useful* span (frost and thermite differ). |
| **Flow** | `node.Velocity` | `FlowReferenceSpeed` | `FlowStrength` | Normalised by the reference speed and clamped to −1..1, bias-encoded to 0..1. A per-layer reference keeps contrast: a drifting mist saturating the channel would look like a burst arm. |
| **Bind** | `NodeBind(node)` | override `NodeBind` | (shader-defined) | 1 when anchored or pinned, else 0. |
| **Variant** | `node.Variant` / `NodeVariant(node)` | override `NodeVariant` | (shader-defined) | Lets one field carry more than one look (e.g. strains). Never read by `FieldLayer`. |
| **Age** | `1 − Alpha` | none | (shader-defined) | Always written. |
| **Stretch** | `node.Velocity` | `StampStretch` | n/a | Elongates the *stamp*, not a channel. Neighbours then fuse along their length. |

**Stretch geometry.** With heading `h`, `speed = clamp(|v| / FlowReferenceSpeed, 0, 1)` and `e = 1 + speed × StampStretch`: the quad's half-extent **along** the heading is `Radius × e`, and **across** is `Radius / √e`. Area is preserved: a stretched node reads as the same amount of material drawn out, not more of it. At `StampStretch = 0`, or at near-zero velocity, the quad is the plain axis-aligned square. Good for ferrofluid beads, streaking droplets.

**Layers that do not opt in cost nothing.** `FlowStrength` and `TemperatureBlend` default to `0` in `ApplyScreenParameters`; the attribute sampler is only read when one of them is raised.

## 7. Worked example: SporeField

`SporeField` (namespace `...Fields.Layers`) is a drifting, warm-coloured mist that clings to hosts, bursts, trails and coalesces. It is the template for new layers.

### Configuration

| Aspect | Value | Effect |
|---|---|---|
| `LoadOrder` | `65` | Composites below the default-order (100) layers. |
| Shader / texture | `GasFbm` / `VFX.RadialGradient` | Standard gas pipeline. |
| `DefaultDensity` | `0.28` | Slightly buoyant (net ≈ −0.0456 px/tick²). |
| `DefaultViscosity` | `0.55` | Fairly thick: reduced landing spread, extra drag. |
| `BuoyancyForce` / `GravityScale` | `0.075` / `0.03` | Strong lift, weak gravity: rises slowly (≈ 1.1 px/tick terminal). |
| `Drag` | `0.982` | Effective `0.9604` at viscosity 0.55. |
| `LifeDecay` | `1` | Normal ageing. |
| `EnclosedLifePenalty` | `1.5` | Thins in rock a bit more gently than default. |
| Everything else | inherited | 400-node budget, creeps on floors, round stamps, visual-only, `PointClamp` stamping. |

**Look (custom, not the `Spore` preset):**

| Parameter | Value |
|---|---|
| Noise texture | `LiquidNoise` |
| `WorldLight` | `0.3` |
| `Threshold` | `0.16` |
| `NoiseScale` / `NoiseStrength` | `1.35` / `0.24` |
| `Drift` | `(0.03, -0.06)` |
| `FlowStrength` | `0.14` (so it uses the attribute target) |
| `Bands` | `5` |
| `BodyAlpha` | `0.86` |
| `Shadow` / `Body` / `Core` | `(0.28,0.10,0.05)` / `(0.74,0.32,0.10)` / `(0.94,0.63,0.18)` (amber) |
| `Outline`, `OutlineAlpha` | `(1.00,0.75,0.32)`, `0.85` |

### Behaviour hooks

| Hook | Behaviour |
|---|---|
| `ApplyLighting` | Emits warm light `(0.20, 0.11, 0.03) × alpha` at the node, so spores glow and fade. |
| `OnTileContact` | `Viscosity = min(Viscosity × 1.02, 1)` and `Velocity *= 0.95`. It **thickens and slows against surfaces**. |
| `OnLiquidContact` | `Velocity *= 0.85` and `Life -= 3`. Slows and drains in liquid. |

### Public emitter API

All are `static`, null-safe through `FieldSystem.GetLayer<SporeField>()`.

| Method | Nodes | Description |
|---|---|---|
| `Splat(NPC host, Vector2 position, Vector2 direction, int anchorTicks)` | 10, anchored | Tight spray along `direction` (±0.9 rad), speed 0.6–2.4 plus 0.5 jitter, radius 9–19, life 45–80, spawn jitter 6 px. |
| `Cling(Entity host, float intensity)` | 1, anchored 20 ticks | Spreads over `host`'s body (25 to 55 % of its width/height by intensity), velocity `host.velocity × 0.85` with slight lift, radius `Lerp(7, 18, intensity) × rand(0.75, 1.25)`, life `Lerp(30, 55, intensity)`. Call every tick or two while a host is affected. |
| `Burst(Vector2 position, float radius)` | 18–25 | Long-lived, upward-biased cloud. Speed 3.5–7.5 in random directions, `Y −= 0.6`, radius 12–26, life 130–190, spawn jitter `radius × 0.2`. |
| `Coalesce(Vector2 center, float progress, float radius = 32)` | 1 | Node drawn inward from a ring that tightens as `progress` goes 0..1, timed to reach the centre as it expires. Density `0.5`, life 14–22, radius `Lerp(5, 12, progress)`. Call frequency sets the density. |
| `Trail(Vector2 position, Vector2 velocity, float radius)` | 1 | Wisp behind a moving object. Inherits `velocity` plus slight lift, radius `radius × rand(0.8, 1.2)`, life 35–60. |
| `TileSplat(Vector2 position, Vector2 direction)` | 7 | Rebound spray off a surface: opposite `direction` (±1.1 rad), speed 0.5–2, radius 8–16, life 50–90. |

## 8. Emitter patterns

**One-shot burst on an event** (explosion, death, pickup):

```csharp
SporeField.Burst(NPC.Center, radius: 48f);
```

**Continuous presence on a host** (a debuff): call every tick, intensity from stacks or severity.

```csharp
SporeField.Cling(npc, intensity: 0.6f);
```

**Impact feedback:** `Splat` on the entity hit, `TileSplat` on the surface hit, passing the incoming direction.

**Charge-up / absorb:** call `Coalesce` each tick while `progress` ramps from 0 to 1.

**Projectile trail:** call `Trail` each tick from `AI` with a fraction of the projectile's velocity.

**Writing your own emitter** follows one shape:

```csharp
public static void MyBurst(Vector2 position)
{
    if (Layer is not { } layer)
        return;

    for (int i = 0; i < count; i++)
    {
        layer.SpawnNode(
            position + Main.rand.NextVector2Circular(spread, spread),
            Main.rand.NextVector2Unit() * Main.rand.NextFloat(minSpeed, maxSpeed),
            radius: Main.rand.NextFloat(r0, r1),
            life: Main.rand.NextFloat(l0, l1));
    }
}
```

Randomise radius and life per node. Identical nodes fuse into a uniform blob that reads as a single circle.

## 9. Authoring checklist

- [ ] Class is non-abstract, public parameterless constructor, in the mod assembly (so `FieldSystem` finds it).
- [ ] `Shader` and `TexturePath` return valid assets. `StampTexture` is null until the asset loads, and nothing is stamped until then.
- [ ] `LoadOrder` chosen deliberately. Lower draws first (underneath).
- [ ] Physics: pick `DefaultDensity`, `BuoyancyForce`, `GravityScale`, `Drag`; confirm the sign of the net acceleration and that terminal speed stays well under 64 px/tick.
- [ ] Decide `PoolsOnFloor`: liquid (true) or gas (false).
- [ ] `Look` set (for `GasFbm.fx`); if raising `FlowStrength` or `TemperatureBlend`, set `FlowReferenceSpeed` / `TemperatureRange` to match the material.
- [ ] Hooks call `base` where required and never touch `nodes` directly. Spawn through `SpawnNode`.
- [ ] If the layer changes world state: `SimulatesHeadless => true`, and handle server and client roles.
- [ ] `Owner` is passed for anything player-fired, so hooks can protect the firer.
- [ ] Emitter API wraps a null-checked `FieldSystem.GetLayer<T>()`.
- [ ] Node radius and life are randomised; budget is sensible for the effect.

---

**Back:** [Fields-Overview](Fields-Overview) · **Next:** [Fields-Rendering-Pipeline](Fields-Rendering-Pipeline) · [Fields-Reference](Fields-Reference)
