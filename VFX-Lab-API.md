# VFX Lab

**Status: phases 0 to 4 built, phase 5 (residues) next (2026-11-02, branch `vfx-lab`).** `/vfx` retunes any shader in the mod while it draws, and `/vfx lab` goes to a realm with a room each for fields, tile conditions and shaders. There you can design a field from nothing, or open a real one, and change its look, physics and residue without touching HLSL. Export turns a design into a real field that ships with no lab code attached. See [phase 0](#phase-0-results), [phase 1](#phase-1-results), [phase 2](#phase-2-results), [phase 3](#phase-3-results) and [phase 4](#phase-4-results) results.

The lab stays inside Trelamium III for now. It may become its own mod one day, but it needs an engine underneath it: `FieldLayer`, `TileCanvas` and the rest. Anything new keeps `Core/Graphics/Vfx` (what ships with content) apart from `Content/DevTools/VfxLab` (the tool), so that stays possible.

An in-game workbench for growing shaders and VFX: stack up noise, warp, colour and physics, watch the result in the real game world, and export it as files that ship with no lab code attached.

Fields and tile residues are the first two things it makes, not the limit of what it can make. Sprites, trails, screen effects and anything else with a shader plug in the same way.

## What changed from the first plan

| First plan (`environment-lab.md`) | This design | Why |
| --- | --- | --- |
| One all-features shader while editing, a trimmed one on export | Generate the real shader from the recipe and compile it live | A compile takes about 250 ms, and an all-features shader can't grow past its fixed stages |
| Fields and residues only | Any shader host, through surface adapters | The mod already has at least nine kinds of host |
| Effects generated as C# code | Modules are a runtime library, and export writes the settings | What you preview runs the same code that ships |
| "Shaders are compiled outside the repo" | **That was wrong.** The SDK compiles every `.fx` on build | Export only has to write the file |

## Measured facts

| Question | Answer |
| --- | --- |
| How are shaders built? | `Tomat.Terraria.ModLoader.Sdk` compiles `**/*.fx` before each build with its bundled `native/fxc.exe`, then exposes them as `Assets.Shaders.X` |
| With which flags? | `/T fx_2_0 <in> /Fo <out> /D FX=1 /O3 /Op /nologo`. Using these reproduced `GasFbm`, `ResidueFilmMask`, `HighlandsBackdrop` and `HighlandsCapture` **byte for byte** |
| How long is a compile? | 238–339 ms across five runs of a full stack, including process launch |
| Do compile errors map back to stages? | Yes. A `#line 10 "Stages/Warp.stage.fxh"` directive makes `fxc` report that file and line |

Cost of a throwaway prototype with warp, three 4-octave noise layers, two ramps, flow and rim:

| Shader | Instruction slots | Texture samples per pixel | Samplers |
| --- | --- | --- | --- |
| `GasFbm` | 116 | 10 | 3 |
| Prototype full stack | 150 | 24 | 8 |
| ps_3_0 limit | 512 guaranteed | none | 16 |

It fits comfortably, but it samples about 2.4 times as many textures per pixel, and the real GPU cost turned out to be higher than that. See below.

## Phase 0 results

`tools/VfxLabHarness/Run-Harness.ps1 -Script spike` runs in a real client on a Radeon RX 580 at 1600×900. It compiles with `fxc` from inside the game, swaps the result into `LabFieldSlot`, and draws through the ordinary `FieldLayer` path.

| Passed on both backends | How it was checked |
| --- | --- |
| A swapped effect reaches the screen | Screen colour read back after each swap |
| The full stack draws correctly, including a ramp blend by node temperature | Screenshot: green to orange across the node grid |
| More than 900 swaps with no crash, one per tick while drawing | Stress batches, with the screen checked afterwards |
| A failed compile leaves the running shader alone | Same effect object before and after |
| Errors name the stage file and line | `Stages/Warp.stage.fxh(10,...)` from a `#line` directive |
| Recompiling the same source hits the cache | Same bytes back |
| A slot with no effect yet skips drawing | Nodes spawned before the first compile |

| Measured (median unless noted) | D3D11 (default here) | OpenGL |
| --- | --- | --- |
| Compile, full stack | 238 ms | 224 ms |
| Frame time while compiling (worst) | 16.7 ms (26.4) | 16.3 ms (28.6) |
| `new Effect` and swap | 0.44 ms | 0.56 ms |
| Worst frame just after a swap | 37.9 ms | 18.9 ms |
| Cache hit | 0.4 ms | 0.3 ms |
| Private memory across 900 swaps | 2017 → 2023 MB | 2882 → 2892 MB |
| GPU, solid colour | 0.018 ms | 0.015 ms |
| GPU, `GasFbm` | 0.146 ms | 0.142 ms |
| GPU, full stack | 1.286 ms | 1.337 ms |

GPU times are for one full 800×450 target with every pixel in the body of the material, the worst case for a 1600×900 window.

What this means for the design:

- **The generator approach holds.** Compiling doesn't disturb the game, and a swap costs at most about one dropped frame, because the shader is finished lazily at first draw. That's fine for a dev tool.
- **Cost is about 9 times `GasFbm`, not 2.4.** Texture count alone doesn't predict it. Likely causes are cache misses from the warp and the higher-frequency noise layers, but that isn't confirmed. At 1.3 ms it's about 8% of a 60 fps frame on this GPU, so one heavy field is fine and several full-screen ones aren't. The lab's budget readout should show GPU milliseconds as well as sample counts, using this same bench.
- **Memory looks flat.** Managed memory didn't move, and the private figure moved by less than the difference between runs.
- **Sample with `tex2Dlod` everywhere.** Plain `tex2D` left an `X4121` warning in the stack, and switching the field and attribute taps as well removed it.

Not tested yet: changing resolution or resetting the device, reloading the mod (the `Unload` path), `TileCanvas` as a host, and any other GPU.

`FieldSurface`'s comments say FNA runs on OpenGL here, but the client logs show `FNA3D Driver: D3D11` by default on this machine. Both backends work for the lab, but the comment's reasoning about lost-device events is worth rechecking.

## Phase 1 results

`tools/VfxLabHarness/Run-Harness.ps1 -Script parity` rebuilds looks as recipes through `LookRecipe`, generates their shaders, and compares them with the real `GasFbm`. `tools/VfxLabTests` covers everything that doesn't need the game.

| Check | Result |
| --- | --- |
| 20 real looks plus a stress look, off screen over a synthetic field, two frames each | **0/255 difference in every channel of every pixel**, on D3D11 and OpenGL |
| Nudge each of the look's 27 values in turn | All 27 change the picture, so the comparison can fail and every value reaches the shader |
| `IceMistField` on screen, real vs generated | Mean 0.15/255 (D3D11), 0.10/255 (OpenGL) |
| The same, real vs real as a control | Mean 0.27/255 (D3D11), 0.18/255 (OpenGL), so the generated field differs from the real one by less than the real one differs from itself |
| Unit, golden and `fxc` tests | 182 checks pass. A tampered golden file correctly fails |
| Each stage alone, and a heavy stack, through the real compiler | No errors or warnings |
| Stage files read back out of the built `.tmod` | 8 stages, 1 host |

The on-screen diff image shows only drifting clouds and a few critters, with no trace of the mist's outline. The world behind the field is what's moving, which is why the control exists.

What this does and doesn't prove:

- **Covered:** what each layer's `Look` says, drawn through `GasFbm`. The stress look exercises what the real ones may not: a surface line, heat, stretch, strong flow and few bands.
- **Not covered:** anything a layer does on top of its `Look` in its own `ApplyShaderParameters`, such as setting `WorldLight` per frame. `SubmergedLiquidField` has its own shader, so it wasn't compared.
- **Values and source are separate:** retuning any non-structural value generates identical source, so it never recompiles. This is tested.
- **Physics isn't in a recipe yet.** `LookRecipe` carries the look only. Physics arrives with modules in phase 3, and recipes already keep those sections intact when they pass through this version.

## Phase 2 results

`tools/VfxLabHarness/Run-Harness.ps1 -Script bench -ShaderSource <a copy of src/TrelamiumIII>` drives the real panels with scripted mouse input, on D3D11 and OpenGL.

| Tested through the panels | Result |
| --- | --- |
| Pick a field, drag a number, type a number | The value overrides and reaches the screen |
| A second layer on the same shader while one is retuned | Mean change 0.01/255, so nothing leaks between layers |
| Compare | Draws the authored look: 0.00/255 from before the change |
| Colour and texture popups, right-click reset, Reset, Clear | All work |
| Copy as C# | Writes `Look with { ... }` in the look's own property names |
| A tile condition, through the same inspector | Selects, retunes, copies as a film look |
| Every shader in the mod | All 49 open in the inspector |
| Save a shader file | Reloads in about 270 ms with no rebuild, and reaches the screen |
| Save a broken shader | Reports `GasFbm.fx(198,12-15): error X3004: ...`, and the last good shader keeps running |
| Fix it and save again | Reloads, and the error clears |

Unit tests are up to 198 checks, and the parity script still passes.

What the screenshots and scripted runs caught along the way:

- **Popups closed themselves:** the click that opened one also counted as a click outside it.
- **Layout scale:** inside interface layers `Main.screenWidth` is already rescaled, so the lab reads `PlayerInput.RealScreenWidth`.
- **Test clouds faded:** a cloud thinning over a minute reads as your tuning changing the look, so test clouds now hold steady until cleared.
- **Live dots lied:** they went by effect, so every condition on a shared shader lit up together. They now go by layer and condition.
- **A focused field could hold the keyboard:** if its row scrolled away or the target changed, the player stayed frozen. Fields now let go when they aren't drawn.

**Not tested: a real mouse and keyboard.** The harness supplies input one level above the hardware, so `LabInput.Read` itself, and typing through `Main.GetInputText`, have only ever been read, never run. Only hands-on use can check those, and that's also how phase 2's goal gets judged: whether you'd reach for this to tune real content.

**Known limits of the Bench:**

- **Physics:** it retunes shaders only. A field's physics are hard-coded properties until modules arrive in phase 3.
- **Layers that override their `Look`:** a layer setting uniforms after its `Look` is still overridden correctly, as overrides land last. Copy as C# then emits a `Look with` block that its own code might overwrite, so check the paste.
- **Session only:** retuned values are lost when the game closes, unless copied out first.
- **New shaders:** a shader file that didn't exist at the last build needs a rebuild before hot reload can swap it in.
- **Trail and sprite shaders:** they appear under Shaders and can be overridden, but overrides apply to every draw of that shader. That path has been opened, not exercised against a real trail on screen.

## Phase 3 results

`Run-Harness.ps1 -Script lab -ShaderSource <a copy of src/TrelamiumIII>` walks through all of it with scripted input, on D3D11 and OpenGL.

| Tested through the panels | Result |
| --- | --- |
| Enter lab, Leave lab, and the tabs moving between rooms with a fade | All work |
| New field, in an empty slot | Builds, and appears at its source |
| Emit: place a source, drag it, right-click to remove | Works, for your fields and for real ones |
| Spray and Brush | Release a field, paint a tile condition |
| Physics rows | Reach the running field at once: raising density and gravity turned a rising field into a falling one |
| Add, switch off, remove and reorder stages | Each recompiles and keeps running |
| Behaviour modules | Add and tune |
| Residue: choose any tile condition | The field leaves it on the floor where it pools |
| Undo and Redo | A drag is one step, however long it took |
| Save, Empty, Load | Loads back exactly what was saved |
| Open a real field | `MudField` comes across as a liquid, with its physics and its residue |
| Debug views: Cover, Noise, Flow, Heat | Each generates and draws |
| Pause, Step, speed, light | All work |
| Saving a stage file | Reloads the library and rebuilds what's using it |
| Going from one colour swatch to the next | The picker follows |
| Clear all | Every field, source and tile condition is gone |
| The preview plate | 43 shaders draw on it; 6 need their real host |

Unit tests are up to 272 checks, and the bench and parity scripts still pass.

What running it caught:

- **A drag corrupted a stage's default.** The inspector edited the array it was given, which for an unset value was the stage's shared default. Now it gets a copy, with a test.
- **Empty left the source running.** And a source kept stale settings after an undo. Sources now ask for their settings each time.
- **Folding the last stage hid + Add stage.** Folding now has two levels: sections, and the stages and behaviours inside them.
- **Grey on grey.** Brick walls hid a grey field, so every room now has dark, smooth walls, and a new field starts in a colour that shows.

Also changed, from hands-on feedback:

- **Grasshoppers** use the slime AI, so they were leaving gel. They're excluded by type, and a check confirms no critter with that AI leaves anything.
- **Rain** now wears the liquid residue's palette, in water's colour, with its cut lowered so one drop still shows.

**Not tested:** Emit, Spray and Brush with a real mouse, though they take the same input path as the panels you've already used. How rain looks is a judgment for your eye.

**Known limits:**

- **Residues can't be designed yet.** A field can leave any existing condition, and conditions can be retuned on the Bench, but designing a new one is phase 5.
- **Opening a real field is a copy.** Its look, physics and residue come across. What it does in its own code doesn't, like `IceMistField` freezing water or the Highlands mist following the weather, and the real field itself is untouched.
- **The Shaders room previews, it doesn't author.** The plate draws an existing shader over a test image, with the uniforms most shaders share, so many need values set by hand before they show anything useful. Designing new screen, sprite and trail shaders is phase 7.
- **Measure** times the shader over a full window on a blank field. It's a worst case for one layer, not what the frame really spends.

## Phase 4 results

`tools/VfxLabHarness/Run-ExportRoundTrip.ps1 -Copy <a copy of the repository>` builds the copy, exports from the lab into it with scripted input, rebuilds it once, and runs what came out in a second client. `exported` also ran on OpenGL. Unit tests are up to 372 checks.

| The bar: an export runs from a clean build with the lab unused | Result |
| --- | --- |
| One rebuild is enough | Yes, because the `.fxc` is written with the `.fx`, so the asset reference exists before the build generates its list. A hand-made new shader still takes two |
| The build leaves the exported `.fxc` alone | Byte for byte what the lab wrote |
| The fields load, draw and leave their residues with the lab never started | Yes, with `LabSession` and the panels checked before and after |
| Draft vs export, off screen over a synthetic field | **0/255 in every channel of every pixel**, on D3D11 and OpenGL |
| Could that comparison fail? | All 32 values of a recipe with every path switched on change the picture when nudged |
| Draft vs export, on screen through the real field path | Closer than the export is to itself |
| Physics, modules and residue | Every property of `VfxFieldSpec` compared by reflection, so a new one can't be missed |
| A draft's source compiles to the shipped shader | Same bytes, including under its real file name and with the stamp on the first line |
| A dedicated server loads a build with exports in it | Yes, with no errors. No client connected, so a field hasn't run on one |

| The review | Result |
| --- | --- |
| A first export | Five new files, nothing written until it's accepted |
| Again with nothing changed | Same, and there's nothing to accept |
| A retuned value | Only the recipe and the class change. The shader doesn't |
| A new stage | The shader changes too |
| A debug view on the slot | Doesn't reach the export |
| The class edited by hand | Called out as Edited, and the button says it overwrites |
| The hand-written half | Never touched, through every export |
| A class name the mod has, a keyword, a name differing only in capitalisation | Blocked, with nothing written |
| A folder outside the mod | Blocked. Choosing a new folder warns that the old files stay |
| Files moved by hand | Found where they went, keeping the hand-written half's namespace |
| No source folder | The same layout in the save folder, with a warning saying where |
| Your saved recipes `bloodWisp`, `Field` and `Fi`, and a lowercase plasma with a non-noise texture | Export, compile and load as fields |

What running it caught:

- **Hot reload couldn't find a shader in a folder.** It looked shaders up by file name alone, so anything under `Assets/Shaders/Vfx` was reported as new forever. No hand-written shader had ever been a folder down. It now uses the path.
- **An on-screen comparison was too weak to trust.** The world drifting behind the field outweighs subtle values, so the exact off-screen comparison and the nudges were added.
- **Fields load before conditions.** A spec built at load can't hold a condition, so `VfxFieldSpec.Residue` is a type, and it's resolved when it's needed. Drafts go the same way.
- **Textures have no business on a server.** `VfxMaterial` takes a lambda now, so an exported field requests nothing until it draws.

**Not tested: a real mouse and keyboard on the review panel.** It uses the same controls as the other panels, driven by scripted input. Nor has anyone but the harness exported yet, so whether the class reads well enough to build on is a judgment for your eye.

**Known limits:**

- **Fields only.** Other surfaces arrive with phases 5 and 7. `IVfxExporter` wasn't needed for one, so it isn't built, and it should arrive with the second.
- **No ramps to export.** Nothing makes one until phase 6, so that output doesn't exist yet.
- **Releasing is up to you.** A recipe's emitter doesn't ship, as it describes how the lab tests a field. Its numbers are written into a comment in the hand-written half, but its rate isn't, as that belongs to whatever is doing the releasing.
- **Re-exporting a live field is half live until a rebuild.** Hot reload puts a new shader straight into the running field, while its class still sets the old values. A new stage's values read as zero until then. It draws, it just won't look finished.
- **Shaders tab:** exported shaders aren't listed, as the list only takes shaders directly in `Assets/Shaders`. They're reached through their field on the Fields tab, where retuning applies to that field alone. Their recipe opens from there too.
- **Moving a field's folder in the review leaves the old files.** It warns, and they have to be deleted by hand, as two copies would be two fields.

## Architecture

```
                         ┌─────────────── dev only ───────────────┐
 Stage library (.fxh) ──>│ Recipe (.vfx.json)                     │
 Host templates (.fxh) ─>│   ├─ ShaderGenerator ─> .fx ─> fxc ─> Effect ──┐
                         │   ├─ Inspector UI (built from schemas) │       │ live swap
                         │   └─ Exporters ──> files in source tree│       v
                         └────────────────────────────────────────┘   Draft slot
                                                                          │
 ┌─────────────── ships with the mod ─────────────────┐                   │
 │ ModularField / ModularResidue                      │<──────────────────┘
 │ VfxMaterial (uniforms, textures, drivers)          │<── exported .g.cs + .fx
 │ Modules and drivers                                │
 └────────────────────────────────────────────────────┘
```

The rule behind the split is that **a draft and an export are the same class fed different data**. A draft slot reads a recipe you're editing, and an exported class holds the same values as literals. Neither has a separate preview path that can drift from what ships.

## Concepts

| Concept | What it is | Adding one takes |
| --- | --- | --- |
| **Recipe** | A saved effect: its surface, stages, modules and bindings | Using the editor |
| **Surface** | Adapter for a kind of host: its shader template, inputs, test tools and exporter | One C# class and one `.host.fxh` |
| **Stage** | One step of the shader: warp, noise, ramp, rim | One `.stage.fxh`, no C# |
| **Module** | One piece of behaviour: wind, slip, spread | One C# class, discovered automatically |
| **Driver** | A live 0..1 value: player HP, node age, heat | One C# class, or a host signal |

This keeps your existing convention that a new thing is one file and nothing else.

### Surfaces

Each surface says what its shader can read and how to preview it.

| Surface | Existing host | Inputs stages can read | Test tool |
| --- | --- | --- | --- |
| **Field** | `FieldLayer`, `GasField` | density, flow, heat, age, 2 spare channels, light | Emitter |
| **TileFilm** | `TileCanvas`, `Residue` | coverage, terrain mask, 3 data channels, light | Brush |
| **Sprite** | `SpriteShaderFlair` | uv, source rect, draw colour | Test item |
| **Trail** | `VertexTrail` | along, across, vertex colour | Moving test emitter |
| **Screen** | `ScreenFilterSystem` | scene colour, uv, distance to focus | Trigger with strength slider |
| **Menu** (end of concept) | `ModMenu`, `InkScene` | real backbuffer pixels, cursor, time since entry, mask | Full-screen preview, then the title screen |
| **Slot** (end of concept) | `FlairField`, `FieldFlair` | density, flow, age, slot bounds, UI scale | Floating test slots |
| Later | `FbmScreenRenderer`, sky backdrops, `SealField`, `Particle` | | |

Field and TileFilm come first. Sprite, Trail and Screen then prove the design is general. A surface that needs something the architecture can't express is a design bug to find early. Menu and Slot close out the concept, and the [section below](#end-of-concept-menus-and-slot-gas) lists what the earlier phases have to leave room for.

### Stages

A stage is a commented HLSL file, so writing a new one doesn't involve touching C# or the UI:

```hlsl
//@stage DomainWarp phase=Coords needs=world
//@param Amount float 0.2 range=0..2
//@param Scale float 1 range=0.05..8
//@param Drift float2 0,0 range=-1..1
//@param Pivot float 0.47 range=0..1
//@param Octaves int 2 range=1..6
//@param Noise noise Milky_2

void $Stage(inout Px px)
{
    float2 p = px.p * $Scale + $Drift * Time;
    float2 warp = float2(LabFbm($Noise, p, $Octaves), LabFbm($Noise, p + float2(0.37, 0.71), $Octaves));

    px.p += (warp - $Pivot) * $Amount;
}
```

- **Parameter types:** `float`, `float2` and `color` become uniforms. `noise` becomes a texture and a wrapping sampler. `int` is written into the source as a literal, so changing it recompiles, because an octave count is a loop and integer uniforms don't survive every shader backend.
- **Catching mistakes early:** a misspelled `$Token` or a bad directive is reported with its file and line when the library loads, instead of as a confusing error from generated source. One bad file doesn't stop the others from loading.
- **Phases:** stages run in a fixed order of phases: `Coords → Shape → Cut → Shade → Edge → Finish`. You reorder freely within a phase, which rules out most nonsense stacks without any validation code.
- **The `Px` struct:** this is the one shared pixel state, filled in by the host and passed through each stage.
- **Filtering:** `needs=` hides stages the current surface can't support. Rim needs neighbouring density, so it wouldn't be offered on a Trail.
- **Custom stages:** a `Custom` stage is just your own `.stage.fxh`. That's the escape hatch instead of a node graph, and it's how bespoke looks like frost veins get in.

### Shader generation

1. Take the surface's host template, which keeps the uniform names existing code sets (`Threshold`, `Time`, `FieldTexel`), so `ApplyScreenParameters` keeps working unchanged.
2. Instance each stage by its recipe ID, so `$Amount` becomes `warp_Amount`. Two noise stages can then coexist, and uniforms survive reordering.
3. Flatten everything into one self-contained `.fx`, with `#line` directives pointing errors back at their stage file.
4. Sample with `tex2Dlod` throughout, as `ResidueFilmMask.fx` already does. Plain `tex2D` raised `X3570` and `X4121` warnings in the prototype, and with `tex2Dlod` it compiles clean.

Exported shaders are flattened rather than `#include`-ing the library. Editing a stage later therefore can't silently change content that already shipped, and re-exporting is how you opt in.

### Editing: instant and structural changes

| Change | What happens | Delay |
| --- | --- | --- |
| Move a slider, change a colour, swap a texture | Set a uniform | Next frame |
| Add, remove or reorder a stage, or bind an input | Regenerate, hash, compile in the background, swap on the main thread | About 250 ms, instant if cached |
| Save a stage file on disk | A file watcher triggers the same rebuild | About 250 ms |

Compiled output is cached by hash in the save folder, so undo is instant. If a compile fails, the last good shader keeps running and the error appears on the offending stage.

### Colour and drivers

Any numeric setting can be bound to a value, and where the value comes from decides how it works:

```json
"Amount": 0.4
"Amount": { "driver": "PlayerSpeed", "from": 0.2, "to": 1.2, "curve": "smooth" }
"Amount": { "signal": "heat", "from": 0.2, "to": 1.2 }
```

- **Driver (CPU):** evaluated once per frame and set as a uniform, with no recompile. Examples are player HP, player speed, distance to player, time of day, biome and weather.
- **Signal (per pixel):** the generator substitutes `lerp(from, to, px.heat)` wherever the stage says `$Amount`, so any stage gains this without knowing about it. It costs a recompile when you add it.
- **Colour swaps:** ramps are stops baked to a 256×1 texture, and a `RampBlend` stage mixes two of them by any signal or driver. That covers "change colour with temperature" and also stranger triggers.

The channels are a real limit, and the UI should show them as slots to fill:

| Surface | Free channels | Note |
| --- | --- | --- |
| Field | heat, bind, variant | `ModularField` repurposes these through `EncodeNode` |
| TileFilm | 3 data channels | Tint uses all three, so a recipe chooses between tint and drivers |

Modules may only bind to drivers based on world state. Drivers tied to the local player are visual only, because nothing here is synced and gameplay built on them would differ between clients. The binding UI enforces this.

### Noise analysis

Noise textures aren't interchangeable. `FbmScreenStyle` records 4-octave medians of 0.468 for Perlin, 0.680 for `FbmNoise2` and 0.581 for `Turbulence_09`, while `GasFbm.fx` erodes around a fixed `fbm - 0.5`. Swapping textures therefore silently changes how much of a cloud survives.

When you pick a texture, the lab samples it on the CPU, stores its pivot and spread in the recipe, and the noise stage centres on those values. The same numbers power the guard rail for "the noise is drawing mist where there are no nodes".

### Modules

Physics and behaviour use the same pattern as stages, but in C#:

```csharp
public sealed class WindForce : FieldModule
{
    [Range(0f, 0.2f)] public float Pull = 0.02f;

    public override void Tick(ref FieldNode node, in FieldTick tick)
        => node.Velocity.X += (tick.Wind - node.Velocity.X) * Pull;
}
```

The inspector reads the public fields by reflection, Newtonsoft saves them, and export writes them as `new WindForce { Pull = 0.02f }`. The code that runs in the lab is the code that ships.

| Family | Starter set |
| --- | --- |
| **Field forces** | Wind, mover shove, curl noise, attract, ground splash |
| **Field state** | Temperature (cooling, ambient, heated by lava), life curve, radius curve |
| **Residue contact** | Slow, slip, debuff, damage |
| **Residue over time** | Spread, level and stage curve, emit light or dust, release a field |
| **Residue liquid** | Washed away by water, ignited by lava |

Anything beyond the catalogue goes in the hand-written half of the exported class.

### Draft slots

Types are discovered at load, so the lab registers fixed slots: `LabField0..3 : ModularField` and `LabResidue0..3 : ModularResidue`. Their virtual properties read from the live recipe. Most of this works without core changes, because `Drag`, `GravityScale`, `MaxTiles`, `Duration` and `FadeOutTicks` are read live.

The slots must be registered on every machine. A condition's index is its network ID, so gating slots behind the client-side `DeveloperConfig` would desync multiplayer. They hold nothing when unused, and a compile-time switch can remove them from release builds later.

## The Bench: work on what already exists

The Bench doesn't depend on recipes, and it's the quickest payoff:

- **Any shader:** `Effect.Parameters` lists every uniform at runtime, so all 49 existing shaders get number fields, colour pickers and texture pickers with no setup.
- **In place:** every draw of every effect goes through FNA's `EffectPass.Apply`, so one detour swaps values in just before a pass and puts them back after it. Nothing in a shader or its host knows about it, and nothing is hooked until `/vfx` first opens. You can tune `HighlandsMistField` while standing in the Highlands, with no room needed.
- **Per layer:** many layers share `GasFbm`, so `FieldLayer.CompositeToScreen` and `ResidueCanvasSource.ApplyShaderParameters` are also hooked to know whose draw is in progress. Retuning one layer leaves the others alone. The Shaders tab overrides every draw of a shader instead, which is how screen filters, trails and sprite shaders are reached.
- **Hot reload:** saving any hand-written `.fx` recompiles it and swaps it in, with no mod rebuild. Saving an `.fxh` recompiles every shader that includes it.
- **Getting values out:** "Copy as C#" produces a `Look with { ... }` block to paste back, using the look's own property names.
- **Seeing it:** Test cloud and Test patch make some near you, and a dot marks whatever is really drawing.

## Exporting

| Output | Format | Default location | Used by |
| --- | --- | --- | --- |
| **Recipe** | `.vfx.json` | `Assets/Vfx/Recipes/` | The lab. This is the source of truth |
| **Shader** | `.fx` and `.fxc` | `Assets/Shaders/Vfx/` | SDK build, then `Assets.Shaders.Vfx.X` |
| **Content class** | `Name.Vfx.g.cs` | A folder you choose, `Content/Vfx` to begin with | The game |
| **Hand-written half** | `Name.cs`, written once and never overwritten | Same folder | You |
| **Snippet** | C# on the clipboard | | Pasting into existing layers. Built in phase 2 as Copy as C# |
| **Ramps** (phase 6) | PNG | `Assets/Textures/VFX/Ramps/` | The shader |
| **Still** (later) | PNG | Save folder | Reference, gallery thumbnails |
| **Flipbook** (later) | PNG sheet | `Assets/Textures/VFX/Baked/` | Particles and sprites with no shader at all |
| **Noise tile** (later) | Tiling PNG from `FastNoiseLite` | `Assets/Textures/Noise/` | Any stage |
| **Bundle** (later) | `.vfxpack` zip of recipe, shader and textures | Save folder | Moving effects between mods, such as Substrate |

A generated file looks like this, shortened:

```csharp
// Export hash: 511E155E014393A9
// Generated by the VFX Lab from Assets/Vfx/Recipes/SapMist.vfx.json. Re-export the recipe instead of editing this file.

namespace TrelamiumIII.Content.Vfx;

internal sealed partial class SapMist : ModularField
{
    public override VfxFieldSpec Spec { get; } = new()
    {
        Kind = GasField.GasTypeID.Gas,
        Drag = 0.96f,
        Buoyancy = 0.004f,
        Material = new VfxMaterial()
            .Set("warp_Amount", 0.4f)
            .Set("noiseA_NoiseTex", static () => Assets.Textures.Noise.Milky_3.Asset),
        Modules =
        [
            new WindForce { Pull = 0.02f, Scale = 1f },
        ],
        Residue = typeof(SlimedResidue),
    };

    protected override Asset<Effect> Shader => Assets.Shaders.Vfx.SapMist.Asset;
}
```

Rules, following `BookExporter` and `StructureEditor`:

- **Pure generation:** `FieldExporter` and `ExportPlan` take the mod's facts as an `ExportCatalog` and produce strings and bytes, so they're tested without the game. `LabExport` is the part that asks the running game.
- **Pinned:** every physics value and module setting is written out, not just what was changed, so a default moving later can't change a shipped field. Re-exporting is how you opt in, as with flattened shaders.
- **Where files land:** `DeveloperConfig.SourceRoot()`, then a folder in the save directory laid out the same way. A field already exported is found wherever it's been moved, and its hand-written half decides the namespace, since two halves in two namespaces would quietly be two classes.
- **Review before writing:** every file marked New, Changed, Same, Kept, Edited or Misspelled. A hash on the first line of a generated file tells a hand edit from an older export, ignoring line endings. It's a comment, so it doesn't reach the compiled shader.
- **Same compiler flags:** the `.fxc` written by the lab matches what the next build produces.
- **Names:** a recipe's name becomes a class and an asset reference, so a keyword, a class the mod already has, or a name differing from existing files only by capitalisation stops the export. A file written through another spelling keeps its old name, which breaks the reference.
- **Same as the preview:** a module or residue this build doesn't have is left out with a warning, as the draft leaves it out too. A missing texture is an error, as it would stop the build.
- **Rebuild required:** new content classes are found at load, so an export isn't live until the next build. The draft slot keeps previewing it until then.

`buildIgnore` has `*.vfx.json`, since shipped content never reads recipes.

## End of concept: menus and slot gas

Both are built last, but each breaks an assumption the earlier phases would otherwise make, so the room for them has to be left from the start.

### ModMenu render creator

Compose a full title screen in the lab and export it as a working `ModMenu`. `IlluminantInkMenu` and `InkScene` are the model: stacked layers (`StarfieldLayer`, `NebulaLayer`, `SingularityLayer`, `InkMoteLayer`), a post chain (`InkPostChain`), and a host that adds the logo and vignette.

| Differs from other surfaces | What the creator does about it |
| --- | --- |
| A scene is many shaders, not one | A **scene recipe** lists other recipes as layers, plus a post chain |
| There's no world: `AccumulateField` returns early on `Main.gameMenu`, and `PostUpdateEverything` doesn't run | Menu layers advance from `ModMenu.Update` |
| `Main.screenWidth` is rescaled to UI space on the menu | The surface passes real backbuffer pixels, as `InkFrame` does |
| It owns more than rendering | The inspector also covers logo, vignette, button palette, music, and hiding the sun and moon |
| Render targets stay allocated | Export includes release on `OnDeselected` and on world entry, as `IlluminantInkScene` does |

`InkScene` already renders without knowing about menus, so editing can happen in-world as a full-screen preview, with "view on title screen" as the final check. Export writes `Name.Vfx.g.cs : ModMenu` and its shaders, and `IlluminantInkScene`'s layers could later be rebuilt as a parity test, as `IceMistField` is for fields.

### Slot gas physics

Real gas simulated in interface space, living in and around inventory slots. Today `ParticleFlairField` can emit from a slot, but `MetaballFlairField` supports only text and world drops, and nothing treats slots as physical.

- **Slots as terrain:** `FieldFlair` already reports each slot's rectangle every frame, and those rectangles become the collision space. Gas can pool in a slot, spill over its rim and drift into its neighbours.
- **Interaction:** the cursor pushes gas aside, and gas can follow an item picked up on the mouse. Hovering could stir it.
- **Paused play:** `FlairFieldSystem` ticks on UI updates, so this keeps running while the game is paused.
- **Scale:** nodes live in the batch's space, using the transform in `FieldEmitter`, so `Main.UIScale` is handled in one place.
- **Export:** a `FlairField` subclass and a `FieldFlair { Surfaces = Slot }`, ready for a rarity or an item.

### Room the earlier phases must leave

| Rule | Needed by | Applies from |
| --- | --- | --- |
| Modules read collision and wind through `FieldTick.Space`, never `Main.tile` directly. Tiles and slot rectangles are two implementations | Slot | Phase 3 |
| Each surface supplies the time, tick source and pixel space. Stages and modules never read `Main.timeForVisualEffects` or `Main.screenWidth` | Menu, Slot | Phase 1 |
| Drivers read a context object that may have no world or player, and then return a defined default | Menu | Phase 6 |
| Recipes can reference other recipes by name | Menu | Phase 1 |
| Draft slots aren't assumed to be `FieldLayer`s. `LiveEffect` works anywhere an `Asset<Effect>` is taken, including `MetaballFlairField.Shader` | Slot, Menu | Phase 0 |

## Recipe format

```json
{
  "format": 1,
  "name": "SapMist",
  "surface": "Field",
  "stages": [
    { "id": "warp", "type": "DomainWarp", "Amount": 0.4, "Scale": 1.2, "Noise": "Milky_2" },
    { "id": "noiseA", "type": "NoiseLayer", "Noise": "Milky_3", "Pivot": 0.47, "Strength": 0.4, "Octaves": 4 },
    { "id": "cut", "type": "Threshold", "Level": 0.22 },
    { "id": "shade", "type": "DepthShade", "Bands": 8 },
    { "id": "palette", "type": "Palette", "Body": "#6e9f46", "Core": [0.75, 0.86, 0.55] },
    { "id": "rim", "type": "Rim", "OutlineAlpha": 0 }
  ],
  "physics": { "drag": 0.96, "buoyancy": 0.004, "gravity": 0.004, "maxNodes": 400 },
  "modules": [ { "type": "WindForce", "Pull": 0.02 } ],
  "links": { "deposit": { "residue": "SapCrust", "threshold": 0.9, "interval": 5 } }
}
```

It's JSON so that recipes diff cleanly in git and can be edited by hand or by other tools. Missing parameters fall back to the stage's default, so adding a parameter doesn't break old recipes. `format` is there for changes that aren't that simple. A recipe from a newer build refuses to load rather than risk being misread.

Phase 1 reads `stages` and `layers`, the list of other recipes a scene draws. `physics`, `modules` and `links` are kept and written back untouched until the phases that use them.

## Code layout

```
src/TrelamiumIII/
  Core/Graphics/Vfx/            ships
    ModularField.cs  ModularResidue.cs  VfxMaterial.cs
    Modules/  Drivers/
  Content/DevTools/VfxLab/      dev only
    Recipes/  Generation/  Surfaces/  Export/  Bench/  UI/
  Common/Subworlds/Realms/VfxLabRealm.cs
  Common/Commands/VfxCommands.cs      /vfx
  Assets/Shaders/Lab/           Common.fxh, Hosts/*.host.fxh, Stages/*.stage.fxh
  Assets/Shaders/Vfx/           exported shaders
  Assets/Vfx/Recipes/           recipes
  Content/Vfx/                  exported fields, until you move them
```

## Changes needed in existing code

| Where | Change | Why |
| --- | --- | --- |
| `FieldLayer` | Make the stamp texture swappable | `TexturePath` is only read at load |
| `ResidueCanvasSource` | **Done:** expose `Condition` | So the Bench can tell conditions apart on a shared shader |
| `DeveloperConfig` | **Done:** `SourceRoot()`, moved from `StructureEditor` | Hot reload and export need it too |
| `GasField.FieldCell` | Add coverage-weighted temperature, exposed as a property | Heat reaching residues, without changing every `OnTileField` override |
| `FieldLayer.CompositeToScreen` | **Done:** skip drawing while the shader's value is null | A slot has no effect until its first compile |

`LiveEffect` is one stable `Asset<Effect>` whose value is replaced on each swap, using `SubmitLoadedContent` from the publicized `ReLogic`. Phase 0 confirmed this works with `FieldLayer`, which caches its asset at load, so no effect override is needed. `TileCanvas` reads its asset each frame, so it should work too, but that isn't tested yet.

`SubmitLoadedContent` disposes the old effect immediately, so swaps must happen between draws, never during one. `LiveEffect` swaps from the update tick for this reason. Separately, `FieldLayer` documents that FNA binds sampler textures on every pass without an `IsDisposed` check, so a recipe's own textures, like ramps, must outlive any effect that references them.

## The lab

The viewport is the real game world, with panels docked over it, so the simulation keeps running while you edit.

```
┌ Fields Tiles Shaders ┐                              ┌ Name         Save Load ┐
│ Search               │                              │ Undo Redo Empty Measure│
│ Your fields          │                              ├ Shader stages ─────────┤
│  A  SapMist        ● │                              │  Shape: noise  ^ v on x│
│  B  MudField         │                              │  Cut: cut      ^ v on x│
│  C  (empty)          │       the game world         │  + Add stage           │
│  D  (empty)          │   (a room, if in the lab)    ├ Behaviour ─────────────┤
│ In the game          │                              │  CurlFlow            x │
│  ApathiaField        │                              │  + Add behaviour       │
│  BloodField        ● │                              ├ Physics ───────────────┤
│  ...                 │                              ├ Residue ───────────────┤
│                      │                              ├ Release ───────────────┤
└──────────────────────┘                              └────────────────────────┘
┌ Leave lab │ Emit Spray Brush Clear all │ Pause Step 1x Bright │ View: Final │ status │ Close ┐
└───────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Opening it:** `/vfx` opens the panels in any world. `/vfx lab` or the Enter lab button goes to the realm.
- **The rooms:** sealed chambers in `VfxLabRealm`, one per tab, with the tabs moving you between them through a fade. Vanilla world updates are off, so only what's being tested moves. You can't be hurt there, though debuffs still land.
  - **Fields:** an open floor, water and lava pools, a ledge to pool under, a thin wall that shouldn't leak, and a pillar to flow around.
  - **Tiles:** a strip of every common surface, with ledges for undersides, steps and a waterline.
  - **Shaders:** a plain gallery with the preview plate.
- **Slots:** four fields you can design at once. Each is a `LabField` holding a recipe, so they can be compared side by side. Recipes come along when you move between worlds.
- **Debug views:** each view is an ordinary generated shader, with the recipe's noise and coordinates and a small `Finish` stage, so they need no special rendering path.
- **Time:** a draft's `Update` skips or repeats ticks for pause, step and speed, and `Time` is overridden after `ApplyScreenParameters`. Neither touches `FieldSystem`, and real fields keep the game's time.
- **Inspector:** draws a list of `InspectorField`s, each saying only how to read and write its value. The Bench builds them from a running effect's uniforms, and phase 3 will build them from stage and module schemas, so a new stage needs no UI work. It reuses `ColorWheelWidget` from the authoring desk.
- **Controls:** `LabGui` is immediate-mode: each call draws a control and says what happened to it this frame, so panels are rebuilt from whatever they show and can't drift out of step with it. Numbers drag sideways or click to type, Shift is finer, Ctrl is coarser, and right-click resets.
- **Undo:** recipes are plain data, so history is a stack of snapshots, plus autosave in the style of `StructureEditor`.
- **Comparing:** pin a recipe as the reference and toggle A/B, or start from an existing layer's look.

## Testing

- **Generator and exporters:** `dotnet run` in `tools/VfxLabTests`, with no game needed. Generated output is checked against a golden file, and `--update-golden` rewrites it after a deliberate change.
- **Stage library:** the same tests compile every stage on every compatible surface with `fxc` and the SDK flags. Broken stages fail there rather than in the lab.
- **Parity:** `Run-Harness.ps1 -Script parity` rebuilds every `GasFbm` look as a recipe and compares it with the original. If the stack can't reproduce a look you've already tuned, it isn't ready. It also nudges each value to prove the comparison can fail.
- **Panels:** `Run-Harness.ps1 -Script bench` clicks, drags and types through the real controls, finding them by id, and takes screenshots. Reading the screenshots has caught bugs the checks couldn't.
- **Export:** `Run-ExportRoundTrip.ps1 -Copy <a copy of the repository>` exports, rebuilds and runs the result. The copy has to be fresh, as it can't hold an earlier export. `Run-Harness.ps1 -Script exported` can run again on the same build, such as on another backend.
- **In game:** use the isolated-client approach so other sessions aren't disturbed.
- **No strobing:** harness windows are visible, so test colours stay dim and steady, and stress tests swap between things that look the same. An early version of the spike strobed full-screen red at about 30 Hz, which is a real photosensitivity hazard. The lab itself should follow the same rule, for example by easing between A/B views rather than cutting.

## Build order

| Phase | Result | Done when | Size |
| --- | --- | --- | --- |
| **0. Spike** (done) | `fxc` → `new Effect` → swap into a real `FieldLayer` | It swaps repeatedly with no crash, and the hitch is measured | Small |
| **1. Generator** (done) | Stage format, recipe, generator, compile service, tests | Generated stack matches `GasFbm` on `IceMistField` | Medium |
| **2. Bench and UI kit** (done) | `/vfx`, inspector, retune any layer, hot reload, copy as C# | You'd reach for it to tune real content | Medium |
| **3. Field lab** (built) | Lab realm and rooms, slots, stack editor, modules, emitters, debug views, save and undo | A new field is built start to finish in-game | Large |
| **4. Export** (built) | `.fx`, `.fxc`, `.g.cs`, review list. Ramps moved to phase 6, which makes them | An export runs from a clean build with the lab unused | Medium |
| **5. Residues** | TileFilm surface, draft residues, residue modules. The brush and the link from a field to an existing condition are already in | A field hits tiles and leaves a residue you designed, with its effects | Medium |
| **6. Drivers** | Signals, drivers, temperature, noise analysis UI | Colour shifts with heat and with the player | Medium |
| **7. More surfaces** | Sprite, Trail, Screen | Each works with no change to the generator | Medium |
| **8. Extras** | Flipbooks, noise tiles, bundles, rule export, reactions | Grows as needed | Open |
| **9. Menu creator** | Menu surface, scene recipes, post chain, `ModMenu` export | An exported menu is selectable and frees its targets on deselect | Large |
| **10. Slot gas** | Slot surface, metaballs in interface space, slot collision | Gas pools in a slot and spills into the next one while paused | Large |

Phases 0–2 pay off before the lab proper exists, and phase 7 is the real test of whether the design is general. Phases 9 and 10 end the concept.

## Risks and open questions

- **Frame cost:** a full stack costs about 9 times `GasFbm` on the GPU, and this is measured on one mid-range card only. Heavy recipes need the budget readout, and exported content may want a lower-quality path behind `VFXConfig`.
- **Untested paths:** resolution change, device reset, mod reload and `TileCanvas` as a host. These belong in phases 1 and 5.
- **`fxc` location:** live compiling only works where the SDK's NuGet package exists. That suits a dev tool, and the lab shows a clear message elsewhere.
- **Fluid behaviour:** this is still metaballs. Fluidity comes from drag, viscosity, advection and curl forces, not from a pressure solver.
- **Docs aren't in git:** `.gitignore` has `*.md` at line 365, so this file isn't tracked.
