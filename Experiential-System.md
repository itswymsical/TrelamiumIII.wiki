# Experiential System

> **Namespace:** `TrelamiumIII.Core.ExperientialSystem` · **Source:** `ExperientialSystem/` (Acts, Combat, Skills, plus the root files)

The Experiential System is the mod's character-progression layer. Instead of a classic level, the player fills a **meter** by doing things in the world, and spends from that same meter to buy permanent **skills**. It replaces any notion of "character level" with three ideas:

| Noun | Meaning |
|---|---|
| **Exp** | A spendable resource. Earned by committing acts and killing enemies. |
| **Threshold** | The meter's capacity *and* the gate skills unlock behind. Rises when the meter fills. **Never falls.** |
| **Skills** | Permanent buffs bought with Exp straight out of the live meter. |

The central tension: **buying a skill spends Exp from the meter, so every skill you take postpones your next Threshold.** Buffing and progressing pull against each other, and that is the point.

## Anatomy

```mermaid
flowchart TD
    EV[Event System<br/>GameEvent] --> ACT[ActTrackerPlayer<br/>tier payouts]
    NPCK[NPC dies] --> XNPC[ExperientialNPC<br/>server sizes award]
    XNPC --> LEDGER[CombatLedger<br/>familiarity and grudge]
    ACT --> GF[ExperientialPlayer.GrantFraction]
    LEDGER --> GF
    GF --> ALLOW[SourceAllowanceLedger<br/>per-Threshold cap]
    ALLOW --> METER[(Exp meter)]
    METER -->|fills| ASC[Ascend: Threshold +1]
    ASC --> ALLOW
    METER -->|spend| SKILL[SkillPlayer<br/>buy / refund]
```

## Three brakes against farming

No single activity should be able to carry a character. Three independent limits each do a different job:

| Brake | Scope | What it does |
|---|---|---|
| **Familiarity** | Lifetime, per NPC type | The hundredth Green Slime is worth almost nothing, forever. |
| **Source allowance** | Per Threshold, per source | A hard wall on how much of one Threshold a single source may supply. Resets on ascend. |
| **Act tiers** | Lifetime, per act | An act pays out at most 10 times, then is exhausted for good. |

## Page index

| Page | Covers |
|---|---|
| [Exp and Thresholds](Experiential-System-Exp-and-Thresholds) | The meter, ascending, the 51-entry capacity curve, spending and refunds. |
| [Earning Exp](Experiential-System-Earning-Exp) | Every route Exp takes into the meter, sources and the allowance ledger. |
| [Combat and Menace](Experiential-System-Combat-and-Menace) | Kill awards, the stat board, menace maths, boss handling, damage sharing. |
| [Combat Ledger](Experiential-System-Combat-Ledger) | Familiarity, grudge, first-encounter bonus. |
| [Acts](Experiential-System-Acts) | Authored, tiered achievements: matching, tracking, payouts, groups. |
| [Act Curves and Sets](Experiential-System-Act-Curves-and-Sets) | `ActCurves` ladders and the shared `ActSets` content lists. |
| [Skills](Experiential-System-Skills) | Skill definition, tree, costs, buying, refunding, registry. |
| [Saving and Multiplayer](Experiential-System-Saving-and-Multiplayer) | What is persisted, what is synced, who is authoritative. |
| [Feedback Effects](Experiential-System-Feedback-Effects) | The ascend and act-tier particle bursts. |
| [Tuning Reference](Experiential-System-Tuning-Reference) | Every constant in `ExperientialConstants`, with sample tables. |
| [Extending](Experiential-System-Extending) | Add an act, an act group, or a skill. |
| [Behavior Notes](Experiential-System-Behavior-Notes) | Quirks and stale comments found while documenting. |

## File map

| File | Role |
|---|---|
| `ExperientialConstants.cs` | Every tunable number, the capacity curve, payout curve. |
| `ExperientialPlayer.cs` | `Exp`, `Threshold`, earning, spending, ascending, saving. |
| `ExpSource.cs` | `ExpSourceKind`, `ExpSource`, `SourceAllowanceLedger`. |
| `ThresholdAscendEffect.cs` | Particle and sound feedback. |
| `Acts/Act.cs`, `ActRegistry.cs`, `DataActs.cs`, `ActUnits.cs`, `ActSets.cs`, `ActTrackerPlayer.cs` | The Acts layer. |
| `Combat/ExperientialNPC.cs`, `StatBoard.cs`, `CombatLedger.cs` | Kill awards and matchup maths. |
| `Skills/Skill.cs`, `SkillRegistry.cs`, `SkillPlayer.cs` | The Skills layer. |
