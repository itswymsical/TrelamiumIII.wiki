# World NPCs

Four layers, each usable without the ones above it.

```
WorldNPC          placement + town AI.       Sprite like any other NPC.
  TerrarianNPC    + player render, appearance, item posing.
      PuppetCombat    + working attacks. Armed on the first attack.

Behavior / NPCDirector   temporary instructions for any NPC, modded or vanilla.
```

---

## `WorldNPC`

An NPC the world puts somewhere on purpose: narrative speakers, job providers,
cutscene actors, and the occasional one that turns on you.

It gives you an **anchor** it belongs to and returns to, a **carried inventory**,
**world persistence**, and a **town AI** modelled on vanilla's aiStyle 7. It says nothing
about how the NPC looks — a world NPC is a sprite like any other unless a subclass
says otherwise.

```csharp
public class KrakenNPC : WorldNPC, INarrativeSpeaker
{
    public override string Texture => AssetReferences.Content.NPCs.HugeKraken.Kraken.KEY;
    public override bool CanDespawn => false;

    public ChatEncounter GetEncounter(Player player) => ChatEncounter.Play("Kraken.Greeting");
}
```

That's the whole class. No appearance stub, no render opt-out.

| Override | For |
| --- | --- |
| `SetWorldNPCDefaults()` | stats, sounds, flags |
| `WanderRadius` / `WanderBounds` / `CanUseDoors` / `ChatChance` | town AI: how far it strolls from the anchor (0 holds it), the area it stays in (defaults to its home), doors, how sociable it is |
| `CombatWeapon` / `GetCombatStyle()` | the item it fights threats with, and the ranges and cadence it uses (see Town AI) |
| `BuildScript()` | a behaviour played *instead of* the town AI, forever. For test rigs and set pieces; null by default |
| `CanDespawn` | false makes it a fixture, and invulnerable |
| `Persistent` | kept across world reloads — defaults to true for fixtures; the rest are removed after load unless they have an open job or a home |
| `MapHeadTexture` | map icon; required for sprite-based NPCs |
| `HiddenOnMapUntilMet` | keeps the map icon off until the local player has been within 25 tiles of it once in this world (`WorldNPCDiscovery`) |
| `UsesTownAI` | false to leave it to its vanilla aiStyle and `ModNPC.AI` |

`HasActiveJob` keeps a provider around while the work it handed out is still open.
`JobNPC` is gone — it was this class with a different name.

**Anchoring happens in `OnSpawn`, not `SetDefaults`.** `NPC.NewNPC` assigns position
*after* `SetDefaults`, so an anchor taken there is `(0,0)` and every NPC walks toward
the left edge of the world. `LoadData` runs after `OnSpawn`, so saved anchors win.

---

## `TerrarianNPC`

A `WorldNPC` drawn through `Main.PlayerRenderer` off a backing `Player` — hair, skin,
clothing, armour, dyes, and item posing. Set the look in `SetAppearanceDefaults()`.

### Why the puppet exists

The renderer draws whatever that player says it is, but the player never runs
`Player.Update`, so nothing writes the fields the renderer reads:

| Field | Normally written by | Read by |
| --- | --- | --- |
| `itemLocation`, `itemRotation` | `ItemCheck_ApplyUseStyle` / `ApplyHoldStyle` | `PlayerDrawSet.ItemLocation` |
| `compositeFrontArm` / `BackArm` | the same two methods | the arm layers |
| `bodyFrame`, `legFrame` | `PlayerFrame` | the body/leg layers |
| `lastVisualizedSelectedItem` | `ItemCheck_Inner` | `PlayerDrawSet.CopyBasicPlayerFields` |

That last row is the one that bites. `DrawPlayer_27_HeldItem` draws
`drawinfo.heldItem`, which comes from `lastVisualizedSelectedItem` — **not** from
`inventory[selectedItem]`. A puppet that never sets it renders no weapon at all.

`PlayerPuppet.Update()` runs the visual slice of `ItemCheck_Inner` once per tick and
stops there. The owner-only half — tile placement, mining, mana, mounts, cursor aim —
has no meaning for a puppet. `ApplyHoldStyle`, `GetMeleeHitbox`, `EmitUseVisuals` and
`EmitHeldItemLight` are private on `Player`, so `PlayerInternals` binds them once as
open-instance delegates; each binding is optional, and a tModLoader rename degrades to
"animates but doesn't swing" rather than crashing.

```csharp
Puppet.Hold(ItemID.BladeofGrass);   // equip, no animation
Puppet.BeginUse(target.Center);     // use, aimed
Puppet.PresentHeldItem = true;      // stay visibly armed while idle
Puppet.IgnoreLighting = true;       // survives PlayerFrame's reset
```

`PresentHeldItem` exists because players don't visibly carry a weapon until they swing
it — the vanilla layer only draws hold-style-0 items while `itemAnimation` runs.

### Bestiary

`TerrarianNPC.SetBestiary` swaps the entry's icon for `TerrarianEntryIcon`. Vanilla's
`UnlockableNPCEntryIcon` draws a dummy NPC through `DrawNPCDirect`, and for a player-rendered
NPC that restarts the UI batch with the world matrix and renders a puppet that never ran
`Update` - no frames, no armour slots, wrong position.

The icon owns a dummy of the NPC (built on first use) and draws its backing player the way
`UICharacter` does: icon-box position plus `Main.screenPosition`, in the batch the bestiary
opened. `Puppet.Update` runs from the icon's `Update` so `PlayerFrame` fills the frames and the
head/body/legs slots. The figure walks in place while hovered and in the portrait. It reads
`NPCID.Sets.NPCBestiaryDrawOffset` for position, scale, direction and portrait overrides.

Sprite-based `WorldNPC`s keep the vanilla icon. An override of `SetBestiary` on a
`TerrarianNPC` subclass must call `base`.

---

## Town AI

What a world NPC does on its own: idling, strolling, chatting, fighting. It is modelled
on vanilla's aiStyle 7 (`NPC.AI_007_TownEntities`) and lives in `WorldNPC.TownAI.cs` and
`WorldNPC.Combat.cs`.

The NPC keeps `aiStyle = 7`, because vanilla's `CanTalk` and `CanBeTalkedTo` check it. `PreAI`
runs the town AI instead and returns false, so vanilla AI 7 never runs.

**State is `ai[]`, like vanilla.** `ai[0]` is a `TownState`, and the meaning of `ai[1..3]` is
documented on each value. States that vanilla also has use vanilla's numbers: 0 idle, 1 walk,
3/4 chat, 7 greet, 16/17 rock-paper-scissors. A vanilla town NPC that picks a world NPC as
its chat partner therefore writes a state this AI already runs. Fight (40), Attack (41) and
Flee (42) are ours.

**Multiplayer works the way vanilla's does.** The server (or singleplayer) makes every
transition through `SetState`, which writes `ai[]` and sets `netUpdate`. Every side runs the
current state from those synced numbers. When a side first sees a new `ai[0]`, it runs that
state's entry. That is how a client starts the same weapon use as the server: the entry of
`Attack` calls `BeginAttack`. Hits and projectiles still resolve on the server only. Emote
bubbles are raised on the server, which syncs them.

**Fighting.** Each tick the server runs vanilla's danger test (`Threats`): hostile, deals
contact damage, chaseable, in line of sight. When a threat is within
`GetCombatStyle().DetectRange`, an NPC with a `CombatWeapon` fights it. It closes to
`PreferredRange`, backs off inside `RetreatRange`, and uses the weapon when it is within
`StrikeRange` and its cooldown has run out. It walks no further than `LeashRange` from its
anchor and ignores threats out of reach from there. When no threats are left, it returns to
idle and strolls home. An unarmed NPC that can die runs away instead.

Vanilla's `StrikeNPC` puts any hit aiStyle-7 town NPC into a walk (its flinch).
`WorldNPC.HitEffect` undoes that unless the NPC was chatting, so a hit never knocks it out of
a fight or out of a state the director has paused.

`CombatStyle.For(item)` picks a melee, thrown or ranged preset from the item; override
`GetCombatStyle()` to tune it, e.g. `CombatStyle.Melee with { DetectRange = 160f }`.
`TerrarianNPC` uses the weapon through its puppet and arms it as an ally on the first
attack. Sprite NPCs have no `BeginAttack`, so they never fight.

| NPC | Weapon | Notes |
| --- | --- | --- |
| Villagers | rolled from `WeaponPool` per biome: swords, bows, throwables | saved, and synced with `SendExtraAI` |
| Silvian | Sickle | melee; detects at 160 px, leash 200 |
| Argie | `SporeSprayer` | three spore-mist puffs per use (`SporeMist`, drawn on `GlowSporeField`); keeps close range and backs off |

---

## Behaviours

`IBehavior` is three methods and a state. Everything is reachable from `Behavior.`,
and the extensions chain off whatever those return.

```csharp
director.Play(npc, Behavior.Sequence(
    Behavior.WalkTo(doorway),
    Behavior.Wait(30),
    Behavior.Talk("Guide.Intro"),
    Behavior.Stay(home)).FacingNearestPlayer());
```

**Leaves** — `Wait` · `Do` · `Until` · `Idle` · `Stay` · `WalkTo` · `Follow` ·
`FacePlayer` · `Teleport` · `Talk`

**Composites** — `Sequence` · `Loop` · `Select`

**Chained** — `.For(ticks)` · `.While(pred)` · `.FacingNearestPlayer()` · `.Then(next)`
· `.Repeat(n)` · `.Forever()`

`Select` re-checks its branches every tick and cuts the running one short when a
higher-priority condition becomes true — that's what makes an NPC react rather than
finish what it started. It's the usual shape for a `BuildScript` test rig:

```csharp
protected override IBehavior BuildScript() => Behavior.Select()
    .When(ctx => ctx.NearestHostile(320f) != null, () => Fight.With(ItemID.BladeofGrass))
    .Otherwise(() => Behavior.Stay(AnchorTile));
```

### The director

Two things you can hand it. A **script** is what the NPC normally does (`Play`). An
**interrupt** plays on top and the script resumes underneath when it ends
(`Interrupt`) — that's how a conversation or a cutscene beat gets in without the
caller having to remember and restore what was running. `NarrativeChat` uses exactly
this to root a speaker mid-sentence.

It works on any NPC, modded or vanilla: `npc.TryEnable<NPCDirector>(out var director)`.

While a behaviour runs, the NPC's own AI is paused: the director's `PreAI` vetoes it.
On a `WorldNPC` the town AI's `ai[]` is left untouched (`PinTownIdle` skips world NPCs),
so the NPC picks up the stroll, chat or fight it was in once the behaviour ends. There is
no blend mode and no vanilla-AI lever — overriding vanilla boss AI was cut as out of scope.

A `WorldNPC` with a `BuildScript` replays it whenever the director falls idle, walking
home first if it has drifted past `AnchorReturnDistance`.

---

## Combat

The puppet routes use animations through `PuppetCombat` only once something arms it:
the town AI's first attack, or a script doing it explicitly.

```csharp
Puppet.ArmWith(PuppetAllegiance.Ally);   // or Enemy
```

For scripted fights (test rigs, cutscenes), the behaviours live on `Fight` rather than
`Behavior`:

```csharp
Fight.Equip(itemType)
Fight.Use(itemType, aim)
Fight.With(weapon, range)                 // against hostile NPCs
Fight.WithAgainstPlayers(weapon, range)   // against players
```

### Shooting

`PuppetCombat.Shoot` is a trimmed `Player.ItemCheck_Shoot`: same ammo pick, speed
scaling, muzzle origin (`RotatedRelativePoint(MountedCenter)`), and the same hook order
— `CanShoot` → `ModifyShootStats` → `Shoot`, with a mod's own `Shoot` returning false
meaning it spawned things itself. Going through the hooks is what makes modded weapons
behave; a bare `NewProjectile` skips every one of them.

Vanilla's version can't be called directly — it early-returns for any player that isn't
`Main.myPlayer`, and reads the cursor for aim.

**Aim rotation.** For `useStyle` `Shoot` (5) and `RaiseLamp` (13), `ApplyUseStyle` does
not compute a rotation — it *reads* `Player.itemRotation`, which `ItemCheck_Shoot`
normally sets from the shot vector. Skip that and every staff and gun points straight
ahead regardless of the target. Set at `BeginUse`, so even the first frame is right.

**Ammo.** `SetAmmo` loads slot 54. `AutoSupplyAmmo` stocks a basic round for the ammo
class when the slots are empty; `InfiniteAmmo` picks without consuming, since an NPC
has no way to restock. Both on by default.

### Projectile ownership

`Projectile.owner` is a player index and always will be — hundreds of vanilla AIs index
`Main.player[owner]` with it. Attribution lives on `PuppetProjectile`: which NPC fired
it, its allegiance, and the `npcProj` / `friendly` / `hostile` flags that follow.

Ownership is captured for everything created inside the firing scope, not just the
first projectile, and inherited down spawn chains. Weapons whose projectile replaces
the item sprite (`noUseGraphic` — spears, flails, yoyos) animate but don't auto-fire,
because those projectiles position themselves from `Main.player[owner]`. They need
`OnUse`. Channelled weapons are the same open problem.

---

## Housing

A **home** is a place reserved for one NPC *type*. The reservation is the whole rule:
nothing else may be housed there, vanilla or modded, however well the room scores,
and the owner needs no furniture check to live in it.

```csharp
// Worldgen: a structure, placed by anchor, becomes a home in one chain.
Structures.Place("Assets/Structures/ArgiesLab", floorPoint, StructureAnchor.BottomCenter)
    .ReserveFor<ArgieNPC>();

// Runtime: a player-built house, from any tile inside it.
WorldNPCHousing.TryReserveRoomAt<Silvian>(tileX, tileY, out NPCHome home);
```

`WorldNPCHousing` keeps the registry, saves it with the world and syncs it to clients.
`Reserve<T>` takes any tile rectangle and an optional anchor - the tile the resident
stands on - defaulting to the row above the bottom-centre, which for a structure is
usually its floor. `TryReserveRoomAt<T>` runs vanilla's own room detection first, so a
"valid housing" reservation is exactly what the housing query would have accepted.

### How the denial works

This tModLoader has no `GlobalNPC.CheckConditions`; the per-type `ModNPC` hook only
ever asks the NPC being housed. Every path that assigns a home - the housing query,
the housing menu, automatic move-in, `QuickFindHome` - runs through
`WorldGen.ScoreRoom`, so that is what's detoured. When the tested room overlaps a home
owned by a different type the score is forced to -1 with `roomOccupied` set, which the
housing UI reports as "already occupied" and `EventSystem`'s probe reports as
`HousingIssue.Occupied`.

### What the owner does with it

A `WorldNPC` whose type has a home anchors to `NPCHome.Anchor` in `OnSpawn` and never
despawns. It still returns `false` from `CheckConditions` and stays homeless in
vanilla's eyes - the home is expressed through the anchor and the script, not
through `homeTileX`. After worldgen and on world load the system spawns the owner at
the anchor if none is active (`SpawnsResident`, on by default; off for
`TryReserveRoomAt`, where the NPC is presumably already standing there).

---

## Structures

`Structures` wraps StructureHelper so a placement is stated by where a chosen point of
the structure should land, not by its top-left.

```csharp
Structures.Place(path, target, StructureAnchor.BottomCenter);   // stand it on a floor
Structures.Place(path, target, StructureAnchor.Tile(12, 30));   // put this doorway here
Structures.TryPlace(path, target, anchor, out PlacedStructure placed); // refuses at the world edge
```

`StructureAnchor` is either a fraction of the size (`Fraction(0.5f, 1f)`, with the
nine named corners and edges) or an absolute tile inside the structure. `Place`
returns a `PlacedStructure` with the footprint (`Area`), a `Tile(...)` lookup for
points inside it, and `ReserveFor<T>()` to make it a home. Paths are mod-relative
without the extension: `"Assets/Structures/ArgiesLab"`.

---

## Multiplayer

Damage authority follows vanilla's split: hits on NPCs resolve on the server, hits on a
player resolve on that player's own client.

The town AI is synced through `ai[]` (see Town AI). Behaviour trees are *not* synced:
they tick wherever NPC AI ticks, and position sync overwrites any divergence.
`PlayerPuppet.WriteNetState` exists, but nothing sends it yet. Villager appearance is
rolled separately on each side and is not synced either; only the weapon is.

## Ordering notes

`GlobalNPC.PreAI` runs **before** `ModNPC.PreAI`, and a global returning false skips
the ModNPC hook entirely — which is why the despawn timer lives in `PostAI`. A timer in
`PreAI` freezes for as long as the NPC is busy.

## Playtesting

`TestTerrarian` (`Content/NPCs/Testing/`) never spawns naturally, never despawns and
never persists.

```
/wnpc spawn            spawn one beside you
/wnpc mode <name>      set every subject's mode
/wnpc list             list modes
/wnpc anchor           re-anchor where they stand
/wnpc clear            remove them
/wnpc hitbox           toggle the hitbox overlay
```

Each mode isolates one failure: `Armed` (idle held-item render) · `Swing` (use-style
pose, arm compositing) · `Cast` (projectile origin and aim rotation) · `Fight`
(approach, strike range, disengage) · `Hostile` / `HostileRanged` (hitboxes landing on
a player, ammo, ownership, retreat) · `Follow` (ledge and gap jumps) · `Talk` ·
`GoHome`. The hostile modes flip the subject off `friendly` and `immortal` so a fight
has two sides.

`/wnpc hitbox` draws blue for the NPC, red for the melee swing rectangle vanilla built
that frame, orange for a projectile it owns. The swing box is recorded even for a
harmless swing — "dealt no damage" and "had no hitbox" look identical otherwise.
