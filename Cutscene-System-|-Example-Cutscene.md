# Example: The Eye of Cthulhu Wake

A complete, production cutscene that plays when the Eye of Cthulhu dies. The corpse's gore lifts into the air, glowing with violet ink; a vortex opens above it; the remains spiral in and are swallowed; the vortex closes.

It showcases nearly every part of the framework: letterbox, music pinning, camera move-out/return, staged timelines, custom particles, and render-target VFX.

## Contents
- [Files](#files)
- [End-to-end flow](#end-to-end-flow)
- [Trigger: `EyeOfCthulhuWake`](#trigger-eyeofcthulhuwake)
- [The staging system](#the-staging-system)
- [The cutscene timeline](#the-cutscene-timeline)
- [Multiplayer behaviour](#multiplayer-behaviour)
- [Patterns worth copying](#patterns-worth-copying)

---

## Files

| File | Role |
|---|---|
| `EyeOfCthulhuWake.cs` | `GlobalNPC` trigger + `EyeOfCthulhuWakeSystem` staging |
| `EyeOfCthulhuWakeCutscene.cs` | The `Cutscene` subclass |
| `EyeGoreParticle.cs` | Gore piece particle ([details](Cutscene-System-%7C-#eyegoreparticle)) |
| `InkSparkParticle.cs` | Spark particle ([details](Cutscene-System-%7C-#inksparkparticle)) |
| `GoreSilhouetteRenderer.cs` | Shader-fused silhouette ([details](Cutscene-System-%7C-Gore-and-Ink-VFX#silhouette-renderer)) |

## End-to-end flow

```mermaid
sequenceDiagram
    participant NPC as Eye of Cthulhu
    participant GN as EyeOfCthulhuWake (GlobalNPC)
    participant WS as EyeOfCthulhuWakeSystem
    participant CS as CutsceneSystem
    participant CU as EyeOfCthulhuWakeCutscene

    NPC->>GN: HitEffect (life <= 0)
    GN->>WS: Arm(center, firstKill: true)
    NPC->>GN: OnKill
    GN->>GN: set SeenEyeOfCthulhuWake flag, Dryad hook
    Note over WS: next tick
    WS->>WS: Stage(): convert vanilla gore → EyeGoreParticles, InikiField.Bloom
    Note over WS: countdown reaches 45 ticks
    WS->>CS: PlayCutscene<EyeOfCthulhuWakeCutscene>()
    CS->>CU: Start()
    loop each frame (≈11.6 s)
        CU->>CU: stage logic drives pieces, vortex, camera
    end
    CU->>CU: End(): return camera, close vortex, release pieces
```

## Trigger: `EyeOfCthulhuWake`

`GlobalNPC` with two hooks:

- **`HitEffect`**: when the NPC is the Eye of Cthulhu, `life <= 0` and not a dedicated server, calls `EyeOfCthulhuWakeSystem.Arm(npc.Center, firstKill: true)`. `HitEffect` is used because it fires on **clients** at the moment of death, where the cutscene must run.
- **`OnKill`**: sets `DownedBossSystem.SeenEyeOfCthulhuWake` via `NPC.SetEventFlagCleared(ref ..., -1)` (which also syncs the flag in world data) and notifies `DryadArrivalSystem`.

## The staging system

`EyeOfCthulhuWakeSystem : ModSystem` is a small state machine, ticking in `PostUpdateEverything` (client only, not in the main menu).

```mermaid
stateDiagram-v2
    [*] --> Idle: countdown = -1
    Idle --> Armed: Arm()  [countdown = 0]
    Armed --> Armed: tick (Stage() once, then countdown++)
    Armed --> Idle: countdown >= 45 → PlayCutscene (if playCutscene)
```

| Member | Description |
|---|---|
| `Arm(Vector2, bool firstKill)` | First call wins per death (guarded by `countdown >= 0`). Stores the death centre and whether to play the scene. |
| `Active` | True from death until hand-off (`countdown >= 0`); other scenes can wait on it. |
| `Pieces` | `IReadOnlyList<EyeGoreParticle>` of live remains (pruned each tick). The cutscene drives these. |
| `Center` | Where the Eye died. |
| `QUEUE_DELAY = 45` | Ticks between death and cutscene start. |

**`Stage()`** runs once, one tick after death ("so vanilla's gore is certainly on the ground by now"). It spawns 2 pieces for each of vanilla gore types 6-10 (`EyeGore` table of `WakeGore` records), each wearing the base game's own gore texture via `TextureOverride`, with random velocity, rotation and scale jitter, and a 22-second life. It then calls `InikiField.Bloom(center, radius: 120f)` for the first ink billow. Pieces are long-lived on purpose: the vortex kills them, not a timer.

`ClearWorld` and `OnWorldUnload` reset all state so nothing leaks between worlds.

## The cutscene timeline

`EyeOfCthulhuWakeCutscene : Cutscene` constructor:

```csharp
EnableLetterbox = true;
LetterboxHeightPercentage = 0.085f;
LetterboxAnimationDuration = 75;
SetMusic(Assets.Music.Cinematic.Resurgence.Slot);
```

Stage boundaries (seconds from start; each constant is when that stage **ends**):

| Stage | Window | What happens |
|---|---|---|
| **Hold** | 0 - 1.7 | Nothing moves. Plays a rift SFX and applies a short radial blur (`RadialBlurEffect.Set(0.4f, ticks: 10)`). |
| **Lift** | 1.7 - 3.8 | Pieces switch to `GoreDrift.Float`; `GlowEnvelope` ramps 0→1 (glow and ink fade in). Camera is sent to the vortex centre once (`MoveCameraOut`, 3 s). |
| **Summon** | 3.8 - 6.2 | Vortex fades in to 42 % (`SUMMON_FADE`), `Progress = 0`. Pieces keep floating at full glow. |
| **Draw** | 6.2 - 10.0 | Pieces switch to `GoreDrift.Drawn`, get `VortexCenter` and rising `VortexProgress`; they spiral in and die. Vortex fades 42 %→100 % in the first ~45 % of the stage; `InkVortex.Progress` tracks the stage. |
| **Close** | 10.0 - 11.6 | `GlowEnvelope` and `InkVortex.Fade` fall to 0 together. |

`IsFinished()` is `ElapsedSeconds >= CLOSE_END (11.6)`.

**`OnCutsceneStart`** picks the focus: the Eye's death centre if pieces exist, else 120 px above the player, then calls `InkVortex.Open(focus)`.

**`OnCutsceneEnd`** (also runs on skip) returns the camera over 1 s, closes the vortex, and sets all pieces back to `Tumble` with zero glow so any survivors drop and fade as ordinary debris. It also clears the `cameraMovedOut` latch.

### Why every stage re-applies its state

Each stage method sets properties on all pieces **every frame** (`Drift`, `GlowEnvelope`, ...). That makes the timeline idempotent and **skip-safe**: whatever moment a skip lands on, the next frame's stage logic or `OnCutsceneEnd` leaves the world in a valid state.

### `Ramp` helper

```csharp
private static float Ramp(float now, float from, float to)
    => MathHelper.SmoothStep(0f, 1f, MathHelper.Clamp((now - from) / MathF.Max(to - from, 0.0001f), 0f, 1f));
```

Time → eased 0-1 progress inside a stage window; the `Max(..., 0.0001f)` guards against zero-length stages.

## Multiplayer behaviour

- `HitEffect` runs on every client that sees the Eye die, so **each such client plays the cutscene locally**. Nothing is sent over the network by the cutscene itself.
- The `SeenEyeOfCthulhuWake` flag is world data and syncs.
- The `!Main.dedServ` guards keep all of it off the server.

> In the provided code `Arm` is called with a literal `firstKill: true`, and the inline comment suggests the intent was to read the "seen" flag before `OnKill` sets it. As written, the cutscene is not gated by `SeenEyeOfCthulhuWake` in these files. See [Known Issues](Known-Issues#the-eye-cutscene-plays-on-every-kill).

## Patterns worth copying

1. **Separate "stage" from "scene".** The ModSystem owns data and timing for *world-side* effects; the cutscene only *drives* them. The scene reads `EyeOfCthulhuWakeSystem.Pieces`, and the renderer reads the same list.
2. **Derive visuals from state, not from the scene.** `GoreSilhouetteRenderer` computes its envelope from the pieces' `GlowEnvelope` and doesn't ask the cutscene anything, so effects shut down by themselves if the scene is skipped.
3. **Latch one-shot calls** (`cameraMovedOut`).
4. **Put cleanup in `OnCutsceneEnd`** and make it valid from any timeline position.
5. **Hand leftovers back to normal behaviour** (`Drift = Tumble`) rather than deleting them.
