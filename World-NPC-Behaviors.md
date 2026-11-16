> **World NPC system** · [Overview](World-NPC-Overview) · [Behaviors](World-NPC-Behaviors) · [Combat](World-NPC-Combat) · [Terrarians](World-NPC-Terrarians) · [Villagers and Trading](World-NPC-Villagers-and-Trading)

Behaviors are how you tell an NPC what to do for a while. A behavior is something that runs, ticks, and eventually finishes. They compose: a *leaf* walks somewhere or says something, a *composite* owns children and decides which one is running. The `NPCDirector` only ever talks to the outermost one.

All of it is in `TrelamiumIII.Core.NPCs.Behaviors` (combat behaviors are in `TrelamiumIII.Core.NPCs.Combat`, covered on the [Combat](World-NPC-Combat) page).

## Contents

- [The model in one minute](#the-model-in-one-minute)
- [NPCDirector: script and interrupts](#npcdirector-script-and-interrupts)
- [Using it from a WorldNPC](#using-it-from-a-worldnpc)
- [Behavior lifecycle](#behavior-lifecycle)
- [BehaviorContext](#behaviorcontext)
- [Behavior catalogue](#behavior-catalogue)
- [Composites](#composites)
- [Decorators and chaining](#decorators-and-chaining)
- [Talk in detail](#talk-in-detail)
- [BehaviorMovement helpers](#behaviormovement-helpers)
- [Writing your own behavior](#writing-your-own-behavior)
- [Recipes](#recipes)
- [Gotchas](#gotchas)

---

## The model in one minute

- Everything an NPC can be told to do is reachable from the static `Behavior.` class (`Behavior.WalkTo(...)`, `Behavior.Sequence(...)`).
- Build a behavior, then hand it to an `NPCDirector`.
- A **script** is what the NPC is normally doing. An **interrupt** plays on top of the script and the script resumes underneath when it ends. That is how a conversation, a cutscene beat or a reaction gets in without the caller remembering and restoring what was running.
- While anything is running, the director **suppresses the NPC's own AI**. The town AI's state is left untouched, so it picks up where it left off.
- The director works on **any** NPC, modded or vanilla. That is what lets a scene root the Guide mid-sentence and give him back afterwards.

```csharp
director.Play(npc, Behavior.Sequence(
    Behavior.WalkTo(doorway),
    Behavior.Wait(30),
    Behavior.Talk(),
    Behavior.Stay(home)).FacingNearestPlayer());
```

---

## NPCDirector: script and interrupts

`NPCDirector` is an `NPCComponent` (a `GlobalNPC` wrapper). Attach it with `npc.TryEnable<NPCDirector>(out var director)`. A `WorldNPC` does this for you through its `Director` property.

| Member | Description |
|---|---|
| `Play(npc, behavior)` | Replaces the script, dropping any interrupts. The ordinary way to tell an NPC what it does |
| `Interrupt(npc, behavior)` | Plays `behavior` on top of whatever is running. What is underneath is paused, not cancelled |
| `Resume(npc)` | Cancels the topmost interrupt, resuming what was underneath |
| `Stop(npc)` | Stops everything and hands the NPC back to its own AI |
| `Current` | The topmost interrupt, or the script |
| `Leaf` | The innermost running behavior, past any composites |
| `IsBusy` | True when something is actively running |
| `IsInterrupted` | True when something is playing on top of the script |
| `Age` | Ticks the current behavior has been running |

How a tick works (`PreAI`):

1. If the director is disabled or has nothing to run, it returns true and the NPC runs its normal AI.
2. Otherwise it ticks `Current` and returns false, vetoing the NPC's own `PreAI`.
3. If the behavior called `Play` or `Stop` mid-tick and swapped the stack out, the director bails rather than tearing down something already replaced.
4. When the behavior is no longer active it is exited, popped (if an interrupt) or cleared (if the script), and `Age` resets.

For **sprite-based** NPCs (not Terrarians), `FindFrame` asks the running leaf behavior to set the animation frame if it implements `IFramedBehavior`. Player-rendered actors get their frames from `Player.PlayerFrame` instead.

---

## Using it from a WorldNPC

`WorldNPC` wraps the director so you rarely touch it directly.

| Member | Description |
|---|---|
| `BuildScript()` | Override to return the NPC's standing behavior. Rebuilt every time it finishes. Null (default) leaves the NPC to the town AI |
| `AutoResumeScript` | Set false to stop rebuilding once the script ends |
| `AnchorReturnDistance` | If the NPC has drifted further than this (default 200 px) when the script restarts, a `WalkTo(anchor)` is prefixed |
| `Interrupt(behavior)` / `Play(behavior)` | Shortcuts to the director |
| `IsChatting` | A chat window is open. The script is replaced by `Behavior.Listen()` and restarts afterwards |

Scripts built by `WorldNPC` are wrapped in `.While(_ => !IsChatting)`, so opening a chat cancels the script cleanly.

```csharp
protected override IBehavior? BuildScript() => Behavior.Select()
    .When(ctx => ctx.NearestPlayer(200f) != null,
          () => Behavior.Idle(120).WithEmotes(60).FacingNearestPlayer())
    .Otherwise(() => Behavior.Stay(AnchorTile));
```

---

## Behavior lifecycle

```csharp
public interface IBehavior
{
    BehaviorState State { get; }   // Inactive, Active, Finished, Canceled
    IBehavior Leaf { get; }
    void Enter(BehaviorContext ctx);
    void Tick(BehaviorContext ctx);
    void Exit(BehaviorContext ctx, bool canceled);
}
```

| `BehaviorState` | Meaning |
|---|---|
| `Inactive` | Built but not yet entered, or already torn down |
| `Active` | Currently running |
| `Finished` | Ran to completion on its own terms |
| `Canceled` | Cut short from outside: an interrupt, a new script, or death |

`IFramedBehavior.ModifyFrame(ctx, frameHeight)` is implemented by behaviors that pose a sprite NPC (return true if the frame was set).

### The `Behavior` base class

Subclass `Behavior` and override:

| Method | When |
|---|---|
| `Begin(ctx)` | Once as it starts. Seed timers and targets here |
| `Run(ctx)` | Every tick while active. **Abstract** |
| `End(ctx, canceled)` | Once as it stops, finished or cut short |
| `Finish()` | Call to mark it complete. The director advances next tick |

The base class owns the state transitions so they cannot be got wrong. It also provides `Age` (ticks since entered), `Name` and `Named("label")` for debug output, and `Leaf`.

---

## BehaviorContext

Handed to every behavior each tick. One instance per director.

| Member | Description |
|---|---|
| `NPC` | The NPC being directed |
| `Director` | The director running this behavior |
| `Actor` | The `WorldNPC`, when this NPC is one. Null for vanilla NPCs |
| `Puppet` | The `PlayerPuppet`, when this NPC renders as a Terrarian |
| `NearestPlayer(range = 1000)` | Nearest living player in range, or null |
| `NearestHostile(range = 400)` | Nearest attackable hostile NPC in range (skips friendly, critters, immortal, `dontTakeDamage`), or null |
| `Face(Vector2)` | Points the NPC, and its puppet if any, at a world position |

---

## Behavior catalogue

Every entry is created from `Behavior.`. Defaults are in the right-hand column. Distances are pixels, times are ticks.

### Leaves

| Factory | Does | Key defaults and options |
|---|---|---|
| `Wait(ticks)` | Stands still, then finishes | |
| `Do(action)` | Runs a callback once, then finishes. For one-shot effects inside a sequence | |
| `Until(tick)` | Ticks a callback until it returns true. The escape hatch | |
| `Idle(ticks = -1)` | Stands around, bleeding off velocity, optionally emoting. Forever unless given a duration | `.For(ticks)`, `.WithEmotes(interval, pool)`. Default emote pool: note, confused, happiness, sunny |
| `Stay(tile)` or `Stay(worldPos)` | Holds a spot, walking back (and climbing anything in the way) when pushed off it. Runs forever | `Tolerance` 2 tiles, `Speed` 2. `.At`, `.WithTolerance`, `.WithSpeed`. Anchor defaults to wherever the NPC stood at entry |
| `WalkTo(pos)` or `WalkTo(tile)` | Walks to a position, jumping ledges and gaps. Finishes on arrival | `ArrivalDistance` 24, `Speed` 2, `StuckTimeout` 300 ticks. After the timeout with no progress it **teleports** to the target and finishes. `.WithSpeed`, `.WithArrival`, `.WithStuckTimeout` (0 disables) |
| `Follow(targetFunc)` | Trails an entity re-resolved each tick, keeping roughly `Distance` away | `Distance` 80, `Speed` 1.5, `Acceleration` 0.1, `TeleportThreshold` 2000. `.WithDistance`, `.WithSpeed`, `.WithTeleport`, `.Once()` (finish on arrival) |
| `FollowNearestPlayer(searchRange = 2000)` | `Follow` bound to the nearest player | |
| `FacePlayer(range = 400)` | Turns to face the nearest player each tick and does nothing else | Usually reached through `FacingNearestPlayer()` |
| `Teleport(pos)` | Snaps to a position (feet at the position) and finishes | A puff of 15 `MagicMirror` dust at both ends; `.WithDust(false)` to disable |
| `Listen()` | Stands facing whoever has the NPC's chat window open; finishes once nobody does | |
| `Talk(stillTalking)` | Roots the NPC in a talking loop with frames and emotes | See [Talk in detail](#talk-in-detail) |

`Follow` teleports the NPC next to its target (behind the target's facing) when it is left more than `TeleportThreshold` behind, and turns around if a jump goes into a wall (30 ticks in the air with no horizontal progress).

### Combat leaves (from `Fight`)

`Fight.Equip`, `Fight.Use`, `Fight.UseAtNearestPlayer`, `Fight.With`, `Fight.WithAgainstPlayers`. See [Combat](World-NPC-Combat#fight-behaviors).

---

## Composites

| Factory | Does |
|---|---|
| `Sequence(params IBehavior[])` or `Sequence(IEnumerable<IBehavior>)` | Runs children one after another and finishes with the last. The IEnumerable overload **skips nulls** |
| `Loop(factory, count = -1)` | Rebuilds and reruns a behavior each time it finishes. -1 repeats forever. Takes a *factory* because behaviors keep state; running the same object twice would resume it half-finished |
| `Select()` | Priority branches re-evaluated **every tick**. Build with `.When(condition, builder)` and `.Otherwise(builder)`. Earlier branches win |

`Select` is what makes an NPC react rather than finish what it started: when a higher-priority condition becomes true, the running branch is cancelled and replaced. If a branch finishes but its condition still holds, it restarts next tick.

```csharp
Behavior.Select()
    .When(ctx => ctx.NearestHostile(320f) != null, () => Fight.With(ItemID.BladeofGrass))
    .Otherwise(() => Behavior.Stay(AnchorTile));
```

---

## Decorators and chaining

Extension methods on `IBehavior` that wrap a behavior and read left to right:

| Method | Does |
|---|---|
| `.For(ticks)` | Cancels the child after `ticks`, so one that might never finish cannot hang the script |
| `.While(condition)` | Runs only while the condition holds; cancels the child the moment it stops |
| `.FacingNearestPlayer(range = 400)` | Keeps the NPC turned toward the nearest player throughout |
| `.Then(next)` | Continues into `next` once this finishes (a two-item `Sequence`) |
| `factory.Repeat(count)` | Repeats a freshly built copy `count` times (extension on `Func<IBehavior>`) |
| `factory.Forever()` | Repeats a freshly built copy forever (extension on `Func<IBehavior>`) |

`Repeat` and `Forever` are defined on `Func<IBehavior>`, so the lambda needs to be typed as one:

```csharp
Func<IBehavior> patrol = () => Behavior.Sequence(Behavior.WalkTo(a), Behavior.WalkTo(b));
IBehavior forever = patrol.Forever();
```

To write your own decorator, derive from `Decorator` and override `ShouldStop(ctx)` (checked before the child ticks; true cancels it and finishes) and/or `Alongside(ctx)` (runs every tick next to the child). `TimeLimited`, `Guarded` and `Facing` are built this way.

---

## Talk in detail

`Behavior.Talk(...)` roots the NPC, faces the nearest player and animates a talking loop.

| Setting | Default | Description |
|---|---|---|
| `stillTalking` predicate | null | Runs until it returns false (normally the dialogue system closing the conversation). Null talks until something else takes over |
| `Duration` / `.For(ticks)` | -1 | Hard cap. -1 means no cap |
| `EmoteInterval` / `.WithEmotes(interval, pool)` | 200 | Average ticks between emote bubbles. `.WithoutEmotes()` disables them |
| `Invulnerable` | true | Sets `dontTakeDamage` for the conversation and restores it afterwards, so a stray arrow cannot end a scene |
| `Speaking` | null | When set, talking frames advance only while it returns true; otherwise the loop rests. Wire it to the typewriter so pauses and finished lines look like silence |

**Frames.** Sprite NPCs cycle through a frame loop while talking. `TalkFrames` holds `Frames` (default `[0, 1]`) and `FrameSpeed` (default 8). The Guide is pre-registered as frames `[19, 0]` at speed 10. Register your own at load with:

```csharp
Talk.RegisterFrames(ModContent.NPCType<MyNPC>(), new TalkFrames { Frames = [3, 4, 5], FrameSpeed = 6 });
```

While not speaking, the frame is handed back to the NPC's own animation rather than held on a loop entry (which entry is the resting one is not knowable: the Guide's idle is the *last* frame of his loop). A frame beyond `Main.npcFrameCount` is ignored.

When it ends, `Talk` sets `localAI[3] = 30` to nudge vanilla town AI out of its locked idle so it resumes smoothly.

---

## BehaviorMovement helpers

`BehaviorMovement` is a static class of shared movement utilities that match vanilla `AI_007` movement, jumping and terrain collision. Use it from your own behaviors.

| Member | Description |
|---|---|
| `DefaultWalkSpeed` 2, `DefaultAcceleration` 0.07 | Vanilla walking-state values |
| `FleeSpeed` 1.5, `FleeAcceleration` 0.1 | Speed when hostiles are near |
| `WalkTowardX(npc, x, speed, acceleration, stopDistance)` | Accelerates toward an X, clamping velocity, with grounded friction. Decelerates inside `stopDistance` |
| `Decelerate(npc)` | Bleeds horizontal velocity to zero at 0.1 per tick |
| `ApplyTerrainCollision(npc, allowStepUp = true)` | `StepDown` when grounded (glues to downward slopes) and `StepUp` when falling or grounded (nudges over one-tile ledges) |
| `TryJump(npc)` | Looks ahead and jumps if needed. Only fires when grounded **and** already moving in the facing direction. Velocities match vanilla: -6 for a 3-high wall, -5 for 2-high, -4.4 for a ledge step-up |
| `IsGapAhead(npc)` / `TryGapJump(npc)` | Detects no ground ahead; the jump is -7 vertical and 3 in the facing direction |
| `TryOpenDoor(npc)` / `TryCloseDoor(npc)` | Opens a closed door in the way and records it in `NPC.closeDoor`; closes it once the NPC is more than two tiles past. Server or singleplayer only; door state is synced |
| `IsOnGround(npc)` | `velocity.Y == 0` |
| `PinTownIdle(npc)` | Sets vanilla town AI to "standing around" (`ai[0] = 0`, `ai[1] = 300`) so a released vanilla NPC does not wander off mid-conversation. Leaves vanilla listening states (4 and 17) alone, and leaves `WorldNPC`s alone (their own AI resumes from its own state) |
| `TraceFloor(anchor, radius, bounds, throughDoors)` | Returns the leftmost and rightmost columns reachable on foot from the anchor: at most `radius` tiles out, inside `bounds`, one row of height change per column. Walls, drops and closed doors end it |

A tile counts as *standable* with solid (or platform) floor under the column and three rows of headroom.

---

## Writing your own behavior

```csharp
public sealed class WaveAtPlayer : Behavior
{
    private int timer;

    protected override void Begin(BehaviorContext ctx) => timer = 0;

    protected override void Run(BehaviorContext ctx)
    {
        BehaviorMovement.Decelerate(ctx.NPC);

        if (ctx.NearestPlayer(300f) is { } player)
            ctx.Face(player.Center);

        if (++timer >= 90)
            Finish();
    }
}
```

Guidelines taken from how the built-in ones behave:

- Call `Finish()` when done; never mutate `State` yourself.
- Hold still with `Decelerate`, and call `ApplyTerrainCollision` if the NPC should stay glued to the ground while you control it.
- Behaviors that hold an NPC in place for a vanilla NPC should call `PinTownIdle` so the NPC does not wander when released.
- Anything that can fail to finish (walking, following) should have a timeout or be wrapped in `.For(ticks)`.
- Implement `IFramedBehavior` if a sprite-based NPC should pose while the behavior runs.

---

## Recipes

**A guard who stands his post and turns to watchers**

```csharp
Behavior.Stay(AnchorTile).FacingNearestPlayer(320f)
```

**A scripted entrance**

```csharp
Behavior.Sequence(
    Behavior.Teleport(spawnPoint),
    Behavior.WalkTo(stage).WithSpeed(1.5f),
    Behavior.Wait(30),
    Behavior.Talk(ctx => DialogueIsOpen).FacingNearestPlayer());
```

**Reacting without finishing what you started**

```csharp
Behavior.Select()
    .When(ctx => ctx.NearestPlayer(150f) != null, () => Behavior.Idle(60).WithEmotes(30))
    .Otherwise(() => Behavior.Stay(AnchorTile));
```

**Patrolling forever**

```csharp
Func<IBehavior> patrol = () => Behavior.Sequence(
    Behavior.WalkTo(left), Behavior.Wait(60),
    Behavior.WalkTo(right), Behavior.Wait(60));

protected override IBehavior? BuildScript() => patrol();   // WorldNPC rebuilds it on finish
```

**Pausing a vanilla NPC for a cutscene beat**

```csharp
if (guide.TryEnable(out NPCDirector d))
    d.Interrupt(guide, Behavior.Talk(ctx => lineIsPlaying).For(600));
```

---

## Gotchas

- **Behaviors are stateful.** Never reuse one instance; use a factory (`Loop`, `Select`, `BuildScript`) so each run gets a fresh copy.
- **`Select` re-checks every tick.** Keep conditions cheap, and remember a branch whose condition still holds restarts after it finishes.
- **`WalkTo` can teleport.** After 300 ticks with no progress it snaps the NPC to the target so a script never stalls on bad terrain. Pass `WithStuckTimeout(0)` if you would rather it never did.
- **`Follow` can teleport** when more than 2000 px behind.
- **`Talk` makes the NPC invulnerable** for its duration unless `Invulnerable` is set to false.
- **Interrupts stack.** Each `Interrupt` adds to the stack; `Play` clears all of them.
- **The director only exists on NPCs where it is enabled.** `IsBusy` is false for an NPC with no behavior, and the town AI runs normally.
