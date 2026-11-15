> **Scope:** everything the player sees and hears from the Jobs system: provider dialogue, chat encounters, notifications, the sidebar, NPC job indicators, sounds and popups, task visibility, localization, and animated description text.
> **Not covered here:** how progress is computed ([Job Events](Job-Events)), the dialogue engine and UI classes themselves (`DialogueManager`, `JobSidebarManager`, notification types), which are outside the supplied source.
> **Source:** `Job.cs`, `JobContext.cs`, `JobPlayer.cs`, `JobUtils.cs`, `JobTextParser.cs`, `Jobs.Silvian.cs`

## The local-client rule

Presentation only happens on the client that owns the player. `JobContext.IsLocal` is `true` when the player belongs to this client and it is not a dedicated server. Sounds, notifications, dialogue and popups are all gated on it ([Job Context](Job-Context)).

## Provider dialogue

### Direct lines

`Context.Play(dialogueKey, zoomIn, letterbox, music)` starts a line through the dialogue manager and returns `false` on a non-local client or an empty key. Jobs call it from hooks:

```csharp
public override void OnJobStart() => Context.Play("Silvian.HerbalForager_Greeting", zoomIn: true);
```

### Queued lines: `Speak`

`protected void Speak(string dialogueKey)` queues a provider line, and `Update()` speaks it. Queuing exists because speaking from inside event handling put dialogue on whatever thread and frame the event arrived on, including world load and the server.

| Rule | Detail |
| --- | --- |
| Cooldown | `SpeechCooldown`, default 1,200 ticks (20 seconds). A line requested inside the cooldown is dropped. |
| Deadline, not timestamp | The job stores the *earliest tick it may speak again* as a `long`, initially 0. An earlier `now - lastSpoke` design overflowed and silently muted every job's dialogue for a session. |
| Drain | In `Update()`, the line plays only if the player is local and an NPC of `ProviderNPC` exists. The pending line is then cleared either way, so a line is dropped if the provider is absent. |
| Reset | `Reset()` clears the pending line and the cooldown |

### Chat encounters

`GetChatEncounter(npc, player)` lets a job replace the vanilla chat window when the player talks to its provider while the job is `Active`. It is resolved ahead of the NPC's own greeting, so whichever stage is underway is what gets said.

| Builder | Meaning |
| --- | --- |
| `ChatEncounter.None` | No takeover; normal chat |
| `ChatEncounter.Play(key)` | Open that dialogue |
| `.AsScene()` | Play it as a scene |
| `.WithMusic(slot)` | Play a music track during it |

The default implementation plays the current stage's `HandInTask.PromptKey` while `CanHandIn()` is true. `BotanyBasics` overrides it per stage ([Silvian Jobs](Silvian-Jobs)).

## Notifications

| Notification | Raised by | When |
| --- | --- | --- |
| `JobAcceptNotification` | `JobPlayer.StartJob` | After the job starts, local player only |
| `JobCompleteNotification` | `Job.OnJobComplete` | On completion, local player only |

Both go through `InGameNotificationsTracker`. Completion is raised from `OnJobComplete` only, the single path every completion takes, so overrides that skip `base.OnJobComplete` also skip the notification and the payout.

## Sidebar

`JobPlayer.PostUpdate` (local player) and `OnEnterWorld` call `RefreshSidebar`, which does nothing on a dedicated server or without a manager. It picks a **headline** job: the first `Active` job, otherwise the first `Available` one. With a headline it calls `EnsureNotification(headline)`; with none it calls `ClearNotification()`. The sidebar re-reads the job list itself every frame, so it only needs creating once.

## NPC board and indicator

An NPC shows an indicator and a board of offers based on `AvailableJobsFrom(npcType)` / `AvailableJobsFrom(NPC)`, the single definition of "this NPC has work going". Starting a job sets `HasActiveJob` on the provider. `EventNPC.InvalidateJobCache()` runs after every start, unlock, lock and completion.

## Sound and popups

| Cue | When |
| --- | --- |
| Task-complete sound (`Assets.SFX.TaskComplete`, volume 0.75, at the player) | A task newly completes from positive progress, local player |
| Red floating text `-N Item Name` (90 frames) and grab sound | Items leave the inventory for a job ([Job Context](Job-Context)) |

## Task visibility

The UI shows a task when `ShouldBeVisible(job)` is true. A `HandInTask` appears only once every other task in its stage is done. Other tasks can be hidden or revealed with `SetTaskVisibility`, `SetTaskVisibilityCondition` and `ShowTaskAfterCompletion` ([Job Tasks](Job-Tasks)).

## Localization

All player-facing text is a localization key under `Jobs.`, resolved when read, so a language switch applies without touching save data.

| Text | Key |
| --- | --- |
| Job name / description | `Jobs.{NameKey}` / `Jobs.{DescriptionKey}` |
| Task description | `Jobs.{task.DescriptionKey}` |
| Marked-item tooltip | `Jobs.MarkedItem.ForJob`, `.Generic`, `.Locked` |
| Jobber description | `Jobs.Jobber.Requests.{Kind}` |

Format tokens: item tasks use `{0}` item name and `{1}` count; the Jobber hand-in uses `{0}` jobber name; Jobber descriptions use `{0}` count and `{1}` item name.

## Animated description text

`JobTextParser.ParseDescription(raw)` turns marked-up text into `(plainText, effects)`, where `effects` maps a character index in the plain text to a `JobTextEffect` (`Type`, `Intensity`, optional `GlowColor`). Drawing the effects is done by the job UI, outside the supplied source.

| Tag | Effect | Default intensity | Parameter |
| --- | --- | ---: | --- |
| `<shake>text</shake>` | Jitter | 2 | `<shake:3>` sets intensity |
| `<sine>text</sine>` | Sine wave | 4 | `<sine:6>` sets intensity |
| `<glow>text</glow>` | Glow | 1.5 | `<glow:#FF8800>`, `<glow:#F80>` or `<glow:255,136,0>` sets color; `<glow:2.5>` sets intensity |

Behaviour to know:

- Every `<...>` sequence is stripped from the plain text, including unknown tag names (which produce no effect).
- Tags are paired by name; **nesting is not supported**.
- A malformed number in a tag is parsed unguarded and will throw. Do not use literal `<` or `>` in job text.
- Colors take hex (`#RRGGBB` or `#RGB`) or comma-separated `R,G,B`. Anything else falls back to an intensity value.

## Marked item visuals

Reserved items glow gold in the inventory and carry two tooltip lines. See [Marked Items](Marked-Items).
