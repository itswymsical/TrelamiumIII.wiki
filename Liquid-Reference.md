Lookup tables for the liquid system: constants, public API, network packets, save format, and troubleshooting. For explanations see [Liquid Overview](Liquid-Overview).

## Contents

1. [Constants](#constants)
2. [Public API cheat sheet](#public-api-cheat-sheet)
3. [Class index](#class-index)
4. [Network packets](#network-packets)
5. [Save format](#save-format)
6. [What the system patches](#what-the-system-patches)
7. [Troubleshooting](#troubleshooting)
8. [Known caveats](#known-caveats)

---

## Constants

| Constant | Value | Where | Meaning |
|---|---|---|---|
| `MaxLiquidTypes` | 64 | `CustomLiquidSet` | Liquid types fit in 6 bits of `LiquidData` |
| Internal liquids per type | 256 | `CustomLiquidSet.AddLiquid` | Index is a byte; adding more throws |
| `ReactionSpread` | 48 | `CustomLiquidSet` | Tiles converted per reaction, breadth-first |
| `SpendSearch` | 256 | `CustomLiquidSet` | Tiles searched for liquid an item reaction spends |
| `KillTileNoItem` | 4 | `CustomLiquidSet` | `TileManipulation` action id for killing without an item drop |
| `BottleVolume` | 64 | `SubmergedLiquidSystem` | Liquid units one bottle draws |
| `MergeRange` | 48 px | `SubmergedLiquidSystem` | Pockets of the same liquid closer than this combine |
| `SettleInterval` | 15 ticks | `SubmergedLiquidSystem` | How often pockets re-settle |
| Pocket radius | `6 + 10 * sqrt(v / 255)` px | `SubmergedLiquidSystem.Radius` | Drawn and touched radius |
| Minimum bottling volume | 32 (`BottleVolume / 2`) | `CanBottle` | Pocket must hold at least this |
| `Reach` | 96 px (6 tiles) | `PocketBottleGlobalItem` | Player to cursor distance for bottling |
| `CursorSlack` | 10 px | `PocketBottleGlobalItem` | Cursor tolerance past the pocket edge |
| `DrawCooldown` | 20 ticks | `PocketBottleGlobalItem` | Between bottle draws |
| `EntriesPerPacket` | 8000 | `LiquidInternalSystem` | 5 bytes each, under the 65535-byte packet cap |
| `FloatStiffness` | 0.08 | `LiquidItemReactionGlobalItem` | Spring toward the surface |
| `MaxFloatSpeed` | 2.5 | `LiquidItemReactionGlobalItem` | Float speed cap |
| `BobAmplitude` | 1.5 | `LiquidItemReactionGlobalItem` | Surface bob in pixels |
| `SurfaceSearch` | 40 tiles | `LiquidItemReactionGlobalItem` | Upward search for a floating item's surface |
| `Lobes` | 3 | `SubmergedLiquidField` | Decorative lobes per pocket |
| `ScreenMargin` | 64 px | `SubmergedLiquidField` | Off-screen padding before a pocket is skipped |
| `PixelSize` | 2 | Surface and bucket shaders | World pixels per output cell |
| `Near` check | x +/-4, y -3 to +2 from feet, amount > 200 | `CustomLiquidSet.IsNear` | Recipe condition area |
| `AcidSpentPerUnit` | 0.5 | `LiquidMixingGlobalLiquid` | Acid consumed per unit dissolved or neutralised |
| `GoldOrePerPotency` | 30 | `AcidicLiquids` | Gold ore per potency step |

---

## Public API cheat sheet

### CustomLiquid

```csharp
// Implement / override
protected abstract void DefineLiquidTypes();
protected virtual void DefineItemReactions();
protected virtual void OnPlayerContact(Player, InternalLiquid);
protected virtual void OnNPCContact(NPC, InternalLiquid);
public virtual byte Mix(byte receiver, byte donor);
public virtual int  BottledItem(InternalLiquid);
protected virtual InternalLiquid? CreateDynamic(string name);
public virtual string TextureBase { get; }
protected virtual Color MapColor(InternalLiquid);

// Use while defining
protected InternalLiquid AddInternalLiquid(InternalLiquid);
protected void AddMix(InternalLiquid receiver, InternalLiquid donor, InternalLiquid result);
protected void AddReaction(InternalLiquid? from, InternalLiquid to, params int[] tiles);
protected void AddReaction(InternalLiquid? from, InternalLiquid to, Predicate<int> tiles);
protected void AddCorrosion(InternalLiquid? from, Predicate<int> tiles, ushort? becomes = null);
protected void AddItemReaction(InternalLiquid? from, ItemReaction reaction); // only reaction.From is used

// Lookups
public InternalLiquid Default { get; }
public IReadOnlyList<InternalLiquid> InternalLiquids { get; }
public InternalLiquid  Get(byte index);              // default if out of range
public InternalLiquid? Find(string name);
public InternalLiquid? Resolve(string name);         // may create (server / single player)
public InternalLiquid  InternalLiqAt(int i, int j);

// Static helpers
public static void  Tint(ref VertexColors, Color);
public static Color Multiply(Color, Color);
```

### CustomLiquidSet

```csharp
// Registry
static IReadOnlyList<CustomLiquidSet> All;
static CustomLiquidSet? ByType(int liquidType);
static CustomLiquidSet? ByName(string fullName);

// Queries
InternalLiquid  Get(byte);  InternalLiquid? Find(string);  InternalLiquid? Resolve(string);
InternalLiquid? Describe(string);                  // read-only look at a dynamic type
InternalLiquid  InternalLiqAt(int i, int j);
InternalLiquid  InternalLiqIn(Rectangle worldPixels);   // most volume wins
byte            Mix(byte receiver, byte donor);
byte            MixByTable(byte receiver, byte donor);
ItemReaction?   ItemReactionFor(InternalLiquid, int itemType);
bool            Floats(int itemType);
int             BottledItem(InternalLiquid);
void            SetBottledItem(InternalLiquid, int itemType);
static bool     IsNear(Player, InternalLiquid);
bool            TryReact(int liquidX, int liquidY, int tileX, int tileY);
void            ApplyContact(Player, InternalLiquid);  void ApplyContact(NPC, InternalLiquid);

// Overridable when subclassing for a vanilla liquid
abstract int LiquidType; abstract string FullName; abstract string Name;
virtual string LiquidDisplayName(InternalLiquid);
virtual int?   WaterfallStyle(InternalLiquid);
protected internal virtual void OnPlayerContact / OnNPCContact;
```

### InternalLiquid

```csharp
string Name; byte Index; CustomLiquidSet Liquid;
Color Tint; Vector3 Light; float Strength;       // init-only data
LiquidSurface? Surface; Color SurfaceTint;       // surface data (see Rendering page)
Condition Near; string DisplayName;
```

### Tile data and edits

```csharp
ref byte tile.InternalLiquid();                           // raw per-tile byte (read-mostly)
LiquidInternalSystem.Set(i, j, index);                    // set + queue for client sync
LiquidInternalSystem.Place(i, j, liquidType, name, amt);  // place liquid, net-safe
LiquidInternalSystem.Fizz(i, j);                          // reaction hiss and fumes, net-safe
```

### Pockets

```csharp
SubmergedLiquidSystem.Submerge(InternalLiquid, Vector2 position, int volume);
SubmergedLiquidSystem.Nearest(Vector2 world, float range);
SubmergedLiquidSystem.CanBottle(SubmergedPocket);
SubmergedLiquidSystem.RequestExtract(SubmergedPocket, Player);
SubmergedLiquidSystem.Pockets;                            // IReadOnlyList
```

### ItemReaction

```csharp
new ItemReaction(params int[] items)  /  new ItemReaction(Predicate<int> items)
{ From, Amount = 1, Ticks = 60, Spent = 0, Becomes, Product = 0, ProductStack = 1 }
```

### Surfaces

```csharp
record LiquidSurface(string Technique) { ColorA, ColorB, Scale, Speed, Strength }
interface ILiquidSurface { Surface; SurfaceTint(i, j); HasSurface(i, j); }
interface IInternalLiquidSurface : ILiquidSurface { SurfaceAt(i, j); }
```

---

## Class index

| Class | File | Kind | Summary |
|---|---|---|---|
| `CustomLiquid` | CustomLiquid.cs | abstract `ModLiquid` | Base for modded liquids with internal liquids |
| `InternalLiquidfall` | CustomLiquid.cs | `ModWaterfallStyle` (`Autoload(false)`) | Waterfall per internal liquid, tinted |
| `CustomLiquidSet` | CustomLiquidSet.cs | abstract | Registry, mixes, reactions for one liquid type |
| `InternalLiquid` | InternalLiquid.cs | class | A state a tile's liquid can be in |
| `InternalLiquidData` | InternalLiquidData.cs | `ITileData` struct | Per-tile index byte |
| `CustomLiquidTileExtensions` | InternalLiquidData.cs | static | `tile.InternalLiquid()` |
| `ItemReaction` | ItemReaction.cs | class | Submerged-item rule |
| `LiquidInternalSystem` | LiquidInternalSystem.cs | `ModSystem` | Flow tracking, tint patch, save, sync, packets |
| `InternalLiquidPlayer` | LiquidInternalSystem.cs | `ModPlayer` | Requests data on entering a world |
| `LiquidReactionGlobalTile` | LiquidInternalSystem.cs | `GlobalTile` | Fires reactions from random updates |
| `SubmergedPocket` | SubmergedLiquidSystem.cs | class | A volume of liquid inside another |
| `SubmergedLiquidSystem` | SubmergedLiquidSystem.cs | `ModSystem` | Owns, settles, saves and syncs pockets |
| `SubmergedLiquidPlayer` | SubmergedLiquidSystem.cs | `ModPlayer` | Contact with pockets |
| `SubmergedLiquidField` | SubmergedLiquidField.cs | `FieldLayer` | Draws pockets (placeholder art) |
| `LiquidItemReactionGlobalItem` | LiquidItemReactionGlobalItem.cs | `GlobalItem` | Item reactions and floating |
| `PocketBottleGlobalItem` | PocketBottleGlobalItem.cs | `GlobalItem` | Bottle draws from pockets |
| `LiquidSurface` | LiquidSurfaceSystem.cs | record | Animated surface description |
| `ILiquidSurface`, `IInternalLiquidSurface` | LiquidSurfaceSystem.cs | interfaces | Opt a liquid into surfaces |
| `LiquidSurfaceSystem` | LiquidSurfaceSystem.cs | `ModSystem` | Collects and draws surfaces |
| `LiquidSurfaceGlobalLiquid` | LiquidSurfaceSystem.cs | `GlobalLiquid` | Feeds the system each drawn tile |
| `VanillaConditionGlobalLiquid` | VanillaConditionGlobalLiquid.cs | `GlobalLiquid` | Tint/light/contact for vanilla hosts |
| `AcidicLiquids` | Content/Liquids | `CustomLiquid` | The acid liquid |
| `LiquidMixingGlobalLiquid` | Content/Liquids | `GlobalLiquid` | Cross-liquid rules |
| `BucketItem`, `BucketTemplate`, `BucketLiquidPalette` | Content/Liquids/BucketItem.cs | item base and records | Buckets |
| `AcidBucket` and six more | Content/Liquids/AcidBuckets.cs | items | The acid buckets |

---

## Network packets

All are sent as a mod packet with `MessageType.InternalLiquids`, followed by a `PacketKind` byte.

| Kind | Direction | Payload | Purpose |
|---|---|---|---|
| `Request` | client to server | none | Sent on entering a world. The server replies with Palette, Entries, and Pockets. |
| `Entries` | server to client(s) | `ushort count`, then per tile `ushort x, ushort y, byte index` | Internal liquid bytes. Up to 8000 per packet. Sent every world update for dirty tiles, and in bulk on request. |
| `Palette` | server to client(s) | `ushort count`, then per entry `byte liquidType, byte index, string name` | Runtime internal liquids, so client indices match the server. Sent when one is created and on request. |
| `Place` | client to server | `ushort x, ushort y, byte liquidType, string name, byte amount` | Ask the server to place liquid (it resolves the name). |
| `Pockets` | server to client(s) | `ushort count`, then per pocket `byte liquidType, string condition, Vector2 position, int volume` | Replaces the client's pocket list. |
| `Extract` | client to server | `byte liquidType, string condition, Vector2 position` | Ask the server to bottle a dose. The server picks the nearest matching pocket within 96 px of the sent position. |
| `Fizz` | server to client(s) | `ushort x, ushort y` | Play the reaction hiss and smoke. |

Client behaviour worth knowing: clients **never create** runtime internal liquids or pockets; they receive them. The `Fizz` effect on a client plays locally with no packet.

---

## Save format

World tag `liquidConditions` (list of compounds, one per liquid type that has marked tiles):

| Key | Type | Content |
|---|---|---|
| `liquid` | string | `CustomLiquidSet.FullName` |
| `names` | list of string | Internal liquid names, **in index order at save time** |
| `positions` | int[] | **Delta-encoded** flat tile indices (`x * maxTilesY + y`), ascending |
| `values` | byte[] | Internal liquid index for each position |

Only tiles with a non-zero index, some liquid, and a custom liquid type are written.

On load, each saved index is **remapped through `names` to the current index** (`Resolve(name)`), falling back to `0` for unknown names, so reordering or removing internal liquids is safe. A liquid whose `FullName` is no longer present is skipped.

World tag `submergedPockets` (list of compounds): `liquid` (full name), `condition` (internal liquid name), `position` (Vector2), `volume` (int). Entries whose liquid no longer exists are skipped.

---

## What the system patches

| Target | Type | Purpose |
|---|---|---|
| `Liquid.Update` | On hook | Track flow, carry and mix the per-tile byte |
| `LiquidRenderer.DrawNormalLiquids` | IL edit | Tint normal liquid vertex colours |
| `Main.DrawWaters` | On hook | Start collecting surface quads each frame |
| `Main.DoDraw` | IL edit (two sites) | Draw surfaces after the water target and the direct water draw |
| `Player.ItemCheck_UseBuckets` | On hook (per bucket class) | Return the correct bucket when picking up |
| `GlobalLiquid.PostDraw` | tML hook | Collect visible liquid rectangles |
| `GlobalLiquid.PreLiquidMerge` | tML hook | Cross-liquid rules |
| `GlobalTile.RandomUpdate` | tML hook | Tile reactions |
| `GlobalItem.Update / PostUpdate` | tML hook | Item reactions and floating |
| `GlobalItem.CanUseItem` (Bottle only) | tML hook | Draw from pockets |

All IL edits fail soft: they log a warning and the feature degrades rather than crashing.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Liquid does nothing, internal liquids missing | `base.SetStaticDefaults()` (which registers the set) not called |
| Liquid draws untinted | The `DrawNormalLiquids` IL patch failed (check the log), or `Tint` is white |
| Liquid is almost black | Tint is very dark and multiplies the grayscale texture; raise it, or raise `DEFAULT_OPACITY` |
| No animated surface | Liquid doesn't implement `ILiquidSurface`, technique name misspelt (technique lookup is by exact name), `HasSurface` returns false, or the `DoDraw` IL patch failed (check the log) |
| Surface looks identical for all variants | `SurfaceTint` not overridden, or the technique ignores `Tint` (`Brine` does) |
| Tile reaction never fires | Reaction `from` doesn't match the current internal liquid, a more general reaction earlier in the list matched first, or it is simply waiting for a random tile update |
| Modded tile reaction throws or never matches | Used the `int[]` overload with `ModContent.TileType` in `Load()`; use the predicate overload |
| Item reaction does nothing | Stack smaller than `Amount`; `From` not set on the reaction; body holds less than `Spent`; item centre not below the surface; running on a client |
| Internal liquids shift after editing the class | Order is saved by name and remapped, but gameplay logic that compares `Index` (such as `>= AquaFortis.Index`) depends on order |
| Clients show wrong variants | Raw `InternalLiquid()` writes instead of `LiquidInternalSystem.Set`, which marks tiles dirty |
| Crash after unloading or reloading | A texture parameter left bound to a disposed texture; null it after use (see Rendering) |
| Bucket item looks blank early | Baked texture not ready yet; it is created on the main thread after load |
| Bottle doesn't draw from a pocket | Pocket under 32 units, no bottled item mapped for that internal liquid, out of reach, or still on cooldown |

---

## Known caveats

Observations from reading the source, listed so they aren't a surprise. None are documented as bugs.

- **Item reactions in multiplayer.** `PostUpdate` returns early on a multiplayer client and unless `item.playerIndexTheItemIsReservedFor == Main.myPlayer`. The class comment says steps run "on the server, or single player". On a dedicated server `Main.myPlayer` isn't a real player slot, so verify item reactions in a multiplayer test before relying on them there.
- **`AddItemReaction(from, reaction)`** ignores `from`; `reaction.From` decides matching.
- **`ModifyTooltips` in `BucketItem`** removes the "Consumable" tooltip line without checking it exists.
- **`Surface => null!`** overrides in the acid buckets are redundant.
- **Pockets are lost** if released into a space with no room: "whatever finds no room is lost".
- **Brine is water-type**, so acid dissolves it like any water.
- **Mixing needs flow.** Resting pools of different internal liquids placed side by side keep their own identity until liquid moves between them.
- **`BucketLiquidPalette`** is defined in `BucketItem.cs` but buckets use `LiquidPalette` from `Core.Alchemy`.
- **Placeholder art:** pockets render as a pink checkered blob.
