A **flair field** puts living content (gas, smoke, flame, sparks, motes) on an item's name, its slot sprite, or the item lying in the world. It is the part of Rarities that overlaps with the [Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Overview) system: `MetaballFlairField` reuses Fields' shader, look and stamp conventions, and a dropped item can feed a real Fields layer.

This page covers `FieldFlair`, `FlairField`, `MetaballFlairField` and `ParticleFlairField<T>`, how emission and drawing work, and how to write your own field.

> [!IMPORTANT]
> **Two different things are called "Field".** They share a vocabulary and a shader, but they are separate systems:
>
> | | **Fields** (`FieldLayer`) | **Flair fields** (`FlairField`) |
> | --- | --- | --- |
> | Namespace | `TrelamiumIII.Core.Graphics.Fields` | `TrelamiumIII.Core.Rarities.Fields` |
> | Space | A world-anchored grid, in front of tiles and NPCs | **Interface space** for text and slots; the world only through a `FieldLayer` |
> | Content | A pooled `FieldNode` list owned by the layer | Whatever the field object keeps (its own nodes or particles) |
> | Registered by | Defining the class (auto-discovered by `FieldSystem`) | Constructing the object (clients register it with `FlairFieldSystem`) |
> | Acts on the world | A `GasField` can | Never |
>
> A flair field draws and nothing else.

---

## Contents

1. [What a flair field is](#1-what-a-flair-field-is)
2. [The pieces](#2-the-pieces)
3. [The frame lifecycle](#3-the-frame-lifecycle)
4. [Emission](#4-emission)
5. [FieldFlair: placement](#5-fieldflair-placement)
6. [MetaballFlairField](#6-metaballflairfield)
7. [ParticleFlairField](#7-particleflairfieldt)
8. [Writing your own field](#8-writing-your-own-field)
9. [Recipes](#9-recipes)
10. [Performance and gotchas](#10-performance-and-gotchas)

---

## 1. What a flair field is

The work is split in two, on purpose:

- The **`FieldFlair`** (a [`RarityFlair`](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Flair-Authoring)) decides **where** content spawns and **which side** of the text or sprite it draws on.
- The **`FlairField`** decides **what the content is**: how it spawns, moves and draws.

So the same field object can be placed in different ways, and a new kind of content never has to know about tooltips or slots.

```csharp
new FieldFlair
{
    Field = new MetaballFlairField { /* what */ },
    Area = EmitArea.Baseline,        // where
    InFront = false,                 // which side
}
```

## 2. The pieces

| Type                   | Role                                                                                                                       |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `FieldFlair`           | The flair. Reports **emitters** from the name and slot draws, spawns world content from dropped items.                     |
| `FlairField`           | Abstract content. Spawns on emitters, advances on UI ticks, draws inside the reporting hook.                               |
| `FieldEmitter`         | A **spawn area reported by one draw**, in the reporting batch's space.                                                     |
| `FieldSurfaces`        | `Text`, `Slot`, `World`: where a field can spawn or draw. A flags enum.                                                    |
| `EmitArea`             | `Baseline`, `Bounds`, `Top`, `Center`: which part of the ink or sprite an emitter covers.                                  |
| `FlairFieldSystem`     | A `ModSystem` that ticks every field and builds their render targets.                                                     |
| `MetaballFlairField`   | Gas, smoke or flame off text, fused at a threshold. Text and world.                                                        |
| `ParticleFlairField<T>`| `T : Particle` off text, slots and world drops.                                                                            |

### `FieldEmitter`

| Member                    | Meaning                                                                                            |
| ------------------------- | -------------------------------------------------------------------------------------------------- |
| `Key`                     | Owner of per-emitter content: the **text key** for text, the **`Item`** for a slot.                |
| `Surface`                 | `Text` or `Slot`.                                                                                  |
| `Position`, `Size`        | Top-left and size of the spawn area. A zero height or width is a line or a point.                  |
| `Anchor`                  | Centre of the ink or sprite. Position emitter-local content from it, so content follows a moving tooltip. |
| `Scale`                   | Draw scale of the text or sprite.                                                                  |
| `Transform`               | Transform of the reporting batch.                                                                  |
| `Layout`                  | The reporting text's `GlyphLayout`, or `null` for a sprite.                                        |
| `TextPosition`, `TextScale` | Top-left of the text's line box, and its scale.                                                  |
| `RandomPoint()`           | A uniformly random point in the spawn area.                                                        |
| `DrawText(batch, colour)` | Draws the reporting text's glyphs, unrotated and without outline. Does nothing for a sprite.       |

## 3. The frame lifecycle

```mermaid
sequenceDiagram
    participant D as Draw hook (name or sprite)
    participant F as FieldFlair
    participant X as FlairField
    participant S as FlairFieldSystem
    D->>F: UnderName / OverName / UnderSprite / OverSprite
    F->>X: Report(emitter)
    F->>X: Draw(emitter)
    S->>X: Tick() on UpdateUI
    X->>X: Spawn() per reported emitter, then Update()
    S->>X: Accumulate() after CheckMonoliths
```

| Where                          | Runs                                   | What                                                                                                                                      |
| ------------------------------ | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Draw hook                      | per draw, per styled thing on screen   | The flair builds a `FieldEmitter`, calls `Field.Report(emitter)`, then `Field.Draw(batch, emitter)`.                                      |
| `ModSystem.UpdateUI`           | once per **UI tick**, **even while paused** | `FlairFieldSystem.Ticks++`, then `Tick()` on every field: spawn, then `Update()`.                                                    |
| `On_Main.CheckMonoliths` (after orig) | once per frame, before the scene draws | `DrawFrame++`, and on any screen but the main menu every field's `Accumulate()`. The one point where binding a render target is safe. |
| `OnModUnload`                  | once                                   | Stops the hook, calls `Release()` on every field, clears the list.                                                                        |

`DrawFrame` is the clock fields use to tell "this frame" from "last frame". The emitters list is **cleared by the first report of each new draw frame**, so it always holds the latest frame's emitters.

`PreviousFrameEmitters` (protected) exposes the emitters reported during the *previous* draw frame, or an empty list once they are older than that, for a field that needs them.

## 4. Emission

Emission runs on **UI ticks**, from what was reported by the **last draw**.

For every `Tick()`:

1. If the field has been reported within the last **2 ticks** (`EMITTER_GRACE_TICKS`), each reported emitter spawns. The grace exists so a draw rate **below** the tick rate still spawns every tick.
2. Per emitter **key**, a carry accumulates `Rate`. Each whole unit calls `Spawn(emitter)`; the fraction carries to the next tick. `Rate = 0.5` spawns every other tick; `Rate = 2.5` spawns two, two, three…
3. A key's carry is dropped **300 ticks** after its last report (`KEY_EXPIRY_TICKS`).
4. `Update()` runs, advancing content one tick.

| Surface | Key                                                            | Rate                  | How it spawns                                                                                      |
| ------- | -------------------------------------------------------------- | --------------------- | -------------------------------------------------------------------------------------------------- |
| Text    | `ctx.Key`: the shared tooltip key, or the key given to `RarityText.Draw` | `Rate` per tick | Through `Spawn(emitter)` as above.                                                                 |
| Slot    | the `Item` being drawn                                         | `Rate` per tick       | Through `Spawn(emitter)` as above. One emitter per visible styled slot.                            |
| World   | none                                                           | `WorldRate` per tick  | `FieldFlair.UpdateWorldItem` calls `SpawnWorld(item)` for each dropped item. The whole part spawns, and the fraction is a **chance** (`RollCount`). |

Tooltip emitters all use one shared key, so field content **carries over while the hovered item changes**: hovering the next item of the same rarity does not restart the smoke.

## 5. FieldFlair: placement

| Property   | Default                 | Meaning                                                                                                        |
| ---------- | ----------------------- | -------------------------------------------------------------------------------------------------------------- |
| `Field`    | **required**            | The content.                                                                                                   |
| `Surfaces` | `Text` and `World`      | Where to emit. Surfaces the field does not support are ignored.                                                |
| `Area`     | `EmitArea.Baseline`     | The part of the text ink or sprite that spawns content.                                                        |
| `Offset`   | `(0, 0)`                | Moves the spawn area, in the batch's pixels.                                                                   |
| `Padding`  | `(0, 0)`                | Grows the spawn area on each side, in the batch's pixels.                                                      |
| `InFront`  | `false`                 | Draw in front of the text or sprite instead of behind it.                                                      |

A surface is **enabled** only if it is in the flair's `Surfaces` **and** in the field's `Supported`: `Surfaces & Field.Supported & surface`. Note the default `Surfaces` is `Text` and `World`, so **`Slot` is opt-in**: a particle field that supports slots still will not emit there until you add `FieldSurfaces.Slot`.

`FieldFlair` sets `ManagesOwnBatch`, so a field draws into **the caller's batch** and must leave it as it found it.

### `EmitArea`

| Value      | On text                                          | On a slot sprite                           |
| ---------- | ------------------------------------------------ | ------------------------------------------ |
| `Baseline` | A zero-height strip along the baseline, the full ink width | The sprite's bottom edge, full width |
| `Bounds`   | The ink rectangle                                | The sprite rectangle                       |
| `Top`      | The top edge of the ink                          | The sprite's top edge                      |
| `Center`   | The centre point                                 | The centre point                           |

`Offset` is then added and `Padding` subtracted from the position, and the size grows by `Padding × 2`.

Dropped items do not use an area. They spawn within roughly 40 % of the item's width and height around its centre.

## 6. MetaballFlairField

Gas, smoke or flame off text: soft blobs summed into a half-resolution target and cut at a threshold so neighbours fuse into one silhouette. It is the Fields trick ([Fields-Overview §2](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Overview#2-the-core-trick)) applied to a tooltip.

**Supports:** `Text` and `World`. **Not** `Slot`.

### Properties

| Property       | Default                      | Meaning                                                                                              |
| -------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| `Rate`         | `1`                          | Spawns per tick per text emitter (inherited).                                                        |
| `WorldRate`    | `0.5`                        | Spawns per tick per dropped item. The fraction is a chance (inherited).                              |
| `Shader`       | `Assets.Shaders.GasFbm`      | The gas shader, resolved lazily for load order.                                                      |
| `Stamp`        | `Assets.Textures.VFX.RadialGradient` | The soft radial falloff stamped once per blob.                                               |
| `Look`         | `GasLook.Smoke`              | The material. See [`GasLook`](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Layer-Authoring#5-gaslook-reference). |
| `Radius`       | `9`                          | Blob radius at spawn, in pixels.                                                                     |
| `Life`         | `34`                         | Blob lifetime, in ticks.                                                                             |
| `Growth`       | `0.12`                       | Radius added per tick, for smoke that swells as it rises.                                            |
| `Buoyancy`     | `0.06`                       | Upward acceleration per tick. Negative sinks.                                                        |
| `Drag`         | `0.94`                       | Per-tick velocity multiplier.                                                                        |
| `Scatter`      | `(0.7, 0.5)`                 | Spread of the initial velocity.                                                                      |
| `MaxNodes`     | `220`                        | Live blobs **before** `VFXConfig.MetaballCountMultiplier`. Past it the oldest go.                    |
| `WorldLayer`   | `null`                       | `Func<FieldLayer?>?`. The Fields layer a dropped item feeds. `null` keeps the gas on text only.      |
| `WorldRadius`  | `7`                          | Radius of nodes fed to the world layer.                                                              |
| `WorldLife`    | `30`                         | Lifetime of nodes fed to the world layer.                                                            |

`Radius`, `Growth` and the velocities are multiplied by the emitter's `Scale`, so smoke scales with the tooltip.

### How it draws

```mermaid
flowchart LR
    A["Spawn<br/>UI tick"] --> B["Update<br/>buoyancy, drag, growth"]
    B --> C["Accumulate<br/>CheckMonoliths<br/>stamp nodes, additive"]
    C --> D["Draw<br/>once per frame<br/>shader cut at threshold"]
```

1. **Spawn.** On each emitter a node appears at `emitter.RandomPoint()` with a random velocity. The field remembers the latest emitter's `Transform`. If over budget (`MaxNodes × MetaballCountMultiplier`, at least 1) the oldest nodes are dropped first.
2. **Update.** `Velocity.Y -= Buoyancy`, `Velocity *= Drag`, move, `Radius += Growth`, `Life--`. Dead nodes are removed. Nodes move freely; there is **no collision**.
3. **Accumulate** (`CheckMonoliths`). If there are nodes, a screen-sized `FieldRenderTarget` at **2 screen pixels per texel** is built: every node is stamped as `Stamp`, with `FieldStamp.Flat(alpha)` as its colour, into an **additive** batch under the remembered transform. Additive is what lets overlapping blobs sum so neighbours can fuse.
4. **Draw.** Runs **once per draw frame** (`FirstDrawThisFrame`) and only for the **text** surface. It requires nodes, a target built **this** frame, and a loaded shader. It sets the shared parameters, applies `Look`, then draws the target as a full-screen quad in raw screen pixels through the shader, which discards wherever the field is empty. The batch is restored afterwards.

Because the composite is drawn once, at the moment the **first** emitter of the frame draws, `InFront` decides whether the whole cloud lands behind the glyphs (`false`, default) or over them (`true`).

> [!NOTE]
> The target is allocated through `FieldSurface`, not vanilla's helper: the vanilla one takes the back buffer's eight-bit format, which clamps the summed field flat the moment two blobs overlap. This is the same reason [Fields](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Rendering-Pipeline) uses HDR targets.

### Shared shader parameters

`MetaballFlairField` reuses `GasFbm.fx`, the same shader as Fields' gas layers, with `FieldLayer.ApplyScreenParameters`. Then, because text lives in **interface space** where there is no camera and no world light, it pins the three uniforms that locate the noise in the world to their identity values:

| Uniform       | Set to          | Effect                                                         |
| ------------- | --------------- | -------------------------------------------------------------- |
| `Zoom`        | `(1, 1)`        | No camera zoom to undo.                                        |
| `WorldOffset` | `(0, 0)`        | The world-locked noise becomes **screen-locked** noise.        |
| `WorldLight`  | `(1, 1, 1)`     | No world light to carry.                                       |
| `FieldTexel`  | `1 / target size` | Sized against this target, not against the screen.            |

### World drops and the Fields system

When `WorldLayer` is set, a dropped item does not draw gas itself. It calls `layer.SpawnNode(position, velocity, WorldRadius, WorldLife)` on a real **[`FieldLayer`](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Overview#8-spawning-nodes)**, `WorldRate` times per tick, so the node is simulated with collision and **drawn with that layer's own look**.

That means two looks are in play: `Look` on text, and the layer's on the ground. Pick a layer whose look matches yours.

```csharp
WorldLayer = static () => FieldSystem.GetLayer<SporeField>(),   // null-safe: returns null if not registered
```

The `Func` is evaluated on each spawn, so a layer that has not loaded yet simply skips that spawn.

| Idle     | Behaviour                                                                                                              |
| -------- | ---------------------------------------------------------------------------------------------------------------------- |
| No nodes | After **120** consecutive ticks with none, the render target is freed. It is rebuilt on demand.                        |
| Unload   | `Release()` frees the target and clears the nodes.                                                                     |

## 7. ParticleFlairField\<T\>

`T` particles off text, slot items and world drops, where `T : Particle, new()`.

**Supports:** `Text`, `Slot` and `World`.

| Property       | Default                               | Meaning                                                                                              |
| -------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `Life`         | `40`                                  | Ticks each particle lives.                                                                           |
| `Velocity`     | `(0, -0.4)`                           | Initial velocity before `Scatter`, in pixels per tick.                                               |
| `Scatter`      | `(0.4, 0.3)`                          | Random spread added to `Velocity`.                                                                   |
| `MinScale`, `MaxScale` | `0.8`, `1.2`                  | Scale range.                                                                                         |
| `Spin`         | `0`                                   | Largest spin speed either way, in radians per tick.                                                  |
| `Tint`         | `null`                                | Particle colour. `null` keeps white.                                                                 |
| `Variant`      | `ParticleSystem.RANDOM_VARIANT`       | Texture variant. The default picks one per particle.                                                 |
| `MaxParticles` | `48`                                  | Live particles **per emitter**. Past it the oldest go.                                               |
| `GravityScale` | `1`                                   | Multiplies the particle type's own `Gravity` in interface space.                                     |

On **text and slots** particles live in interface space, kept **relative to the emitter's anchor** so they follow a moving tooltip and each slot draws only its own. Each tick a particle applies the type's gravity (scaled), `Drag`, `RotationVelocity` and its own `Update()`, with **no collision and no lighting**. Particles are grouped by emitter `Key`.

Drawing goes glow first (additive, for particles with `HasGlow`) then bodies (alpha), matching `ParticleSystem`'s own passes, in point-clamp batches that are switched back to the caller's state afterwards.

On **world drops** it spawns ordinary world particles with `ParticleSystem.Spawn<T>`.

> [!IMPORTANT]
> A particle type whose `Update()` touches the world (tiles, entities, lighting) suits **world drops only**. On text and slots there is no world to touch.

## 8. Writing your own field

Subclass `FlairField` (public, abstract). Construction registers it with `FlairFieldSystem` on clients; on a dedicated server it does not.

| Member                                                  | Must override | Meaning                                                                                              |
| ------------------------------------------------------- | ------------- | ---------------------------------------------------------------------------------------------------- |
| `FieldSurfaces Supported { get; }`                      | yes           | Surfaces this field can spawn on or draw.                                                            |
| `void Spawn(in FieldEmitter emitter)`                   | yes           | Add one piece of content for this emitter. Called by `Tick` per emitter.                             |
| `void Update()`                                         | yes           | Advance content by one tick.                                                                         |
| `void Draw(SpriteBatch, in FieldEmitter)`               | yes           | Draw for this emitter into the active batch, **leaving it in the state it was found**. `protected internal`. |
| `void Accumulate()`                                     | no            | Build render targets. Runs at `CheckMonoliths`. `protected internal`.                               |
| `void SpawnWorld(Item item)`                            | no            | Spawn for a dropped item. `protected internal`.                                                      |
| `void Release()`                                        | no            | Drop content and free targets. `protected internal`.                                                 |
| `bool FirstDrawThisFrame()`                             | helper        | `true` for the first call each draw frame, for fields that draw everything in one pass.              |
| `static int RollCount(float rate)`                      | helper        | The whole part of `rate`, plus one with the fractional part as its chance.                           |

A complete minimal field: motes that rise off the name and slot sprites.

```csharp
using System.Collections.Generic;
using Terraria.GameContent;
using TrelamiumIII.Core.Rarities.Fields;

public sealed class MoteFlairField : FlairField
{
    private struct Mote
    {
        public Vector2 Offset;      // from the emitter's Anchor, so it follows the tooltip
        public Vector2 Velocity;
        public int Life;
    }

    private const int LIFE = 30;

    private readonly Dictionary<object, List<Mote>> motes = [];

    public override FieldSurfaces Supported => FieldSurfaces.Text | FieldSurfaces.Slot;

    protected override void Spawn(in FieldEmitter emitter)
    {
        if (!motes.TryGetValue(emitter.Key, out List<Mote>? list))
            motes[emitter.Key] = list = [];

        list.Add(new Mote
        {
            Offset = emitter.RandomPoint() - emitter.Anchor,
            Velocity = new Vector2(0f, -0.3f) * emitter.Scale,
            Life = LIFE,
        });
    }

    protected override void Update()
    {
        foreach ((object key, List<Mote> list) in motes)
        {
            for (int i = list.Count - 1; i >= 0; i--)
            {
                Mote mote = list[i];
                mote.Offset += mote.Velocity;

                if (--mote.Life <= 0)
                    list.RemoveAt(i);
                else
                    list[i] = mote;
            }

            if (list.Count == 0)
                motes.Remove(key);
        }
    }

    protected internal override void Draw(SpriteBatch spriteBatch, in FieldEmitter emitter)
    {
        if (!motes.TryGetValue(emitter.Key, out List<Mote>? list))
            return;

        Texture2D pixel = TextureAssets.MagicPixel.Value;

        foreach (Mote mote in list)
        {
            Color color = Color.White * (mote.Life / (float)LIFE);

            spriteBatch.Draw(pixel, emitter.Anchor + mote.Offset, null, color, 0f, Vector2.Zero,
                2f * emitter.Scale, SpriteEffects.None, 0f);
        }
    }

    protected internal override void Release() => motes.Clear();
}
```

Place it:

```csharp
new FieldFlair
{
    Field = new MoteFlairField { Rate = 0.5f },
    Surfaces = FieldSurfaces.Text | FieldSurfaces.Slot,   // Slot is opt-in
    Area = EmitArea.Bounds,
}
```

## 9. Recipes

### Spore mist off the name, and off dropped items

```csharp
new FieldFlair
{
    Field = new MetaballFlairField
    {
        Look = GasLook.Spore,
        Rate = 0.8f,
        Radius = 7f,
        WorldLayer = static () => FieldSystem.GetLayer<SporeField>(),
    },
    Area = EmitArea.Baseline,
    Padding = new Vector2(4f, 0f),    // a little wider than the ink
}
```

Gas rises from the baseline of the name on the tooltip, and a dropped item feeds the existing `SporeField` so it matches on the ground. (`SporeField` is the concrete layer from [Fields-Layer-Authoring](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Layer-Authoring#7-worked-example-sporefield).)

### Sparks that sparkle everywhere

```csharp
new FieldFlair
{
    Field = new ParticleFlairField<SparkParticle>      // SparkParticle: any Particle subclass of yours
    {
        Rate = 0.5f,
        Life = 36,
        Velocity = new Vector2(0f, -0.5f),
        Tint = new Color(255, 220, 140),
        Spin = 0.05f,
        MaxParticles = 24,
    },
    Surfaces = FieldSurfaces.Text | FieldSurfaces.Slot | FieldSurfaces.World,
    Area = EmitArea.Bounds,
    InFront = true,
}
```

### Behind or in front?

`InFront` moves a field between `UnderName`/`UnderSprite` and `OverName`/`OverSprite`. Use **behind** for gas (a cloud the letters sit in) and **in front** for sparks and motes. To get both, use two `FieldFlair`s with **two separate field objects**.

## 10. Performance and gotchas

- **Content vanishes the moment drawing stops.** `Draw` runs inside the reporting hook, so when the tooltip closes nothing draws, even though particles or nodes keep simulating until they die. That is why reopening a tooltip does not restart smoke from nothing, and why nothing lingers on screen.
- **`Slot` is opt-in.** Default `Surfaces` is `Text` and `World`. And `MetaballFlairField` does not support `Slot` at all.
- **Every visible styled slot is an emitter.** Slot particles cost per slot per `Rate`. Keep `MaxParticles` modest for slot use.
- **Do not share one field object between two flairs.** They would both report and draw it, doubling spawns. Make a second instance.
- **Field state is shared by every item of the style** (the style is a singleton). That is intended for text, where one tooltip is on screen; for slots the content is separated by the `Item` key.
- **Metaball cost** scales with node count and covered pixels. `MaxNodes` is scaled by `VFXConfig.MetaballCountMultiplier`, the target is screen-sized at half resolution, and it is freed after 120 idle ticks. Reduce `Radius` and `Rate`, not only `Life`.
- **Servers.** A `FlairField` does not register itself on a dedicated server, so it is never ticked or drawn there. Keep graphics work out of constructors and `Release` anyway: `Release` is called on unload on every side.
- **Ticks run while paused.** Content advances on UI updates, so a paused game with a tooltip open keeps animating.
- **Interface-space particles are not world particles.** No collision, no lighting. A particle type that depends on either belongs on world drops only.

---

**Next:** [Rarities-Rendering-Pipeline](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Rendering-Pipeline) · [Rarities-Reference](https://github.com/itswymsical/TrelamiumIII/wiki/Rarities-Reference) · [Fields-Overview](https://github.com/itswymsical/TrelamiumIII/wiki/Fields-Overview)
