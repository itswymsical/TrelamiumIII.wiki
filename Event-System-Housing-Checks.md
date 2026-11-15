# Event System: Housing Checks

Back to [Event System](Event-System). Source: `EventSystem.cs` (`HookStartRoomCheck`, `HookMoveTownNPC`).

Vanilla has no hook for "a housing check finished". The Event System **detours `WorldGen.StartRoomCheck`**, lets vanilla run, then reconstructs *why* the room passed or failed and broadcasts a `HousingChecked` event.

## Flow

```mermaid
flowchart TD
    A[orig StartRoomCheck x,y] --> B[Scan flood-filled tiles<br/>roomId + isOccupied]
    B --> C{isValid?}
    C -- no --> D[TranslateRoomCheckFailure]
    C -- yes --> E[Capture HousingScratch]
    E --> F[RoomNeeds 0]
    F -- missing --> G[MissingFurniture]
    F -- ok --> H[ScoreRoom -1,-1]
    H --> I[Restore HousingScratch]
    D --> J{occupied?}
    G --> I
    I --> J
    J -- yes --> K[Issue = Occupied]
    J -- no --> L[Debounce by roomId]
    K --> L
    L --> M[BroadcastEvent HousingChecked]
```

## Step by step

### 1. Canonical room identity
`StartRoomCheck(x, y)` is called with whichever tile the check started from, so keying anything off `(x, y)` treats every tile of one house as a different house. Instead `TryScanRoom` reads the tiles vanilla just flood-filled into `WorldGen.roomX`/`roomY` and uses the **top-left-most tile** (smallest X, then smallest Y) as the `RoomId`. If the room can't be resolved, it falls back to `(x, y)`.

### 2. Occupancy
The same scan fills a scratch `HashSet<Point>` of room tiles. `RoomHasResident()` then looks for any active, non-homeless town NPC (town pets included) whose home tile is inside that set.

### 3. Structural failures
If vanilla rejected the room, its own reason code is translated:

| Vanilla `TownNPCRoomCheckFailureReason` | `HousingIssue` |
|---|---|
| `RoomCheckStartedInASolidTile` | `SolidTile` |
| `RoomIsTooSmall` | `TooSmall` |
| `HoleInWallIsTooBig`, `RoomIsTooBig`, `TooCloseToWorldEdge` | `NotEnclosed` |
| anything else | `NoValidSpot` |

### 4. Furniture and scoring
If the structure is fine, the mod runs `WorldGen.RoomNeeds(0)`. When that fails, `MissingFurniture()` reports the first missing item in build order: **door, light, table, chair**.

When it passes, `WorldGen.ScoreRoom(-1, -1)` is run to see whether the room has a usable standing spot. The room counts as valid if `hiScore > 0` **or** `roomOccupied` (the latter because `ScoreRoom` bails with a score of -1 when a resident refuses to share). A failed score becomes `Corrupt` if `roomEvil` is set, else `NoValidSpot`.

### 5. The scratch-state snapshot
`RoomNeeds` and `ScoreRoom` write to shared `WorldGen` static fields that vanilla callers (`QuickFindHome`, `SpawnTownNPC`, `MoveTownNPC`) read back after `StartRoomCheck` returns. To keep the probe invisible, `HousingScratch.Capture()` snapshots those fields first and `Restore()` puts them back:

`canSpawn`, `roomChair`, `roomDoor`, `roomTable`, `roomTorch`, `roomOccupied`, `roomEvil`, `hiScore`, `bestX`, `bestY`, `sharedRoomX`

### 6. Occupied wins
If a tenant is present, `Issue` is overwritten with `Occupied`. A tenant is the headline problem even when the room is otherwise spotless.

### 7. Debounce
The housing UI calls `StartRoomCheck` many times per frame, so broadcasts are debounced **per `RoomId`** with a `CooldownTicks = 60` window (one second). A prune pass runs every `CooldownPruneInterval = 3600` ticks and drops entries that can no longer suppress anything, so the dictionary doesn't grow with the world.

The event is only raised when `Main.LocalPlayer` is non-null and active. The method always returns vanilla's validity result, never a modified one.

## Manual versus automatic checks

`HookMoveTownNPC` wraps `WorldGen.MoveTownNPC`, which is what the housing UI calls when the player assigns an NPC. It sets `isManualHousingCheck = true` for the duration (restoring the previous value in a `finally`).

The resulting event carries `IsManualCheck`:

- `true`: the player asked for this from the housing UI.
- `false`: one of vanilla's automatic scans (NPCs re-checking their home, the nightly spawn pass).

> **Rule of thumb:** anything that talks back to the player, such as NPC dialogue about a bad room, should require `IsManualCheck`. Otherwise it will fire from background scans.

## Event contents

| Field | Value |
|---|---|
| `TileX`, `TileY` | The probe point vanilla was given |
| `RoomId` | Canonical room identity (top-left-most tile) |
| `Amount` | `1` if valid, `0` if not |
| `IsOccupied` | A town NPC lives here |
| `Issue` | A [`HousingIssue`](Event-System-GameEvent-Reference#housingissue) |
| `IsManualCheck` | See above |
