Back to [Cutscene System](Cutscene-System-(Home)).

| File | Type | Role |
|---|---|---|
| `Cutscene.cs` | `abstract class Cutscene` | Base class: lifecycle, fade, skip, letterbox config, player/NPC helpers |
| `CutsceneSystem.cs` | `ModSystem` | Owns the active cutscene, hooks update/draw, hides HUD layers |
| `CutsceneInputPlayer.cs` | `ModPlayer` | Clears local-player controls while `Cutscene.DisableInputs` is set |
| `Letterbox.cs` | `static class Letterbox` + `LetterboxSystem : ModSystem` | Animated cinematic bars with gradient edges; HUD hiding while visible |
| `CameraSystem.cs` | `ModSystem` | Public camera API: pan, move out/return, path, lock, shake |
| `PanModifier.cs` | `ICameraModifier` (internal) | Player → target → (secondary / player) pan |
| `MoveModifier.cs` | `ICameraModifier` (internal) | Move camera to a point and hold; return later |
| `CameraPathModifier.cs` | `ICameraModifier` (internal) | Multi-waypoint timed camera path |
| `ZoomHandler.cs` | `ModSystem` | Eased zoom override and additive "flat" zoom |
| `EyeOfCthulhuWake.cs` | `GlobalNPC` + `ModSystem` | Detects Eye death, stages gore, queues the cutscene |
| `EyeOfCthulhuWakeCutscene.cs` | `Cutscene` | The example cutscene (staged timeline) |
| `EyeGoreParticle.cs` | `Particle` | Glowing gore piece with float / vortex behaviour |
| `InkSparkParticle.cs` | `Particle` | Small additive glint shed by pieces |
| `GoreSilhouetteRenderer.cs` | `ModSystem` | Fuses gore into one wobbling ink silhouette via shader |
