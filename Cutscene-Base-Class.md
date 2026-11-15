# Cutscene Base Class

`public abstract class Cutscene`
Namespace: `TrelamiumIII.Core.Graphics.Cinematics`

The base class every cutscene derives from. It owns the cutscene's lifecycle, timing, fade, letterbox configuration, skip handling, music pinning, and a set of player/NPC helpers.

## Contents
- [Minimum implementation](#minimum-implementation)
- [Lifecycle](#lifecycle)
- [Properties](#properties)
- [Overridable hooks](#overridable-hooks)
- [Fading](#fading)
- [Skipping](#skipping)
- [Letterbox configuration](#letterbox-configuration)
- [Music](#music)
- [Player and NPC helpers](#player-and-npc-helpers)
- [Drawing](#drawing)

---

## Minimum implementation

Only one member is abstract:

```csharp
public abstract bool IsFinished();
```

Return `true` when the cutscene should end. It is polled every update (unless a skip fade is in progress).

## Lifecycle

| Phase | Method | Notes |
|---|---|---|
| Begin | `Start()` / `Start(float, Color?, EaseFunction, int?)` | Resets timers and skip state, shows the letterbox (if enabled), calls `OnCutsceneStart()` |
| Each frame | `Update(GameTime)` | Advances `ElapsedSeconds`, updates letterbox, handles skip, calls `OnCutsceneUpdate`, checks `IsFinished()` |
| Each frame | `Draw(SpriteBatch)` | See [Drawing](#drawing) |
| End | `End()` | Calls `ControlsON()`, sets `IsPlaying = false`, hides letterbox, clears music slot, calls `OnCutsceneEnd()` |

`Start`, `Update` and `End` each wrap their work in `try/catch` and log failures through the mod logger. An exception in `OnCutsceneUpdate` will therefore not crash the game, but it will be logged **every frame** it occurs.

### `Start` overloads

```csharp
public virtual void Start()
public virtual void Start(float letterboxHeight, Color? color = null,
                          EaseFunction easing = null, int? duration = null)
```

The second overload force-enables the letterbox, clamps `letterboxHeight` to `0.01`-`0.5`, applies the optional overrides, and then calls `Start()`. `CutsceneSystem.PlayCutscene<T>()` always calls the parameterless `Start()`, so configure letterbox settings in your constructor or by property.

## Properties

### State

| Member | Type | Default | Description |
|---|---|---|---|
| `IsPlaying` | `bool` | `false` | Set `true` by `Start`, `false` by `End`. `CutsceneSystem` drops the cutscene when this goes false. |
| `ElapsedSeconds` | `float` (protected) | `0` | Seconds since `Start()`. The main clock for building timelines. |
| `IsUIHidden` | `bool` (protected) | `false` | Reset on start. Not consumed elsewhere in the provided files. |

### Global (static) flags

| Member | Default | Description |
|---|---|---|
| `Cutscene.DisableInputs` | `false` | When true, [`CutsceneInputPlayer`](Player-Control) zeroes the local player's controls. |
| `Cutscene.NoFallDamage` | `false` | Flag for your own fall-damage code to read. |
| `Cutscene.IsPlayerVisible` | `true` | Flag for your own player-draw code to read. |

> `NoFallDamage` and `IsPlayerVisible` are **only flags**. Nothing in this folder reads them. You must consume them in a `ModPlayer` (e.g. `ImmuneTo`/`PreHurt`, `HideDrawLayers`). See [Player Control](Cutscene-Player-Control#consuming-the-flags).

### Fade

| Member | Type | Default |
|---|---|---|
| `FadeAlpha` | `float` | `0` |
| `FadeColor` | `Color` | `Color.Black` |

### Letterbox

| Member | Type | Default |
|---|---|---|
| `EnableLetterbox` | `bool` | `false` |
| `LetterboxHeightPercentage` | `float` | `0.07` |
| `LetterboxColor` | `Color` | `Color.Black` |
| `LetterboxEasing` | `EaseFunction` | `EaseFunction.EaseQuadOut` |
| `LetterboxAnimationDuration` | `int` (frames) | `60` |

### Skip configuration (protected)

| Member | Type | Default | Description |
|---|---|---|---|
| `CanSkip` | `bool` | `true` | Set `false` in your constructor to make the scene unskippable. |
| `SkipHoldDuration` | `int` | `120` | Frames the key must be held. |
| `SkipAnimationFrameRate` | `int` | `5` | Frames per icon frame. |

## Overridable hooks

| Hook | Signature | Purpose |
|---|---|---|
| `OnCutsceneStart` | `protected virtual void OnCutsceneStart()` | One-time setup. Called at the end of `Start()`. |
| `OnCutsceneUpdate` | `protected virtual void OnCutsceneUpdate(GameTime)` | Per-frame logic; drive your timeline from `ElapsedSeconds`. |
| `OnCutsceneEnd` | `protected virtual void OnCutsceneEnd()` | Cleanup. Runs on normal finish, skip, **and** forced end. |
| `OnSkipTriggered` | `protected virtual void OnSkipTriggered()` | Called when the hold completes. Default starts the 1 s fade to black. Override to customise. |
| `DrawCutsceneContent` | `protected virtual void DrawCutsceneContent(SpriteBatch)` | Draw your own UI-space overlay. |
| `UsesLetterbox` | `protected virtual bool UsesLetterbox()` | Defaults to `EnableLetterbox`. Override for conditional bars. |
| `DrawSkipIndicator` | `public virtual void DrawSkipIndicator(SpriteBatch)` | Replace the skip prompt. |
| `Draw` | `public virtual void Draw(SpriteBatch)` | Replace the whole draw pipeline (rarely needed). |
| `Start` / `Update` / `End` | `public virtual` | Extend with `base.X()` calls if you need to wrap the lifecycle. |

> **`OnCutsceneEnd` is the single most important hook.** `End()` only restores `DisableInputs`. It does **not** reset `IsPlayerVisible`, `NoFallDamage`, zoom, camera lock, or shake. Undo anything you changed here.

## Fading

All fade helpers are protected and drive `FadeAlpha` / `FadeColor`. Call them from `OnCutsceneUpdate`.

```csharp
protected bool TimedFade(float targetAlpha, float duration, float delay = 0f,
                         Color? color = null, EaseFunction easing = null)
protected bool FadeIn (float duration, float delay = 0f, Color? color = null, EaseFunction easing = null)
protected bool FadeOut(float duration, float delay = 0f, Color? color = null, EaseFunction easing = null)
```

| Helper | Behaviour |
|---|---|
| `FadeIn` | If still inside the delay and `FadeAlpha == 0`, snaps to `1` (fully covered), then fades to `0`. "Fade in" means *from colour to scene*. |
| `FadeOut` | Fades to `1` (fully covered). |
| `TimedFade` | General form toward any `targetAlpha`. |

All return `true` once the fade has completed (`progress >= 1`) and `false` before the delay or while running, so you can chain steps:

```csharp
if (FadeOut(1.0f, delay: 5f, color: Color.White))
{
    // white-out finished, safe to teleport the player, etc.
}
```

**How the maths works:** each call computes `progress = clamp((ElapsedSeconds - delay) / duration)`, optionally eased, then does `FadeAlpha = Lerp(FadeAlpha, targetAlpha, progress)`. Because it lerps from the *current* alpha every frame, the visual curve is an exponential-style approach rather than a linear ramp, and it can only be called from one place per frame without fighting itself. Don't call `FadeIn` and `FadeOut` in the same frame.

## Skipping

Hold the keybind `KeybindsSystem.SkipCutsceneKeybind` to skip:

```mermaid
flowchart TD
    A[Key held] --> B[_skipHoldTime++ and icon animates]
    B --> C{_skipHoldTime >= SkipHoldDuration?}
    C -- no --> A
    C -- yes --> D["OnSkipTriggered()<br/>(starts 1 s fade to black)"]
    D --> E[FadeAlpha rises to 1 over 1 s]
    E --> F["End()"]
    F --> G["OnCutsceneEnd()"]
```

- Releasing the key before the threshold resets the hold counter.
- The on-screen prompt appears after **5 seconds** of cutscene time, or immediately when the key is held. It shows the assigned key name (or `[None]` if unbound) and an animated sunflower spinner (`TextureAssets.LoadingSunflower`, 19 frames).
- While the skip fade is running, `IsFinished()` is **not** polled and `OnCutsceneUpdate` still runs, so your timeline keeps ticking behind the fade. Make `OnCutsceneEnd` robust to being invoked at any point in the timeline.
- To disable skipping entirely, set `CanSkip = false` in the constructor.

## Letterbox configuration

If `EnableLetterbox` is true when `Start()` runs, the cutscene copies its letterbox properties to the static [`Letterbox`](Cutscene-Letterbox) and calls `Letterbox.Show()`. `End()` calls `Letterbox.Hide()`. During play, `Update` calls `Letterbox.Update()`.

## Music

```csharp
public void SetMusic(int? slot)
```

Pins a music slot while the cutscene plays: it writes `Main.musicBox2` immediately and re-applies it every update (vanilla clears it each frame). Passing `null` is a no-op, and the slot is released on `End()`. Typically called from the constructor:

```csharp
SetMusic(Assets.Music.Cinematic.Resurgence.Slot);
```

## Player and NPC helpers

All are `protected` conveniences that operate on `Main.LocalPlayer` or `Main.npc`.

| Method | Description |
|---|---|
| `ControlsOFF()` / `ControlsON()` (static) | Set/clear `DisableInputs`. `ControlsON` is called automatically on `End()`. |
| `FallDamageOFF()` / `FallDamageON()` (static) | Set/clear `NoFallDamage`. |
| `InvisOFF()` / `InvisON()` (static) | `InvisON()` sets `IsPlayerVisible = false`; `InvisOFF()` sets it back to `true`. |
| `SetPlayerPosition(Vector2 newPos)` | Teleports `position` and `oldPosition` (avoids interpolation stutter) and zeroes velocity. `newPos` is the **top-left** position. |
| `FreezePlayer()` | Zeroes velocity and pins `position` to `oldPosition`. Call every frame. |
| `MovePlayerSmooth(Vector2 targetPos, float speed)` | Steers toward a **centre** position at `speed` px/frame; snaps when within one step. |
| `GetNPC(int npcType)` | First active NPC of that type, or `null`. |
| `SetNPCPosition(NPC npc, Vector2 newPos)` | Null-safe teleport with the same anti-stutter treatment. |
| `GetSafeDrawingArea()` | Returns `Letterbox.GetSafeArea()`: the rectangle between the bars. Use it to lay out text/UI. |

> The method names describe the *effect* (`InvisON` = invisibility on, `FallDamageOFF` = fall damage off), while the backing flags have the opposite polarity (`IsPlayerVisible = false`, `NoFallDamage = true`). Check the table above if in doubt.

## Drawing

`Draw` is only active while `IsPlaying`. Default order: `DrawFade` then `DrawCutsceneContent` then letterbox then skip indicator ([details](Architecture#draw-order-inside-cutscenedraw)). `DrawCutsceneContent` is called inside a `SpriteBatch` that is already begun with `Main.UIScaleMatrix`, so draw in **screen/UI coordinates**, not world coordinates.
