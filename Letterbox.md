# Letterbox

`public static class Letterbox` and `public class LetterboxSystem : ModSystem`
Namespace: `TrelamiumIII.Core.Graphics.Cinematics`

Animated cinematic black bars at the top and bottom of the screen, with soft gradient inner edges. Cutscenes drive it automatically via `EnableLetterbox`, but it is a standalone static class and can be used for dialogue or any other "cinematic mode" moment.

## How the bars are sized

```
bar height (px) = Main.screenHeight × HeightPercentage × easedProgress
```

`HeightPercentage` is clamped to `0.01`-`0.5` through `Show`. `0.07` (7 % per bar) is the default and `0.085` was used for the Eye example. Alpha scales with bar height, so bars fade in as they grow.

## Properties

| Member | Type | Default | Description |
|---|---|---|---|
| `LetterboxHeight` | `int` (get) | `0` | Current bar height in pixels |
| `HeightPercentage` | `float` | `0.07` | Target height as fraction of screen height |
| `LetterboxColor` | `Color` | `Black` | Bar colour |
| `EasingFunction` | `EaseFunction` | `EaseQuadOut` | Animation curve |
| `AnimationDurationFrames` | `int` | `60` | Show/hide duration in frames |
| `BorderSize` | `int` | `20` | Gradient edge thickness in px (0 disables) |
| `BorderIntensity` | `float` | `0.5` | Peak opacity of the gradient edge (0-1) |
| `IsActive` | `bool` (get) | | `LetterboxHeight > 0` |
| `IsAnimating` | `bool` (get) | | A show/hide animation is in progress |
| `AnimationProgress` | `float` (get) | | 0-1 progress while animating, otherwise 1 (shown) or 0 (hidden) |

## Methods

```csharp
public static void Initialize(Texture2D pixelTex);
public static void Show(int? duration = null, float? heightPercentage = null, float? opacity = null,
                        EaseFunction easing = null, int? borderSize = null, float? borderIntensity = null);
public static void Hide(int? duration = null, EaseFunction easing = null);
public static void Toggle();
public static void Update();
public static void Draw(SpriteBatch spriteBatch);
public static void Draw(SpriteBatch spriteBatch, float heightPercent = 0.07f);
public static void DrawWithCustomGradient(SpriteBatch spriteBatch, int borderSize, float borderIntensity);
public static Rectangle GetSafeArea();
```

| Method | Notes |
|---|---|
| `Initialize` | Supplies a 1×1 white pixel. `LetterboxSystem.PostSetupContent` calls it with `TextureAssets.MagicPixel`. Falls back to `MagicPixel` if never set. |
| `Show` | No-op if already fully shown. Optional arguments *overwrite the stored settings* (they persist). `opacity` sets a max opacity (`targetOpacity`) that is **not** reset automatically. |
| `Hide` | No-op if already hidden and idle. |
| `Toggle` | Shows if showing, else hides. Note it checks the *target* state, so toggling mid-animation reverses direction. |
| `Update` | Advances the animation one frame. Runs automatically; see the [double-update note](Known-Issues#letterbox-animates-faster-than-configured). |
| `Draw(sb)` | Draws top/bottom bars plus gradient edges. |
| `Draw(sb, heightPercent)` | Same, but normalises alpha against a custom percentage, handy for dialogue bars whose target differs from the cutscene's. |
| `DrawWithCustomGradient` | One-off gradient size/intensity without touching the stored defaults. |
| `GetSafeArea` | `Rectangle(0, LetterboxHeight, screenWidth, screenHeight - 2*LetterboxHeight)`: where it's safe to draw text. |

> Overload resolution: a call `Letterbox.Draw(spriteBatch)` binds to the first overload (an exact match with no optional parameter beats one that needs a default). Call `Draw(spriteBatch, 0.1f)` explicitly to use the second.

## Using it from a cutscene

```csharp
public MyCutscene()
{
    EnableLetterbox            = true;
    LetterboxHeightPercentage  = 0.085f;
    LetterboxColor             = Color.Black;
    LetterboxEasing            = EaseFunction.EaseQuadOut;
    LetterboxAnimationDuration = 75;   // frames
}
```

`Start()` copies those to `Letterbox` and calls `Show()`. `End()` calls `Hide()`. You can also hide it earlier or change it mid-scene by calling `Letterbox.Hide(...)` / `Letterbox.Show(...)` yourself.

## Using it standalone

```csharp
Letterbox.Show(duration: 40, heightPercentage: 0.10f);   // enter dialogue mode
// ...
Letterbox.Hide(duration: 30);
```

`LetterboxSystem` keeps animating via `PostUpdateEverything` and hides the HUD while bars are visible, but **drawing** of standalone bars must be done by you (e.g. from an interface layer). Cutscene bars are drawn by `Cutscene.Draw`.

## LetterboxSystem

`ModSystem` that:

- Only loads on non-server (`IsLoadingEnabled` returns `Main.netMode != NetmodeID.Server`).
- Calls `Letterbox.Initialize(TextureAssets.MagicPixel.Value)` in `PostSetupContent`.
- Calls `Letterbox.Update()` every tick.
- While `Letterbox.IsActive`, deactivates the HUD layers in its own `UILayersToHide` list (same as [`CutsceneSystem`](Cutscene-System#hud-hiding) minus `Settings Button` and `Cursor`).

Add your own mod's interface layers to this list, too, if you want them hidden during standalone letterbox use.

## Animation details

```mermaid
flowchart LR
    S["Show()"] --> F0["currentFrame = 0"]
    F0 --> U["Update(): currentFrame++"]
    U --> P["progress = frame / duration"]
    P --> E{"showing?"}
    E -- yes --> A["eased = Ease(progress)"]
    E -- no --> B["eased = 1 - Ease(progress)"]
    A --> H["height = screenH × pct × eased"]
    B --> H
    U --> D{"frame ≥ duration?"}
    D -- yes --> Z["snap to exact final height<br/>isAnimating = false"]
```

The final frame snaps to exactly `screenHeight × pct` (shown) or `0` (hidden), avoiding rounding drift.
