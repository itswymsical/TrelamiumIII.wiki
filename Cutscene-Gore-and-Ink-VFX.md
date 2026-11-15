# Gore & Ink VFX

Visual components of the [Eye of Cthulhu Wake](Example-Eye-of-Cthulhu-Wake). They are good references for building your own cutscene effects: custom particles driven by a cutscene, and a render-target pass composited with a shader.

These files depend on the mod's particle framework, ink fields and asset catalogue; see [External Dependencies](External-Dependencies).

## Contents
- [GoreDrift enum](#goredrift-enum)
- [EyeGoreParticle](#eyegoreparticle)
- [InkSparkParticle](#inksparkparticle)
- [Silhouette renderer](#silhouette-renderer)
- [Shader parameters](#shader-parameters)

---

## GoreDrift enum

```csharp
public enum GoreDrift { Tumble, Float, Drawn }
```

| Value | Behaviour |
|---|---|
| `Tumble` | Ordinary debris: gravity `0.2`, tile collision, drag `0.995`, settles and fades |
| `Float` | Lifted out of the world: gravity off, drag `0.98`, drifting up while bobbing |
| `Drawn` | Wound inward on the vortex (gravity and tile collision off) |

The cutscene switches pieces between these states; the particle's virtual properties (`Gravity`, `TileCollide`, `Drag`) read `Drift` live.

## EyeGoreParticle

`public sealed class EyeGoreParticle : Particle`

One piece of the dead boss, wearing a vanilla gore sprite.

### Configuration overrides

| Property | Value | Why |
|---|---|---|
| `Textures` | `Gore_6`, `Gore_7`, `Gore_8` | Fallback only; normally replaced via `TextureOverride` |
| `Size` | `10×10` | Tighter than the sprite so settling chunks bed into corners |
| `Bounce` | `0.34` | |
| `FadeOutTicks` | `30` | |
| `UseLighting` | `false` | Pieces carry their own bloom; world light would darken them in the night arena |
| `HasGlow` | `true` | Enables the `DrawGlow` pass |

### Public state driven by the cutscene

| Member | Range | Meaning |
|---|---|---|
| `Drift` | enum | Current behaviour |
| `VortexCenter` | world px | Point to spiral toward in `Drawn` |
| `VortexProgress` | 0-1 | How hard the vortex has taken hold (radius shrink + spin rate) |
| `GlowEnvelope` | 0-1 | Master brightness: bloom, ink shedding, sparks and silhouette all scale with it |
| `SourceRect` | `Rectangle?` | Sub-rectangle of the texture to draw (null = whole) |
| `TextureOverride` | `Texture2D` (from `Particle`) | Vanilla gore sprite to wear |

### Behaviours

- **`Float`**: `phase` advances `0.045`/tick. Velocity is nudged by two sine/cosine terms at incommensurate rates (`sin(phase)` and `cos(phase × 0.73)`) plus a constant upward force, so clusters never pulse in sync. Rotation velocity eases toward a slow oscillation.
- **`Drawn`**: Polar integration around `VortexCenter`. Angle and radius are integrated (not lerped) so pieces **spiral**. Angular speed is Kepler-like: `lerp(0.9, 2.6, progress) × 24 / r^1.5`, i.e. faster closer in, and the radius shrinks by `lerp(0.7, 3.4, progress)` px/tick. Velocity is set to `target - Position` each tick (derived, not accumulated, so leftover drag can't push it off course). The piece calls `Kill()` once `radius <= 10`.
- **`Bleed()`** (every tick, scaled by `GlowEnvelope`): feeds `ApathosField.Shroud` (intensity `0.55`, or `0.95` while `Drawn`), adds `ApathosField.Trail` while `Drawn` and moving fast, and has a `0.16 × envelope` chance per tick of spawning an `InkSparkParticle`.
- **`DrawGlow`**: a pulsing halo sprite plus a ring of `6` offset additive copies of the gore texture. The ring rotates slowly (`0.9` rad/s) and uses `BLOOM_RADIUS = 2.6` px offsets. The comment notes that three or fewer copies resolve into visible separate ghosts.
- **`PreDraw`**: replaced to honour `SourceRect`; returns `false` to suppress the default draw.
- **`StampCoverage`**: draws the piece as flat white (strength `0.7`, spread `1.45×`) into the [silhouette](#silhouette-renderer) coverage field.

### Colour constants

| Constant | Value | Purpose |
|---|---|---|
| `BloomColor` | `(150, 142, 224)` | Cold violet matching the gas rim |
| `HaloColor` | `(74, 62, 150)` | Soft halo behind each piece |
| `BLOOM_STRENGTH` | `2.1` | |
| `HALO_SPREAD` / `HALO_STRENGTH` | `3.4` / `0.5` | |

## InkSparkParticle

`public sealed class InkSparkParticle : Particle`

A tiny glint struck off a piece. It uses the `PixelStar` texture, has no gravity, drag `0.94`, no tile/liquid collision, no lighting, `FadeOutTicks = 16`, and is drawn **only additively** (`PreDraw` returns `false`; `DrawGlow` does the work).

Draw curve over normalised life `life = Progress`:

```
flare = min(life × 5, 1) × (1 − life²)        // quick flare-in, slow fade
scale = Scale × lerp(1.15, 0.35, life)        // shrinks away
```

Colour is a pale near-white `(226, 224, 255)`; the bloom's violet would flatten the contrast that gives the effect depth. Sparks are spawned occasionally on purpose, because every-tick sparks stop reading as individual glints.

## Silhouette renderer

`internal sealed class GoreSilhouetteRenderer : ModSystem`

Re-renders all drifting pieces as **one fused, wobbling ink silhouette** that smears toward the vortex.

```mermaid
flowchart LR
    A["Pieces.StampCoverage()<br/>white sprites, additive"] --> B["WorldFieldTarget<br/>half-res, PointClamp"]
    B --> C["InkSilhouette shader<br/>threshold + wobble + smear + bands + rim"]
    C --> D["Composite after DrawDust"]
```

### Pipeline

1. **Envelope** (`PostUpdateEverything`): `envelope = max(piece.GlowEnvelope)` over `EyeOfCthulhuWakeSystem.Pieces`, clamped 0-1. Everything below is skipped when it's `0`.
2. **Build** (hook on `On_Main.CheckMonoliths`): when `envelope > 0`, `field.Build()` re-stamps every piece into a `WorldFieldTarget` at **half resolution** (`FIELD_SCALE = 2`) with **additive** blending so overlapping pieces *sum* and fuse.
3. **Composite** (hook on `On_Main.DrawDust`): draws the field back at 2× scale with the `InkSilhouette` effect, `PointClamp` sampling, alpha-blended.

### Tuning constants

| Constant | Value | Effect |
|---|---|---|
| `FIELD_SCALE` | `2` | Resolution divisor; the chunky look relies on this |
| `THRESHOLD` | `0.30` | Coverage level at which ink exists. Low, so pieces fuse early |
| `BODY_ALPHA` | `0.9` | |
| `BANDS` | `3` | Number of tonal bands (posterisation) |
| `RIM_ALPHA` | `0.85` | |
| `WOBBLE` / `WOBBLE_SCALE` | `0.014` / `1.9` | Peak UV displacement and noise frequency |
| `WobbleDrift` | `(0.03, -0.05)` | Noise scroll direction |
| `SMEAR` | `0.09` | Radial smear at full wind-in |
| `SPIN` | `0.05` | |
| `FALLOFF` | `1.4` | How fast smear ramps up away from the focus |

### Details worth noting

- **Smear follows the vortex, not the pieces** (`pull = InkVortex.Fade`), so the silhouette doesn't tear toward a hole that hasn't opened yet.
- **World-locked wobble**: `uWorldOffset = Main.screenPosition / screenHeight` makes the noise boil in place while the camera pans, and `uZoom = Main.GameViewMatrix.Zoom` cancels the zoom the field has baked in. The [`ZoomHandler`](Cutscene-Zoom-Handler#frame-order-and-why-primeframezoom-exists) priming keeps this stable.
- **Focus in UV space**: `FocusUv()` transforms the vortex centre through `GameViewMatrix.TransformationMatrix` and divides by screen size.
- **Null-conditional parameter sets** (`effect.Parameters["x"]?.SetValue`): the shader compiler strips uniforms a pass doesn't reference, so missing parameters must not throw.
- Palette: a shade darker than the ink layer so pieces read as *denser* than the gas around them.

## Shader parameters

`Assets.Shaders.InkSilhouette` must expose (any may be optimised away):

| Parameter | Type | Source |
|---|---|---|
| `uNoiseTex` | `Texture2D` | `Assets.Textures.Noise.LiquidNoise` |
| `uTime` | `float` | `Main.timeForVisualEffects / 60` |
| `uFieldTexel` | `float2` | `FIELD_SCALE / screenSize` |
| `uAspect` | `float` | width / height |
| `uWorldOffset` | `float2` | `screenPosition / screenHeight` |
| `uZoom` | `float2` | `GameViewMatrix.Zoom` |
| `uWobble`, `uWobbleScale`, `uWobbleDrift` | `float`, `float`, `float2` | constants |
| `uCenter` | `float2` | vortex focus in 0-1 screen UV |
| `uSmear`, `uSpin`, `uFalloff` | `float` | constants × vortex pull |
| `uThreshold`, `uBodyAlpha`, `uBands` | `float` | constants |
| `uShadowColor` `(0.010, 0.011, 0.017)` | `float3` | palette |
| `uBodyColor` `(0.038, 0.035, 0.070)` | `float3` | palette |
| `uCoreColor` `(0.14, 0.13, 0.24)` | `float3` | palette |
| `uRimColor` `(0.70, 0.71, 0.85)` | `float3` | palette |
| `uRimAlpha` | `float` | constant |
| `uOpacity` | `float` | `envelope` |

The `.fx` source is not included in the archive.
