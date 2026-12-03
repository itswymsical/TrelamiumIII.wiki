The Almanac uses the alchemy registries as its source of truth for ingredient and recipe indexes. It adds authored metadata and per-world discovery state on top of the recipe system.

The supplied source contains the entry model, registries, index helpers, discovery persistence/networking and glossary chapter metadata. It does not contain the complete Almanac UI renderer.

## AlmanacEntry

An `AlmanacEntry` is keyed by an item type and stores the descriptive and alchemical metadata for that item.

| Field | Purpose |
| --- | --- |
| `ItemType` | Registry key, stamped by the definitions system for item-defined entries |
| `AlmanacPotency` | Display star rating, 1–5; 0 means unrated and draws no stars |
| `StackPerPotency` | Items required for one station potency level; defaults to 1 |
| `BrewTicks` | Base station brew time in ticks; defaults to 60 |
| `Temperaments` | Fundamental temperament flags |
| `Traits` | Additional chemical trait flags |
| `Principle` | Item's principle flags; `None` on a solute marks a reagent |
| `Rarity` | Almanac display rarity; defaults to the item's vanilla rarity |
| `DescriptionKey` | Optional localization sub-key for flavour text |
| `Hidden` | Whether an ingredient appears as `?` until obtained; defaults to true |

The Almanac's `AlmanacPotency` is a presentation rating. Station potency is derived separately from stack size and `StackPerPotency`; see [Chemical Components](Chemical-Components).

### Defaults for items without authored entries

`AlmanacEntryRegistry.For(itemType)` returns an authored entry when one exists. Otherwise it builds a default entry. Un-authored solvents and reagents receive a default Almanac rating of 1; other items remain unrated. The default entry determines ingredient status from the recipe registry, so it should not be requested before recipes have been registered: `AlchemyIngredients` caches the ingredient lists on first use.

`AlmanacEntryRegistry.TryGet` only succeeds for authored entries. `For` may return a generated fallback even when `TryGet` is false.

## Registering metadata

`AlmanacDefinitions.Register()` runs during `ChemistryRecipeSystem.PostSetupContent`. It registers:

1. The core bottled solvents and their default entries.
2. Curated vanilla ingredients and their temperament, trait, principle, rarity and rating metadata.
3. Entries and explicit chemical roles from mod items implementing `IAlmanacDefined` and/or `IChemicalRoleDefined`.

Mod items using the `ChemicalItem` base class implement these interfaces through the base class. Their public data fields are converted into an `AlmanacEntry` when definitions are registered.

`AlmanacFlavor` and `AlmanacIngredientInfo` resolve localized descriptions under the `Almanac.FlavorText` localization root, with legacy fallback roots retained by `AlmanacFlavor`.

## Ingredient index

`AlchemyIngredients` derives its ingredient set from the registered recipes:

- Every recipe input contributes an input type.
- Every exact component matcher contributes its exact type.
- Every group matcher contributes all member types in that group.

`AllIngredientTypes` is the combined set of inputs and components, filtered to valid types and sorted by display name. Hidden entries remain part of the index; discovery controls whether they are shown as their item or as `?`.

The helper exposes `IsInputType` and `IsSubstanceType` as separate checks. The latter refers to item types used by component slots, not a separate data file or manually curated category.

## Recipe index

`AlmanacIndex` provides read-only views over `AlchemyCore`:

- `AllOutputTypes`: distinct registered outputs, sorted by display name.
- `OutputsByCategory(category)`: outputs whose first registered recipe has that category.
- `RecipesProducing(outputType)`: all registered recipes for one output.
- `RecipesUsing(itemType)`: recipes that use an item as their input or in any component slot.
- `RecipesUsing(itemType, infusion)`: the same query restricted to the required infusion when one is supplied.
- `HasRecipeFor(outputType)`: whether any registered recipe produces the output.

For an output with multiple recipes, the **first registered recipe** determines the category used by the category index. Recipe order therefore has a presentation consequence as well as a matching tie-break consequence.

`AlmanacIndex.Invalidate()` drops its cached view after the recipe registry changes. The main recipe lifecycle builds the recipes before the Almanac index is expected to be queried.

## Discovery state

`AlmanacDiscoverySystem` tracks two per-world sets:

- **Unlocked outputs:** brewed recipe outputs discovered in the world.
- **Obtained ingredients:** alchemy input/component items obtained by the world.

`Unlock(itemType)` records a recipe output. `ObtainIngredient(itemType)` records a material. An ingredient is visible if its entry is authored with `Hidden = false` or it has been obtained; otherwise the index can show it as `?`.

`IngredientDiscoveryPlayer` checks the local player's inventory every 30 ticks. If it finds an alchemy input or component that has not already been recorded, it calls `ObtainIngredient`.

### Multiplayer and save format

Discovery changes are shared through the mod packet system. A client reports a new output or ingredient to the server; the server validates the item type against the current recipe/ingredient registries before broadcasting the discovery.

The two sets are saved with world data. Vanilla item types are saved as numeric IDs. Modded item types are saved as `ModName/ItemName` strings because modded numeric item IDs are not stable across reloads. World merging adds discoveries from the incoming world data to the current sets.

Developer helpers exist to unlock or lock all recipe outputs and ingredients. These bulk operations intentionally bypass the per-item discovery path to avoid firing a new-ingredient notification repeatedly.

## Glossary chapters

`AlmanacNotes` defines the six glossary chapters and how each should render:

| Chapter | Renderer |
| --- | --- |
| `Foreword` | Prose |
| `Principles` | Special principle table |
| `Temperaments` | Special temperament diagram/pairing view |
| `Chemistry` | Special solvent/solute/solution explainer |
| `OnPotency` | Prose |
| `Lexicon` | Two-column Latin-term table |

The title and body are localized under `Almanac.Notes.{Id}.Title` and `Almanac.Notes.{Id}.Body`. The special renderers are identified by `NoteKind`; their actual UI implementation is outside the supplied archive.

## Related pages

- [Alchemy System](Alchemy-System)
- [Chemical Components](Chemical-Components)
- [Alchemy Authoring and Integration](Alchemy-Authoring-and-Integration)
