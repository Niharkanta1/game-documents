# The Editor Workflow

Hollow Peaks is built with the **Ember2D editor** (the `ember2d-editor` repository). The editor makes and checks
everything that is **data**: the project, scenes and levels, maps and tilesets, prefabs, animations and their state
machines, UI layouts, input bindings, and release builds. **Code** is still yours: components, systems, scenes and
services, written in your IDE. The editor never changes Java files.

This chapter is the hub. Every other chapter has an **In the editor** part where it creates content; this one explains
the editor itself, the daily loop, and where each kind of file is made.

## 1. Who makes what

| Content | Made in | File | Chapter |
| --- | --- | --- | --- |
| The project | Workspace panel › **Create Game** | `projects/hollow-peaks/` | [JAVA_PROJECT_STRUCTURE.md](JAVA_PROJECT_STRUCTURE.md#1-creating-the-project) |
| Art, sounds, fonts | drop files on the editor; **Assets** panel | `assets/gfx/`, `sfx/`, `music/`, `fonts/` | below, §5 |
| Components (data classes) | **your IDE** | `src/main/java/...` | every chapter |
| Prefabs (player, enemies, traps, pickups) | **Prefabs** panel + Inspector | `assets/prefabs/**/*.json` | [PLAYER_DEVELOPMENT.md](PLAYER_DEVELOPMENT.md), [ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md) |
| Clip sets | **Animation** tab (**Make Clips...**) | `assets/anim/*.clips.json` | [PLAYER_DEVELOPMENT.md](PLAYER_DEVELOPMENT.md#step-2-add-the-players-sprites) |
| Animation state machines | **Animation** tab (**New Animation...**), simulator | `assets/anim/*.asm.json` | [STATE_MACHINE.md](STATE_MACHINE.md) |
| Tilesets, maps, collision flags, parallax | **Map** tab (**New Tileset from Image...**, **New Map...**) | `assets/maps/**/*.tmx`, `*.tsx` | [LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md) |
| Autotiled ground | **Autotile** tab, Map tab's **Terrain** brush | `assets/tiles/*.autotile.json` | [LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md#3-the-map-in-the-editor) |
| Levels (map + placed entities + camera) | **Scene** / **World** / **Scene View** / Inspector | `assets/scenes/levels/<level>.scene.json` | [LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md#4-a-level-is-a-scene-file) |
| Menus, HUD frame, pause panel | **UI Layout** tab | `assets/ui/*.ui.json` | [UI_ARCHITECTURE.md](UI_ARCHITECTURE.md) |
| Actions, gamepad, touch buttons | **Input** tab | `assets/input.json` | [SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md#4-input-per-screen) |
| Sound checks, crossfade test | **Audio** panel (writes nothing) | — | [AUDIO_SYSTEM.md](AUDIO_SYSTEM.md) |
| Particle effects, materials, lighting | **Particle** / **Material** tabs, Scene Settings › Lighting | `assets/fx/*.p`, `*.material.json` | [LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md#11-visual-identity-per-area-without-new-code) |
| Game tables (`areas.json`, `scoring.json`, `sounds.json`) | **your IDE** (plain JSON) | `assets/data/*.json` | the chapter of each |
| Desktop zips, APKs, bundles | **Build** panel | `projects/hollow-peaks/releases/` | [DEVELOPMENT_ROADMAP.md](DEVELOPMENT_ROADMAP.md#phase-15-optimisation-testing-and-polish) |

Tiled is still useful for three jobs the editor does not do: **object layers** (paths as polylines, object
references), **Wang sets**, and infinite maps. The Map tab's **Open in Tiled** opens the same file there.

## 2. Start the editor and create the game

From the `ember2d-editor` repository root:

```
./gradlew :tools:editor:run
```

1. **Workspace** panel: type the repository path and press **Open Repository** (next time it is under Recent
   Projects). Every game under `demos/` (marked *built-in demo*) and `projects/` (marked *generated*) is listed.
2. **Create Game:** name `hollow-peaks`, package `com.hollowpeaks`, title `Hollow Peaks`, template **blank**.
   Problems lists every invalid input at once; nothing is written until all are valid. The game goes to
   `projects/hollow-peaks/` with `core`, `desktop` and `android` modules and its lines in `settings.gradle`.
3. **Add the kits** in your IDE (`projects/hollow-peaks/core/build.gradle`), as in
   [JAVA_PROJECT_STRUCTURE.md](JAVA_PROJECT_STRUCTURE.md#1-creating-the-project).
4. **Open ECS World** beside the game. The editor runs the game's `componentSchema` task, so the Inspector knows
   your components' fields. After adding or changing a component class, press **Refresh schema** in the Inspector.

Keep a reference next to yours: **Create Game** again with template **platformer** under another name
(`platformer-ref`). It is a renamed copy of `demos/demo-platformer` that you can open, run and change. The built-in
`demo-*` games can be opened and edited too, but **they are never saved**: they are for looking around.

## 3. The editor's layout

| Place | Panels | Used for |
| --- | --- | --- |
| Left | **Workspace**, **World** (Scene / Live), **Prefabs**, **Assets** | games; the open scene's entities; prefabs; files |
| Centre | **Scene**, **Scene View**, **Map**, **Animation**, **UI Layout**, **Particle**, **Material** tabs, **Game** | what you edit; the docked running game |
| Right | **Inspector**, **System Pipeline** | the selected entity or prefab; the running game's systems |
| Bottom | **Task Output**, **Problems**, **Project Health**, **Audio**, **Build** | Gradle and game logs; errors in open files; the whole game's health |

`Ctrl+S` saves the focused document, `Ctrl+Z` / `Ctrl+Y` undo and redo in it (100 steps each). **View › Reset Layout**
puts the panels back.

## 4. The daily loop

```mermaid
flowchart LR
    C[Write a component or system in the IDE] --> R[Refresh schema]
    R --> E[Edit data in the editor: prefab, map, scene, animation]
    E --> S[Ctrl+S]
    S --> P[F5 Play, docked]
    P --> T[Tune: Ctrl+S again, the game hot-reloads]
    T --> L[F6 pause, F7 step, Live tab, System Pipeline]
    L --> E
```

1. **Code first, when the feature needs a new component.** Write the class, register it in `GameComponents`, then
   **Refresh schema**. Until then the Inspector edits that component as raw JSON.
2. **Data in the editor.** Prefab values, map tiles, entity placement, clips and transitions.
3. **Play** with `F5`. The game runs in the **Game** panel beside the Scene View (**Docked**; the toolbar button
   switches to its own **Window**). Click the picture to give it the keys; `Shift+F5` stops it.
   - **Play This Scene** (`Ctrl+F5`) starts at the open scene file: the level you are editing, without going through
     the menus ([JAVA_PROJECT_STRUCTURE.md](JAVA_PROJECT_STRUCTURE.md#hollowpeaksgame-game) shows the one line it
     needs).
4. **Tune while it runs.** Saving a prefab, map, clip set, state machine, layout or scene file reloads it in the
   running game; maps and scene files restart the level.
5. **Inspect while it runs:**
   - `F6` pauses, `F7` steps one frame, the **time ×** slider plays in slow motion;
   - **World › Live** lists the game's entities; the Inspector shows their live values (read-only). On a scene
     entity, **Apply to scene** copies the live position or values into the scene file;
   - **View › System Pipeline** lists the running systems per phase, in run order, with their entity counts and the
     time each phase took: the quickest way to check the order in
     [ARCHITECTURE.md](ARCHITECTURE.md#the-system-order);
   - inside the game window, `F1` opens the game's own dev tools (change values live), `F3` the collision view.
6. **Check:** Problems lists errors in the open documents; **Project Health** checks the whole game (missing IDs and
   regions, missing files, the component schema, build prerequisites). Keep it at 0 problems.

## 5. Assets

- **Import:** drop files or folders on the editor window, or **File › Import Assets...**, choose the target folder,
  then accept **Update the manifest**. IDs come from paths: `gfx/fern/run.png` is `tex.fern_run`,
  `sfx/jump.wav` is `sfx.jump`, `scenes/levels/meadow_1.scene.json` is `scene.levels.meadow_1`.
  **Maps and clip sets are named by the file name only** (`maps/meadow/meadow_1.tmx` is `map.meadow_1`, in a group
  `meadow_1`), so give every map file a unique name across areas.
- **Groups:** set each entry's **Group** in the Assets panel's Manifest view: `global` for characters, UI and common
  sounds; one group per area (`area_meadow`) for its tiles, music and enemies
  ([LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md#2-asset-groups-per-area)).
- **References:** select a file to see **Used by** (scenes, prefabs, maps, clip sets that use it).
- **Rename / Move...** changes the file, its manifest entry and every scene, prefab, clip set, state machine and
  material that uses the ID. **Code is not changed**: Problems lists each line in `core/src` that still names the old
  ID, to fix by hand. Keep IDs in a few constants classes so this list stays short
  ([CODING_GUIDELINES.md](CODING_GUIDELINES.md)).

## 6. On a phone

The toolbar's **Emulator** and **Phone** buttons build, install and start the game on an Android device and stream
its log into Task Output. Hot reload, pause and step and the Live tab are desktop-only. Play on a real phone from the
first playable level: touch controls, the Back button and the frame time behave differently there.

## 7. Rules that save time

- **The editor writes the format the game reads.** What the editor accepts, the game loads; *The game will refuse
  this file* means exactly that. Fix red fields before saving.
- **Built-in demos are never saved.** Create your own game to keep work.
- **IDs are strings in code.** After a rename, read Problems.
- **Entity references** (`EntityRef` fields) cannot be set in a scene file; they come from code (or a Tiled object
  reference). The guide's components find each other by name or tag instead.
- **Prefab versions:** the editor treats the highest `version` among the prefabs as current and flags older files;
  it does not write migrations ([ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md#6-configuration-without-prefab-inheritance)).
- **Keep the workspace small:** **Tasks › Clean Build Files** after a release build or when disk space runs low (stop
  the game first).
