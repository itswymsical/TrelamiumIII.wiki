# Cutscene System

`public class CutsceneSystem : ModSystem`
Namespace: `TrelamiumIII.Core.Graphics.Cinematics`

The runtime host for cutscenes. It stores the single active cutscene, drives its update/draw through hooks, and hides the HUD while a cutscene plays.

## API

```csharp
public static Cutscene CurrentCutscene { get; }

public static void PlayCutscene<T>() where T : Cutscene, new();
public static void EndCurrentCutscene();
```

| Member | Description |
|---|---|
| `CurrentCutscene` | The active cutscene, or `null` when idle. Use `CutsceneSystem.CurrentCutscene != null` as an "is a cutscene playing" check. |
| `PlayCutscene<T>()` | Ends the current cutscene (logging a warning) if one is running, constructs a new `T`, and calls `Start()`. Errors are caught and logged. |
| `EndCurrentCutscene()` | Calls `End()` on the current cutscene and clears it. |

> `PlayCutscene` constructs the cutscene itself, so you can't pass constructor arguments. Pass data through static state (as the Eye example does with `EyeOfCthulhuWakeSystem`) or set properties from a custom factory. If you need parameters, add a static "pending parameters" field that the constructor or `OnCutsceneStart` reads.

## Hooks

| Hook | Handler | Effect |
|---|---|---|
| `On_Main.DoDraw` | `UpdateCutscene` | After vanilla runs, calls `CurrentCutscene.Update(gameTime)` and nulls the reference once `IsPlaying` is false |
| `On_Main.DrawInterface` | `DrawCutscene` | After vanilla UI, begins an immediate-mode `SpriteBatch` (`AlphaBlend`, `LinearClamp`, `Main.UIScaleMatrix`) and calls `Draw` |

Both hooks are registered in `Load()` and removed in `Unload()`.

## HUD hiding

`ModifyInterfaceLayers` deactivates these vanilla layers while `CurrentCutscene != null`:

```
Vanilla: Inventory              Vanilla: Player Chat
Vanilla: Hotbar                 Vanilla: Cursor
Vanilla: Resource Bars          Vanilla: Laser Ruler
Vanilla: Map / Minimap          Vanilla: Gamepad Lock On
Vanilla: Info Accessories Bar   Vanilla: Tile Grid Option
Vanilla: Builder Accessories Bar
Vanilla: Settings Button
Vanilla: Mouse Over
Vanilla: Radial Hotbars
```

It explicitly **keeps** `Vanilla: NPC / Sign Dialog` and `Vanilla: Achievement Complete Popups` active, so dialogue and achievement toasts still appear.

To hide your **own** mod's UI layers, add their layer names to the `UILayersToHide` array. There is a comment marking the spot.

```csharp
private static readonly string[] UILayersToHide =
[
    "Vanilla: Inventory",
    // ...
    "YourMod: Boss Health Bar",
];
```

> A second, separate hide list exists in [`LetterboxSystem`](Letterbox#letterboxsystem). Keep the two lists in sync if you want identical behaviour with and without a cutscene.

## Detecting cutscenes elsewhere

```csharp
if (CutsceneSystem.CurrentCutscene != null) { /* suppress tooltips, spawns, etc. */ }
```

For finer control, check `Cutscene.DisableInputs`, `Cutscene.IsPlayerVisible` or `Cutscene.NoFallDamage` (all static).

## Multiplayer / server

The hooks update and draw client-side state only. Nothing here is networked; each client triggers its own cutscene locally (see the [Eye example](Example-Eye-of-Cthulhu-Wake#multiplayer-behaviour)). `Load()` registers the hooks without a `Main.dedServ` guard, so add one if you ship to dedicated servers and want to avoid hooking draw methods there.
