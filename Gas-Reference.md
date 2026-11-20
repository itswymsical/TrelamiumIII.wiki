Lookup tables for the Gas system: the API cheat sheet, **`ChemicalGasField`** and **`SplashCling`** in full, every constant, a symptom-to-fix troubleshooting table, the known quirks of the current source, design decisions, external dependencies and a glossary.

Explanations: [Gas-Overview](Gas-Overview) and [Gas-Emitters-and-Bursts](Gas-Emitters-and-Bursts). The visual machinery underneath is documented in [Fields-Overview](Fields-Overview).

## Contents

1. [API cheat sheet](#api-cheat-sheet)
2. [ChemicalGasField](#chemicalgasfield)
3. [SplashCling](#splashcling)
4. [Constants and defaults](#constants-and-defaults)
5. [Type index](#type-index)
6. [Troubleshooting](#troubleshooting)
7. [Known quirks](#known-quirks)
8. [Design decisions](#design-decisions)
9. [Out-of-scope dependencies](#out-of-scope-dependencies)
10. [Glossary](#glossary)

---

## API cheat sheet

### `GasField : FieldLayer` (namespace `TrelamiumIII.Core.Gas`)

```csharp
// required
protected abstract int GasType { get; }                       // GasTypeID.Liquid / Gas / Plasma
// (plus FieldLayer's: Shader, TexturePath)

// overridden FieldLayer defaults
protected override bool SimulatesHeadless => true;
protected override bool PoolsOnFloor => GasType == GasTypeID.Liquid;
protected internal override SamplerState StampSampler => SamplerState.LinearClamp;
protected override int BaseMaxNodes => 900;
protected override float NodeVariant(in FieldNode node) => node.TypeId / 2f;

// emitters
protected List<GasEmitter> emitters;
public int EmitterCount { get; }
public void SpawnBurst(in BurstProfile profile, Vector2 origin, Vector2 direction, bool grounded,
                       int owner = FieldNode.NoOwner, int damage = 0, float knockback = 0f,
                       ChemicalPayload? payload = null);
public void SpawnEmitter(in EmitterProfile profile, Vector2 position, Vector2 velocity,
                         int owner = FieldNode.NoOwner, int damage = 0, float knockback = 0f,
                         byte variant = 0, ChemicalPayload? payload = null);

// emitter hooks
protected virtual void OnEmitterSpawn(ref GasEmitter emitter);
protected virtual void UpdateEmitter(ref GasEmitter emitter, int index);
protected virtual void MoveEmitter(ref GasEmitter emitter);
protected virtual void Emit(ref GasEmitter emitter);
protected virtual bool OnEmitterBounce(ref GasEmitter emitter, Vector2 normal, int tileX, int tileY);
protected virtual void OnEmitterHitNPC(ref GasEmitter emitter, NPC npc);
protected virtual void OnEmitterExpire(in GasEmitter emitter);
protected virtual DamageClass EmitterDamageClass => DamageClass.Generic;

// crawling
protected virtual CrawlRules CrawlRules => CrawlRules.Liquid;
protected virtual float CrawlSpeed(in GasEmitter emitter) => 3f;

// strikes
protected bool Strike(in GasEmitter emitter, NPC npc);
protected bool Strike(NPC npc, int damage, float knockback, int direction, int owner);
protected bool Strike(in GasEmitter emitter, Player player);                 // dormant, see quirks
protected bool Strike(Player player, int damage, float knockback, int direction, int owner);

// tile field
protected virtual bool UsesTileField => false;
protected virtual float TileFieldThreshold => 0.9f;
protected virtual int TileFieldInterval => 5;
protected virtual void OnTileField(int tileX, int tileY, Tile tile, float density, int owner, ChemicalPayload? payload);
protected virtual void OnLiquidField(int tileX, int tileY, Tile tile, float density, int owner, ChemicalPayload? payload);

// entity contact
protected virtual bool CanAffect(NPC npc);          // !friendly && !dontTakeDamage
protected virtual bool CanAffect(Player player);    // true
protected virtual void OnNPCContact(ref FieldNode node, NPC npc);
protected virtual void OnPlayerContact(ref FieldNode node, Player player);

// inherited and overridden
protected override void OnNodeSpawn(ref FieldNode node);   // TypeId, stagger, payload multipliers
protected override void UpdateNode(ref FieldNode node, int index);   // + contact sweep every 16 ticks
public override void Update();                             // emitters, nodes, tile field
public override void Unload();                             // also clears emitters
```

### `GasEmitter` / profiles / crawl

```csharp
public struct GasEmitter { Position, Velocity, Life, MaxLife, Gravity, Drag, NodeRadius, NodeLife,
    NodeScatter, Inheritance, Growth, Interval, Timer, BouncesLeft, Restitution, TileCollide, Owner,
    Payload, Damage, Knockback, HitCooldown, Variant, Volume, Crawl;
    float Progress; bool Active; bool IsLocallyOwned; }

public readonly record struct FloatRange(float Min, float Max)
{ float Roll(); int RollCount() /* max exclusive */; float At(float t); }

public enum BurstShape : byte { Scatter, Fan }

public readonly record struct EmitterProfile
{ int Lifetime; float NodeRadius, NodeLife; Vector2 NodeScatter; float Inheritance, Growth;
  byte Interval; float Gravity, Drag; byte Bounces; float Restitution; bool TileCollide;
  float Volume; CrawlMode Crawl;
  static EmitterProfile Default, Ballistic; }

public readonly record struct BurstProfile
{ BurstShape Shape; FloatRange AirCount, GroundCount, AirSpeed, GroundSpeed;
  float Arc, UpwardBias, CoreCut, BodyCut; EmitterProfile Core, Body, Droplet;
  float OriginOffset, DamageShare; EmitterProfile Select(float edge);
  static BurstProfile FlaskShatter, Vent; }

public enum CrawlMode : byte { None, Floor, Wall }
public readonly record struct CrawlRules(int StepUp, int StepDown, bool Climbs)
{ static CrawlRules Liquid, Climbing; }

public static class SurfaceCrawl
{ const float Gap = 1f, MaxStep = 8f;
  static void Step(ref GasEmitter e, float speed, in CrawlRules rules);
  static Vector2 Outward(in GasEmitter e);  static Point SurfaceTile(in GasEmitter e);
  static Vector2 FloorStart(Vector2 landing, int tileY);
  static Vector2 WallStart(Vector2 landing, Vector2 normal, int tileX);
  static bool CanStart(Vector2 start, int direction, in CrawlRules rules);
  static bool IsSupported(Vector2 position); }
```

## ChemicalGasField

`public abstract class ChemicalGasField : GasField, IChemicalSource`. The layer base for gases that do chemistry.

### Properties

| Member | Default | Meaning |
|---|---|---|
| `CosmeticOwnerID` (`const int`) | `-999` | `Owner` value that marks a **cosmetic** node: draws, never acts. |
| `ChemicalType` (abstract) | | The chemical's `ChemicalDamageType`. |
| `ChemicalDamage` | `1` | Ambient-gas damage. |
| `AfflictionDuration` | `60` | Ambient affliction duration (ticks). |
| `AfflictionRate` | `30f` | Ambient affliction rate. |
| `ReactionChance` | `3` | Ambient reaction roll. |
| `ReactionDamage` | `0` | Ambient reaction damage. |
| `Concentration` | `6` | Ambient concentration. |
| `Catalysis` | `0f` | Ambient catalysis. |
| `ClingBehaviour` | `null` | What this gas does when it clings, for sources that name none. `null` is the default cling. |
| `Residue` (`protected`) | `null` | A `ChemicalResidue?` left on tiles under pooled gas. Non-null switches the tile field on. |
| `UsesTileField` | `Residue is not null` | |
| `EmitterDamageClass` | `ChemicalDamageClass` | So burst arms share the flask's stats, accessories and tooltips. |
| `ContactBuff` (`protected`) | `-1` | Vanilla buff ID applied on a successful contact; `-1` = none. |
| `ContactBuffTicks` (`protected`) | `60` | Buff duration. |

> [!NOTE]
> The first group (`ChemicalDamage` … `Catalysis`, `ClingBehaviour`, `OnChemicalReaction`) is presumably the `IChemicalSource` contract, which isn't part of this archive. The layer's own numbers describe **ambient** gas that nobody released. A node that carries a **payload** exposes targets to *that payload's* chemistry instead.

### Behaviours

| Hook / method | Behaviour |
|---|---|
| `OnNPCContact(ref node, npc)` | `if (ChemicalPayload.Contact(npc, this, node.Payload, node.Owner, this) && ContactBuff >= 0) npc.AddBuff(ContactBuff, ContactBuffTicks)`. The buff is only applied when the chemical contact reports success. |
| `OnTileContact(...)` | Thickens and slows against surfaces by type (table below), then calls `base`. |
| `OnLiquidContact(...)` | `Liquid` gas only: water or lava slow and thicken it (table below), then `base`. |
| `OnTileField(x, y, tile, density, owner, payload)` | Returns if `owner == CosmeticOwnerID` or the payload is present and `IsActive == false`. Otherwise `Residue?.Linger(x, y, density / max(TileFieldThreshold, 0.01), owner, payload)`: **intensity is the coverage in units of the threshold** (1.0 at exactly the threshold). |
| `OnLiquidField(...)` | Cosmetic owner returns; otherwise `base` (a no-op). Liquid conversion is left to subclasses. |
| `UpdateNode(ref node, index)` | Cosmetic nodes: simple drift (below). Everything else: `base.UpdateNode`. |
| `OnChemicalReaction(in ChemicalReactionEvent e)` | Empty virtual. Where a layer answers an alchemy reaction. |

**Surface behaviour (multipliers, applied per contact)**

| | Viscosity | Velocity |
|---|---|---|
| `OnTileContact`, **Liquid** | `× 1.03` (max 1) | `× 0.92` |
| `OnTileContact`, **Gas** | `× 1.01` (max 1) | `× 0.95` |
| `OnTileContact`, **Plasma** | unchanged | unchanged |
| `OnLiquidContact`, **Liquid** in **water** | `× 1.05` (max 1) | `× 0.9` |
| `OnLiquidContact`, **Liquid** in **lava** | `× 1.1` (max 1) | `× 0.8` |
| `OnLiquidContact`, Gas / Plasma | unchanged | unchanged |

(For comparison, the visual-only `SporeField` uses `× 1.02` / `× 0.95` on tile contact.)

### Cosmetic nodes

A node whose `Owner == CosmeticOwnerID` exists only to be drawn. `UpdateNode` gives it:

```
Velocity.Y += Lerp(-BuoyancyForce, GravityScale, Density)
Velocity   *= Lerp(Drag, Drag × 0.96, Viscosity)
Position   += Velocity          // no tile collision, no speed clamp, no anchoring
Life       -= LifeDecay
```

It **skips** `base.UpdateNode`, so there's no collision, no entity contact sweep and no residue. `OnTileField` and `OnLiquidField` ignore cosmetic owners.

### Public methods

| Method | Behaviour |
|---|---|
| `SpawnClingNode(position, velocity, radius, life)` | `SpawnNode(..., owner: CosmeticOwnerID)`: a cosmetic node. |
| `ShedOnto(NPC host, float intensity)` | Skipped on a dedicated server. Spawns **one cosmetic node** around the host: position within an ellipse of `host.width/height × Lerp(0.25, 0.55, intensity)`, velocity `host.velocity × 0.85 + (0, −0.2) + jitter 0.4`, radius `Lerp(2, 4, intensity) × rand(0.75, 1.25)`, life `Lerp(10, 20, intensity)`. Small, short-lived, not anchored. Call each tick or two while a host is affected. (Contrast `SporeField.Cling`: anchored nodes, radius 7 to 18.) |
| `Consume(Vector2 center, float radius, int owner, List<Vector2> positions)` | Ends every live node of `owner` within `radius` of `center` (inclusive): adds its position to `positions`, sets `Life = 0`. The nodes are removed on the next update. For reactions that "use up" gas (an ignition, an absorb). |

## SplashCling

`public sealed class SplashCling : ClingBehaviour`. A cling that **throws a splash of its own gas** when it attaches to a host: an alternative to the default cling, set through `ChemicalGasField.ClingBehaviour`.

### Constructor

```csharp
new SplashCling(int minCount, int maxCount, float radius, float life, SoundStyle sound, int shake = 0)
```

| Parameter | Meaning |
|---|---|
| `minCount`, `maxCount` | Nodes thrown: `rand.Next(minCount, maxCount)`, so **`maxCount` is exclusive**. |
| `radius`, `life` | Radius and life of each thrown node. |
| `sound` | Played at the host's centre on attach. |
| `shake` | If `> 0`, sets `CameraSystem.shake` to this value (an assignment, not an addition). |

### Behaviour (`OnAttach(NPC host, ref ClingState cling)`)

1. Return if `cling.Medium` is null (no gas layer to spawn into).
2. `impact = host.oldVelocity` normalised (fallback: straight up).
3. `splash = Lerp(impact, straight up, 0.5)` normalised (fallback: straight up).
4. Optionally shake the camera; play the sound.
5. `thrown = cling.Payload?.Derive(null, host.whoAmI)`: a one-off throw that outlives the cling's scope but **never lands back on the host**.
6. For each of `count` nodes: velocity `splash` rotated randomly within ±π/4, speed `rand(4, 7)`, spawned at `host.Center` into `cling.Medium` with `owner: cling.Owner` and the derived payload.

**Direction note:** the splash heads in the host's previous direction of travel, tilted halfway toward up. A host moving straight down yields a zero vector and falls back to **straight up**; a host moving horizontally throws forward at 45° up.

```csharp
private static readonly SplashCling Splash = new(4, 8, radius: 12f, life: 60f, SoundID.Splash, shake: 4);

public override ClingBehaviour? ClingBehaviour => Splash;     // 4 to 7 nodes
```

## Constants and defaults

### Emitters and damage (`GasField`)

| Constant | Value | Meaning |
|---|---|---|
| `EMITTER_HIT_COOLDOWN` | `10` ticks | Per-arm wait between hits. |
| `EMITTER_IMMUNITY` | `10` ticks | Vanilla `npc.immune[owner]` window a landed hit sets. |
| `EMITTER_HIT_RADIUS` | `11` px | Half-width of the 22 × 22 hit box. |
| `MAX_COLLIDING_SPEED` | `15` px/tick | Speed clamp for tile-colliding emitters. |
| Node contact cooldown | `15` (sweep every 16 ticks) | Reset after each sweep. |
| Initial contact stagger | `rand(0..19)` | Set at node spawn. |
| `BaseMaxNodes` | `900` | Before the config multiplier. |
| Default `CrawlSpeed` | `3` px/tick | |
| Default `GasType` effects | see [Gas-Overview §4](Gas-Overview#4-gas-types) | |

### Tile field

| Constant | Value |
|---|---|
| `TileFieldThreshold` | `0.9` |
| `TileFieldInterval` | `5` ticks |
| Falloff | `contribution = clamp(Alpha) × (1 − d/r)²` |
| Hit-test margin | tile box padded by 1 (`InWorld(x, y, 1)`) |
| Tile centre | `(x × 16 + 8, y × 16 + 8)` |

### Crawling (`SurfaceCrawl`)

| Constant | Value |
|---|---|
| `Gap` | `1` px |
| `MaxStep` | `8` px |
| `CrawlRules.Liquid` / `Climbing` | `(StepUp 1, StepDown 2, Climbs false / true)` |
| `SurfaceTile` inset | `8` px along the inward direction |

### Burst presets (see [Gas-Emitters-and-Bursts §5](Gas-Emitters-and-Bursts#5-bursts-burstprofile))

| | `FlaskShatter` | `Vent` |
|---|---|---|
| Shape | Fan | Scatter |
| Air / ground count | 16–24 / 11–19 (max exclusive) | 16–22 / 16–22 |
| Air / ground speed | 3.5–5.5 / 7.5→6 | 2–9 / 2–9 |
| Arc | 0.9π | π/2 |
| UpwardBias | 0.35 | 0.5 |
| Cut core / body | 0.3 / 0.7 | 1 / 1 |
| OriginOffset, DamageShare | 2, 0 | 0, 0 |

### Emitter presets

| | `Default` | `Ballistic` |
|---|---|---|
| Lifetime / NodeRadius / NodeLife | 15 / 9 / 80 | 100 / 9 / 30 |
| NodeScatter / Inheritance / Growth | (1.5, 1.5) / 0.5 / 0 | (7.5, 7.5) / 0.2 / 0 |
| Interval / Gravity / Drag | 1 / 0 / 1 | 1 / 0.32 / 0.992 |
| Bounces / Restitution / TileCollide | 0 / 0 / false | 2 / 0.42 / true |

### Chemical layer (`ChemicalGasField`)

`CosmeticOwnerID −999`; `ChemicalDamage 1`; `AfflictionDuration 60`; `AfflictionRate 30`; `ReactionChance 3`; `ReactionDamage 0`; `Concentration 6`; `Catalysis 0`; `ContactBuff −1`; `ContactBuffTicks 60`.

## Type index

| Type | Visibility | Kind | File |
|---|---|---|---|
| `GasField` | public | `abstract class : FieldLayer` | `GasField.cs` |
| `GasField.GasTypeID` | `internal` | nested `class` of mutable `static int` fields | `GasField.cs` |
| `ChemicalGasField` | public | `abstract class : GasField, IChemicalSource` | `ChemicalGasField.cs` |
| `GasEmitter` | public | `struct` | `GasEmitter.cs` |
| `FloatRange` | public | `readonly record struct` | `BurstProfile.cs` |
| `BurstShape` | public | `enum : byte` | `BurstProfile.cs` |
| `EmitterProfile` | public | `readonly record struct` | `BurstProfile.cs` |
| `BurstProfile` | public | `readonly record struct` | `BurstProfile.cs` |
| `CrawlMode` | public | `enum : byte` | `SurfaceCrawl.cs` |
| `CrawlRules` | public | `readonly record struct` | `SurfaceCrawl.cs` |
| `SurfaceCrawl` | public | `static class` | `SurfaceCrawl.cs` |
| `SplashCling` | public | `sealed class : ClingBehaviour` | `SplashCling.cs` |

All in `TrelamiumIII.Core.Gas`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **`SpawnBurst` does nothing** | `FieldSystem.GetLayer<T>()` returned `null`; the rolled arm count was ≤ 0; or the profile is a zeroed `default` | Null-check the layer; use a real preset with `with`. |
| **Burst is visible but harmless** | Presets have `DamageShare = 0`; or `damage` argument is 0; or this isn't the owning client | Set `DamageShare`, pass `damage`, and remember only the owner's client strikes. |
| **A burst only hurts once** | By design: one hit per `immune[owner]` window (10 ticks) across all arms | Expected. Per-arm `HitCooldown` is 10 ticks too. |
| **Ownerless gas deals no damage in multiplayer** | `Strike` needs single player or `owner == Main.myPlayer`; `NoOwner` is `-1` | See [quirk 1](#known-quirks). Give hazards an owner, or relax the gate. |
| **Gas hurts the player who threw it** | `CanAffect(Player)` defaults to `true` | Override `CanAffect(Player)` or check `node.IsOwnedBy(player)` in `OnPlayerContact`. |
| **Contact effects feel coarse or late** | The sweep is one per node per 16 ticks | Make effects time-based (buff durations), not per-call. |
| **A thin or small entity isn't affected** | Contact is *centre-in-circle*, not hitbox overlap | Use a larger node radius, or sweep in your own hook. |
| **Arm dies on landing and nothing happens** | `Bounces = 0`: `OnEmitterBounce` is never called | Give the profile at least one bounce; handle it in the hook. |
| **An arm lays no nodes** | `NodeLife <= 0`; radius 0 (`Growth = 1` skips the first node); `Life` set to 0 in `OnEmitterSpawn` | Check the profile numbers. |
| **Zeroed profile arm stops after one tick** | `Drag = 0` | Start from `EmitterProfile.Default`. |
| **Cloud stops growing and old nodes vanish** | 900-node ceiling (× multiplier); oldest nodes drop | Lower arm counts or lengths; raise `Interval`. |
| **Liquid doesn't pool** | `GasType` isn't `Liquid` | `PoolsOnFloor` is derived from `GasType`. |
| **No residue ever appears** | `Residue` is null (`UsesTileField` off); threshold too high; no line of sight; nodes enclosed; cosmetic owner; payload inactive | Set `Residue`; lower `TileFieldThreshold`; check the node is outside geometry. |
| **Residue "stacks up" very fast** | `OnTileField` fires every `TileFieldInterval` ticks while over threshold | Make the residue accumulate or be idempotent; raise `TileFieldInterval`. |
| **Residue appears behind a wall** | It shouldn't: line of sight from the pool's dominant node is required | Check the source node isn't inside/adjacent to the gap. |
| **Crawler dies after one step** | `Volume` is 0 (it's spent per step and 0 ends the arm) | Give the profile a `Volume` (about `speed × ticks`). |
| **Crawler won't climb** | Rules are `Liquid`; tall walls end it | Override `CrawlRules => CrawlRules.Climbing`. |
| **Crawler ends at a ledge or shaft** | Drop deeper than `StepDown` turns it down the face; enclosed shafts end it | Expected; tune `StepUp`/`StepDown` via your own `CrawlRules`. |
| **Splash goes the wrong way** | `SplashCling` uses the host's `oldVelocity`, blended halfway toward up | See [SplashCling](#splashcling). |
| **Gas looks softer than a `SporeField`** | `StampSampler` is `LinearClamp` in `GasField` | By design. Override `StampSampler` for a chunkier look. |
| **Server gets heavy** | Headless gas still simulates nodes, emitters, sweeps and the tile field | Reduce node counts; leave `UsesTileField` off unless needed. |

For visual problems (rendering, grid, shader, noise), see [Fields-Reference](Fields-Reference#troubleshooting).

## Known quirks

Observations about the code **as it stands in this archive**: not necessarily bugs, but worth knowing.

1. **Ownerless damaging emitters can't hurt anything in multiplayer.** The `Strike` comment says ownerless gas "strikes with no player interaction", but the gate `Main.netMode == SinglePlayer || owner == Main.myPlayer` is false for `NoOwner` (−1) in multiplayer. Single player works.
2. **`Strike(Player, ...)` is dormant and ungated.** Its only caller (`OnEmitterHitPlayer`) is commented out. As written it has no netmode/ownership gate, no immunity, always returns `true`, and builds the death reason from an empty localisation key.
3. **`OnEmitterBounce` is not called when `BouncesLeft == 0`.** The arm just dies. A layer that wants a reaction on the final landing must give the profile at least one bounce.
4. **`EmitterProfile.Interval`'s doc says 0 emits nothing**, but `SpawnEmitter` clamps it to ≥ 1, so a 0 lays a node every tick.
5. **`GasTypeID` is an `internal` class of mutable `static int` fields**, not constants, and not a static class: it can't be used in `switch` labels and anything in the assembly can reassign it.
6. **`FieldNode.Variant` and `GasEmitter.Variant` are decorative here.** `SpawnBurst` stores the arm index in the emitter's `Variant`, but `Emit` doesn't forward it, and `GasField.NodeVariant` returns `TypeId / 2` regardless of `node.Variant`.
7. **Emitters are uncapped.** Node count is capped; emitter count is not.
8. **Both burst presets have `DamageShare = 0`.** They were written as shape templates; set a share to make them hurt.
9. **`FloatRange.RollCount` excludes `Max`.** `(16, 24)` rolls 16 to 23, which doesn't match "up to 24" readings.
10. **`Arc` means different things by shape.** Full width for a ground `Fan`; half-angle (±) for `Scatter`; unused for an air `Fan`.
11. **`OriginOffset` follows the *biased* direction.** When `UpwardBias` tilts the burst, the start point is pushed along the tilted vector, not the true surface normal.
12. **Emitter hits take the first NPC in slot order**, not the nearest, and `HitCooldown` is set even if `Strike` refused the hit.
13. **Cosmetic nodes still count** toward the node budget and toward tile-field coverage, and can be a cell's dominant contributor, in which case `OnTileField` returns early and ignores that cell.
14. **`Consume` leaves nodes in the list for one more update.** A consumed non-cosmetic node still runs `UpdateNode` once (including physics and possibly a contact sweep) before being removed.
15. **Crawl volume isn't spent on the tick a crawl ends** (e.g. the wall runs out); the arm then flies ballistically with its profile's gravity and drag.
16. **Tile-field hooks repeat.** They fire on every rebuild (every `TileFieldInterval` ticks) while the cell stays over threshold.
17. **`SplashCling`'s `shake` assigns rather than adds** (`CameraSystem.shake = shake`), so a smaller shake can overwrite a larger one in progress.
18. **The mirrored wall-contact tile coordinates quirk in `FieldLayer`** (see [Fields-Reference](Fields-Reference#known-quirks)) does **not** affect these layers: `GasField` and `ChemicalGasField` ignore the coordinates passed to `OnTileContact`.
19. **`OnEmitterHitNPC` passes `this as ChemicalGasField`** to `Payload.Hit`, so a payload hit from a plain (non-chemical) `GasField` receives `null` for the field.

## Design decisions

| Decision | Reason |
|---|---|
| **Emitters, not projectiles** | Each burst carrier occupied a slot in the 1,000-entry projectile array purely to fly for 15 ticks. A struct in a list costs a fraction. |
| **Burst parameters as data (`BurstProfile`)** | Six flasks had six copies of the same forty lines; the differences were constants. |
| **Emitters tick before nodes** | An arm that emits this tick should have its node simulated this tick, or every trail renders a frame behind its head. |
| **Nodes and emitters as two lists** | Terrain and entity costs land on the few emitters, not on each of 900 blobs. |
| **Emitters use a 22 × 22 hit box** | The old projectiles were 22 × 22 and arms were tuned to that reach. |
| **First NPC only for emitters; all entities for nodes** | A node is a volume everything inside is in; an emitter is a thrown object. |
| **Shared `npc.immune[owner]` window** | Without it, 20 arms are 20 hits, because `SimpleStrikeNPC` doesn't read or write immunity. |
| **Two cooldowns (immunity + per-arm)** | One stops the burst landing at once; the other stops a single arm re-hitting a large target. |
| **Damage gated in `Strike`, not in the sweep** | So `OnEmitterHitNPC` still runs on every client for dust and sound; only damage is single-sourced. |
| **Tile field instead of per-node contact for terrain** | A node clipping a corner at the tail of its life shouldn't char a block; accumulated, visible gas should. |
| **Tile-field falloff squared** | Approximates the shader, which squares the summed coverage (`(coverage × FieldGain)²`). |
| **Owner = largest single contributor** | A tile is either safe for a player or not; ownership can't be blended. |
| **Line-of-sight test in the tile field** | Radial falloff ignores walls; gas must be able to reach the tile it changes. |
| **Skip enclosed nodes in the tile field** | A node inside geometry is invisible and on its way out. |
| **Contact stagger and 16-tick sweeps** | Spreads cost across ticks; sweeping every node every tick against every NPC and player would dominate. |
| **`SimulatesHeadless = true`** | World-state changes (residue, tiles) can't depend on whether a client is drawing. |
| **`BaseMaxNodes = 900`** | Gas used to be unbounded, so one stuck emitter could grow a list forever and the graphics preset did nothing. A ceiling set above any burst. |
| **`LinearClamp` stamping** | Softens each blob before the threshold; what gas layers were tuned against. |
| **Cosmetic owner (`−999`) instead of a flag** | Reuses the existing owner channel; cosmetic nodes skip collision, sweeps and residue with one comparison. |
| **`ChemicalGasField` separate from `GasField`** | The base layer stays ignorant of chemistry; hooks (`EmitterDamageClass`, contact, reaction) are where the chemical layer plugs in. |
| **Crawl on a tile grid, not physics** | Deterministic movement along slopes, steps and corners without snagging or jitter. |

## Out-of-scope dependencies

Referenced by these files but defined elsewhere. What's recorded here is only what the source reveals.

| Dependency | Referenced by | What the source tells us |
|---|---|---|
| `FieldLayer`, `FieldNode`, `FieldSystem` | everything | The visual base. See [Fields-Overview](Fields-Overview). |
| `GasFbm.fx`, `FieldStamp.fx` | via `FieldLayer` | The composite and accumulate shaders. See [Fields-Rendering-Pipeline §9](Fields-Rendering-Pipeline#9-shader-contracts). |
| `ChemicalPayload` | `GasField`, `GasEmitter`, `SplashCling`, `ChemicalGasField` | `Stats.GasLifeMultiplier`, `Stats.GasSpreadMultiplier`; `Hit(NPC, ChemicalGasField?)`; `Contact(npc, source, payload, owner, field)` (static, returns whether it applied); `Derive(null, hostWhoAmI)`; `IsActive`. |
| `ChemicalResidue` | `ChemicalGasField.Residue` | Has `Linger(x, y, intensity, owner, payload)`. |
| `IChemicalSource` | `ChemicalGasField` | The chemical-source contract (damage, affliction, reaction numbers, cling behaviour, reaction event). |
| `ChemicalDamageType`, `ChemicalDamageClass`, `ChemicalReactionEvent` | `ChemicalGasField` | Chemical type enum, the damage class burst hits are credited to, the reaction event passed to `OnChemicalReaction`. |
| `ClingBehaviour`, `ClingState` | `SplashCling`, `ChemicalGasField` | Cling base class; state with `Medium` (a gas layer with `SpawnNode`), `Payload`, `Owner`. |
| `DamageMeterSystem`, `DamageMeterSource` | `GasField.Strike` | `Credit(owner, npc, dealt, DamageMeterSource.Hit)`. |
| `CameraSystem.shake` | `SplashCling` | Static camera-shake value. |
| `VFXConfig` | `FieldLayer.MaxNodes` | Node budget multiplier. |
| tModLoader / Terraria / FNA | everywhere | `DamageClass`, `NPC.SimpleStrikeNPC`, `npc.immune[]`, `Player.Hurt`, `SoundEngine`, `Main.rand`, `Utils.RotatedByRandom`, etc. |

## Glossary

| Term | Meaning |
|---|---|
| **Gas layer** | A `GasField` subclass: a `FieldLayer` that acts on the world. |
| **Gas type** | `Liquid`, `Gas` or `Plasma`: pooling and surface behaviour, and a tag for alchemy reactions. |
| **Emitter** | An invisible ballistic source that lays nodes behind it; one "arm" of a burst. |
| **Arm** | One emitter spawned by a burst. |
| **Burst** | A set of arms thrown from a point, described by a `BurstProfile`. |
| **Core / Body / Droplet** | The three arm classes of a burst, selected by an arm's `edge` value. |
| **Edge** | 0..1 value deciding an arm's class: angular distance from the fan axis (ground fan) or random. |
| **Fan / Scatter** | The two burst shapes: ordered arc vs random cone. |
| **Grounded** | A burst that hit a surface (ground parameters, upward bias, origin offset) vs one in the open. |
| **Sweep** | A node's periodic entity-contact scan (every 16 ticks), or an emitter's per-tick hit test. |
| **Strike** | Landing an emitter's damage on an NPC, gated to the owning client. |
| **Immunity window** | The ten ticks of `npc.immune[owner]` a landed hit sets. |
| **Payload** | The `ChemicalPayload` a node or arm carries: the chemistry of that release. |
| **Ambient gas** | Nodes with no payload; they use the layer's own chemical numbers. |
| **Owner** | `whoAmI` of the thrower, `NoOwner` (−1), or `CosmeticOwnerID` (−999). |
| **Cosmetic node** | A visual-only node: no collision, sweeps or residue. |
| **Tile field** | Node coverage accumulated onto tiles every few ticks; where gas changes the world. |
| **Residue** | What a chemical layer leaves on a tile (`ChemicalResidue.Linger`). |
| **Crawler** | An emitter in `CrawlMode.Floor` or `Wall`, following terrain on the tile grid. |
| **Volume** | A crawler's surface budget, in pixels of travel. |

---

**Back:** [Gas-Overview](Gas-Overview) · [Gas-Emitters-and-Bursts](Gas-Emitters-and-Bursts) · Visual foundations: [Fields-Overview](Fields-Overview)
