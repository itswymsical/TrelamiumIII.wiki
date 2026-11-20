Everything about throwing gas: what an **emitter** is, how a **burst** is built from a `BurstProfile`, how arms fly, bounce, lay nodes and **crawl along terrain**, and exactly how they **deal damage** and share immunity.

Start with [Gas-Overview](Gas-Overview) if you haven't. Lookups, `ChemicalGasField`, troubleshooting and quirks are in [Gas-Reference](Gas-Reference). The nodes an emitter lays are ordinary [Fields](Fields-Overview) nodes.

## Contents

1. [The idea](#1-the-idea)
2. [GasEmitter: field reference](#2-gasemitter-field-reference)
3. [The emitter tick](#3-the-emitter-tick)
4. [EmitterProfile: one arm as data](#4-emitterprofile-one-arm-as-data)
5. [Bursts: BurstProfile](#5-bursts-burstprofile)
6. [Flight, collision and bounces](#6-flight-collision-and-bounces)
7. [Emission: what an arm lays](#7-emission-what-an-arm-lays)
8. [Crawling: SurfaceCrawl](#8-crawling-surfacecrawl)
9. [Damage and immunity](#9-damage-and-immunity)
10. [Hooks and recipes](#10-hooks-and-recipes)

---

## 1. The idea

```mermaid
flowchart LR
    P["BurstProfile<br/>shape, counts, speeds, arc"] --> S["SpawnBurst<br/>one call"]
    S --> E1["Emitter (arm 0)"]
    S --> E2["Emitter (arm 1)"]
    S --> E3["Emitter (arm n)"]
    E1 --> N["Lays a FieldNode<br/>every Interval ticks"]
    E2 --> N
    E3 --> N
    N --> V["Drawn by the Fields pipeline"]
```

A flask shatters into a *spray*. The spray is not many nodes launched at once: each **arm** is an invisible moving point (an emitter) that **lays one node per `Interval` ticks behind it** for its lifetime. Arms leave trails; trails merge into a cloud.

Emitters are a plain struct in a list on the layer, not projectiles. They replaced invisible `ModProjectile` carriers that each consumed a slot in the 1,000-projectile array purely to fly for fifteen ticks. Nothing in the archive caps how many emitters exist; budget them through burst counts.

## 2. GasEmitter: field reference

`public struct GasEmitter` (namespace `TrelamiumIII.Core.Gas`). Built from an `EmitterProfile` by `SpawnEmitter`; you rarely construct one by hand.

| Field | Type | Meaning |
|---|---|---|
| `Position`, `Velocity` | `Vector2` | World position and velocity (pixels, pixels per tick). |
| `Life`, `MaxLife` | `float` | Ticks remaining and starting ticks. Hitting 0 removes it. |
| `Gravity`, `Drag` | `float` | Added to `Velocity.Y` each tick; multiplier on `Velocity` each tick. |
| `NodeRadius` | `float` | Radius of each node it lays (before growth). |
| `NodeLife` | `float` | Life of each node it lays. |
| `NodeScatter` | `Vector2` | Half-extents of the **ellipse** each node's velocity is jittered in. |
| `Inheritance` | `float` | Fraction of the emitter's velocity given to each node. |
| `Growth` | `float` | `0` = constant radius; up to `1` = starts at nothing. See [section 7](#7-emission-what-an-arm-lays). |
| `Interval` | `byte` | Ticks between nodes. `SpawnEmitter` clamps it to at least 1. |
| `Timer` | `byte` | Ticks until the next node. Starts at 0, so the **first node lands on the first tick**. |
| `BouncesLeft` | `byte` | Deflections remaining before it dies on terrain. |
| `Restitution` | `float` | Fraction of speed kept on the flipped axis in a bounce. |
| `TileCollide` | `bool` | Whether it collides with terrain at all. |
| `Owner` | `int` | `whoAmI` of the thrower, or `FieldNode.NoOwner`. Passed to every node it lays. |
| `Payload` | `ChemicalPayload?` | Passed to every node it lays. |
| `Damage` | `int` | Damage on a hit. `0` means harmless and **skips the hit sweep entirely**. |
| `Knockback` | `float` | Knockback on a hit. |
| `HitCooldown` | `int` | Ticks before this arm may hit again. |
| `Variant` | `byte` | Arm identity. `SpawnBurst` sets it to the arm index. **Carried, never read by `GasField`**, and not copied onto the nodes it lays. |
| `Volume` | `float` | How much surface a crawler can cover, in pixels of travel. |
| `Crawl` | `CrawlMode` | `None`, `Floor` or `Wall`. Anything but `None` means the arm follows terrain instead of flying. |

**Computed:** `Progress` (0 at spawn rising to 1 at expiry; `1` if `MaxLife <= 0`), `Active` (`Life > 0`), `IsLocallyOwned` (`SinglePlayer` or `Owner == Main.myPlayer`; not used by any code in this archive).

## 3. The emitter tick

`UpdateEmitters()` runs **before** the layer's nodes are simulated (see [Gas-Overview §5](Gas-Overview#5-the-tick)), iterating backwards. For each emitter, `UpdateEmitter` does, **in this order**:

```mermaid
flowchart TD
    A["MoveEmitter<br/>crawl, or gravity + drag + tile collision"] --> B{"Damage > 0?"}
    B -- yes --> C["SweepEmitterContacts<br/>first NPC in a 22x22 box"]
    B -- no --> D
    C --> D{"Timer > 0?"}
    D -- yes --> E["Timer--"]
    D -- no --> F["Emit a node<br/>Timer = Interval - 1"]
    E --> G["Life--"]
    F --> G
    G --> H{"Life <= 0?"}
    H -- yes --> I["OnEmitterExpire, remove"]
    H -- no --> J["keep"]
```

- **Move, then hit, then emit.** The node is laid at the arm's *new* position.
- A node is emitted on the **first** tick, then every `Interval` ticks. An arm with `Lifetime` ticks of life lays **`ceil(Lifetime / Interval)`** nodes.
- If a tile hit sets `Life = 0` during the move, the arm still runs the rest of that tick (including a possible emission at its unmoved position), then is removed.
- Because emitters tick before the layer's nodes, the nodes they lay are **added immediately** and simulated in the *same* tick.

## 4. EmitterProfile: one arm as data

`public readonly record struct EmitterProfile`, copied field-for-field into a `GasEmitter` by `SpawnEmitter`.

| Property | Type | `Default` | `Ballistic` | Meaning |
|---|---|---|---|---|
| `Lifetime` | `int` | `15` | `100` | Ticks the arm exists. |
| `NodeRadius` | `float` | `9` | `9` | Radius of laid nodes. |
| `NodeLife` | `float` | `80` | `30` | Life of laid nodes. |
| `NodeScatter` | `Vector2` | `(1.5, 1.5)` | `(7.5, 7.5)` | Velocity jitter ellipse of laid nodes. |
| `Inheritance` | `float` | `0.5` | `0.2` | Share of the arm's velocity handed to each node. |
| `Growth` | `float` | `0` | `0` | Radius ramp. |
| `Interval` | `byte` | `1` | `1` | Ticks between nodes. |
| `Gravity` | `float` | `0` | `0.32` | Per-tick `Velocity.Y` increase. |
| `Drag` | `float` | `1` | `0.992` | Per-tick velocity multiplier. |
| `Bounces` | `byte` | `0` | `2` | Terrain deflections before it dies. |
| `Restitution` | `float` | `0` | `0.42` | Speed kept on the flipped axis. |
| `TileCollide` | `bool` | `false` | `true` | Collide with terrain. |
| `Volume` | `float` | `0` | `0` | Crawl budget. |
| `Crawl` | `CrawlMode` | `None` | `None` | Start crawling instead of flying. |

`Ballistic` is `Default with { ... }`: a slow-burning arc that bounces twice, like molten metal.

> [!WARNING]
> **`default(EmitterProfile)` is not `EmitterProfile.Default`.** A zeroed profile has `Drag = 0` (the arm stops dead after one tick of movement) and `Interval = 0` (clamped to 1 by `SpawnEmitter`, so it lays a node every tick; the property's doc comment says it would emit *nothing*, which the clamp contradicts). Always start from `Default` or `Ballistic` and use `with`.

**Practical use:**

```csharp
static readonly EmitterProfile Thick = EmitterProfile.Default with
{
    Lifetime = 24,
    NodeRadius = 12f,
    Interval = 2,          // half as many nodes
    Growth = 0.6f,         // starts small, fills out
};
```

## 5. Bursts: BurstProfile

A `BurstProfile` is a **whole burst as data**: how many arms, how fast, what shape, and which `EmitterProfile` each arm uses. It was extracted from six near-identical copies of the same forty lines in the flask code.

### FloatRange

`readonly record struct FloatRange(float Min, float Max)`:

| Member | Behaviour |
|---|---|
| `Roll()` | Uniform random float in `[Min, Max]`. |
| `RollCount()` | Random **integer** in `[ (int)Min, (int)Max )`: **Max is exclusive**. `Max` is raised to at least `Min + 1`, so it never throws. |
| `At(t)` | `Lerp(Min, Max, t)`. `Min > Max` is fine (it just reverses). |

> [!NOTE]
> Because `RollCount` excludes `Max`, `new FloatRange(16, 24)` produces **16 to 23** arms, not 24.

### BurstShape

| Shape | Behaviour |
|---|---|
| `Scatter` | Each arm is an independent random draw inside a cone. Reads as a spray or puff. |
| `Fan` | Ground: arms are laid out in order across an arc. Air: arms are spread evenly around a full circle. Reads as a deliberate shatter. |

### Properties

| Property | Type | Meaning |
|---|---|---|
| `Shape` | `BurstShape` | `Scatter` or `Fan`. |
| `AirCount`, `GroundCount` | `FloatRange` | Arm count in the open vs against a surface (`RollCount`, so max exclusive). |
| `AirSpeed` | `FloatRange` | Arm speed in the open. Fan air: `Roll()`; also used by Scatter when not grounded. |
| `GroundSpeed` | `FloatRange` | **Fan:** `Min` at the centre of the fan, `Max` at its edges (via `At(fromCentre)`). **Scatter:** `Roll()`. |
| `Arc` | `float` | **Fan:** the *full width* of the ground fan, radians. **Scatter:** the *half-angle* of the cone (arms are rotated by a random amount within ±`Arc`). |
| `UpwardBias` | `float` | `0..1`: tilt the ground burst toward straight up. See below. |
| `CoreCut`, `BodyCut` | `float` | Edge thresholds splitting arms between `Core`, `Body` and `Droplet`. |
| `Core`, `Body`, `Droplet` | `EmitterProfile` | The arm profile for each class. |
| `OriginOffset` | `float` | Pixels to start the burst along its outward direction (ground only). |
| `DamageShare` | `float` | Fraction of the thrower's damage each arm carries. |

`Select(edge)`: `edge < CoreCut → Core`; `edge < BodyCut → Body`; else `Droplet`.

### What SpawnBurst does

```csharp
layer.SpawnBurst(in profile, origin, direction, grounded, owner, damage, knockback, payload);
```

1. **Outward direction** = `direction` normalised (fallback: straight up).
2. **Upward bias** (ground only): if `UpwardBias > 0` and the surface faces upward *at all* (the upward dot product is ≥ 0, which includes a vertical wall), blend `outward` toward straight up by `UpwardBias`. A **ceiling** (facing down) gets no bias.
3. **Count** = `RollCount` of `GroundCount` or `AirCount`; return if ≤ 0.
4. **Start point** = `origin`, pushed `OriginOffset` along the *biased* `outward` when grounded.
5. **Per-arm damage** = `round(damage × DamageShare)`. Knockback is not scaled.
6. **Each arm** gets a velocity and an `edge` value (below), is classified with `Select(edge)`, and is spawned with `SpawnEmitter(..., variant: armIndex, payload)`. All arms share the same `owner` and `payload`.

### Arm geometry

| Case | Velocity | `edge` |
|---|---|---|
| **Fan, air** | Evenly spaced around the circle: angle `2π × (i / count) + rand(−0.2, 0.2)`, speed `AirSpeed.Roll()` | Random `0..1` |
| **Fan, ground** | `half = Arc / 2`. Arm `i` sits in slot `(i + rand(0.15, 0.85)) / count` across `−half..+half`; direction `outward` rotated by that angle; speed `GroundSpeed.At(fromCentre) × rand(0.85, 1.15)` | `fromCentre = abs(angle) / half` (0 at centre, →1 at the rim) |
| **Scatter** | `outward` rotated randomly within ±`Arc`; speed `Roll()` of ground or air speed | Random `0..1` |

The jitter in a ground fan is applied *within* each arm's slot (15 to 85 %), so arms stay in order and never cross.

**Consequence for ground fans:** `edge` is the arm's angular distance from the fan axis, so with `CoreCut 0.3 / BodyCut 0.7` the **central** arms are `Core`, the next band `Body`, and the **outermost** arms `Droplet`. In the air (and in Scatter) `edge` is random, so the same split is just a random 30 / 40 / 30 mix.

### Presets

| | `FlaskShatter` | `Vent` |
|---|---|---|
| `Shape` | `Fan` | `Scatter` |
| `AirCount` | `16–24` → **16 to 23** arms | `16–22` → 16 to 21 |
| `GroundCount` | `11–19` → **11 to 18** arms | `16–22` → 16 to 21 |
| `AirSpeed` | `3.5–5.5` | `2–9` |
| `GroundSpeed` | `7.5 → 6` (faster at the centre: stands up) | `2–9` |
| `Arc` | `0.9π` (162° fan) | `π/2` (±90°) |
| `UpwardBias` | `0.35` | `0.5` |
| `CoreCut` / `BodyCut` | `0.3` / `0.7` | `1` / `1` (every arm is `Core`) |
| `Core`, `Body`, `Droplet` | `EmitterProfile.Default` ×3 | `EmitterProfile.Default` ×3 |
| `OriginOffset` | `2` | `0` |
| `DamageShare` | `0` | `0` |

> [!IMPORTANT]
> **Both presets have `DamageShare = 0`**: their arms are harmless. A flask that should hurt must set `DamageShare = 1` (or whatever share) with `with`, and pass a `damage` to `SpawnBurst`.

### A custom burst

```csharp
public static readonly BurstProfile MoltenSplash = BurstProfile.FlaskShatter with
{
    GroundCount = new FloatRange(10, 15),                // 10 to 14 arms
    Core    = EmitterProfile.Ballistic with { Lifetime = 50, NodeRadius = 11f },
    Body    = EmitterProfile.Default   with { Lifetime = 20, NodeRadius = 10f, Interval = 2 },
    Droplet = EmitterProfile.Default   with { Lifetime = 12, NodeRadius = 7f },
    DamageShare = 1f,
};

layer.SpawnBurst(MoltenSplash, hitPoint, surfaceNormal, grounded: true,
                 owner: Projectile.owner, damage: Projectile.damage, knockback: Projectile.knockBack);
```

## 6. Flight, collision and bounces

`MoveEmitter` (virtual):

```
if Crawl != None:  Crawl(...)  and stop
Velocity.Y += Gravity
Velocity   *= Drag
if not TileCollide:   Position += Velocity
else:
    clamp |Velocity| to 15
    MoveEmitterAgainstTiles
```

### Non-colliding arms

Unclamped: `Position += Velocity`. Over `n` ticks from speed `v₀` with no gravity:

```
distance ≈ v₀ × n                         (Drag = 1)
distance ≈ v₀ × d × (1 − dⁿ) / (1 − d)    (Drag = d < 1)
```

For example a `FlaskShatter` air arm at 3.5 to 5.5 px/tick with `Default` (Drag 1, 15 ticks) reaches 52 to 82 px.

### Colliding arms: `MoveEmitterAgainstTiles`

A **point test** against the destination tile (not a swept box). Speed is clamped to `15` px/tick (`MAX_COLLIDING_SPEED`) so one step is always under a tile and a one-tile floor can't be skipped. The cost of the point test is that a fast arm may clip a corner and lose a bounce, which the source judges unnoticeable.

If the destination tile is open, the arm moves. If it is solid:

1. **Find the normal** by probing the axes separately: solid at `(nextX, currentY)` → `normal.X = −sign(vx)`; solid at `(currentX, nextY)` → `normal.Y = −sign(vy)`. If neither (a diagonal corner hit), `normal = −normalise(velocity)`.
2. **Decide:** if `BouncesLeft == 0` **or** `OnEmitterBounce` returns `false` → `Life = 0` (the arm ends). **When `BouncesLeft` is 0 the hook is not called at all.**
3. Otherwise `BouncesLeft--`, flip each velocity component that has a non-zero normal component (`v = −v × Restitution`; the tangential component is untouched, so there's no friction), then `Position += Velocity`.

> [!TIP]
> To react to an arm's **final** landing (start a crawl, splash, scorch), give the profile **at least one bounce**, handle it in `OnEmitterBounce`, and return `true` (deflection still runs after the hook) or `false` to end the arm there. With `Bounces = 0` the arm simply dies on contact and the hook never fires.

`OnEmitterBounce(ref emitter, Vector2 normal, int tileX, int tileY)` runs **before** the deflection, so `emitter.Velocity` is still the arrival velocity.

## 7. Emission: what an arm lays

`Emit(ref emitter)` (virtual) calls `SpawnNode(emitter.Position, velocity, radius, NodeLife, owner, payload)`:

```
radius   = NodeRadius × ( Growth > 0 ? Lerp(1 − Growth, 1, √Progress) : 1 )
velocity = Velocity × Inheritance + random point in ellipse (NodeScatter.X, NodeScatter.Y)
skip if radius <= 0 or NodeLife <= 0
```

- Density, viscosity and temperature come from the **layer's defaults** (not the emitter).
- `GasField.OnNodeSpawn` then applies the payload's life and spread multipliers (see [Gas-Overview §6](Gas-Overview#6-acting-nodes-payloads-and-contact-sweeps)).
- **Growth is square-rooted** so an arm reaches most of its final size in the first third of its life; a linear ramp would read as an inflating balloon rather than a splash. `Growth = 0.5` at one third of life gives `0.5 + 0.5 × 0.577 ≈ 0.79` of full radius.
- **`Growth = 1` skips the first node** (radius 0 at `Progress = 0`).

### How much does an arm cost?

| Arm | Nodes laid |
|---|---|
| `Default` (Lifetime 15, Interval 1) | 15 |
| `Default` with `Interval = 3` | 5 |
| `Ballistic` (Lifetime 100, Interval 1) | up to 100, fewer if it dies on terrain; at most about 30 alive at once (NodeLife 30) |
| A `FlaskShatter` ground burst | 11 to 18 arms × 15 ≈ **165 to 270** |
| A `FlaskShatter` air burst | 16 to 23 arms × 15 ≈ **240 to 345** |

Against a ceiling of 900 nodes, plan on a few bursts, not dozens, being live at once. Thin heavy arms with `Interval`, shorter `Lifetime`, or fewer `Core` arms.

## 8. Crawling: SurfaceCrawl

A **crawler** is an arm that follows the terrain surface instead of flying: a liquid pooling along a floor, running over a ledge and down a wall. It walks a **tile grid** rather than simulating physics, which keeps it from snagging on slopes or jittering through corners.

### Types

`CrawlMode : byte`: `None` (ballistic), `Floor` (running along a floor; direction is the sign of `Velocity.X`), `Wall` (running up or down a wall; direction is the sign of `Velocity.Y`).

`CrawlRules(int StepUp, int StepDown, bool Climbs)`:

| Preset | StepUp | StepDown | Climbs | Meaning |
|---|---|---|---|---|
| `Liquid` | 1 | 2 | false | Steps up one tile, follows ground down two, **dies** against anything taller. The `GasField` default. |
| `Climbing` | 1 | 2 | true | Same, but a taller wall is **climbed** instead of ending the arm. |

Layer knobs: `CrawlRules` (virtual, default `Liquid`) and `CrawlSpeed(in emitter)` (virtual, default `3` px/tick). Per tick the step is `min(CrawlSpeed, 8, max(Volume, 0.5))`; after a step that kept crawling, `Volume −= step`, and the arm dies when `Volume <= 0`. Crawl **ignores gravity, drag and `TileCollide`**. Crawl distance is therefore `Volume` pixels (`Volume 300` at speed 3 is about 100 ticks, unless `Lifetime` ends it first). If a step ended the crawl (`Crawl` became `None`, e.g. the wall ended), no volume is spent that tick and the arm continues ballistically with whatever gravity, drag and collision its profile has.

Constants: `Gap = 1` px (how far off a surface the crawler sits, so it never lies inside the tile), `MaxStep = 8` px (cap per tick, half a tile).

### State machine

```mermaid
stateDiagram-v2
    [*] --> Floor
    [*] --> Wall
    Floor --> Floor : step, up to StepUp tiles up or StepDown down
    Floor --> Wall : wall taller than StepUp and Climbs
    Floor --> Wall : drop deeper than StepDown, runs down the ledge face
    Floor --> [*] : blocked and not Climbs
    Wall --> Floor : reaches a floor, turns away from the wall
    Wall --> Floor : reaches the top of a wall, runs over it
    Wall --> None : wall ends while descending, falls
    Wall --> [*] : ceiling reached or wall lost going up
    None --> [*] : ballistic rules take over
```

### Floor stepping (`StepFloor`)

Direction is the sign of `Velocity.X`. The crawler moves `speed` pixels and looks at the destination column:

- **Solid ahead:** measure the **rise**. `Rise()` counts how many tiles tall the obstacle is; it returns `0` if it exceeds `StepUp` or there's no **headroom** in the current column above the step. If the rise is `0`: `Climbs` → turn up the wall (`TurnUpWall`), else the arm ends. Otherwise the crawler's row moves up by the rise.
- **Open ahead:** follow the ground down. It drops while the tile below is open, up to `StepDown` tiles. Beyond that it **turns over the ledge** (`TurnOverLedge`) and starts running down the vertical face.
- It then sits at `(nextX, (row + 1) × 16 − Gap)`, with `Velocity = (dir × speed, 0)`.

### Wall stepping

**Down** (`StepWallDown`): if the next tile is solid it has **hit a floor**; it snaps to just above it and checks which side the wall is on, then runs along the floor **away** from the wall (`Floor`). If neither or both sides are solid (a shaft, or open air) it simply ends. If the wall to both sides is gone, it becomes `CrawlMode.None` and **falls**.

**Up** (`StepWallUp`): needs a wall on a side (`WallSide`, preferring left). If there is none, or the tile ahead is solid (a ceiling), it ends. If the neighbouring wall tile at the next height is open, it has reached the **top of the wall** and turns onto it, running over in the wall's direction (`Floor`).

### Helpers for starting a crawl

All `public static` on `SurfaceCrawl`:

| Helper | Meaning |
|---|---|
| `Outward(in emitter)` | Unit vector pointing out of the surface it's on: up for `Floor`, ±X for `Wall`. |
| `SurfaceTile(in emitter)` | The tile the crawler is standing on or against (`Position − Outward × 8`). |
| `FloorStart(landing, tileY)` | Where a floor run starts after landing on the floor tile in row `tileY`: `(landing.X, tileY × 16 − Gap)`, just above that tile. |
| `WallStart(landing, normal, tileX)` | Position to start a wall crawl against the face of `tileX` on the side `normal` points. |
| `CanStart(start, direction, rules)` | `true` if the crawler could take its first step: `Climbs`, or open ahead, or a step that fits `StepUp`. Avoids spawning a crawler that dies instantly. |
| `IsSupported(position)` | `true` if a node at that position has a solid tile below or beside it to hold onto. |

The source documents these as the tools for **starting a crawl after a landing**. `GasField` itself does not switch an arm into crawl mode on landing; a layer does that from `OnEmitterBounce` (set `emitter.Crawl`, set `Position` with `FloorStart`/`WallStart`, give it a `Volume`), or by spawning the arm with `Crawl` and `Volume` set in its profile when the start position is already on a surface.

Slopes and half bricks count as **open** for crawling (`IsSolidTile` only reports full solid tiles, per the source docs), so crawlers glide off them.

## 9. Damage and immunity

### Which arms hit

Only arms with `Damage > 0` sweep. `SweepEmitterContacts`:

- Skips while `HitCooldown > 0` (decrementing it).
- Builds a **22 × 22 box** centred on the arm (`EMITTER_HIT_RADIUS = 11`). The old burst projectiles were 22 × 22 and the arms were tuned against that reach; a point test would make them all miss.
- Takes the **first** NPC in slot order that is `active`, passes `CanAffect`, and whose `Hitbox` intersects the box. **First, not all, and not nearest:** an arm is a thrown object, and one thrown object striking six stacked enemies in a tick isn't what damage numbers were written for. (Node sweeps, by contrast, affect everything in the cloud.)
- Calls `OnEmitterHitNPC` and sets `HitCooldown = 10` (even if the strike didn't land).
- Players are **not** swept: the player hit hook is commented out.

### What a landed hit does (`Strike`)

```csharp
protected bool Strike(in GasEmitter emitter, NPC npc);   // uses emitter.Damage, Knockback, Velocity.X sign, Owner
protected bool Strike(NPC npc, int damage, float knockback, int direction, int owner);
```

In order:

1. **Gate:** `damage <= 0`, **or** not (single player **or** `owner == Main.myPlayer`) → return `false`. Damage is single-sourced to the owning client. `OnEmitterHitNPC` still runs on every client so cosmetic reactions play everywhere.
2. **Immunity:** if `owner` is a valid player index and `npc.immune[owner] > 0` → return `false`.
3. If owned: set `npc.immune[owner] = 10` (`EMITTER_IMMUNITY`).
4. `npc.SimpleStrikeNPC(damage, direction (0 → 1), crit: false, knockback, EmitterDamageClass, noPlayerInteraction: owner < 0)`.
5. `DamageMeterSystem.Credit(owner, npc, dealt, DamageMeterSource.Hit)`.
6. Return `true`.

**Why two cooldowns.** They are two halves of one guard:

| Guard | Stops |
|---|---|
| `npc.immune[owner]` = 10 ticks (vanilla's per-player slot) | Twenty arms of one burst all landing on the same frame: a burst counts as **one hit**. Without it `SimpleStrikeNPC` (which doesn't touch this array) would apply every arm. |
| `HitCooldown` = 10 ticks (per arm) | One arm re-hitting as it crosses a large target after the shared window lapses. |

Because it uses the same slot vanilla projectiles use, an emitter hit also blocks that player's other immunity-slot-based hits on the same NPC for those ten ticks, and vice versa.

`OnEmitterHitNPC` default: `if (Strike(...)) emitter.Payload?.Hit(npc, this as ChemicalGasField);`, i.e. the payload's direct-hit chemistry runs only on the client whose strike landed.

### The player overload

`Strike(Player, ...)` exists but is **dormant**: `OnEmitterHitPlayer` is commented out, so nothing calls it. As written it applies `Player.Hurt` with **no ownership or netmode gate and no immunity check**, always returns `true`, and builds its death reason from an empty localisation key. If you enable player hits, add those yourself. See [Gas-Reference: Known quirks](Gas-Reference#known-quirks).

### Damage class

`EmitterDamageClass` is virtual: `DamageClass.Generic` in `GasField`; `ChemicalDamageClass` in `ChemicalGasField`, so burst hits scale with the same accessories, stats and tooltips as the flask itself.

## 10. Hooks and recipes

### Emitter hooks (all `protected virtual` on `GasField`)

| Hook | Signature | When | Notes |
|---|---|---|---|
| `OnEmitterSpawn` | `(ref GasEmitter emitter)` | Built emitter, before it joins the list | Set `Life = 0` to **refuse** the arm. Adjust anything. |
| `UpdateEmitter` | `(ref GasEmitter emitter, int index)` | Once per emitter per tick | Default is move, hit, emit, age. Call `base` unless replacing it all. |
| `MoveEmitter` | `(ref GasEmitter emitter)` | From `UpdateEmitter` | Override for homing, spirals, custom motion. |
| `Emit` | `(ref GasEmitter emitter)` | When the timer hits | Override to change what is laid (e.g. alternate densities). |
| `OnEmitterBounce` | `(ref GasEmitter emitter, Vector2 normal, int tileX, int tileY)` → `bool` | Terrain hit with a bounce left | `false` ends the arm. Runs before deflection. |
| `OnEmitterHitNPC` | `(ref GasEmitter emitter, NPC npc)` | A damaging arm overlaps an NPC | Runs on **every** client; only `Strike` is gated to the owner. |
| `OnEmitterExpire` | `(in GasEmitter emitter)` | After removal | Last chance to leave something (a puddle node, a sound). Also fires for arms killed on terrain. |
| `CrawlRules` / `CrawlSpeed(in emitter)` | property / method | Each crawl step | See [section 8](#8-crawling-surfacecrawl). |
| `EmitterDamageClass` | property | At strike time | |

### Recipes

**A flask that shatters on impact**

```csharp
// in the flask projectile's OnKill / tile collide
layer.SpawnBurst(BurstProfile.FlaskShatter with { DamageShare = 1f },
    Projectile.Center, hitNormal, grounded: hitSomething,
    owner: Projectile.owner, damage: Projectile.damage, knockback: Projectile.knockBack,
    payload: payload);
```

**A vent that bleeds gas for a while.** Spawn a single long, slow emitter:

```csharp
layer.SpawnEmitter(
    EmitterProfile.Default with { Lifetime = 240, Interval = 6, NodeRadius = 14f, NodeLife = 120f },
    ventPosition, velocity: new Vector2(0f, -0.6f));
```

**A liquid that runs along the ground.** Give the arm a crawl start and a volume:

```csharp
layer.SpawnEmitter(
    EmitterProfile.Default with
    {
        Lifetime = 200, Interval = 2, NodeRadius = 10f, NodeLife = 90f,
        Crawl = CrawlMode.Floor, Volume = 300f,
    },
    SurfaceCrawl.FloorStart(landing, tileY),               // start ON the surface
    velocity: new Vector2(facing, 0f));                    // sign of X = direction
```

(Override `CrawlRules => CrawlRules.Climbing` on the layer if it should climb walls.)

**React to a flask's landing.** Give the profile a bounce, then act in the hook:

```csharp
protected override bool OnEmitterBounce(ref GasEmitter emitter, Vector2 normal, int tileX, int tileY)
{
    // splash, scorch, start a crawl ...
    return true;   // let the deflection run; false ends the arm here
}
```

**Harmless visual puffs** use `damage: 0`: the arm never sweeps and costs almost nothing beyond its nodes.

---

**Back:** [Gas-Overview](Gas-Overview) · **Next:** [Gas-Reference](Gas-Reference) · Visual foundations: [Fields-Overview](Fields-Overview)
