The station rules define which roles can occupy the input and component slots. The recipe resolver then matches those slotted item instances against the central recipe registry, determines the per-batch costs, and constructs the output.

The source archive includes `AlchemyStationRules`, `StationBottles`, `AlchemyCore`, `AlchemyRecipe`, `ComponentMatcher` and `AlchemyResolution`. It does not include the station tile or inventory UI, so this page documents the acceptance and resolution logic rather than the omitted interface.

## Station modes

`AlchemyStationMode` selects a slot layout. The selected mode does not change recipe matching: the station uses it to decide which items the slots accept, while `AlchemyCore.Resolve` only checks the recipe and the supplied items.

| Mode | Input slot | Component slots |
| --- | --- | --- |
| `Solution` | `Solvent` or `Solution` | `Solute` only |
| `SolventMixture` | `Solvent` only | Any number of solutes, plus at most two `Solvent`/`Solution` liquid components |
| `SoluteMixture` | `Solute` only | `Solute` only |

A component that is a finished `Solution` is considered a liquid. In `SolventMixture` mode, the input solvent can dissolve it back into a component contribution. This is one of the conditions that produces `BrewCategory.Transmutation`.

`AlchemyStationRules.NextMode` cycles through the declared modes and returns the next mode that accepts the current input and components. If none of the other modes accepts the current contents, it leaves the mode unchanged.

## How a recipe is defined

A `BrewRecipe` is one variant for one output and one input type. `AlchemyCore.Result(output)` starts a result chain; `.From(input, variants...)` registers the variants. The same output can have several input types and several variants per input.

At its core, an `AlchemyRecipe` describes:

- `InputType` and optional `InputInfusion`.
- One to three component matchers (the matcher code is not tied to slot order).
- Optional `DynamicComponents`, which can replace the ordinary matcher list based on the input item instance.
- Optional `Accepts` predicate for additional input-specific restrictions.
- `InputStack` override, output type, output factory and optional bottle/bucket return overrides.

Component arrays are matched as an **unordered multiset**. The order in which the player places ingredients in component slots does not have to match the order in the recipe declaration. Duplicate component requirements are allowed.

## Component matchers

`ComponentMatcher` can describe either an exact item type or an `AlchemyComponentGroup`.

| Matcher form | Purpose |
| --- | --- |
| `new ComponentMatcher(itemType)` or implicit conversion from an item type | Exact item type at potency 1, uninfused |
| `ComponentMatcher.Of(itemType, minPotency, infusion, maxPotency)` | Exact item type with potency and optional infusion constraints |
| `ComponentMatcher.Infused(itemType, infusion)` | Exact type requiring a particular infusion |
| `ComponentMatcher.Of(group, min, max)` | Any member of a named group at the requested potency |
| `matcher.AtLevel(level)` | Same item/group rule, but both minimum and maximum are exactly this level |

The constructor clamps the minimum to 1–5 and the maximum to at least the minimum and at most 5. When no maximum is specified, the matcher is fixed at its minimum level. A ranged matcher (`MaxPotency > MinPotency`) can consume a higher level than the minimum.

## Resolution sequence

`AlchemyCore.Resolve(input, components)` evaluates the recipes in registration order:

1. **Input check.** The input must exist, match `InputType` and match `InputInfusion`. An authored `Accepts` predicate must also pass.
2. **Slot count check.** The number of non-empty component slots must exactly equal the number of component matchers for that recipe.
3. **Assignment.** Each matcher claims one compatible slot. A compatible item must match the exact type or group and the required instance infusion.
4. **Potency check.** The slotted stack must provide at least the matcher minimum. The level actually consumed is clamped to the matcher's minimum/maximum range.
5. **Cost check.** The input and every claimed component must have enough items to pay the per-batch costs.
6. **Recipe ranking.** Among matching recipes, the one with the greatest sum of minimum component potencies wins. A tie goes to the first recipe registered.
7. **Output construction.** The resolver creates a `BrewComposition` from the actual consumed levels and invokes the chosen recipe's output factory.

### Which matcher claims which slot?

Before assigning slots, the recipe sorts its matchers by specificity. Lower `Specificity` values are assigned first: exact item matchers score 1, while group matchers score the number of member item types in the group. An exact matcher therefore outranks a group with more than one member; a one-member group ties an exact matcher. Among equal-specificity matchers, the higher minimum potency is assigned first. This prevents a broad or low-demand matcher from claiming the only slot that can satisfy a narrower or more demanding requirement.

### Stack shortfalls

When the item types and slot arrangement fit a recipe but a stack is below the required cost or potency, `TryMatch` performs a second assignment while ignoring the potency requirement. It retains the expected costs and potencies and reports the first insufficient stack as an `AlchemyShortfall`.

If no recipe matches, `AlchemyResolution.Found` is false, but the returned resolution can still include a composition for the slotted items and the first detected shortfall. A non-potency mismatch (wrong type, infusion or slot count) does not produce a stack shortfall.

## Potency and per-batch costs

`SolutePotency.LevelOf(item)` is derived from the stack size and `AlmanacEntry.StackPerPotency`, clamped to 0–5. Each claimed component slot consumes:

```text
component cost = consumed potency level * StackPerPotency
```

For the input slot, the default input cost is one potency-level stack when the input is a `Solute`; for all other input roles it is one item. `BrewRecipe.InputStack` overrides this when it is greater than zero.

A recipe component matcher normally consumes exactly its minimum potency. When its maximum exceeds its minimum, the resolver consumes the actual slot level up to that maximum. The levels above the recipe's minimum are passed to `BrewFormula` as `BrewContext.ExtraLevels` and can raise the brew's potency.

`AlchemyResolution` exposes:

- `InputCost`: items consumed from the input per batch.
- `ComponentCosts`: items consumed from each component slot per batch; unclaimed slots are zero.
- `RequiredPotencies`: consumed/required potency levels aligned to component slots; unclaimed slots are zero.
- `Shortfall`: the first detected underfilled stack when no recipe matches.
- `Composition`: the derived composition, including when no recipe matches.

`MaxBatches(input, components)` estimates the number of batches supported by the available input and component stacks. **It clamps its result to at least 1**, including when the available stacks do not cover a full batch; use `Found`, `InputCost` and `ComponentCosts` when determining whether a resolved batch can actually be paid for. The resolver also exposes `CostFor(slotIndex)` and `RequiredPotencyFor(slotIndex)` for slot-aligned lookups.

## Output stack, brew time and containers

`BrewRecipe.OutputStack` is the created stack size before any station/player output multiplier. `AlchemyResolution.BrewTicks(speed)` reads the output's Almanac `BrewTicks` (or `AlmanacEntry.DefaultBrewTicks`) and divides by the supplied speed, with a minimum of one tick. The batch size does not change this brew time.

Bottle and bucket return behaviour can be explicit or inferred:

- `ReturnsBottle` uses `BrewRecipe.ReturnsBottle` when supplied. Otherwise, a non-Bottle solvent input that produces a solute returns its bottle.
- `ReturnsBucket` uses `BrewRecipe.ReturnsBucket` when supplied. Otherwise, a non-empty-bucket solvent input that produces a solute returns its bucket.

`StationBottles.Capacity` reports how many Bottles the return slot can still hold. `StationBottles.Deposit` deposits a requested number, clamped to that capacity, into the slot. These helpers only model a single Bottle return slot; the uploaded file does not include the complete station inventory implementation.

## Example

```csharp
AlchemyCore.Result(ModContent.ItemType<MyTonic>())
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

This declares a tonic made from Bottled Water, Mushroom and Gel. The Mushroom matcher accepts levels 1–3, while Gel uses the default fixed level 1. The exact strength/duration result is then determined by `BrewFormula` and `BrewTuning`; see [Brew Composition and Augmentation](Brew-Composition-and-Augmentation).

## Related pages

- [Chemical Components](Chemical-Components)
- [Brew Composition and Augmentation](Brew-Composition-and-Augmentation)
- [Alchemy Authoring and Integration](Alchemy-Authoring-and-Integration)
