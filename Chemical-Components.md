The alchemy system describes an item through several independent kinds of metadata. Its **role** determines where it belongs in the station. Its **principle**, **temperaments** and **traits** describe its alchemical character. Its **stack size** determines its station potency. Some bottled solvents can also carry a per-instance **infusion**.

## Chemical roles

`ChemicalRole` identifies the station role of an item:

| Role | Meaning | Station use |
| --- | --- | --- |
| `None` | Not identified as an alchemical item | No chemical slot role |
| `Solute` | A substance; a solute with no principle is a reagent | Component slot, or input in `SoluteMixture` mode |
| `Solvent` | A solvent | Input slot; also a liquid component in `SolventMixture` mode |
| `Solution` | A terminal/finished output | Input slot for augmentation; liquid component in `SolventMixture` mode |

A reagent is not a fifth role. `ChemicalRoles.IsReagent(itemType)` returns true when the item is a `Solute` whose Almanac `Principle` is `None`.

### Authored and inferred roles

An item can declare its role by implementing `IChemicalRoleDefined`. `ChemicalItem`, `SoluteItem`, `SolventItem` and `SolutionItem` provide a convenient data-driven route for doing so. `AlmanacDefinitions.RegisterItemDefined` collects these roles after item types have been assigned.

If no authored role exists, `ChemicalRoles.Of(itemType)` infers one from recipe usage. The inference order is:

1. An item used as an input or produced by a recipe is treated as a `Solution` when Terraria recognises it as a managed potion.
2. An item used as a component is a `Solute`.
3. An item used as a recipe input is a `Solvent`.
4. An item produced by a recipe is a `Solution`.
5. Otherwise it remains `None`.

Authored roles override inference. The inferred results are cached, so recipe and role registration must be complete before relying on them. `ChemicalRoles.Clear()` drops both authored and derived role data on unload.

## Principles

`PrincipleType` is a flags enum. An item can carry one principle or a combination.

| Principle | Meaning in the source comments |
| --- | --- |
| `Vital` | Rejuvenation, life, growth |
| `Specular` | Lucid, revealing, insight |
| `Martial` | Strength, power, force |
| `Brisk` | Speed, dexterity, haste |
| `Fortune` | Luck, fortune, abundance |
| `Harmony` | Balance, harmony, binding |
| `Bane` | Decay, withering, unbinding |
| `None` | No principle; on a solute, this marks a reagent |

A solvent's principle is expected to be supported by a recipe that produces it from a principled solute. `AlchemyRecipeValidator` checks for principled solvents that have no such producing recipe.

The principle is not simply the sum of every ingredient principle. It is resolved from the primary solute (see [Brew Composition and Augmentation](Brew-Composition-and-Augmentation)). Other principles can become secondary principles, unless an Inhibitor trait suppresses them.

## Temperaments

`Temperament` is a flags enum describing the six fundamental chemical qualities. The source explicitly notes that these bit values are saved with infusions and therefore must not be changed casually.

| Temperament | Meaning in the source comments | Opposed to |
| --- | --- | --- |
| `Acidic` | Breaks down other compounds | `Alkaline` |
| `Alkaline` | Binds compounds together or neutralizes acids | `Acidic` |
| `Volatile` | Evaporates easily or is unstable | `Kinetic` |
| `Kinetic` | Reacts with other compounds to release energy (heat, light, etc.) | `Volatile` |
| `Catalytic` | Enables or accelerates reactions | `Inert` |
| `Inert` | Refuses to react; can stabilize mixtures or dilute reactions | `Catalytic` |

The composition resolver tallies these qualities across the input and components. `Acidic`/`Alkaline` and `Volatile`/`Kinetic` cancel by count: the more numerous side survives, while a tie produces neither flag. For the `Catalytic`/`Inert` pair, any `Inert` presence takes precedence and removes `Catalytic`; otherwise any `Catalytic` survives.

## Chemical traits

`ChemicalTrait` adds qualities that sit beside the fundamental temperaments. The source describes them as flavour rather than fundamentals.

| Trait | Composition behaviour |
| --- | --- |
| `Flammable` | Nets against `Cryogen` by count |
| `Cryogen` | Nets against `Flammable` by count |
| `Oxidizer` | Additive: present in the result if any ingredient has it |
| `Inhibitor` | Additive; also clears all secondary principles from the composition |

`Oxidizer` is present in the enum and composition logic. In the current `ChemicalTypeInfo` tooltip lookup table, however, there is no authored label/colour entry for `Oxidizer`; it falls back to its enum name and the default white colour. The other three listed traits have explicit labels and colours.

## Potency and stack size

`SolutePotency` converts an item's stack into a level from 0 to 5:

```text
level = clamp(stack / StackPerPotency, 0, 5)
items consumed = level * StackPerPotency
```

`StackPerPotency` comes from the item's `AlmanacEntry`; it defaults to 1 and is clamped to at least 1 when read. A recipe component matcher has a minimum potency and an optional maximum potency. A normal exact matcher consumes its minimum level. A ranged matcher can consume a higher level up to its maximum; those extra consumed levels can raise the finished brew's potency.

For example, if an entry uses `StackPerPotency = 5`, a stack of 15 items represents potency 3 and a matcher consuming level 3 takes 15 items per batch.

The Almanac's `AlmanacPotency` is a separate 1–5 display rating. It does **not** determine the stack-derived station potency. `StackPerPotency` is the field that controls how many items make one station level.

See [Alchemy Station and Recipe Resolution](Alchemy-Station-and-Recipe-Resolution) for how the level turns into a recipe cost.

## Infusion

`SolutionGlobalItem` stores an instance-level `Temperament` infusion on bottled water and bottled honey. `Temperament.None` means plain, uninfused liquid. Infused and plain items cannot stack together; two liquids stack only when their infusion values match.

A recipe can require an input infusion through `BrewRecipe.InputInfusion`, or a component infusion through `ComponentMatcher.Infused(itemType, infusion)` / the matcher constructor. The matcher checks the item instance's infusion as well as its type. A plain matcher (`Temperament.None`) only accepts an uninfused item.

A recipe can also assign `BrewRecipe.OutputInfusion`. In that case `BrewFormula` stamps the infusion onto the output when the output supports `SolutionGlobalItem`, then returns without adding a potion-brew payload. The implementation has per-item storage, stacking, saving, networking and tooltip support. The source comments say the stock infusion-visual registration is currently parked; the hooks for optional sprite/shader overrides remain wired.

`ChemicalRoles.TemperamentsOf(item)` returns the instance infusion when present; otherwise it uses the item's Almanac temperaments. This means an infusion replaces the type-level temperament set for that instance rather than being merged into it.

## Chemical item data classes

`ChemicalItem` is a behaviour-light `ModItem` base class for alchemy items whose properties can be supplied as data. It exposes fields for item dimensions, rarity, value, texture, defaults callback, vanilla recipe callback, legacy names, Almanac rating, stack-per-potency, brew ticks, temperaments, traits, principle, Almanac rarity, hidden state and description key.

Its role-specific subclasses are:

- `SoluteItem`: always declares `ChemicalRole.Solute`.
- `SolventItem`: always declares `ChemicalRole.Solvent`.
- `SolutionItem`: always declares `ChemicalRole.Solution`.

Items can instead implement `IAlmanacDefined` and/or `IChemicalRoleDefined` directly when they need custom behaviour or a different item base class.

## Presentation helpers

`ChemicalRoleTag` adds the role and its qualities to the tooltip, and draws one quality glyph on the inventory slot. `ChemicalGlyphs.Flags` enumerates each set flag; `ChemicalGlyphs.Icon` returns a glyph only for a single flag with an available asset. Combined flags do not have a single combined glyph.

`ChemicalTypeInfo` maps temperament and trait flags to display labels and colours. `PrincipleColors` maps each single principle to its Almanac badge colour; `None`, combined principles and unlisted values use the neutral colour.

## Related pages

- [Alchemy System](Alchemy-System)
- [Brew Composition and Augmentation](Brew-Composition-and-Augmentation)
- [Almanac and Discovery](Almanac-and-Discovery)
