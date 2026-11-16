# Custom Liquids Overview

The custom liquid system adds modded liquids to Terraria without spending a liquid ID on every variant. One **liquid type** (for example *Acidic Liquids*) owns many **internal liquids** (Acid, Aqua Fortis, Aqua Regia, the vitriols...). Each tile stores a single byte saying which internal liquid it holds. Flow, merging, mixing, reactions, rendering, saving and multiplayer sync all build on that byte.

This page covers the core ideas and how the pieces fit together. The other pages go deeper:

| Page | Read it when you want to... |
|---|---|
| [Liquid Authoring Guide](Liquid-Authoring-Guide) | Add a new liquid, internal liquid, reaction or recipe condition |
| [Liquid Rendering and Shaders](Liquid-Rendering-and-Shaders) | Change how a liquid looks: tint, animated surface, shader techniques |
| [Liquid Buckets](Liquid-Buckets) | Add or customise a bucket item |
| [Liquid Acids](Liquid-Acids) | See the acid content built on the system, plus the cross-liquid mixing rules |
| [Liquid Reference](Liquid-Reference) | Look up constants, packets, save format, class index, troubleshooting |

---

## Table of contents

1. [The big idea](#the-big-idea)
2. [Terminology](#terminology)
3. [Code map](#code-map)
4. [Lifecycle of a liquid tile](#lifecycle-of-a-liquid-tile)
5. [Per-tile data](#per-tile-data)
6. [Flow and mixing](#flow-and-mixing)
7. [Tile reactions and corrosion](#tile-reactions-and-corrosion)
8. [Item reactions](#item-reactions)
9. [Submerged pockets and bottling](#submerged-pockets-and-bottling)
10. [Contact effects](#contact-effects)
11. [Rendering summary](#rendering-summary)
12. [Saving and multiplayer](#saving-and-multiplayer)
13. [Runtime ("dynamic") internal liquids](#runtime-dynamic-internal-liquids)
14. [Hosting internal liquids on vanilla liquids](#hosting-internal-liquids-on-vanilla-liquids)
15. [Recipe conditions](#recipe-conditions)
16. [Quick start](#quick-start)

---

## The big idea

Vanilla Terraria packs a tile's liquid type into 6 bits, so there is a hard ceiling of **64 liquid types** (`CustomLiquidSet` enforces this with `MaxLiquidTypes = 64`). A mod that wants ten acids does not want to burn ten of those.

Instead:

- A `CustomLiquid` (a `ModLiquid` subclass) registers **one** liquid type.
- It declares a list of `InternalLiquid`s: *data* objects with a name, tint, light, and strength.
- Every tile holding that liquid carries an extra byte, the internal liquid's `Index`.
- All internal liquids of one type **share the type's flow and merge rules**. They differ only in look, light, strength, name, and whatever the type's reaction tables say.

Up to **256** internal liquids can exist per liquid type (the index is a byte).

```mermaid
flowchart LR
    CL["CustomLiquid<br/>(one ModLiquid, one liquid ID)"] --> CS["CustomLiquidSet<br/>(registry, mixes, reactions)"]
    CS --> IL1["InternalLiquid 0<br/>(default)"]
    CS --> IL2["InternalLiquid 1"]
    CS --> IL3["InternalLiquid N"]
    T["Tile<br/>LiquidType + LiquidAmount<br/>+ InternalLiquidData.Index"] -. "Index selects" .-> IL2
```

---

## Terminology

| Term | Meaning |
|---|---|
| **Liquid type** | A real Terraria liquid ID (`Tile.LiquidType`): vanilla water/lava/honey/shimmer or a `ModLiquid`. |
| **`CustomLiquid`** | Abstract base class for a modded liquid type that owns internal liquids. |
| **`CustomLiquidSet`** | The collection of internal liquids for one liquid type, plus its mix table, tile reactions, item reactions and bottle mapping. A `CustomLiquid` owns one; a vanilla type can get one through a subclass. |
| **`InternalLiquid`** | One state a tile of that liquid can be in. Stored per tile as its `Index`. Index `0` is the **default**. |
| **Mix** | What happens to the internal liquid when two internal liquids flow together. |
| **Reaction** | A rule fired by a neighbouring *solid tile* (turn the liquid into another internal liquid, or corrode the tile). |
| **Item reaction** | A rule fired by a *dropped item stack* sitting in the liquid. |
| **Pocket** (`SubmergedPocket`) | A volume of one liquid held *inside* a body of a different liquid, until bottled or stranded. |
| **Surface** (`LiquidSurface`) | An animated shader overlay drawn on top of a liquid. |

Older code comments sometimes say "condition" for what is now called an internal liquid. The save format and packets still use that word (`liquidConditions`, `Condition`), so you will see both.

---

## Code map

All files live under `TrelamiumIII.Core.Liquids` unless noted.

| File | Role |
|---|---|
| `CustomLiquid.cs` | Base class. Defines internal liquids, textures, map entries, per-internal-liquid waterfalls, tint/light/slope hooks, contact hooks. Also contains `InternalLiquidfall`. |
| `CustomLiquidSet.cs` | Registry (`ByType`, `ByName`, `All`), mix table, tile reactions, item reactions, `IsNear`, `Spread`, `TrySpend`, dynamic internal liquids. |
| `InternalLiquid.cs` | The data object: `Name`, `Index`, `Tint`, `Light`, `Strength`, `Near` condition. |
| `InternalLiquidData.cs` | The `ITileData` struct holding the per-tile byte, plus the `tile.InternalLiquid()` extension. |
| `ItemReaction.cs` | Describes what a submerged dropped stack does. |
| `LiquidInternalSystem.cs` | The engine: tracks flow, mixes, tints normal liquid draws (IL patch), saves, syncs, handles packets. Also holds `LiquidReactionGlobalTile` and `InternalLiquidPlayer`. |
| `SubmergedLiquidSystem.cs` | Owns pockets: settle, merge, extract, save, sync, player contact. |
| `SubmergedLiquidField.cs` | Draws pockets as a placeholder pink checkered blob. |
| `LiquidItemReactionGlobalItem.cs` | Steps item reactions and floats reaction products. |
| `PocketBottleGlobalItem.cs` | Lets an empty Bottle draw a dose from a pocket. |
| `LiquidSurfaceSystem.cs` | `LiquidSurface`, `ILiquidSurface`, `IInternalLiquidSurface`, and the system that draws animated surfaces. |
| `VanillaConditionGlobalLiquid.cs` | Gives vanilla liquids with a `CustomLiquidSet` the same tint/light/contact behaviour. |
| `Content/Liquids/AcidicLiquids.cs` | The acid liquid built on the system. |
| `Content/Liquids/LiquidMixingGlobalLiquid.cs` | Cross-liquid contact rules (acid vs water, alkali, etc.). |
| `Content/Liquids/BucketItem.cs`, `AcidBuckets.cs` | Bucket base class and the acid buckets. |
| `LiquidSurface.fx`, `LiquidPatterns.fxh` | Shader techniques for animated surfaces. |

---

## Lifecycle of a liquid tile

```mermaid
flowchart TD
    A["Mod load<br/>CustomLiquid.Load()"] --> B["DefineLiquidTypes()<br/>AddInternalLiquid / AddMix / AddReaction / AddCorrosion"]
    B --> C["One waterfall style created per internal liquid (client only)"]
    C --> D["SetStaticDefaults()<br/>CustomLiquidSet.Register()<br/>DefineItemReactions()<br/>map entries"]
    D --> E["In world: Liquid.Update flows liquid"]
    E --> F["LiquidInternalSystem.TrackFlow<br/>carries / mixes the byte"]
    E --> G["Solid tile RandomUpdate<br/>LiquidReactionGlobalTile -> TryReact"]
    E --> H["Dropped item in liquid<br/>LiquidItemReactionGlobalItem"]
    F --> I["Draw: tint + optional animated surface"]
    F --> J["Server marks tile dirty -> clients get Entries packet"]
    F --> K["World save: liquidConditions"]
```

Order matters in two places:

- `DefineLiquidTypes()` runs in `Load()`, so the internal liquids exist before `SetStaticDefaults()`.
- `DefineItemReactions()` runs in `SetStaticDefaults()` *after* `Register()`, because reaction products may be modded items, and item types are only assigned by then.

---

## Per-tile data

```csharp
public struct InternalLiquidData : ITileData { public byte Index; }

// Read or write the byte for a tile:
ref byte index = ref Main.tile[i, j].InternalLiquid();
```

Rules to remember:

- The byte is only meaningful while the tile holds a liquid that has a `CustomLiquidSet`. **Empty tiles keep whatever was last written**, so always check `LiquidAmount > 0` and `LiquidType` first. `CustomLiquidSet.InternalLiqAt(i, j)` does this for you.
- **Do not write the byte directly in gameplay code.** Use `LiquidInternalSystem.Set(i, j, index)`, which marks the tile dirty so the server syncs it to clients.
- `InternalLiqAt(i, j)` falls back to a neighbour (up, left, right, down, in that order) when the tile itself holds none of this liquid. That is how half blocks and slopes pick up the right colour. If nothing is found, it returns the default.
- `CustomLiquidSet.Get(index)` returns the default for any out-of-range index, so stale bytes never throw.

---

## Flow and mixing

Terraria's own `Liquid.Update` decides how much liquid moves. The system observes that and moves the internal-liquid byte along with it, by hooking `On_Liquid.Update` (`LiquidInternalSystem.TrackFlow`).

For each update it snapshots the **8 cells** one update can touch (three tiles either side, the source, and the one below), lets vanilla run, and then calls `Resolve`:

1. **Find the donor.** The cell that lost the most liquid is the donor. If nothing lost any, the source cell is used.
2. **Take the donor's internal liquid as `incoming`.**
3. **For every cell:**
   - Went from some liquid to none: its byte resets to `0`.
   - Was empty and gained liquid: it takes `incoming`.
   - Gained liquid equal to **at least half of its own previous volume**: it becomes `Mix(previous, incoming)`.
   - Otherwise: unchanged.

A resting pool exchanges nothing, so **resting pools never mix**. Mixing only happens where liquid actually moves.

### The mix table

`CustomLiquidSet.MixByTable(receiver, donor)` resolves in this order:

1. Same internal liquid: stays the same.
2. An entry added with `AddMix(receiver, donor, result)`. Entries are **symmetric**, so order doesn't matter.
3. Otherwise **the default (index 0) never dilutes anything**: if the receiver is the default, the donor wins; if not, the receiver is kept.

A subclass can replace `CustomLiquid.Mix(byte, byte)` and `CustomLiquid.BottledItem(InternalLiquid)` for fully custom rules. Both are `virtual`.

> Mixing in this sense is between internal liquids of the **same** liquid type. Contact between *different* liquid types (acid on water, alkali on acid...) is handled in [`LiquidMixingGlobalLiquid`](Liquid-Acids#cross-liquid-rules).

---

## Tile reactions and corrosion

Reactions are rules between a liquid and an adjacent **solid tile**. They are registered with:

| Method | Effect |
|---|---|
| `AddReaction(from, to, params int[] tiles)` | Liquid in `from` (any internal liquid if `null`) next to one of `tiles` becomes `to`. The tile is untouched. |
| `AddReaction(from, to, Predicate<int> tiles)` | Same, with a predicate. Use this for **modded tiles**, which only have a type ID after loading. |
| `AddCorrosion(from, Predicate<int> tiles, ushort? becomes = null)` | Liquid dissolves matching tiles (`KillTile` with `noItem: true`), or converts them to `becomes`. The liquid is unchanged. |

How they fire:

- `LiquidReactionGlobalTile.RandomUpdate` runs for **each solid tile's random tick** and tries its four neighbours. Reaction speed therefore depends on the random-tick rate. It is not instantaneous.
- `TryReact` walks the reaction list **in order** and applies the **first** reaction whose `From` matches the liquid's current internal liquid and whose tile predicate matches. Put specific rules before general ones.
- When a reaction changes the liquid, `Spread` converts up to **48 connected tiles** of the same liquid type still in the old internal liquid (breadth-first from the contact point). A pool therefore changes from where it touched the tile outward, not all at once.
- Dissolve notifies clients with a `TileManipulation` message (action 4, kill without item) when run on a server. Convert sets the tile type, reframes it, and sends a tile square.

---

## Item reactions

A dropped stack sitting in a liquid can transform that liquid and optionally make a product. Declare them in `DefineItemReactions()` with `AddItemReaction`.

```csharp
AddItemReaction(from, new ItemReaction(ItemID.GoldOre)
{
    From    = AquaRegia,                      // required internal liquid (null = any)
    Amount  = 30,                             // items consumed per step
    Ticks   = 120,                            // ticks submerged per step
    Spent   = SubmergedLiquidSystem.BottleVolume, // liquid units used per step
    Becomes = GoldSolution[0],                // what the liquid turns into
    // Product / ProductStack: optional item made each step
});
```

| Property | Meaning |
|---|---|
| `From` | Internal liquid the stack must be in. `null` matches any. |
| `Amount` | Items consumed per step. A smaller stack **does not react**. |
| `Ticks` | Ticks the stack must stay submerged per step. |
| `Spent` | Liquid units removed from the body, taken from the surface down. If the body holds less, the step doesn't run. |
| `Becomes` | Internal liquid the surrounding body turns into, spreading from the stack outward (via `Spread`). |
| `Product`, `ProductStack` | Item produced per step. Products **float at the liquid's surface** automatically. |

Behaviour details:

- **Contact test.** The item's centre must be below the liquid surface in a tile of a custom liquid, and the stack must be at least `Amount` large.
- **First match wins.** `ItemReactionFor(liquid, item)` returns the first registered reaction whose `From` and item match.
- **Progress** counts up each tick the contact holds and resets if the item is grabbed or leaves the liquid. A bubble dust in the condition's tint appears about every sixth tick on clients.
- **Authority.** Steps do not run on multiplayer clients, and only run for the player the item is reserved for. After a step the item's stack is reduced, the item is synced, the product (if any) is spawned with a small upward velocity, and a fizz effect plays.
- **Floating.** Items registered as a `Product` of any reaction are added to the set's `floating` list. They steer toward the surface with a spring (`FloatStiffness 0.08`, max speed 2.5) and bob (`BobAmplitude 1.5`), with gravity disabled.

The acid system uses this for **gold solution**: see [Liquid Acids](Liquid-Acids#gold-solution).

---

## Submerged pockets and bottling

A **pocket** is a volume of one liquid suspended inside a body of a *different* liquid. It exists so substances like brews and solvents can be dropped into water (or anything) and stay as a distinct blob, instead of mixing away.

```mermaid
flowchart LR
    A["Brew or solvent meets another liquid<br/>(PreLiquidMerge -> Submerge)"] --> B["Tile becomes host liquid<br/>SubmergedLiquidSystem.Submerge(volume)"]
    B --> C["Pocket sits inside host<br/>drawn as a blob, touches players"]
    C --> D["Empty Bottle used on it<br/>draws BottleVolume (64) units"]
    C --> E["Host drains away<br/>pocket sinks, sidesteps, or is Released"]
```

| Concept | Detail |
|---|---|
| Volume | In liquid units. A full tile is 255. |
| Radius | `6 + 10 * sqrt(volume / 255)` pixels, so a dose is about half a tile. |
| Merging | Pockets of the same liquid **and** internal liquid closer than **48 px** combine. |
| Settling | Every 15 ticks each pocket is checked. It rests where its host tile is full, otherwise sinks, sidesteps left or right, or is **released** as open liquid in up to five tiles around it. Volume that finds no room is lost. |
| Bottling | An empty `ItemID.Bottle` used within 96 px of the player and 10 px of the pocket edge draws a dose: `BottleVolume = 64` units. A pocket needs at least 32 units, and the liquid set must map its internal liquid to a bottled item (`SetBottledItem` or an overridden `BottledItem`). Draws are rate limited to one per 20 ticks. |
| Contact | `SubmergedLiquidPlayer` applies the liquid's player contact effect to the local player while their hitbox touches a pocket. |
| Authority | Clients never create pockets. They request an extract, and the server performs it. |
| Persistence | Saved under `submergedPockets`, synced in `Pockets` packets. |

`SubmergedLiquidField` currently draws pockets as a **placeholder pink checkered blob** (`CheckerField` shader). Replace the shader and colours there for final art.

---

## Contact effects

Override these on your `CustomLiquid`:

```csharp
protected override void OnPlayerContact(Player player, InternalLiquid internalLiquid) { ... }
protected override void OnNPCContact(NPC npc, InternalLiquid internalLiquid) { ... }
```

- Both are called from ModLiquidLib's `OnPlayerCollision` / `OnNPCCollision`, which are `sealed` in `CustomLiquid`. You override the `OnXContact` variants instead.
- The `internalLiquid` argument is the one holding the **most liquid inside the entity's hitbox** (`InternalLiqIn`), so you get the right one when standing across a boundary.
- `InternalLiquid.Strength` (0 to 1) is meant to scale effects. The acid liquid uses it for buff duration and to decide whether to add Ichor.
- Pockets call the same hooks through `CustomLiquidSet.ApplyContact`.
- Vanilla liquids with a `CustomLiquidSet` get the same routing from `VanillaConditionGlobalLiquid`.

---

## Rendering summary

Two layers, both covered in [Liquid Rendering and Shaders](Liquid-Rendering-and-Shaders):

1. **Tint.** Textures are **grayscale** and are multiplied by the internal liquid's `Tint`. This applies to normal liquid quads (IL patch of `LiquidRenderer.DrawNormalLiquids`), slopes, retro rendering, waterfalls (one `ModWaterfallStyle` per internal liquid) and map colours.
2. **Animated surface (optional).** A shader overlay (`LiquidSurface.fx`) drawn over the composited water every frame.

Light emission comes from `InternalLiquid.Light` through `ModifyLight` (max-combined with existing light, never additive).

---

## Saving and multiplayer

**Saving.** The per-tile bytes are stored sparsely under the world tag `liquidConditions`: for each liquid type, a delta-encoded position list plus values, plus the list of internal liquid **names**. On load, saved indices are **remapped by name**, so adding, removing or reordering internal liquids in a later version won't corrupt old worlds. Unknown names fall back to `0`. Pockets are saved under `submergedPockets`.

**Multiplayer.** The server is authoritative:

- Changed tiles are queued by `LiquidInternalSystem.Set` and sent in `Entries` packets at the end of each world update.
- When a client enters a world it asks for everything (`Request`) and receives palette entries, every marked tile, and all pockets.
- Placing from a client sends a `Place` packet. Extracting from a pocket sends `Extract`. Reactions broadcast a `Fizz` effect.

Details and packet formats are in [Liquid Reference](Liquid-Reference#network-packets).

---

## Runtime ("dynamic") internal liquids

Some liquids need internal liquids that aren't known at load time (for example one per solvent). A liquid can:

- Override `CustomLiquid.CreateDynamic(string name)` to build an `InternalLiquid` on demand from its name.
- Call `AddInternalLiquid` after `DefineLiquidTypes()` but **before `SetStaticDefaults()` registers the set**. Each gets its waterfall straight away.

Internal liquids created **after** registration are *dynamic*:

- Resolved by name with `Resolve(name)`, which **only the server or single player creates**. Clients receive the server's palette (`Palette` packet) so indices agree.
- Cleared on `ClearWorld`, so they never leak between worlds.
- Reads that shouldn't create anything use `Describe(name)`.

---

## Hosting internal liquids on vanilla liquids

`CustomLiquidSet` is abstract and can be subclassed for a **vanilla** liquid ID. The brine in `WaterLiquids` is an example: it is a state of water without needing its own liquid ID. `VanillaConditionGlobalLiquid` then supplies slope/retro tint, light, waterfall choice and contact effects for it, and `ILiquidSurface` can be implemented on such a set to give it an animated surface.

---

## Recipe conditions

Every internal liquid exposes a lazily created `Near` condition: "standing beside this liquid", checked like vanilla water. It looks within **4 tiles horizontally** of the player's centre and from **3 tiles above to 2 below the feet**, and requires a tile with **more than 200** units of that exact internal liquid.

```csharp
recipe.AddCondition(AcidicLiquids.NearAcid);
recipe.AddCondition(AcidicLiquids.NearGoldSolution); // Condition[]: one per potency
```

---

## Quick start

1. Subclass `CustomLiquid`, implement `DefineLiquidTypes()`, and add internal liquids (the first is the default).
2. Add mixes, reactions, corrosion; override contact hooks.
3. Optionally implement `ILiquidSurface` for an animated overlay.
4. Add buckets by subclassing `BucketItem`.
5. If other liquid types should react with yours, add rules to `LiquidMixingGlobalLiquid`.

Full walkthrough with code: [Liquid Authoring Guide](Liquid-Authoring-Guide).
