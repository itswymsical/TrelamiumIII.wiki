<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Event System: GameEvent Reference</h1>
<p><code>GameEvent</code> is <strong>one wide struct</strong> rather than a type per event. A listener can be handed any event and decide whether it cares. The trade-off is that most fields are empty for most events, so <strong>always check <code>Type</code> before reading a field</strong>.</p>
<h2>GameEventType</h2>
<pre><code class="language-csharp">TileBreak, TilePlace, TileInteract,
NPCKill, NPCHit, NPCChat,
ItemPickup, ItemCraft, ItemConsume,
BiomeEnter, FishingAttempt, CaughtFish,
TakeDamage, HousingChecked
</code></pre>
<h2>Fields</h2>

Field | Type | Used by
-- | -- | --
Type | GameEventType | All
Player | Player | All (events with no player are never broadcast)
Amount | int | All. Meaning varies, see below.
TileType, TileX, TileY | int? | Tile events, HousingChecked (X/Y only)
ExplosiveType | int? | TileBreak. Set (to 1) when broken by an explosion.
NPCType | int? | NPC events, FishingAttempt (the NPC spawn)
NPC | NPC | NPCChat only
Damage | int? | NPCHit, TakeDamage
DamageClass | DamageClass | NPCKill (defaults to DamageClass.Default)
ItemType | int? | Item events, CaughtFish, FishingAttempt (the item drop)
Item | Item | ItemPickup, ItemCraft, ItemConsume
Context | ItemCreationContext | ItemCraft
Attempt | FishingAttempt | FishingAttempt
seconds | int? | BiomeEnter
RoomId, Issue, IsOccupied, IsManualCheck | various | HousingChecked


<p>See <a href="https://github.com/itswymsical/TrelamiumIII/wiki/Event-System-Housing-Checks">Housing Checks</a> for how these are determined.</p>
<h2>Reading events safely</h2>
<pre><code class="language-csharp">public override bool Matches(in GameEvent evt)
{
    if (evt.Type != GameEventType.TileBreak) return false;   // always check Type first
    return evt.TileType is int t &amp;&amp; t == TileID.Copper;       // nullable fields: pattern-match
}
</code></pre>
<p>Fields are <code>int?</code> where "absent" is meaningful. Use <code>is int x</code> or <code>?? -1</code> rather than <code>.Value</code>.</p></body></html><!--EndFragment-->
</body>
</html># Event System: GameEvent Reference

Back to [Event System](Event-System). Source: `GameEvent.cs`.

`GameEvent` is **one wide struct** rather than a type per event. A listener can be handed any event and decide whether it cares. The trade-off is that most fields are empty for most events, so **always check `Type` before reading a field**.

## GameEventType

```csharp
TileBreak, TilePlace, TileInteract,
NPCKill, NPCHit, NPCChat,
ItemPickup, ItemCraft, ItemConsume,
BiomeEnter, FishingAttempt, CaughtFish,
TakeDamage, HousingChecked
```

## Fields

| Field | Type | Used by |
|---|---|---|
| `Type` | `GameEventType` | All |
| `Player` | `Player` | All (events with no player are never broadcast) |
| `Amount` | `int` | All. Meaning varies, see below. |
| `TileType`, `TileX`, `TileY` | `int?` | Tile events, `HousingChecked` (X/Y only) |
| `ExplosiveType` | `int?` | `TileBreak`. Set (to `1`) when broken by an explosion. |
| `NPCType` | `int?` | NPC events, `FishingAttempt` (the NPC spawn) |
| `NPC` | `NPC` | `NPCChat` only |
| `Damage` | `int?` | `NPCHit`, `TakeDamage` |
| `DamageClass` | `DamageClass` | `NPCKill` (defaults to `DamageClass.Default`) |
| `ItemType` | `int?` | Item events, `CaughtFish`, `FishingAttempt` (the item drop) |
| `Item` | `Item` | `ItemPickup`, `ItemCraft`, `ItemConsume` |
| `Context` | `ItemCreationContext` | `ItemCraft` |
| `Attempt` | `FishingAttempt` | `FishingAttempt` |
| `seconds` | `int?` | `BiomeEnter` |
| `RoomId`, `Issue`, `IsOccupied`, `IsManualCheck` | various | `HousingChecked` |

## What `Amount` means

| Event | `Amount` |
|---|---|
| `TileBreak`, `TilePlace`, `TileInteract` | `1` |
| `NPCKill`, `NPCChat` | `1` |
| `NPCHit`, `TakeDamage` | The damage dealt or taken |
| `ItemPickup`, `ItemCraft` | The item's stack size |
| `ItemConsume` | `1` |
| `BiomeEnter` | Continuous time in the biome (ticks, see [Behavior Notes](Event-System-Behavior-Notes) |
| `FishingAttempt`, `CaughtFish` | `1` |
| `HousingChecked` | `1` if the room is valid, otherwise `0` |

## Which fields each event fills

| Event | Fields populated |
|---|---|
| `TileBreak` | `TileX`, `TileY`, `TileType`, `ExplosiveType?` |
| `TilePlace` / `TileInteract` | `TileX`, `TileY`, `TileType` |
| `NPCKill` | `NPCType`, `DamageClass` |
| `NPCHit` | `NPCType`, `Damage` |
| `NPCChat` | `NPCType`, `NPC` |
| `TakeDamage` | `Damage` |
| `ItemPickup` / `ItemConsume` | `ItemType`, `Item` |
| `ItemCraft` | `ItemType`, `Item`, `Context` |
| `BiomeEnter` | `seconds` |
| `FishingAttempt` | `Attempt`, `ItemType` (drop), `NPCType` (spawn) |
| `CaughtFish` | `ItemType` |
| `HousingChecked` | `TileX`, `TileY`, `IsOccupied`, `RoomId`, `Issue`, `IsManualCheck` |

## Factory methods

Always construct events through the static factories. They guarantee the right fields are set together.

```csharp
GameEvent.TileBreak(int i, int j, int type, Player player, int? explosiveType = null)
GameEvent.TilePlace(int i, int j, int type, Player player)
GameEvent.TileInteract(int i, int j, int type, Player player)
GameEvent.NPCKill(int npcType, Player player, DamageClass damageClass = null)
GameEvent.NPCHit(int npcType, int damage, Player player)
GameEvent.NPCChat(NPC npc, Player player)
GameEvent.TakeDamage(int damage, Player player)
GameEvent.ItemPickup(Item item, Player player)
GameEvent.ItemCraft(Item item, ItemCreationContext context, Player player)
GameEvent.ItemConsume(Item item, Player player)
GameEvent.BiomeEnter(int timeSpent, Player player)
GameEvent.FishingAttempt(FishingAttempt attempt, ref int itemDrop, ref int npcSpawn,
                         ref AdvancedPopupRequest sonar, ref Vector2 sonarPosition, Player player)
GameEvent.CaughtFish(int itemType, Player player)
GameEvent.HousingChecked(int x, int y, bool isValid, bool isOccupied, Player player,
                         Point? roomId = null, HousingIssue issue = HousingIssue.None,
                         bool isManualCheck = false)
```

## HousingIssue

Why a room failed, at the granularity an NPC would comment on. Ordered roughly in the order a player fixes them.

| Value | Meaning |
|---|---|
| `None` | Room passed every check. |
| `SolidTile` | Check started on a solid block. |
| `TooSmall` | Under vanilla's 60-tile minimum. |
| `NotEnclosed` | Flood fill leaked through a gap or ran past its tile budget. |
| `NeedsDoor` / `NeedsLight` / `NeedsTable` / `NeedsChair` | Missing furniture, reported in that order. |
| `Corrupt` | Too much corruption/crimson inside the room. |
| `NoValidSpot` | Furnished, but nothing scored as a standable spot. |
| `Occupied` | A town NPC already lives here. |

See [Housing Checks](Event-System-Housing-Checks) for how these are determined.

## Reading events safely

```csharp
public override bool Matches(in GameEvent evt)
{
    if (evt.Type != GameEventType.TileBreak) return false;   // always check Type first
    return evt.TileType is int t && t == TileID.Copper;       // nullable fields: pattern-match
}
```

Fields are `int?` where "absent" is meaningful. Use `is int x` or `?? -1` rather than `.Value`.