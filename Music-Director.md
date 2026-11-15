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
2. [Defining a Score](Defining-a-Score): `MusicScore` and `MusicLayer` reference
3. [MusicDirector API](#MusicDirector-API): every public member
4. [Timing and the Beat Grid](Timing-and-the-Beat-Grid): `Bpm`, `GridOffset`, `LoopSeconds`, boundary maths
5. [Cues](Cues): firing, quantising, cutting, lifetime
6. [Lifecycle and Integration](Lifecycle-and-Integration): hooks, per-frame pipeline, vanilla interplay
7. [Recipes](Recipes): worked examples (boss fight, phases, pulsing visuals)
8. [Troubleshooting and Caveats](Troubleshooting-and-Caveats)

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

**Returns** seconds until the cue lands, or `-1` if there is no score or no such cue. Only one cue can be pending; firing again replaces the pending one. See [Cues](Cues).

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

Two `On_Main` hooks are installed on `Load()`. `UpdateAudio_DecideOnNewMusic` lets vanilla decide, then overwrites `Main.newMusic` with the primary stem's slot. `UpdateAudio` lets vanilla finish, then runs the director's update (and re-asserts `newMusic`). Vanilla's track choice and volumes are therefore **overwritten after it runs** whenever a score is active. See [Lifecycle and Integration](Lifecycle-and-Integration).

## One score at a time

The director is a static singleton. Calling `Play` replaces whatever was running (the old score's slots are stopped first). There is no stack or queue.
