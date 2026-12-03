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
1. Generate the project (`newGame`, template `blank`) and add the kits ([JAVA_PROJECT_STRUCTURE.md](JAVA_PROJECT_STRUCTURE.md#1-creating-the-project)).
2. Run it on desktop (`./gradlew :demos:hollow-peaks:desktop:run`).
3. In `SandboxScene`: create an entity with `Transform` and `Sprite`; write a `SpinSystem` (rotates it in `UPDATE`);
   write a `Velocity` component and `MoveSystem` in `FIXED`; publish and subscribe a custom event when it leaves the
   screen.
4. Open F3 and F1; find your entity in the inspector and edit its fields live.
5. Write your first test: the `MoveSystem` moves an entity by `velocity x steps x dt` in a `TestWorld`.

**Depends on.** Nothing.

**Outcome.** A sprite moving and spinning; an event logged; one passing test. You can explain entity, component,
system, phase and event in your own words.

**Checklist.** [ ] project builds and runs [ ] system order understood (`FIXED` before `UPDATE`) [ ] structural
changes inside a system are deferred (try destroying in a loop) [ ] first test green.

Read: [ECS_FUNDAMENTALS.md](ECS_FUNDAMENTALS.md), `documents/guide/01-core-loop-ecs-scenes.md`.

---

## Phase 2: Basic player entity

**Objectives.** A player prefab spawned at a start marker in a Tiled test map, standing on the ground, followed by
the camera.

**Classes.** `PlayerControl`, `PlayerStart`, prefabs `player/fern`, `level/start`, `level/camera`; a test map; a
first `GameplayScene` with `LevelLoader`.

**Steps.**
1. Draw a small test map in Tiled with the layer conventions ([LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md#3-the-tiled-map-conventions)).
2. Write the player prefab without animation (a static `Sprite`), `Collider`, `Actor`, `PlatformerBody`.
3. Spawn it at `level/start`; point `CameraFollow` at it; set bounds.
4. Add `PlatformerSystem`, `CollisionSystem`, `CameraFollowSystem`, `SpriteRenderSystem`.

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

**Depends on.** Phase 5 (and `Shooter` from phase 7 for launchers).

**Outcome.** A hazard test level with every trap.

**Checklist.** the checklist in [TRAP_AND_HAZARD_SYSTEM.md](TRAP_AND_HAZARD_SYSTEM.md#10-checklist).

---

## Phase 9: Collectibles and scoring

**Objectives.** Pickups, power-ups, keys and doors, secrets, score and combos.

**Classes.** `Pickup`, `PickupSystem`, `PickedUp`, `Healed`, `KeysChanged`, `PowerUp`, `PowerUpSystem`, `Keyring`,
`LockedDoor`, `DoorSystem`, `DoorOpened`, `Secret`, `ScoreRules`, `ScoreKeeper`, `ScoreChanged`, `ComboChanged`; data
`data/scoring.json`; pickup prefabs.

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

**Depends on.** Phases 7 and 9.

**Outcome.** Two complete boss fights.

**Checklist.** the checklist in [BOSS_SYSTEM.md](BOSS_SYSTEM.md#9-checklist).

---

## Phase 11: Level and terrain management

**Objectives.** Areas as data, asset groups, checkpoints, goals, transitions, per-area mood.

**Classes.** `Areas`, `LevelLoader`, `Checkpoint`, `CheckpointSystem`, `CheckpointReached`, `Goal`, `GoalSystem`,
`LevelCompleted`, `OutOfBoundsSystem`; data `data/areas.json`; the first area's maps.

**Depends on.** Phase 4 (levels need only movement to be built and tested).

**Outcome.** The Meadow's levels playable in order (without menus yet: start a level from a dev launcher argument).

**Checklist.** the checklist in [LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md#12-checklist).

---

## Phase 12: UI and screen management

**Objectives.** Every screen, the HUD, the boss bar, pause, results, game over.

**Classes.** `GameSkin`, `Menus`, `Hud`, `BossBar`, `HudBinder`, `GameSession`, `MainMenuScene`,
`CharacterSelectScene`, `LevelSelectScene`, `SettingsScene`, the final `GameplayScene`, `PauseOverlay`,
`ResultsOverlay`; the UI atlas.

**Depends on.** Phases 9 and 11.

**Outcome.** The full game loop: menu, character, level, play, results, next level.

**Checklist.** the checklists in [SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md#10-checklist) and
[UI_ARCHITECTURE.md](UI_ARCHITECTURE.md#10-checklist).

---

## Phase 13: Audio system

**Objectives.** Every sound from data; music and ambience.

**Classes.** `SoundBank`, `GameAudio`, `AmbientSound`, `AmbientSoundSystem`; data `data/sounds.json`; the sound files.

**Depends on.** Phase 12 (pause, scenes).

**Outcome.** A fully voiced game; volumes in settings.

**Checklist.** the checklist in [AUDIO_SYSTEM.md](AUDIO_SYSTEM.md#10-checklist).

---

## Phase 14: Save, load and progression

**Objectives.** Persistent progress, unlocks, best scores, secrets, banked coins, world flags; save versions.

**Classes.** `Progress` (final), `GameSession.finishLevel`, a slot screen (optional: three slots with
`ctx.saves().slots()` and `SlotInfo`).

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
5. **Release:** desktop packages and the Android bundle (`wiki/Building-for-Desktop.md`,
   `wiki/Building-for-Android.md`).

**Outcome.** A finished, measured, tested game.

**Checklist.** the manual checklists in [TESTING_GUIDELINES.md](TESTING_GUIDELINES.md#10-manual-checklists) on desktop
and two phones; all automated tests green; no warning in the log during a full play-through.

---

## Content production, after the systems exist

Once phases 1 to 14 are done, each new piece of content follows a short recipe:

| New... | Steps |
| --- | --- |
| Level | Tiled map with the layer conventions; add it to `areas.json`; play; set par |
| Enemy from existing behaviours | sprites and clips; `.asm.json`; prefab; place in Tiled |
| Enemy with a new behaviour | the above plus one component and one system (and a test) |
| Trap | prefab from existing components, or one new component and system |
| Pickup | prefab with a `Pickup` effect (new effects add a case in `PickupSystem.apply`) |
| Boss | prefab, pattern files per phase, arena in the map; a controller only for unique mechanics |
| Area | tileset, backgrounds, music, ambience, entries in `areas.json`, an asset group |

That this table has no "change the architecture" row is the measure of a reusable design.
