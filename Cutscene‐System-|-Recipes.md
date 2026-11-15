# Recipes

Copy-paste snippets. All assume you're inside a `Cutscene` subclass unless noted. Times in `ElapsedSeconds` are seconds; camera/zoom durations are ticks.

## Contents
- [Staged timeline](#staged-timeline)
- [Fade from black, fade to white](#fade-from-black-fade-to-white)
- [Move camera to a target and back](#move-camera-to-a-target-and-back)
- [Multi-point flythrough](#multi-point-flythrough)
- [Zoom push-in](#zoom-push-in)
- [Screen shake on a beat](#screen-shake-on-a-beat)
- [Lock the camera for a static shot](#lock-the-camera-for-a-static-shot)
- [Walk the player to a mark](#walk-the-player-to-a-mark)
- [Unskippable scene](#unskippable-scene)
- [Custom skip behaviour](#custom-skip-behaviour)
- [Draw text inside the bars](#draw-text-inside-the-bars)
- [Trigger from a boss kill](#trigger-from-a-boss-kill)
- [Run a one-time-only cutscene](#run-a-one-time-only-cutscene)

---

## Staged timeline

The pattern used by the [Eye of Cthulhu example](Cutscene-System-%7C-Example-Cutscene): constants mark when each stage **ends**, and a `Ramp` helper converts time to 0-1 progress.

```csharp
private const float HOLD_END  = 1.5f;
private const float BUILD_END = 4.0f;
private const float PEAK_END  = 6.0f;

protected override void OnCutsceneUpdate(GameTime gameTime)
{
    float now = ElapsedSeconds;

    if (now < HOLD_END)  return;                                  // wait
    if (now < BUILD_END) { Build(Ramp(now, HOLD_END, BUILD_END)); return; }
    if (now < PEAK_END)  { Peak (Ramp(now, BUILD_END, PEAK_END)); return; }
}

public override bool IsFinished() => ElapsedSeconds >= PEAK_END;

private static float Ramp(float now, float from, float to)
    => MathHelper.SmoothStep(0f, 1f,
        MathHelper.Clamp((now - from) / MathF.Max(to - from, 0.0001f), 0f, 1f));
```

Use boolean latches (`cameraMovedOut`) for one-shot actions inside a stage, since `OnCutsceneUpdate` runs every frame.

## Fade from black, fade to white

```csharp
protected override void OnCutsceneStart() => FadeAlpha = 1f;

protected override void OnCutsceneUpdate(GameTime t)
{
    FadeIn(1.2f);                                              // black → scene

    if (FadeOut(0.8f, delay: 7f, color: Color.White))          // scene → white
        { /* white-out complete */ }
}
```

> Only one fade helper should run per frame. Gate them by time (`delay`) so they never overlap.

## Move camera to a target and back

```csharp
// start
CameraSystem.MoveCameraOut(TimeConversion.SetTime(secs: 2), npc.Center);

// finish (e.g. OnCutsceneEnd)
CameraSystem.ReturnCamera(TimeConversion.SetTime(secs: 1));
```

## Multi-point flythrough

```csharp
CameraSystem.CreateCameraPath(
    waypoints: [ player.Center, gate.Center, bossArena.Center ],
    durations: [ 120, 150 ],           // ticks per segment (count = waypoints - 1)
    easing:    Vector2.SmoothStep);
```

## Zoom push-in

```csharp
ZoomHandler.SetZoomAnimation(1.5f, 120);                    // in

// OnCutsceneEnd:
ZoomHandler.SetZoomAnimation(Main.GameZoomTarget, 60);      // out, back to vanilla
```

## Screen shake on a beat

```csharp
if (!shook && ElapsedSeconds >= 3.2f)
{
    CameraSystem.shake = 14;   // decays by 1 per frame
    shook = true;
}
```

## Lock the camera for a static shot

```csharp
CameraSystem.LockCamera(stageCentre);       // OnCutsceneStart
// ...
CameraSystem.UnlockCamera();                // OnCutsceneEnd
```

Lock ignores shake and all modifiers. For a lock that begins after a glide, `MoveCameraOut` first, then lock when it arrives.

## Walk the player to a mark

```csharp
protected override void OnCutsceneStart()  => ControlsOFF();

protected override void OnCutsceneUpdate(GameTime t)
{
    if (ElapsedSeconds < 3f)
        MovePlayerSmooth(markCentre, speed: 3f);   // targetPos is a CENTRE position
    else
        FreezePlayer();
}
```

## Unskippable scene

```csharp
public MyCutscene() { CanSkip = false; }
```

## Custom skip behaviour

Skip normally fades to black over 1 s and calls `End()`. To run extra logic or change the fade colour:

```csharp
protected override void OnSkipTriggered()
{
    base.OnSkipTriggered();        // starts the fade
    FadeColor = Color.White;       // override colour after base sets black
    // snap world state to the "post-cutscene" condition here
}
```

Since a skip can interrupt at any time, put the **authoritative end state** (spawns, flags, teleports) in `OnCutsceneEnd`, not mid-timeline.

## Draw text inside the bars

```csharp
protected override void DrawCutsceneContent(SpriteBatch sb)
{
    Rectangle safe = GetSafeDrawingArea();
    var font = FontAssets.DeathText.Value;
    Vector2 size = font.MeasureString("Chapter I");
    Vector2 pos = new(safe.Center.X - size.X / 2f, safe.Bottom - size.Y - 24f);
    sb.DrawString(font, "Chapter I", pos, Color.White * 0.9f);
}
```

The batch uses the UI scale matrix, so use screen coordinates.

## Trigger from a boss kill

```csharp
public sealed class MyBossWake : GlobalNPC
{
    public override void OnKill(NPC npc)
    {
        if (npc.type != ModContent.NPCType<MyBoss>() || Main.dedServ)
            return;

        CutsceneSystem.PlayCutscene<MyBossDefeatCutscene>();
    }
}
```

For a delayed start (let gore settle first), copy the staging pattern from [`EyeOfCthulhuWakeSystem`](Example-Eye-of-Cthulhu-Wake#the-staging-system): arm a countdown on death and call `PlayCutscene` when it expires.

## Run a one-time-only cutscene

Store a world flag (like `DownedBossSystem.SeenEyeOfCthulhuWake`) and check it before playing:

```csharp
if (!MyWorldFlags.SeenIntro)
{
    CutsceneSystem.PlayCutscene<IntroCutscene>();
    MyWorldFlags.SeenIntro = true;
}
```
