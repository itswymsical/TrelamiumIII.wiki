A brewed potion stores its effects on the item instance. When the potion is consumed, those effects are transferred to the player and applied through the alchemy runtime. The vanilla buff still provides the familiar icon and timer; the alchemy system supplies the potency-adjusted behaviour and description.

## PotionBrew data

`PotionBrew` is the per-potion payload stored by `BrewGlobalItem`.

| Field | Purpose |
| --- | --- |
| `Principle` | Principle resolved from the original ingredients |
| `Effects` | Ordered list of `AlchemicalEffect` entries; the first is the primary effect |
| `Modifiers` | Timed player stats and custom effects started when the potion is consumed |
| `HealLife` / `HealMana` | Flat restoration added on top of the item's own restore value |
| `Augments` | Stable augmentation keys, recorded in application order |

The first effect is the headline effect: it determines the tooltip potency stars and the primary vanilla buff description rewrite. Additional effects appear as extra tooltip lines.

An `AlchemicalEffect` contains:

- `BaseBuff`: the vanilla buff ID used for its icon/timer, or a negative virtual ID for an instant effect.
- `Potency`: a level from 1–5.
- `DurationTicks`: the brewed duration.
- `StrengthPercent`: magnitude relative to the stock vanilla effect (100 means stock strength).
- `Params`: small effect-specific data, currently including `MaxOreTier`.

`VirtualBuff.Restoration` is the current virtual effect. It represents instant life/mana restoration, so it is scaled item-side rather than being tracked as a timed player buff.

## How a brew is applied

`BrewGlobalItem` is per item instance. On consumption it sends positive-ID buff effects to `AlchemyEffectPlayer.OnDrink`, sends timed modifiers to the same player tracker, and applies any flat life or mana restores that are not already handled by the item's vanilla restore value.

For a normal buff potion, the vanilla buff ID remains the icon and timer. `AlchemyEffectPlayer.PostUpdateBuffs` replaces the stock duration with the brewed duration after the vanilla buff has ticked. The corresponding `IEffectBehavior` applies the potency-adjusted difference while the buff remains active. At 100% strength, the standard delta behaviours add no change to the vanilla effect.

The runtime tracks active brewed effects by base buff ID. Drinking another brew of that buff replaces its active brewed effect. When a plain, unbranded potion of that buff is consumed, the current brewed override is cleared.

## Built-in effect behaviours

`EffectBehaviors` maps a buff ID to an `IEffectBehavior`. The behaviour owns the actual application, tooltip description and any default effect parameters.

### Standard delta behaviours

The current built-in `DeltaBehavior` registrations cover:

- Ironskin
- Swiftness
- Regeneration
- Mining
- Rage
- Wrath
- Titan
- Lifeforce
- Magic Power
- Mana Regeneration
- Endurance
- Fishing
- Summoning
- Archery
- Thorns

These behaviours calculate the difference between the stock vanilla effect and the effect at the brewed strength. This lets the original buff remain active while the alchemy code contributes only the extra or missing amount.

### Special behaviours

| Behaviour | What it handles |
| --- | --- |
| `SpelunkerBehavior` | Applies a potency-based ore-tier reveal gate. Potency 5 is uncapped; the gate affects the local player's reveal and does not write to `Main.tileSpelunker`. |
| `BuilderPotionBehavior` | Scales placement speed and placement range. |
| `RestorationBehavior` | Describes and scales instant healing/mana restoration. |
| `CrateBehavior` | Recalculates the absolute crate chance while preserving vanilla's stock chance at 100% strength. |
| `LuckBehavior` | Scales the magnitude of vanilla's time-decaying luck contribution. |

Some behaviours need to run before `UpdateEquips`, because the owning game or mod reads the relevant stat during that phase. `IEffectBehavior.ApplyPreEquips` exists for this purpose; the normal `Apply` hook runs later.

## Timed modifiers

A `TimedModifier` stores a modifier `Key`, numeric `Value` and `DurationTicks`. `BrewModifiers` resolves the key to an `IBrewModifier` implementation.

The built-in `BrewStats` include:

| Stat | Value convention |
| --- | --- |
| Defense | Flat defense |
| Damage reduction | Percent points |
| Life regeneration | Percent increase to positive life regeneration |
| Mana regeneration | Flat bonus |
| Maximum life / maximum mana | Flat increase |
| Movement speed | Percent |
| Damage | Percent |
| Critical strike chance | Percentage points |
| Attack speed | Percent |
| Knockback | Percent |
| Mining speed | Percent |
| Fishing power | Flat bonus |
| Maximum minions | Flat increase |

`BrewBuilder.Stat(stat, value, durationTicks)` adds one of these to the brew. `BrewBuilder.Effect<T>(durationTicks, value)` adds a custom `BrewEffect` by its registered key.

If a brew receives the same modifier key more than once during construction, the values are added and the longer duration is retained. When a potion is consumed while a modifier is already active, the runtime does not blindly add the new value: a weaker modifier does not replace a stronger one, and an equal value does not replace an equal modifier with a longer remaining timer.

All active timed modifiers are represented by one `SaturationBuff`. The buff's duration follows the longest remaining modifier. Cancelling or losing that buff clears all tracked modifiers. The modifiers themselves each keep their own tick counter and are listed in the buff tooltip.

## Extending the effect system

### Add a behaviour for a vanilla buff

Implement `IEffectBehavior` and register it with `EffectBehaviors.Register(buffId, behavior)`. The interface provides:

- `Apply(Player, in AlchemicalEffect)` for the normal per-tick behaviour.
- `ApplyPreEquips(...)` for values that must be written before equipment updates.
- `Describe(...)` for brew and buff tooltip text.
- `DefaultParams(potency)` for effect-specific parameters derived from potency.

`EffectBehaviors.Get(buffId)` returns the behaviour used for that buff. Runtime registrations are removed by `ClearRuntime()` on unload.

### Add a custom timed modifier

Subclass `BrewEffect`. Its `Key` is its full mod type name, it is registered automatically when the type registers, and it must implement `Describe(value)`. Override `Apply` or `ApplyPreEquips` to change the player while the modifier is active.

Or implement `IBrewModifier` directly and register it through `BrewModifiers` when appropriate. Its `Key` is the identifier saved into brew data, so keep it stable across versions if saved brews are expected to survive updates.

## Persistence and stacking

`BrewGlobalItem` serializes the brew's principle, effects, parameters, modifiers, bonus restores and augmentation keys. It also sends the same payload over item networking. Cloning an item deep-copies the `PotionBrew` so two item instances cannot share the same effect lists.

Two brewed items can stack only when their `PotionBrew` payloads are structurally equal. This prevents potions with different strengths, durations, effects or augmentation histories from merging.

`AlchemyEffectPlayer` saves active timed effects and modifiers. On load, modifiers whose keys no longer resolve are dropped. `BrewGlobalItem.LoadData` has a legacy path for the previous single-effect `buff` save format.

## Cross-mod behaviours in the supplied source

When Spirit Reforged is loaded, `ChemistryRecipeSystem` attempts to register a behaviour for its flight-potion buff and a Quench duration behaviour. The flight behaviour writes a value on Spirit Reforged's `FlightPlayer` before equips. Quench hooks Spirit Reforged's buff-duration event by reflection; if the hook cannot be resolved, brewed Quench potions fall back to the other mod's stock duration behaviour.

The archive also contains `CrossModStatBehavior`, a reusable reflection-based adapter for a public float field on another mod's `ModPlayer`. It logs and no-ops if the expected mod type or field cannot be resolved.

## Related pages

- [Brew Composition and Augmentation](Brew-Composition-and-Augmentation)
- [Alchemy Authoring and Integration](Alchemy-Authoring-and-Integration)
