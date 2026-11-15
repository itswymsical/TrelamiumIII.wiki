# Experiential System: Extending

Back to [Experiential System](Experiential-System).

## Add a single act (data-driven)

1. Pick the event type to listen for. See [GameEvent Reference](Event-System-GameEvent-Reference).
2. Pick a ladder from `ActCurves`, or write a custom array of **10 strictly ascending** values.
3. Add a `DataAct` inside an `IActProvider` (existing provider classes are fine):

```csharp
yield return new DataAct("act.mine_gold", ActCategory.Obstruction,
                         GameEventType.TileBreak, ActCurves.Ore)
{
    Ids = [TileID.Gold]
};
```

4. Add localization under `ActLang.mine_gold.Name` and `.Description`. If you forget, the id is shown and the key is stubbed into the language file.

**Rules**

- `ID` is permanent. Changing it resets every player's progress on that act.
- Tile acts are automatically protected from place-and-break farming.
- For multi-tile objects, set `Events = () => ActUnits.MultiTileFootprint(TileID.Pots, fallback: 4)` so one smashed pot counts as one action.

## Add a group act

1. Put the shared id list in `ActSets` (one place, so single acts and the group can never drift).
2. Create each single-member act with `Ids = [oneId]`.
3. Create the group act with `Ids = ActSets.YourSet` and a group ladder (`ActCurves.OreGroup`). `IsGroup`, the 1.25x multiplier and coverage scaling apply automatically for more than one member.
4. Beware duplicate ids in `Ids`, which log a warning and make 100% coverage impossible.

## Add a hardmode act

Set `Hardmode = true`. Its payout tier is floored at index 2 once hardmode is active.

## Add an act with custom logic

Use `Test = id => ...` for logic-based matching (no group members), or subclass `Act` directly:

```csharp
public sealed class MyAct : Act
{
    public override string ID => "act.my_thing";
    public override ActCategory Category => ActCategory.Exploration;
    public override int[] Thresholds => ActCurves.Deliberate;
    public override GameEventType? ListensFor => GameEventType.BiomeEnter;
    public override bool Matches(in GameEvent evt) => evt.Type == GameEventType.BiomeEnter;
}
```

Always set `ListensFor` when you can. Acts without it are tested against **every** event.

## Add a skill

```csharp
public sealed class MyPickaxeSkill : Skill
{
    public override string ID => "skill.my_pickaxe";
    public override int RequiredThreshold => 8;
    public override SkillGroup Group => SkillGroup.Excavation;
    public override float CostFraction => 0.4f;       // default

    public override void Apply(Player player) { /* runs every tick while held */ }
}
```

- Put ongoing effects in `Apply`; one-shot permanent changes in `OnUnlock` and undo them in `OnRefund`.
- Use `CostFraction`, not a literal `Cost`.
- Make a child skill: set `ParentID` and author it at the parent's Threshold. Add `ExclusiveWithSiblings => true` for a pick-one branch.
- Check at runtime with `player.GetModPlayer<SkillPlayer>().Has<MyPickaxeSkill>()`.
- Add `SkillLang.my_pickaxe.Name` and `.Description`.
- Families of skills that differ only by data: implement `ISkillProvider`. Skill classes built by a provider need constructor arguments, so reflection skips them and the provider supplies them.

## Add a new Exp source

1. Add a value to `ExpSourceKind` (append, since values are saved as bytes).
2. Add its allowance fraction in `ExperientialConstants.AllowanceFor`.
3. Add an `ExpSource` factory.
4. Pay through `ExperientialPlayer.GrantFraction(fraction, source)`. Never use `GrantUnmetered` in content code.

## Retuning safely

| Change | Effect on existing saves |
|---|---|
| Lower an act threshold | Next event pays newly reachable tiers. |
| Raise an act threshold | Nothing double-pays. |
| Change capacity anchors | Exp is clamped to the new capacity on load. |
| Rename an act or skill id | **Progress or unlock is lost.** |
| Remove a skill | Dropped on load; its Exp is not returned. |
