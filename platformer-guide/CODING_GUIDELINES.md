# Coding Guidelines for Hollow Peaks

Conventions that keep the game's code consistent, small and safe on Android. They follow Ember2D's own guidelines
(`documents/CODING_GUIDELINES.md`) and add the game-specific ones.

## 1. Naming

| Kind | Rule | Examples |
| --- | --- | --- |
| Component | a noun or adjective naming the data or ability | `Health`, `Walker`, `Stompable`, `TimedToggle`, `PlayerControl` |
| System | the component (or concern) + `System` | `WalkerSystem`, `StompSystem`, `PlayerStateSystem` |
| Event | a `record` named in the past tense | `Stomped`, `PickedUp`, `EnemyDefeated`, `BossPhaseChanged` |
| Service (not a system) | a role noun | `ScoreKeeper`, `GameAudio`, `Progress`, `HudBinder` |
| Marker component | the role, no fields | `PlayerStart`, `ArenaGate`, `KingSlime` |
| Enum inside a behaviour | `Step` (avoid `Phase`, which is Ember2D's) | `Charger.Step.WINDUP` |
| Prefab ID | `category/name`, lowercase, underscores | `enemy/goblin_archer`, `pickup/key_red`, `level/checkpoint` |
| Asset ID | the manifest's generated IDs | `tex.fern_idle`, `anim.fern`, `asm.fern`, `sfx.jump`, `map.meadow_1` |
| Data file | `data/<topic>.json` | `data/areas.json`, `data/scoring.json` |
| Sound cue | `subject.action` | `player.jump`, `enemy.hurt`, `ui.select` |
| Save keys and flags | dotted, lowercase | `meadow.1.gem_a`, `shortcut.caverns.gate` |

## 2. Responsibilities

- **Components hold data.** Public fields with defaults; tiny helpers allowed (`Keyring.has`). No references to
  systems, services or the world. Runtime fields are commented `Runtime:`.
- **Systems hold rules.** One concern each. Dependencies arrive through the constructor. A system that needs another
  system's result reads a component or an event, never calls the other system.
- **Events describe what happened**, with the data a listener needs (positions for positional sounds, IDs for scores).
  They never carry mutable objects.
- **Scenes compose.** They create systems and services, subscribe presentation to events, build UI, and decide
  scene-level flow (respawn, results). No gameplay rules in scenes.
- **Presentation reacts.** HUD, audio, camera shake and particles listen to events. They never change game state.
- **Data decides content.** If a value could differ between two enemies, two levels or two characters, it is a
  component field or a JSON value, not a constant.

## 3. Size limits (guides, not laws)

| Unit | Comfortable | Time to split |
| --- | --- | --- |
| Component | 3 to 15 fields | more than 20, or fields for two concerns |
| System | under 150 lines | over 250, or a `switch` mixing two concerns |
| Scene | under 250 lines | move UI to `ui/`, wiring to helper classes |
| Method | under 40 lines | name the pieces as private methods |
| Package | under 20 classes | split by sub-feature (`enemy.behaviour`) |

## 4. Java style

- `final` classes by default; package-private when only the package uses them.
- Records for events and immutable data (`Areas.Level`, `ScoreRules`).
- Explicit imports; no wildcard imports in production code (the guide's long import lists use wildcards only to keep
  examples short).
- Javadoc on every public class: one or two sentences on *why it exists* and *how it fits* (which phase, what it
  reads and writes). Comments explain why, not what.
- No `static` mutable state. Constants are `static final`.
- Prefer early `return` over deep nesting in `process`.
- Validate data where it enters (parsing JSON, `MapSpawner` errors) and fail with the file and field in the message.

## 5. Per-frame code: allocation and speed

Per-frame code is `process`, `begin`, `end`, event handlers that fire every step, and `Scene.update`.

- **No `new` per frame.** Keep scratch objects in fields: `private final Rectangle box = new Rectangle();`,
  `private final IntArray hits = new IntArray();`.
- **libGDX collections** (`IntArray`, `FloatArray`, `ObjectMap`, `IntMap`, `ObjectSet`) in per-frame code; they do not
  box ints. `java.util` is fine in setup code.
- **No lambdas capturing locals inside `process`**: they allocate. Create them once in the constructor.
- **No string concatenation per frame** except in rare branches (a state change, a HUD update on change).
- **Look components up once per entity per step** (`world().get` is a map lookup; keep the result in a local).
- **Cache expensive queries** (line of sight a few times a second, the player found once in `begin()`).
- **Families are cached by the world**; create them in constructors, never per frame.
- **Measure** with the F3 overlay and an allocation test ([TESTING_GUIDELINES.md](TESTING_GUIDELINES.md#9-performance-checks))
  instead of guessing.

## 6. Determinism

Gameplay runs in `FIXED`; tests depend on it being repeatable.

- Gameplay timers use the fixed step's `delta` (or `Time.fixedDelta()`), never wall-clock time.
- Random numbers in gameplay come from `MathUtils.random` (libGDX); tests seed it with
  `MathUtils.random.setSeed(42)` before running. For per-level randomness that must match across devices (a seeded
  challenge level), keep a `RandomXS128` (libGDX) in the scene and pass it to the systems that need it.
- No gameplay decision in `UPDATE`, `LATE` or `RENDER`.

## 7. Android safety (required)

From Ember2D's rules, applied to the game's `core` code (the `desktop` module is exempt; tests run on the desktop JVM
and may use anything):

- Only Java APIs available on Android API 23 with desugaring: **no** `java.nio.file`, `java.awt`, `javax.*`,
  `ProcessBuilder`, `java.lang.management`, `System.exit` in game code. The build's API check fails on them.
- File access only through the engine (assets by ID, saves through `SaveStore`). Never `new File(...)`.
- No threads.
- No reflection and no class lookups by name; components are created through the registry. Do not depend on class
  names at run time: R8 renames them in release builds (and record `toString()` then shows minified names).
- GL objects you create yourself (frame buffers, shaders) must survive context loss; prefer the engine's (lighting,
  post effects) which handle it.
- Every action needs a touch binding: the `touchControls` section of `input.json`.

## 8. Logging and errors

- `Log.get("feature")` per class (`enemy`, `boss`, `progress`); `debug` for chatty detail (visible in dev builds),
  `info` for milestones (level loaded), `warn` for recoverable data problems, `error` for failures.
- Never swallow exceptions in gameplay. A bug should stop a dev build loudly; the engine writes crash logs.
- Saves never throw for file problems; check `SaveResult.ok()` and log `error()`.

## 9. Data files

- Every JSON file starts with `"version": 1`; bump it when the format changes and handle old versions where they
  are parsed (or with the engine's prefab and save migrations).
- One concept per file; no giant `game.json`.
- Keep generated files (variant prefabs from a script) clearly marked and regenerate rather than hand-edit.

**Files the editor makes** (prefabs, scene files, maps, tilesets, clip sets, state machines, layouts, `input.json`):
- Edit them in the editor. If you edit one by hand, do it while the editor does not have it open with unsaved
  changes; an open tab reloads the file when it changes on disk, and asks first when it has edits.
- Asset IDs in Java are strings the editor cannot rename. Keep them in a few constants classes (`Prefabs`, `Sounds`,
  `Layouts`) so the list Problems shows after a **Rename / Move...** is short.
- Commit the editor's files with the code that needs them. `~/.ember2d/editor/workspace.json` (window layout, graph
  box positions) is yours alone and stays out of the repository.
- Before a commit: Project Health at 0 problems, then `./gradlew build`.

## 10. Git and reviews

- One feature or fix per commit, with the tests that cover it.
- Before committing: `./gradlew build` passes (all tests, the architecture test, the Android API check).
- Review checklist for each change: is the rule in a system (not a scene or component)? any `new` per frame? any
  hard-coded content value that belongs in data? are the events past tense records with useful data? does the
  system's position in `GameplaySystems` make sense?

## 11. When to add an abstraction

Add an interface, a base class or a framework only when **three** real uses exist and they share more than a few
lines. Two behaviours that look alike are fine as two small systems. The guide's own abstractions follow this:
`AnimParams` (needed by every shared system), `Armable` (needed by every trap system), `Menus` (every screen). It
avoids an `EnemyBase` class, a generic "behaviour" interface, a dependency-injection container and a custom event
system: Ember2D's ECS and event bus already cover them.
