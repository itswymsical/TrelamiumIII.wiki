`public class ZoomHandler : ModSystem`
Namespace: `TrelamiumIII.Core.Graphics.Cinematics.Camera`

Provides eased game-zoom control for cinematics. It layers on top of vanilla's `Main.GameZoomTarget` and exposes two independent mechanisms: an **override zoom animation** and an additive **flat zoom** nudge.

## API

```csharp
public static void SetZoomAnimation(float zoomValue, int maxTimer = 60);
public static void AddFlatZoom(float value);

public static float ExtraZoomTarget { get; }          // private set
public static float ClampedExtraZoomTarget { get; }   // min(1, ExtraZoomTarget)
public static Vector2 ScaleVector { get; }            // (zoomOverride + flatZoom) on both axes
public static float zoomOverride;                      // public field, current eased zoom
```

### `SetZoomAnimation(zoom, ticks)`

Starts an animation from the **current** override zoom to `zoom` over `ticks` ticks using `SmoothStep`.

```csharp
ZoomHandler.SetZoomAnimation(1.6f, 90);   // push in over 1.5 s
// ... later
ZoomHandler.SetZoomAnimation(Main.GameZoomTarget, 60);   // ease back
```

**Handing control back to vanilla:** when the timer completes and the target equals `Main.GameZoomTarget`, `maxTimer` resets to `0` and `zoomOverride` snaps to `Main.GameZoomTarget`, i.e. vanilla zoom is in charge again. So to "reset" the zoom, animate back to `Main.GameZoomTarget` (rather than a hard-coded `1f`) so the user's own zoom setting is respected.

### `AddFlatZoom(value)`

Adds `value` to a **per-tick** additive zoom target. `flatZoomTarget` is zeroed at the end of every `TickZoom()`, so the nudge lasts only as long as you keep calling it every tick; when you stop, it eases back out over ~30 ticks (`SmoothStep`). It's designed for "pulse while X is happening" effects (e.g. a slight zoom while a boss charges).

```csharp
// inside OnCutsceneUpdate or a ModSystem tick:
if (charging) ZoomHandler.AddFlatZoom(0.05f);
```

## Frame order and why `PrimeFrameZoom` exists

```mermaid
sequenceDiagram
    participant V as Vanilla
    participant Z as ZoomHandler
    V->>V: DoDraw_UpdateCameraPosition
    V->>Z: [hook] PrimeFrameZoom
    Z->>Z: UpdateZoom()
    Z->>V: Main.GameViewMatrix.Zoom = ScaleVector
    Z->>V: read TransformationMatrix (force rebuild now)
    V->>V: CheckMonoliths (render targets)
    V->>Z: ModifyTransformMatrix
    Z->>V: Transform.Zoom = ScaleVector (same value)
```

Vanilla writes the frame's zoom only **after** `Main.CheckMonoliths`. Any render target built in that method (fields, residue canvases, shockwaves) would therefore use *last* frame's zoom and then be composited with *this* frame's, which causes visible jitter while zoom is easing. `PrimeFrameZoom` hooks `On_Main.DoDraw_UpdateCameraPosition` to apply this frame's zoom early, and `ModifyTransformMatrix` re-applies the same value so later code sees no difference. It also touches `TransformationMatrix` immediately, because a dirtied matrix rebuilds against whatever viewport is bound when next read.

If you build your own screen-space render targets in `CheckMonoliths` (as the [Gore & Ink VFX](Cutscene-Gore-and-Ink-VFX) do), this is why they stay stable during zooms.

## Notes

- The hook is only registered when `!Main.dedServ`.
- `TickZoom()` runs in `PostUpdateEverything`, so timers are in **ticks**.
- `ExtraZoomTarget`'s setter (used internally) captures the current zoom as the animation start and resets the timer.
- Zoom also affects the [`GoreSilhouetteRenderer`](Cutscene-Gore-and-Ink-VFX#silhouette-renderer): it reads `Main.GameViewMatrix.Zoom` to keep its world-locked wobble correct.
