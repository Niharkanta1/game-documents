# Building a Complete Platformer with Ember2D

A long-term learning and development reference for building a full 2D platformer on Ember2D, and for learning
Entity Component System (ECS) design through a real project.

The running example is **Hollow Peaks**, an imagined game with the scope you described:

| Content | Planned |
| --- | --- |
| Areas (each with its own tileset, music, mood) | 6 (Meadow, Caverns, Sunken Ruins, Frost Peaks, Ember Forge, Sky Citadel) |
| Playable characters | 2 (Fern the frog: dash; Juno the mask dude: double jump and wall jump) |
| Enemies | 18 types built from about 10 reusable behaviour components |
| Traps and hazards | 12 types built from about 6 reusable components |
| Collectibles | coins, gems, hearts, power-ups, keys, secrets |
| Bosses | one per area, each with phases |

Nothing in this guide is required to be built this way. It shows one coherent, practical architecture that uses
what Ember2D already provides and adds only what a platformer needs on top.

**The editor workflow.** The game is made with the **Ember2D editor** (`ember2d-editor`): the editor creates the
project and every data file (prefabs, maps, level scene files, animations and their state machines, UI layouts,
input bindings), plays the game docked with hot reload, pause, step and live values, and builds the releases. Java
(components, systems, scenes) is written in your IDE; the editor never changes code. Each chapter says, step by step,
what to do **in the editor** and what to write **in your game code**, with the code snippets. Start with
[EDITOR_WORKFLOW.md](EDITOR_WORKFLOW.md).

## How to read this guide

Read the first five documents in order. After that, follow the [development roadmap](DEVELOPMENT_ROADMAP.md), which
points to the right chapter for each phase.

| # | Document | What you learn |
| --- | --- | --- |
| 0 | [EDITOR_WORKFLOW.md](EDITOR_WORKFLOW.md) | The Ember2D editor: creating the game, the panels, the daily loop, which editor tab makes which file |
| 1 | [ECS_FUNDAMENTALS.md](ECS_FUNDAMENTALS.md) | Entities, components, systems, phases and events, explained with Ember2D's real API |
| 2 | [ARCHITECTURE.md](ARCHITECTURE.md) | The whole game at a glance: layers, modules, data flow, the frame |
| 3 | [JAVA_PROJECT_STRUCTURE.md](JAVA_PROJECT_STRUCTURE.md) | Packages, folders, every class of the game and where it lives |
| 4 | [CODING_GUIDELINES.md](CODING_GUIDELINES.md) | Naming, responsibilities, sizes, allocation rules |
| 5 | [PLAYER_DEVELOPMENT.md](PLAYER_DEVELOPMENT.md) | The player from an empty entity to a finished, hurtable, dashing character |
| 6 | [STATE_MACHINE.md](STATE_MACHINE.md) | Player and enemy states: gameplay state vs animation state |
| 7 | [COLLISION_AND_COMBAT.md](COLLISION_AND_COMBAT.md) | Terrain, triggers, layers and masks, teams, hitboxes, stomps, knockback, death |
| 8 | [ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md) | 18 enemies from reusable behaviour components |
| 9 | [BOSS_SYSTEM.md](BOSS_SYSTEM.md) | Phases, attack patterns, health bars, victory sequences |
| 10 | [TRAP_AND_HAZARD_SYSTEM.md](TRAP_AND_HAZARD_SYSTEM.md) | Spikes, blades, crumbling platforms, timed and triggered traps |
| 11 | [COLLECTIBLES_AND_SCORING.md](COLLECTIBLES_AND_SCORING.md) | Pickups, keys, secrets, combos, saving progress |
| 12 | [LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md) | Maps in the editor's Map tab, a level as a scene file, layers, parallax, checkpoints, areas |
| 13 | [SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md) | Scenes, transitions, pause, game over, asset groups |
| 14 | [UI_ARCHITECTURE.md](UI_ARCHITECTURE.md) | Pixel-art UI with Scene2D, nine-patches, HUD, boss bar, layouts from the editor |
| 15 | [AUDIO_SYSTEM.md](AUDIO_SYSTEM.md) | Sounds from events, music, ambience, variations, volumes |
| 16 | [DEVELOPMENT_ROADMAP.md](DEVELOPMENT_ROADMAP.md) | 15 phases with objectives, classes, editor steps and checklists; releasing from the Build panel |
| 17 | [TESTING_GUIDELINES.md](TESTING_GUIDELINES.md) | Headless system tests, scenario tests, manual checklists |

## Conventions used in every document

**Who owns a class.** Every type is marked the first time it appears in a section:

- **[Ember2D]** exists in the engine or a kit today. The module is given: `ember-core`, `kit-platformer`,
  `kit-common`, `kit-ai`, `kit-bullets`. These are real APIs; the guide never invents engine methods.
- **[game]** is code *you* write in your game project. Its name, fields and size are a recommendation.
- **[libGDX]** is plain libGDX (Ember2D exposes libGDX types on purpose, for example `Vector2`, `Rectangle`,
  `IntArray`, `NinePatch`).

**In the editor / In your game code.** Steps marked *In the editor* name the panel, tab or menu (**Prefabs** ›
**New...**). JSON shown next to them is what the editor saves: read it to check your work, or write it by hand if you
prefer. Steps marked *In your IDE* or *In your game code* are Java.

**Package names** are written short in prose: `ember.ecs` means `dev.ember2d.ecs`, `kit.common` means
`dev.ember2d.kit.common`. Code examples use full imports where it matters.

**Units.** Positions and sizes are world units. With the default 16 pixels per unit, a 16 px tile is 1 unit.
Times are seconds unless a field says ticks (fixed steps, 60 per second by default).

## What Ember2D already gives a platformer

This guide was written after reading the engine's source. A summary of what you do **not** have to build:

| Need | Ember2D provides |
| --- | --- |
| Game loop, fixed step, interpolation, pause, time scale | `ember-core` (`EmberGame`, `Time`, `Phase`) |
| Entities, components, systems, families, events | `ember.ecs`, `ember.event` |
| Scenes, transitions, asset groups, loading screen | `ember.app` (`Scene`, `SceneManager`, `Transition`) |
| Prefabs from JSON, scene files, placement from Tiled | `ember.data`, `ember.scene` (`PrefabLibrary`, `SceneLoader`, `MapSpawner`, `ComponentRegistry`) |
| An editor for all of the data, with play, pause, step and live values | `ember2d-editor` (`./gradlew :tools:editor:run`) |
| Tiled maps, tile collision, render layers, parallax | `ember.tilemap`, `ember.collision`, `ember.render` |
| Kinematic collision, triggers, one-way platforms, raycasts | `ember.collision` (`Collision`, `Collider`, `Actor`, `Solid`) |
| Platformer movement: acceleration, variable jump, coyote time, buffering, air jumps, dash, wall slide and jump, ladders, moving platforms, patrolling enemies | `kit-platformer` |
| Frame animation, data-driven animation state machine | `ember.animation` (`Animator`, `AnimationStateMachine`) |
| Health, damage, invulnerability, hitboxes, hurtboxes, teams, hit flash, pools, spawners, lifetimes, trigger zones | `kit-common` |
| Bullet patterns (spirals, rings, aimed fans) | `kit-bullets` (useful for bosses) |
| Behaviour trees, utility AI, senses | `kit-ai` (optional, for advanced enemies) |
| Input actions, gamepad, touch controls, rebinding | `ember.input` |
| Camera follow, dead zone, bounds, shake | `ember.camera` |
| Audio with categories, music fades, variations, instance limits | `ember.audio` |
| UI (Scene2D) with a pixel skin, menus, HUD bars and counters, dialogs | `ember.ui` |
| Save slots, settings, world flags, migrations | `ember.save` |
| Debug overlay, collision view, dev tools, hot reload | `ember.debug`, `ember-devtools` |
| Lighting, post-processing, materials, particles, weather | optional extras |

**What you build on top** (the subject of this guide): the player's gameplay states, characters and abilities, the
stomp rule, knockback, enemy behaviours, bosses, traps, pickups and scoring, the game's screens, HUD, audio
mapping and progress. The [architecture document](ARCHITECTURE.md#what-ember2d-does-not-provide) lists every gap
found in the engine and how this guide fills it.

## The learning path

```mermaid
flowchart LR
    A[ECS fundamentals] --> B[Player entity]
    B --> C[Animation and states]
    C --> D[Movement]
    D --> E[Collision and combat]
    E --> F[Enemies]
    F --> G[Traps]
    G --> H[Collectibles and score]
    H --> I[Bosses]
    I --> J[Levels and areas]
    J --> K[Screens and UI]
    K --> L[Audio]
    L --> M[Saves and progress]
    M --> N[Polish and performance]
```

Each step ends with something you can run and test. The [roadmap](DEVELOPMENT_ROADMAP.md) has the details.

## Reference projects in this repository

- In the editor, **Create Game** with template **platformer** gives you an editable copy of `demos/demo-platformer`
  under `projects/` to run next to Hollow Peaks. The built-in `demo-*` games open in the editor too, but are never
  saved; the feature demos (`demo-scene-settings`, `demo-ui-layout`, `demo-input`, `demo-audio`, `demo-lighting`,
  `demo-particles`, `demo-tile-shapes`) each show one editor feature on a small game.
- `demos/demo-platformer` is a small, complete platformer: three levels, a frog, patrolling pigs, spikes,
  checkpoints, menus, settings and saves. It keeps its rules in one `LevelSystem`; this guide shows how to split those
  rules into reusable systems as the game grows.
- `demos/demo-physics-platformer` uses Box2D for the hero and props. This guide uses the kinematic collision of the
  first demo, which suits most platformers better (exact, predictable, no physics tuning).
- `documents/guide/` and `wiki/` describe every engine feature in depth. This guide links to them instead of repeating
  them.
