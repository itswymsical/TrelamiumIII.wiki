The **Gas system** is the half of Fields that *acts on the world*. A gas cloud is still a [Fields](Fields-Overview) layer (soft, merging, drifting blobs), but its nodes also **sweep entities, carry ownership and payloads, are fed by ballistic emitters, and accumulate into a tile field that leaves residues behind.** Flasks, vents, sprays, clouds that burn and poison: all of it is built here.

This page is the core guide. The other Gas pages go deeper:

| Page | Read it when you want to… |
|---|---|
| **Gas-Overview** (this page) | understand the whole system, write a gas layer, spawn a burst |
| [Gas-Emitters-and-Bursts](Gas-Emitters-and-Bursts) | design bursts and arms, use profiles, crawlers, damage and immunity |
| [Gas-Reference](Gas-Reference) | look up members and constants, `ChemicalGasField`, `SplashCling`; troubleshoot; read the known quirks |

> [!NOTE]
> Namespace: `TrelamiumIII.Core.Gas`. The visual machinery (nodes, physics, stamping, shaders) is **not** repeated here. It lives in `FieldLayer` and is documented in [Fields-Overview](Fields-Overview), [Fields-Layer-Authoring](Fields-Layer-Authoring) and [Fields-Rendering-Pipeline](Fields-Rendering-Pipeline).

---

## Contents

1. [What the gas system is](#1-what-the-gas-system-is)
2. [The pieces](#2-the-pieces)
3. [What GasField adds to a FieldLayer](#3-what-gasfield-adds-to-a-fieldlayer)
4. [Gas types](#4-gas-types)
5. [The tick](#5-the-tick)
6. [Acting nodes: payloads and contact sweeps](#6-acting-nodes-payloads-and-contact-sweeps)
7. [Emitters and bursts](#7-emitters-and-bursts)
8. [The tile field](#8-the-tile-field)
9. [ChemicalGasField](#9-chemicalgasfield)
10. [Damage, ownership and multiplayer](#10-damage-ownership-and-multiplayer)
11. [Quick start](#11-quick-start)
12. [Performance cheat sheet](#12-performance-cheat-sheet)

---

## 1. What the gas system is

```mermaid
classDiagram
    class FieldLayer {
        nodes, physics, stamping, composite
        visual only
    }
    class SporeField {
        visual only example
    }
    class GasField {
        emitters
        entity contact sweeps
        tile field
        ownership and payloads
    }
    class ChemicalGasField {
        chemistry on contact
        residue
        cosmetic nodes
    }
    FieldLayer <|-- SporeField
    FieldLayer <|-- GasField
    GasField <|-- ChemicalGasField
```

| Layer family | Draws | Acts on entities | Acts on terrain | Simulates on a server |
|---|---|---|---|---|
| `FieldLayer` (e.g. `SporeField`) | yes | no | no | no |
| `GasField` | yes | yes (hooks) | yes (tile field hooks) | **yes** |
| `ChemicalGasField` | yes | applies chemistry and buffs | leaves residues | yes |

`GasField` is **deliberately ignorant of the chemical system**. It exposes hooks for alchemy reactions; `ChemicalGasField` is the subclass that knows chemistry exists and answers them.

The gas system also consolidates two earlier patterns:

- **Burst projectiles.** Every flask used to shatter into 18 to 28 invisible `ModProjectile`s whose only job was to fly for fifteen ticks laying one node per tick. Each occupied a slot in the game's shared 1,000-projectile array. They are now **emitters**: a struct in a list.
- **Duplicated shatter code.** Six flasks shared six copies of the same forty lines. The constants are now data: a `BurstProfile`.

## 2. The pieces

| Type | File | Kind | Role |
|---|---|---|---|
| `GasField` | `GasField.cs` | `abstract class : FieldLayer` | The acting layer: emitters, contact sweeps, tile field, ownership, strike logic. |
| `ChemicalGasField` | `ChemicalGasField.cs` | `abstract class : GasField, IChemicalSource` | Chemistry on contact, buffs, residue, cosmetic nodes, `Consume`, `ShedOnto`. |
| `GasEmitter` | `GasEmitter.cs` | `struct` | A moving, invisible source that lays nodes behind it. |
| `EmitterProfile` | `BurstProfile.cs` | `readonly record struct` | One arm as numbers: how it flies and what it lays. |
| `BurstProfile` | `BurstProfile.cs` | `readonly record struct` | A whole burst as numbers: shape, counts, speeds, arc, which `EmitterProfile` per arm. |
| `FloatRange` | `BurstProfile.cs` | `readonly record struct` | Inclusive numeric range, rolled or interpolated at the point of use. |
| `BurstShape` | `BurstProfile.cs` | `enum : byte` | `Scatter` or `Fan`. |
| `CrawlMode`, `CrawlRules`, `SurfaceCrawl` | `SurfaceCrawl.cs` | enum, record struct, static class | Tile-grid movement for emitters that follow terrain. |
| `SplashCling` | `SplashCling.cs` | `sealed class : ClingBehaviour` | A cling that throws a splash when it attaches to a host. |

Referenced but outside the archive: `FieldLayer`/`FieldNode` ([Fields](Fields-Overview)), `ChemicalPayload`, `ChemicalResidue`, `IChemicalSource`, `ClingBehaviour`/`ClingState`, `DamageMeterSystem`. See [Gas-Reference](Gas-Reference#out-of-scope-dependencies).

## 3. What GasField adds to a FieldLayer

**Overridden defaults**

| Member | `FieldLayer` | `GasField` | Why |
|---|---|---|---|
| `SimulatesHeadless` | `false` | **`true`** | The tile field is world state, not decoration, so it must run with no screen. |
| `PoolsOnFloor` | `false` | `GasType == Liquid` | A liquid that reaches the ground has arrived; a gas spreads along it. |
| `StampSampler` | `PointClamp` | **`LinearClamp`** | Softens each blob before the threshold sees it; what these layers have always been tuned against. |
| `BaseMaxNodes` | `400` | **`900`** | A safety ceiling rather than a budget. Gas lists used to be unbounded, so a stuck emitter grew one forever and the graphics preset did nothing for gas. Set well above what any burst produces. (Still scaled by `VFXConfig.MetaballCountMultiplier`.) |
| `NodeVariant` | `0` | `TypeId / 2` | Puts gas family into the variant channel (liquid 0, gas 0.5, plasma 1). **Nothing in the shader reads it yet.** |
| `OnNodeSpawn` | no-op | sets `TypeId`, staggers contacts, applies payload multipliers | See [section 6](#6-acting-nodes-payloads-and-contact-sweeps). |
| `UpdateNode` | physics + decay | + entity contact sweep | See [section 6](#6-acting-nodes-payloads-and-contact-sweeps). |
| `Update` | nodes | emitters → nodes → tile field | See [section 5](#5-the-tick). |
| `Unload` | frees targets | also clears `emitters` | |

**New API**

- Abstract `GasType`; `GasTypeID` constants.
- `emitters` list, `EmitterCount`, `SpawnBurst`, `SpawnEmitter`, and the emitter hooks.
- Tile field: `UsesTileField`, `TileFieldThreshold`, `TileFieldInterval`, `OnTileField`, `OnLiquidField`.
- Contact: `CanAffect(NPC/Player)`, `OnNPCContact`, `OnPlayerContact`.
- Damage: `Strike(...)` overloads, `EmitterDamageClass`.
- Crawling: `CrawlRules`, `CrawlSpeed`.

## 4. Gas types

Every concrete layer declares what it is:

```csharp
protected abstract int GasType { get; }       // GasTypeID.Liquid, .Gas or .Plasma
```

| `GasTypeID` | Value | Meaning | Effects in this archive |
|---|---|---|---|
| `Liquid` | `0` | Pools on floors | `PoolsOnFloor = true`; `ChemicalGasField`: thickens fast on tiles (×1.03 viscosity, ×0.92 speed), reacts to water/lava |
| `Gas` | `1` | Spreads along surfaces | `PoolsOnFloor = false`; `ChemicalGasField`: thickens gently on tiles (×1.01, ×0.95) |
| `Plasma` | `2` | Used for alchemy reaction checks | No built-in contact behaviour in `ChemicalGasField` |

The type is written to each node as `TypeId` at spawn, and drives alchemy reaction checks (per the source comment). `GasTypeID` is an `internal` class of **mutable** `static int` fields, not constants, so it can't be used as `case` labels.

## 5. The tick

```mermaid
flowchart TD
    A["1. UpdateEmitters<br/>move, strike, emit, age; expire"] --> B["2. base.Update (FieldLayer)<br/>UpdateNodes then idle release"]
    B --> C["3. UpdateTileField<br/>only every TileFieldInterval ticks"]
```

**Emitters go first, and the order matters.** An emitter that emits this tick should have its node simulated this tick too. Otherwise every arm of a burst is drawn one frame behind where it actually is, which at burst speeds is several pixels of lag between a trail and its head. (Nodes an emitter lays down join the list immediately, since `UpdateNodes` has not begun, whereas nodes spawned *from inside* node hooks are queued until the pass ends. See [Fields-Overview §8](Fields-Overview#8-spawning-nodes).)

**Per node (step 2):** base physics and collision from `FieldLayer`, then the **entity sweep** (below).

**Tile field (step 3):** skipped entirely unless `UsesTileField` is true and there are nodes. See [section 8](#8-the-tile-field).

## 6. Acting nodes: payloads and contact sweeps

### At spawn (`OnNodeSpawn`)

Runs for both `SpawnNode` and `SpawnAnchoredNode`:

1. `node.TypeId = GasType`.
2. `node.ContactCooldown = rand(0..19)`: **staggers** the first contact sweeps so a burst's nodes don't all sweep on the same tick.
3. If the node has a `Payload`:
   - `Life *= payload.Stats.GasLifeMultiplier`, then `MaxLife = Life`,
   - `Radius *= payload.Stats.GasSpreadMultiplier`.

So a payload's stats scale every node it releases, whether it comes from an emitter or a direct spawn.

### Each tick (`UpdateNode`)

```
base.UpdateNode(ref node, index)        // physics, collision, anchors, life decay
if node.ContactCooldown <= 0:
    CheckEntityContacts(ref node)
    node.ContactCooldown = 15
else:
    node.ContactCooldown--
```

That is **one sweep every 16 ticks per node** (about 3.75 sweeps per second).

### The sweep (`CheckEntityContacts`)

For one node it loops all NPC slots and all player slots:

| Target | Passes if | Calls |
|---|---|---|
| NPC | `npc.active` **and** `CanAffect(npc)` **and** `DistanceSquared(node.Position, npc.Center) < Radius²` | `OnNPCContact(ref node, npc)` |
| Player | `player.active` **and** `!player.dead` **and** `CanAffect(player)` **and** the same distance test | `OnPlayerContact(ref node, player)` |

- The test is **centre-in-circle**: the node radius against the entity's *centre*, not a hitbox overlap.
- **Every** overlapped entity is affected (a node is a volume of gas that everything standing in it is standing in).
- Defaults: `CanAffect(NPC)` = `!friendly && !dontTakeDamage`; `CanAffect(Player)` = `true`. Override either to filter (for example to spare the owner).
- `OnNPCContact` and `OnPlayerContact` are empty in `GasField`; subclasses fill them in. `ChemicalGasField` implements the NPC one.
- Because the sweep only runs every 16 ticks, **keep any per-contact effect idempotent or time-gated** (buff durations, cooldowns).

## 7. Emitters and bursts

An **emitter** is a small invisible ballistic source that lays one node every `Interval` ticks behind it, then stops existing. A **burst** is a bundle of emitters thrown out of a point from a profile.

| | Nodes | Emitters |
|---|---|---|
| Count | many (up to 900) | few (tens) |
| Drawn | yes | no |
| Collide / sweep | terrain only, cheaply; entity sweep every 16 ticks | point terrain test; hit box; damage |
| Cost per unit | small | larger |

Keeping them as two lists puts each cost where it belongs: collapsing them would mean paying collision and contact sweeps on every one of 900 blobs, or giving up the trail so each arm is a single moving dot.

```csharp
layer.SpawnBurst(
    in profile,                // BurstProfile: shape, counts, speeds, per-arm EmitterProfiles
    origin,                    // where it starts
    direction,                 // surface normal on a hit, or the payload's heading in the air
    grounded: true,            // hit something? selects ground vs air parameters
    owner: player.whoAmI,
    damage: 40, knockback: 3f,
    payload: payload);
```

Everything about profiles, shapes, flight, bounces, crawling and damage is in [Gas-Emitters-and-Bursts](Gas-Emitters-and-Bursts).

## 8. The tile field

The tile field is how gas **changes the world** (leaving residue, boiling a pool, charring a block). Instead of reacting to a single node clipping a tile, the layer **accumulates node coverage onto tiles** and acts only where gas has *visibly pooled*.

> [!IMPORTANT]
> This is deliberately not `OnTileContact`. Per-node contact answers "did this blob touch geometry", which is the right question for the blob's physics and the wrong one for terrain: one node clipping a corner at the tail of its life is invisible on screen, yet used to be enough to char a tile or convert a block. Thresholding an accumulated field asks what the renderer asks, *is there visibly something here*, so what burns is what the player can see burning.

### Enable and tune

| Member | Default | Meaning |
|---|---|---|
| `UsesTileField` | `false` | Turn on for layers that change the world; it costs CPU. (`ChemicalGasField` turns it on when `Residue` is non-null.) |
| `TileFieldThreshold` | `0.9` | Coverage a tile needs before the hooks fire. Units are **nodes**: `1.0` = one full-life node dead-centre on the tile. Under 1: a passing wisp is enough. Over 1: it must pool. |
| `TileFieldInterval` | `5` | Ticks between rebuilds. The world doesn't need re-deciding at 60 Hz, and the interval turns a drain into something visible over time. |

### Hooks

```csharp
protected virtual void OnTileField(int tileX, int tileY, Tile tile, float density, int owner, ChemicalPayload? payload) { }
protected virtual void OnLiquidField(int tileX, int tileY, Tile tile, float density, int owner, ChemicalPayload? payload) { }
```

- `OnLiquidField` fires for a qualifying tile that holds liquid (`LiquidAmount > 0`).
- `OnTileField` fires for a qualifying tile that is a **solid** tile (`HasTile` and `Main.tileSolid`).
- A tile can trigger both. `density` is the accumulated coverage.
- `owner` is the player who put **most** of the pool there (or `FieldNode.NoOwner`); `payload` is that same contributor's payload. Pass `owner` on to anything left behind so the residue knows who may walk through it.

### The algorithm (every `TileFieldInterval` ticks)

```
tileField.Clear()
for each node (Life > 0, Radius > 0, and NOT enclosed in a tile):
    for each tile whose centre is within Radius of the node:
        falloff       = 1 - distance / Radius
        contribution  = clamp(Alpha) * falloff²
        cell.Coverage += contribution
        if this is the cell's largest single contribution so far:
            cell.Owner, cell.Payload, cell.Source = node's owner, payload, position
for each cell with Coverage >= TileFieldThreshold:
    skip it unless HasLineOfSight(cell.Source, tile)     // gas must be able to reach it
    fire OnLiquidField and/or OnTileField
```

**Contribution by distance** (as a fraction of a node's `Alpha`):

| distance ÷ radius | 0 (centred) | 0.25 | 0.5 | 0.75 | ≥ 1 |
|---|---|---|---|---|---|
| contribution | 1.00 | 0.56 | 0.25 | 0.06 | 0 |

**Design notes**

- **Owner = the single largest contributor**, not a majority or average. Ownership can't be blended: a tile is either safe for a player to stand on or not, and "whose puddle is this" means whoever put the bulk there.
- **Line of sight.** Coverage is a radial falloff and knows nothing about walls, so a node pooled against one face of a block would otherwise deposit into everything within its radius on the far side. Only tiles the gas could reach may be changed.
- **Enclosed nodes are skipped.** A node inside geometry is on its way back out and drawn by nothing; letting it deposit would convert a sphere of tiles around a point the player can't see anything at.
- **It approximates the renderer's field**, it is not the same number: the shader's density is `(coverage × FieldGain)²` ([Fields-Rendering-Pipeline §9](Fields-Rendering-Pipeline#9-shader-contracts)), which the squared falloff here mimics. Tune `TileFieldThreshold` against this accumulation, not against the shader's `Threshold`.
- **Hooks fire repeatedly** (every pass while the tile stays over threshold). Make them accumulate or be idempotent.

## 9. ChemicalGasField

`ChemicalGasField : GasField, IChemicalSource` is the base for gases that *do chemistry*. It turns the generic hooks into chemical behaviour. Full member table: [Gas-Reference](Gas-Reference#chemicalgasfield).

| Behaviour | How |
|---|---|
| **Chemistry on contact** | `OnNPCContact` calls `ChemicalPayload.Contact(npc, this, node.Payload, node.Owner, this)`. If that applies and `ContactBuff >= 0`, adds the vanilla buff for `ContactBuffTicks`. |
| **Layer numbers vs payload** | A node carrying a payload exposes targets to **that payload's** chemistry. The layer's own numbers (`ChemicalDamage`, `AfflictionDuration`, ...) are for **ambient** gas nobody released. |
| **Residue** | `Residue` (a `ChemicalResidue?`, default null). If set, `UsesTileField` is true and `OnTileField` calls `Residue.Linger(x, y, density / threshold, owner, payload)`. |
| **Emitter damage class** | `ChemicalDamageClass`, so burst arms count toward the same accessories, stats and tooltips as the flask. |
| **Surface behaviour** | Liquid layers thicken and slow on tiles, water and lava; gas layers thicken gently. |
| **Cosmetic nodes** | Owner `CosmeticOwnerID` (`-999`): visual only. No collision, no sweeps, no residue. Used by `ShedOnto` and `SpawnClingNode`. |
| **`Consume(center, radius, owner, positions)`** | Ends an owner's nodes near a point and reports where they were. |
| **Clinging** | `ClingBehaviour` (null = default cling); `SplashCling` is a ready-made alternative. |

## 10. Damage, ownership and multiplayer

| Topic | Behaviour |
|---|---|
| **Where bursts run** | `SpawnBurst` is called on **every client**, because a burst is something everyone has to see. Random scatter then differs per client; that costs a divergent pattern and nothing else. |
| **Who deals emitter damage** | Only **one** client: `Strike` lands damage only in single player or when `owner == Main.myPlayer`. `OnEmitterHitNPC` still runs everywhere, so dust and sounds on contact play for everyone. |
| **Node contacts** | The sweep runs wherever the layer simulates (every client, and the server, since gas is headless). Any gating belongs inside the contact hook; `ChemicalPayload.Contact` handles it for chemical layers (outside this archive). |
| **Ownership** | `Owner` is `whoAmI` or `NoOwner`. It travels from emitter to nodes to tile-field cells to residue, so a flask's leftovers stay harmless to the thrower. |
| **Immunity** | Emitter hits share vanilla `npc.immune[owner]` so a burst of 20 arms is **one hit**, not 20. See [Gas-Emitters-and-Bursts](Gas-Emitters-and-Bursts#9-damage-and-immunity). |
| **Server simulation** | `SimulatesHeadless` is true, so gas nodes, emitters and the tile field run on a dedicated server; drawing does not. |
| **Credit** | Landed emitter hits are credited via `DamageMeterSystem.Credit(owner, npc, dealt, DamageMeterSource.Hit)` and to the owning player for loot and aggro. |

> [!WARNING]
> **Ownerless damaging emitters deal no damage in multiplayer** as written: `Strike` requires single player *or* `owner == Main.myPlayer`, and `NoOwner` (−1) never equals a player index. In single player they work (as a "no player interaction" strike). See [Gas-Reference: Known quirks](Gas-Reference#known-quirks).

## 11. Quick start

### A. A simple acting gas layer

```csharp
using ReLogic.Content;

namespace TrelamiumIII.Core.Gas;

public sealed class SteamField : GasField
{
    public override int LoadOrder => 70;

    protected override int GasType => GasTypeID.Gas;

    protected override Asset<Effect> Shader => Assets.Shaders.GasFbm.Asset;
    protected override string TexturePath => Assets.Textures.VFX.RadialGradient.KEY;

    protected override GasLook Look { get; } = GasLook.Smoke with { Threshold = 0.2f };

    // Hurt hostile NPCs standing in it (runs about every 16 ticks per node)
    protected override void OnNPCContact(ref FieldNode node, NPC npc)
        => npc.AddBuff(BuffID.OnFire, 60);

    // Never touch the thrower
    protected override bool CanAffect(Player player) => false;
}
```

Discovered automatically (a non-abstract `FieldLayer` subclass with a parameterless constructor), like any Fields layer. `GasType` is the only required member beyond `Shader` and `TexturePath`.

### B. Throwing a burst

```csharp
var layer = FieldSystem.GetLayer<SteamField>();

if (layer is not null)
{
    // Shatter off a surface
    layer.SpawnBurst(
        BurstProfile.FlaskShatter with { DamageShare = 1f },
        origin: hitPoint,
        direction: surfaceNormal,
        grounded: true,
        owner: Projectile.owner,
        damage: Projectile.damage,
        knockback: Projectile.knockBack);

    // Or vent in open air
    layer.SpawnBurst(BurstProfile.Vent, Projectile.Center, Projectile.velocity, grounded: false);
}
```

The presets have `DamageShare = 0` (harmless arms), so set it explicitly to deal damage. For hand-built profiles, see [Gas-Emitters-and-Bursts](Gas-Emitters-and-Bursts#5-bursts-burstprofile).

### C. A chemical layer that leaves a residue

```csharp
public sealed class MyChemicalField : ChemicalGasField
{
    protected override int GasType => GasTypeID.Liquid;           // pools, thickens on tiles
    public override ChemicalDamageType ChemicalType => /* your chemical type */;

    protected override ChemicalResidue? Residue => /* your residue; null = leaves nothing */;
    protected override int ContactBuff => BuffID.Poisoned;
    protected override int ContactBuffTicks => 120;

    protected override Asset<Effect> Shader => Assets.Shaders.GasFbm.Asset;
    protected override string TexturePath => Assets.Textures.VFX.RadialGradient.KEY;
}
```

Setting `Residue` is what switches the tile field on. Tune `TileFieldThreshold` (default `0.9`) and `TileFieldInterval` (default `5`) to control how readily the world notices.

## 12. Performance cheat sheet

- **Node ceiling:** 900 by default (× the config multiplier); oldest nodes drop first.
- **Contact sweep:** one per node per 16 ticks, each scanning every NPC slot and every player slot. Cost grows with node count; gate with `CanAffect` early.
- **Emitters are cheap** (a struct each) but **uncapped**: nothing in the archive limits how many exist.
- **Arms lay nodes:** a default arm (`Lifetime 15`, `Interval 1`) lays 15 nodes. A `FlaskShatter` ground burst throws 11 to 18 arms, i.e. roughly 165 to 270 nodes; an air burst 16 to 23 arms, roughly 240 to 345. Budget accordingly against the 900 ceiling.
- **Ballistic arms are the heavy case:** `EmitterProfile.Ballistic` lives up to 100 ticks laying a node per tick (each node lives 30). Raise `Interval` to thin it.
- **Tile field:** rebuilt every `TileFieldInterval` ticks from scratch; cost scales with nodes × tiles under their radius. Leave `UsesTileField` off unless the layer changes the world.
- **Line-of-sight tests** run only on tiles that cleared the threshold.
- **Headless layers:** nothing draws on a server, but nodes, emitters and the tile field still tick.

---

**Next:** [Gas-Emitters-and-Bursts](Gas-Emitters-and-Bursts) · [Gas-Reference](Gas-Reference) · Visual foundations: [Fields-Overview](Fields-Overview)
