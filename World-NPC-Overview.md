> **World NPC system** · [Overview](World-NPC-Overview) · [Behaviors](World-NPC-Behaviors) · [Combat](World-NPC-Combat) · [Terrarians](World-NPC-Terrarians) · [Villagers and Trading](World-NPC-Villagers-and-Trading)

The World NPC system is TrelamiumIII's framework for NPCs that the *world* puts somewhere on purpose: narrative speakers, job providers, cutscene actors, wandering traders, and the occasional one that turns on you. It lives in `TrelamiumIII.Core.NPCs` and is built on tModLoader.

This page is the main guide. It covers the whole core of the system: base classes, lifecycle, town AI, inventory, despawning, persistence, housing, map icons and multiplayer rules. The other pages go deeper on one area each.

## Contents

- [What the system gives you](#what-the-system-gives-you)
- [Page index](#page-index)
- [Source layout](#source-layout)
- [Choosing a base class](#choosing-a-base-class)
- [Quick starts](#quick-starts)
- [WorldNPC reference](#worldnpc-reference)
- [Town AI](#town-ai)
- [Inventory](#inventory)
- [Despawning and persistence](#despawning-and-persistence)
- [Housing](#housing)
- [Map icons and discovery](#map-icons-and-discovery)
- [Multiplayer model](#multiplayer-model)
- [Save data reference](#save-data-reference)
- [Conventions and gotchas](#conventions-and-gotchas)
- [Things worth double-checking](#things-worth-double-checking)
- [What is not in this package](#what-is-not-in-this-package)

---

## What the system gives you

| You want | The system provides |
|---|---|
| An NPC that belongs to a place | An **anchor tile** it returns to, optional reserved **housing**, and a town AI modelled on vanilla `aiStyle 7` |
| An NPC that looks like a player | A **Terrarian model**: a backing `Player` drawn through `Main.PlayerRenderer`, with hair, skin, clothes, armour, dyes and texture outfits |
| Scripted scenes and cutscenes | An **NPCDirector** that runs composable behaviours and pauses the town AI while they play |
| NPCs that fight | Town-AI combat (fight or flee) plus an optional **PuppetCombat** layer that makes weapon swings and projectiles real |
| Traders | A **Villager** template with randomised stock, offers, a trade UI and multiplayer-safe trading |
| Story NPCs that stay put | **Fixtures**: immortal, persistent, optionally hidden on the map until the player finds them |
| Persistence | Anchor, inventory, appearance, weapon and trades saved with the NPC; housing saved with the world |

Everything about *appearance* is kept out of `WorldNPC`, and everything about *fighting* is opt-in. An NPC with its own sprite pays for none of the player-model machinery, and a shopkeeper pays for none of the combat code.

---

## Page index

| Page | Read it when you need to |
|---|---|
| **World NPC Overview** (this page) | Understand the architecture, create an NPC, tune town AI, handle housing, persistence and multiplayer |
| [World NPC Behaviors](World-NPC-Behaviors) | Script an NPC: director, interrupts, sequences, selectors, talking, following, movement helpers |
| [World NPC Combat](World-NPC-Combat) | Give an NPC a weapon, tune fight and flee ranges, or make puppet attacks do damage |
| [World NPC Terrarians](World-NPC-Terrarians) | Dress and pose a player-model NPC, build outfits, put a model on a vanilla NPC, draw map heads |
| [World NPC Villagers and Trading](World-NPC-Villagers-and-Trading) | Build a wandering trader, define stock and offers, understand the trade UI and trade netcode |

---

## Source layout

All code is under `NPCs/` and the `TrelamiumIII.Core.NPCs` namespace tree.

```
NPCs/
├── WorldNPC.cs                  Base class: anchor, director, lifecycle, inventory, persistence
├── WorldNPC.TownAI.cs           Town AI state machine (TownState enum, idle/stroll/chat/greet)
├── WorldNPC.Combat.cs           Threat detection, fight/attack/flee states
├── _Terrarian.cs                Villager: the wandering-NPC template (trading, weapon, chat lines)
├── WorldNPCDiscovery.cs         Per-player "have I met this NPC" tracking for the map
├── WorldNPCMapHeads.cs          Draws NPC heads on the minimap, overlay and fullscreen map
├── WorldNPCPersistenceSystem.cs Removes non-persistent NPCs after a world load
├── ClientSpawnGuard.cs          Helper that kills client-only spawned copies
├── HairDatabase.cs              Hair style id tables and tags (work in progress)
├── Actors/
│   ├── TerrarianNPC.cs          WorldNPC that renders as a player
│   ├── TerrarianModel.cs        The backing Player, equipment slots and draw
│   ├── TerrarianModelComponent.cs / TerrarianModelProfile.cs   Player model for vanilla NPCs
│   ├── PlayerPuppet.cs          Drives the backing player's pose and item animation
│   ├── PlayerInternals.cs       Reflection bindings to private Player.ItemCheck pieces
│   ├── TownPoses.cs             Sitting, rock-paper-scissors and attack poses
│   ├── ActorOutfit.cs           Texture-based clothing (ModType)
│   ├── TerrarianEntryIcon.cs    Bestiary icon that can draw a player model
│   └── WorldNPC.png             Placeholder NPC texture
├── Behaviors/
│   ├── Behavior.cs              IBehavior, BehaviorContext, the Behavior base and fluent vocabulary
│   ├── Composites.cs            Sequence, Loop, Select, decorators and chaining extensions
│   ├── CoreBehaviors.cs         Wait, Do, Until, Idle, Stay, WalkTo, Follow, Teleport, Listen, TownChat
│   ├── Talk.cs                  Talking loop with frames, emotes and invulnerability
│   ├── NPCDirector.cs           Runs one script plus an interrupt stack
│   └── BehaviorMovement.cs      Walking, jumping, doors, floor tracing
├── Combat/
│   ├── CombatStyle.cs           CombatStyle presets and the Threats danger test
│   ├── CombatBehaviors.cs       Fight.* behaviours, UseItem, AttackTarget
│   ├── PuppetCombat.cs          Real damage for puppet swings and shots
│   ├── PuppetProjectile.cs      Attributes projectiles to the NPC that fired them
│   └── PuppetDebug.cs           Hitbox overlay
├── Housing/
│   ├── NPCHome.cs               One reserved place
│   └── WorldNPCHousing.cs       The ModSystem that reserves, spawns and enforces homes
└── Trading/
    ├── TradeOffer.cs            Offer definition and execution
    ├── TradeNet.cs              Multiplayer trade protocol
    ├── TradeUI.cs               The trade panel
    └── TradeUISystem.cs         Hooks the panel into the interface layers
```

### Class hierarchy

```
ModNPC
└── WorldNPC                      placement, director, town AI, inventory, persistence
    └── TerrarianNPC              + player-model rendering, appearance, equipment, puppet
        └── Villager              + wandering template: random look, weapon, trading, chat lines
```

Separate from that chain:

```
NPCComponent (a GlobalNPC wrapper from TrelamiumIII.Core.Components.NPCs)
├── NPCDirector                   runs behaviours on ANY npc, vanilla or modded
└── TerrarianModelComponent       draws a player model on a vanilla npc
```

---

## Choosing a base class

| If the NPC... | Derive from | Notes |
|---|---|---|
| Has its own sprite sheet | `WorldNPC` | Name a `MapHeadTexture`, override `BeginAttack` if it should fight |
| Should look like a Terrarian | `TerrarianNPC` | Implement `SetAppearanceDefaults`; no sprite needed |
| Is a random wandering trader | `Villager` | Supply palettes, hair pools, name lists and a stock pool |
| Is a vanilla NPC that needs a Terrarian look | `TerrarianModelProfile` | One profile per NPC type, no subclass |
| Is any NPC that needs scripting | `NPCDirector` via `TryEnable` | Works on vanilla and modded NPCs alike |

---

## Quick starts

> These snippets are illustrative. They use only members that exist in the source, but they are not taken from it, so adapt names and values to your mod.

### A story fixture (stands still, cannot die, hidden on the map until met)

```csharp
public class Archivist : TerrarianNPC
{
    public override bool CanDespawn => false;          // fixture: immortal, persistent
    public override bool HiddenOnMapUntilMet => true;  // appears on the map once the player is within 25 tiles

    protected override void SetAppearanceDefaults()
    {
        Male = true;
        ClothingStyle = (int)PlayerClothingStyleID.MaleLabcoat;
        HairType = HairstyleID.Default;
        HairColor = new Color(90, 60, 40);
        SkinColor = new Color(255, 205, 170);
        EyeColor = Color.SaddleBrown;
        SetHeadSlot(ItemID.TopHat);
    }

    protected override void SetWorldNPCDefaults()
    {
        NPC.lifeMax = 250;
    }

    public override string GetChat() => "You came all this way. Sit down.";
}
```

Reserve a place for it from worldgen so it spawns and anchors there:

```csharp
WorldNPCHousing.Reserve<Archivist>(new Rectangle(x, y, 12, 8));   // anchor defaults to bottom-centre, one row up
```

### An NPC that follows a routine

```csharp
protected override IBehavior? BuildScript() => Behavior.Sequence(
    Behavior.Idle(300).WithEmotes(120),
    Behavior.WalkTo(AnchorTile.ToWorldCoordinates() + new Vector2(96f, 0f)),
    Behavior.Wait(60),
    Behavior.WalkTo(AnchorTile.ToWorldCoordinates()));
```

When the sequence finishes, `WorldNPC` rebuilds the script and plays it again. See [Behaviors](World-NPC-Behaviors).

### A wandering trader

```csharp
public class Peddler : Villager
{
    protected override Color[] HairPalette => [new(60, 40, 30), new(200, 170, 90)];
    protected override Color[] EyePalette => [Color.SaddleBrown, Color.SteelBlue];
    protected override Color[] SkinPallete => [new(255, 205, 170), new(180, 120, 90)];   // note the spelling
    protected override int[] MaleHairPool => [0, 1, 2];
    protected override int[] FemaleHairPool => [5, 9, 18];
    protected override string[] MaleNames => ["Bram", "Corwin"];
    protected override string[] FemaleNames => ["Isla", "Mara"];

    protected override List<StockEntry> GetStockPool() =>
    [
        new(() => AddInvItem(ItemID.Wood, 200),
            Trade().For(ItemID.Gel, 20).Grants(ItemID.Wood, 50).WithUses(4)),
        new(() => AddInvItem(ItemID.Torch, 60),
            Trade().ForCoins(Item.buyPrice(silver: 1)).Grants(ItemID.Torch, 10)),
    ];
}
```

See [Villagers and Trading](World-NPC-Villagers-and-Trading).

### Rooting a vanilla NPC mid-scene

```csharp
if (guide.TryEnable(out NPCDirector director))
    director.Interrupt(guide, Behavior.Talk(ctx => sceneIsRunning).FacingNearestPlayer());
```

The script underneath, if any, resumes when the interrupt ends.

---

## WorldNPC reference

`WorldNPC` is an abstract partial class (`WorldNPC.cs`, `WorldNPC.TownAI.cs`, `WorldNPC.Combat.cs`). What it provides is **placement and AI**. It holds an anchor it belongs to and returns to, carries an inventory, saves itself, and runs a town AI. It says nothing about how the NPC looks.

### Placement

| Member | Description |
|---|---|
| `AnchorTile` | The tile this NPC belongs to (`Point`, read-only from outside). Kept separate from vanilla's `NPC.homeTileX`, which stays `-1` so vanilla housing never claims the NPC |
| `DistanceFromAnchor` | Pixel distance from the NPC's centre to the anchor |
| `IsAtAnchor` | True within 2 tiles horizontally and 4 tiles vertically |
| `SetAnchorTile(Point)` / `SetAnchorTile(Vector2)` | Moves the anchor (a world position is converted to tiles) |
| `Home` / `HasHome` | The reserved `NPCHome` for this NPC type, if the world has one. See [Housing](#housing) |
| `WorldNPC.Spawn<T>(Vector2)` | Static helper: spawns an NPC at a world position and anchors it there. Returns `null` if no slot is free |

**Anchoring happens in `OnSpawn`, not `SetDefaults`.** `NPC.NewNPC` calls `SetDefaults` before it assigns a position, so the centre is still (0,0) there. Anchoring at (0,0) would send every world NPC walking toward the left edge of the world. `OnSpawn` uses the home's anchor if there is one, otherwise the spawn position. `LoadData` runs afterwards, so a saved anchor always wins.

### Script and director

| Member | Default | Description |
|---|---|---|
| `Director` | attached lazily | The `NPCDirector` for this NPC. Null only if `UsesDirector` is false |
| `UsesDirector` | `true` | Set false to skip attaching a director |
| `BuildScript()` | `null` | Behaviour played in place of the town AI. Rebuilt whenever it finishes. Null leaves the NPC to the town AI |
| `AnchorReturnDistance` | `200f` px | How far the NPC may drift before the script is prefixed with a walk back to the anchor |
| `AutoResumeScript` | `true` | Set false to leave the director alone once its script ends |
| `Interrupt(IBehavior)` | | Plays a behaviour on top of the script; the script resumes underneath |
| `Play(IBehavior)` | | Replaces the running script outright |
| `IsChatting` | | True while any player has this NPC's chat window open |

While a script runs and a chat window opens, the NPC plays `Behavior.Listen()` instead, and the script restarts after the chat. While a behaviour is running, the director vetoes `PreAI`, so the town AI is paused rather than fighting the script.

### Identity and flags

| Member | Default | Description |
|---|---|---|
| `MapHeadTexture` | `null` | Map icon path. Null falls back to the NPC's own head sprite, or to the player-model head for a `TerrarianNPC` |
| `HiddenOnMapUntilMet` | `false` | Hides the map icon until the local player has been near this NPC once in this world |
| `CanDespawn` | `true` | False makes a **fixture**: never wanders off, immortal, ignores hostile damage |
| `Persistent` | `!CanDespawn` | Whether the NPC survives a world reload. See [Despawning and persistence](#despawning-and-persistence) |
| `HasActiveJob` | `false` | Set while this NPC has handed out work. Keeps a provider alive and persistent while the job is open |
| `timeAlive` | | Public tick counter used for despawn bookkeeping |

### Lifecycle

| Hook | What the base class does |
|---|---|
| `SetStaticDefaults` | Sets `ActsLikeTownNPC`, `NoTownNPCHappiness` and `DoesntDespawnToInactivityAndCountsNPCSlots` for the type |
| `SetDefaults` | Creates the inventory; sets `townNPC`, homeless, friendly, home tile -1, `gfxOffY = -2`, size 20x42, no damage or defense, `lifeMax = 200`, `knockBackResist = 0.5`, `aiStyle = Passive`, `npcSlots = 0`; fixtures get `immortal` and `dontTakeDamageFromHostiles`; then calls `SetWorldNPCDefaults()` |
| `SetWorldNPCDefaults()` | **Your hook.** Stats, sounds and flags |
| `OnSpawn` | Sets the anchor (see above) |
| `PostAI` | Re-asserts homeless and home tile -1, ticks despawn, resumes the script, records the town AI state for `HitEffect` |
| `PreAI` | Runs the town AI and returns false (skips vanilla), unless `UsesTownAI` is false |
| `OnKill` | Drops the carried inventory |

The `aiStyle` is set to `Passive` because `CanTalk` and `CanBeTalkedTo` require `aiStyle 7`; `PreAI` runs the town AI in its place.

**Housing prevention.** `CheckConditions` and `CanGoToStatue` return false, so a world NPC never takes vanilla housing, even its own reserved home. The home is expressed through the anchor instead.

**Death message.** The base class broadcasts "`<name>` was slain..." in red and suppresses the vanilla message. `Villager` overrides this and announces the death from `OnKill` instead.

---

## Town AI

The town AI is a state machine on `NPC.ai[]`, modelled on vanilla's `aiStyle 7`. Values shared with vanilla mean the same thing, so a vanilla town NPC that starts a chat with a world NPC writes a state this AI understands.

### States (`TownState`, stored in `ai[0]`)

| State | Value | `ai[1]` | `ai[2]` | `ai[3]` | Meaning |
|---|---|---|---|---|---|
| `Idle` | 0 | ticks until next stroll | | | Standing |
| `Walk` | 1 | ticks before giving up | | target world X (0 means pick a stroll) | Walking somewhere |
| `ChatLead` | 3 | ticks left | partner NPC | | Started a chat |
| `ChatListen` | 4 | ticks left | partner NPC | | Answering a chat |
| `Greet` | 7 | ticks left | player | | Facing a nearby player (vanilla 6, 18 and 19 run the same way) |
| `GameLead` | 16 | ticks left | partner NPC | | Started rock-paper-scissors |
| `GameListen` | 17 | ticks left | partner NPC | | Answering rock-paper-scissors |
| `Fight` | 40 | ticks until next attack | target NPC | anchor world X (leash centre) | Closing on a threat |
| `Attack` | 41 | ticks left | target NPC | anchor world X | One weapon use |
| `Flee` | 42 | | threat NPC | | Running from a threat |

Any other value is treated as "stand for 60 to 119 ticks".

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Walk: stand timer ends
    Walk --> Idle: arrived, stuck or timed out
    Idle --> ChatLead: 1 in ChatChance
    Idle --> GameLead: 1 in ChatChance x 6
    Idle --> Greet: 1 in ChatChance x 4
    ChatLead --> Idle: timer ends or partner leaves
    GameLead --> Idle: timer ends or partner leaves
    Greet --> Idle: timer ends or player leaves
    Idle --> Fight: armed and threat in range
    Idle --> Flee: unarmed, can die, threat in range
    Fight --> Attack: in strike range and cooldown over
    Attack --> Fight: animation done, cooldown starts
    Fight --> Idle: no target for 60 ticks
    Flee --> Idle: no threat for 60 ticks
```

### Tuning properties

| Property | Default | Description |
|---|---|---|
| `UsesTownAI` | `true` | False leaves the NPC to its vanilla `aiStyle` and `ModNPC.AI` |
| `WanderRadius` | `0` | Tiles a stroll may end from the anchor. **0 holds the anchor**, walking back when knocked more than two tiles off it. `Villager` uses 20 |
| `WanderBounds` | `Home?.Area` | Tile rectangle strolls stay inside |
| `CanUseDoors` | `false` | Whether strolls may lead through closed doors, asked before each stroll |
| `WalkSpeed` | `1.7f` | Stroll speed in pixels per tick |
| `ChatChance` | `0` | One in this many idle ticks starts a chat with a nearby NPC. Rock-paper-scissors is six times rarer, greeting a player four times. 0 never does any. Vanilla town NPCs use 300, and so does `Villager` |

### Idle and strolling

- An idle NPC stands for 180 to 600 ticks when `WanderRadius > 0`, or 60 ticks when it is 0.
- While idle with a wander radius, there is a one in three chance it turns around partway through the stand.
- A stroll traces the floor reachable on foot from the anchor (`BehaviorMovement.TraceFloor`): up to `WanderRadius` tiles out, inside `WanderBounds`, one row of height change per column, ending at walls, drops and (unless `CanUseDoors`) closed doors.
- If the NPC is outside that span it walks back into it; otherwise it picks a column at least 3 tiles away.
- A walk gives up after 600 ticks, or after 60 ticks without moving. If it is then further than `AnchorReturnDistance` from the anchor and **nobody is watching**, it teleports to the anchor.
- It opens doors in its way and closes them once it is more than two tiles past.

### Chatting, games and greeting

Only runs when `ChatChance > 0`, the NPC `CanTalk` and is not in water.

- **Chat:** picks a free, grounded NPC 20 to 100 px away in line of sight, puts it in `ChatListen`, and both face each other for 420 to 1260 ticks, trading emote bubbles. Ends early if the partner moves more than 200 px away.
- **Rock-paper-scissors:** same pairing rules (pets are excluded). A match is a 420-tick cycle with three rounds revealed at ticks 40, 100 and 160. On the last round, anyone with two wins shows the winning hand. A Terrarian actor raises its arm in time with the rounds (see [Terrarians](World-NPC-Terrarians)).
- **Greet:** faces a player who can be talked to within 150 px in line of sight, for up to 220 ticks.

### Talking to a player

When a player opens the chat window (`TownChat.Talker`), the NPC drops whatever it was doing, ends any chat with a partner, stands for 300 ticks, stops moving and faces the player. No threat checks run while it is being talked to.

### Flinch fix

Vanilla's `StrikeNPC` puts any `aiStyle 7` town NPC into a walk when hit, before calling `HitEffect`. `WorldNPC.HitEffect` restores the state recorded at the end of the previous tick. A chat still breaks off as in vanilla; any other state, or one the director paused, is kept.

### Combat in the town AI

Armed NPCs fight threats, unarmed ones that can die run from them. Covered in full on the [Combat](World-NPC-Combat) page.

---

## Inventory

Every `WorldNPC` carries `CarriedInventory`, 10 slots (`CarriedInventorySize`). It is the pool trading draws from, it is saved with the NPC, and it is dropped on death.

| Member | Description |
|---|---|
| `AddInvItem(itemId, stack = 1)` | Stacks into an existing entry where possible, otherwise takes the first empty slot. Returns false when full |
| `TakeCarriedItem(itemId, amount = 1)` | Removes up to `amount` from the first matching slot and returns how many went |
| `HasCarriedItem(itemId, amount = 1)` | True if the total across slots is at least `amount` |
| `GetCarriedItemCount(itemId)` | Total stack across every slot |
| `DropInventory(percentage = 100)` | Drops a percentage of every stack at the NPC's feet |
| `SetWorldInventory()` | Virtual. Returns a list of `Action`s that each add something to the inventory ("carried but not traded away"). Default is one entry: 20 to 79 silver coins |

> `WorldNPC` itself never calls `SetWorldInventory()`. `Villager` does, drawing one or two of its entries when trading is enabled. If you build on `WorldNPC` or `TerrarianNPC` directly, fill the inventory yourself.

`WorldNPC.OnKill` drops 100% of the inventory. `Villager.OnKill` replaces that: a 12.5% chance of dropping 25 to 50% of it.

---

## Despawning and persistence

Two separate mechanisms decide whether an NPC goes away.

### At runtime: wandering off

`TickDespawn` counts `timeAlive` and removes the NPC (`Despawn()`, no loot, no death message, synced from a server) when **all** of these hold:

| Condition | |
|---|---|
| `CanDespawn` is true | Fixtures never wander off |
| `HasActiveJob` is false | An open job keeps the NPC around |
| `HasHome` is false | A homed NPC never despawns |
| Not a multiplayer client | The server decides |
| `timeAlive` has reached 3 minutes | |
| No player's screen (plus the safe range) overlaps the NPC | Nobody is watching |

This timer lives in `PostAI`, deliberately not `PreAI`: an active director vetoes the tick from its own `PreAI`, and tModLoader skips `ModNPC.PreAI` entirely once a global has done so. A timer there would freeze for as long as the NPC was busy.

### On world load: `WorldNPCPersistenceSystem`

tModLoader saves and restores every town NPC, so every `WorldNPC` is written with the world. After load, `WorldNPCPersistenceSystem` removes those with `Persistent == false`, no active job and no home.

### Summary

| `CanDespawn` | `Persistent` | Job or home | Result |
|---|---|---|---|
| false (fixture) | true (default) | any | Never leaves, immortal |
| true (wanderer) | false (default) | none | Wanders off after 3 unwatched minutes; removed on world load |
| true | false | job or home | Stays, and survives reload |
| true | true | none | Survives reload but still wanders off after 3 unwatched minutes |

---

## Housing

`WorldNPCHousing` (a `ModSystem`) reserves places in the world for specific NPC types. A reservation is by **type** alone.

- **Nothing else may be housed in a reserved room**, vanilla or modded, however well it scores. The system hooks `WorldGen.ScoreRoom`: for anyone but the owner it sets `hiScore = -1` and `roomOccupied = true`, which vanilla reads as "This housing is already occupied". Every path that assigns a home goes through that function.
- **The owner never uses vanilla housing.** A `WorldNPC` with a home just anchors to it.
- A homed NPC anchors to `NPCHome.Anchor` when it spawns and never despawns.

### `NPCHome`

| Member | Description |
|---|---|
| `OwnerType` | The NPC type this home belongs to |
| `Area` | Reserved area in tile coordinates |
| `Anchor` | Tile the resident occupies when idle; becomes its `AnchorTile` |
| `SpawnsResident` | If true, the system spawns the owner at the anchor after worldgen and on world load when no NPC of that type is active |
| `Resident` | The active NPC of that type, or null |
| `Contains(x, y)` / `Intersects(rect)` | Spatial tests |

### `WorldNPCHousing` API

| Method | Description |
|---|---|
| `Reserve<T>(Rectangle area, Point? anchor = null, bool spawnsResident = true)` | Reserve from worldgen. Any earlier home for that type is released. The anchor defaults to the horizontal centre, one row above the bottom of the area |
| `Reserve(int npcType, ...)` | Same, by type id |
| `TryReserveRoomAt<T>(int tileX, int tileY, out NPCHome? home, bool spawnsResident = false)` | Runs vanilla room detection from a tile and reserves the room it finds, for a player-built house. Fails if the tile is not inside a valid room or the room is reserved for someone else. The resident stands on the tile the check started from |
| `Release<T>()` / `Release(int)` | Drops a reservation |
| `TryGetHome(int type, out NPCHome?)` | Lookup by NPC type |
| `HomeAt(x, y)` / `HomeIntersecting(rect)` | Lookup by position |
| `IsReservedAgainst(rect, npcType)` | True if the area touches someone else's home |
| `SpawnMissingResidents()` | Spawns the owner of every home that wants one and is not in the world |
| `Homes` | Read-only list of every reservation |

Residents are spawned in `PostWorldGen` and `PostWorldLoad` (not on multiplayer clients). `PostWorldLoad` is used rather than `OnWorldLoad` because tModLoader calls the latter before it has loaded modded NPCs and this system's homes.

Homes save with the world under `npcHomes`, identifying the owner by `Mod:Name` rather than the runtime type id (which shifts when the mod list changes), and sync to clients when they join.

---

## Map icons and discovery

`WorldNPCMapSystem` draws every active `WorldNPC`'s head on the **minimap**, the **overlay map** and the **fullscreen map**. Vanilla cannot do this for world NPCs: its map-head renderer indexes by `Player.whoAmI` (0 to 254), and the backing players sit at index 255 (`Main.maxPlayers`).

- If the NPC defines `MapHeadTexture`, that sprite is drawn.
- Otherwise a Terrarian's head is rendered from its backing player into a per-NPC render target pool, pruned when the NPC goes away.
- Hovering a head on the fullscreen map shows the NPC's name.

### Hiding story NPCs

If `HiddenOnMapUntilMet` is true, `WorldNPCDiscovery` (a `ModPlayer`) hides the icon until the local player has come within **25 tiles** of the NPC or talked to it. It checks every 10 ticks, then the NPC is revealed for good.

- Tracked per player and keyed by the world's unique id plus the NPC's full name, so the same character is "unmet" in a different world.
- Saved in player data under `found`.
- Client side only: only the local player's set is read.
- `Forget(npcType)` clears one NPC for the current world, for dev commands.

---

## Multiplayer model

The general rule is that **transitions are decided on the server (or in singleplayer) and reach clients through `ai[]`** in `SyncNPC`. Each side runs a state's entry once when it first sees it. The town AI runs on every side from `PreAI`.

| Thing | Authority |
|---|---|
| Town AI state changes, chat and greet starts, despawn | Server or singleplayer |
| Threat detection and fight/flee transitions | Server or singleplayer |
| Attack animation | Replayed on every side from the synced `Attack` state |
| Melee hits and projectiles against NPCs | Server (a client never resolves hits against NPCs) |
| Hits against players | Each client hurts only itself |
| Door opening and closing | Server; door state is synced |
| Trade stock and offers | Server owns them; clients ask to reserve stock, then pay and collect |
| Appearance | Rolled on every side, loaded only on the server, so clients take the server's via `SendExtraAI` |
| Housing | Saved with the world; sent to clients on join |
| Map discovery | Client side only |

A multiplayer client that calls `NPC.NewNPC` locally creates a copy the server never syncs. `ClientSpawnGuard.Reject(npc)` is the helper for that case: call it first in `OnSpawn`; it deactivates the client-only copy and returns true.

---

## Save data reference

NPC data is saved per NPC with `SaveData` and `LoadData` (each class calls `base` first).

| Class | Keys |
|---|---|
| `WorldNPC` | `anchorX`, `anchorY`, `job`, `inv` (list of `{slot, item}`) |
| `TerrarianNPC` | `male`, `body`, `hair`, `hairColor`, `skinColor`, `eyeColor`, `shirtColor`, `underShirtColor`, `pantsColor`, `shoeColor`, `armor`, `dyes`, `outfit` (outfit full name) |
| `Villager` | `weapon` (an item), `trades` (list of `{output, uses}`) |
| `WorldNPCHousing` (world data) | `npcHomes` (list of `{owner, x, y, w, h, ax, ay, spawns}`) |
| `WorldNPCDiscovery` (player data) | `found` (list of `worldId/Mod/NPCName`) |

An outfit that has since been removed from the mod leaves whatever `SetAppearanceDefaults` chose. Saved trades are matched back to the stock pool by output item, each stock entry used once.

---

## Conventions and gotchas

- **Override the right hook.** `WorldNPC.SetDefaults` is "sealed in spirit": override `SetWorldNPCDefaults`. In `TerrarianNPC`, `SetDefaults` is genuinely sealed; override `SetAppearanceDefaults` (runs first, on a puppet that already exists) and `SetWorldNPCDefaults`.
- **Call `base.SetStaticDefaults()`** if you override it, or the type loses its town-NPC sets.
- **Draw hooks are sealed on `TerrarianNPC`.** Use `PreparePlayerRender`, `FinalizePlayerRender` and `PostDrawActor` instead of `PreDraw`/`PostDraw`.
- **Fixtures are invulnerable by design.** `CanDespawn => false` also makes the NPC immortal and persistent, and stops it fleeing.
- **A homed NPC cannot be housed by vanilla.** That is the point, but it also means players cannot move it.
- **Scripts that never finish** (like `Stay` or an unlimited `Idle`) run forever. That is fine for a standing NPC, but nothing after them in a `Sequence` will play.
- **The director vetoes `PreAI`.** If you need per-tick logic that must run while a behaviour plays, put it in `PostAI`.
- **`AddInvItem` into an existing partial stack clamps to `maxStack`** and does not spill the remainder into another slot.
- **The property is spelled `SkinPallete`** on `Villager`. Match it exactly when overriding.

---

## Things worth double-checking

These are observations from reading the supplied files. They may be handled elsewhere in the full project, so treat them as prompts to verify rather than confirmed bugs.

1. **`AnchorTile` is not part of any `SendExtraAI` in these files.** `OnSpawn` also only runs on a multiplayer client for locally created NPCs, not for server-synced ones. On a client, a synced NPC's `AnchorTile` may therefore be the default (0,0), and `ResumeScript` (which runs in `PostAI` on every side) reads `DistanceFromAnchor`. Worth testing a scripted NPC on a client.
2. **`ClientSpawnGuard.Reject` is not called** from `WorldNPC.OnSpawn` in the supplied files, although its documentation says to call it first in `OnSpawn`.
3. **`PlayerPuppet.WriteNetState` / `ReadNetState` are not called** from `TerrarianNPC.SendExtraAI` in these files, although a comment says the swing reaches clients that way. In the code shown, clients replay attacks from the synced `Attack` state.
4. **Only head, body and leg armour and vanity are synced** to clients (armour slots 0, 1, 2, 10, 11, 12). Accessories and dyes are saved and loaded but not sent, so a client may not see them on a Terrarian.
5. **`Villager.OnKill` does not call `base.OnKill`**, so the 100% inventory drop of `WorldNPC` is replaced by the 12.5% roll. `Villager` also re-declares `GetCarriedItemCount`, hiding the identical base method.
6. **The trade panel shows at most 8 offers** and has no scrolling. Fine with the 2 to 3 offers `Villager` rolls, but a custom pool that rolls more would hide the rest.
7. **`HairDatabase.Feminine` and `Neutral` are empty** and `HairstyleID` is a partial, hand-maintained list (its own comments say so).
8. **`PuppetDebug` refers to a `/wnpc hitbox` command** that is not in this package.

---

## What is not in this package

The code references these, but they are defined elsewhere in the mod:

- `TrelamiumIII.Core.Components.NPCs.NPCComponent` and the `npc.TryEnable<T>()` extension (the director and model component build on them)
- `Dialogue.NarrativeChat` (narrative chat registration for vanilla NPCs)
- `AssetReferences` (the generated asset key for `WorldNPC.png`)
- `TimeConversion.SetTime(...)`
- `PlayerClothingStyleID` (in `TrelamiumIII.Utilities.Extensions`)
- `TrelamiumIII.MessageType.VillagerTrade` and the packet handler that routes it to `TradeNet.Receive`
- `Residues.Bodies.BodyCanvas` (a consumer of `TerrarianModel.DrawInto`)
