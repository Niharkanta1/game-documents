# Development Roadmap

Fifteen phases from an empty project to a polished game. Each phase ends with something you can run, and tests that
keep it working. Phases build on each other; never start one with the previous one's checklist open.

```mermaid
flowchart TD
    P1[1 ECS fundamentals] --> P2[2 Basic player]
    P2 --> P3[3 Animation and states]
    P3 --> P4[4 Movement]
    P4 --> P5[5 Collision and combat]
    P5 --> P6[6 Enemy core]
    P6 --> P7[7 Enemy behaviours]
    P5 --> P8[8 Traps]
    P5 --> P9[9 Collectibles and score]
    P7 --> P10[10 Bosses]
    P9 --> P10
    P4 --> P11[11 Levels and areas]
    P11 --> P12[12 UI and screens]
    P9 --> P12
    P12 --> P13[13 Audio]
    P12 --> P14[14 Saves and progression]
    P13 --> P15[15 Optimisation, testing, polish]
    P14 --> P15
    P10 --> P15
```

A realistic pace for one developer learning ECS: phases 1 to 5 in three to four weeks, 6 to 12 in six to eight
weeks, then content production (areas, enemies, bosses) for several months, with phases 13 to 15 alongside.

---

## Phase 1: Ember2D ECS fundamentals

**Objectives.** Create the project; understand worlds, components, systems, phases and events by building tiny
things.

**Classes.** `HollowPeaksGame`, `GameComponents`, `Layers`, `Teams`, a throwaway `SandboxScene`.

**Steps.**
1. Create the game in the editor (**Create Game**, template `blank`) and add the kits ([JAVA_PROJECT_STRUCTURE.md](JAVA_PROJECT_STRUCTURE.md#1-creating-the-project)).
2. Run it: `F5` in the editor (or `./gradlew :projects:hollow-peaks:desktop:run`).
3. In `SandboxScene`: create an entity with `Transform` and `Sprite`; write a `SpinSystem` (rotates it in `UPDATE`);
   write a `Velocity` component and `MoveSystem` in `FIXED`; publish and subscribe a custom event when it leaves the
   screen.
4. Open F3 and F1; find your entity in the inspector and edit its fields live.
5. Write your first test: the `MoveSystem` moves an entity by `velocity x steps x dt` in a `TestWorld`.

**In the editor.** **Create Game** in the Workspace panel ([EDITOR_WORKFLOW.md](EDITOR_WORKFLOW.md#2-start-the-editor-and-create-the-game)),
then **Open ECS World**. `F5` runs the game docked. With the sandbox running: `F6` pauses, `F7` steps one frame,
**World › Live** lists your entity, and **View › System Pipeline** shows `MoveSystem` in FIXED and `SpinSystem` in
UPDATE with the time each phase takes. After each new component class: **Refresh schema**.

**Depends on.** Nothing.

**Outcome.** A sprite moving and spinning; an event logged; one passing test. You can explain entity, component,
system, phase and event in your own words.

**Checklist.** [ ] project builds and runs [ ] system order understood (`FIXED` before `UPDATE`) [ ] structural
changes inside a system are deferred (try destroying in a loop) [ ] first test green.

Read: [ECS_FUNDAMENTALS.md](ECS_FUNDAMENTALS.md), `documents/guide/01-core-loop-ecs-scenes.md`.

---

## Phase 2: Basic player entity

**Objectives.** A player prefab spawned at a start marker in a test level made in the editor, standing on the ground, followed by
the camera.

**Classes.** `PlayerControl`, `PlayerStart`, prefabs `player/fern`, `level/start`, `level/camera`; a test map; a
first `GameplayScene` with `LevelLoader`.

**Steps.**
1. Make a small test map in the editor's Map tab with the layer conventions ([LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md#3-the-map-in-the-editor)).
2. Make the player prefab (Prefabs panel) without animation (a static `Sprite`), `Collider`, `Actor`, `PlatformerBody`.
3. Spawn it at `level/start`; point `CameraFollow` at it; set bounds.
4. Add `PlatformerSystem`, `CollisionSystem`, `CameraFollowSystem`, `SpriteRenderSystem`.

**In the editor.** **Prefabs** › `level/start`, `level/camera`, `player/fern`. A test map (Map tab › **New Map...**,
preset *Side view*, a few solid tiles), set as **Map** in `scenes/main.scene.json`'s Scene Settings, with the start
and camera entities placed in the Scene View. `F5`.

**Depends on.** Phase 1.

**Outcome.** The character runs and jumps on the test map with the kit's default tuning.

**Checklist.** [ ] spawns at the start [ ] collides with tiles [ ] camera follows within the map [ ] F3 shows the
collider.

Read: [PLAYER_DEVELOPMENT.md, steps 1 and 2](PLAYER_DEVELOPMENT.md#step-1-create-the-player-entity).

---

## Phase 3: Player animations and the state machine

**Objectives.** Animated character driven by a gameplay state machine.

**Classes.** `PlayerState`, `PlayerStateChanged`, `PlayerStateSystem`; data `anim/fern.clips.json`,
`anim/fern.asm.json`.

**Steps.**
1. Add the sprite sheets; run `assetManifest`.
2. Write the clip set; add `Animator` and `AnimationSystem`; play `run` directly to check the clips.
3. Write the `.asm.json` mirroring the `state` int parameter; add `AsmSystem` before `AnimationSystem`.
4. Write `PlayerStateSystem` with IDLE, RUN, JUMP, FALL, DASH (HIT and DIE come in phase 5).
5. Log `PlayerStateChanged` while playing.

**In the editor.** Import `gfx/fern/`; Animation tab › **Make Clips...** (`anim.fern`); **New Animation...**
(`asm.fern`); parameters, states, transitions; try every state in the **simulator** before writing
`PlayerStateSystem` ([PLAYER_DEVELOPMENT.md](PLAYER_DEVELOPMENT.md#step-3-animation)).

**Depends on.** Phase 2.

**Outcome.** Correct animations for every movement; transitions visible in the log.

**Checklist.** [ ] `PlayerStateRulesTest` (pure table) green [ ] jump-fall-land scenario test green [ ] run speed
scales the run clip [ ] no animation restarts every frame.

Read: [PLAYER_DEVELOPMENT.md, steps 3 and 4](PLAYER_DEVELOPMENT.md#step-3-animation), [STATE_MACHINE.md](STATE_MACHINE.md).

---

## Phase 4: Player movement and physics

**Objectives.** Tuned movement for both characters; one custom ability.

**Classes.** prefab `player/juno`, `Glide`, `GlideSystem`, input actions in `input.json`.

**Steps.**
1. Tune Fern with the dev tools; copy values to the prefab.
2. Create Juno (air jump, wall slide and jump) as data.
3. Implement `Glide` + `GlideSystem`.
4. Add moving platforms (`MovingPlatform` + `Solid`) and one-way platforms to the test map.
5. Add touch controls and try the build on a phone.

**In the editor.** The **Input** tab for actions and touch controls. Tune `PlatformerBody` in the Prefabs panel
while the game runs: each `Ctrl+S` restarts the level with the new numbers; the **time ×** slider slows jumps down.

**Depends on.** Phase 3.

**Outcome.** Two characters that feel different; jumps feel good on keyboard, gamepad and touch.

**Checklist.** [ ] variable jump height noticeable [ ] coyote and buffer work [ ] dash and wall jump work [ ] glide
caps the fall and restores `maxFall` [ ] platforms carry the player.

Read: [PLAYER_DEVELOPMENT.md, step 5](PLAYER_DEVELOPMENT.md#step-5-movement).

---

## Phase 5: Collision and combat

**Objectives.** The complete damage pipeline.

**Classes.** `Stompable`, `Stomped`, `StompSystem`, `Knockable`, `KnockbackSystem`, `Projectile`, `ProjectileSystem`,
`Owner`, `ProjectileHitWall`, `PlayerDied`, `DeathSystem`, `EnemyDefeated`, `HurtFeedback`, `HitStop`,
`InvulnerabilityBlinkSystem`, `MeleeAttack`, `PlayerInputSystem`, `PlayerAttackSystem`, `PlayerAttacked`, `AnimParams`;
kit-common `HealthSystem`, `HitSystem`, `HitFlashSystem`.

**Steps.**
1. Add `Health`, `Hurtbox`, `Team` to the player; place a static "dummy" enemy with a contact `Hitbox`.
2. Add HIT and DIE to `PlayerStateSystem`; add `KnockbackSystem`; respawn on `PlayerDied`.
3. Write `StompSystem`; test it.
4. Add the melee attack (Fern).
5. Add projectiles with a static turret (`Shooter` arrives in phase 7; spawn arrows from a test key for now).

**In the editor.** `Collider.layer`/`mask` and `Team.id` in the Inspector; **Prefab Preview** for box sizes; in the
game, `F3` for colliders. Step through a hit with `F7` while **World › Live** shows the player's `Health`.

**Depends on.** Phase 4.

**Outcome.** The player can be hurt, knocked back, killed and respawned; can stomp and attack.

**Checklist.** [ ] stomp never also hurts [ ] own attack never hurts the player [ ] knockback direction right [ ] blink
while invulnerable [ ] projectiles stop at walls [ ] every damage goes through `HealthSystem.damage`.

Read: [COLLISION_AND_COMBAT.md](COLLISION_AND_COMBAT.md).

---

## Phase 6: Basic enemy architecture

**Objectives.** The shared enemy core and the first enemy.

**Classes.** `EnemyStats`, `EnemyMotion`, `EnemyMotionSystem`, `Senses`, `EnemySenseSystem`, `Walker`, `WalkerSystem`;
prefab `enemy/slime`.

**Steps.**
1. Write `EnemyMotion` and its system; a slime that only falls and stands.
2. Add `Walker`: turns at walls and ledges.
3. Add `Senses`; show `aware` with a debug shape (`ctx.debug().circle(...)`) while testing.
4. Death: the slime's defeat animation, drop, `EnemyDefeated`.

**In the editor.** Per enemy: import its sprites, **Make Clips...**, **New Animation...**, a prefab (the second
enemy is a **Duplicate...** of the first), placement in the Scene View
([ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md#4-three-complete-enemies-no-new-java)).

**Depends on.** Phase 5.

**Outcome.** Slimes patrol, can be stomped, drop coins (prefab placeholder until phase 9).

**Checklist.** [ ] walker turns at ledges [ ] senses respect walls [ ] no enemy moves outside `EnemyMotionSystem` [ ]
allocation test for enemy systems green.

Read: [ENEMY_ARCHITECTURE.md, sections 1 and 2](ENEMY_ARCHITECTURE.md).

---

## Phase 7: Enemy behaviour system

**Objectives.** All reusable behaviours; the first nine enemies.

**Classes.** `Chaser`, `Hopper`, `Flyer`, `Swooper`, `PathFollower`, `Shooter`, `Charger`, `Exploder` and their systems;
events `EnemyJumped`, `EnemyShot`, `Exploded`; prefabs for the Meadow and Caverns enemies.

**Steps.** One behaviour at a time: component, system, a test, a prefab using it, a placement in the test map. Keep
the systems in priority order in `GameplaySystems`.

**In the editor.** Drive each enemy's state machine in the simulator with the parameters its behaviour will write;
then watch `Senses` and `EnemyMotion` in **World › Live** while the enemy runs.

**Depends on.** Phase 6.

**Outcome.** Nine enemy types from data; adding the tenth is a JSON file.

**Checklist.** [ ] each behaviour has a system test [ ] combined behaviours (Walker + Shooter) arbitrate by order [ ]
enemy projectiles never hurt enemies.

Read: [ENEMY_ARCHITECTURE.md, sections 3 to 7](ENEMY_ARCHITECTURE.md#3-the-behaviours).

---

## Phase 8: Traps and hazards

**Objectives.** The twelve hazards.

**Classes.** `TimedToggle`, `Orbit`, `Crumble`, `FallingRock`, `Armable` and their systems; events `HazardToggled`,
`PlatformCrumbling`, `RockShattered`; hazard prefabs.

**Steps.** Data-only hazards first (spikes, lava, launchers), then one component at a time.

**In the editor.** Hazard prefabs; per-instance `TimedToggle.offset` and `Hitbox.box` in the Inspector; tune the
rhythm of a trap room in slow motion (**time ×**).

**Depends on.** Phase 5 (and `Shooter` from phase 7 for launchers).

**Outcome.** A hazard test level with every trap.

**Checklist.** the checklist in [TRAP_AND_HAZARD_SYSTEM.md](TRAP_AND_HAZARD_SYSTEM.md#10-checklist).

---

## Phase 9: Collectibles and scoring

**Objectives.** Pickups, power-ups, keys and doors, secrets, score and combos.

**Classes.** `Pickup`, `PickupSystem`, `PickedUp`, `Healed`, `KeysChanged`, `PowerUp`, `PowerUpSystem`, `Keyring`,
`LockedDoor`, `DoorSystem`, `DoorOpened`, `Secret`, `ScoreRules`, `ScoreKeeper`, `ScoreChanged`, `ComboChanged`; data
`data/scoring.json`; pickup prefabs.

**In the editor.** Pickup prefabs (Duplicate the coin); secrets get their `Secret.key` per instance in the
Inspector.

**Depends on.** Phase 5; phase 6 for kill scores.

**Outcome.** Every pickup kind works; score and combo log correctly (the HUD comes in phase 12).

**Checklist.** the checklist in [COLLECTIBLES_AND_SCORING.md](COLLECTIBLES_AND_SCORING.md#9-checklist).

---

## Phase 10: Boss architecture

**Objectives.** The shared boss systems and the first two bosses.

**Classes.** `Boss`, `BossRun`, `BossPhaseSystem`, `BossPatternLibrary`, `BossPatternSystem`, `BossMarks`, `BossCue`,
`BossArenaSystem`, `ArenaGate`, `ArenaBounds`, events; `KingSlime` + `KingSlimeController`; pattern files; the arena
prefabs. Optional: `kit-bullets` setup for the Storm Bird.

**Steps.**
1. A boss that only stands and takes damage, with phases and the arena (gates, camera, intro, victory).
2. The pattern runner with `wait`, `anim`, `jump`, `slam`; then `fire`, `summon`, `moveTo`, `event`, `vulnerable`.
3. King Slime as data plus its controller.
4. The Storm Bird as data only (flying, swoops, bullets).

**In the editor.** The boss's prefab, clips and state machine as for an enemy; the arena entities in the boss
level's Scene View. Pattern files are edited in the IDE while the boss level runs (`Ctrl+F5`).

**Depends on.** Phases 7 and 9.

**Outcome.** Two complete boss fights.

**Checklist.** the checklist in [BOSS_SYSTEM.md](BOSS_SYSTEM.md#9-checklist).

---

## Phase 11: Level and terrain management

**Objectives.** Areas as data, asset groups, checkpoints, goals, transitions, per-area mood.

**Classes.** `Areas`, `LevelLoader`, `Checkpoint`, `CheckpointSystem`, `CheckpointReached`, `Goal`, `GoalSystem`,
`LevelCompleted`, `OutOfBoundsSystem`; data `data/areas.json`; the first area's maps.

**In the editor.** Per area: **New Tileset from Image...**, solid/oneWay flags, an Autotile table and the
**Terrain** brush; per level: **New Map...** and **New Scene...** `levels/<area>_<n>` with Scene Settings (map,
bounds), entities placed in the Scene View; the asset groups in `manifest.json`; lighting blocks and particle
effects for the caverns. `Ctrl+F5` plays the open level ([LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md)).

**Depends on.** Phase 4 (levels need only movement to be built and tested).

**Outcome.** The Meadow's levels playable in order (without menus yet: start a level from a dev launcher argument).

**Checklist.** the checklist in [LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md#12-checklist).

---

## Phase 12: UI and screen management

**Objectives.** Every screen, the HUD, the boss bar, pause, results, game over.

**Classes.** `GameSkin`, `Menus`, `Hud`, `BossBar`, `HudBinder`, `GameSession`, `MainMenuScene`,
`CharacterSelectScene`, `LevelSelectScene`, `SettingsScene`, the final `GameplayScene`, `PauseOverlay`,
`ResultsOverlay`; the UI atlas.

**In the editor.** The pause, results and settings panels in the **UI Layout** tab, checked on the phone and
tablet profiles; the touch controls in the **Input** tab; then **Phone** or **Emulator** in the toolbar for the
first run on a device.

**Depends on.** Phases 9 and 11.

**Outcome.** The full game loop: menu, character, level, play, results, next level.

**Checklist.** the checklists in [SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md#10-checklist) and
[UI_ARCHITECTURE.md](UI_ARCHITECTURE.md#12-checklist).

---

## Phase 13: Audio system

**Objectives.** Every sound from data; music and ambience.

**Classes.** `SoundBank`, `GameAudio`, `AmbientSound`, `AmbientSoundSystem`; data `data/sounds.json`; the sound files.

**In the editor.** Import `sfx/` and `music/`; the **Audio** panel's checks, **Used by** and **Crossfade test**
([AUDIO_SYSTEM.md](AUDIO_SYSTEM.md#in-the-editor-import-and-check-the-files)).

**Depends on.** Phase 12 (pause, scenes).

**Outcome.** A fully voiced game; volumes in settings.

**Checklist.** the checklist in [AUDIO_SYSTEM.md](AUDIO_SYSTEM.md#10-checklist).

---

## Phase 14: Save, load and progression

**Objectives.** Persistent progress, unlocks, best scores, secrets, banked coins, world flags; save versions.

**Classes.** `Progress` (final), `GameSession.finishLevel`, a slot screen (optional: three slots with
`ctx.saves().slots()` and `SlotInfo`).

**In the editor.** Nothing new to author. Test saving and loading on a device with **Phone** (the app's log
streams into Task Output), including going to the background and coming back.

**Depends on.** Phase 12.

**Outcome.** Quitting and returning keeps everything; damaged saves fall back to backups.

**Checklist.** [ ] `ProgressTest` with `MemorySaveFiles` [ ] unlocks and best scores persist [ ] found secrets show as
ghosts [ ] a save from the previous version loads (migration test once you bump `saveVersion`).

Read: [COLLECTIBLES_AND_SCORING.md, section 7](COLLECTIBLES_AND_SCORING.md#7-saving-progress),
`wiki/Saves-Settings-and-World-Flags.md`.

---

## Phase 15: Optimisation, testing and polish

**Objectives.** Ship quality on desktop and phones.

**Work.**
1. **Performance:** profile the busiest screen of each area with F3 on a phone (release build); fix allocations and
   draw calls (texture atlases per area); throttle expensive queries.
2. **Tests:** fill gaps in system and data tests; add the architecture rules; make `./gradlew build` the gate for
   every commit.
3. **Polish:** screen shake and hit stop tuning, particles (dust on landing, sparkles on pickups), parallax depth,
   lighting in the caverns, post effects per area, transitions, accessibility options (screen shake off, colour-safe
   hazard art).
4. **Content passes:** play every level start to finish on each character; balance enemies and bosses with the
   dev tools; adjust par times.
5. **Release** from the editor's **Build** panel (**View › Build**):
   - fix every red check first (module, version, signing keys for Android release targets, Project Health);
   - targets **Tests**, **Windows x64** / **Linux x64** / **macOS**, **Android release APK** and **Android bundle
     (AAB)**; each success is kept in `projects/hollow-peaks/releases/<version>/<target>/` with a `release.json`
     (version, commit, SHA-256 of each file);
   - **Releases** › **Checklist** per build ("Starts and shows the first scene", "Back button and pause/resume work",
     "Signed with the upload key"), **Verify checksums** before uploading;
   - the editor never shows signing passwords: set them in `~/.gradle/gradle.properties`
     (`wiki/Building-for-Android.md`);
   - **Tasks › Clean Build Files** afterwards (stop the game first): each build and play leaves 40 to 120 MB.

**In the editor.** **Project Health** at 0 problems; **View › System Pipeline** to find the slowest phase on desktop
before profiling on a phone.

**Outcome.** A finished, measured, tested game.

**Checklist.** the manual checklists in [TESTING_GUIDELINES.md](TESTING_GUIDELINES.md#10-manual-checklists) on desktop
and two phones; all automated tests green; no warning in the log during a full play-through.

---

## Content production, after the systems exist

Once phases 1 to 14 are done, each new piece of content follows a short recipe:

| New... | Steps |
| --- | --- |
| Level | Map tab: **New Map...** with the layer conventions; **New Scene...** `levels/<name>`, Scene Settings, entities in the Scene View; add it to `areas.json`; `Ctrl+F5`; set par |
| Enemy from existing behaviours | import sprites, **Make Clips...**; **New Animation...**; prefab (**Duplicate...** a similar one); place in the Scene View |
| Enemy with a new behaviour | the above plus one component and one system (and a test) |
| Trap | prefab from existing components, or one new component and system |
| Pickup | prefab with a `Pickup` effect (new effects add a case in `PickupSystem.apply`) |
| Boss | prefab, pattern files per phase, arena entities in the boss level; a controller only for unique mechanics |
| Area | **New Tileset from Image...**, an Autotile table, background layers, music and ambience (Audio panel), entries in `areas.json`, an asset group in `manifest.json` |

That this table has no "change the architecture" row is the measure of a reusable design.
