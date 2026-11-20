**Rarities** is Trelamium III's system for deciding how an item *looks* once it has a rarity: a tooltip name painted glyph by glyph through a gradient or a shader, a halo behind the letters, leaves drifting across the title, gas or sparks pouring off the text, a shader on the item sprite in the inventory and on the ground. A rarity's whole look lives in one object, a **`RarityStyle`**, built from a colour, an optional flavour line and an ordered list of **flairs**.

This page is the core guide and covers most of what you need to use the system. The other Rarities pages go deeper on specific areas:

| Page                                                                                                | Read it when you want to…                                                                      |
| --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Rarities-Overview** (this page)                                                                   | understand the whole system, declare a rarity, restyle a tier or a single item                 |
| [Rarities-Flair-Authoring](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Authoring)       | write your own flair, pick a built-in one, copy a recipe                                       |
| [Rarities-Flair-Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Fields)             | put gas, metaballs or particles on a name, slot or dropped item, and see how that ties into [Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Overview) |
| [Rarities-Rendering-Pipeline](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Rendering-Pipeline) | understand draw order, batch handling, glyph layout, text painting and sprite shader binding   |
| [Rarities-Reference](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Reference)                   | look up an API, a default or a shader parameter; troubleshoot; read the known quirks           |

> [!NOTE]
> Namespaces: `TrelamiumIII.Core.Rarities` (styles, flair base class, renderer), `TrelamiumIII.Core.Rarities.Flairs` (the built-in flairs), `TrelamiumIII.Core.Rarities.Fields` (flair fields), and `TrelamiumIII.Core.Rarities.Text` (glyph layout, text painting). Rarities also leans on `TrelamiumIII.Core.Graphics` (`SpriteBatchState`) and, for gas, on the [Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Overview) system in `TrelamiumIII.Core.Graphics.Fields`.

---

## Contents

1. [What Rarities is (and isn't)](#1-what-rarities-is-and-isnt)
2. [The core idea](#2-the-core-idea)
3. [Architecture at a glance](#3-architecture-at-a-glance)
4. [How an item finds its style](#4-how-an-item-finds-its-style)
5. [Where Rarities hooks the game](#5-where-rarities-hooks-the-game)
6. [RarityStyle in brief](#6-raritystyle-in-brief)
7. [Declaring a style](#7-declaring-a-style)
8. [Quick start: a new rarity](#8-quick-start-a-new-rarity)
9. [Styled text outside tooltips](#9-styled-text-outside-tooltips)
10. [Multiplayer, servers and unload](#10-multiplayer-servers-and-unload)
11. [Performance cheat sheet](#11-performance-cheat-sheet)

---

## 1. What Rarities is (and isn't)

### A rarity is an identity; a style is a presentation

A **rarity** is a number on `Item.rare` that loot tables, prefixes, value calculations and other mods read. A **`RarityStyle`** is how that number, or one specific item, is *drawn*. They are deliberately separate objects because they want different lifetimes:

- an item can be **designated** and wear a bespoke style **without inventing a rarity** for it,
- several rarities can **share** one look,
- a **vanilla** tier can be restyled without a `ModRarity` at all,
- a designated item **keeps its rarity**, and with it its place in every value and prefix calculation. Only the look changes.

### Visual only

Rarities draws. It does not change stats, damage or loot, has no netcode, and saves nothing. A flair can *emit* content into the Fields system (see [Rarities-Flair-Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Fields)), but that is still presentation.

### Opt-in and additive

Anything that ends up in `RarityStyles` draws; anything that does not is left entirely to vanilla. When nothing at all is registered, every hot hook leaves after a single test (`RarityStyles.Any`).

### Replaces copy-pasted draw code

Flairs generalise per-item draw code that used to be pasted into individual items. The source cites the leaf-drift loop that had been copied into the Magnolia items and the Flower Satchel, where the copies had already drifted apart (different leaf counts, different colours). With flairs the numbers are the declaration and the motion is written once.

## 2. The core idea

```mermaid
flowchart LR
    S["RarityStyle<br/>Color, Glow, Flavor, Text, Flairs"] --> F["Flairs<br/>(ordered list)"]
    F --> N["Name<br/>tooltip title, RarityText"]
    F --> L["Slot sprite<br/>inventory"]
    F --> W["World sprite<br/>dropped item"]
```

A **flair** is one visual behaviour. It can decorate any of three surfaces: the **name text**, the **item sprite in a slot**, and the **item sprite in the world**. Every hook on a flair is a no-op by default, so a flair overrides only the surfaces it cares about, and the renderer skips it on the rest.

Flairs are drawn **in list order, and earlier entries sit further back** on every surface. Two jobs are exclusive, because two of them at once is a smear rather than a layer:

- only **one flair can paint the name glyphs** (the first with `PaintsName`),
- only **one flair can bind a shader to the sprite** (the first with a `SpriteShader`).

A second claimant is not an error. It is simply outranked, and can still contribute through the under/over hooks.

## 3. Architecture at a glance

| File                          | Type(s)                                                      | Visibility    | Role                                                                                              |
| ----------------------------- | ------------------------------------------------------------ | ------------- | ------------------------------------------------------------------------------------------------- |
| `FlavorRarity.cs`             | `FlavorRarity : ModRarity` (abstract)                        | public        | A `ModRarity` that builds and registers its own style. The short path.                            |
| `RarityStyle.cs`              | `RarityStyle` (sealed)                                       | public        | Everything a rarity looks like: colours, flavour line, text style, flairs.                        |
| `RarityStyles.cs`             | `RarityStyles` (static)                                      | public        | The lookup from an item to its style: designation by item, then by rarity.                        |
| `RarityFlair.cs`              | `RarityFlair`, `RarityNameContext`, `RaritySpriteContext`    | public        | The flair base class and what hooks are handed. Also the internal `FlairHooks` mask.              |
| `RarityRenderer.cs`           | `RarityRenderer : GlobalItem`, `RarityStyleSystem : ModSystem` | public      | Drives every style on tooltips, slots and dropped items; releases everything on unload.           |
| `RarityText.cs`               | `RarityText` (static)                                        | public        | Draws text with a style's flairs into any active batch.                                           |
| `RarityBatch.cs`              | `RarityBatch` (static)                                       | internal      | Switches a `SpriteBatch` between states and puts the caller's state back.                         |
| `Flairs/NameFlairs.cs`        | `GradientNameFlair`, `GhostNameFlair`                        | public        | Colour-ramp name painter; additive halo behind the name.                                          |
| `Flairs/ShaderNameFlairs.cs`  | `FbmLook`, `FbmNameFlair`, `ShaderNameFlair`, `ShaderNamePainter` | public / internal | Name painted through a pixel shader; FBM noise preset.                                  |
| `Flairs/SpriteShaderFlair.cs` | `SpriteShaderFlair`                                          | public        | Binds an effect while the item sprite draws.                                                      |
| `Flairs/DriftFlair.cs`        | `DriftFlair`                                                 | public        | Sprites drifting across the name and orbiting the item sprite.                                    |
| `Flairs/FieldFlair.cs`        | `FieldFlair`                                                 | public        | Places a `FlairField` on the name, slot sprite and world drop.                                    |
| `Fields/FlairField.cs`        | `FlairField`, `FieldEmitter`, `FieldSurfaces`, `EmitArea`    | public        | The content half of a field flair: spawns, simulates and draws.                                   |
| `Fields/FlairFieldSystem.cs`  | `FlairFieldSystem : ModSystem`                               | public        | Ticks every field on UI updates; builds render targets at `CheckMonoliths`.                       |
| `Fields/MetaballFlairField.cs`| `MetaballFlairField`                                         | public        | Gas, smoke or flame off text, fused into one silhouette.                                          |
| `Fields/ParticleFlairField.cs`| `ParticleFlairField<T>`                                      | public        | Particles off text, slot items and world drops.                                                   |
| `Fields/FieldRenderTarget.cs` | `FieldRenderTarget`                                          | internal      | A screen-sized target a field draws into at `CheckMonoliths`.                                     |
| `Text/GlyphLayout.cs`         | `GlyphLayout`, `TextGlyph`                                   | public        | Where every glyph of a string lands, plus ink bounds and baseline.                                |
| `Text/TextPainter.cs`         | `TextPainter`, `GlyphDraw`, `GlyphParameters`                | public        | Draws text as an outline pass then a body pass, glyph by glyph.                                   |
| `Text/TextStyle.cs`           | `TextStyle`, `TextOutline`                                   | public        | Outline and blend settings for text.                                                              |
| `Text/GlyphMotion.cs`         | `GlyphMotion`                                                | public        | Per-glyph wave, jitter and scale pulse.                                                           |

Not in this folder but referenced: `ModRarity` (tModLoader), `SpriteBatchState`, `ProjectedTooltip`, the `Assets` classes, the `TextFbm.fx` and `GasFbm.fx` shaders, and from [Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Overview) `FieldLayer`, `GasLook`, `FieldStamp` and `FieldSurface`. See [Rarities-Reference](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Reference#9-out-of-scope-dependencies).

## 4. How an item finds its style

`RarityStyles` holds two tables and checks them in order:

```mermaid
flowchart TD
    I["Item"] --> A{"air or null?"}
    A -- yes --> X["no style: vanilla draw"]
    A -- no --> D{"designated?<br/>byItem has item.type"}
    D -- yes --> DS["designated style"]
    D -- no --> R{"byRarity has item.rare?"}
    R -- yes --> RS["rarity style"]
    R -- no --> X
```

| Table         | Keyed by                         | Register with                          | Use it for                                                                                   |
| ------------- | -------------------------------- | -------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Designation** | `item.type`                    | `RarityStyles.RegisterItem(type, style)` | One specific item that earns a one-off: a boss drop that smoulders, a quest piece written in something other than ink. |
| **Rarity**      | `item.rare` (vanilla or modded) | `RarityStyles.Register(rarity, style)`   | Everything at that tier.                                                                     |

- **A designation wins.** It is checked first, so a designated item ignores its rarity's style entirely.
- Keyed by the rarity's **integer**, not by `ModRarity`, so vanilla tiers can be restyled: `RarityStyles.Register(ItemRarityID.Quest, style)` is legal.
- Registering a second style for the same key **replaces** the first without complaint.
- A style is a **singleton** shared by every item that resolves to it, and so are its flairs. Any state a flair keeps is shared (see [Performance](#11-performance-cheat-sheet)).

```csharp
RarityStyles.Get(item)                      // RarityStyle? (null for none, or air)
RarityStyles.TryGet(item, out var style)    // same, with [NotNullWhen(true)]
```

## 5. Where Rarities hooks the game

`RarityRenderer` is a `GlobalItem` with `InstancePerEntity => true`. It is the only thing that touches the game's draw calls.

| Hook                                  | What Rarities does                                                                                                                                                  |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ModifyTooltips`                      | If the style has a `Flavor`, appends a `RarityFlavor` line coloured `FlavorColor`.                                                                                  |
| `PreDrawTooltipLine`                  | Draws the `ItemName` line itself through the flairs (returns `false`), and the `RarityFlavor` line through `FlavorText` when set. Everything else stays vanilla.   |
| `PreDrawInInventory` / `PostDrawInInventory` | Runs the under-sprite flairs and binds the sprite shader, then restores the batch and runs the over-sprite flairs.                                           |
| `PreDrawInWorld` / `PostDrawInWorld`  | The same two passes for an item lying in the world.                                                                                                                 |
| `Update`                              | Per tick for a world item, calls each flair's `UpdateWorldItem`. Skipped on servers.                                                                                |

Details worth knowing about the tooltip hook:

- If a **projected tooltip panel** owns the frame (`ProjectedTooltip.OwnsFrame`), the hook draws nothing and returns `false`. The panel draws every line itself, and drawing here as well would leave a flat copy at the vanilla position.
- An `ItemName` line with **no flairs and a vanilla `Text` style** falls through to vanilla untouched.
- The One Drop logo line is never touched.

The full draw sequence, batch handling and text painting are covered in [Rarities-Rendering-Pipeline](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Rendering-Pipeline).

## 6. RarityStyle in brief

A `RarityStyle` is a sealed class with `init`-only properties, so a style is declared with an object initialiser. Full table with defaults: [Rarities-Reference](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Reference#1-raritystyle).

| Property      | Meaning                                                                                                              |
| ------------- | -------------------------------------------------------------------------------------------------------------------- |
| `Color`       | The rarity's colour.                                                                                                 |
| `Glow`        | The colour a flair reaches for to read as *lit* rather than *printed*. Defaults to `Color`. Flairs read `GlowColor`, never `Glow`. |
| `Flavor`      | An optional `LocalizedText` line appended to the tooltip, for rarities that are characterisation rather than a power tier. |
| `FlavorColor` | Colour of that line.                                                                                                 |
| `Text`        | Outline and blends for the name when no flair paints it. Painter flairs without their own `Text` fall back to it.    |
| `FlavorText`  | Outline and blends for the flavour line. `null` leaves the line to vanilla.                                          |
| `Flairs`      | The decorations, drawn in order. Earlier entries sit further back.                                                   |

> [!IMPORTANT]
> Keep your `ModRarity.RarityColor` and `RarityStyle.Color` in agreement. The tooltip name is drawn in the tooltip line's own colour, which tModLoader derives from the rarity, so a style cannot recolour the name by itself. A flair that paints the name (a gradient, a shader) is what overrides it. See [Known quirks](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Reference#11-known-quirks).

## 7. Declaring a style

There are four ways in. Pick by what you are trying to do:

| I want…                                          | Use                                                       | Notes                                                                                                   |
| ------------------------------------------------ | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| A new rarity that carries its own look           | Subclass **`FlavorRarity`** and implement `BuildStyle()`  | Declaring the rarity and declaring how it looks are the same act. The short path.                       |
| A new rarity that reuses a look defined elsewhere | A plain `ModRarity`, then `RarityStyles.Register(Type, style)` | Nothing forces a rarity through `FlavorRarity`.                                                    |
| To restyle a vanilla tier                        | `RarityStyles.Register(ItemRarityID.X, style)`            | No `ModRarity` involved.                                                                                |
| A one-off look for a single item                 | `RarityStyles.RegisterItem(Type, style)`                  | The item keeps its rarity. Only the look changes.                                                       |

### Why `FlavorRarity` builds in `SetStaticDefaults`

`FlavorRarity` builds its style in `SetStaticDefaults`, not in a field initialiser or the constructor. Two things must be true before a style can be built, and neither is true at construction:

1. `ModType.Type` has been assigned (registration has run), and
2. localisation and assets are available, which is what lets `Flavor` be resolved with `Language.GetOrRegister` and lets a flair hold an asset without a load-order gamble.

```csharp
public abstract class FlavorRarity : ModRarity
{
    public RarityStyle Style { get; private set; }     // available once static defaults have run
    protected abstract RarityStyle BuildStyle();       // called once, after Type is known

    public override void SetStaticDefaults()
    {
        Style = BuildStyle();
        RarityStyles.Register(Type, Style);
    }
}
```

> [!NOTE]
> The same timing rule applies if you register a style yourself: register once `Type` is known, from `SetStaticDefaults` or later. Built-in flairs take their shaders and textures as `Func<Asset<…>>` for the same reason: the asset is resolved lazily at draw time, so a static reference cannot lose a load-order race.

## 8. Quick start: a new rarity

**1. Create the class.** Anywhere in the mod assembly. A `ModRarity` is discovered by tModLoader like any other content, so there is no extra registration step.

```csharp
using Terraria.Localization;
using TrelamiumIII.Core.Rarities;
using TrelamiumIII.Core.Rarities.Flairs;
using TrelamiumIII.Core.Rarities.Text;

public sealed class EmberRarity : FlavorRarity
{
    private static readonly Color Ember = new(255, 140, 50);

    // ModRarity's own colour. Keep it in step with the style's Color.
    public override Color RarityColor => Ember;

    protected override RarityStyle BuildStyle() => new()
    {
        Color = Ember,
        Glow = new Color(255, 200, 110),

        Flavor = Language.GetOrRegister("Mods.TrelamiumIII.Rarities.Ember.Flavor", () => "Still warm."),

        Flairs =
        [
            // Behind the letters, so the name reads as lit from behind.
            new GhostNameFlair { Radius = 2f, Intensity = 0.25f },

            // Paints the glyphs: a ramp that scrolls along the name, with a gentle wave.
            new GradientNameFlair
            {
                From = new Color(255, 120, 40),
                To = new Color(255, 230, 150),
                Speed = 0.3f,
                Motion = new GlyphMotion { WaveAmplitude = 1f, WaveSpeed = 3f },
            },

            // In front of the letters, and around the item sprite in slots and the world.
            new DriftFlair { TexturePath = "TrelamiumIII/Assets/Textures/VFX/Ash", Count = 5 },
        ],
    };
}
```

> [!NOTE]
> `TexturePath` above is a placeholder for one of your own sheets. `DriftFlair` expects frames stacked vertically.

**2. Give an item the rarity.** Set `Item.rare = ModContent.RarityType<EmberRarity>();` as for any modded rarity. Nothing else is needed: the style resolves from `Item.rare`.

**3. Or style one item only.**

```csharp
public override void SetStaticDefaults()
{
    RarityStyles.RegisterItem(Type, new RarityStyle
    {
        Color = Color.OrangeRed,
        Flairs = [new GhostNameFlair { Intensity = 0.2f }],
    });
}
```

More recipes (restyle a vanilla tier, shader names, sprite shaders, gas): [Rarities-Flair-Authoring](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Authoring#7-recipes).

## 9. Styled text outside tooltips

`RarityText.Draw` runs a style's flairs on any string, in whatever batch is active: panels, labels, a custom UI.

```csharp
if (RarityStyles.TryGet(item, out var style))
{
    RarityText.Draw(Main.spriteBatch, style, item.Name, position, Color.White,
        scale: 1f, item: item);
}
```

- `position` is the **top-left of the line box**, in the active batch's space.
- `key` identifies this text to fields that keep per-text content. It **defaults to the text itself**. Pass a stable key if two different labels can show the same string and should not share field content.
- `item` is optional, for flairs that read it.
- `font` defaults to `FontAssets.MouseText`. Pass any `DynamicSpriteFont` (see [Fonts](https://github.com/itswymsical/TrelamiumIII/wiki/Fonts) for custom ones).

It draws the flairs **behind** the text, then the **glyphs**, then the flairs **in front**. This is the same call the tooltip uses for the item name.

## 10. Multiplayer, servers and unload

| Topic              | Behaviour                                                                                                                                                                                                     |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dedicated server** | `RarityRenderer.Update` returns immediately on a dedicated server, so `UpdateWorldItem` never runs there. `FlairField` does not register itself with the field system on a server. Flairs must not touch graphics on a server. |
| **Netcode**        | None. Rarities is presentation only; nothing is synced and nothing is saved.                                                                                                                                  |
| **Unload**         | `RarityStyleSystem.Unload` calls `RarityStyles.Clear()` and `GlyphLayout.ClearCache()`. `Clear` walks both tables and calls `Unload()` once on each distinct flair, **de-duplicated**, because a style can sit in both tables and a flair in several styles. |
| **Hot reload**     | `RarityStyles` is static state. Everything resets on unload, so styles are rebuilt on the next load.                                                                                                          |

## 11. Performance cheat sheet

- **One-test bail-out.** Every hook starts with `RarityStyles.Any`; a mod with no styles pays nothing.
- **Vanilla fall-through.** A style with no flairs and a vanilla `Text` leaves the name to vanilla.
- **Layouts are cached.** `GlyphLayout.For(font, text)` is cached per `(font, text)`. The cache holds **128** entries and is cleared wholesale when full.
- **Batches are shared.** Consecutive flairs with the same blend share a batch rather than restarting it. Flairs that manage their own batch (field flairs) draw in the caller's state.
- **Name flairs cost per draw.** `GhostNameFlair` draws the *whole string* once per `Copies` (default 8) every frame. Outlines draw each glyph `Directions × Rings` times (default 4). A shader-painted name runs in immediate mode, so each glyph is its own draw.
- **Every styled slot is an emitter.** A field flair with `Slot` enabled reports an emitter for every visible slot holding a styled item, and each emits at `Rate` per tick. Prefer the text and world surfaces unless the slot effect is the point.
- **Fields free their memory.** `MetaballFlairField` releases its render target after 120 idle ticks. See [Rarities-Flair-Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Fields#10-performance-and-gotchas).
- **Reduce count and radius before life** when tuning a field: cost scales with node count and covered pixels.

---

**Next:** [Rarities-Flair-Authoring](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Authoring) · [Rarities-Flair-Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Fields) · [Rarities-Rendering-Pipeline](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Rendering-Pipeline) · [Rarities-Reference](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Reference)
