# Cutscene System Wiki

Welcome to the documentation for the **TrelamiumIII Cutscene System**, a self-contained cinematic framework for [tModLoader](https://github.com/tModLoader/tModLoader) (Terraria) mods. It provides a base class for authoring timed cutscenes, plus the camera, letterbox, zoom, fade, skip and input-lock tooling those cutscenes need. A full worked example, the **Eye of Cthulhu Wake**, is included.

> **Namespaces**
> `TrelamiumIII.Core.Graphics.Cinematics` (core, letterbox, input)
> `TrelamiumIII.Core.Graphics.Cinematics.Camera` (camera, zoom)
> `TrelamiumIII.Content.EyeOfCthulhu` (example cutscene, VFX)

---

## What it does

| Feature | Provided by |
|---|---|
| Author a cutscene by subclassing one abstract class | [`Cutscene`](Cutscene-Base-Class) |
| Play / stop cutscenes, hide HUD, draw cutscene overlay | [`CutsceneSystem`](Cutscene-System) |
| Pan, move, path, lock and shake the camera | [`CameraSystem`](Camera-System) |
| Eased zoom animation | [`ZoomHandler`](Cutscene-Zoom-Handler) |
| Animated cinematic black bars | [`Letterbox`](Cutscene-Letterbox) |
| Lock player controls, hide player, disable fall damage | [`CutsceneInputPlayer`](Cutscene-Player-Control) |
| Hold-to-skip with fade-out | [`Cutscene`](Cutscene-Base-Class#skipping) |
| Reference implementation with custom VFX | [Eye of Cthulhu Wake](Cutscene-Example) |

## Where to start

1. **[Getting Started](Cutscene-Getting-Started)**: dependencies, and your first cutscene in about 30 lines.
2. **[Architecture](Cutscene-Architecture)**: how the pieces fit together and the frame lifecycle.
3. **[Recipes](Cutscene-Recipes)**: copy-paste snippets for common cinematic tasks.
4. **[Known Issues & Gotchas](Cutscene-Known-Issues)**: read this before shipping.

## Page index

**Guides**
- [Getting Started](Cutscene-Getting-Started)
- [Architecture](Cutscene-Architecture)
- [Recipes](Cutscene-Recipes)

**Reference**
- [Cutscene Base Class](Cutscene-Base-Class)
- [Cutscene System](Cutscene-System)
- [Camera System](Camera-System)
- [Zoom Handler](Cutscene-Zoom-Handler)
- [Letterbox](Cutscene-Letterbox)
- [Player Control](Cutscene-Player-Control)
- [External Dependencies](Cutscene-External-Dependencies)

**Case study**
- [Eye of Cthulhu Wake (example cutscene)](Cutscene-Example)
- [Gore & Ink VFX](Cutscene-VFX)

**Support**
- [Known Issues & Gotchas](Cutscene-Known-Issues)
- [File Map](Cutscene-File-Map)
