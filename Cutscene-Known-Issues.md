# Known Issues & Gotchas

These were identified by reading the source. Items marked **Bug?** look unintended; **Gotcha** items are working-as-coded behaviours that commonly surprise people. Verify against your build before acting.

## Contents
- [Camera pan cannot be replayed without Reset](#camera-pan-cannot-be-replayed-without-reset)
- [Camera can stay on the secondary pan target](#camera-can-stay-on-the-secondary-pan-target)
- [Letterbox animates faster than configured](#letterbox-animates-faster-than-configured)
- [The Eye cutscene plays on every kill](#the-eye-cutscene-plays-on-every-kill)
- [Eye hold stage re-fires SFX every frame](#eye-hold-stage-re-fires-sfx-every-frame)
- [Cutscene time is per-frame, camera time is per-tick](#cutscene-time-is-per-frame-camera-time-is-per-tick)
- [End() only restores input](#end-only-restores-input)
- [Camera path ends with a cut](#camera-path-ends-with-a-cut)
- [Zero-vector sentinel](#zero-vector-sentinel)
- [Fade helpers lerp from the current value](#fade-helpers-lerp-from-the-current-value)
- [Skip indicator draws the icon twice](#skip-indicator-draws-the-icon-twice)
- [Flags that nothing enforces](#flags-that-nothing-enforces)
- [Two HUD hide lists](#two-hud-hide-lists)
- [No constructor arguments](#no-constructor-arguments)
- [Troubleshooting FAQ](#troubleshooting-faq)

---

## Camera pan cannot be replayed without Reset

**Bug?** `PanModifier` keeps a private `Timer` that only `Reset()` zeroes. `CameraSystem.DoPanAnimation` / `DoPanAnimationOffset` set the duration and targets but never reset it, so a second pan starts with the timer already at the end of the previous one (it stays at `TotalDuration`).

**Workaround:** call `CameraSystem.Reset()` before each new pan (note this also clears shake, lock and the other modifiers). `MoveCameraOut`, `ReturnCamera` and `CreateCameraPath` *do* reset their timers.

**Fix:** reset the timer inside `DoPanAnimation*` (e.g. add a public `Restart()` to `PanModifier` that sets `Timer = 0`, and call it from both methods).

## Camera can stay on the secondary pan target

**Bug?** When `secondaryTarget` is supplied, the second half of the pan interpolates toward it. At `Timer == TotalDuration` the same branch still evaluates with progress 1, so the camera is held at the secondary target while the modifier keeps being added (its duration and primary target remain non-zero). There is no built-in "return to player" after a secondary pan. Plan a `ReturnCamera` / `Reset()` as appropriate.

## Letterbox animates faster than configured

**Bug?** While a cutscene has `EnableLetterbox`, `Letterbox.Update()` is called from **both** `Cutscene.Update` (per rendered frame) and `LetterboxSystem.PostUpdateEverything` (per tick). The animation advances roughly twice per frame, so a configured duration of N frames completes in about N/2. Hiding after the cutscene ends is only driven by the system, so the show and hide animations run at different effective speeds.

**Fix:** remove the `Letterbox.Update()` call from `Cutscene.Update`, or remove it from `LetterboxSystem` if you always use cutscene-driven bars. Alternatively double the configured duration to compensate.

## The Eye cutscene plays on every kill

**Bug?** `EyeOfCthulhuWake.HitEffect` calls `Arm(npc.Center, firstKill: true)` with a literal `true`, while the comment says the intent was to read `SeenEyeOfCthulhuWake` before `OnKill` sets it. Nothing in the provided files reads the flag. Unless gated elsewhere, the cutscene plays after every Eye kill. Intended fix:

```csharp
bool firstKill = !DownedBossSystem.SeenEyeOfCthulhuWake;
EyeOfCthulhuWakeSystem.Arm(npc.Center, firstKill);
```

## Eye hold stage re-fires SFX every frame

**Gotcha** (probably unintended): in the Hold stage (`now < 1.7 s`) the cutscene calls `SoundEngine.PlaySound(...)` and `RadialBlurEffect.Set(...)` inside `OnCutsceneUpdate`, which runs **every frame**. That is about 100 sound triggers over 1.7 s. If a single hit was intended, gate it with a latch:

```csharp
if (!rumbled) { SoundEngine.PlaySound(...); rumbled = true; }
```

The blur call is probably intentional (it refreshes a 10-tick effect), but the sound likely isn't.

## Cutscene time is per-frame, camera time is per-tick

`CutsceneSystem` updates the cutscene from `On_Main.DoDraw`, so `ElapsedSeconds`, the skip hold counter (`SkipHoldDuration` = 120 *updates*) and letterbox frames count **rendered frames**. Camera and zoom modifiers advance in `PostUpdateEverything`, i.e. per **tick**. In tModLoader's fixed 60 FPS loop they line up, but with frame-skipping, low FPS, or uncapped framerates they can drift.

## End() only restores input

`Cutscene.End()` calls `ControlsON()` and hides the letterbox. It does **not** touch `IsPlayerVisible`, `NoFallDamage`, camera lock, shake, zoom, music (beyond releasing the pinned slot), or any custom state. Always clean up in `OnCutsceneEnd`; it also runs when the player skips. See the [cleanup checklist](Cutscene-Player-Control#cleanup-checklist).

## Camera path ends with a cut

When `CameraPathModifier` finishes (`CurrentSegment >= WayPoints.Count - 1`) its `Update` stops writing a position, so the camera immediately resumes normal tracking, which is a hard cut. End the path near the player, or follow with a `MoveCameraOut`/`ReturnCamera`, to hide it.

## Zero-vector sentinel

Pan and move modifiers treat `PrimaryTarget`/`Target == Vector2.Zero` as "inactive". A target at exactly world origin (0, 0) is therefore impossible. Not a practical issue in Terraria worlds, but worth knowing.

## Fade helpers lerp from the current value

`TimedFade` does `FadeAlpha = Lerp(FadeAlpha, target, progress)` every frame, where `progress` runs 0→1. The curve is therefore not a simple linear/eased tween (it moves faster than the nominal curve, and `FadeIn` special-cases a start value of 1). It reaches the target when `progress >= 1`. For exact curves, compute `FadeAlpha` yourself from `ElapsedSeconds`:

```csharp
FadeAlpha = 1f - MathHelper.Clamp(ElapsedSeconds / 2f, 0f, 1f);
```

Don't call opposing fade helpers in the same frame.

## Skip indicator draws the icon twice

**Gotcha** (cosmetic): while skipping, `DrawSkipIndicator` draws the spinner in the first block and then again in the text-positioning block at the same location. It's invisible in practice (same position, same frame), but it's a redundant draw call.

## Flags that nothing enforces

`Cutscene.NoFallDamage` and `Cutscene.IsPlayerVisible` are only flags in this codebase. If they appear to do nothing, you haven't wired them into a `ModPlayer`. See [Consuming the flags](Cutscene-Player-Control#consuming-the-flags). Also, `IsUIHidden` is set but never read.

## Two HUD hide lists

`CutsceneSystem.UILayersToHide` and `LetterboxSystem.UILayersToHide` are separate arrays with slightly different contents (the cutscene list also hides `Settings Button` and `Cursor`). Updating one doesn't update the other.

## No constructor arguments

`PlayCutscene<T>()` needs `new()`. For parameterised scenes pass data via static state set just before the call (as the Eye example does), or extend `CutsceneSystem` with an overload that accepts a pre-built instance.

---

## Troubleshooting FAQ

**My cutscene never ends.**
`IsFinished()` is the only automatic exit. Make sure it eventually returns true (`ElapsedSeconds >= N` is the usual test), or call `CutsceneSystem.EndCurrentCutscene()`. If the skip fade is running it will end on its own after 1 s.

**The player is stuck after the cutscene.**
Inputs are restored automatically, but invisibility, no-fall-damage, zoom, camera lock etc. are not. Reset them in `OnCutsceneEnd`.

**The camera doesn't move / jumps to the wrong place.**
Coordinates are the camera **centre** in world pixels (e.g. `npc.Center`), not tile coordinates and not top-left. Also check you're not simultaneously locked (`CameraSystem.IsLocked`) and that only one of pan/move/path is active.

**A second `DoPanAnimation` does nothing.**
See [Camera pan cannot be replayed](#camera-pan-cannot-be-replayed-without-reset).

**Letterbox bars appear instantly or too quickly.**
See [double update](#letterbox-animates-faster-than-configured).

**Skip prompt doesn't show a key name.**
It shows `[None]` when `SkipCutsceneKeybind` is unbound. Players must assign it in Controls.

**HUD elements from my mod still show during the cutscene.**
Add the layer names to `CutsceneSystem.UILayersToHide`.

**Render-target effects jitter while zooming.**
Build them in `On_Main.CheckMonoliths` like `GoreSilhouetteRenderer`; `ZoomHandler` primes the frame's zoom before that point so targets match the composite.

**Errors are logged every frame.**
`Cutscene.Update` catches exceptions around the whole update body, so a throw in `OnCutsceneUpdate` repeats each frame. Fix the exception or guard with a latch.
