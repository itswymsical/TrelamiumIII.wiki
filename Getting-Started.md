# Getting Started

This page gets you from zero to a playing cutscene.

## 1. Prerequisites

The system is written for **tModLoader** (C#, XNA/FNA) and relies on a few mod-side helpers that are **not** part of the cutscene folder. See [External Dependencies](External-Dependencies) for the full list. At minimum you need:

- A `KeybindsSystem` exposing `SkipCutsceneKeybind` (a `ModKeybind`).
- An `EaseFunction` type with an `Ease(float)` method and static presets (`Linear`, `EaseQuadOut`, ...).
- A `TimeConversion.SetTime(secs: ...)` helper (seconds to ticks).
- Your mod class `TrelamiumIII` (used for logging via `ModContent.GetInstance<TrelamiumIII>().Logger`).

If your mod has a different name, search-and-replace `TrelamiumIII` in the logging calls and the namespaces.

## 2. Add the files

Copy the framework files into your mod:

```
Cutscene.cs
CutsceneSystem.cs
CutsceneInputPlayer.cs
Letterbox.cs
CameraSystem.cs
PanModifier.cs
MoveModifier.cs
CameraPathModifier.cs
ZoomHandler.cs
```

The `EyeOfCthulhu*`, `*Particle` and `GoreSilhouetteRenderer` files are the **example** and can be omitted (see [File Map](File-Map)).

## 3. Write your first cutscene

Subclass `Cutscene` and implement `IsFinished()`. Everything else is optional.

```csharp
using Microsoft.Xna.Framework;
using TrelamiumIII.Core.Graphics.Cinematics;
using TrelamiumIII.Core.Graphics.Cinematics.Camera;

public sealed class BossIntroCutscene : Cutscene
{
    private const float DURATION = 6f;     // seconds
    private bool cameraSent;

    public BossIntroCutscene()
    {
        EnableLetterbox = true;            // slide in cinematic bars
        LetterboxHeightPercentage = 0.09f;
    }

    protected override void OnCutsceneStart()
    {
        ControlsOFF();                     // freeze player input
        FadeAlpha = 1f;                    // begin fully black
    }

    protected override void OnCutsceneUpdate(GameTime gameTime)
    {
        FadeIn(duration: 1.5f);            // fade up from black

        if (!cameraSent && ElapsedSeconds > 1.5f)
        {
            // Fly the camera to a point in world space (pixels) and hold it.
            CameraSystem.MoveCameraOut(
                TimeConversion.SetTime(secs: 2),
                Main.LocalPlayer.Center + new Vector2(600f, -200f));
            cameraSent = true;
        }
    }

    public override bool IsFinished() => ElapsedSeconds >= DURATION;

    protected override void OnCutsceneEnd()
    {
        CameraSystem.ReturnCamera(TimeConversion.SetTime(secs: 1));
        cameraSent = false;
    }
}
```

## 4. Play it

```csharp
CutsceneSystem.PlayCutscene<BossIntroCutscene>();
```

`PlayCutscene<T>` requires `T : Cutscene, new()`, so your cutscene needs a public parameterless constructor. If another cutscene is already running it is ended first and a warning is logged.

To stop whatever is playing:

```csharp
CutsceneSystem.EndCurrentCutscene();
```

## 5. What you get for free

Without writing any code, every cutscene already has:

- **Hold-to-skip** with an on-screen indicator (appears after 5 seconds, or immediately while the key is held) and a 1-second fade to black before ending. See [Skipping](Cutscene-Base-Class#skipping).
- **HUD hiding** while the cutscene is active ([Cutscene System](Cutscene-System#hud-hiding)).
- **Error isolation**: exceptions in `Start`, `Update` and `End` are caught and logged instead of crashing the game.

## 6. Next steps

- Browse the [Recipes](Recipes) page for pans, zooms, fades, shake and more.
- Read [Known Issues & Gotchas](Known-Issues) before shipping. A few APIs have sharp edges (e.g. pan re-use).
- Study the [Eye of Cthulhu Wake](Example-Eye-of-Cthulhu-Wake) for a full multi-stage example.
