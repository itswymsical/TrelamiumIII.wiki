**Fields** are Trelamium III's shared system for soft body blobs visuals used in the entirety of the [Gas System](Gas-Overview), liquid VFX, and other Misc. Many small circular **nodes** are simulated as drifting particles, then drawn together so that nearby nodes fuse into a single organic silhouette (the classic *metaball* effect).

This page is the core guide and covers most of what you need to use or extend the system. The other Fields pages go deeper on specific areas:

| Page | Read it when you want to… |
|---|---|
| **Fields-Overview** (this page) | understand the whole system, spawn nodes, add a basic layer |
| [Fields-Layer-Authoring](Fields-Layer-Authoring) | tune physics, override hooks, design a `GasLook`, copy patterns from `SporeField` |
| [Fields-Rendering-Pipeline](Fields-Rendering-Pipeline) | understand stamping, render targets, channel packing, the world-anchored grid, culling |
| [Fields-Reference](Fields-Reference) | look up an API, a constant or a default; troubleshoot; read the known quirks |

> [!NOTE]
> Namespaces: `TrelamiumIII.Core.Graphics.Fields` (layers, nodes, targets), `TrelamiumIII.Core.Graphics.Fields.Layers` (concrete layers such as `SporeField`), and `TrelamiumIII.Core.Graphics` (`FieldStamp`, `FieldSurface`, `Blends`, `WorldFieldTarget`).

---

## Contents

1. [What Fields is (and isn't)](#1-what-fields-is-and-isnt)
2. [The core trick](#2-the-core-trick)
3. [Architecture at a glance](#3-architecture-at-a-glance)
4. [The frame lifecycle](#4-the-frame-lifecycle)
5. [FieldSystem: the owner](#5-fieldsystem-the-owner)
6. [FieldLayer: one family of blobs](#6-fieldlayer-one-family-of-blobs)
7. [FieldNode: one blob](#7-fieldnode-one-blob)
8. [Spawning nodes](#8-spawning-nodes)
9. [Per-tick simulation](#9-per-tick-simulation)
10. [Rendering in brief](#10-rendering-in-brief)
11. [Quick start: add a layer](#11-quick-start-add-a-layer)
12. [Multiplayer, servers and config](#12-multiplayer-servers-and-config)
13. [Performance cheat sheet](#13-performance-cheat-sheet)

---

## 1. What Fields is (and isn't)

Fields is the **visual half** of a larger idea:

- A `FieldLayer` owns a pool of nodes. Its nodes drift, collide with terrain, and are drawn. **They do not damage anything**, and nothing in a plain `FieldLayer` reads or writes entity state.
- A layer that should *act on the world* extends `GasField` (not part of this folder). Per the source comments, `GasField` adds emitters, entity contact sweeps, ownership, and an accumulated tile field (residues, liquid conversion, scorching), all on top of the behaviour described here.

Fields replaced two earlier, near-duplicate systems (a metaball system and a gas system). Their node structs, hooks, draw order and target handling were merged, so:

- there is **one** `ModSystem` driving every layer,
- there is **one** node struct, `FieldNode`,
- composite order is **explicit** (`LoadOrder`) instead of depending on which `ModSystem` happened to load first.

## 2. The core trick

```mermaid
flowchart LR
    A["Nodes<br/>(position, radius, life...)"] --> B["Stamp<br/>soft radial blob per node<br/>summed additively"]
    B --> C["Density field<br/>half-res HDR target"]
    C --> D["Composite shader<br/>cut at a threshold"]
    D --> E["Merged silhouette<br/>on screen"]
```

1. **Stamp.** Every node is drawn as a soft radial blob into an off-screen target, *additively*. Overlapping blobs sum into a continuous **density field**.
2. **Threshold.** That target is composited to the screen through the layer's shader, which cuts the field at a threshold.

Two blobs that merely sit near each other cross the threshold in the gap between them, so they **fuse into one silhouette**. That is the whole trick. The shader also applies a gain ("overdrive", `FieldStamp.Gain = 1.25`) so that blobs reliably fuse, then adds noise erosion, banded shading, an outline and optional extras (flow, heat, liquid highlight).

The field is stored at **half resolution** (2 world pixels per texel), since it's blurry data rather than an image, and the shader quantises its decisions to that grid. One field texel becomes one chunky output pixel, which gives the pixel-art look.

## 3. Architecture at a glance

| File | Type | Visibility | Role |
|---|---|---|---|
| `FieldSystem.cs` | `FieldSystem : ModSystem` | public | Discovers and owns all layers; hooks the frame (update, accumulate, composite). |
| `FieldLayer.cs` | `FieldLayer` (abstract) | public | A node pool + simulation + stamp geometry + composite for one material. The class you extend. |
| `FieldNode.cs` | `FieldNode` (struct) | public | One blob: position, velocity, radius, life, density, viscosity, temperature, ownership, anchoring. |
| `FieldTargetContent.cs` | `FieldTargetContent` | internal | The pair of off-screen render targets a layer accumulates into, plus the world-anchored grid math. |
| `FieldStampVertex.cs` | `FieldStampVertex` | internal | The custom vertex (two colours) used to stamp quads into both targets at once. |
| `FieldStamp.cs` | `FieldStamp` (static) | public | The colour/channel **convention**: gain, weight, encoding of density and attribute channels. |
| `FieldSurface.cs` | `FieldSurface` (static) | internal | Allocates the HDR render targets; the one place their format is chosen. |
| `GasLook.cs` | `GasLook` (record) | public | The material of a layer drawn through `GasFbm.fx`: colours, erosion, rim, liquid surface, hot ramp. |
| `Blends.cs` | `Blends` (static) | internal | Shared blend states (premultiplied additive, colour-only additive). |
| `WorldFieldTarget.cs` | `WorldFieldTarget` | internal | A general single-target world accumulator (sprite-based) for effects that must read the sum of many draws. |
| `SporeField.cs` | `SporeField : FieldLayer` | public | A concrete layer: drifting spore/ember-coloured mist with a static emitter API. |

Not in this folder but referenced: `GasField`, `ChemicalPayload`, `VFXConfig`, the `GasFbm.fx` and `FieldStamp.fx` shaders, and the `Assets` classes. See [Fields-Reference](Fields-Reference#out-of-scope-dependencies).

## 4. The frame lifecycle

Fields touches three points in every frame:

```mermaid
sequenceDiagram
    participant G as Game loop
    participant S as FieldSystem
    participant L as each FieldLayer (LoadOrder)
    G->>S: PostUpdateEverything
    S->>L: Update()  (simulate nodes, maybe free idle target)
    G->>S: On_Main.CheckMonoliths (after orig)
    S->>L: AccumulateField()  (stamp nodes into the targets)
    G->>S: On_Main.DrawDust (after orig)
    S->>L: CompositeToScreen()  (threshold + draw, then DrawOverlay)
```

| Hook | Runs | Why there |
|---|---|---|
| `PostUpdateEverything` | once per tick | After entities have moved, so anchors follow current positions. |
| `On_Main.CheckMonoliths` | once per frame, **before** the scene is drawn | The one point where Terraria expects mods to bind their own render targets. Nothing has claimed the backbuffer yet, so no target has to be stolen and restored mid-scene. |
| `On_Main.DrawDust` | once per frame, during scene draw | Puts the composite **in front of** tiles, NPCs and projectiles but **behind** the interface, which is where a cloud belongs. |

Within each hook, layers run **in ascending `LoadOrder`**. Composite order is literal draw order: a layer with a higher `LoadOrder` draws over those with lower values.

## 5. FieldSystem: the owner

`FieldSystem` is a `sealed ModSystem` with a static layer list.

**On mod load**

1. Reflects over `Mod.Code.GetTypes()` and instantiates every **non-abstract subclass of `FieldLayer`** with `Activator.CreateInstance` (so each layer needs a public parameterless constructor).
2. Sorts them by `LoadOrder`, calls `layer.Load()` on each, and adds them to the list.
3. On clients only (not `Main.dedServ`), installs the `CheckMonoliths` and `DrawDust` hooks.

**On mod unload** it flips a `loaded` flag off, calls `Unload()` on every layer, and clears the list.

There is no registration step. **Defining the class is registering the layer.**

```csharp
FieldSystem.Layers                  // IReadOnlyList<FieldLayer>, in composite order
FieldSystem.GetLayer<SporeField>()  // first layer of that type, or null
```

`GetLayer<T>()` is a linear scan, so cache the result if you call it in a hot path. It returns `null` if no layer of that type is registered (for example before `OnModLoad` has run or after unload), so null-check it, as `SporeField` does with its private `Layer` property. Note that on a dedicated server the layer instance still exists; it just never loaded its assets and refuses to spawn nodes.

## 6. FieldLayer: one family of blobs

Each layer is self-contained: **its own node pool, its own field target, its own shader, its own physics constants.** A subclass only has to supply two things:

```csharp
protected abstract Asset<Effect> Shader { get; }   // the composite effect
protected abstract string TexturePath { get; }     // the soft radial falloff stamped per node
```

Everything else has a default that can be overridden (see [Fields-Layer-Authoring](Fields-Layer-Authoring#2-property-reference)).

**Lifecycle**

| Phase | Method | What happens |
|---|---|---|
| Startup | `Load()` | Skipped on a dedicated server unless `SimulatesHeadless`. Requests the shader and stamp texture; on clients creates the `FieldTargetContent` (`PixelScale = 2`). |
| Every tick | `Update()` | `UpdateNodes()`, then `ReleaseTargetIfIdle()`. |
| Every frame | `AccumulateField()` / `CompositeToScreen()` | Driven by `FieldSystem` (see [section 4](#4-the-frame-lifecycle)). |
| Shutdown | `Unload()` | Frees the target, drops asset references, clears nodes. |

**Node budget.** A layer holds at most `MaxNodes = (int)(BaseMaxNodes × VFXConfig.MetaballCountMultiplier)` live nodes (default `BaseMaxNodes` is 400). When a spawn would exceed the budget, the **oldest** nodes are dropped, so a runaway emitter costs a thinner cloud rather than frame rate.

**Idle release.** After **300 consecutive ticks with zero nodes**, the layer frees its render targets. Bursty weapons don't churn a screen-sized surface between shots, but a layer used once in a boss fight doesn't hold GPU memory for the rest of the session. The targets are rebuilt on demand.

**`ClearNodes()`** drops every live node immediately (for an emitter that ended abruptly). It does not free the targets directly; idle release handles that.

## 7. FieldNode: one blob

`FieldNode` is a plain struct stored in a `List<FieldNode>`. It is the union of what the old metaball and gas nodes each carried; the unused fields cost about sixteen bytes per node, which at a 400-node budget wasn't worth a second type.

> [!IMPORTANT]
> **A node is not an entity.** It has no damage, no immunity frames and no netcode. `Owner` exists to answer "what is the gas allowed to do to the person who fired it", not to credit a hit. What acts on the world is the *layer*, via the hooks the simulation calls as nodes touch things.

| Field | Type | Meaning |
|---|---|---|
| `Position`, `Velocity` | `Vector2` | World position (pixels) and velocity (pixels per tick). |
| `Radius` | `float` | Half-extent of the stamp quad, in world pixels. |
| `Life`, `MaxLife` | `float` | Remaining and starting life, in ticks. |
| `Density` | `float` | 0 = buoyant, 1 = dense. Interpolates between the layer's buoyancy and gravity. |
| `Viscosity` | `float` | 0 = flows freely, 1 = sluggish. Scales drag; damps landing spread. |
| `Temperature` | `float` | Celsius. Read by reaction hooks and encoded for the shader; base physics ignores it. |
| `TypeId` | `int` | Which family of matter this node is, for layers that care (see `GasField.GasTypeID`). |
| `OnCeiling`, `OnFloor`, `OnWall` | `bool` | Contact flags from this tick's collision. |
| `EnclosedTicks` | `int` | Ticks spent inside solid tiles. |
| `ContactCooldown` | `int` | Ticks before the next entity contact sweep (used by acting layers). |
| `Owner` | `int` | `whoAmI` of the firing player, or `FieldNode.NoOwner` (`-1`). |
| `Payload` | `ChemicalPayload?` | The chemical release this node belongs to; null for ambient gas and on non-releasing clients. |
| `AnchorHost` | `Entity?` | The NPC or player this node rides, or `null` when it drifts freely. |
| `AnchorOffset`, `AnchorTicks` | `Vector2`, `int` | Offset from the host's visual centre; ticks of anchoring left. |
| `Pinned` | `bool` | Held where spawned: skips physics and terrain collision, only ages. |
| `Variant` | `byte` | Layer-defined sub-material (e.g. a strain). Never read by `FieldLayer`. |

**Computed members:** `IsAnchored` (host not null **and** `AnchorTicks > 0`), `Alpha` (`Life / MaxLife`, or 0 when `MaxLife <= 0`), `Active` (`Life > 0`), `IsOwnedBy(Player)`, and the constant `NoOwner = -1`.

## 8. Spawning nodes

Spawn from anywhere on the client (gameplay code, projectile AI, item hooks). Nothing is spawned for a purely visual layer on a dedicated server.

### Free-drifting node

```csharp
layer.SpawnNode(
    worldPosition, velocity,
    radius: 14f,
    life: 90f,
    density: -1f,      // negative = use the layer's default
    viscosity: -1f,    // negative = use the layer's default
    temperature: -1f,  // negative = use the layer's default
    owner: FieldNode.NoOwner,
    payload: null,
    pinned: false,
    variant: 0);
```

- `life <= 0` spawns nothing.
- Passing a **negative** `density`, `viscosity` or `temperature` means "take the layer default". A real `0` is valid and different.
- `pinned: true` holds the node at its spawn point for its whole life.

### Anchored node

```csharp
layer.SpawnAnchoredNode(host, worldPosition, velocity, radius, life, anchorTicks, ...);
```

The node rides `host` for `anchorTicks`, then **releases and drifts out the rest of its life**. A cloud clings, then falls off.

- The host is any `Entity` (NPC or Player). One overload serves both.
- Nothing spawns if the host is null or not `active`.
- The offset from the host is **captured once** at spawn, so the cloud keeps its shape as the host moves.
- Anchoring tracks the host's **visual** centre (`Center` plus `gfxOffY`), because players and NPCs are drawn offset from their hitbox while stepping over slopes and half-blocks. Anchoring to `Center` alone would detach visibly while walking.
- Anchored nodes **skip collision entirely**. On each tick they drift their offset by `Velocity` and damp it by 0.9.
- On release (timer expiry or host death), the node inherits **35 % of the host's velocity** so it slides off along the direction of travel.

### Spawn-time and re-entrancy rules

- `OnNodeSpawn(ref FieldNode node)` runs on the fully built node before it enters the list: the place to tweak a node per layer.
- **Nodes spawned during `UpdateNodes` are queued** and added afterwards. A hook may call `SpawnNode` (e.g. a contact that spawns a splash) without invalidating the iteration. Never touch the protected `nodes` list directly from a hook.

## 9. Per-tick simulation

`UpdateNodes()` iterates **backwards**, copies each node, runs the hooks on the copy, then writes it back or removes it if `Life <= 0`.

```
for i from last to first:
    node = nodes[i]
    UpdateNode(ref node, i)      // virtual: movement + life decay
    ApplyLighting(ref node)      // virtual: no-op by default
    if node.Life <= 0: remove
    else: nodes[i] = node
then flush nodes spawned during the loop
```

**Default `UpdateNode`:**

1. Anchored → `FollowAnchor`; else if not pinned → `ApplyPhysics` then `ResolveTileCollision`.
2. `Life -= LifeDecay`.

### Physics

```
netVertical = Lerp(-BuoyancyForce, GravityScale, Density)
Velocity.Y += netVertical
drag        = Lerp(Drag, Drag * 0.96, Viscosity)
Velocity   *= drag
Velocity    = clamp length to 64      // MAX_STEP × MAX_STEPS
```

Density 0 is fully buoyant (accelerates up by `BuoyancyForce`); density 1 is fully dense (accelerates down by `GravityScale`); in between they cancel somewhere. Positive buoyancy force means force toward −Y.

### Collision

Movement is **substepped**: no more than 8 px between collision tests (half a tile), up to 8 substeps per tick. Stepping stops at the first contact, and the contacting step spends *all* remaining distance so a node that lands still creeps as far along the surface as it should.

Each step checks the node's tile and its four cardinal neighbours:

| Situation | Result |
|---|---|
| **Inside a solid tile** | `EnclosedTicks++`, `OnEnclosed` hook, then velocity is *replaced* by 0.8 px/tick up (buoyant, `Density < 0.5`) or down (dense). `Life -= EnclosedLifePenalty`. Replacing the whole vector is deliberate: keeping horizontal motion let embedded nodes drill out the far side. |
| **Ceiling** (solid above, moving up) | Velocity flips, scaled by restitution `0.02`. `OnCeiling`. Lateral spread. `OnTileContact`. |
| **Floor** (solid below, moving down) | As ceiling, plus the node is snapped to the floor surface. If `PoolsOnFloor`, `Life -= EnclosedLifePenalty`. |
| **Wall** (solid left/right) | Horizontal velocity flips with restitution `0.02`. `OnWall`. `OnTileContact`. |
| **Liquid** (own tile, above, below) | `OnLiquidContact` for each tile with `LiquidAmount > 0`. |
| **Out of world bounds** | Counts as solid, so nodes can't escape and simulate forever. |

**Lateral spread** stops clouds stacking into columns: a node that lands on a floor or ceiling sheds vertical momentum sideways, by `0.40 × (1 − Viscosity)`. Open on both sides keeps and boosts existing sideways momentum plus jitter; open on one side pushes toward it; blocked on both sides (a one-tile pocket) loses 1 life and barely moves. Thick nodes (high viscosity) spread less.

### The default behaviours that differ per material

| Question | Property | Effect |
|---|---|---|
| Does it **pool** (liquid) or **creep** (gas) on the floor? | `PoolsOnFloor` | `true`: landing costs extra life, so it starts going away. `false`: it spreads along the surface. |
| Does it rise or sink? | `Density`, `BuoyancyForce`, `GravityScale` | See [physics tuning](Fields-Layer-Authoring#4-tuning-physics). |
| How sticky? | `Viscosity`, `Drag` | Thicker = slower, spreads less. |

## 10. Rendering in brief

Full detail is in [Fields-Rendering-Pipeline](Fields-Rendering-Pipeline). The short version:

1. **Geometry.** Each node becomes a quad (4 `FieldStampVertex`, 28 bytes each) carrying **two** colours, one per render target. The quad can be stretched along the node's heading (`StampStretch`), area-preserving.
2. **Accumulate** (`CheckMonoliths`). The quads are drawn in one indexed call into **two HDR targets at once** (multiple render target) with a plain additive blend:
   - **Density target**: coverage (R), brightness (G), temperature (B), age (A).
   - **Attribute target**: flow X (R), flow Y (G), bind (B), variant (A).
   Every channel is pre-multiplied by the node's **weight** (`alpha²`), so a shader can recover any value by **dividing by coverage**.
3. **Composite** (`DrawDust`). Only the **sub-rectangle** that nodes can cover (clipped to the view) is drawn, through the layer's shader, using point sampling so the chunky grid survives. Then `DrawOverlay` runs for glints and embers that a threshold can't produce.

The grid is **anchored to the world**, not the screen (origin floored to the texel grid), so panning and zooming never re-cut the field or make the noise slide.

### Appearance: `GasLook`

For layers using `GasFbm.fx`, set `Look` to a `GasLook` record: colour ramp (shadow/body/core), outline, noise erosion, banding, flow, temperature-to-hot-colour blend, liquid highlight. Four presets exist (`Smoke`, `Flame`, `Spore`, `Frost`); use `with { ... }` to customise. Full table: [Fields-Layer-Authoring](Fields-Layer-Authoring#5-gaslook-reference).

## 11. Quick start: add a layer

**1. Create the class.** Anywhere in the mod assembly, non-abstract, with a parameterless constructor. It is discovered automatically.

```csharp
using ReLogic.Content;

namespace TrelamiumIII.Core.Graphics.Fields.Layers;

public sealed class MistField : FieldLayer
{
    public override int LoadOrder => 60;                 // lower = drawn first (underneath)

    protected override Asset<Effect> Shader => Assets.Shaders.GasFbm.Asset;
    protected override string TexturePath => Assets.Textures.VFX.RadialGradient.KEY;

    // Light, slow, slightly sticky
    protected override float DefaultDensity => 0.2f;
    protected override float DefaultViscosity => 0.4f;

    protected override GasLook Look { get; } = GasLook.Smoke with
    {
        Threshold = 0.2f,
        NoiseStrength = 0.3f,
        Body = new Vector3(0.55f, 0.6f, 0.7f),
    };

    private static MistField? Layer => FieldSystem.GetLayer<MistField>();

    public static void Puff(Vector2 position, Vector2 velocity)
    {
        Layer?.SpawnNode(
            position + Main.rand.NextVector2Circular(4f, 4f),
            velocity,
            radius: Main.rand.NextFloat(10f, 18f),
            life: Main.rand.NextFloat(60f, 100f));
    }
}
```

**2. Call it from gameplay.**

```csharp
// in a projectile's AI, a buff's Update, an item's Shoot, ...
MistField.Puff(Projectile.Center, Projectile.velocity * 0.2f);
```

**3. Tune.** Override only what you need: [Fields-Layer-Authoring](Fields-Layer-Authoring) lists every property and hook. A custom shader is also possible; `Shader` is any `Effect`. The `Look` property only applies to `GasFbm.fx`.

The pattern used by `SporeField` is the recommended one: **a private static `Layer` accessor plus public static emitter methods** (`Splat`, `Burst`, `Trail`, ...) so callers never touch the layer instance. See the [SporeField walkthrough](Fields-Layer-Authoring#7-worked-example-sporefield).

## 12. Multiplayer, servers and config

| Topic | Behaviour |
|---|---|
| **Dedicated server** | `FieldSystem` installs no draw hooks. A purely visual layer does not load, and `SpawnNode` is a no-op there. |
| **Headless layers** | A layer that changes world state (residue, liquid conversion, scorching) must keep simulating with no screen: override `SimulatesHeadless => true`. On the server such a layer requests its shader and texture assets but creates no render target. |
| **Netcode** | Nodes carry none. Sync whatever *causes* a spawn (a projectile, a buff) and have each client spawn its own nodes. `Payload` is null on non-releasing clients. |
| **Ownership** | `Owner` is `whoAmI` or `NoOwner`. Hooks use `IsOwnedBy(player)` to decide what a cloud may do to its own thrower; owner survives into any residue the node pools into. |
| **Config** | `VFXConfig.MetaballCountMultiplier` scales every layer's node budget. |

## 13. Performance cheat sheet

- **Budget cap.** 400 nodes by default, scaled by the config multiplier; oldest nodes drop first.
- **Half-res field.** 2 world pixels per texel; zoom upscales it with everything else.
- **Bounds culling.** The composite draws only the rectangle the nodes can cover, clipped to the view. A cloud entirely off-screen costs **nothing** (no accumulate, no composite). A full-screen quad would pay a four-octave FBM and five field taps per pixel even to discard everything.
- **Idle release.** Targets are freed after 300 empty ticks.
- **Single draw call per layer** for the stamp (indexed quads), instead of one `SpriteBatch` draw per node.
- **Buffer growth in powers of two** (minimum 64 quads), index pattern written once per growth.
- **Flat-cost sampling.** `SampleAverageLight` takes at most 32 samples regardless of cloud size.
- **Reduce `Radius` and node count, not just life,** when tuning: cost scales with covered pixels and node count.

---

**Next:** [Fields-Layer-Authoring](Fields-Layer-Authoring) · [Fields-Rendering-Pipeline](Fields-Rendering-Pipeline) · [Fields-Reference](Fields-Reference)
