<html>
<body>
<!--StartFragment--><html><head></head><body><h1>The Dialogue Box</h1>
<p><code>DialogueBox</code> (<code>DialogueBox.cs</code>, ~1,400 lines) is the presentation layer: <strong>a plane standing in perspective over whoever is speaking</strong>. It implements <code>IDialoguePresenter</code> (what the manager needs), <code>IProjectedContent</code> (what the surface renderer needs) and <code>IProjectedPanel</code> (what the projected-UI system needs).</p>
<p>It is an object <em>in the scene</em>: it anchors to an entity, grows with the text, leans toward the speaker with a tail, and, when the speaker is far away, <strong>slides to the bottom of the screen, retracts its tail and squares up flat</strong>, rather than handing over to a different widget.</p>
<blockquote>
<p>Most readers of this wiki never need to touch this file. This page is for people tuning the feel, fixing a layout bug, or writing a second presenter.</p>
</blockquote>
<hr>
<h2>The <code>IDialoguePresenter</code> seam</h2>
<p>The manager owns queueing, music, letterboxing and zoom; the box owns "how a line looks". The interface between them:</p>

Member | Meaning
-- | --
string DialogueKey | The sequence this box is playing.
bool ShouldZoom | Whether the camera pulls in for the duration.
bool ShouldBeRemoved | True once the closing animation has finished. For the box: closing && presence <= 0.
bool Completed | The box was seen through to its end (last line advanced past, or a response confirmed), as opposed to dismissed or cut off. Decides whether the conversation completes.
ChoiceData? Chosen | The response that ended the box, or null. The box only records it; opening the branch is the manager's job, so the branch inherits the conversation.
void Update() | Per-tick logic.
void DrawInGame(SpriteBatch, Vector2 bottomAnchorPosition) | Draw. A box that places itself in the world may ignore the anchor (this one does).
void Close() | Begin closing. Idempotent.


<p>They remain in the model so a future presenter (or a portrait pass) can use them.</p>
<p><a href="https://claude.ai/chat/Home">← Back to Home</a></p></body></html><!--EndFragment-->
</body>
</html># The Dialogue Box

`DialogueBox` (`DialogueBox.cs`, ~1,400 lines) is the presentation layer: **a plane standing in perspective over whoever is speaking**. It implements `IDialoguePresenter` (what the manager needs), `IProjectedContent` (what the surface renderer needs) and `IProjectedPanel` (what the projected-UI system needs).

It is an object *in the scene*: it anchors to an entity, grows with the text, leans toward the speaker with a tail, and, when the speaker is far away, **slides to the bottom of the screen, retracts its tail and squares up flat**, rather than handing over to a different widget.

> Most readers of this wiki never need to touch this file. This page is for people tuning the feel, fixing a layout bug, or writing a second presenter.

---

## The `IDialoguePresenter` seam

The manager owns queueing, music, letterboxing and zoom; the box owns "how a line looks". The interface between them:

| Member | Meaning |
|---|---|
| `string DialogueKey` | The sequence this box is playing. |
| `bool ShouldZoom` | Whether the camera pulls in for the duration. |
| `bool ShouldBeRemoved` | True once the closing animation has finished. For the box: `closing && presence <= 0`. |
| `bool Completed` | The box was **seen through to its end** (last line advanced past, or a response confirmed), as opposed to dismissed or cut off. Decides whether the conversation completes. |
| `ChoiceData? Chosen` | The response that ended the box, or `null`. The box only *records* it; **opening the branch is the manager's job**, so the branch inherits the conversation. |
| `void Update()` | Per-tick logic. |
| `void DrawInGame(SpriteBatch, Vector2 bottomAnchorPosition)` | Draw. A box that places itself in the world may ignore the anchor (this one does). |
| `void Close()` | Begin closing. Idempotent. |

A different presentation could be written against this interface without touching queueing, music, zoom or completion.

### Creating a box

```csharp
public static DialogueBox? Create(string dialogueKey, bool zoomIn, DialogueAnchor anchor,
                                  bool roots = true, bool cursorTilt = false)
```

Builds the line list with `DialogueBuilder.BuildSequence`, returns `null` if there are no lines, enqueues every line, adopts the first and registers the box with `ProjectedPanelSystem`.

---

## Per-frame flow

```mermaid
flowchart TD
    U0["Update()"] --> U1["age++"]
    U1 --> U2["UpdatePresence<br/>(open 16 frames / close 11)"]
    U2 --> U3{"menu or no line?"}
    U3 -->|"yes"| CL["Close() and return"]
    U3 -->|"no"| U4["UpdateTyping<br/>(if not closing)"]
    U4 --> U5["UpdateLayout<br/>dock · wrap · size · fit · facing · place"]
    U5 --> U6["UpdateInput<br/>(if not closing)"]
    U6 --> U7["UpdateChoiceMotion · tilt · store previous keys"]

    D0["DrawInGame()"] --> D1["HandleMouse<br/>(records intent for next Update)"]
    D1 --> D2["end SpriteBatch"]
    D2 --> D3["quad.Begin(LinearClamp)"]
    D3 --> D4["draw bubble quad"]
    D4 --> D5["draw each choice quad<br/>(only while awaitingChoice)"]
    D5 --> D6["quad.End · restart SpriteBatch"]

    B0["BuildSurfaces()<br/>called by ProjectedPanelSystem"] --> B1["ProjectedSurfaces.Build(this)<br/>bubble face + choice faces → prescale"]
```

Layout runs **before** input in `Update()`, because the mouse is tested against the panel's *projected corners*. Testing against last frame's layout would misread every click during the entrance, when the box is still swinging hundreds of pixels per frame.

---

## Text layout

`TextGlyphLayout.Build(text, font, scale, maxWidth)` breaks the **whole finished line** to width once, up front, then the typewriter *reveals into* that fixed arrangement.

Why: wrapping only what has arrived re-breaks the text on almost every keystroke, so a word that fits at the end of one frame is thrown to the next line on the following one and every glyph after it jumps. Laying out the finished line means the only thing that changes as text arrives is how much of a fixed arrangement is visible.

| Detail | Behaviour |
|---|---|
| Indices | Run **one-to-one with the source string**, spaces included, so the typewriter's character count indexes straight into `Glyphs` and affect spans keep their meaning. |
| Advance | Measured **per character and summed** (`font.MeasureString(char) × scale`), because glyphs are drawn individually and an affect can offset or recolour any of them. |
| Breaking | At a space, if the next word wouldn't fit (and the pen isn't at the line start). The breaking space gets width 0 and is never drawn. `'\n'` is a hard break. |
| Extents | `ExtentAfter(n)` is the widest line reached by the first *n* glyphs; a revealed trailing space doesn't count, so the box doesn't pad by a space width on every word pause. |
| `LinesAfter(n)` | How many rows the first *n* glyphs have reached into. |

### Choosing the wrap width

| Mode | Wrap width | Rule |
|---|---|---|
| **Hanging** (bubble) | starts at `250`, widens by `22` per step up to `360` | Narrowest width that keeps the line to **≤ 3 rows**. A wide, short box covers less of the scene than a narrow, tall one, so width is spent before height. |
| **Docked** | `540` | Wide, low box across the bottom of the screen. |

If a line still exceeds 3 rows at max width, the bubble **shrinks** by `0.07` per extra row, down to a floor of `0.72` (`density`).

Re-wrapping happens once per line, and again only if the box docks/undocks mid-line; never per frame.

### Sizing while typing

- **Hanging:** grows with the words. Width = revealed extent (clamped `48 … wrapWidth`); height = revealed rows × line height (clamped to the panel's max content height).
- **Docked:** opens at the **whole line's** size and holds it, like a text box.
- Growth is **immediate**; shrinking is **smoothed** (`lerp 0.22`). Easing growth too would leave the newest glyph outside the panel for 2–3 frames, exactly when the eye is on it.

---

## Typing and the typewriter

`UpdateTyping()` per tick:

1. If a `Pause` is holding: decrement, `voice.Interrupt()`, return.
2. If the line is complete: if it has choices, set `awaitingChoice`; return.
3. `voice.Tick()` (earn one frame of credit).
4. **Loop** while characters remain: reset the `DialogueTick`, apply every [[affect](https://claude.ai/chat/Affects-Reference)](Affects-Reference) covering the glyph's reveal phase, ask `voice.TryReveal(baseDelay, lineSpeed, affectSpeed)`; if affordable, record `revealedOn[i] = age`, `voice.Note(...)`, `charIndex++`. If an affect set `HoldFrames`, set the pause timer and stop.
5. `voice.Play(profile, Main.LocalPlayer.position)`.

It **loops** rather than revealing one character per frame because a fast line can owe more than one character on the same frame, and each is costed against its own affects (a `Slow` span mid-line only slows itself). See [[the typewriter clock](https://claude.ai/chat/Speakers-and-Voices#the-typewriter-clock)](Speakers-and-Voices#the-typewriter-clock).

`IsVoicing` (`!closing && pauseTimer <= 0 && !LineFinished`) is exposed to the NPC's talking behaviour, so the mouth moves only while characters actually arrive.

### Glyph presentation

Each glyph fades up over `GLYPH_FADE_FRAMES = 7` and drops into place from 3 texels above (`rise = (1 − fade)² × −3`). The rise is in **texels**, a whole chunky pixel of travel, not a sub-pixel slide that point-sampling would render as a jump.

`ForceComplete()` (skipping a line) **backdates** the remaining glyphs' reveal times so they arrive already part-way through their fade, staggered by position, instead of flashing in from nothing.

Affect offsets are authored in **screen pixels** and are divided by `PIXEL × density × fit` on the way in, so a shake moves the same visible distance at any panel scale.

---

## Docking

The box has two resting states and **eases between them** (`dock` 0 → 1, `lerp 0.1`, smoothstepped):

| | Hanging | Docked |
|---|---|---|
| Position | Above the speaker's head, tail pointing at them | Bottom-centre of the screen, `76 × UIScale` px above the edge |
| Rotation | Yaw/pitch/roll + idle drift + warp | Flat and still |
| Scale | Full (× `fit`, × `density`) | `0.85` |
| Tail | Visible | Retracted |
| Wrap | 250–360 | 540 |
| Choices stack | Below the bubble's lower right | **Above** the bubble (no room below) |

**When it docks** (`UpdateDock`), using the speaker `anchor.Speaker ?? requestedAnchor.Speaker`:

- speaker ≥ **6 tiles** from the player → dock; ≤ **5 tiles** → undock. Two thresholds so walking along the boundary doesn't slide the box back and forth.
- speaker **off-screen** → dock at any distance. To undock, they must be back on screen by an inset of **48 px**.
- **No NPC behind the line** (a player line, or a speaker not in the world) → keeps whatever state it had. A conversation that opens with nobody to hang off **starts docked**.

Docking is *snapped* when a line is adopted (if not yet settled), so a box opens in the right place.

## Facing (perspective handedness)

A fixed yaw only looks right from one side. Standing to the speaker's left, a panel converging away to the right reads as a plane hanging in the scene; walk past them and the same panel is turned *away* from you, which reads as a mistake.

`UpdateFacing` compares the speaker's and player's **screen-space** X (so it stays correct under cutscene zoom). Outside a **28 px deadband** it picks `facing = ±1`; `facingBlend` eases toward it (`lerp 0.12`). Everything with a handedness is multiplied by the blend, so a flip passes through zero: the panel squares up at the halfway point and carries on turning, which is the one moment a plane can change which way it faces without looking like it teleported. Idle drift is left alone (it's symmetric noise).

## Fit

`UpdateFit` shrinks a hanging bubble just enough that the **whole finished line** fits between the speaker's head and the top of the screen (minimum `0.62`). Without it, a tall box over someone near the top of the view is clamped onto the screen, pushing it down over the very speaker it points at with its tail around their knees. It measures the *finished* line (so the box doesn't shrink as each row types in), eases afterwards (the room above a speaker changes as the camera moves), and snaps the first time (so the box doesn't open full-size and then deflate). If it can't fit even at 0.62, it stops shrinking and overlaps the speaker, "since text too small to read is worse than a covered head."

---

## Entrance and placement

`Entrance` is an eased 0 → 1 with an **overshoot**: the panel arrives slightly past its rest angle and settles back. Closing uses `t²` without overshoot.

| Constant | Value | Meaning |
|---|---|---|
| `RestYaw / RestPitch / RestRoll` | 15° / −7° / −1.6° | Resting angles. |
| `EntryYaw` | −38° | Extra yaw carried on arrival, unwound as it settles. |
| `ENTRY_DEPTH` | 0.46 | How far back it starts (fraction of camera distance). |
| Entry size | 0.74 → 1 (hanging), 0.96 → 1 (docked) | |
| `FarShade` | 0.22 (bubble), 0.2 (choices) | |

Depths are **fractions of the camera distance**, not pixels, because the distance is solved from screen height; a fixed push would be half the scene at 720p and a third at 1440p. Each box gets its own hand-made wobble (`QuadWarp.Handmade(seed, 5f)`, seeded randomly per box), and a slow shallow drift on two incommensurate periods keeps the panel from reading as a sprite pinned to the screen.

---

## Response stack

When a line with choices finishes typing, up to four **slots** appear, cascading down and out from the bubble's lower right (mirrored with the facing).

| Rule | Detail |
|---|---|
| Slot size | One width for every slot (the widest label + 9 px padding each side, capped to the panel's max choice width); height = font line spacing + 3 px padding each side. Ragged buttons read as different things rather than a set of answers to the same question. |
| Panel scale | `0.82` of the bubble, so the eye reads the line first. |
| Spacing | Vertical step `1.34 ×` slot height; sideways skew `0.09 ×` slot width per slot. |
| Arrival | Staggered (`0.22` per slot) after the bubble has settled; each slides in from 60 px out and `0.3` camera-distances back. |
| Selection | The selected slot lunges forward (`hover` ease `0.28`) with a decaying `kick` impulse (`−0.055`/frame) so it *arrives* rather than merely ends up. One eased value can only glide; two give a snap. It also turns to face the reader. |
| Fitting | The column is moved **as a whole** if it overruns an edge, rather than clamping each slot (which would pile slots onto one edge exactly when there are enough to need reading as a list). |
| Docked | Stack rises **above** the bubble. |

---

## Input

Handled in `UpdateInput` / `HandleMouse`. Ignored while the chat box is open (`Main.drawingPlayerChat`); `DialogueSystem` prevents chat from opening while a box is live, which frees Enter.

| Situation | Input | Action |
|---|---|---|
| Line typing | `Enter`, dialogue keybind (`KeybindsSystem.FFDialogueKeybind`), or left-click on the bubble | `ForceComplete()`: finish the line instantly. |
| Line finished, more lines | same | Next line. |
| Line finished, last line | same | `Finish()` → conversation completes. |
| Line finished, has choices | same | Opens the choice stack (not "advance"; a press on the frame the last glyph appears can't skip an unanswered question). |
| Any non-choice line | **Right-click** on the bubble | `EndConversation()`: clears remaining lines, plays `MenuClose`, closes. **Abandons** the conversation (no completion). |
| Choices showing | `↑` / `↓` | Move selection (wraps). |
| Choices showing | `1`–`4` / numpad | Select **and confirm**. |
| Choices showing | Mouse over a slot | Select it. |
| Choices showing | Left-click / `Enter` / keybind | Confirm. |

Notes:
- Only arrows and digits drive the stack: the letter keys next to them are movement keys.
- Mouse clicks only count when the cursor is over the panel (bubble, or a slot while choices are up), tested against the panel's **projected corners** padded by `10 px`; the target is a small angled quad whose on-screen silhouette is narrower than it looks.
- While hovering the panel, `Main.LocalPlayer.mouseInterface = true`, so the click that advances a line doesn't also swing the held item.
- **Mouse is read during Draw**, as with every other interactive UI in the mod and vanilla's notifications; by the time a mod's UI *update* runs, the release latch has already been spent. The draw only **records intent**; the next `Update` acts on it, so a click never advances a line halfway through the frame that draws it.
- An **advance cue** (bobbing triangle at the bottom-right of the bubble) shows once a line finishes *and* more lines remain *and* no choices are up.

### Confirming a choice

`Confirm()` plays `MenuOpen`, clears `awaitingChoice`, runs `choice.OnSelected`, then `Finish(choice)`, which sets `Completed = true`, records `Chosen`, and closes. The **branch is opened by the manager**, not the box, in the conversation's own style, anchor and music. (Otherwise a branch would answer a bubble over the speaker's head with a panel along the bottom of the screen, in silence.)

---

## Rendering pipeline

The bubble is drawn into an **off-screen face**, then sampled onto a perspective quad.

```mermaid
flowchart LR
    A["PanelStyle.DrawBubble<br/>+ name tab + glyphs + cue"] --> B["bubble RT<br/>(SURFACE_WIDTH × SURFACE_HEIGHT)"]
    B --> C["Prescale ×2<br/>point-sampled, opaque"]
    C --> D["bubbleScaled RT"]
    D --> E["ProjectedQuad.Draw<br/>LinearClamp, QuadPlacement"]
    F["PanelStyle.DrawChoice × n"] --> G["choices RT<br/>(CHOICE_SURFACE_WIDTH × CHOICE_PITCH × 4)"]
    G --> H["Prescale ×2"] --> I["choicesScaled RT"] --> E
```

Design decisions documented in `ProjectedSurfaces`:

- **Two surfaces, sized once for the largest box this style allows**, then sampled by sub-rectangle. One surface per box, resized as the text grows, would reallocate a render target several times a second while a line types.
- **Prescale by `PRESCALE = 2`** before the quad samples *linearly*. Point-sampling a perspective quad gives texels uneven widths (one column two screen pixels wide, the next one), which reads as harsh and shimmers as the panel drifts. Blowing each texel up into a solid block first and then filtering means only the *seams* between blocks blend, so chunky pixels survive with soft edges.
- Only the **used region** is copied, so a one-line box costs a one-line copy. The copy uses an **opaque** blend because the source holds finished premultiplied pixels; blending them again over a cleared target would darken every partly transparent edge.
- Targets are created and disposed through `Main.QueueMainThreadAction`. Dispose snapshots the targets into locals first, so the queued action disposes what the fields held *then*, not later.
- `Build` is called **with no sprite batch open**, from a point in the frame where render targets may be swapped (driven by `ProjectedPanelSystem`).
- `MAX_CHOICES = 4`.

### Drawing glyphs

`DrawGlyphs` draws per glyph (each is at a different point in its own fade, and the affect system can move or recolour any). Whitespace and `'\n'` are skipped. Position = content origin + `(glyph.X, line × lineHeight)` + affect offset (÷ scale) + rise.

### Font rule

Text is drawn at `TEXT_SCALE = 1` and **never below**: the atlas is antialiased, minifying samples rows out of strokes, and the magnification that follows can't restore dropped detail. Size and resolution are separate dials: on-screen size is atlas height × `PanelStyle.PIXEL`; what can be *read* is the atlas height alone. For bigger text, pick a bigger face and a smaller `PIXEL`.

---

## Tuning constants

All in `DialogueBox.cs` unless noted.

| Constant | Value | Role |
|---|---:|---|
| `OPEN_FRAMES` | 16 | Frames to open. |
| `CLOSE_FRAMES` | 11 | Frames to close. |
| `GLYPH_FADE_FRAMES` | 7 | Per-glyph fade-in. |
| `TEXT_WIDTH` | 250 | Starting wrap width (texels). |
| `MAX_TEXT_WIDTH` | 360 | Widest a hanging line may stretch. Must fit in `PanelStyle.SURFACE_WIDTH` with padding/border/ghost. |
| `WIDTH_STEP` | 22 | Wrap-width growth step. |
| `DOCKED_TEXT_WIDTH` | 540 | Docked wrap width. |
| `COMPACT_LINES` | 3 | Rows allowed before widening. |
| `DENSITY_STEP` | 0.07 | Shrink per extra row. |
| `MIN_DENSITY` | 0.72 | Floor for density. |
| `MIN_FIT` | 0.62 | Smallest the bubble shrinks to fit under the screen top. |
| `MIN_TEXT_WIDTH` | 48 | Narrowest a box can be. |
| `TEXT_SCALE` / `NAME_SCALE` / `CHOICE_SCALE` | 1 | Font scales (never below 1). |
| `CHOICE_STEP` | 1.34 | Vertical step between slots (× slot height). |
| `CHOICE_SKEW` | 0.09 | Sideways drift per slot (× slot width). |
| `CHOICE_PANEL_SCALE` | 0.82 | Slot size relative to bubble. |
| `CHOICE_PAD_X / CHOICE_PAD_Y` | 9 / 3 | Slot padding (texels). |
| `HIT_PADDING` | 10 | Click tolerance (screen px). |
| `ANCHOR_GAP` | 34 | Gap between tail point and speaker's head (screen px). |
| `DOCK_TILES` / `UNDOCK_TILES` | 6 / 5 | Hysteresis distances. |
| `UNDOCK_INSET` | 48 | On-screen margin needed to undock (px). |
| `DOCK_MARGIN` | 76 | Gap from the screen bottom when docked (UI px). |
| `DOCK_SCALE` | 0.85 | Docked size relative to hanging. |
| `DOCK_DROP` | 36 | Px the docked box drops through on open/close. |
| `ENTRY_DEPTH` | 0.46 | Entry depth (fraction of camera distance). |
| `CHOICE_LIFT` | 0.04 | Selected slot's forward step. |
| `CHOICE_ENTRY_DEPTH` | 0.3 | Slot arrival depth. |
| `CHOICE_STEP_DEPTH` | 0.016 | Per-slot depth stagger. |
| `ProjectedSurfaces.MAX_CHOICES` | 4 | Slots drawn. |
| `ProjectedSurfaces.PRESCALE` | 2 | Texel-block upscale before linear sampling. |
| `DialogueManager.ZOOM_LEVEL` / `ZOOM_TIME` | 1.55 / 80 | Cutscene zoom. |
| `SpeechVoice.SPEED` / `MAX_CREDIT` | 1.3 / 2 | Global typing speed / credit bank. |

---

## Not (currently) drawn

The data model carries several presentation fields that **this box does not consume**:

| Field | Where it's set | Status |
|---|---|---|
| `emote` (`DialogueData.Emote`) | `.Line(emote: N)` | Carried through; never read by the box. |
| `ISpeakerProfile.Portrait` / `FrameCount` | `SpeakerRegistry` | Registered; the box draws no portrait. |
| `DialogueData.TextColor` / `BackgroundColor` | `DialogueBuilder.BuildLine` | Set (`White`, `speakerColor × 0.5`); never read. The box uses `PanelStyle.Text` and the speaker colour × 0.55 for the ghost outline. |
| `DialogueRenderContext.Scale` / `DialogueScale` | | Ignored (documented as unimplemented). |

They remain in the model so a future presenter (or a portrait pass) can use them.