Back to [Experiential System](Experiential-System). Source: `ThresholdAscendEffect.cs`.

Earning Exp is presented as something that **happens to the character**: light thrown out of the player, held for a beat, then drawn back in. No panel, no banner, no text. A player who has never been told the system exists should still notice it and have to go ask someone what it meant.

The same effect plays at two weights, so the two events read as related but never as the same.

| Preset | Triggered by | Colour | Size | Sound |
|---|---|---|---|---|
| `AscendSettings.Threshold` | Crossing a Threshold (`Ascend`) | Blue | Large: 16 ring + 10 spark motes, 90 ticks | `Item29`, pitch -0.35, volume 0.65 |
| `AscendSettings.ActTier` | Completing an act tier | Green (matches the Exp popup) | About a third the size: 3 ring + 4 spark, 55 ticks | `Item4`, pitch +0.5, volume 0.35 |

The act-tier burst happens often, so it must register without interrupting. Shorter life and a harder pull make the whole gesture last under a second.

## Behavior

`ThresholdAscendEffect.Play` runs only when **all** are true: not a dedicated server, not in the main menu, the player is the local player, and `ExperientialConfig.ThresholdEffect` is enabled.

- **Ring motes** are evenly spaced around a circle with a little angle jitter, so it reads as a ring and not a wheel. They start at `Radius` from the player, not on them, because stacking additive sprites on one point hides the character the burst is about.
- **Spark motes** fill the inside of the burst.
- Each mote gets a random colour between `Deep` and `Pale`.

## ThresholdMote

A `Particle` that flies outward, stalls, then falls back into whoever threw it. The return is the point: light leaving is a discharge, light returning is something being **gained**.

- Additive only: `PreDraw` returns false and `DrawGlow` draws under additive blending.
- During the first `OutwardPhase` of its life it just coasts (drag 0.93, no gravity, no tile or liquid collision).
- After that, a pull toward the host ramps in (so it arcs home rather than reversing), speed-capped at 18. Within 14 pixels it is absorbed.
- Self-lit: each mote adds a small amount of light (`Light`), kept low because Terraria sums light and a value that looks right for one mote washes the screen at thirty.
- It flares quickly then tightens as it arrives, so it looks drawn to a point rather than fading out.

### AscendSettings fields

`RingCount`, `SparkCount`, `Radius`, `Speed`, `Scale`, `Alpha`, `Light`, `Lifetime`, `OutwardPhase`, `Pull`, `Deep`, `Pale`. Presets are shared, immutable instances, so motes hold them by reference.

## Related UI

- `ExpPopupSystem.Show(amount)` is called from `Bank` for the local player on every Exp gain.
- `ActTrackerManager` and `ExpMilestoneUI` display act milestones and tier completions, gated by `ActTrackerManager.Wanted`.
