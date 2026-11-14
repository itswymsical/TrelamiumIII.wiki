# Making systems react to each other

How to make tiles, liquids, fields, bodies and chemistry affect one another, using crude oil as the worked example. Every code snippet here was compiled against the mod when this was written.

For how to make a residue in the first place, see [residues.md](residues.md).

## The systems

| System | What it is | Code | Who decides what happens |
| --- | --- | --- | --- |
| Tile residues | Marks on solid tiles: fire, gel, oil, frost | `Core/Residues` | The server, in multiplayer |
| Bodies | Coats of a residue on players and NPCs. Only how they look | `Core/Residues/Bodies` | Each machine draws what it's told |
| Liquids | Vanilla's liquid, plus conditions per cell: crude, pitch, sunflower | `Content/Liquids`, `Core/Liquids` | The server |
| Fields | Nodes of gas or liquid simulated freely: thermite, gel, mist | `Core/Gas`, `Core/Graphics/Fields` | Whoever released them. Every machine simulates its own copy |
| Chemistry | Afflictions, clings and reactions on NPCs | `Common/ChemicalClass` | Whoever dealt them |

**"Reaction" means two different things in this mod, so it's worth keeping them apart:**

- `ResidueReaction`: two marks on the same tile, such as gel and fire.
- `ChemicalReaction`: a roll on an NPC when chemistry hits it, which deals burst damage.

They aren't connected unless you connect them. Recipe 5 does.

## Which hook do I use?

Find the two things that meet.

| When this | meets this | Use | Runs on | Example |
| --- | --- | --- | --- | --- |
| A mark | A mark on the same tile | A `ResidueReaction` | Server | `Combustion`, `Detonation`, `Quench` |
| A mark | Liquid beside its tile | `Residue.OnLiquidContact` | Every machine | Lava lights `CrudeOilResidue` |
| Liquid | The terrain around it | A `ResidueRule` | Every machine, around what it can see | `LiquidContactRule` |
| A mark | A player | `Residue.OnPlayerContact` | That player's machine | `BurnedResidue` sets you alight |
| A mark | An NPC | `Residue.OnNPCContact` | Every machine | `CrudeOilResidue` oils it |
| A mark | A projectile | `Residue.OnProjectileContact` | Every machine | Shots scour gel |
| A mark | A body's look | `Residue.BodyPickup` | Every machine | Walking through oil coats your feet |
| A field | A tile, once it's pooled there | `GasField.OnTileField` | Every machine | `GelField` lays gel |
| A field | Liquid, once it's pooled there | `GasField.OnLiquidField` | Every machine | Thermite boils a pool into obsidian |
| One node of a field | A tile or liquid it touched | `FieldLayer.OnTileContact`, `OnLiquidContact` | Every machine | Nodes slow down in water |
| A field | An NPC or player | `GasField.OnNPCContact`, `OnPlayerContact` | Every machine | `ChemicalGasField` exposes it to chemistry |
| Liquid | A different liquid | `ModLiquid.PreLiquidMerge`, or `LiquidMixingGlobalLiquid` if the rule needs both sides | Server | Oil explodes on lava |
| Liquid | A dropped item | `ConditionalLiquid.AddItemReaction` | Server | Cobweb in crude makes pitch |
| Liquid | A player or NPC | `ConditionalLiquid.OnPlayerContact`, `OnNPCContact` | Every machine | Acid afflicts what wades in it |
| Chemistry | The ground | `IChemicalSource.OnChemicalReaction`, `ChemicalEvents.OnReaction`, `ChemicalModifier.OnHit` | The dealer's machine | Recipe 5 |
| Anything | Chemistry on an NPC | `ChemicalPayload.Hit`, `ChemicalPayload.Contact` | The dealer's machine | A blast counts as a thermal hit |

Often you need no hook at all. A residue that says it's `Flammable` already burns, and a field that lays fire already sets off oil. Check whether saying what something is will do before writing a new interaction.

## Who decides

This is what most bugs here come down to. A dedicated server has no screen, each client only knows some things, and every machine must end up agreeing about what's lasting.

| Code | Runs on | What that means for you |
| --- | --- | --- |
| `ResidueReaction.React`, `Fuses`, fire spreading | Server or single player only | Clients hear what came of it. Effects must go through `ReactionEffects`, or a client never sees them |
| `Residue.UpdateTile`, `OnLiquidContact` | Every machine | Lay with `ResidueOrigin.Shared`, so only the server's call counts |
| `Residue.OnPlayerContact` | That player's machine | Debuffs and movement are fine here |
| `Residue.OnNPCContact` | Every machine | Use `ContactDebuff`, not `npc.AddBuff`, or it's a packet per tile per tick |
| `ResidueRule.Visit` | Every machine | Decide from world state and `Hash`, never `Main.rand`. Lay with `Maintain`, which is `Local` |
| Field nodes and their hooks | Every machine, a little differently on each | Check `ChemicalPayload.IsAuthority(owner)` before anything lasting |
| `ChemicalPayload` and anything it calls | The dealer's machine, or the server for chemistry nobody released | Lay with `ResidueOrigin.Owned`, as other machines never run this |
| `PreLiquidMerge` | Where the liquid updates | Guard with `Main.netMode != NetmodeID.MultiplayerClient`, and send your own packet for how it looks |
| A projectile's hits | NPCs on its owner's machine, players on their own | Spawn it on the server, as `ResidueBlast` does, and it reaches everyone |

When you lay a mark, say where it came from:

| Ask | Origin |
| --- | --- |
| Does a dedicated server run this same code? | `Shared` |
| Does only this machine know about it? | `Owned` |
| Does each machine work it out from the world by itself? | `Local` |

`Apply` defaults to `Owned` and `ApplyCircle` to `Shared`, because that's what each is usually for. Watch for this one: `ApplyCircle` from code only the dealer runs does nothing on a client unless you pass `origin: ResidueOrigin.Owned`.

A second question to ask of anything you add: **is it lasting, or only for show?** What's lasting goes through the server. What's for show can be random and different on every machine, and should do nothing on a server.

## Worked example: crude oil

What we wanted: heat consumes oil the way it consumes gel, burns along a trail like a fuse, and the tiles explode.

Here's the whole chain.

```text
Something hot lands on oil (a field, lava, a weapon, fire spreading)
   |
   |  A Heat mark and a Volatile mark are on one tile
   v
Detonation.React                                     server only
   |  Spends the oil, lights a fire, starts a fuse
   v
Fuses.Update                                         server only
   |  After 5 ticks: lights exposed oil on the 8 tiles around, which starts this all again one tile along
   |  After 40 ticks, if the fire's still lit:
   v
The tile blows
   |-- TryBreakTile             the tile goes, unless the oil seeped from a pool
   |-- ReactionEffects.Blast    every client: fire, smoke and sound
   |-- ResidueBlast             hurts NPCs and players, and counts as a thermal hit
   '-- ScorchAround             lights any oil in reach and blackens the rest
```

### 1. Say what it is

Reactions are written against elements rather than residue types, so anything `Volatile` will behave the same way later. In [ResidueElement.cs](../src/TrelamiumIII/Core/Residues/Reactions/ResidueElement.cs):

```csharp
/// <summary>Crude oil, and anything else that blows when heat reaches it.</summary>
Volatile = 1 << 5,
```

Why not reuse `Flammable`? Reactions are tried in the order of their type names, so a mark carrying both would always burn like gel through `Combustion` and never reach `Detonation`. Give a mark the one element that says what it does. There are two bits left in that enum.

### 2. Make the residue

[CrudeOilResidue.cs](../src/TrelamiumIII/Core/Residues/Types/CrudeOilResidue.cs) is a `FilmResidue`, so it only needs a look and some rules. This line is what takes part in reactions:

```csharp
public override ResidueElement ElementsOf(in ResidueInstance instance) => ResidueElement.Volatile;
```

### 3. Write the reaction

Reactions are discovered automatically, so this class is all it takes to register one. From [ElementReactions.cs](../src/TrelamiumIII/Core/Residues/Reactions/ElementReactions.cs):

```csharp
public sealed class Detonation : ResidueReaction
{
    public override ResidueElement First => ResidueElement.Volatile;

    public override ResidueElement Second => ResidueElement.Heat;

    public override bool React(in ReactionPair pair)
    {
        // False means "not yet". The tile is looked at again every 12 ticks while both marks last.
        if (pair.Second.Potency < IGNITION_HEAT)
            return false;

        // This is what makes it consumed.
        Spend(in pair, pair.First);

        int owner = pair.Second.Instance.Owner != ResidueInstance.NoOwner ? pair.Second.Instance.Owner : pair.First.Instance.Owner;

        BurnedResidue.Ignite(pair.Tile.X, pair.Tile.Y, BurnProfile.Fuse, MathHelper.Clamp(pair.First.Potency, MIN_FIRE, 1f), owner);
        Fuses.Light(pair.Tile, pair.First.Potency, owner, breaksTile: pair.First.Instance.Variant != CrudeOilResidue.SEEPED);

        ReactionEffects.Flare(pair.Tile);

        return true;
    }
}
```

`pair.First` is always the mark carrying `First`, whichever arrived first, so you don't have to work out which is which. `pair.FirstIsParent` says which got there first, if that matters to you.

### 4. Make it happen later

A reaction happens in a single moment, so anything that plays out over time needs somewhere to wait. That's [Fuses.cs](../src/TrelamiumIII/Core/Residues/Reactions/Fuses.cs): a list of tiles and their ages, ticked once reactions are done. It only exists on the server, since the reaction that fills it only runs there.

It keeps no fire of its own. To run along the oil it just lights the next tile with `BurnedResidue.Ignite`, and `Detonation` takes it from there. So there's nothing special about a fuse: it's heat landing on oil, over and over.

Checking the fire before blowing is what lets water defuse it:

```csharp
if (!ResidueSystem.TryGet<BurnedResidue>(fuse.Tile.X, fuse.Tile.Y, out ResidueInstance fire) || fire.Level <= DUD_HEAT)
    continue;
```

`Quench` needs no idea that fuses exist. It puts the fire out, and the fuse finds nothing to set off.

### 5. Do something to the world

Each lasting thing reaches clients in its own way:

| What | How it gets to clients |
| --- | --- |
| Marks laid or spent | Automatically, through `ResidueSystem` |
| A broken tile | `Residue.TryBreakTile` sends a tile square |
| Damage | `ResidueBlast` is a projectile spawned on the server, which vanilla syncs. It's `friendly` and `hostile`, so it hits NPCs there and each player on their own machine, the same way vanilla's explosive tile does |
| The look | `ReactionEffects.Blast` |

### 6. Show it to everyone

A reaction only runs on the server, which has no screen. `ShareEffect` sends it to clients, which call the same method. On a server the first line returns, and on a client it carries on to draw.

```csharp
public static void Blast(Point tile)
{
    if (ResidueSystem.ShareEffect(ReactionEffect.Blast, tile))
        return;

    Vector2 center = tile.ToWorldCoordinates();

    if (!Visible(center))
        return;

    // ...flames, smoke, sound
}
```

To add one, add a name to `ReactionEffect`, a case to `ReactionEffects.Play`, and those first lines to your method.

### 7. Connect it to liquids

Three separate hooks, one for each direction:

**Liquid onto the ground.** `LiquidContactRule` keeps tiles beside crude coated, through `CrudeOilResidue.Seep`. Rules run on every machine and aren't synced, so each decides from what's in the world.

A rule will happily lay a mark straight back after a reaction spends it, which here would blow the same tile up forever. So `Seep` refuses while the tile has `Heat` on it. Watch for this in any rule whose mark can be consumed.

**Liquid onto a mark.** The residue's own `OnLiquidContact`. Lava lights it, its own pool keeps it fresh, and water floats it off:

```csharp
public override void OnLiquidContact(ref ResidueInstance instance, int liquidType, int amount)
{
    if (liquidType == LiquidID.Lava)
    {
        BurnedResidue.Ignite(instance.X, instance.Y, BurnProfile.Fuse, instance.Strength, instance.Owner);

        return;
    }

    if (liquidType == LiquidLoader.LiquidType<OilLiquids>())
    {
        instance.Life = instance.MaxLife;

        return;
    }

    instance.Life -= WASH_PER_PROBE * amount / 255f;
}
```

**Liquid onto fire.** `BurnedResidue.OnLiquidContact` puts fire out against any liquid except lava, so oil needed an exception there. When something new should change how an existing residue behaves, this is usually the place to look.

Two rules keep a lake from digging itself out, and they're worth copying for anything that spreads:

- Fire needs air, so `Fuses.IsExposed` skips oil that's buried or under deep liquid. Only a pool's rim goes up.
- Oil that seeped from a pool carries `SEEPED` in its `Variant`, and doesn't break its tile.

### 8. Connect it to fields

**Field to residue: nothing to write.** `ThermiteFlaskField` already leaves `ThermalResidue`, which already lights fire, which is already `Heat`. A flask thrown on oil just works. This is why elements are worth the trouble.

**Residue to field:** the blast's flames are real nodes of the thermite field, spawned with no owner:

```csharp
if (FieldSystem.GetLayer<ThermiteFlaskField>() is { } fire)
    fire.SpawnClingNode(center + velocity * 2f, velocity, radius, life);
```

`SpawnClingNode` marks nodes as `CosmeticOwnerID`, so they draw with the field's shader, lay nothing and hurt nothing. This is the easy way to get a field's look without its consequences.

### 9. Connect it to bodies and chemistry

A coat is one override. It's for looks and doesn't react, so being oiled and then set alight doesn't blow you up:

```csharp
public override IResidue? BodyPickup(in ResidueInstance instance, out float amount)
{
    amount = instance.Strength * 0.06f;

    return this;
}
```

Chemistry is one line in the projectile. A blast counts as a thermal hit, so it afflicts the NPC, can roll a chemical reaction, and shows as a coat on every client:

```csharp
public override void OnHitNPC(NPC target, NPC.HitInfo hit, int damageDone)
    => ChemicalPayload.Create(ElementProfile.Thermal)?.Hit(target);
```

And vanilla got one too: wading through oil gives an NPC `BuffID.Oiled`, which makes vanilla's own burning hurt it more. Look for what the game already has before adding your own.

### 10. Connect it to other fuels

Gel's fire (`BurnProfile.Combustion`) only spreads onto fuel. One change let it reach oil, so a gel trail can lead into a pool of crude:

```csharp
if (profile.SpreadsAlongFuel && !ResidueSystem.HasElement(x, y, ResidueElement.Flammable | ResidueElement.Volatile))
    return;
```

### Tuning it

| To change | Where |
| --- | --- |
| How fast the flame runs | `Fuses.RUN_TICKS` |
| How far blasts trail behind the flame | `Fuses.BLOW_TICKS` |
| Damage. Vanilla at least doubles it on players, as for any hostile projectile | `Fuses.BLAST_DAMAGE` |
| Reach | `Fuses.BLAST_RADIUS`, `RADIUS_PER_TILE`, `MAX_BLAST_RADIUS` |
| How many tiles share a blast | `Fuses.BLAST_CELL`, `BEAT_TICKS` |
| How it looks going off | `ReactionEffects.Blast` |
| How the fire looks | `BurnProfile.Fuse` |
| How the oil looks | `CrudeOilResidue.Look` |

### Trying it

1. Hold the Residue Wand and right-click until it says `CrudeOilResidue`. Paint a trail along the ground.
2. Right-click to `BurnedResidue` and dab one end. A Thermite Flask works too.
3. Paint `LiquidResidue` over part of the trail to see water stop the blasts, or `SlimedResidue` leading into it to see gel carry the flame across.
4. For a pool, use a Crude Oil Bucket and light its rim.

## Recipes

### 1. Something that burns like gel

No reaction needed. Say what it is.

```csharp
public sealed class TarResidue : FilmResidue
{
    protected override FilmLook Look { get; } = new()
    {
        ShadowColor = new Vector3(0.02f, 0.02f, 0.02f),
        BodyColor = new Vector3(0.08f, 0.07f, 0.06f),
        CoreColor = new Vector3(0.14f, 0.12f, 0.1f),
        OutlineColor = new Vector3(0.2f, 0.18f, 0.15f),
        SurfaceLip = 2f,
    };

    public override float Duration => 20f * 60f;

    public override ResidueElement ElementsOf(in ResidueInstance instance) => ResidueElement.Flammable;
}
```

### 2. A new reaction between two elements

Acid eats oil.

```csharp
public sealed class Curdle : ResidueReaction
{
    public override ResidueElement First => ResidueElement.Corrosive;

    public override ResidueElement Second => ResidueElement.Volatile;

    public override bool React(in ReactionPair pair)
    {
        Spend(in pair, pair.Second);
        Weaken(in pair, pair.First, 0.5f);

        ReactionEffects.Hiss(pair.Tile);

        return true;
    }
}
```

`Spend` removes a mark. `Weaken` takes a share of what it has left, in whatever way that residue understands: fire loses heat, gel loses life.

### 3. A liquid that leaves a mark

Decide from the world and nothing else, because every machine runs this for itself.

```csharp
public sealed class HoneyGlazeRule : ResidueRule
{
    public override int SweepTicks => 40;

    public override void Visit(int i, int j, Tile tile)
    {
        Tile above = Main.tile[i, j - 1];

        if (IsSolid(i, j) && above.LiquidAmount > 0 && above.LiquidType == LiquidID.Honey)
            Maintain<SlimedResidue>(i, j, 0.6f, tint: new Color(254, 194, 20));
    }
}
```

### 4. A field that touches the ground and liquids

In any `GasField`. `OnTileField` and `OnLiquidField` fire once the field has visibly pooled, which is usually what you want. `OnLiquidContact` fires for each node, which suits the node's own physics.

```csharp
protected override bool UsesTileField => true;

protected override float TileFieldThreshold => 0.45f;

protected override void OnTileField(int tileX, int tileY, Tile tile, float density, int owner, ChemicalPayload? payload)
{
    // Every machine simulates this a little differently, so only the one that released it lays anything.
    if (ChemicalPayload.IsAuthority(owner))
        ResidueSystem.Apply<CrudeOilResidue>(tileX, tileY, MathHelper.Clamp(density / TileFieldThreshold * 0.5f, 0.3f, 1f), owner: owner);
}

protected override void OnLiquidContact(ref FieldNode node, int tileX, int tileY, Tile tile)
{
    base.OnLiquidContact(ref node, tileX, tileY, tile);

    if (tile.LiquidType == LiquidID.Water)
        node.Life -= 4f;
}

protected override void OnLiquidField(int tileX, int tileY, Tile tile, float density, int owner, ChemicalPayload? payload)
{
    if (tile.LiquidType == LiquidID.Lava && ChemicalPayload.IsAuthority(owner))
        ResidueSystem.ApplyCircle<BurnedResidue>(new Vector2(tileX * 16f, tileY * 16f), 32f, origin: ResidueOrigin.Owned, owner: owner);
}
```

A `ChemicalGasField` that only wants to leave its residue can skip all of that and answer one property:

```csharp
protected override ChemicalResidue? Residue => ResidueSystem.Get<ThermalResidue>();
```

### 5. A chemical reaction that changes the ground

For every reaction of a type, anywhere:

```csharp
public sealed class SpillOnReaction : ModSystem
{
    public override void Load() => ChemicalEvents.OnReaction += Spill;

    public override void Unload() => ChemicalEvents.OnReaction -= Spill;

    private static void Spill(ChemicalReactionEvent e)
    {
        // Only the dealer's machine runs this, so it has to be Owned.
        if (e.Type == ChemicalDamageType.Caustic)
            ResidueSystem.ApplyCircle<AcidResidue>(e.Target.Bottom, 40f, origin: ResidueOrigin.Owned, owner: e.Owner);
    }
}
```

For one source only, override `OnChemicalReaction` on the field, residue or anything else that's an `IChemicalSource`. For one modifier, override `ChemicalModifier.OnReaction`.

### 6. Anything that exposes an NPC to chemistry

```csharp
// A full hit, which can roll a reaction.
ChemicalPayload.Create(ElementProfile.Thermal)?.Hit(target);

// A share of one, at most so often, which never reacts. What gas, residue and liquids use.
ChemicalPayload.Contact(npc, ElementProfile.Thermal, null, FieldNode.NoOwner, null, condition.Strength);
```

### 7. Two liquids meeting

```csharp
public override bool PreLiquidMerge(int liquidX, int liquidY, int tileX, int tileY, int otherLiquid)
{
    if (otherLiquid == LiquidID.Lava && Main.netMode != NetmodeID.MultiplayerClient)
        CrudeOilResidue.Pour(new Vector2(tileX * 16f, tileY * 16f), 48f);

    return false;
}
```

ModLiquidLib only asks one liquid's hook per contact, depending on which tile updated. If a rule has to hold whichever side it's asked from, put it in `LiquidMixingGlobalLiquid`.

## Checklist for a new interaction

1. What are the two things that meet? Find the hook in the table.
2. Can saying what something is do the job, with no new interaction at all?
3. Which machines run that hook? Find it in the table under "Who decides".
4. What's lasting, and how does it reach clients? What's only for show?
5. Can a rule or a spread bring it straight back after it's consumed?
6. Can it run away? Oil needed air and a limit on what it breaks.
7. Try it alone, then on a server with two clients. Most mistakes only show there.

## Mistakes to watch for

- **A reaction's effect only plays in single player.** Reactions only run on a server, which has no screen. Go through `ReactionEffects`.
- **It works in single player and does nothing on a client.** `ApplyCircle` is `Shared` by default, and from code only the dealer runs, no server call ever comes. Pass `Owned`.
- **Marks differ between machines near a field.** Fields simulate differently on each machine, so every lasting thing a field does needs `IsAuthority(owner)`.
- **Marks differ near a rule.** Rules must never use `Main.rand`.
- **A hook's `Apply` hasn't happened yet.** Inside a residue's hooks, applying and removing are deferred to the end of the tick. To end the mark you're in, set `instance.Life = 0`.
- **A mark that changes shouldn't look refreshed.** A mark refreshed over and over only tells clients every 45 ticks, unless its `Variant` changed. If you change what a mark is in some other way, it won't go out any sooner.
- **`BurnProfile` and `Variant` are positions.** A profile's id is where it's declared, which is fine as marks aren't saved, but don't store one.
- **Hostile projectiles hit players harder than the number you gave.** Vanilla doubles it, and more on expert and master.

## What isn't connected yet

- Coats don't react. Oiled and set alight, a body burns and doesn't blow.
- A crude pool doesn't burn off. Its rim goes up and the liquid stays. The lava merge in `OilLiquids.PreLiquidMerge` shows how to dry a pool out if you want that, though nothing would then stop a chain emptying a lake.
- Nothing pours crude yet but the wand and pools. `CrudeOilResidue.Pour` is there for a weapon, or a field as in recipe 4.
- Sunflower oil and other liquids' stains don't burn.
