> **World NPC system** · [Overview](World-NPC-Overview) · [Behaviors](World-NPC-Behaviors) · [Combat](World-NPC-Combat) · [Terrarians](World-NPC-Terrarians) · [Villagers and Trading](World-NPC-Villagers-and-Trading)

A **Terrarian** is an NPC that looks like a player: drawn through `Main.PlayerRenderer` off a backing `Player`, with hair, skin, clothing, armour, dyes and held items. This page covers everything about appearance and item posing. All of it lives in `Actors/`, deliberately apart from `WorldNPC`, so an NPC with its own sprite pays none of it.

## Contents

- [How it fits together](#how-it-fits-together)
- [TerrarianNPC](#terrariannpc)
- [Appearance reference](#appearance-reference)
- [Equipment and dyes](#equipment-and-dyes)
- [ActorOutfit: texture clothing](#actoroutfit-texture-clothing)
- [TerrarianModel](#terrarianmodel)
- [Player models on vanilla NPCs](#player-models-on-vanilla-npcs)
- [PlayerPuppet](#playerpuppet)
- [TownPoses](#townposes)
- [PlayerInternals](#playerinternals)
- [Bestiary icon](#bestiary-icon)
- [Map heads](#map-heads)
- [Hair tables](#hair-tables)
- [Persistence and sync](#persistence-and-sync)
- [Gotchas](#gotchas)

---

## How it fits together

```
TerrarianNPC (a WorldNPC)
 └── Model : TerrarianModel
      ├── Puppet : PlayerPuppet   keeps the backing player animating (pose, item use)
      │    └── Combat : PuppetCombat   optional, makes attacks real
      └── Player                 the backing Player: all appearance state lives here
```

- The backing player **never runs `Player.Update`**, so nothing would write the fields the renderer reads (item location and rotation, composite arms, the held-item reference). `PlayerPuppet` runs the *visual slice* of `Player.ItemCheck` once per tick to fill them in. Untouched, the result would be a mannequin holding nothing.
- The model's player is flagged `isDisplayDollOrInanimate`, `whoAmI = Main.maxPlayers` (255) and is never networked, so the engine does not mistake it for a real player.
- The model is not tied to `WorldNPC`: **any** NPC can carry one (see [Player models on vanilla NPCs](#player-models-on-vanilla-npcs)). Code that wants an NPC's model should ask `TerrarianModel.Of(npc)` rather than casting.

---

## TerrarianNPC

`TerrarianNPC : WorldNPC`. It uses the placeholder `WorldNPC.png` as its texture; the sprite is never drawn.

| Member | Description |
|---|---|
| `Model` | The `TerrarianModel` this NPC renders as |
| `Puppet` | Shortcut to `Model.Puppet` |
| `DummyPlayer` | Shortcut to the backing `Player` |
| `SetAppearanceDefaults()` | **Abstract.** Hair, skin, clothes, equipment. Called after the puppet exists and **before** `SetWorldNPCDefaults` |
| `PreparePlayerRender()` | Virtual. Called with the SpriteBatch ended, before the player renderer runs. The device render target is free to redirect here |
| `FinalizePlayerRender()` | Virtual. Called after the renderer runs. Restore the render target here |
| `PostDrawActor(sb, screenPos, color)` | Virtual. Extra effects on top of the model. World space, batch active |
| `BeginAttack(aimAt)` | Implemented: arms the puppet as `Ally` on first use, holds `CombatWeapon`, starts a use. See [Combat](World-NPC-Combat) |

`SetDefaults`, `PreDraw` and `PostDraw` are **sealed**. Per tick, `PostAI` calls the base AI, sets the puppet's front-arm pose from the rock-paper-scissors game if one is running, then calls `Puppet.Update()` last, so the pose reflects the tick's final position and a swing started this tick shows its first frame.

---

## Appearance reference

Properties on `TerrarianNPC` that forward to the backing player:

| Property | Backing field | Notes |
|---|---|---|
| `Male` | `Player.Male` | True is male, false is female |
| `ClothingStyle` | `Player.skinVariant` | Use `PlayerClothingStyleID` (`MaleDefault`, `MaleShirt`, `MaleShirt2`, `MaleLabcoat`, `FemaleDefault`, `FemaleShirt`, `FemaleShirt2`, `FemaleLabcoat`, ...) |
| `HairType` | `Player.hair` | Hair style id. See [Hair tables](#hair-tables) |
| `HairColor`, `SkinColor`, `EyeColor` | `hairColor`, `skinColor`, `eyeColor` | |
| `ShirtColor`, `UnderShirtColor`, `PantsColor`, `ShoeColor` | matching `Player` colours | |
| `IgnoreWorldLighting` | `Puppet.IgnoreLighting` | Draw at full brightness regardless of world light |
| `Outfit` | `Model.Outfit` | A texture outfit laid over the armour slots. Null wears the armour |

```csharp
protected override void SetAppearanceDefaults()
{
    Male = false;
    ClothingStyle = (int)PlayerClothingStyleID.FemaleShirt;
    HairType = 9;
    HairColor = new Color(200, 170, 90);
    SkinColor = new Color(255, 205, 170);
    EyeColor = Color.SteelBlue;
    PantsColor = new Color(70, 60, 50);
    NPC.HitSound = SoundID.FemaleHit;     // sound identity follows gender; set it yourself here
}
```

After loading a save, `TerrarianNPC` re-applies the hit and death sounds from `Male`; after a network sync it re-applies the hit sound. So a saved or synced NPC sounds right.

---

## Equipment and dyes

The backing player's `armor` array uses the vanilla layout:

| Slots | Contents |
|---|---|
| 0, 1, 2 | Head, body, legs armour |
| 3 to 9 | Accessories |
| 10, 11, 12 | Head, body, legs **vanity** |
| 13 to 19 | Accessory vanity |

| Method | Description |
|---|---|
| `SetHeadSlot(itemId, vanity = true)` | Head armour or vanity. 0 clears it |
| `SetBodySlot(itemId, vanity = true)` | Body armour or vanity |
| `SetLegSlot(itemId, vanity = true)` | Leg armour or vanity |
| `SetAccessory(slotIndex 0-6, itemId, vanity = false)` | Slot 0 to 6, or its vanity counterpart (throws outside 0 to 6) |
| `SetArmorSlot(rawSlot, itemId)` | On `TerrarianModel`: raw slot index |
| `SetDye(slotIndex, dyeItemId)` | Slots mirror armour: 0 head, 1 body, 2 legs, 3 to 9 accessories |

`SetDye` also mirrors the shader id into `Player.cHead`, `cBody` and `cLegs` for slots 0 to 2. The dummy never runs `Player.UpdateEquips`, so the cache fields `PlayerDrawSet.BoringSetup` reads would otherwise never be filled. (Loading a save routes through `SetDye` for the same reason.)

Cosmetic items default to **vanity**, which is what you want for appearance.

---

## ActorOutfit: texture clothing

An `ActorOutfit` is clothing for a Terrarian given as **textures rather than items**: head, body and leg sheets in the player-armour layout, registered as equip textures with no item behind them. Outfits are `ModType`s, so they load automatically and are looked up by name.

| Sheet | Size |
|---|---|
| Head | 40x1120 |
| Body | 360x224 (the composite sheet) |
| Legs | 40x1120 |

They draw through the ordinary armour layers, so arm compositing, use-style poses and dyes all work on them. A slot the outfit leaves null falls through to whatever the armour slots say.

```csharp
public class TravelerOutfit : ActorOutfit
{
    public override string? HeadTexture => "TrelamiumIII/Assets/Outfits/Traveler_Head";
    public override string? BodyTexture => "TrelamiumIII/Assets/Outfits/Traveler_Body";
    public override string? LegsTexture => "TrelamiumIII/Assets/Outfits/Traveler_Legs";

    public override void SetStaticDefaults()
    {
        // Hide what the sheets already paint, as an armour item would.
        ArmorIDs.Head.Sets.DrawHead[HeadSlot] = false;         // sheet has the face on it
        ArmorIDs.Body.Sets.HidesTopSkin[BodySlot] = true;
        ArmorIDs.Legs.Sets.HidesBottomSkin[LegsSlot] = true;
    }
}
```

Wear it with `Outfit = ModContent.GetInstance<TravelerOutfit>();`.

How it works: `ActorOutfitPlayer` (a `ModPlayer`) holds the current outfit and applies its slots in `FrameEffects`. Setting `Player.head` and friends directly does not stick, because `Player.PlayerFrame` rewrites them from the armour slots on every call; `FrameEffects` runs straight after and the body and leg frames are worked out after that. Because of this the outfit is what gets framed and drawn in the world, the bestiary and the map head alike.

Each outfit has a `Type` (its index among loaded outfits, identical on every side), used in network sync instead of the name. Saves store the outfit's full name; an outfit that has since been removed is simply skipped on load.

---

## TerrarianModel

The model a `TerrarianNPC` (or any NPC, via a component) renders as.

| Member | Description |
|---|---|
| `Puppet`, `Player`, `NPC` | The pieces |
| `TerrarianModel.Of(npc)` | The model an NPC renders as, or null when it draws its own sprite |
| `Outfit` | The current `ActorOutfit` |
| `SetHeadSlot`, `SetBodySlot`, `SetLegSlot`, `SetAccessory`, `SetArmorSlot`, `SetDye` | See [Equipment](#equipment-and-dyes) |
| `Draw(spriteBatch, beforeRender, afterRender)` | Draws the backing player at the NPC's position. The player renderer opens batches of its own, so the batch is ended around it and restarted in world space afterwards; the callbacks run while it is ended (the place to redirect a render target) |
| `DrawInto(shadow)` | Draws the player into a batch the **caller** has open, for a capture rather than the screen. `shadow` lets the caller decide what comes along |
| `DrawDebug(spriteBatch)` | Hitbox and swing overlays while `PuppetDebug.ShowHitboxes` is on |

Every draw layer runs, the held item included. `PlayerDrawSet` takes the weapon from `Player.lastVisualizedSelectedItem` and its position from `Player.itemLocation`, both written by `PlayerPuppet.Update` that tick.

---

## Player models on vanilla NPCs

Any vanilla (or other mod's) NPC can wear a model **without a subclass**. Write a `TerrarianModelProfile`; it loads automatically (it is an `ILoadable`).

```csharp
public sealed class GuideProfile : TerrarianModelProfile
{
    public override int NPCType => NPCID.Guide;

    public override void Dress(TerrarianModel model)
    {
        Player p = model.Player;
        p.Male = true;
        p.hair = 4;
        p.hairColor = new Color(120, 80, 40);
        p.skinColor = new Color(255, 205, 170);
        model.SetHeadSlot(ItemID.GreenCap);
    }

    // Optional. The default is vanilla's town AI poses, unarmed.
    // public override void Pose(TerrarianModel model, int stateTicks) { ... }
}
```

| Member | Description |
|---|---|
| `NPCType` | The NPC type this profile dresses. **One profile per type**; a second registration throws `InvalidOperationException` |
| `Dress(model)` | Called once, when the model is first needed |
| `Pose(model, stateTicks)` | Called every tick before the puppet updates. `stateTicks` counts ticks since `ai[0]` last changed (0 on the first). Defaults to `TownPoses.ApplyVanilla` with no weapon |

The NPC keeps its own AI, housing, chat and everything else. The model only *shows* it.

`TerrarianModelComponent` (the `NPCComponent` behind this) is instantiated only on types a profile names. The model is built the first time it is needed rather than in `SetDefaults`, which also runs for content samples and bestiary dummies. **Bestiary dummies keep the vanilla sprite** because the icon draws them in UI space, which a world-space player render cannot follow. Setting the component's `Enabled` to false hands the NPC its sprite back.

---

## PlayerPuppet

Keeps the backing player animating. Call `Update()` once per tick, after the NPC's position is final (the carrier does this for you).

### Equipping and using items

| Member | Description |
|---|---|
| `HeldItem` | The item in the puppet's hand |
| `Hold(itemType)` | Puts an item in the hand without animating it. 0 empties it. Cancels any running use so the new sprite is not drawn on the old arc |
| `BeginUse(aimAt = null)` | Starts the held item's use animation, aimed at a world position if given. False when the hand is empty, the item has no use style, or an animation is already running |
| `BeginUse(itemType, aimAt)` | Equips and immediately uses |
| `CancelUse()` | Cuts any running animation short |
| `IsUsingItem` | True while a **real** use animation plays (a presented weapon does not count) |
| `UseProgress` | 0 at the start of a use, 1 at the end |
| `AimDirection()` | Unit vector the current use is aimed along (straight ahead if no target) |
| `FaceToward(pos)` | Points the NPC and puppet at a world position |

`BeginUse` faces the target before the use style bakes direction into the pose, freezes the weapon being swung in `lastVisualizedSelectedItem`, pre-applies the shot rotation (so staffs and guns point at the target from frame one instead of wherever the last shot went), applies the vanilla item animation and plays the use sound.

### Display options

| Member | Description |
|---|---|
| `PresentHeldItem` | Keeps the held weapon on screen while idle. Vanilla only draws an item with no hold style while `itemAnimation` runs, so the puppet pins a one-frame animation flagged as *presenting*: it poses the arm but never fires, swings, or counts as a use (so a guard at ease does not hit things nearby) |
| `IgnoreLighting` | Full brightness. Kept on the puppet because `Player.PlayerFrame` clears `socialIgnoreLight` every call for display dolls |
| `FrontArmRotation` | Poses the front arm while no item is in use: radians from hanging straight down, mirrored by facing. Null leaves the arm to the body frame |
| `Combat` / `ArmWith(allegiance)` / `Disarm()` | Real attacks. See [Combat](World-NPC-Combat) |

### The per-tick pipeline (`Update`)

1. `SyncTransform`: copies the NPC's position, velocity, size, direction, `gfxOffY` and wetness onto the player.
2. Advance item timers.
3. Optionally pin the one-frame "presenting" animation.
4. Compute the draw hitbox, call `ItemLoader.HoldItem`.
5. If animating, apply the use style; otherwise apply the hold style (bound via `PlayerInternals`).
6. On a dedicated server, fake a plausible hand position (melee hitboxes are built from `itemLocation`). Otherwise emit held-item light.
7. If armed and in a real use: raise `OnUseStarted` on the first tick, then `OnUseTick` every tick.
8. Apply `FrontArmRotation` if not using an item, then `Player.PlayerFrame()` for body, leg and head frames.

### Net state helpers

`WriteNetState` and `ReadNetState` serialise the held item, the item animation and time values, and the aim target, so a remote client can replay a swing. Only the animation is synced, not the behavior that started it: behaviors tick on every side, so letting authoritative timings overwrite a client's own keeps them from drifting.

---

## TownPoses

Poses for a model following vanilla's town AI (`aiStyle 7`), whose own frames say these things in sprite sheets a player model does not have. Walking, jumping and falling need nothing: `SyncTransform` copies velocity and `PlayerFrame` animates from it. What is left is read from `ai[]` the way vanilla writes it.

| Pose | Source |
|---|---|
| **Sitting** | `ai[0] == 5` and the tile above the NPC's feet can be sat on. Sets the body and leg seated frames (vanilla already put the NPC where it sits, so there is no seat offset) |
| **Rock-paper-scissors arm** | States 16 and 17. The front arm pumps for 40 ticks before each of the three reveals (ticks 40, 100, 160) and is held out for 20 after; null once the rounds are over (tick 180 of 420) |
| **Throw, shoot, cast, swing** | Vanilla `ai[0]` 10, 12, 14 and 15. Plays the profile's weapon as **animation only**: vanilla fires the real projectile. Starts on the first tick of the state, aimed 160 px ahead (with the vertical part from `ai[2]` when shooting) |

While a director drives the NPC, its `ai[]` stands still, so only sitting carries on, and only while the NPC is still on the seat. For a `TerrarianNPC` the game arm is posed through `TerrarianNPC.PostAI` instead, using `StateTicks`.

---

## PlayerInternals

`Player.ItemCheck`'s private half (hold styles, melee hitboxes, use visuals, held-item light) is reproduced by **binding the originals once** rather than reimplementing them, so offsets never drift from vanilla.

| Delegate | Binds to |
|---|---|
| `ApplyHoldStyle` | `ItemCheck_ApplyHoldStyle` |
| `GetMeleeHitbox` | `ItemCheck_GetMeleeHitbox` |
| `EmitUseVisuals` | `ItemCheck_EmitUseVisuals` |
| `EmitHeldItemLight` | `ItemCheck_EmitHeldItemLight` |

Every binding is optional. If a tModLoader update renames a member or changes a signature, that delegate stays null, a warning is logged once, and the puppet degrades to "animates but does not swing" rather than crashing the world. `PlayerInternals.FullyBound` is true when everything resolved. After a tModLoader update, check the log for `[PlayerInternals] Could not bind ...`.

---

## Bestiary icon

`TerrarianEntryIcon` replaces the vanilla icon for a `TerrarianNPC` (set in `SetBestiary`). Vanilla's icon draws a dummy NPC through `DrawNPCDirect`, which for a player-rendered NPC restarts the batch with the world matrix and hands the renderer an NPC that never ran `PlayerPuppet.Update`.

This icon owns a dummy of its own and draws its backing player the way `UICharacter` does: UI-space position plus `Main.screenPosition`, inside the batch the bestiary already opened. It honours `NPCID.Sets.NPCBestiaryDrawOffset` for position, scale, direction and portrait overrides, and the figure walks in place while hovered and in the portrait. The dummy is built on first use, so servers and unopened entries pay nothing.

---

## Map heads

The map draws a Terrarian's head from its backing player into a per-NPC render target. This, the three map modes, and the "hidden until met" option are covered in the Overview under [Map icons and discovery](World-NPC-Overview#map-icons-and-discovery). To use a sprite icon instead, set `MapHeadTexture` on the NPC.

---

## Hair tables

`HairDatabase` and `HairstyleID` are work-in-progress helpers in `NPCs/HairDatabase.cs`. The author's own comments say they will need updating for a later game version and that `HairstyleID` is being written by hand.

| Member | Contents |
|---|---|
| `HairDatabase.Masculine` | `[0, 1, 2, 75]` |
| `HairDatabase.Feminine`, `Neutral` | Empty for now |
| `HairDatabase.Tags.Beards`, `Mustaches`, `LongHair`, `Ponytails`, `Buns`, `Stylistic`, `Shinobi` | Hair ids grouped by trait |
| `HairstyleID` | Named ids: `Default` 0, `Default2` 1, `DefaultBeard` 2, `TrapezoidCut` 3, `EmoSwoop` 4, `DefaultPonytail_1` 5, `LongBraids` 6, `DefaultShortCut` 7, `CurlingForwardHair` 8, `DefaultPonytail_2` 9, `Mohawk` 10, `Bald` 15, `Afro` 16, `Pigtails` 32, `LongDoublePonytail` 82, `LongHairBabyHairStickingOut` 133 |

---

## Persistence and sync

**Saved** (`TerrarianNPC.SaveData`): `male`, `body`, `hair`, `hairColor`, `skinColor`, `eyeColor`, `shirtColor`, `underShirtColor`, `pantsColor`, `shoeColor`, `armor` (every non-empty armour slot with its index), `dyes`, and `outfit` (full name).

**Synced** (`SendExtraAI` / `ReceiveExtraAI`): appearance is rolled on every side but only *loaded* on the server, so clients take the server's. What is sent, in order: `Male`, clothing style (byte), hair type, seven colours (hair, skin, eye, shirt, undershirt, pants, shoe), the item type in each of armour slots 0, 1, 2, 10, 11, 12, and the outfit's type index plus one.

> Accessories and dyes are saved and loaded but **not** in that packet, so they may not show on a multiplayer client. If you need them on clients, extend `SendExtraAI` and `ReceiveExtraAI`.

---

## Gotchas

- **`SetAppearanceDefaults` runs before `SetWorldNPCDefaults`**, on an NPC whose puppet already exists. Anything that needs the final stats should go in the latter.
- **Set sounds yourself** in `SetAppearanceDefaults` if you derive straight from `TerrarianNPC`; `Villager` does it from `Male`.
- **Do not set `Player.head`, `body` or `legs` directly** to dress an NPC; `PlayerFrame` overwrites them. Use armour slots or an `ActorOutfit`.
- **Do not call `Player.Update` on the dummy**, and do not give it a real `whoAmI`. Indexes 0 to 254 belong to real players.
- **A `TerrarianModelProfile` with a duplicate `NPCType` throws at load.** Only one per type.
- **Bestiary dummies for vanilla NPCs keep the sprite.** That is intentional.
- **`PresentHeldItem` pins a fake one-frame animation.** It is excluded from `IsUsingItem`, so combat behaviors can still start a real swing on an NPC standing visibly armed.
- **Keep the debug overlay in mind** when a swing seems to miss: `PuppetDebug.ShowHitboxes` shows whether the box was in the wrong place, the wrong size, or never built.
