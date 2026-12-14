# Architecture of Hollow Peaks

This is the map of the whole game: which layers exist, which Ember2D modules each one uses, how data flows through a
frame, and what the engine does not provide (and how this guide fills each gap). Read
[ECS_FUNDAMENTALS.md](ECS_FUNDAMENTALS.md) first.

## Layers

```mermaid
flowchart TB
    subgraph Data["Data (no code): assets/"]
        M[manifest.json] --- PF[prefabs/*.json]
        PF --- MAP[maps/*.tmx]
        MAP --- AN[anim/*.clips.json, *.asm.json]
        AN --- CFG[data/*.json: characters, areas, score, sounds, boss patterns]
    end
    subgraph Game["Game code: com.hollowpeaks (your project)"]
        SC[scenes: menus, gameplay]
        GS[systems: player, combat, enemy, boss, hazard, pickup, level]
        GC[components and events]
        SV[services: score, progress, audio mapping, HUD]
    end
    subgraph Kits["Ember2D kits"]
        KP[kit-platformer: movement, patrol, platforms]
        KC[kit-common: health, hitboxes, teams, pools, spawners, zones]
        KB[kit-bullets: boss patterns, optional]
        KA[kit-ai: trees and utility AI, optional]
    end
    subgraph Engine["ember-core"]
        ECS[ecs, event, core: World, systems, events, time, StateMachine]
        APP[app: Scene, SceneManager, EngineContext]
        IO[input, audio, save, assets, data]
        GFX[render, camera, animation, tilemap, ui, collision]
    end
    LIB[libGDX]
    Data --> Game
    Game --> Kits
    Game --> Engine
    Kits --> Engine
    Engine --> LIB
```

Rules this architecture follows (they match Ember2D's own architecture rules):

1. **Game code depends on the engine and kits, never the other way.**
2. **Content is data.** A new enemy or trap variant is a prefab made in the editor and an entity placed in a level, not a Java class. A new
   *behaviour* is one component and one system.
3. **Gameplay runs in `FIXED`; presentation runs in `UPDATE`, `LATE` and `RENDER`.**
4. **Systems communicate through components and events,** not by calling each other.
5. **Scenes compose,** they do not contain rules: a scene creates systems, subscribes presentation (sound, HUD) to
   events, and builds UI. Rules live in systems.

## The gameplay scene's world

One `GameplayScene` runs one area level. Its world contains these kinds of entities:

```mermaid
erDiagram
    PLAYER ||--|| Transform : has
    PLAYER ||--|| PlatformerBody : has
    PLAYER ||--|| PlayerControl : has
    PLAYER ||--|| Health : has
    PLAYER ||--|| Hurtbox : has
    PLAYER ||--|| Collider : has
    PLAYER ||--|| Actor : has
    PLAYER ||--|| Animator : has
    PLAYER ||--|| AnimationStateMachine : has
    PLAYER ||--o| MeleeAttack : "character ability"
    ENEMY ||--|| EnemyStats : has
    ENEMY ||--|| Health : has
    ENEMY ||--|| Hitbox : "contact damage"
    ENEMY ||--o{ BehaviourComponents : "Walker, Chaser, Shooter, Flyer, ..."
    HAZARD ||--|| Hitbox : has
    HAZARD ||--o| TimedToggle : "optional"
    PICKUP ||--|| Pickup : has
    PICKUP ||--|| Collider : "trigger"
    BOSS ||--|| Boss : has
    BOSS ||--|| Health : has
    TERRAIN ||--|| TileGrid : "collision"
```

## Data flow in one frame

```mermaid
flowchart LR
    IN[Input actions] --> PLS[PlatformerSystem]
    IN --> ATK[PlayerAttackSystem]
    PLS -->|PlatformerBody.vx/vy, grounded| PSS[PlayerStateSystem]
    BEH[Enemy behaviour systems] -->|EnemyMotion| EMS[EnemyMotionSystem]
    PLS & EMS --> COL[CollisionSystem: triggers]
    COL -->|TriggerEntered| PU[PickupSystem]
    COL --> STOMP[StompSystem]
    STOMP & HIT[HitSystem] -->|HealthSystem.damage| HS[HealthSystem]
    HS -->|Damaged, Died| KB[KnockbackSystem]
    HS -->|Damaged, Died| PSS
    HS -->|Died| DTH[DeathSystem]
    PU -->|PickedUp| SCORE[ScoreKeeper]
    DTH -->|EnemyDefeated| SCORE
    PSS -->|ASM parameters| ASM[AsmSystem]
    ASM --> ANIM[AnimationSystem]
    ANIM --> SPR[SpriteRenderSystem]
    SCORE -->|ScoreChanged| HUD[Hud]
    HS -->|Damaged| HUD
    PU & HS & PLS -->|events| AUD[GameAudio]
```

Gameplay (left) runs in the fixed step. Animation, HUD and audio (right) only react; none of them changes the game's
state.

## The system order

The order of `world.addSystem(...)` calls inside each phase is a design decision. This is the order for
`GameplayScene`, with the reason for each position. [Ember2D] systems are real; [game] systems are written in this
guide.

| # | System | Owner | Phase | Why here |
| --- | --- | --- | --- | --- |
| 1 | `MovingPlatformSystem` | kit-platformer | FIXED | solids move first, so riders see where they are |
| 2 | `CrumbleSystem` | game | FIXED | falling platforms decide whether they drop this step |
| 3 | `PlayerInputSystem` | game | FIXED | turns input into intent (attack pressed) before movement locks |
| 4 | `PlatformerSystem` | kit-platformer | FIXED | moves the player with collision |
| 5 | `EnemySenseSystem` | game | FIXED | updates what enemies know about the player |
| 6 | enemy behaviour systems (`WalkerSystem`, `ChaserSystem`, `HopperSystem`, `FlyerSystem`, `PathFollowerSystem`, `ShooterSystem`, `ExploderSystem`) | game | FIXED | decide what each enemy wants to do |
| 7 | `PatrollerSystem` | kit-platformer | FIXED | the simplest walkers, kept on the kit's patroller |
| 8 | `EnemyMotionSystem` | game | FIXED | moves enemies with collision, after they decided |
| 9 | `ProjectileSystem` | game | FIXED | moves projectiles, stops them at walls |
| 10 | `BossPhaseSystem`, boss controller systems | game | FIXED | bosses act like enemies, with phases |
| 11 | `TimedToggleSystem`, `OrbitSystem`, `FallingRockSystem` | game | FIXED | traps move and switch |
| 12 | `CollisionSystem` | ember-core | FIXED | after **all** movement: rebuilds the spatial hash, reports triggers |
| 13 | `TriggerZoneSystem` | kit-common | FIXED | filtered zones (checkpoints, arena gates) |
| 14 | `PlayerAttackSystem` | game | FIXED | places the player's attack hitbox where the player is now |
| 15 | `StompSystem` | game | FIXED | stomps before contact damage, so a stomp is never also a hit |
| 16 | `HitSystem` | kit-common | FIXED | hitboxes against hurtboxes, through `HealthSystem.damage` |
| 17 | `HealthSystem` | kit-common | FIXED | starts health, counts invulnerability down |
| 18 | `KnockbackSystem` | game | FIXED | applies `Damaged` knockback to bodies (events from 15 and 16) |
| 19 | `PlayerStateSystem` | game | FIXED | decides the player's gameplay state from everything above |
| 20 | `DeathSystem` | game | FIXED | enemy death animations, drops, despawn |
| 21 | `PickupSystem`, `CheckpointSystem`, `GoalSystem`, `ArenaSystem` | game | FIXED | level rules reacting to triggers and zones |
| 22 | `LifetimeSystem`, `SpawnerSystem` | kit-common | UPDATE | timed despawns, spawners |
| 23 | `AsmSystem` | ember-core | UPDATE | animation state machines, after gameplay set their parameters |
| 24 | `AnimationSystem` | ember-core | UPDATE | plays clips, publishes frame events |
| 25 | `HitFlashSystem`, `InvulnerabilityBlinkSystem` | kit-common, game | UPDATE | visual feedback |
| 26 | `CameraFollowSystem` | ember-core | LATE | follows the final position |
| 27 | `SpriteRenderSystem` (+ `TileMapRenderer` attached) | ember-core | RENDER | draws |
| 28 | `CollisionDebugSystem` | ember-core | RENDER | F3 collider view in dev builds |

Systems in different phases can be added in any order; the table lists them in run order for reading. Keep the
`addSystem` calls in one method, `GameplaySystems.install(...)`, so the order is visible in one place
([project structure](JAVA_PROJECT_STRUCTURE.md#5-scenesgameplay)).

## Services

Some objects are not entities: they are long-lived helpers that scenes and systems receive in constructors.

| Service | Owner | Scope | Responsibility |
| --- | --- | --- | --- |
| `Collision` | ember-core | one per gameplay scene | tile and box collision, queries |
| `HealthSystem` | kit-common | per scene (it is also a system) | the one way to damage and heal |
| `PrefabLibrary` (`context.prefabs()`) | ember-core | game | spawning entities from data |
| `Audio`, `Input`, `SaveStore`, `EventBus`, `Time` | ember-core | game | engine services from `EngineContext` |
| `GameSession` | game | one run (created by the menu, passed to scenes) | chosen character, current area, lives, run score |
| `ScoreKeeper` | game | per gameplay scene, reports to `GameSession` | score, combo, multiplier |
| `Progress` | game | loaded from and saved to a save slot | unlocked areas, best scores, collected secrets |
| `GameAudio` | game | per gameplay scene | maps game events to sounds |
| `Hud` | game | per gameplay scene | the HUD widgets, updated from events |

**Avoid static singletons.** Pass services through constructors. A `GameSession` is created by the menu and handed
to the gameplay scene's constructor; nothing reaches for a global.

## Scenes

```mermaid
stateDiagram-v2
    [*] --> MainMenuScene
    MainMenuScene --> CharacterSelectScene: Play
    MainMenuScene --> SettingsScene: Settings (push)
    SettingsScene --> MainMenuScene: Back (pop)
    CharacterSelectScene --> LevelSelectScene: choose
    LevelSelectScene --> GameplayScene: choose area level
    GameplayScene --> GameplayScene: next level / retry (replace)
    GameplayScene --> LevelSelectScene: quit, or after the results
    state GameplayScene {
        [*] --> Playing
        Playing --> Paused: pause
        Paused --> Playing: resume
        Playing --> LevelComplete: goal
        Playing --> GameOver: no lives
    }
```

Pause, game over and level complete are **overlays inside the gameplay scene**, because Ember2D runs only the top
scene of its stack: an overlay built in the same scene keeps the level visible under it. Details in
[SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md).

## What Ember2D does not provide

Found while studying the engine source; each gap is small and filled in this guide by game code. None needs an
engine change.

| Gap | Effect | Filled by | Chapter |
| --- | --- | --- | --- |
| The animation state machine drives **animation only**; there is no per-entity *gameplay* state | the player's HIT and DIE logic must live in game code | `PlayerControl` + `PlayerStateSystem` | [STATE_MACHINE.md](STATE_MACHINE.md) |
| `kit-platformer` does not apply `Damaged` knockback (the top-down kit does) | a hit player would not be pushed | `KnockbackSystem` | [COLLISION_AND_COMBAT.md](COLLISION_AND_COMBAT.md#7-knockback) |
| No stomp rule in the kits (the demo has one inside its `LevelSystem`) | jumping on enemies needs a rule | `Stompable` + `StompSystem` | [COLLISION_AND_COMBAT.md](COLLISION_AND_COMBAT.md#5-stomping) |
| `HitSystem` filters by `Team`, not by collision layers, and has no "owner" | a projectile cannot credit the enemy that fired it | `Team` for filtering, `Owner` component for credit | [COLLISION_AND_COMBAT.md](COLLISION_AND_COMBAT.md#6-projectiles-owners-and-teams) |
| No simple projectile mover outside `kit-bullets` | single arrows and fireballs need movement and wall checks | `Projectile` + `ProjectileSystem` (or `kit-bullets` for many) | [COLLISION_AND_COMBAT.md](COLLISION_AND_COMBAT.md#6-projectiles-owners-and-teams) |
| `PatrollerSystem` cannot be paused per entity | a patrolling enemy cannot stop to chase | `EnemyMotion` + behaviour systems for non-trivial enemies | [ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md) |
| `kit-ai`'s `Mover` has only a top-down implementation | behaviour trees cannot move platformer enemies yet | a small `PlatformerMover` if you adopt `kit-ai` | [ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md#8-when-to-use-kit-ai) |
| No prefab inheritance | enemy variants repeat shared components | separate small prefabs (Prefabs › **Duplicate...**); per-instance values in scene files; spawn overrides | [ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md#6-configuration-without-prefab-inheritance) |
| `HealthSystem.heal` publishes no event | the HUD would not see a heal | `PickupSystem` publishes `Healed` | [COLLECTIBLES_AND_SCORING.md](COLLECTIBLES_AND_SCORING.md) |
| No score, combo, currency or inventory in the kits | game rules | `ScoreKeeper`, `Wallet`, keys as world flags | [COLLECTIBLES_AND_SCORING.md](COLLECTIBLES_AND_SCORING.md) |
| `UiSkins.pixel` draws a generated skin; there is no loader for a sprite-sheet skin | pixel-art UI needs a skin built from your textures | `GameSkin` using libGDX `Skin` and `NinePatch` | [UI_ARCHITECTURE.md](UI_ARCHITECTURE.md) |
| Only the top scene runs and draws | a pushed pause scene would hide the level | overlays inside `GameplayScene` | [SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md) |

## Performance budget

A platformer screen rarely holds more than 100 active entities. Ember2D's Stress Lab (release build, desktop)
held 60 fps with about 124,000 animated sprites, 2,550 Box2D bodies and 385,000 entities running three logic
systems, so raw entity count is not your limit. The real risks on phones are:

- **Garbage:** `new` in `process()` (vectors, lists, lambdas capturing locals) causes collection hitches. Keep
  scratch objects in fields.
- **Draw calls:** sprites from many different textures break batching. Pack each area's art into an atlas, or keep
  textures grouped by `z` (the Stress Lab measured 163 draw calls for 300 alternating crates and balls, and 2 after
  grouping them).
- **Particles:** each running particle effect costs one draw call today. Keep effect counts modest on phones.
- **Per-frame queries:** cache what you can (an enemy re-checks line of sight a few times a second, not every step).

The [testing guidelines](TESTING_GUIDELINES.md#9-performance-checks) show how to measure.
