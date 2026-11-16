> **World NPC system** · [Overview](World-NPC-Overview) · [Behaviors](World-NPC-Behaviors) · [Combat](World-NPC-Combat) · [Terrarians](World-NPC-Terrarians) · [Villagers and Trading](World-NPC-Villagers-and-Trading)

`Villager` is the "wandering World NPC" template: a `TerrarianNPC` that rolls a random look, carries a random weapon, strolls around, chats with its neighbours, and trades. This page covers the template, the trade offer system, the trade UI, and the multiplayer trade protocol. The code is in `_Terrarian.cs` and `Trading/`.

## Contents

- [What a Villager is](#what-a-villager-is)
- [Creating a villager](#creating-a-villager)
- [Villager defaults](#villager-defaults)
- [Spawn-time rolls](#spawn-time-rolls)
- [Trading overview](#trading-overview)
- [TradeOffer reference](#tradeoffer-reference)
- [Stock pools](#stock-pools)
- [The trade UI](#the-trade-ui)
- [Multiplayer trading](#multiplayer-trading)
- [Persistence and sync](#persistence-and-sync)
- [Death](#death)
- [Opting out of trading](#opting-out-of-trading)
- [Recipes](#recipes)
- [Gotchas](#gotchas)

---

## What a Villager is

```
ModNPC → WorldNPC → TerrarianNPC → Villager
```

On top of the Terrarian look, a `Villager`:

- is **killable and wanders off** when unwatched (`CanDespawn => true`);
- **strolls** up to 20 tiles from where it spawned (`WanderRadius => 20`);
- **chats, plays rock-paper-scissors and greets players** (`ChatChance => 300`, vanilla's rate);
- **rolls a weapon** from a pool and fights or flees like any armed `WorldNPC`;
- **rolls its appearance** (gender, clothes, skin, eyes, hair) from palettes you provide;
- **rolls stock and offers** and opens a trade panel from its chat window.

---

## Creating a villager

Derive from `Villager` and supply seven abstract members. Everything else has a default.

| Abstract member | Type | Purpose |
|---|---|---|
| `HairPalette` | `Color[]` | Hair colours to pick from |
| `EyePalette` | `Color[]` | Eye colours |
| `SkinPallete` | `Color[]` | Skin colours. **Spelled `Pallete`** |
| `MaleHairPool` | `int[]` | Hair style ids for male villagers |
| `FemaleHairPool` | `int[]` | Hair style ids for female villagers |
| `MaleNames` | `string[]` | Name pool for male villagers |
| `FemaleNames` | `string[]` | Name pool for female villagers |

```csharp
public class Peddler : Villager
{
    protected override Color[] HairPalette => [new(60, 40, 30), new(200, 170, 90), new(120, 120, 120)];
    protected override Color[] EyePalette  => [Color.SaddleBrown, Color.SteelBlue, Color.SeaGreen];
    protected override Color[] SkinPallete => [new(255, 205, 170), new(224, 172, 130), new(150, 100, 70)];
    protected override int[] MaleHairPool   => [0, 1, 2, 75];
    protected override int[] FemaleHairPool => [5, 9, 18];
    protected override string[] MaleNames   => ["Bram", "Corwin", "Dag"];
    protected override string[] FemaleNames => ["Isla", "Mara", "Tove"];

    protected override List<StockEntry> GetStockPool() =>
    [
        new(() => AddInvItem(ItemID.Wood, 200),
            Trade().For(ItemID.Gel, 20).Grants(ItemID.Wood, 50).WithUses(4)),
        new(() => AddInvItem(ItemID.Torch, 60),
            Trade().ForCoins(Item.buyPrice(silver: 1)).Grants(ItemID.Torch, 10)),
    ];
}
```

(Illustrative. Names come from `SetNPCNameList`, which returns the male or female pool depending on the rolled gender.)

### Virtual members you may override

| Member | Default | Purpose |
|---|---|---|
| `WeaponPool` | wooden and copper/tin broadswords, wooden and copper bows, shuriken, throwing knife | Weapons a villager may roll at spawn. It keeps the one it rolls |
| `GetChat()` | 11 stock lines | Chat text. Override for lines of your own. The defaults include "Trades! Trades! Trades!" and a line about the Guide who will not stop lecturing |
| `GetStockPool()` | empty | What it can trade. See [Stock pools](#stock-pools) |
| `UsesTradingSystem` | `true` | Set false for a plain wanderer with no trade button. See [Opting out](#opting-out-of-trading) |
| `OpenTradeUI()` | `TradeUI.Open(this)` | Override to open something else |
| `WanderRadius`, `ChatChance`, `CanDespawn` | 20, 300, true | Inherited town-AI tuning. See the [Overview](World-NPC-Overview#town-ai) |
| `SetWorldInventory()` | 20 to 79 silver | Carried-but-not-traded items. See [Overview inventory](World-NPC-Overview#inventory) |

---

## Villager defaults

`SetAppearanceDefaults` rolls, in order:

1. **Gender**: a coin flip.
2. **Clothing style**: one of default, shirt, shirt 2, labcoat for the rolled gender (`PlayerClothingStyleID`).
3. **Skin and eye colour** from your palettes.
4. **Hair style** from the gendered pool, **hair colour** from the palette.
5. **Sounds**: `PlayerHit` or `FemaleHit` for hits, `PlayerKilled` for death.

Shirt, undershirt, pants and shoe colours are not rolled; they keep the player defaults unless you set them.

---

## Spawn-time rolls

`SetWorldNPCDefaults` runs these on spawn:

1. A **weapon** is picked from `WeaponPool` and kept (`CombatWeapon` returns it). See [Combat](World-NPC-Combat).
2. If `UsesTradingSystem`, **trades are initialised** and the **trade inventory is set**:
   - the stock pool is indexed (each entry gets a `PoolIndex`);
   - **2 or 3** entries are drawn at random, without replacement (fewer if the pool is smaller); each draw runs the entry's `AddInventory` action and adds its offer to `Trades`;
   - **1 or 2** entries from `SetWorldInventory()` are drawn without replacement (`DrawWithoutReplacement`) to fill carried items that are not traded.

---

## Trading overview

```
Villager.Trades : List<TradeOffer>      what is for sale right now
CarriedInventory : Item[10]             the stock those offers draw from
GetStockPool()  : List<StockEntry>      everything it MIGHT sell
```

- A trade is available when the villager **actually carries the output item** (`InStock`). Stock lives in the 10-slot `CarriedInventory`.
- Chatting shows a **Trade** button whenever the villager has any offers; clicking it opens the trade panel.
- `GetAvailableOffers()` returns offers that are unlocked and in stock. Depleted or condition-gated offers still render in the UI greyed out; this helper excludes them.
- `FindTrade(poolIndex)` returns the current offer drawn from a stock entry, or null.

---

## TradeOffer reference

Built with a fluent API. Obtain one from `Trade()` (in a stock pool) or `AddTrade()` (registers it directly on the villager).

| Method | Description |
|---|---|
| `For(itemId, stack = 1)` / `And(itemId, stack = 1)` | Adds a required input item. Chain several for multiple inputs |
| `ForCoins(copperValue)` | Coin cost in copper-equivalent value. Pair with `Item.buyPrice(platinum, gold, silver, copper)` or `Item.sellPrice(...)` |
| `Grants(itemId, stack = 1)` | The output the player receives |
| `WithUses(uses)` | Limits how many times the offer can run. Default is unlimited |
| `When(Condition)` | Adds a gating `Condition`. All must be met. Chain several |

| Property or method | Description |
|---|---|
| `Inputs`, `Output`, `CoinCost`, `Conditions` | The definition |
| `MaxUses`, `UsesRemaining` | `-1` means unlimited |
| `PoolIndex` | Index into the villager's stock pool; names the offer in packets. -1 if it came from elsewhere |
| `IsUnlocked` | All conditions met **and** `UsesRemaining != 0` |
| `InStock(npc)` | The NPC carries at least `Output.Stack` of the output |
| `PlayerCanAfford(player)` | The player has every input and the coins |
| `AffordableCount(player, limit)` | How many times, up to `limit`, the player can pay |
| `StockCount(npc, limit)` | How many times the NPC's stock and remaining uses allow it |
| `CanExecute(player, npc)` | Unlocked, in stock and affordable |
| `DoTrade(player, npc)` | Executes one trade locally (singleplayer path). False if it cannot |

A trade does three things: **takes stock** from the NPC (`TakeStock`, which also decrements `UsesRemaining`), **takes the player's inputs and coins** (`ConsumeItem`, `BuyItem`) and **gives the output** to the player (`QuickSpawnItem`). `ReturnStock` undoes the first for trades that were reserved but never paid for.

```csharp
Trade()
    .For(ItemID.IronBar, 5)
    .And(ItemID.Lens, 2)
    .ForCoins(Item.buyPrice(gold: 1))
    .Grants(ItemID.Binoculars)
    .WithUses(1)
    .When(Condition.Hardmode)
```

---

## Stock pools

Override `GetStockPool()` to define everything the villager might sell. Each entry is a `StockEntry`:

```csharp
protected readonly record struct StockEntry(Action AddInventory, TradeOffer Offer);
```

- `AddInventory` is what fills the carried stock when the entry is picked (usually `AddInvItem(...)`).
- `Offer` is the matching trade.
- The villager picks 2 or 3 entries at random at spawn. Entries outside the pick simply are not offered by that individual.

A pool may grant the **same output item from two trades**. Persistence copes with this: on load, saved offers are matched back by output item with each stock entry used **once**.

Keep the stock and the offer consistent: the offer only works while the NPC carries what `Grants` hands out, and the NPC has just 10 slots.

---

## The trade UI

`TradeUI` is a static panel patterned after `ChestUI`, hooked into the interface layers by `TradeUISystem` (placed before "Vanilla: Mouse Text").

| Detail | Behaviour |
|---|---|
| Layout | 440 px wide, a header with the villager's name, one 56 px row per offer, a footer with **Close** |
| Row contents | Input slots (items, then coin stacks built from `CoinCost`), a `>>` arrow, the output slot, and a status on the right |
| Status text | `out of stock` when the offer is not unlocked, `uses/maxUses` for a limited offer, otherwise `x<count>` of the output the NPC carries |
| Colours | Normal rows neutral; green on hover when executable; amber on hover when unaffordable; red-tinted when locked or out of stock |
| Click | Buys once. **Holding** repeats, accelerating (starts at 20 ticks, multiplied by 0.7 each repeat, minimum 2) |
| **All** button | Buys as many as stock, uses and the player's means allow |
| Hover | Item tooltips on every slot. Hovering a locked row shows a **Requires:** tooltip with each condition coloured green when met and red when not |
| Closing | Esc, the Close button, walking more than 180 px away, or the villager despawning or being replaced in its slot |

The panel shows at most **8 rows**. There is no scrolling.

`TradeUI.Refresh(villager)` rebuilds the rows when a server sync replaces the offers.

---

## Multiplayer trading

The server owns a villager's offers and stock; each client owns its inventory. So trading is a three-step handshake in `TradeNet`, sent as `MessageType.VillagerTrade` packets:

```
client                                server
  | -- Request(npc, poolIndex, n) -->   |  checks range (<= 400 px), player alive, stock and uses
  |                                     |  takes stock for granted = min(n, available)
  | <-- Grant(npc, poolIndex, g) ------ |  remembers the grant for this player
  | pays for and collects what it can   |
  | -- Return(npc, poolIndex, g - paid)>|  puts unpaid stock back, never more than it was granted
```

- **Singleplayer** trades at once: `DoTrade` repeated up to the count.
- **One request at a time.** A pending request blocks the next, but stops blocking after 120 ticks with no grant.
- The count is capped at 999 per request. The client trims the request to what it can afford before sending.
- The range check is generous (400 px) because the trade UI closes at 180 px and the server's player position lags.
- A `Return` is only accepted against the server's **last grant** to that player, so a client cannot invent stock.
- After a grant, the client mirrors the stock change locally until the server's sync arrives.

> The packet handler that receives `MessageType.VillagerTrade` and calls `TradeNet.Receive` is part of the mod's main class and is not in this package.

---

## Persistence and sync

**Saved** (`Villager.SaveData`): the weapon as an item, and the trades as `{output, uses}` pairs. Inventory is saved by `WorldNPC`. Loading matches each saved trade to a stock-pool entry by output item (each entry once) and restores `UsesRemaining`.

**Synced** (`SendExtraAI` / `ReceiveExtraAI`): the Terrarian appearance data, then the weapon, then the trade state:

1. Whether trading is initialised, and the number of offers.
2. For each offer, its pool index and remaining uses (both offset by one so -1 encodes cheaply).
3. All 10 inventory slots as item type and stack.

On receive, if the set of pool indices differs from what the client holds, the client **rebuilds** its offers from the pool and refreshes the open UI. Offers from outside the pool (index -1) cannot be rebuilt on a client and are left out. This is why offers meant for sale should come from `GetStockPool()`.

---

## Death

`Villager.OnKill` replaces the base behaviour:

- A **12.5% chance** to drop 25 to 50% of the carried inventory.
- Blood dust (100 particles) and randomised head, body and leg velocities for the ragdoll-style gibs on the backing player.
- A red "`<name>` was slain..." broadcast.
- A **tombstone** dropped for the villager's dummy player.

`ModifyDeathMessage` returns false so the vanilla message is suppressed in favour of that one.

---

## Opting out of trading

```csharp
public override bool UsesTradingSystem { get => false; set { } }
```

With trading off, `Trades` is null: no trade button, no stock rolled (`SetWorldInventory()` is not drawn from either), and nothing trade-related is saved or synced. You still get the random look, weapon, strolling and chatter. `UsesTradingSystem` is read once, when the NPC spawns.

---

## Recipes

**A villager who only sells to players who have beaten a boss**

```csharp
new(() => AddInvItem(ItemID.HealingPotion, 20),
    Trade().ForCoins(Item.buyPrice(gold: 2)).Grants(ItemID.HealingPotion, 5).When(Condition.DownedEyeOfCthulhu))
```

**A rare one-time barter**

```csharp
new(() => AddInvItem(ItemID.MagicMirror, 1),
    Trade().For(ItemID.IronBar, 10).And(ItemID.Glass, 5).Grants(ItemID.MagicMirror).WithUses(1))
```

**A villager who never fights**

```csharp
protected override int[] WeaponPool => [ItemID.None];   // CombatWeapon == 0, so it flees threats instead
```

**A different greeting**

```csharp
public override string GetChat() => Main.rand.NextBool()
    ? "Fresh from the road. Interested?"
    : $"Back again, {Main.LocalPlayer.name}?";
```

---

## Gotchas

- **`SkinPallete` is misspelled** in the abstract member. Match it exactly.
- **Stock and offers must agree.** If `AddInventory` fails (inventory full) or never adds the output, the offer shows but cannot run.
- **`AddInvItem` into an existing partial stack clamps to the max stack**; the remainder is lost, not spilled to another slot.
- **Only 8 offers are drawn in the trade panel.** The default roll is 2 or 3, so this only matters for custom code that adds many.
- **Offers added with `AddTrade()` have no pool index** and are not rebuilt on multiplayer clients. Prefer `GetStockPool()`.
- **`UsesTradingSystem` is read in `SetDefaults`.** Override the property to return a fixed value (an override cannot be an auto-property); do not toggle it later.
- **Villager death replaces the base inventory drop.** If you want the base class's full drop, override `OnKill` and call `DropInventory()` yourself.
- **The weapon is rolled on every side and loaded only on the server**; clients take the server's value through `SendExtraAI`.
