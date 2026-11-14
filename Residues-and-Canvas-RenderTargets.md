# Residues

A residue is a state laid over terrain: slime, mud, frost, magma, a liquid stain, a chemical stain. Each one decides how it looks, how long it lasts, and what happens to whatever touches it. Code lives in `src/TrelamiumIII/Core/Residues`.

Residues are discovered automatically. A new one is one file with a parameterless constructor, and nothing needs registering.

## Making one

Choose the base class by how much drawing you want to do yourself.

| Base | Use it for | You write |
| --- | --- | --- |
| `FilmResidue` | A coat drawn with `ResidueFilmMask.fx`: slime, mud, stains | A `FilmLook`, a duration, contact rules |
| `ChemicalResidue` | A residue left by a chemical weapon's gas | The `ChemicalDamageType`; the palette comes from `ElementProfile` |
| `Residue` | Anything that needs its own shader (frost, burns, acid) or draws nothing | `RenderMode`, `Shader`, `EncodeCanvas`, `ApplyShaderParameters` |

A minimal film:

```csharp
public sealed class SapCondition : FilmResidue
{
    protected override FilmLook Look { get; } = new()
    {
        ShadowColor = new Vector3(0.35f, 0.2f, 0.05f),
        BodyColor = new Vector3(0.7f, 0.45f, 0.1f),
        CoreColor = new Vector3(0.9f, 0.7f, 0.25f),
        OutlineColor = new Vector3(0.25f, 0.12f, 0.03f),
        HighlightColor = new Vector3(1f, 0.9f, 0.6f),
        HighlightAlpha = 0.6f,
        SurfaceLip = 2f,
    };

    public override float Duration => 12f * 60f;

    public override void OnPlayerContact(ref ResidueInstance instance, Player player)
    {
        if (FirstContact(player))
            player.velocity.X *= MathHelper.Lerp(1f, 0.9f, instance.Strength);
    }
}
```

Points to remember:

- **Contact hooks run once per marked tile under the hitbox.** Put anything that should happen once per entity per tick behind `FirstContact(entity)`.
- **Per-tile state lives on `ResidueInstance`**, never on the residue: `Level` is a continuous value such as heat, `Stage` holds bands of it, `Variant` selects a profile, and `Tint` holds a colour. The residue is a single shared instance.
- **To end a tile from inside a hook, set `instance.Life = 0`.** Applying and removing residues from inside a hook is deferred to the end of the tick.

## Colour per tile

Set `TintStrength = 1` on the look, then pass a `tint` when applying. The shader re-dyes the whole palette by the ratio of the tile's tint to `BodyColor`:

- Untinted tiles draw exactly as authored.
- With a coloured body (slime's blue), a tint shifts the palette away from that colour.
- With a grey body (`LiquidResidue`), the tint supplies all of the colour.

To compute the colour from something other than `Tint`, override `EncodeCanvas` and call `Encode(in instance, coverage, color)`. `MagmaResidue` does this to cool each tile from its body colour to crust.

## Applying one

```csharp
ResidueSystem.Apply<SlimedResidue>(i, j, intensity: 0.8f, tint: Color.Lime);
ResidueSystem.ApplyCircle<SlimedResidue>(center, radius: 32f, tint: npc.color);
```

Both take an `origin` that says where the call comes from, which decides who is in charge of the mark. `Apply` defaults to `Owned` and `ApplyCircle` to `Shared`, because an area is usually laid by something every machine simulates, such as a projectile bursting or an NPC landing. See [Multiplayer](#multiplayer).

## Sources

- **Weapons and projectiles:** call `Apply` or `ApplyCircle` directly. Gas fields deposit their residue through `ChemicalGasField.Residue`, and only the machine that owns the release lays it.
- **NPCs:** register an `NPCTrail` in `NPCTrails`, by NPC type or by AI style:

  ```csharp
  NPCTrails.Register(NPCID.LavaSlime, NPCTrail.Of<MagmaResidue>() with { DeathIntensity = 1f });
  ```

  The NPC then marks the ground when it lands hard and when it dies. A `Tint` function lets the mark take the NPC's colour.

- **The world itself:** subclass `ResidueRule`. `IsActive(player)` says when the rule runs; `Visit(i, j, tile)` decides per tile. Rules sweep the area around each player and are `Local`, so they must decide from world state and `Hash(i, j)`, never from `Main.rand`. To make a mark look permanent, keep it topped up with `Maintain<T>` while it is in view. The built-in rules are in `Rules/EnvironmentRules.cs`:

  | Rule | What it lays |
  | --- | --- |
  | `BlizzardRule` | Frost on sky-exposed surfaces during a blizzard, except on snow |
  | `LiquidContactRule` | A stain wherever liquid touches terrain, or `CrudeOilResidue` where that liquid is crude or pitch |
  | `RainRule` | Damp on sky-exposed surfaces while it rains, on a server only |

- **Rain:** on a client, `DampResidue` is laid by vanilla's rain particles as they land. A server has no particles, so `RainRule` wets sky-exposed ground from the weather at the same measured rate, about 0.09 drops per tile per tick at full rain. All of it is `Local`, so each machine's damp differs, which only matters for looks: reactions run on the server, against its own.

## Reactions

Two marks on the same tile can react. Reactions are written against elements rather than residue types, so a new kind of frost or fire reacts like the others by saying what it is. Code lives in `Residues/Reactions`.

For how reactions connect to liquids, fields and chemistry, with crude oil as a worked example, see [reactions.md](reactions.md).

| Element | Carried by |
| --- | --- |
| `Flammable` | `SlimedResidue` |
| `Heat` | `BurnedResidue`, `MagmaResidue`, `ThermalResidue` |
| `Water` | `LiquidResidue` left by water, and `DampResidue` once it is soaked through |
| `Cold` | `FrostResidue`, `CryonicResidue` |
| `Corrosive` | `AcidResidue`, `CausticResidue` (no reactions yet) |
| `Volatile` | `CrudeOilResidue` |

| Reaction | Elements | What happens |
| --- | --- | --- |
| `Combustion` | `Flammable` + `Heat` | The gel is spent and the tile burns as `BurnProfile.Combustion`, which runs along neighbouring gel. When it burns out it breaks the tile, if an explosion could. |
| `Detonation` | `Volatile` + `Heat` | The oil is spent and the tile burns as `BurnProfile.Fuse`. `Fuses` runs the flame along any exposed oil next to it, then the tile blows: it breaks unless the oil seeped from a pool, and `ResidueBlast` hurts what's near. |
| `Quench` | `Water` + `Heat` | The stronger one wins. Winning water puts the fire out and partly boils off. Losing water boils away and takes some of the fire with it. |
| `Melt` | `Cold` + `Heat` | The frost becomes real water and leaves the tile soaked. `Quench` then settles that water against the fire. |

### Order

Every mark gets an `Arrival` stamp from one counter shared by all residues, and a re-application keeps it. Sorting a tile's marks by arrival gives its stack, and index 0 is the tile's parent.

- Pairs are tried oldest first, so what was there first decides what happens first.
- In a contest (`FirstWins`), the parent's potency counts for 25% more, and it holds a tie. A soaked tile is harder to light than a burning one is to soak.
- A mark that replaces another as the same stuff in a new form takes over its place with `ResidueSystem.TakePlace`. Meltwater is as old as the frost it was.

### Adding one

A residue takes part by overriding up to three members:

```csharp
public override ResidueElement ElementsOf(in ResidueInstance instance) => ResidueElement.Cold;

// How much of it is here, 0..1. Defaults to Strength; fire and magma use their heat. A mark at zero sits reactions out.
public override float PotencyOf(in ResidueInstance instance) => instance.Level;

// A reaction took this share of what's left. Defaults to shortening its life; magma loses heat and keeps its crust.
public override void Diminish(ref ResidueInstance instance, float share) => instance.Level *= 1f - share;
```

A reaction is one class, discovered automatically:

```csharp
public sealed class Dilution : ResidueReaction
{
    public override ResidueElement First => ResidueElement.Water;

    public override ResidueElement Second => ResidueElement.Corrosive;

    public override bool React(in ReactionPair pair)
    {
        if (!FirstWins(in pair))
            return false;

        Weaken(in pair, pair.Second, 0.5f);

        return true;
    }
}
```

Return `true` if anything changed. Return `false` for "not yet", usually a threshold not met, and the tile is looked at again every 12 ticks for as long as both marks last. Tiles with no pair waiting cost nothing, because reactions are driven by marks arriving rather than by a sweep.

Only a server or a single player runs reactions, and whatever they lay, spend or weaken goes out to clients from there. A reaction can change the world directly as long as it syncs that itself, as `Residue.TryDestroyTile` does.

## Testing

The **Residue Wand** (dev tool) paints the selected residue at the cursor:

- **Right-click** cycles through every registered residue.
- **Shift + click** paints with a random tint.

To try a reaction, paint one residue and then another over it, and swap the order to see the parent's edge. The wand's `LiquidResidue` counts as water.

## Budgets

Each residue has a `MaxTiles` ceiling. When it is exceeded, the oldest marks are dropped first. Rules only lay marks near players, so the budget only needs to cover a screen or two of tiles, not the whole world.

## Multiplayer

Marks have stats and collision and affect anything that touches them, so a server is in charge of them. It runs their reactions and spreading, and clients take its word for what's on the ground. Every machine still ticks the marks it has, which keeps them moving between packets, but only a server decides what's new or gone.

Each call to lay a mark says where it comes from with a `ResidueOrigin`:

| Origin | Use it for | What happens |
| --- | --- | --- |
| `Owned` | What only this machine knows: a wand, a hit only its owner's client runs, gas whose owner decides where it pools | A client lays it at once and tells the server, which takes it from there. Its `Payload` stays on that client |
| `Shared` | What every machine runs: a projectile landing, an NPC's AI, a reaction | Only a server's call counts. A client's call does nothing, and it hears the result |
| `Local` | A rule deciding from world state, or a particle that only exists on one client | Each machine lays its own and nothing is sent |

If you're unsure, ask whether a dedicated server runs that code. If it does, it's `Shared`.

Gas simulates on every machine, a little differently on each, so `ChemicalResidue.Linger` only lays anything on the machine that owns the release: `ChemicalPayload.IsAuthority(owner)`, the same one that deals its damage. Any other field that leaves residue needs the same check.

Changes go out in one batch per residue at the end of the tick, and a mark refreshed over and over only says so every 45 ticks, unless it has changed kind. A client entering a world asks for what's already on the ground.

Each machine only runs contacts for its own player, because debuffs and movement on a player are its client's to decide. NPCs run contacts everywhere. `Residue.ContactDebuff` keeps that from being a packet per tile per tick, so use it rather than `npc.AddBuff` in a contact hook.

Rain puts fires out in multiplayer through `RainRule`, which gives the server its own wet ground. See Sources.

## On bodies

Players and NPCs wear residues too. A coat is one residue on one body, drawn by `BodyCanvas` with the shader that residue uses on the ground. Code lives in `Core/Residues/Bodies`.

To try one:

- `/coat thermal` shows it on you and every NPC within 40 tiles for ten seconds. The Types are `thermal`, `cryonic`, `caustic`, `necrotic` and `solute`. Add a number from 0 to 1 for how much of the body it covers.
- `/coat thermal mouse` splashes it on whoever's under the cursor, where the cursor is.

Both only draw, and deal nothing.

### What puts a coat on

| Source | Where it starts | How much of the body it can reach |
| --- | --- | --- |
| Touching a mark on the ground | Where it touched | The residue's own `Reach` |
| A hit from a chemical payload | Where it landed | Its affliction's |
| A debuff registered with `BodyResidues.RegisterDebuff` | The feet if it can climb, or the top if it only runs down | 0.5 |
| An affliction | The same, or where a hit put it | 0.4, climbing to 1 with its concentration |
| A cling | The same, or where a hit put it | 1 |

Fields are their own system and only share the Type's palette.

### Which canvas a Type uses

`BodyResidues.Of` holds the table. A Type with no entry shows nothing.

| Type | Residue | Registered debuffs |
| --- | --- | --- |
| Thermal | `BurnedResidue` | On Fire, Hellfire, Burning |
| Cryonic | `CryonicResidue` | Frostburn, Frostbite, Chilled, Frozen |
| Caustic | `AcidResidue` | Poisoned, Venom, acid, nitric acid |
| Necrotic | `NecroticResidue` | Bleeding |
| Solute | `SlimedResidue` | Slimed |

Vanilla's dust for these debuffs is hidden, because it's heavy enough to bury the coat.

### How a coat moves

Each coat has a `BodyGrid`, 8 by 10 cells stretched over the body. It belongs to the body, so a coat stays on the same side as the body turns.

Sources are where it actually landed. Every other cell reaches for what its neighbours have, less a step for the distance, so a coat is strongest where it started and thins out at its leading edge. That thinning is what makes fire solid at its heart and break into tongues at the tips. Covering more of the body means a smaller step, so it spreads further.

Sources wear away and run off unless a debuff or affliction is holding them up.

`BodyFlow` says how a residue does all this:

| Field | Meaning |
| --- | --- |
| `Rise`, `Fall`, `Creep` | How fast it spreads up, down and sideways. The slower a way is, the shorter it goes. Zero never goes that way |
| `Sag` | How much of the source really moves down each tick. What reaches the bottom row drips off |
| `Decay` | The share of the source that wears away per tick when nothing is holding it up |
| `Reach` | How much of the body it spreads over by itself |

### What comes off a coat

`BodyShed` gives a residue nodes that come off the coat: tongues of fire, drops of gel, flakes of frost. They live in the body's slot, relative to its middle, and go when they reach its edge.

Each is stamped into the coat's canvas with the same soft kernel as a cell, and opens a square in its mask, so it runs together with the coat and is drawn by the same shader. That's what makes something large look engulfed rather than painted. They're random and purely for show, so each machine has its own, and they don't lay anything on the ground.

### How a body stands in for the ground

| On the ground | On a body |
| --- | --- |
| The terrain mask | The body's silhouette, drawn into a shared atlas each frame |
| A tile | A cell of its grid |
| World pixels | Body space: pixels from the top-left of the slot, offset per body |
| The solid tile pass | Straight after the body's own draw |

A body is captured one of three ways. A player goes through the player renderer, and so does any NPC with a `TerrarianModel`, through `TerrarianModel.DrawInto`. Anything else goes through vanilla's `DrawNPCDirect`, which means a modded `PreDraw` runs twice a frame while that NPC is coated, so it mustn't change state.

### Giving a residue a body look

The ground's look values don't suit something three tiles tall. A residue overrides these as it needs to:

| Member | What it's for |
| --- | --- |
| `BodyFlow` | How it moves over a body |
| `BodyShed` | What comes off it |
| `BodyPickup` | What rubs off a mark onto a body touching it, which need not be the same residue: magma sets you alight |
| `ApplyBodyParameters` | The look on a body. Call `ApplyShaderParameters`, then override what needs it. Scale noise by `BodyDetail(height)` so a boss gets broader detail rather than static |
| `EncodeBody` | One cell's sample, from how much of it the cell has |
| `BodyReach` | Where the mask is copied, so the coat stands proud of the outline |
| `UpdateBody` | Light and particles, every tick it's on |
