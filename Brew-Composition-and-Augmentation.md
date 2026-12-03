A recipe determines whether a combination is valid. A `BrewComposition` describes the alchemical result of that combination: its primary and secondary principles, potency, net temperaments, net traits and derived category. `BrewFormula` then uses that composition to build a potion output.

## BrewComposition

`BrewComposition` is a value record containing:

| Field | Meaning |
| --- | --- |
| `Input` | Item type in the input slot |
| `PrimarySolute` | Item type whose principle won the primary-solute selection, or 0 when none was selected |
| `Potency` | Consumed level of the primary solute, or the highest considered level when no primary solute exists |
| `Principle` | Resolved primary principle |
| `SecondaryPrinciples` | Other principles carried into the mixture, unless inhibited |
| `Temperaments` | Net result of the ingredient temperament counts |
| `Traits` | Net result of the ingredient trait counts |
| `Category` | Derived station/brew category |

`BrewCompositions.Of` takes the input, component types and consumed component levels. The levels supplied by the recipe resolver are important: a large stack does not automatically contribute its entire potency if the matcher only consumes a lower level.

## Primary and secondary principles

The composition resolver chooses a primary solute from the ingredients with a non-`None` principle. The solute at the highest consumed potency wins. If potency is tied, a candidate that shares the input's principle is preferred over a current primary candidate that does not share it.

There are two special input cases:

- **Solution input:** the input is being augmented. Its principle remains the resolved principle; component principles are not allowed to replace it. The component principles become secondary principles.
- **Solute input:** the input participates in the solute competition itself. It is not treated as a solvent carrying an independent input principle.

When there is no selected primary solute, the input's principle becomes the resolved principle. `SecondaryPrinciples` is the union of the input and component principles with the resolved principle removed. If the net traits include `Inhibitor`, the secondary-principle set is cleared entirely.

## Temperament and trait netting

The resolver counts each flag contributed by the input and components, then nets the paired qualities.

### Temperaments

| Pair | Rule |
| --- | --- |
| `Acidic` / `Alkaline` | The more numerous side survives; a tie removes both |
| `Volatile` / `Kinetic` | The more numerous side survives; a tie removes both |
| `Catalytic` / `Inert` | Any `Inert` removes `Catalytic`; otherwise any `Catalytic` survives |

The last pair is not a simple count comparison: a single `Inert` suppresses `Catalytic`, regardless of the number of Catalytic sources.

### Traits

| Trait pair or flag | Rule |
| --- | --- |
| `Flammable` / `Cryogen` | The more numerous side survives; a tie removes both |
| `Oxidizer` | Survives if any ingredient has it |
| `Inhibitor` | Survives if any ingredient has it; also clears secondary principles |

These net rules only affect the `BrewComposition` data. Other systems may use the resulting values for their own effects or presentation.

## Derived categories

`BrewCategory` is calculated from the input role, whether components are present, whether a component is a finished solution, and the resolved principle. It is not a player-selected mode.

| Category | Meaning |
| --- | --- |
| `None` | No valid input type or no component types were supplied |
| `Synthesis` | A non-solution, non-solute input with components resolves to a principle |
| `Augmentation` | The input role is `Solution` |
| `Refinement` | A normal solvent input produces a composition with no resolved principle |
| `Mixture` | The input role is `Solute` |
| `Transmutation` | A solvent input has at least one finished `Solution` in its component slots |

The resolver checks the special input categories first: augmentation, then mixture, then transmutation; otherwise the remaining composition is refinement or synthesis depending on whether it resolved a principle.

## Brew potency and formula inputs

`BrewContext` passes four pieces of data to the output factory:

- `Composition`: the derived composition.
- `ExtraLevels`: the total consumed component levels above the recipe's minimum component demand.
- `Input`: the actual input item instance (null in previews).
- `Components`: the actual component item instances (null in previews).

For a brewed potion, `BrewFormula` resolves its starting potency as follows:

1. Use `BrewRecipe.Potency` when the recipe explicitly authors one.
2. Otherwise derive the authored baseline from the composition potency minus `ExtraLevels`, with a minimum of 1.
3. Add `ExtraLevels` and the solvent bonus difference between the actual input and the input for which the variant was authored.
4. For transmutation, do not let the result fall below the highest potency of a dissolved brewed solution.

A principle-bearing solvent adds one potency level (`PRINCIPLED_SOLVENT_BONUS = 1`). An unprincipled solvent adds none. When a single variant is registered for multiple input types, the first input in the array is the authored baseline; the others are adjusted by their solvent bonus relative to that first input.

If an output has a vanilla buff, its brew uses that buff as the base effect. If it is a healing or mana potion, its brew uses the virtual `Restoration` effect instead. Items with neither a buff nor a restore value are not branded as brewed potions by `BrewFormula`.

## Potency curve

`BrewTuning` currently uses a simple curve:

| Potency | Strength | Stock duration multiplier |
| ---: | ---: | ---: |
| 1 | 80% | 0.78× |
| 2 | 90% | 0.96× |
| 3 | 100% | 1.14× |
| 4 | 110% | 1.32× |
| 5 | 120% | 1.50× |

Strength is `70 + potency * 10`. Duration scale is `0.6 + potency * 0.18`, applied to the potion's stock duration. Brewed buff duration has a minimum of 60 ticks. For restorative effects there is no timed buff duration; strength scales the item's instant life/mana restore instead.

`BrewTuning.Shift` moves an effect to another potency level. Strength changes by 10 percentage points per level, while duration is adjusted by the ratio between the two duration scales. Default effect parameters are recalculated when they still match the previous potency's defaults; a parameter that was deliberately detoured is retained.

A `BrewRecipe` can override the baseline with `StrengthPercent`, `DurationSeconds` or `DurationTicks` (`DurationTicks` takes precedence). `MaxOreTier` overrides the effect parameter used by the Spelunker behaviour.

## Augmentations

An augmentation takes a finished brewed potion as its input and outputs the same item type with edits applied to the existing brew. `AlchemyCore.Result(output).Augment(components...)` registers the augmentation and returns an `AugmentStep` builder.

The builder can:

- `Amplify(...)` an existing effect's strength.
- `Potency(levels)` move the primary effect along the potency curve.
- `Buff(baseBuff, potency, durationTicks)` add or replace an additional buff effect.
- `Stat(...)` add a timed built-in `BrewStat` modifier.
- `Effect<T>(...)` add a custom timed `BrewEffect`.
- `Heal(...)` or `Mana(...)` add a flat restoration amount.
- `Detour(...)` edit an effect's `EffectParams`.
- `Custom(...)` run an arbitrary `BrewBuilder` edit.
- `Repeat(times)` set the number of times the same augmentation can be applied.

Edits execute in declaration order. The augmentation copies the carried `PotionBrew` before changing it; it does not mutate the source potion's payload.

### Repeat limits and dilution

An ordinary augmentation can be applied once by default. If it increases potency, it may repeat until the potion reaches potency 5 unless `Repeat(times)` supplies a smaller limit. An augmentation is refused when the input has no active brew payload or when its potency delta would take a potency-5 potion higher.

The first two recorded augmentation stages are free. Every later recorded augmentation stage reduces the primary effect's potency by one. Potency-step augmentations are deliberately excluded from the stage count and do not trigger dilution.

Each augmentation is recorded using a stable key derived from the output item and its component matchers. This key lets the brew remember which augmentations it has already received.

## Automatic potency steps

After all recipes have been registered, `AlchemyCore.AddPotencySteps()` creates a potency-step augmentation for each non-potion ingredient used by each brewed potion recipe, unless an explicit augmentation for that same output/component already claims it.

A potion at potency `P` then requires that ingredient at level `P + 1` to gain one more potency. The generated step consumes exactly that level, adds one primary potency, and is not counted as an augmentation stage. This method should run once, after ordinary recipe registration is complete.

## Related pages

- [Alchemy Station and Recipe Resolution](Alchemy-Station-and-Recipe-Resolution)
- [Brewing Effects and Modifiers](Brewing-Effects-and-Modifiers)
- [Alchemy Authoring and Integration](Alchemy-Authoring-and-Integration)
