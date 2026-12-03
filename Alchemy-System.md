The alchemy system turns Terraria items into authored chemical ingredients, matches those ingredients against registered recipes, and builds outputs whose chemical composition can affect the strength and behaviour of brewed potions.

This page is the entry point. The linked pages cover the rules in more detail:

| Page | Read it for |
| --- | --- |
| [Chemical Components](Chemical-Components) | Solutes, solvents, solutions, principles, temperaments, traits, potency and infusion |
| [Alchemy Station and Recipe Resolution](Alchemy-Station-and-Recipe-Resolution) | Station modes, accepted slots, recipe matching, ingredient costs and output resolution |
| [Brew Composition and Augmentation](Brew-Composition-and-Augmentation) | How ingredients resolve into a composition, how potency scales, and how potions are augmented |
| [Brewing Effects and Modifiers](Brewing-Effects-and-Modifiers) | Potion payloads, effect behaviours, timed modifiers, runtime application and persistence |
| [Almanac and Discovery](Almanac-and-Discovery) | Ingredient/recipe indexes, entry metadata, discovery and glossary data |
| [Alchemy Authoring and Integration](Alchemy-Authoring-and-Integration) | Registering ingredients, groups, recipes and effects; validation and cross-mod support |

## The big idea

Alchemy is built around the relationship between an **input**, its **components**, and a registered **output**. The item types themselves carry or imply roles and alchemical metadata. A recipe says which input and component combination is accepted. The resolver then calculates the potency levels actually consumed, derives a `BrewComposition`, and invokes the recipe's output factory.

For potion outputs, the resulting item can carry a `PotionBrew` payload. That payload stores the potion's principle, primary and additional effects, timed modifiers, extra restoration, and augmentation history. When consumed, the item's brew is handed to the player's alchemy effect tracker.

```text
Item metadata and roles
        |
        v
Station accepts input + components
        |
        v
AlchemyCore.Resolve
  - match input and component slots
  - calculate costs and consumed potency
        |
        v
BrewCompositions.Of
  - resolve principle, secondary principles,
    temperaments, traits, potency and category
        |
        v
BrewFormula / augmentation factory
  - create output item
  - attach PotionBrew when applicable
        |
        v
BrewGlobalItem.OnConsumeItem
        |
        v
AlchemyEffectPlayer + effect behaviours
```

The composition calculation is deliberately separate from recipe matching: `BrewCompositions` reads item roles and Almanac metadata, not the recipe registry. The recipe resolver supplies the actual consumed component levels when it builds a matched output.

## Core vocabulary

- **Solute**: a substance placed in a component slot. A solute with no `Principle` is a **reagent**.
- **Solvent**: the input used to dissolve or combine solutes.
- **Solution**: a finished output. In a station input slot it can be the target of an augmentation; in a solvent-mixture component slot it can be dissolved into another solvent.
- **Principle**: the alchemical domain carried by an ingredient or solution, such as Vital, Specular, Martial or Bane.
- **Temperament**: one of six fundamental chemical flags. The composition system nets opposing pairs against one another.
- **Trait**: an additional chemical quality, such as Flammable or Inhibitor.
- **Potency**: the 1–5 level derived from an ingredient stack and its `StackPerPotency` value. This is separate from the Almanac's display star rating.
- **Infusion**: a per-instance temperament stored on certain bottled solvents. Recipes can require a particular infusion.
- **Augmentation**: a recipe that uses a finished potion as its input and edits its carried brew.

See [Chemical Components](Chemical-Components) for the complete metadata model and [Brew Composition and Augmentation](Brew-Composition-and-Augmentation) for the resolution rules.

## The system's responsibilities

### Recipe registry and resolution

`AlchemyCore` is the central registry. Recipes are registered by output through `AlchemyCore.Result(output).From(input, ...)`, or directly as `AlchemyRecipe` instances. `AlchemyCore.Resolve` checks all registered recipes and returns an `AlchemyResolution` containing the recipe, output, composition, input cost, component costs, required potencies and any useful stack shortfall.

Component matchers describe an unordered set of required slots. They can match one exact item type or a named `AlchemyComponentGroup`, and can additionally specify an infusion and a potency range.

### Composition and output construction

`BrewCompositions` resolves the ingredients' alchemical properties. `BrewFormula` uses that result, the recipe's authored values and the extra potency levels consumed to build the final output. For potion items, the formula may add a `PotionBrew` to the item through `BrewGlobalItem`.

### Brewing at use time

`BrewGlobalItem` stores the per-item brew payload and transfers its effects and modifiers to `AlchemyEffectPlayer` when the item is consumed. `EffectBehaviors` maps a buff ID to the code that applies and describes that effect. `BrewModifiers` does the same for timed player-stat modifiers and custom `BrewEffect` types.

### Almanac metadata and discovery

`AlmanacEntryRegistry` provides item metadata used by potency, composition and presentation. `AlmanacIndex` exposes registered recipes to the Almanac, while `AlmanacDiscoverySystem` tracks which outputs and materials have been discovered in the current world.

## Station modes at a glance

The station's mode is an **acceptance layout**, not a recipe selector. `AlchemyStationRules` defines three modes:

| Mode | Input slot | Component slots |
| --- | --- | --- |
| `Solution` | Solvent or finished solution | Solutes |
| `SolventMixture` | Solvent | Solutes, plus up to two solvent/solution components |
| `SoluteMixture` | Solute | Solutes |

A solution in a component slot is treated as a liquid that can be dissolved by the input solvent. This is the basis of `BrewCategory.Transmutation`.

The uploaded source archive contains the station's acceptance and bottle-return helpers, but not the station tile, inventory UI or interaction layer. Those presentation and inventory details are therefore outside the scope of these pages. See [Alchemy Station and Recipe Resolution](Alchemy-Station-and-Recipe-Resolution) for the logic that is present.

## Registration lifecycle

`ChemistryRecipeSystem.PostSetupContent` registers the system in a deliberate order:

1. `AlmanacDefinitions.Register()` loads curated vanilla metadata and metadata/roles declared by mod items.
2. Solvent, solute, solution, bucket, miscellaneous and weapon recipes are registered.
3. Spirit Reforged recipes and behaviours are registered when that mod is loaded.
4. `AlchemyCore.AddPotencySteps()` creates the automatic ingredient-to-potency augmentation steps after all ordinary recipes have been registered.
5. `AlchemyRecipeGroups.Populate()` fills the named component groups after content types are available.

Do not move the group population or potency-step generation earlier without checking the type and recipe dependencies. Several caches and inferred roles depend on the complete recipe registry.

## What this system is not

This alchemy layer is the item/recipe/potion system under `TrelamiumIII.Core.Alchemy`. It should not be conflated with the world-interaction chemistry that applies NPC afflictions or reacts chemical payloads against residues. The wiki's [Cross-System Chemical Reactions](https://github.com/itswymsical/TrelamiumIII/wiki/Cross%E2%80%90System-Chemical-Reactions) page documents those world systems and how they connect to liquids, fields and residues.

The custom liquid implementation is separately documented in [Liquid Overview](Liquid-Overview). Alchemy recipes can use bottled liquids and solutions, but the liquid simulation itself is not implemented by the files in this alchemy archive.

## Code map

| File | Responsibility |
| --- | --- |
| `AlchemyCore.cs` | Recipe/result registry, matcher and resolution data types, ingredient cache |
| `ChemicalRole.cs` | Role inference/registration, role and quality tooltips, temperament/trait glyph helpers |
| `ChemicalItem.cs` | Data-driven chemical item base class and role interfaces |
| `Almanac.Core.cs` | Temperaments, traits, principles, Almanac entries/index/definitions and glossary notes |
| `AlmanacDiscoverySystem.cs` | Per-world recipe and ingredient discovery, saving and multiplayer sync |
| `AlmanacLexicon.cs` | Almanac lexicon data |
| `AlchemyStationRules.cs` | Station-mode input and component acceptance |
| `AlchemyRecipeGroups.cs` | Named groups accepted by component matchers |
| `AlchemyRecipeValidator.cs` | Report-only recipe and principle consistency checks |
| `BrewComposition.cs` | Composition and category resolution |
| `BrewFormula.cs` | Recipe output and potency formula |
| `Augmentation.cs` | Brew augmentation declarations and application rules |
| `SolutePotency.cs` | Stack-to-potency and per-batch stack cost |
| `SolutionInfusion.cs` | Per-instance bottled-solvent infusion and optional visuals |
| `ChemistryRecipeSystem.cs` and `ChemistryRecipeSystem.CrossMod.cs` | Built-in and cross-mod recipe registration |
| `Brewing/` | Brew payloads, modifiers, player runtime and effect behaviours |

## Source scope

These pages are based on the `Alchemy.zip` source supplied for this documentation pass. That archive contains the core alchemy and brewing files listed above; it does not contain every item definition, station UI class, Almanac UI renderer, or the separate liquid implementation. Where those pieces are absent, this wiki describes the contracts exposed by the supplied code rather than speculating about omitted implementation details.
