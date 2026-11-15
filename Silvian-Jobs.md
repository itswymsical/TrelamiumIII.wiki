> **Scope:** Silvian's two jobs, `HerbalForager` and `BotanyBasics`, and the two seed-bed tasks they define.
> **Not covered here:** the Silvian NPC, `SilvianAlmanac`, the farming overhaul (outside the supplied source), generic tasks ([Job Tasks](Job-Tasks)).
> **Source:** `Jobs.Silvian.cs` (namespace `TrelamiumIII.Content.Jobs`)

Both jobs are provided by the `Silvian` NPC. Neither defines an `UnlockCondition` in the supplied file, so their unlocking happens elsewhere (see notes per job).

## HerbalForager (ID 3)

Silvian's first job: rebuild his trampled seed beds with magnolias and salt. It ends on the offer of botany lessons.

**One stage**

| # | Task | Requirement |
| ---: | --- | --- |
| 0 | `GatherAnyItemTask` | 6 seed bed items of **any** soil (every `SeedBedItem` type, resolved lazily) |
| 1 | `GatherItemTask` | 6 Magnolia (`MagnoliaItem`) |
| 2 | `GatherItemTask` | 6 Rock Salt (`SoluteID.RockSalt`) |
| 3 | `HandInTask` | Opens `Silvian.HerbalForager_HandIn` once the rest are done |

**Rewards:** Herb Bag, 3x `SeedBedItem_Dirt`, `BotanistGlove`.

**Narrative**

- `OnJobStart` plays `Silvian.HerbalForager_Greeting` with a zoom-in.
- `OnJobComplete` calls base, then plays `Silvian.HerbalForager_Complete`. Per the source comment, that closing line asks whether the player wants botany lessons, which unlocks `BotanyBasics`.

## BotanyBasics (ID 4)

Silvian's botany lessons: seed beds, then soil preference, then a bloom. Talking to him between stages plays the lesson.

| Stage | Tasks | Chat while this stage is current |
| ---: | --- | --- |
| 0 | `PlaceSeedBedTask` x3, `PlantInSeedBedTask` x3 | none |
| 1 | `TalkToNPCTask` (Silvian) | `Silvian.BotanyBasics_Soil` |
| 2 | `PlantInSeedBedTask` x2 with `favouredSoilOnly`, `BreakTileTask` on `TileID.BloomingHerbs` | none |
| 3 | `TalkToNPCTask` (Silvian) | `Silvian.BotanyBasics_WrapUp`, played as a scene with the `In_Memory` cinematic track |

**Rewards:** Herb Bag, 1 gold coin, 5x `MagnoliaSeedsItem`.

**Narrative**

- `OnJobStart` plays `Silvian.BotanyBasics_Greeting` with a zoom-in.
- `GetChatEncounter` switches on `CurrentTaskSet` (constants `SoilLessonSet = 1`, `WrapUpSet = 3`) and returns `ChatEncounter.None` otherwise ([Job Experience](Job-Experience)).
- `OnJobComplete` calls base, then `SilvianAlmanac.OfferIfDue(Context)`, queued behind the wrap-up line the same chat opened. The almanac handoff is `SilvianAlmanac.HandoffJob`.

## Seed-bed tasks

Both credit exactly 1 per match.

### `PlaceSeedBedTask(key, count)`

Counts a `TilePlace` event whose tile type is a known seed bed (`FarmingSystem.SeedBedTypes`). Any soil counts.

### `PlantInSeedBedTask(key, count, favouredSoilOnly = false)`

Counts a `TilePlace` event that plants an herb on a seed bed.

| Check | Rule |
| --- | --- |
| Tile placed | Vanilla `ImmatureHerbs`, or a `CustomHerb` tile |
| Soil | The tile directly below must be a registered seed bed |
| Custom herb | Counts unless `favouredSoilOnly` is set. `PreferredHerbs` lists vanilla herbs only, so no soil favours a custom herb yet. |
| Vanilla herb | The herb is read from the tile frame (`TileFrameX / 18`, in `HerbType` order). With `favouredSoilOnly`, it counts only if the bed's `PreferredHerbs` contains it. |

See [Job Events](Job-Events) for the event fields these tasks read.
