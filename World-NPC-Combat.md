> **World NPC system** · [Overview](World-NPC-Overview) · [Behaviors](World-NPC-Behaviors) · [Combat](World-NPC-Combat) · [Terrarians](World-NPC-Terrarians) · [Villagers and Trading](World-NPC-Villagers-and-Trading)

Combat in the World NPC system has **two independent layers**, and most NPCs use neither:

1. **Town-AI combat** (`WorldNPC.Combat.cs`, `Combat/CombatStyle.cs`). Built into every `WorldNPC`. An armed NPC fights threats; an unarmed one that can die runs from them. It is driven by `CombatWeapon`.
2. **Scripted and puppet combat** (`Combat/CombatBehaviors.cs`, `PuppetCombat.cs`, `PuppetProjectile.cs`). Opt-in. `Fight.*` behaviors for scripts, and `PuppetCombat` which makes a Terrarian's swings and shots do real damage.

Fighting is something you reach for, not something the framework assumes. Most world NPCs talk, hand out work and stand somewhere.

## Contents

- [Layer 1: town-AI combat](#layer-1-town-ai-combat)
- [Combat styles](#combat-styles)
- [Threat detection](#threat-detection)
- [Fight, attack and flee in detail](#fight-attack-and-flee-in-detail)
- [Layer 2: puppet combat](#layer-2-puppet-combat)
- [PuppetCombat reference](#puppetcombat-reference)
- [Projectile attribution](#projectile-attribution)
- [Fight behaviors](#fight-behaviors)
- [Debugging hitboxes](#debugging-hitboxes)
- [Recipes](#recipes)
- [Multiplayer authority](#multiplayer-authority)
- [Gotchas](#gotchas)

---

## Layer 1: town-AI combat

Threats are found with vanilla's danger test. An armed NPC closes to its preferred range and uses `CombatWeapon` on a cooldown. An unarmed one that can die runs away.

| Member | Default | Description |
|---|---|---|
| `CombatWeapon` | `0` (unarmed) | Item type used against threats. `Villager` rolls one from its `WeaponPool` at spawn |
| `FleesThreats` | `CanDespawn` | Whether an **unarmed** NPC runs from threats. Fixtures do not flee |
| `FleeRange` | `200f` | How close a threat must come before an unarmed NPC runs (vanilla's danger range) |
| `CombatSpeed` | `2f` | Walking speed while fighting (`BehaviorMovement.DefaultWalkSpeed`) |
| `GetCombatStyle()` | `CombatStyle.For(CombatWeapon)` | Ranges and cadence. Override for a bespoke feel |
| `BeginAttack(Vector2 aimAt)` | returns false | Starts one use of the weapon on every side. **Returns false for a plain `WorldNPC`**, which ends the attack immediately |

`TerrarianNPC` implements `BeginAttack` for you: it arms its puppet as an `Ally` on first use, holds `CombatWeapon` and calls `Puppet.BeginUse(aimAt)`. A sprite-based `WorldNPC` that should fight must override `BeginAttack` itself.

```csharp
public class Sentry : TerrarianNPC
{
    public override bool CanDespawn => false;
    public override int CombatWeapon => ItemID.CopperBow;     // ranged style picked automatically

    protected override void SetAppearanceDefaults() { /* ... */ }
}
```

### Behaviour at a glance

```
Idle ──threat in DetectRange (and inside leash)──▶ Fight
Fight ──in StrikeRange, cooldown over, on the ground──▶ Attack
Attack ──use animation ends──▶ Fight (cooldown starts)
Fight / Flee ──no threat for 60 ticks──▶ Idle

Unarmed, FleesThreats, threat inside FleeRange: Idle ──▶ Flee
```

A chat in progress is ended first (the partner is sent walking away, as vanilla does when danger appears).

---

## Combat styles

`CombatStyle` is a record struct describing distances (pixels) and cadence (ticks) for one weapon.

| Field | Meaning |
|---|---|
| `DetectRange` | How close a threat must be to start a fight |
| `PreferredRange` | Distance the NPC walks to before holding position |
| `StrikeRange` | Distance within which the weapon is used |
| `RetreatRange` | Backs away from targets closer than this. 0 holds ground |
| `Cooldown` | Ticks between uses, after the use animation |
| `CooldownVariance` | Random extra ticks (0 up to but not including this) added to each cooldown |
| `ArcHeight` | Aim is raised by this at `StrikeRange`, scaled by distance, to offset projectile gravity |
| `LeashRange` | Furthest the NPC walks from its anchor in a fight. Threats beyond the leash plus the strike range are ignored. 0 is unlimited |

### Presets

| Preset | Detect | Preferred | Strike | Retreat | Cooldown | Variance | Arc | Leash |
|---|---|---|---|---|---|---|---|---|
| `Melee` | 240 | 30 | 54 | 0 | 14 | 16 | 0 | 320 |
| `Thrown` | 360 | 130 | 260 | 64 | 30 | 30 | 24 | 320 |
| `Ranged` | 420 | 190 | 360 | 96 | 36 | 30 | 0 | 320 |

### Which preset a weapon gets

`CombatStyle.For(itemType)` inspects the item:

1. Not `noMelee` (a swung weapon): **Melee**.
2. Consumable, or counts as the Throwing class: **Thrown**.
3. Otherwise: **Ranged**. If it uses arrows as ammo, `ArcHeight` is 32.

To customise, return a modified copy:

```csharp
protected override CombatStyle GetCombatStyle()
    => CombatStyle.Ranged with { PreferredRange = 260f, RetreatRange = 140f, LeashRange = 480f };
```

---

## Threat detection

`Threats.IsThreat(npc, other, range)` is vanilla `aiStyle 7`'s danger test, shared by the base AI. `other` must be:

- active, not the NPC itself, not friendly, with `damage > 0` (it deals contact damage);
- chaseable by the NPC (`CanBeChasedBy`);
- within `range`;
- in line of sight, unless it ignores tile collision;
- able to hit this NPC (`NPCLoader.CanHitNPC`).

`Threats.Nearest(npc, range, filter)` returns the closest NPC passing that test and an optional filter, or null.

- **Armed NPCs** look within `DetectRange` and filter by the leash around the anchor.
- **Unarmed NPCs** that flee look within `FleeRange` with no leash.
- Threat checks run only on the authority side (server or singleplayer) and not while a player has the chat window open.

---

## Fight, attack and flee in detail

**Fight** (`TownState.Fight`, ai[1] = ticks until next attack, ai[2] = target, ai[3] = anchor world X):

- Each tick the authority re-targets the nearest threat inside the leash and writes it to `ai[2]`.
- The NPC faces the target and repositions: if closer than `RetreatRange` it walks away (as long as that stays within the leash), if farther than `PreferredRange` it walks in (also leashed), otherwise it holds still. It hops ledges and gaps while moving.
- When the attack timer reaches 0, the target is within `StrikeRange` and the NPC is on the ground, it enters **Attack**.
- With no target for 60 ticks it goes back to idle.

**Attack** (`TownState.Attack`, ai[1] = ticks left):

- On entry (on every side) it faces the target, computes the aim point and calls `BeginAttack`. The aim is lifted by `ArcHeight` scaled by `clamp(distance / StrikeRange, 0, 1)`.
- Duration is the weapon's `useAnimation`.
- Horizontal velocity is damped by 0.8 each tick.
- When it ends, the authority returns to Fight with a new cooldown of `Cooldown + random(CooldownVariance)`.

**Flee** (`TownState.Flee`, ai[2] = threat):

- Moves away from the threat to a point 160 px ahead of itself at `FleeSpeed` (1.5) and `FleeAcceleration` (0.1), opening doors and hopping obstacles.
- Re-targets the nearest threat each tick. After 60 calm ticks it stands.

---

## Layer 2: puppet combat

A `TerrarianNPC`'s `PlayerPuppet` animates every swing by default, but **swings only hurt anything once combat is attached**. `PuppetCombat` is attached with `ArmWith`:

```csharp
Puppet.ArmWith(PuppetAllegiance.Ally);       // fights alongside players
Puppet.ArmWith(PuppetAllegiance.Enemy);      // fights players
Puppet.Disarm();                             // animation continues, damage stops
```

`ArmWith` returns the `PuppetCombat` for fluent configuration:

```csharp
Puppet.ArmWith(PuppetAllegiance.Enemy)
      .WithDamage(1.5f)
      .WithKnockback(0.5f)
      .SetAmmo(ItemID.HellfireArrow, 999);
```

| `PuppetAllegiance` | Hits | Ignores |
|---|---|---|
| `Ally` | Hostile NPCs | Players |
| `Enemy` | Players | Other NPCs |

`TerrarianNPC.BeginAttack` (the town AI path) always arms as `Ally`. For an NPC that has turned on players, arm it as `Enemy` yourself and use the `Fight.*AgainstPlayers` behavior.

### What happens when an item is used

1. `PlayerPuppet.BeginUse(aim)` starts the vanilla use animation (`ApplyItemAnimation`, use sound, arm pose, held-item position) through the same item pipeline players use.
2. On the first animation tick, `PuppetCombat.OnUseStarted` runs: it raises `OnUse`, then fires the weapon's projectile (if any).
3. Every tick of a swing, `PuppetCombat.OnUseTick` builds the melee hitbox (via the bound `ItemCheck_GetMeleeHitbox`), emits use visuals and melee effects, and applies damage.

Melee hits strike each target **once per swing** (any frame of the arc may be the one). Ally swings use `SimpleStrikeNPC` with no player interaction credited; Enemy swings call `Player.Hurt` on the local player.

### Shooting

`Shoot` is a trimmed `Player.ItemCheck_Shoot` that follows the same hook order a player's shot does: `CanShoot`, `ModifyShootStats`, `Shoot`. Going through the hooks is what makes modded weapons behave. Vanilla's own method cannot be called directly because it returns early for any player that is not `Main.myPlayer` and reads the mouse cursor for aim.

It handles ammo selection and speed scaling, melee and throwing velocity scaling, the muzzle origin and shot rotation. If a mod's `Shoot` hook returns false it is treated as having spawned the projectiles itself.

Not fired automatically:

- **Spears, flails, yoyos and boomerangs** (`noUseGraphic` and not consumable). Their projectiles position themselves from `Main.player[owner]` and would hang off the local player's hand. Handle them with a bespoke attack through `OnUse`.
- Anything when `DealsDamage` is false, or on a multiplayer client.

Consumable throwables (knives, shurikens, javelins) fly free and fire normally.

---

## PuppetCombat reference

| Member | Default | Description |
|---|---|---|
| `Allegiance` | `Ally` | Which side this NPC fights for |
| `DamageMultiplier` | 1 | Scales damage of everything swung or shot (minimum 1 after scaling). `WithDamage(x)` |
| `KnockbackMultiplier` | 1 | Scales knockback. `WithKnockback(x)` |
| `DealsDamage` | true | False keeps swings cosmetic while still spawning dust and sounds. `Harmless()`. Useful for sparring and idle flourishes |
| `InfiniteAmmo` | true | Ammo is picked but never spent. An NPC cannot restock |
| `AutoSupplyAmmo` | true | Stocks a basic round when the ammo slots are empty |
| `OnUse` | null | `Action<PuppetCombat, Item>` raised the tick an item goes off. The hook for attacks a plain `Item.shoot` cannot express |
| `SetAmmo(itemType, stack = 999)` | | Loads the first ammo slot (slots 54 to 57 are the vanilla ammo slots) |
| `ClearAmmo()` | | Empties every ammo slot |

`AutoSupplyAmmo` picks by ammo type: arrows get `WoodenArrow`, bullets `MusketBall`, rockets `RocketI`, darts `PoisonDart`, gel `Gel`, fallen stars `FallenStar`, sand `SandBlock`, snowballs `Snowball`, coins `CopperCoin`, solutions `GreenSolution`.

The `PlayerPuppet` side (`Hold`, `BeginUse`, `CancelUse`, `PresentHeldItem`, ...) is documented on the [Terrarians](World-NPC-Terrarians#playerpuppet) page.

---

## Projectile attribution

`Projectile.owner` is a player index and always will be (hundreds of vanilla AIs index `Main.player[owner]` with it), so a puppet's shots are still owned by a player slot for the engine's purposes. What they are *attributed* to lives in `PuppetProjectile`, a `GlobalProjectile`.

| Member | Description |
|---|---|
| `OwnerNPC` | Index in `Main.npc` of the NPC that fired it, or -1 |
| `Allegiance` | Which side it was fired for |
| `HasLivingOwner` / `Owner` | Whether that NPC is still active, and the NPC itself |

- Everything created inside the puppet's firing scope is credited to the NPC, **including projectiles a modded `Shoot` hook creates itself**.
- Ownership is **inherited down spawn chains**: a projectile spawned by a puppet's projectile belongs to the same NPC, so a weapon that spawns three projectiles, one of which splits later, attributes them all to the NPC that swung it.
- Adopted projectiles get `npcProj = true` (vanilla's marker for "a town NPC fired this", keeping it off the player's damage stats and out of loot attribution), `noDropItem = true`, and `friendly`/`hostile` set from the allegiance.
- An NPC's own shots cannot hit itself.

---

## Fight behaviors

For scripts, the `Fight` static class (namespace `TrelamiumIII.Core.NPCs.Combat`) builds combat behaviors. They need a Terrarian model (a puppet) to work: without one, they finish immediately instead of misbehaving.

| Factory | Does |
|---|---|
| `Fight.Equip(itemType)` | Puts a weapon in the hand and finishes |
| `Fight.Use(aim)` | Plays one full use of the held weapon, aimed by a callback |
| `Fight.Use(itemType, aim)` | Equips a weapon and uses it once |
| `Fight.UseAtNearestPlayer(range = 800)` | Uses the held weapon aimed at the nearest player |
| `Fight.With(weapon, range = 500)` | Closes on hostile NPCs and swings until nothing is left |
| `Fight.WithAgainstPlayers(weapon, range = 500)` | Closes on players and swings. For NPCs that have turned on you |

### UseItem

Plays one full use animation and finishes when it ends. The animation, arm pose, item position, projectile and swing hitbox all come from the vanilla item pipeline; this only starts it, aims it and knows when it is over, which is what makes a sequence of them read like a combo.

| Option | Default | Description |
|---|---|---|
| `TrackTarget` / `.Tracking(bool)` | true | Keep facing the aim target for the whole animation |
| `RequireTarget` / `.Requiring()` | false | Finish without swinging when the aim callback finds nothing |

### AttackTarget

A fight loop: find a target, close to weapon range, swing on cadence, repeat.

| Option | Default | Builder |
|---|---|---|
| `SearchRange` | 500 | set by the factory's `range` |
| `PreferredRange` | 40 | `.WithRanges(preferred, strike)` |
| `StrikeRange` | 64 | `.WithRanges(preferred, strike)` |
| `RetreatRange` | 0 (stands ground) | `.WithRetreat(pixels)` |
| `Cooldown` | 20 ticks | `.WithCooldown(ticks)` |
| `Speed` | 2 | `.WithSpeed(speed)` |
| `FinishWhenClear` | true | `.Standing()` sets it false |
| `Persistence` | 60 ticks | Keeps fighting this long after the last target vanished |

It holds still mid-swing (walking drags the hitbox around and looks wrong). An archer and a melee fighter differ by `RetreatRange`: 0 stands its ground, a positive value backs away while keeping the weapon pointed at the target.

---

## Debugging hitboxes

`PuppetDebug.ShowHitboxes` (static, off in normal play) draws:

- the NPC's hitbox (blue),
- the last melee swing rectangle (red), recorded even for harmless swings so "dealt no damage" and "had no hitbox" can be told apart,
- puppet-owned projectile hitboxes (orange).

The class documentation refers to toggling it with `/wnpc hitbox`; that command is not part of the files this wiki was written from, so check the rest of the mod for it, or set the property directly.

---

## Recipes

**A melee guard that attacks anything hostile near his post**

```csharp
public override int CombatWeapon => ItemID.CopperBroadsword;
public override bool CanDespawn => false;            // won't flee; keeps the post
protected override int WanderRadius => 0;
```

**An archer who keeps her distance**

```csharp
public override int CombatWeapon => ItemID.WoodenBow;     // arrows: ArcHeight 32, retreats inside 96 px
```

**A scripted betrayal**

```csharp
protected override void SetWorldNPCDefaults() => Puppet.ArmWith(PuppetAllegiance.Enemy).WithDamage(1.25f);

protected override IBehavior? BuildScript() => Behavior.Select()
    .When(ctx => TurnedOnPlayer, () => Fight.WithAgainstPlayers(ItemID.BladeofGrass, 600f).Standing())
    .Otherwise(() => Behavior.Stay(AnchorTile));
```

**A harmless sparring flourish**

```csharp
Puppet.ArmWith(PuppetAllegiance.Ally).Harmless();
// then: Fight.Use(ItemID.WoodenSword, ctx => ctx.NearestPlayer()?.Center)
```

---

## Multiplayer authority

| Part | Where it resolves |
|---|---|
| Choosing to fight or flee, picking targets | Server or singleplayer |
| The attack animation | Replayed on every side from the synced `Attack` state |
| Projectile spawning | Not on a multiplayer client |
| Melee damage to NPCs (Ally) | Server only. A client never resolves hits against NPCs |
| Damage to players (Enemy) | Each client hurts only itself, because `Player.Hurt` is not safe for a remote player and a dedicated server has no local player |

---

## Gotchas

- **Scripts that use `Fight.*` do not arm the puppet for you.** `TerrarianNPC.BeginAttack` arms lazily as `Ally`, but `Fight.With` and friends only animate unless you called `Puppet.ArmWith(...)` first. Do it in `SetWorldNPCDefaults`.
- **`Fight.WithAgainstPlayers` does not change allegiance.** Pair it with `ArmWith(PuppetAllegiance.Enemy)`, or the swings will not hurt players.
- **A plain `WorldNPC` never attacks** until you override `BeginAttack`; its `Attack` state ends at once.
- **Fixtures do not flee** (`FleesThreats` defaults to `CanDespawn`), and they are immortal anyway. Give them a `CombatWeapon` if you want them to defend themselves.
- **Weapons that need `Main.player[owner]`** (spears, flails, yoyos, boomerangs) need a bespoke attack through `PuppetCombat.OnUse`.
- **The puppet binds private `Player` methods by reflection** (see [Terrarians](World-NPC-Terrarians#playerinternals)). If a tModLoader update renames one, melee swinging and held-item light degrade quietly (a warning is logged once) instead of crashing.
- **Ammo is free by default.** Set `InfiniteAmmo = false` only if you also load a finite stack with `SetAmmo`.
