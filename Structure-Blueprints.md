# Blueprints in Trelamium III: a quick tutorial

Nov 2, 2026 · @wymsical

## What a blueprint is

A blueprint is a saved structure that a job asks the player to build by hand. You build the house once in the Structure Lab, then name its file in a job. There is nothing to register and no material list to write: the job counts whatever the file contains.

The game draws the house as a blue ghost at a site the player picks. Progress is read from the world, not stored, so breaking a block takes it back off the count.

## Step 1: build the house in the Structure Lab

The lab saves straight into the mod source, so the file you save is the file the job reads after a rebuild.

1. Run `/sedit new GuideHome 20 11` for a new canvas, or `/sedit open GuideHome` to reopen one.
2. Build it. The `~` key switches between the editor tools and normal building with vanilla items.
3. Run `/sedit save`. This writes `Assets/Structures/GuideHome.tstruct`.
4. Run `/sedit exit`, then rebuild the mod. Jobs read the copy packed into the `.tmod`, so a save does nothing for a job until you rebuild.

To look at a save without rebuilding, stand in any world and run `/sedit place GuideHome`. That reads the source folder directly and puts the house at your cursor.

The player builds exactly what you saved, split into three layers. Each layer is its own line on the job tracker.

| Layer | What counts | How it is counted |
| --- | --- | --- |
| Blocks | Ordinary blocks and platforms | One per tile |
| Walls | Every wall, except behind a full solid block | One per tile |
| Furniture | Doors, tables, chairs, torches and other placed objects | One per object, and all of its tiles must be in place |

Matching is by type, so any table counts as a table and any torch as a torch. Doors count open or shut. Paint and slopes are ignored, and empty cells in your save don't have to be cleared in the world.

## Step 2: point a job at it

A job uses a blueprint through one object and two tasks. `Content/Jobs/Townhome.cs` is the smallest working example, so copy it when you start a new job.

```csharp
public Townhome() : this(new Blueprint("Assets/Structures/townhome0")) { }

private Townhome(Blueprint plans) : base(
    JobID.Townhome, "Townhome.Name", "Townhome.Description",
    taskList:
    [
        [new BlueprintTask("Townhome.Tasks.Set0.obj0", plans, BlueprintLayer.Blocks)],
        [new BlueprintTask("Townhome.Tasks.Set1.obj0", plans, BlueprintLayer.Walls)],
        [new BlueprintTask("Townhome.Tasks.Set2.obj0", plans, BlueprintLayer.Furniture)],
        [new TalkToNPCTask("Townhome.Tasks.Set3.obj0", NPCID.Guide)]
    ],
    rewards: [new JobReward(ItemID.SilverCoin, 50)],
    providerNPC: NPCID.Guide)
{ }
```

The two constructors are there for one reason: every task has to share the same `Blueprint` object, because that object holds the site. Two separate objects would mean staking the house twice.

| Piece | What it does |
| --- | --- |
| `new Blueprint("Assets/Structures/name")` | Loads the structure. The path has no extension and must match the filename's capitalisation exactly. |
| `Zone = BlueprintZone.NearSpawn()` | Optional. The whole house must land within 60 tiles left or right of spawn, 40 above and 20 below. Leave it out to allow anywhere. |
| `MatchShapes = true` | Optional. Slopes and half blocks must match too. Off by default. |
| `StakeBlueprintTask(key, blueprint)` | Optional stage where the player picks the site. Done once a site is set. |
| `BlueprintTask(key, blueprint, layers)` | Done when every piece in those layers is in place. Layers default to all three. |
| `BlueprintHousing.MoveIn(npcType, blueprint)` | Call from `OnSetAdvanced` to house an NPC in the finished building, spawning them if needed. |

The player stakes a site with the Stake Blueprint key (`N` by default), or with a plans item such as `GuidesPlans`. Left click places it and right click cancels. They can move a site they staked at any time.

Each task key also needs a line under `Jobs` in `Localization/Jobs/en-US_Mods.TrelamiumIII.hjson`, and a new job needs its own number in `JobID`. Job classes are found automatically.

## Worked example: Home Forager

Home Forager now builds your two new houses. The code change was one word, plus one correction to the shopping list.

```csharp
// Content/Jobs/HomeForager.cs
public HomeForager() : this(Plans("guidehome"), Plans("MerchantHouse")) { }

// In the first stage: neither house uses clay any more, so it asks for stone instead.
new GatherItemTask("HomeForager.Tasks.Set0.obj1", ItemID.StoneBlock, 30, consume: false),
```

The tracker counts update on their own, because they come from the files. These are the numbers the two houses now ask for.

|  | Guide (`guidehome`) | Merchant (`MerchantHouse`) |
| --- | --- | --- |
| Size | 20 x 11 | 22 x 15 |
| Blocks | 55 Wood, 15 Gray Brick | 60 Wood, 56 Stone |
| Walls | 128 Wood | 144 Wood, 16 Gray Brick |
| Furniture | 2 doors, 2 torches, table, chair | 2 doors, 2 torches, table, chair |
| Raw materials | 112 wood, 30 stone, 1 gel | 121 wood, 64 stone, 1 gel |

The first stage only checks what the player is holding; it doesn't take anything. It asks for 100 wood, 30 stone, a Furnace and a Wooden Hammer, so the player will need to gather more as they build.

**Gray Brick is still in both houses.** The Guide's roof has 15 bricks across its top row. The Merchant's room has a strip of 16 Gray Brick walls along the bottom, partly hidden behind the table. Together they keep the Furnace in the job. To remove them, `/sedit open` each house, swap those cells, save and rebuild. You could then drop the Furnace from the first stage and lower the stone count.
