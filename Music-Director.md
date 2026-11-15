# Music Director

> Layered, beat-synced music for tModLoader. Tracks start together, keep rolling under a shared clock, and are mixed with linear faders, so arrangements can swap **seamlessly** and one-shot cues can land **on the beat**.

**Namespace:** `TrelamiumIII.Core.Audio`
**Source files:** `MusicScore.cs` (data), `MusicDirector.cs` (runtime `ModSystem`)
**Client only:** the director does nothing on a dedicated server (`Main.dedServ`).

## What it does

| Capability | How |
|---|---|
| Layered arrangements | Several *stems* start at the same instant and never restart; only their gain changes. |
| Seamless transitions | Because stems never restart, swapping or crossfading never breaks phrase alignment. |
| Beat / bar tracking | A transport clock plus tempo metadata gives `Beats`, `Bars`, `BeatPhase`, `BarPhase`. |
| Quantised one-shots | *Cues* (death fills, stingers) start on the next beat, half bar, bar, 2 bars or 4 bars. |
| Self-releasing | A score ends itself when its `StaysActive` condition goes false. |
| Safe by default | Any exception in the per-frame update logs an error and releases the score instead of throwing every frame. |

## Pages

1. [Core Concepts](#Core-Concepts): stems, cues, faders, the transport, vanilla integration in one page
2. [Defining a Score](#Defining-a-Score): `MusicScore` and `MusicLayer` reference
3. [MusicDirector API](#MusicDirector-API): every public member
4. [Timing and the Beat Grid](#Timing-and-the-Beat-Grid): `Bpm`, `GridOffset`, `LoopSeconds`, boundary maths
5. [Cues](#Cues): firing, quantising, cutting, lifetime
6. [Lifecycle and Integration](#Lifecycle-and-Integration): hooks, per-frame pipeline, vanilla interplay
7. [Recipes](#Recipes): worked examples (boss fight, phases, pulsing visuals)
8. [Troubleshooting and Caveats](#Troubleshooting-and-Caveats)

## 60-second example

```csharp
// 1. Describe the piece (build a fresh one per playthrough).
MusicScore score = new()
{
    Name = "MyBoss",
    Bpm = 140f,
    GridOffset = 0.046f,   // MP3 head padding
    LoopSeconds = 96.43f,  // decoded length of the primary stem
    StaysActive = () => NPC.AnyNPCs(ModContent.NPCType<MyBoss>()),
    Layers =
    [
        new MusicLayer { Name = "Drums", Slot = drumsSlot, StartsOn = true },
        new MusicLayer { Name = "Bass",  Slot = bassSlot,  StartsOn = true },
        new MusicLayer { Name = "Lead",  Slot = leadSlot },                 // silent until opened
        new MusicLayer { Name = "DeathFill", Slot = fillSlot, Kind = MusicLayerKind.Cue, Seconds = 6.2f },
    ],
};

// 2. Start it.
MusicDirector.Play(score, fadeIn: 1f);

// 3. Drive it from gameplay.
MusicDirector.SetLayer("Lead", on: true, fade: 2f);   // phase 2
MusicDirector.Fire("DeathFill", MusicGrid.Bar);       // boss dies: fill on next bar
```

# Core Concepts

## The big idea

Vanilla Terraria music plays one track at a time and fades between them. The Music Director instead treats a boss theme as a **score**: a set of parallel audio files that all start on the same frame and are mixed by the mod. Because nothing restarts, you can bring a lead in over a bassline, or strip back to drums, and the audio stays phrase-aligned.

## Vocabulary

| Term | Meaning |
|---|---|
| **Score** (`MusicScore`) | Immutable description of a piece: its layers, tempo, grid offset, loop length and "keep going" condition. Build one per playthrough. |
| **Layer** (`MusicLayer`) | One track in the score, bound to a vanilla music **slot**. |
| **Stem** | A layer that starts with the score and never restarts. Only its gain changes. |
| **Cue** | A layer started from its own beginning on a musical boundary, for example a death fill or stinger. Stopped by the clock when its length elapses. |
| **Primary** | The first stem in `Layers`. It is the track vanilla is told is "current", and its play state gates the transport. |
| **Fader** | A per-layer linear gain moving toward a target at a set rate. |
| **Transport** | Seconds of music elapsed since the score started. Beats and bars are derived from it. |
| **Grid time** | Transport time shifted by `GridOffset` and wrapped to `LoopSeconds`; `0` is beat one. |

## Two kinds of layer

```
Stem  : starts with the score ──────────────────────────────────────►  (always rolling, gain varies)
Cue   :                     fired ─┐ lands on grid ▶ plays once ▶ stopped by clock
```

* **Stems** are always started by the director (even at gain 0), so they stay in sync. Opening one is a fader move, not a restart.
* **Cues** are untouched until they land. An un-fired cue's slot is left to vanilla.

## How the mix is applied

For every driven layer, every frame:

```
fader gain  ──►  × layer.Gain (static trim)  ──►  × Main.musicVolume  ──►  track "Volume"
Main.musicFade[slot] = max(gain × layer.Gain, 0.2)     // keep-alive floor
```

The `0.2` floor (`KeepAlive`) is a "do not stop" token for vanilla, not an audible volume. Vanilla would otherwise stop slots whose fade hits zero. Actual loudness is set through the track's `Volume` variable.

> Faders are **linear on purpose**.

## Vanilla integration in one paragraph

Two `On_Main` hooks are installed on `Load()`. `UpdateAudio_DecideOnNewMusic` lets vanilla decide, then overwrites `Main.newMusic` with the primary stem's slot. `UpdateAudio` lets vanilla finish, then runs the director's update (and re-asserts `newMusic`). Vanilla's track choice and volumes are therefore **overwritten after it runs** whenever a score is active. See [Lifecycle and Integration](#Lifecycle-and-Integration).

## One score at a time

The director is a static singleton. Calling `Play` replaces whatever was running (the old score's slots are stopped first). There is no stack or queue.

# Defining a Score

Both types are `internal` and live in `MusicScore.cs`.

## `MusicLayerKind`

| Value | Behaviour |
|---|---|
| `Stem` | Starts with the score and never restarts. Only gain changes, so swapping between stems is seamless. |
| `Cue` | Started from its own beginning on a musical boundary when fired, e.g. a death fill or stinger. |

## `MusicGrid`

Where in the bar a cue may land. See [Cues](#Cues).

| Value | Boundary |
|---|---|
| `Immediate` | Next frame, wherever that falls. *Musically, a gamble.* |
| `Beat` | Next beat |
| `HalfBar` | Next half bar |
| `Bar` | Next bar |
| `TwoBars` | Next multiple of 2 bars |
| `FourBars` | Next multiple of 4 bars |

## `MusicLayer`

| Member | Type | Default | Notes |
|---|---|---|---|
| `Name` | `string` (**required**) | none | How callers refer to the layer. Unique within a score. |
| `Slot` | `int` (**required**) | none | The music slot this layer plays through, indexing `Main.musicFade` and the audio track array. For modded music, typically obtained from `MusicLoader.GetMusicSlot`. Out-of-range slots are ignored safely. |
| `Kind` | `MusicLayerKind` | `Stem` | |
| `Gain` | `float` | `1` | Static trim on top of the fader, for a stem bounced hotter or quieter than the rest. |
| `StartsOn` | `bool` | `false` | Stems only: audible the moment the score starts. Ignored for cues. |
| `Seconds` | `float` | `0` | Cues only: decoded length in seconds. tModLoader always loops music, so cues **must** be stopped by the clock. `0` means the director never stops it. |

## `MusicScore`

| Member | Type | Default | Notes |
|---|---|---|---|
| `Name` | `string` (**required**) | none | Reported by `MusicDirector.Playing`. |
| `Layers` | `MusicLayer[]` (**required**) | none | In order. The first `Stem` is the primary. Must be non-empty. |
| `Bpm` | `float` | `120` | Clamped to a minimum of 1 when computing beat length. |
| `BeatsPerBar` | `int` | `4` | Clamped to a minimum of 1. |
| `GridOffset` | `float` | `0` | Seconds into the file where beat one lands. MP3 exports always carry some head padding. |
| `LoopSeconds` | `float` | `0` | Decoded primary stem length; `0` lets the grid run free. Leave `0` for sample-exact formats. |
| `StaysActive` | `Func<bool>?` | `null` | Polled every frame; the score releases itself when it returns `false`. Deferred while a cue is playing. |

### Derived members

| Member | Description |
|---|---|
| `SecondsPerBeat` | `60 / max(Bpm, 1)` |
| `SecondsPerBar` | `SecondsPerBeat × max(BeatsPerBar, 1)` |
| `Primary` | First `Stem`, falling back to `Layers[0]`. The stem vanilla is told is the current track; everything else rides alongside it. |
| `IndexOf(name)` | Index of the layer with that name, or `-1`. |

## Rules of thumb

* **Always include at least one stem, and make it the first.** The transport only advances while the primary is playing. A score of cues only would never tick.
* Give every stem `Slot`s for audio of **identical length and alignment**, exported from the same session.
* Build the score **per playthrough** (the type is "stateless", but `StaysActive` typically closes over a boss or event).
* Layer names are matched with ordinary string equality (case-sensitive).

## Example

```csharp
MusicScore score = new()
{
    Name = "Phases",
    Bpm = 128f,
    BeatsPerBar = 4,
    GridOffset = 0.025f,
    LoopSeconds = 120.0f,
    StaysActive = () => boss.active,
    Layers =
    [
        new MusicLayer { Name = "Pad",   Slot = pad,   StartsOn = true, Gain = 0.9f },
        new MusicLayer { Name = "Drums", Slot = drums, StartsOn = true },
        new MusicLayer { Name = "Lead",  Slot = lead },
        new MusicLayer { Name = "Fill",  Slot = fill, Kind = MusicLayerKind.Cue, Seconds = 4.5f },
    ],
};
```

# MusicDirector API

`internal sealed class MusicDirector : ModSystem`. All members are `static`, and everything is **client-side only**. Call from the main thread.

## Properties

| Member | Type | Description |
|---|---|---|
| `IsPlaying` | `bool` | `true` while a score is active (including while releasing). |
| `Playing` | `string?` | Name of the active score, or `null`. |
| `Beats` | `float` | Grid-time position in beats. `0` when nothing is playing. |
| `Bars` | `float` | `Beats / BeatsPerBar`. |
| `BeatPhase` | `float` | `0` on the beat, approaching `1` just before the next. For anything that wants to pulse. |
| `BarPhase` | `float` | Same, per bar. |

## Methods

### `Play(MusicScore next, float fadeIn = 0f)`

Starts `next` from the top, replacing whatever was running.

* No-op on a dedicated server.
* Calls `Release()` first, which stops the previous score's slots.
* Every layer's slot is **restarted from its first sample**, even if vanilla already had it playing: the transport is measured from this frame, and adopting a mid-phrase stem would desync the bar count.
* Stems with `StartsOn = true` open to gain 1; everything else starts closed.
* `fadeIn` is the seconds for the opening stems to reach their gain. `0` starts them at full.
* Resets the transport to `0`.

### `Stop(float fade = 1.5f)`

Closes every fader over `fade` seconds, then hands the slots back to vanilla once they are shut.

* Ignored if no score is active or it is already releasing.
* `fade <= 0` releases immediately.
* While releasing, the director no longer overrides `Main.newMusic`.
* A cue that has been **scheduled but not landed** is not cancelled by `Stop`.

### `SetLayer(string name, bool on, float fade = 1f)`

Opens or closes a stem's fader over `fade` seconds (`fade <= 0` is instant). Unknown names and no-score state are silently ignored. Intended for stems; cues are driven by `Fire`.

### `Crossfade(string from, string to, float fade = 1.5f)`

`SetLayer(from, false, fade)` plus `SetLayer(to, true, fade)` over the same window.

### `Fire(string name, MusicGrid grid = MusicGrid.Bar, bool cut = true) : float`

Schedules a cue to start on the next `grid` boundary.

| Parameter | Meaning |
|---|---|
| `name` | A layer with `Kind == Cue`. |
| `grid` | Boundary to quantise to. |
| `cut` | If `true`, all stems are cut (gain and target set to 0) the instant the cue lands. Use for material that *continues* the track, like a death fill. |

**Returns** seconds until the cue lands, or `-1` if there is no score or no such cue. Only one cue can be pending; firing again replaces the pending one. See [Cues](#Cues).

## `ModSystem` overrides

| Override | Behaviour |
|---|---|
| `Load()` | Client only: hooks `On_Main.UpdateAudio` and `On_Main.UpdateAudio_DecideOnNewMusic`. |
| `Unload()` | Client only: unhooks both and nulls the score. |
| `OnWorldUnload()` | Queues `Stop(0f)` on the **main thread**. Save-and-quit unloads on a worker thread, and FNA3D only stops sounds on the main one. |

## Constants (private)

| Name | Value | Purpose |
|---|---|---|
| `KeepAlive` | `0.2` | Floor for `Main.musicFade` on managed slots so vanilla never stops them. Not a volume. |
| `Silence` | `0.0005` | Below this a fader counts as closed. |
| `MaxFrame` | `0.25` s | Longest frame the transport accepts, so a load hitch cannot jump the bar count past the audio. |


# Cues

A **cue** is a one-shot layer (death fill, stinger, transition hit) that starts from its own beginning on a musical boundary.

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Pending: Fire(name, grid, cut)
    Pending --> Pending: Fire() again replaces it
    Pending --> Sounding: transport >= landsAt
    Sounding --> Idle: transport >= cueEndsAt
    Idle --> [*]
```

1. **Idle:** the cue's slot is not ours; vanilla may use it.
2. **Pending:** `Fire` stores the cue index, `cut` flag and landing time. Returns seconds until landing.
3. **Landing:** when `transport >= landsAt`:
   * the cue's gain/target become `1` (rate `0`);
   * `cueEndsAt = transport + cue.Seconds` (or `-1` if `Seconds` is `0`);
   * if `cut`, **every stem** is set to gain 0 / target 0 instantly;
   * the track gets `Reuse()` then `Play()`. `Reuse` first so a cue fired twice in one session doesn't resume where the previous firing left the stream.
4. **Ending:** when `transport >= cueEndsAt`, cues are silenced and their slots stopped (`StopSlot`). If no stem is audible any more (because the cue cut them) the director calls `Stop(0.25f)` and releases: the cue was the last of the music.

## `cut`

| `cut` | Use for | After the cue ends |
|---|---|---|
| `true` (default) | Material that continues the track, like a death fill that replaces the arrangement. | Stems are silent, so the score stops (`Stop(0.25f)`). |
| `false` | A stinger layered over the music. | Stems carry on; the score continues. |

## Choosing a grid

Pick the coarsest boundary that still feels responsive. `Bar` is the default. `Beat` for hits, `TwoBars`/`FourBars` for phrase-level transitions, and `Immediate` only when timing doesn't matter (it lands on the next frame, wherever the bar is).

## `StaysActive` interplay

While a cue is **sounding** the `StaysActive` check is skipped. The condition that ends a fight is usually the boss ceasing to exist, which is exactly when the fill should be playing.

Note that the deferral covers a **sounding** cue, not a **pending** one. If `StaysActive` turns false while a cue is still waiting for its boundary, `Stop` begins first (see [Troubleshooting](#Troubleshooting-and-Caveats)).

## Requirements and constraints

* Set `Seconds` on every cue. tModLoader loops music, and without it the director never stops the cue.
* Only **one** cue is tracked as pending at a time, and one `cueEndsAt` is kept. Don't overlap cues.
* `Fire` returns `-1` for unknown names *and* for layers that are stems.
* Cues are not affected by `SetLayer`; they're managed entirely by `Fire` and the clock.

# Lifecycle and Integration

## Hooks

| Hook | What the director does |
|---|---|
| `On_Main.UpdateAudio_DecideOnNewMusic` | Calls `orig` (vanilla decides and does its bookkeeping), then, if a score is active and not releasing, sets `Main.newMusic = Primary.Slot`. |
| `On_Main.UpdateAudio` | Calls `orig`, then runs `Update()` inside a `try/catch`, then re-asserts `Main.newMusic` in case the decide hook's call chain landed a frame late. |

Because the director runs **after** vanilla each frame, its `Main.musicFade` and track volume writes win.

## Per-frame pipeline

```mermaid
flowchart TD
    A[UpdateAudio hook] --> B[orig vanilla audio]
    B --> C{score and tracks available?}
    C -- no --> Z[return]
    C -- yes --> D{not releasing, no cue sounding, StaysActive false?}
    D -- yes --> S[Stop and return]
    D -- no --> E[Elapsed: gated, capped delta]
    E --> F[transport += delta]
    F --> G[AdvanceFaders]
    G --> H[ServiceCue: land or end cues]
    H --> I[DriveLayer for each layer]
    I --> J{releasing and all faders closed?}
    J -- yes --> R[Release]
    J -- no --> K[re-assert Main.newMusic]
```

### `DriveLayer`

For each layer:

1. Skip un-fired cues entirely.
2. Skip if the track doesn't exist for the slot.
3. `Main.musicFade[slot] = max(gain × layer.Gain, 0.2)`.
4. `if (track.IsStopped) track.Play()`. `IsStopped` rather than `!IsPlaying`, because a track vanilla has paused for an unfocused window is neither playing nor stopped, and calling `Play` on it would restart the piece from the top.
5. `track.SetVariable("Volume", gain × layer.Gain × Main.musicVolume)`.

## Release

`Release()` (internal teardown):

* Stops every slot that belongs to the score at zero (`Main.musicFade[slot] = 0`, `Stop(Immediate)`). Left to vanilla, the keep-alive floor would bring silent stems back at a fifth volume.
* Never touches cues that never fired.
* Clears the score, faders, pending cue, transport and clock.

Release happens when:

* `Stop` finishes (all gains below `Silence`) or `Stop(0)` is called;
* `Play` replaces the score;
* the world unloads (`OnWorldUnload` queues `Stop(0f)` on the main thread);
* an exception occurs in the update (logged as `Music director failed, releasing: ...`).

## Audio availability

`Tracks` is non-null only when `Main.audioSystem` is a `LegacyAudioSystem`. If audio is unavailable (a normal state, not an error), the update silently does nothing.

## Threading

Everything is static, unsynchronised state on the main thread. The one cross-thread case, world unload, is handled by queueing onto the main thread.

## Integrating from gameplay code

Typical pattern: build and `Play` when a fight starts, drive layers from phase changes, `Fire` the finisher from the death hook, and let `StaysActive` end the score.

```csharp
// NPC.OnSpawn / fight start
MusicDirector.Play(BuildScore(npc), fadeIn: 1.5f);

// phase change
MusicDirector.SetLayer("Lead", true, 2f);

// death
MusicDirector.Fire("DeathFill", MusicGrid.Bar);
```

See [Recipes](#Recipes).
# Recipes

All snippets are illustrative; slot variables and `MyBoss` are placeholders.

## Boss fight with phases and a death fill

```csharp
private static MusicScore Build(NPC boss, int[] slots) => new()
{
    Name = "MyBoss",
    Bpm = 150f,
    GridOffset = 0.046f,
    LoopSeconds = 102.4f,
    StaysActive = () => boss.active,
    Layers =
    [
        new MusicLayer { Name = "Base",  Slot = slots[0], StartsOn = true },
        new MusicLayer { Name = "Drums", Slot = slots[1], StartsOn = true },
        new MusicLayer { Name = "Lead",  Slot = slots[2] },
        new MusicLayer { Name = "Fill",  Slot = slots[3], Kind = MusicLayerKind.Cue, Seconds = 5.8f },
    ],
};

// start
MusicDirector.Play(Build(npc, slots), fadeIn: 1.5f);

// phase 2 (below 50% life)
MusicDirector.SetLayer("Lead", true, 2f);

// kill: fire while the boss is still "active" so the fill is scheduled on a bar
MusicDirector.Fire("Fill", MusicGrid.Bar, cut: true);
```

## Swapping arrangements seamlessly

```csharp
// calm to intense, same phrase position, no restart
MusicDirector.Crossfade("Calm", "Intense", fade: 1.5f);
```

## Instant arrangement change on a beat

Faders are time-based, but you can pick the moment yourself. Wait for the beat edge, then apply an instant move:

```csharp
private float lastPhase;

void Update()
{
    float phase = MusicDirector.BeatPhase;
    bool beatTick = phase < lastPhase;      // wrapped, a new beat began
    lastPhase = phase;

    if (beatTick && wantDrop)
        MusicDirector.SetLayer("Drop", true, fade: 0f);
}
```

## A stinger over the music (no cut)

```csharp
MusicDirector.Fire("Stinger", MusicGrid.Beat, cut: false);
```

## Pulsing a visual to the beat

```csharp
float scale = 1f + 0.15f * (1f - MusicDirector.BeatPhase);
```

## Ending a score

```csharp
MusicDirector.Stop();          // 1.5 s fade, then vanilla takes over
MusicDirector.Stop(0f);        // immediate
// or let StaysActive return false, which calls Stop() for you
```

## Checking from other systems

```csharp
if (MusicDirector.IsPlaying && MusicDirector.Playing == "MyBoss") { ... }
```

# Timing and the Beat Grid

## The transport

`transport` is the number of seconds of **music** elapsed since `Play`. Each frame:

1. Measure wall-clock time since the last frame (`Stopwatch`).
2. If the primary stem's track is **not** `IsPlaying`, add **0**. This is what stops pauses, unfocused windows and similar from advancing the music clock.
3. Otherwise add `min(delta, 0.25)`. The cap stops a load hitch from throwing the bar count far ahead of the audio.

Faders move on this same gated delta, so **crossfades freeze when the game pauses**.

> The transport is driven by the wall clock, not by reading the audio position back. That is why accurate `Bpm`, `GridOffset` and `LoopSeconds` matter.

## Grid time

```
gridTime = transport - GridOffset
if LoopSeconds > 0:  gridTime = ((gridTime % LoopSeconds) + LoopSeconds) % LoopSeconds
```

Grid time `0` is **beat one**. `Beats = gridTime / SecondsPerBeat`; `Bars = Beats / BeatsPerBar`.

Without `LoopSeconds`, grid time runs free and can be negative during the first `GridOffset` seconds.

## Setting the three timing values

| Value | How to find it |
|---|---|
| `Bpm` | From your DAW session. |
| `GridOffset` | Silence/padding before beat one in the *decoded* file. MP3 exports always carry some head padding (encoder delay); sample-exact formats need `0`. |
| `LoopSeconds` | Decoded length of the primary stem. Needed when the file length is **not a whole number of beats** (typical for MP3), so the grid restarts with the audio loop instead of drifting. Leave `0` for sample-exact formats. |

## Why loops need `LoopSeconds`

tModLoader loops music. An MP3 loop isn't a whole number of beats, so a raw-transport beat counter would drift further from the audio each repeat. Wrapping grid time to `LoopSeconds` re-synchronises the count every loop.

## Boundary calculation (`NextBoundary`)

For `grid != Immediate`:

```
step = SecondsPerBeat | SecondsPerBar/2 | SecondsPerBar | 2×SecondsPerBar | 4×SecondsPerBar
now  = gridTime
next = floor(now / step + 1) × step      // strictly after now
if LoopSeconds > 0 and next > LoopSeconds: next = LoopSeconds   // loop point is a downbeat
landsAt = transport + (next - now)
```

Key points:

* The boundary is solved in **wrapped grid time**, then converted back to transport time.
* If you fire exactly on a boundary you get the *next* one, not the current instant.
* **The loop point is itself a downbeat.** If the next multiple would run off the end of the loop, the cue lands on the loop point instead. So `FourBars` can land sooner than four bars from "now" near the end of a loop.
* A cue lands on the first frame where `transport >= landsAt`, so it can be up to **one frame late**.
* `Immediate` returns the current transport, landing on the next update.

## Using the clock for visuals

```csharp
float pulse = 1f - MusicDirector.BeatPhase;          // 1 on the beat, decays to 0
float barSweep = MusicDirector.BarPhase;             // 0 to 1 across the bar
```

Both return `0` when nothing is playing.



# Troubleshooting and Caveats

## Symptoms

| Symptom | Likely cause |
|---|---|
| Music never starts / bars don't advance | Score has no stem first in `Layers`, or the primary slot's audio is unavailable. The transport only advances while the primary track `IsPlaying`. |
| Cues land audibly off the beat | Wrong `Bpm`, `GridOffset` or `LoopSeconds`. Re-measure against the **decoded** file. |
| Beat counter drifts over repeats | `LoopSeconds` left at `0` with a non-whole-beat file (typically MP3). |
| A cue never stops | `Seconds` left at `0`. tModLoader loops music, so the director has nothing to stop it with. |
| Silent stems come back quietly after a stop | Slots handed to vanilla with the `0.2` keep-alive floor still set. `Release` zeroes and stops managed slots to prevent this; make sure you end via `Stop`/`Play`, not by dropping the score yourself. |
| `Fire` returns `-1` | No active score, unknown name, or the layer is a stem. |
| Stems restart when the score starts | Expected: `Play` restarts every layer from its first sample so the transport and audio agree. |
| Log: `Music director failed, releasing` | An exception inside the per-frame update; the score was released. Read the logged exception. |
| Nothing happens on a server | By design: the director is client-only. |

## Behavioural caveats (from the implementation)

* **One score at a time.** `Play` replaces the current one.
* **One pending cue, one cue timer.** Firing again replaces the pending cue. Firing while another is sounding overwrites the end timer; all sounding cues are then silenced together at the new end.
* **Pending cues are not covered by `StaysActive` deferral.** The check is skipped only while a cue is *sounding*. If the condition goes false before a pending cue lands, `Stop()` begins; the pending cue is not cancelled and can still land during the fade. Fire the cue early enough, or keep `StaysActive` true until it has landed.
* **`Stop` does not cancel a pending cue** (see above), and ignores repeat calls while already releasing.
* **Frame-late cues.** A cue lands on the first update at or after its boundary.
* **Frame cap.** Frames longer than 0.25 s advance the transport by only 0.25 s, so after a long hitch the grid will be behind the audio.
* **Wall-clock transport.** The clock is not read from the audio engine; a mis-measured tempo accumulates error until the next loop wrap (only if `LoopSeconds` is set).
* **Linear faders.** No equal-power curve, so some crossfades dip in loudness between two stems.
* **`SetLayer` and cues.** `SetLayer` addresses any named layer, but cues are controlled by `Fire` and the clock; don't use `SetLayer` on them.
* **Static state.** Not thread-safe; use from the main thread.

## Authoring checklist

- [ ] First layer is a stem with `StartsOn = true` (or open it right after `Play`).
- [ ] All stems exported with identical length and start alignment.
- [ ] `Bpm`, `BeatsPerBar` match the DAW session.
- [ ] `GridOffset` measured on the decoded file (MP3 padding).
- [ ] `LoopSeconds` set to the primary's decoded length (non-sample-exact formats).
- [ ] Every cue has `Seconds` set.
- [ ] `StaysActive` closes over something that outlives the fight and ends when it should.
- [ ] A fresh `MusicScore` built per playthrough.
