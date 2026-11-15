# Experiential System: Saving and Multiplayer

Back to [Experiential System](Experiential-System).

## Principle

Progression is **personal save-file state**, owned by the player's own client. Exp, Threshold, act progress, combat history and skills all live in the character's save. The server never keeps a copy of any of it except where noted below.

## What is saved

| Class | Tag keys | Notes |
|---|---|---|
| `ExperientialPlayer` | `exp`, `threshold`, `allowance*` | On load, Threshold is clamped to `[0, 50]` and Exp to `[0, Capacity]`, because a save written under a different curve can hold more Exp than the meter now takes. |
| `SourceAllowanceLedger` | `allowanceKinds`, `allowanceIds`, `allowanceAmounts` | Three parallel lists. Shorter lengths are truncated safely. |
| `ActTrackerPlayer` | `acts` | A list of entries: `id`, `count`, `partial`, `tiers`, `members`. |
| `CombatLedger` | `ledgerKill*`, `ledgerDeath*` | Parallel type/count lists. |
| `SkillPlayer` | `skills` | List of skill ids. Ids no longer registered are dropped on load. |

**No reconciliation passes.** Because `TiersPaid` is authoritative on its own, retuning act thresholds is safe: lowering one pays what's newly reachable on the next event, raising one pays nothing further.

**Removing or renaming content** costs the player the unlock. For skills, the Exp is gone too. Keep ids stable.

## Who computes what

| Concern | Where it runs |
|---|---|
| NPC kill award sizing | **Server** (it sees NPC stats and everyone's damage). |
| Familiarity, grudge, allowance, banking, ascending | **Owning client**, at the moment of delivery. |
| Act tracking and tier payouts | **Owning client only** (`Player.whoAmI == Main.myPlayer`). |
| Combat ledger death recording | **Owning client only**. Ignored on the server and for PvP. |
| Skill effects (`Apply`) | **Every machine**, because other clients read a player's held skills. |

### Kill awards in multiplayer

1. A client that sees an NPC die just clears its tracking. It doesn't have everyone's damage.
2. The server computes `fraction` per contributing player, then calls `TrelamiumIII.SendExperientialGrant(playerIndex, fraction, source)`.
3. The owning client calls `ExperientialNPC.Apply`, which reads its own ledger, multiplies, and calls `GrantFraction` against its own meter and allowance.

In singleplayer the same `Apply` is called directly.

Because the packet carries a **meter fraction** rather than raw Exp, it is Threshold-independent and stays correct even if the player ascends in between. There is no shared Exp to desync.

### Skill sync

Held skills are synced because "a rework decides how this player's items look and behave on every machine, not just the owner's."

| Hook | Behavior |
|---|---|
| `SyncPlayer` | Sends the full skill set. |
| `CopyClientState` | Copies the set for change detection. |
| `SendClientChanges` | Sends only when the set differs from the copy. |
| `Receive` | Reads `whoAmI`, a count (`ushort`) and ids; filters ids to those registered; sets the player's skills; if on the server, **relays** to all other clients. |

The packet type is `TrelamiumIII.MessageType.SkillSet`. The server holds no skill state of its own beyond relaying.
