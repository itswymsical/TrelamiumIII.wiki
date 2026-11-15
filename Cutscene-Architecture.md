# Architecture

## Component overview

```mermaid
flowchart LR
    subgraph Trigger["Your trigger code"]
        T["GlobalNPC / ModSystem / item / etc."]
    end

    subgraph Core["Cinematics namespace"]
        CS["CutsceneSystem<br/>(ModSystem)"]
        C["Cutscene<br/>(abstract)"]
        LB["Letterbox<br/>(static)"]
        LBS["LetterboxSystem<br/>(ModSystem)"]
        IP["CutsceneInputPlayer<br/>(ModPlayer)"]
    end

    subgraph Cam["Cinematics.Camera namespace"]
        CAM["CameraSystem"]
        PAN["PanModifier"]
        MOV["MoveModifier"]
        PATH["CameraPathModifier"]
        Z["ZoomHandler"]
    end

    T -- "PlayCutscene&lt;T&gt;()" --> CS
    CS -- "owns / updates / draws" --> C
    C -- "Show / Hide / Update / Draw" --> LB
    LBS -- "Update / hide HUD" --> LB
    C -- "ControlsOFF()" --> IP
    C -. "your code calls" .-> CAM
    C -. "your code calls" .-> Z
    CAM --> PAN
    CAM --> MOV
    CAM --> PATH
```

Solid arrows are built-in wiring. Dotted arrows are calls that **your** cutscene subclass makes: the camera and zoom APIs are independent static services that cutscenes use but do not own.

## Frame lifecycle

The system hooks two vanilla methods with MonoMod detours (`On_Main`):

| Hook | When | What happens |
|---|---|---|
| `On_Main.DoDraw` | After vanilla's `DoDraw` finishes | `CurrentCutscene.Update(gameTime)`, then clears `CurrentCutscene` if `!IsPlaying` |
| `On_Main.DrawInterface` | After vanilla UI is drawn | Opens a `SpriteBatch` (UI scale matrix) and calls `CurrentCutscene.Draw(spriteBatch)` |

Because `Update` rides on `DoDraw`, a cutscene is updated **once per rendered frame**, not once per game tick. `ElapsedSeconds` accumulates `gameTime.ElapsedGameTime`, so cutscene time is wall-clock-like. Camera/zoom/letterbox code driven from `ModSystem.PostUpdateEverything` runs per tick. See [Known Issues](Cutscene-Known-Issues) for consequences.

```mermaid
sequenceDiagram
    participant Game as tModLoader
    participant CS as CutsceneSystem
    participant C as Cutscene
    participant CAM as CameraSystem

    Note over Game: Game tick
    Game->>CAM: PostUpdateEverything (advance modifiers)
    Game->>CAM: ModifyScreenPosition (add modifiers / lock / shake)

    Note over Game: Render frame
    Game->>Game: DoDraw (vanilla)
    Game->>CS: [hook] after DoDraw
    CS->>C: Update(gameTime)
    C->>C: ElapsedSeconds += dt
    C->>C: Letterbox.Update()
    C->>C: Handle skip input
    C->>C: OnCutsceneUpdate(gameTime)
    C->>C: IsFinished()? then End()
    Game->>CS: [hook] after DrawInterface
    CS->>C: Draw(spriteBatch)
    C->>C: DrawFade, DrawCutsceneContent, Letterbox, Skip indicator
```

## Cutscene state machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Playing: PlayCutscene<T>() / Start()
    Playing --> Playing: Update() each frame
    Playing --> Skipping: skip key held ≥ SkipHoldDuration
    Skipping --> Ended: fade reaches 1.0
    Playing --> Ended: IsFinished() == true
    Playing --> Ended: EndCurrentCutscene()
    Ended --> Idle: CurrentCutscene = null
```

## Draw order inside `Cutscene.Draw`

1. `DrawFade`: full-screen `FadeColor * FadeAlpha` rectangle.
2. `DrawCutsceneContent`: your custom overlay drawing.
3. `Letterbox.Draw`: black bars (when `UsesLetterbox()`).
4. `DrawSkipIndicator`: shown once `ElapsedSeconds >= 5` or while skipping.

So bars and the skip prompt render **above** the fade, and your content renders **above** the fade but **below** the bars.

## Static state

Several pieces of state are deliberately static so any code can query them:

| Static | Owner | Purpose |
|---|---|---|
| `CutsceneSystem.CurrentCutscene` | `CutsceneSystem` | The active cutscene or `null` |
| `Cutscene.DisableInputs` | `Cutscene` | Read by [`CutsceneInputPlayer`](Cutscene-Player-Control) |
| `Cutscene.NoFallDamage` | `Cutscene` | Flag for your fall-damage code to honour |
| `Cutscene.IsPlayerVisible` | `Cutscene` | Flag for your player-draw code to honour |
| `Letterbox.*` | `Letterbox` | Single shared set of bars |
| `CameraSystem.*` | `CameraSystem` | Single shared set of modifiers |
| `ZoomHandler.*` | `ZoomHandler` | Single shared zoom state |

Only **one** cutscene runs at a time, and camera/letterbox/zoom are singletons. Design cutscenes accordingly.
