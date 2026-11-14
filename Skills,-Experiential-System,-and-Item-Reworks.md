# Skills

A skill is a permanent, purchasable change to how some piece of content behaves. It is gated two
ways at once, and both matter:

```
RequiredThreshold   how far into the world you must be before the skill exists for you
Cost                Exp spent out of the LIVE meter, so buying one postpones your next Threshold
```

Engagement buys the right to buff; buffing costs progress. That trade is the system, and it is what
cost authoring is actually tuning.

```
Skill               one class, one id, authored numbers
  SkillRegistry     finds every skill at load, validates it, orders it
  SkillPlayer       which ids a character holds; buy, refund, save, sync
  SkillTreeLayout   where the node sits and what it connects to
```

---

## Authoring a skill

Drop a class in `Content/Skills/`. Reflection finds it — there is no registration call.

```csharp
public sealed class DoubleJumpSkill : Skill
{
    public const string Id = "skill.doublejump";

    public override string ID => Id;

    public override int RequiredThreshold => 9;

    public override SkillGroup Group => SkillGroup.Locomotion;

    public override float CostFraction => 0.5f;

    public override void Apply(Player player) => player.GetJumpState<SkillJump>().Enable();
}
```

That is the whole skill. The name and description come from the language file, the price comes from
the curve, and the node places itself.

| Override | For |
| --- | --- |
| `ID` | **required.** Stable identifier, `skill.` prefixed. Persisted in save data |
| `RequiredThreshold` | **required.** Threshold the skill is authored at |
| `Group` | branch family — drives the node's colour and its backdrop blob. Defaults to `Unaligned` |
| `CostFraction` | price as a fraction of the meter at `UnlockThreshold`. Defaults to `0.4` |
| `Cost` | flat price. Override **only** when a fraction genuinely will not do |
| `RefundRate` | fraction of `Cost` returned on respec. Defaults to `0.75` |
| `Space` | position in tree space. Null places it automatically |
| `IsAvailableTo` | extra gate beyond Threshold and Exp — visible but unbuyable while false |
| `Apply` | per-tick effect while held |
| `OnUnlock` / `OnRefund` | one-shot changes, and their undo |
| `LocalizationKey` | keeps an existing language key alive after renaming an id |

A public `const string Id` beside the override is the convention — other systems reference the skill
by that constant rather than retyping the string.

**Ids are save keys.** Renaming one orphans every player's unlock: the id is dropped on load, and the
Exp is gone. A duplicate id is worse, so the registry refuses the second claimant outright and logs
which two classes collided.

---

## Pricing

Author with `CostFraction`, not with a literal.

The meter's capacity spans **50 Exp at Threshold 0 to 76,000 at Threshold 30**, so a hardcoded price
is unaffordable at low Thresholds and free at high ones. A fraction is worth the same thing
everywhere on the curve.

```
Cost        = round(Capacity(UnlockThreshold) * CostFraction)
RefundValue = round(Cost * RefundRate)
```

`BaselineSkill` is the one flat-priced skill in the mod, at 20 Exp, because it is the opening
purchase and is meant to be affordable the moment skills become available at all.

The registry **warns** (but still registers) when `Cost` exceeds the meter's capacity at the skill's
own gate — that skill cannot be bought on the Threshold that opens it, which makes the stated gate a
lie. It **drops** the skill when `Cost` is negative, or when `RequiredThreshold` is past
`MaxThreshold` (30), since `SkillGate` would otherwise clamp it back into range and make a gate past
the end of the curve buyable at max Threshold.

---

## The Threshold-7 floor

`RequiredThreshold` is not the Threshold the skill opens at. `UnlockThreshold` is:

```csharp
UnlockThreshold => Clamp(Max(RequiredThreshold, FirstSkillThreshold), 0, MaxThreshold)   // floor 7
```

Skills do not exist for a player below Threshold 7. Anything authored under it — `BaselineSkill` at
0, `DashSkill` at 5 — still opens at 7. **Below the floor, `RequiredThreshold` only orders the skill
within the opening band**, which is why the registry sorts on `UnlockThreshold` and the tree rings
on it too. Author under 7 to say "this is early", not to say "this opens early".

---

## Where effects go

| Hook | Runs | Use for |
| --- | --- | --- |
| `Apply(player)` | every tick while held, from `SkillPlayer.ResetEffects` | stat changes, behaviour flags, anything continuous |
| `OnUnlock(player)` | once, on purchase | permanent one-shot changes |
| `OnRefund(player)` | once, on refund | undoing exactly what `OnUnlock` did |

Every held skill is re-applied from scratch each tick, the same way vanilla rebuilds accessory
effects. That is what makes respeccing free of bookkeeping: dropping the id from the set is all that
dropping the effect takes. **Nothing a skill does should outlive the tick unless `OnUnlock` made it
permanent.**

Reading a skill from elsewhere in the mod:

```csharp
player.GetModPlayer<SkillPlayer>().Has<PickaxeBoomerangSkill>()   // one-off skills, by class
player.GetModPlayer<SkillPlayer>().Has(SomeFamily.Id)             // family members, by id
```

`Has<T>()` only reaches the *first* skill a provider yields of a given class — a family's members are
told apart by id, so look those up by id.

---

## Localization

Keys derive from the id with the `skill.` prefix stripped; dots nest.

```
skill.dash              -> SkillLang.dash.Name / .Description
skill.pickaxe.boomerang -> SkillLang.pickaxe.boomerang.Name / .Description
```

Write them in `Localization/SkillLang/en-US_Mods.TrelamiumIII.hjson`:

```hjson
doublejump: {
    Name: Second Wind
    Description: Grants a double jump
}
```

Nobody types the key by hand — `Skill.Localize` registers it through `Mod.GetLocalization`, so a
skill nobody has written strings for is stubbed into the language file rather than failing loudly.
The consequence is that a **missing or mismatched key renders the raw id in the UI** instead of
erroring. If a node says `skill.something` in game, the key and the id have drifted apart; either fix
the hjson or pin the old key with `LocalizationKey`.

Group names live under `SkillLang.Group.<SkillGroup>` and are the branch headings.

---

## Placing the node

`Space` is the node's position in tree space: origin at the middle of the field, **one unit = 62
field pixels at zoom 1**, and a node socket is 36 pixels across. Keep authored nodes at least ~0.9
units apart or their sockets touch; ~1.5 units reads as a comfortable neighbour, and held nodes
within about 1.5 units merge their backdrop blobs into one surface.

```csharp
public override Vector2? Space => new(-2.4f, 1.1f);
```

Leave it null and the skill is placed automatically: radius from its `UnlockThreshold`'s index in
`SkillRegistry.Bands`, angle from the golden angle stepped across the whole registry. Rings grow
outward with Threshold, and no two nodes share a spoke. It is deterministic — the registry's order is
stable, so the same set of skills always lays out identically — but it is filler, not composition.
Hand-author `Space` once a branch has a shape you want.

**Links are derived, never authored.** Each node draws a line to the nearest skill *strictly below it
in Threshold*, ties broken on ordinal id. Skills in the lowest band have nothing to point at and
stay unlinked as roots. Two consequences worth designing around:

- Moving a node changes what it connects to. Position **is** the topology.
- A skill's visual parent is whatever is nearest, not whatever is thematically related. Put a branch's
  members near each other and the lines follow.

Group colours, which the node and its backdrop blob both take:

| Group | Colour |
| --- | --- |
| `Locomotion` | `120, 200, 255` |
| `Construction` | `226, 180, 110` |
| `Excavation` | `240, 200, 90` |
| `Ballistics` | `232, 110, 100` |
| `Alchemy` | `130, 226, 150` |
| `Husbandry` | `236, 150, 200` |
| `Communion` | `186, 140, 246` |
| `Unaligned` | `200, 200, 210` |

---

## Families

When several skills differ only by data, one class each is the same file copied. Implement
`ISkillProvider` instead:

```csharp
public sealed class MetalSkills : ISkillProvider
{
    public IEnumerable<Skill> Provide()
    {
        yield return new OreSkill("copper", ItemID.CopperOre, threshold: 8);
        yield return new OreSkill("iron", ItemID.IronOre, threshold: 11);
    }
}
```

The family class takes constructor arguments, so reflection skips it on its own — only the provider
builds it. A provider that throws is logged and dropped; it does not take the load down.

---

## Conditional availability

`IsAvailableTo` is the third gate, past Threshold and past Exp: a prerequisite skill, a downed boss, a
visited biome.

```csharp
public override bool IsAvailableTo(Player player)
    => player.GetModPlayer<SkillPlayer>().Has<DashSkill>();
```

Returning false leaves the node **visible but unbuyable** — it reads as `Unavailable` in the tooltip
and greys out like a locked node. It is re-checked continuously, so it is a live gate rather than a
purchase-time one. It is never re-checked *after* purchase, though: a skill already held stays held
even if its condition later stops being true.

---

## Saving and multiplayer

Held skills are stored as a list of ids under `tag["skills"]` and re-resolved on load. **An id the
registry no longer knows is dropped rather than kept as a dangling entry** — from a rename, or a
removed addon.

The set is synced to every client, not just the owner, because a rework decides how this player's
items look and behave on every machine. The server holds no skill state of its own; it only passes the
owner's set on. If a skill changes something other players can *see*, it will work in multiplayer for
free. If it reads state the server owns, that is on the skill to handle.

---

## Checking your work

`K` opens the tree. Wheel zooms, drag pans, left click buys, right click refunds. `/exp <amount>`
grants Exp to yourself, bypassing the source allowance — enough of it ascends you far enough to see
the bands you are authoring against.

The tree itself is the check. A new skill that registered shows up as a node; one that did not was
dropped during validation and logged the reason to `client.log`. If a node renders its raw id as its
name, the language key and the id have drifted apart.

`SkillRegistry.Load` also logs the registered count and band total every load:

```
Registered 4 skills across 3 Threshold bands (first at 7)
```

**A full respec can lose Exp.** The meter caps what comes back, so refunding everything at a high
Threshold discards the overflow.
