# External Dependencies

The cutscene folder references types that live **elsewhere in the TrelamiumIII mod** and are not included in the archive. To use the system in another project you must supply equivalents.

## Required by the core (Cutscene / Letterbox / Camera)

| Symbol | Used by | Expectation |
|---|---|---|
| `TrelamiumIII` (Mod class) | `Cutscene`, `CutsceneSystem`, `CameraSystem` | `ModContent.GetInstance<TrelamiumIII>().Logger` |
| `KeybindsSystem.SkipCutsceneKeybind` | `Cutscene` | A `ModKeybind` with `.Current` and `.GetAssignedKeys()`. Namespace `TrelamiumIII.Common.Systems`. |
| `EaseFunction` | `Cutscene`, `Letterbox` | Class with `float Ease(float t)`; statics `Linear`, `EaseQuadOut`. Namespace `TrelamiumIII.Utilities`. |
| `TimeConversion.SetTime(secs: ...)` | Example cutscene | Returns ticks (int) for a duration in seconds |

## Required only by the Eye of Cthulhu example

| Symbol | Used by | Role |
|---|---|---|
| `ParticleSystem.Spawn<T>(...)` and `Particle` base class | Gore & spark particles | Custom particle framework (`Core.Graphics.Particles`) |
| `ApathosField.Shroud / Trail` | `EyeGoreParticle` | Ink gas field layer (`Core.Graphics.Fields.Layers`) |
| `InikiField.Bloom` | `EyeOfCthulhuWakeSystem` | Ink gas bloom burst |
| `InkVortex` (`Open`, `Close`, `Center`, `Fade`, `Progress`) | Cutscene, silhouette renderer | The vortex visual (`Core.Graphics.IlluminantInk`) |
| `WorldFieldTarget` | `GoreSilhouetteRenderer` | Half-res world-space render target helper |
| `RadialBlurEffect.Set(strength, ticks)` | Cutscene | Screen effect (`Core.Graphics.ScreenEffects`) |
| `Assets.*` (generated asset catalogue) | Various | Music, SFX, shaders, textures (`Assets.Shaders.InkSilhouette`, `Assets.Textures.VFX.Bloom`, ...) |
| `DownedBossSystem.SeenEyeOfCthulhuWake` | `EyeOfCthulhuWake` | Synced world flag |
| `DryadArrivalSystem.OnEyeOfCthulhuKilled()` | `EyeOfCthulhuWake` | Unrelated follow-up hook |
| `InkSilhouette` shader (`.fx`) | `GoreSilhouetteRenderer` | Parameters listed on the [VFX page](Gore-and-Ink-VFX#shader-parameters) |

> The names `InikiField` and `ApathosField` appear as written in the source. `InikiField` may be a typo or a distinct class. Verify in your codebase.

## Framework / library requirements

- **tModLoader** with `On_*` detour generation (MonoMod HookGen) for `On_Main.DoDraw`, `On_Main.DrawInterface`, `On_Main.DoDraw_UpdateCameraPosition`, `On_Main.CheckMonoliths`, `On_Main.DrawDust`.
- `Terraria.Graphics.CameraModifiers` (`ICameraModifier`, `CameraInfo`, `PunchCameraModifier`).
- `ReLogic.Content` (`Asset<T>`) for the example VFX.
- C# 12 features are used (collection expressions `[]`, primary-style `record struct`), plus nullable annotations (`Asset<Texture2D>?`) in the example VFX files.
- Several files rely on implicit global usings (`Microsoft.Xna.Framework`, `Terraria`, `Terraria.ModLoader`, `System`). If your project lacks them, add the `using` directives.
