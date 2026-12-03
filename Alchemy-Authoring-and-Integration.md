Alchemy content is registered centrally through `ChemistryRecipeSystem`, while item-specific data can be authored on the item itself. This page collects the registration patterns and the checks that help keep the recipe network consistent.

## Registration lifecycle

`ChemistryRecipeSystem.PostSetupContent` performs the following work:

1. Calls `AlmanacDefinitions.Register()` to register vanilla metadata and metadata/roles supplied by mod items.
2. Registers solvents, solutes, solutions, buckets, miscellaneous outputs and weapon-related recipes.
3. Registers Spirit Reforged content and effect behaviours if that mod is loaded.
4. Calls `AlchemyCore.AddPotencySteps()` after ordinary recipe registration is complete.
5. Calls `AlchemyRecipeGroups.Populate()` after mod content types are available.

`Unload` clears the recipe registry, ingredient cache, Almanac registry, component groups, runtime cross-mod behaviours and any external event hook. If a new runtime registry or external event subscription is added, it should be included in the corresponding unload path.

## Authoring chemical items

For a simple data-driven item, subclass one of the chemical role classes:

- `SoluteItem` for a component substance.
- `SolventItem` for a solvent/input.
- `SolutionItem` for a finished output.

The `ChemicalItem` base exposes item defaults and Almanac fields, including `AlmanacPotency`, `StackPerPotency`, `BrewTicks`, `Temperaments`, `Traits`, `Principle`, `AlmanacRarity`, `Hidden` and `DescriptionKey`. It also has callbacks for additional `Item` defaults and ordinary Terraria recipes. Alchemy station recipes are registered in `ChemistryRecipeSystem`, not by the `Recipes` callback.

For items that need their own behaviour, implement `IAlmanacDefined` and/or `IChemicalRoleDefined` directly. The definitions pass stamps the item type onto the entry and lets an explicit role override inference.

## Registering a recipe

Use `AlchemyCore.Result(outputType)` to begin a chain and `.From(inputType, variants...)` to add one or more recipe variants for an input.

```csharp
AlchemyCore.Result(ModContent.ItemType<MySolution>())
    .From(ItemID.BottledWater,
        new BrewRecipe(
            ComponentMatcher.Of(ItemID.Mushroom, 1, maxPotency: 3),
            ItemID.Gel)
        {
            Potency = 2,
            DurationSeconds = 90,
            OutputStack = 1,
        });
```

A `BrewRecipe` can author:

| Property | Meaning |
| --- | --- |
| `Components` | Required component matchers |
| `OutputStack` | Output stack before the station/player output multiplier |
| `InputStack` | Input items consumed per batch; 0 derives the cost |
| `CustomOutput` | Optional custom output-item factory |
| `Potency` | Brew potency at the recipe's minimum component levels; 0 derives it from composition |
| `StrengthPercent` | Strength at the authored potency; 0 uses the potency curve |
| `DurationSeconds` / `DurationTicks` | Authored duration; ticks override seconds |
| `MaxOreTier` | Override for a gated Spelunker effect |
| `InputInfusion` | Required infusion on the input item instance |
| `OutputInfusion` | Infusion stamped onto the output; skips brew branding |
| `ReturnsBottle` / `ReturnsBucket` | Optional container-return overrides |
| `SuppressValidation` | A justification that excludes this variant from recipe validation |

When `From(int[] inputs, ...)` is used, the first input is the authored baseline for the variants. Additional inputs are adjusted for their solvent bonus by `BrewFormula`.

For a direct one-off registration, create an `AlchemyRecipe` and call `AlchemyCore.Register`. This allows additional recipe properties such as `DynamicComponents` and `Accepts` to be set explicitly.

## Component groups

A named `AlchemyComponentGroup` represents the set of item types one component matcher accepts. Use groups when a recipe should accept alternatives rather than enumerating one recipe for every item.

`AlchemyRecipeGroups` defines shared groups such as `AnyOre`, `AnyEvilOre`, `AnyHerb`, `Mushroom`, `AnyMineralSalt`, `AnyAcid`, `AnyAlkali`, `Iron`, `Silver`, `GoldOre`, `AnyStandardFish`, `Critters`, `Clays`, `AnySoil`, `AnyButterfly`, `AnyBaseBottle`, `ShiverthornOrWaterleaf` and `SpecularFishOrMoonglow`.

The groups are declared before their members are filled because mod item type IDs are not available during static field initialization. `Populate()` fills them after content has loaded. It can also add a cross-mod item when the matching mod is available. Keep group population after recipe declarations and item autoload.

## Augmentation registration

An output can also declare augmentation steps:

```csharp
AlchemyCore.Result(ItemID.LesserHealingPotion)
    .Augment(ComponentMatcher.Of(ItemID.GoldOre, 2))
    .Amplify(+30);
```

The component matchers determine which item(s) can augment that potion. The returned `AugmentStep` supports `Amplify`, `Potency`, `Buff`, `Stat`, `Effect<T>`, `Heal`, `Mana`, `Detour`, `Custom` and `Repeat`. Calls are recorded and run in order when the augmentation is applied. See [Brew Composition and Augmentation](Brew-Composition-and-Augmentation) for repeat and dilution rules.

## Recipe validation

`AlchemyRecipeValidator.Run()` is a report-only consistency check. It does not repair or remove recipes. The current checks include:

| Finding | What it reports |
| --- | --- |
| `Suppressed` | A recipe variant deliberately excluded from checks, with its `SuppressValidation` explanation |
| `Duplicate` | A recipe repeats the same input/component signature and produces the same output as an earlier recipe |
| `Conflict` | A recipe repeats an input/component signature but points to a different output |
| `PrincipleMismatch` | A principled output does not overlap the principle resolved by the ingredients |
| `UnprincipledPotion` | A potion is produced by a refinement composition with no principle |
| `UnbrewedSolventPrinciple` | A solvent has a principle but no producing recipe whose primary solute has a principle |
| `SolventChainDepth` | A principled solvent chain exceeds the configured maximum depth of three |

For a group matcher, validation tests the first member as its baseline and then tests each other group member substituted into that slot. That helps find group alternatives that resolve to a different principle from the baseline.

Duplicate signatures are based on input type/infusion and a sorted set of component matcher signatures (group or exact type, minimum/maximum potency and infusion). `SuppressValidation` is intended for documented exceptions, not as a general way to hide ordinary recipe problems.

## Cross-mod integration

`ChemistryRecipeSystem.CrossMod.cs` contains a Spirit Reforged registration path. It resolves the required item IDs by internal name and skips that content block if a required item is missing. It also attempts to register runtime effect behaviours for Spirit Reforged's flight buff and Quench buff.

The file contains a `RegisterCalamity()` method and example recipes, but the call to it in `PostSetupContent` is currently commented out in the supplied source. Those recipes should therefore be considered present in the source but **not active through the current registration lifecycle**.

`CrossModStatBehavior` is a reusable adapter for a public float field on another mod's `ModPlayer`. It resolves the external type and field by reflection, writes during `ApplyPreEquips`, and logs a warning/no-ops when the expected field cannot be found. `QuenchHook` similarly uses reflection to subscribe to Spirit Reforged's `ModifyBuffTime` event; it is removed during unload.

## Practical checks when adding content

- Register all item roles and Almanac metadata before relying on inferred roles or composition.
- Register every ordinary recipe before calling `AlchemyCore.AddPotencySteps()`.
- Populate component groups only after item type IDs are valid.
- If you use an infused input or component matcher, confirm the relevant item instance actually carries that infusion; `None` means plain/uninfused.
- If a solute uses more than one item per potency level, set `StackPerPotency` in its Almanac entry and make sure expected recipes account for the resulting cost.
- Use `OutputStack`, `InputStack`, duration and strength overrides intentionally; values omitted by a variant are derived by the formula.
- Run `AlchemyRecipeValidator.Run()` after registration and review each finding, including suppressed entries.
- When a registry is mutated after a cached view has been built, invalidate the corresponding cache (`AlchemyIngredients.Clear()` or `AlmanacIndex.Invalidate()`) as appropriate.

## File map

| File | Authoring responsibility |
| --- | --- |
| `ChemicalItem.cs` | Data-driven chemical item base classes and role/Almanac interfaces |
| `Almanac.Core.cs` | Authored metadata definitions, registry, glossary chapters |
| `AlchemyCore.cs` | Recipe declarations, matchers, registration, result resolution and automatic potency-step registration |
| `AlchemyRecipeGroups.cs` | Named component groups and their population |
| `ChemistryRecipeSystem.cs` | Built-in recipe registration and lifecycle ordering |
| `ChemistryRecipeSystem.CrossMod.cs` | External mod recipe and effect integration |
| `AlchemyRecipeValidator.cs` | Report-only consistency validation |
| `BrewComposition.cs` / `BrewFormula.cs` | Composition and output formula |
| `Augmentation.cs` | Augmentation builder and acceptance rules |
| `Brewing/` | Brew payloads, effect application and modifier registration |

## Related pages

- [Alchemy System](Alchemy-System)
- [Chemical Components](Chemical-Components)
- [Alchemy Station and Recipe Resolution](Alchemy-Station-and-Recipe-Resolution)
- [Brewing Effects and Modifiers](Brewing-Effects-and-Modifiers)
