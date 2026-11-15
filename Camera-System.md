# Camera System

`public class CameraSystem : ModSystem`
Namespace: `TrelamiumIII.Core.Graphics.Cinematics.Camera`

A static façade over three tModLoader `ICameraModifier`s (pan, move, path) plus a hard **lock** and screen **shake**. All coordinates are **world-space pixel positions of the camera *centre*** (e.g. `npc.Center`), not top-left screen positions. The modifiers subtract half the screen size internally.

## Contents
- [Quick reference](#quick-reference)
- [Modes in detail](#modes-in-detail)
- [Precedence](#precedence-when-several-are-active)
- [How it works internally](#how-it-works-internally)
- [Easing functions](#easing-functions)
- [Reset](#reset)

---

## Quick reference

| Goal | Call |
|---|---|
| Go to a point, hold, come back later | `MoveCameraOut(duration, target)` then `ReturnCamera(duration)` |
| Player → point → player (automatic round trip) | `DoPanAnimation(duration, target)` |
| Player → point → another point | `DoPanAnimation(duration, target, secondaryTarget)` |
| Custom start → end | `DoPanAnimationOffset(duration, origin, target)` |
| Multi-stop flythrough | `CreateCameraPath(waypoints, durations)` |
| Freeze camera on a point | `LockCamera(position)` / `UnlockCamera()` |
| Screen shake | `CameraSystem.shake = N;` |
| Clear everything | `CameraSystem.Reset()` |

Durations are in **ticks** (60 per second). Use your `TimeConversion.SetTime(secs: x)` helper to convert.

## Modes in detail

### Move out / return

```csharp
public static void MoveCameraOut(int duration, Vector2 target, Func<Vector2, Vector2, float, Vector2> ease = null)
public static void ReturnCamera(int duration, Func<Vector2, Vector2, float, Vector2> ease = null)
```

- `MoveCameraOut` eases from the camera's normal position (player-follow) to `target` over `duration` ticks, then **holds there indefinitely**.
- `ReturnCamera` eases from `target` back to the normal camera position. Call it from `OnCutsceneEnd` or whenever you're done.
- Both reset the internal timer, so they can be reused repeatedly.
- Default easing is `Vector2.SmoothStep`.
- A `target` of exactly `Vector2.Zero` is treated as "inactive" (the sentinel value), so you can't point the camera at world origin.
- After a return completes, the modifier's `Finished` becomes true and it tracks the player naturally. The `Returning` end position is `OriginalCameraCenter`, so there is no snap.

```csharp
// 3 s glide to the boss, hold, then 1 s return
CameraSystem.MoveCameraOut(180, boss.Center);
// ...later
CameraSystem.ReturnCamera(60);
```

### Pan

```csharp
public static void DoPanAnimation(int duration, Vector2 target, Vector2 secondaryTarget = default,
    Func<..> easeIn = null, Func<..> easeOut = null, Func<..> easePan = null)

public static void DoPanAnimationOffset(int duration, Vector2 origin, Vector2 target, Func<..> easePan = null)
```

`DoPanAnimation` plays over `duration` ticks split into two halves:

| Half | No `secondaryTarget` | With `secondaryTarget` |
|---|---|---|
| 1st | Player → `target` (`easeIn`, default SmoothStep) | Player → `target` (`easeIn`) |
| 2nd | `target` → player (`easeOut`, default SmoothStep) | `target` → `secondaryTarget` (`easePan`, default Lerp) |

`DoPanAnimationOffset` is a simple `origin → target` interpolation over the full duration with `easePan` (default `Lerp`), independent of the player.

> **Re-use caveat:** the pan's internal timer is only zeroed by `CameraSystem.Reset()`. Calling `DoPanAnimation` a second time without a `Reset()` will not restart the animation. See [Known Issues](Cutscene-Known-Issues#camera-pan-cannot-be-replayed-without-reset).

### Path

```csharp
public static void CreateCameraPath(List<Vector2> waypoints, List<int> durations,
                                    Func<Vector2, Vector2, float, Vector2> easing = null)
```

A multi-point flythrough:

- `waypoints[i] → waypoints[i+1]` takes `durations[i]` ticks (so provide `waypoints.Count - 1` durations; a missing duration falls back to 60 ticks).
- Default easing is `Vector2.SmoothStep` **per segment** (so the camera eases to a stop at every waypoint). Pass `Vector2.Lerp` for constant-speed travel through waypoints.
- Calling `CreateCameraPath` resets and restarts the path.
- The path activates when `WayPoints.Count > 1` and is finished once `CurrentSegment >= WayPoints.Count - 1`.

```csharp
CameraSystem.CreateCameraPath(
    [ spawn.Center, altar.Center, boss.Center ],
    [ 90, 120 ],                // 1.5 s then 2 s
    Vector2.Lerp);
```

> The path leaves no "return" motion: when it finishes, the camera reverts to normal tracking. Plan your last waypoint near the player, or accept the cut.

### Lock

```csharp
public static void LockCamera(Vector2 position)
public static void UnlockCamera()
public static bool IsLocked { get; }
public static Vector2 LockedPosition { get; }
```

Pins `Main.screenPosition` to `position - screenSize/2` every frame, **bypassing all modifiers and shake**. It is instantaneous (no easing), so use it for locked-off shots or after another move has arrived.

### Shake

```csharp
CameraSystem.shake = 12;   // public static int
```

`shake` is used as the strength of a `PunchCameraModifier` added every frame and decrements by 1 per frame down to 0, so it's a self-decaying value. Set it to a larger number for a stronger/longer rumble. Shake is skipped while the camera is **locked**.

## Precedence when several are active

`ModifyScreenPosition` adds modifiers in this order: **pan, move, path, shake**. Each of pan/move/path writes an absolute camera position, so when more than one is active the **last added wins** (path > move > pan). Lock overrides all of them. Avoid running overlapping modes unless you want that behaviour.

## How it works internally

```mermaid
flowchart TD
    subgraph Tick["Each tick"]
      P["PostUpdateEverything<br/>advance pan/move/path timers"]
      M["ModifyScreenPosition"]
    end
    M --> L{"_isLocked?"}
    L -- yes --> LK["Main.screenPosition = locked pos<br/>return"]
    L -- no --> A["Add Pan if active"]
    A --> B["Add Move if active"]
    B --> C["Add Path if >1 waypoint"]
    C --> S["Add PunchCameraModifier(shake)<br/>shake--"]
```

- The façade owns **one instance** of each modifier. Each modifier's `UniqueIdentity` (`"TrelamiumIII Camera Pan"`, `"... Move"`, `"... Path"`) lets vanilla's camera stack avoid stacking duplicates when they're re-added each frame.
- Timers advance in `PostUpdateEverything` via `PassiveUpdate()` (per tick), independent of the cutscene's per-frame update.
- Each modifier computes camera position relative to `CameraInfo.OriginalCameraCenter` (the player-follow position), which is why the move/pan "return" targets land back on the player.

## Easing functions

Every ease parameter has the signature `Func<Vector2, Vector2, float, Vector2>`, i.e. `(start, end, t) => position`. Any of these XNA/FNA methods fit directly:

| Function | Feel |
|---|---|
| `Vector2.Lerp` | Constant speed |
| `Vector2.SmoothStep` | Ease in and out (default for most) |
| `Vector2.CatmullRom`, `Vector2.Hermite` | Don't fit this 3-arg signature. Wrap in a lambda. |

Custom example, ease-out cubic:

```csharp
static Vector2 EaseOutCubic(Vector2 a, Vector2 b, float t)
    => Vector2.Lerp(a, b, 1f - MathF.Pow(1f - t, 3f));

CameraSystem.MoveCameraOut(90, target, EaseOutCubic);
```

## Reset

```csharp
public static void Reset()
```

Clears shake, lock and all three modifiers. It is called automatically on `OnWorldLoad`. Call it manually before starting a new pan (see caveat above) or in emergency cleanup. `Unload()` nulls the modifier instances.
