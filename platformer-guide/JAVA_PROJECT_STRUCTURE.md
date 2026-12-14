# Java Project Structure

Where every file of Hollow Peaks lives, what each class is responsible for, and why. The structure is
**feature-first**: a package per game feature (player, enemy, combat, ...), each holding that feature's components,
systems and events. You find everything about enemies in one place, and a package stays small enough to read.

## 1. Creating the project

### In the editor

Start the editor from the `ember2d-editor` repository root (Windows: `gradlew.bat`):

```
./gradlew :tools:editor:run
```

1. **Workspace** panel › **Open Repository** with the repository path.
2. **Create Game**: name `hollow-peaks`, package `com.hollowpeaks`, title `Hollow Peaks`, template **blank**, then
   **Create Game**. Problems lists every invalid field at once; nothing is written until all are valid.
3. The editor writes `projects/hollow-peaks/` (`core`, `desktop`, `android`), adds its three lines to
   `settings.gradle`, selects the new game and shows *Created hollow-peaks* in Task Output.
4. **Open ECS World** beside the game. From now on the Prefabs, Assets and Inspector panels show this game.

The same game from a terminal, if you prefer:

```
./gradlew newGame -PgameName=hollow-peaks -PgamePackage=com.hollowpeaks -PgameTitle="Hollow Peaks" -Ptemplate=blank
```

You get a game configuration class, a component setup, a `MainScene` that shows one scene file, an input file, a
manifest (with the font `font.pixel`) and an architecture test. Valid templates are `blank`, `platformer`, `shooter`,
`rpg` and `novel`. Start from **`blank`** to learn: you build every piece yourself, following this guide. Create a
second game with template **platformer** (name `platformer-ref`) as a working reference to read and run next to yours;
it is a renamed copy of `demos/demo-platformer`.

Gradle tasks of the game are under `:projects:hollow-peaks:` — for example
`./gradlew :projects:hollow-peaks:desktop:run` and `./gradlew :projects:hollow-peaks:core:test`. In the editor, `F5`
runs the game and the **Build** panel's **Tests** target runs the tests.

### In your IDE: add the kits

Open `projects/hollow-peaks/core/build.gradle` and replace the two commented kit lines:

```groovy
dependencies {
    testImplementation testFixtures(project(':ember-core'))
    api project(':ember-core')
    api project(':kits:kit-common')       // health, hitboxes, teams, pools, spawners, zones
    api project(':kits:kit-platformer')   // movement, patrol, moving platforms, ladders
    // api project(':kits:kit-bullets')   // later: boss bullet patterns
}
```

The comment above the `tiledTypes` task in that file still says `:demos:@NAME@`; for this game the task is
`./gradlew :projects:hollow-peaks:core:tiledTypes`. You rarely run it yourself: the editor runs it after every prefab
save.

Then, in the editor, press **Refresh schema** in the Inspector (or reopen the ECS World), so it knows the kits'
components (`PlatformerBody`, `Health`, `Hitbox`, ...).

## 2. The folder tree

```
projects/hollow-peaks/
├── releases/                                    builds the editor's Build panel kept, one folder per version
├── core/
│   ├── build.gradle
│   ├── assets/                                  data: no code
│   │   ├── manifest.json                        every asset ID (the editor updates it after imports and new files)
│   │   ├── input.json                           actions, axes, contexts, touch controls (editor: Input tab)
│   │   ├── data/
│   │   │   ├── characters.json                  the two playable characters
│   │   │   ├── areas.json                       areas, their levels, music, boss
│   │   │   ├── scoring.json                     points, combo window, bonuses
│   │   │   └── sounds.json                      game event -> sound IDs
│   │   ├── scenes/                              editor: Scene tab
│   │   │   ├── main.scene.json                  the blank template's start file (a test level is fine here)
│   │   │   └── levels/meadow_1.scene.json, ...  one scene file per level: map, placed entities, camera, music
│   │   ├── prefabs/                             editor: Prefabs panel
│   │   │   ├── player/fern.json, juno.json
│   │   │   ├── enemy/slime.json, pig.json, bat.json, archer.json, ...   (18)
│   │   │   ├── boss/king_slime.json, ...
│   │   │   ├── hazard/spikes.json, saw.json, fire_jet.json, ...
│   │   │   ├── pickup/coin.json, gem.json, heart.json, key_red.json, ...
│   │   │   ├── projectile/arrow.json, fireball.json, ...
│   │   │   └── level/checkpoint.json, goal.json, door_red.json, camera.json, arena_gate.json
│   │   ├── anim/                                *.clips.json (frames), *.asm.json (state machines); editor: Animation tab
│   │   ├── gfx/<area>/, gfx/characters/, gfx/enemies/, gfx/ui/
│   │   ├── maps/<area>/<area>_<n>.tmx, tilesets/*.tsx   editor: Map tab (file names unique: the ID is the file name)
│   │   ├── boss/<boss>.pattern.json             attack sequences (data-driven bosses)
│   │   ├── sfx/, music/, fonts/
│   │   ├── fx/                                  particle effects (*.p); editor: Particle tab
│   │   └── ui/skin.png, *.ui.json               nine-patch art; layouts (editor: UI Layout tab)
│   └── src/
│       ├── main/java/com/hollowpeaks/           code: see section 3
│       └── test/java/com/hollowpeaks/           headless tests mirroring the packages
├── desktop/                                     DesktopLauncher (generated; rarely touched)
└── android/                                     AndroidLauncher (generated; rarely touched)
```

## 3. The packages

```
com.hollowpeaks
├── HollowPeaksGame.java            EngineConfig: resolution, first scene, input, saves, components
├── GameComponents.java             ComponentSetup: registers every component for prefabs and Tiled
├── Layers.java                     collision layer bits (constants)
├── Teams.java                      team IDs (constants)
│
├── session/                        state that lives across scenes
│   ├── GameSession.java            chosen character, area, level, lives, run score (one run)
│   ├── Progress.java               unlocked areas, best scores, secrets (saved)
│   └── Characters.java, Areas.java data/*.json loaded into records
│
├── scenes/
│   ├── MainMenuScene.java
│   ├── CharacterSelectScene.java
│   ├── LevelSelectScene.java
│   ├── SettingsScene.java
│   └── gameplay/
│       ├── GameplayScene.java      composes: map, systems, HUD, audio, overlays
│       ├── GameplaySystems.java    the single place where systems are added, in order
│       ├── PauseOverlay.java
│       ├── LevelCompleteOverlay.java
│       └── GameOverOverlay.java
│
├── player/
│   ├── PlayerControl.java          component: character, gameplay state, timers
│   ├── PlayerState.java            enum: IDLE, RUN, JUMP, FALL, DASH, HIT, DIE (+ ATTACK, WALL_SLIDE)
│   ├── PlayerStateSystem.java      decides the state; drives animation parameters
│   ├── PlayerInputSystem.java      reads attack and ability input into intents
│   ├── MeleeAttack.java            component: a character ability
│   ├── PlayerAttackSystem.java     places and fires the attack hitbox
│   ├── Glide.java, GlideSystem.java   a character-specific ability (example)
│   └── PlayerStateChanged.java     event
│
├── combat/
│   ├── Stompable.java              component: can be stomped (bounce, damage)
│   ├── StompSystem.java
│   ├── KnockbackSystem.java        applies Damaged knockback to platformer and enemy bodies
│   ├── Projectile.java, ProjectileSystem.java
│   ├── Owner.java                  component: who fired or spawned this (for credit)
│   ├── DeathSystem.java            enemy deaths: animation, drops, despawn
│   ├── InvulnerabilityBlinkSystem.java
│   └── EnemyDefeated.java, PlayerDied.java   events
│
├── enemy/
│   ├── EnemyStats.java             component: score value, drop table, defeat animation
│   ├── EnemyMotion.java, EnemyMotionSystem.java   gravity, velocity, collision for enemies
│   ├── Senses.java, EnemySenseSystem.java         detection of the player
│   ├── behaviour/                  one component + one system per behaviour
│   │   ├── Walker.java  WalkerSystem.java
│   │   ├── Chaser.java  ChaserSystem.java
│   │   ├── Hopper.java  HopperSystem.java
│   │   ├── Flyer.java   FlyerSystem.java
│   │   ├── Swooper.java SwooperSystem.java
│   │   ├── PathFollower.java PathFollowerSystem.java
│   │   ├── Shooter.java ShooterSystem.java
│   │   ├── Charger.java ChargerSystem.java
│   │   └── Exploder.java ExploderSystem.java
│   └── EnemyFacing.java            helper: flip sprites to face movement or the player
│
├── boss/
│   ├── Boss.java                   component: name, phase thresholds, current phase
│   ├── BossPhaseSystem.java        health -> phase; publishes BossPhaseChanged
│   ├── BossPattern.java, BossPatternLibrary.java   attack sequences from JSON
│   ├── BossPatternSystem.java      runs pattern steps (move, fire, slam, summon, wait)
│   ├── KingSlimeSystem.java ...    one small controller per boss for unique mechanics
│   ├── BossArenaSystem.java        closes the arena, starts the fight, victory sequence
│   └── BossPhaseChanged.java, BossDefeated.java
│
├── hazard/
│   ├── TimedToggle.java, TimedToggleSystem.java   fire jets, retracting spikes, lasers
│   ├── Orbit.java, OrbitSystem.java               rotating blades, swinging maces
│   ├── Crumble.java, CrumbleSystem.java           falling platforms
│   ├── FallingRock.java, FallingRockSystem.java   triggered falling objects
│   └── (spikes, saws and projectile traps are data only: Hitbox, Team, Shooter, MovingPlatform)
│
├── pickup/
│   ├── Pickup.java, PickupSystem.java
│   ├── PowerUp.java, PowerUpSystem.java           timed effects (multiplier, shield, speed)
│   ├── PickedUp.java, Healed.java                 events
│   └── Secret.java                                component: a hidden collectible's save key
│
├── score/
│   ├── ScoreKeeper.java            score, combo, multiplier; listens to events
│   ├── ScoreRules.java             data/scoring.json as a record
│   └── ScoreChanged.java, ComboChanged.java       events
│
├── level/
│   ├── LevelLoader.java            a level's scene file -> map, entities, camera
│   ├── Checkpoint.java, CheckpointSystem.java
│   ├── Goal.java, GoalSystem.java
│   ├── LockedDoor.java, DoorSystem.java
│   ├── LevelCompleted.java, CheckpointReached.java   events
│   └── LevelTimer.java             component or service: time in level
│
├── audio/
│   └── GameAudio.java              subscribes to events, plays sounds and music
│
├── util/
│   └── AnimParams.java             writes animation parameters only when a definition declares them
│
└── ui/
    ├── GameSkin.java               builds the Scene2D skin from ui/skin.png nine-patches
    ├── Hud.java                    health, coins, score, timer; updated from events
    ├── BossBar.java                boss name and health bar
    └── Menus.java                  shared menu layout helpers
```

**Why feature packages and not `components/`, `systems/`, `events/` packages?** With 18 enemy behaviours, a
`systems/` package would hold 60 unrelated files and every change would touch three packages. Feature packages keep a
behaviour's component, system and event side by side, and Java's package-private visibility can hide helpers inside a
feature.

**Size guide.** Components: 3 to 15 fields. Systems: under 200 lines; split when a system handles two concerns.
Scenes: under 250 lines; move UI into `ui/` classes and system wiring into `GameplaySystems`.

## 4. The root classes, complete

### `HollowPeaksGame` [game]

```java
package com.hollowpeaks;

import com.hollowpeaks.scenes.MainMenuScene;
import com.hollowpeaks.scenes.PlayLevelScene;
import dev.ember2d.app.EngineConfig;

/** The game's engine configuration, shared by the desktop and Android launchers. */
public final class HollowPeaksGame {

    private static String version = "dev";

    private HollowPeaksGame() {
    }

    public static EngineConfig config(boolean devMode) {
        return config(devMode, "dev");
    }

    /** {@code version} comes from the launcher (the root build.gradle's version), as in the blank template. */
    public static EngineConfig config(boolean devMode, String version) {
        HollowPeaksGame.version = version == null || version.isBlank() ? "dev" : version;
        EngineConfig config = new EngineConfig();
        config.virtualWidth = 384;              // 24 x 13.5 tiles of 16 px: a classic platformer view
        config.virtualHeight = 216;
        config.pixelsPerUnit = 16f;
        config.backgroundColor.set(0.09f, 0.08f, 0.14f, 1f);
        config.firstScene = MainMenuScene::new;
        config.sceneForFile = PlayLevelScene::new;   // the editor's Play This Scene (Ctrl+F5) starts at a level file
        config.inputBindings = "input";         // assets/input.json, by manifest ID
        config.components = new GameComponents();
        config.saveFolder = "hollow-peaks";
        config.saveSlots = 3;
        config.saveVersion = 1;
        config.devMode = devMode;
        return config;
    }

    public static String version() {
        return version;
    }
}
```

Keep the blank template's `config(devMode, version)` signature: its desktop and Android launchers call it.

### `PlayLevelScene` [game]: Play This Scene

When you press `Ctrl+F5` in the editor with a level's scene file open, the game starts with
`config.sceneForFile.apply("scene.levels.meadow_1")` instead of the main menu. A level needs a `GameSession` (areas,
progress, a character), which the menus normally build, so this small scene builds one and hands over:

```java
package com.hollowpeaks.scenes;

import com.badlogic.gdx.utils.JsonValue;
import com.hollowpeaks.session.Progress;
import com.hollowpeaks.scenes.gameplay.GameplayScene;
import com.hollowpeaks.session.Areas;
import com.hollowpeaks.session.GameSession;
import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Scene;
import dev.ember2d.core.Log;

/** Starts the level whose scene file has this ID, as Fern, with the progress of save slot 0 (dev runs). */
public final class PlayLevelScene extends Scene {

    private static final Log LOG = Log.get("play");
    private final String sceneId;

    public PlayLevelScene(String sceneId) {
        this.sceneId = sceneId;
    }

    @Override
    protected void enter(EngineContext ctx) {
        Areas areas = Areas.parse(ctx.assets().get("data.areas", JsonValue.class));
        Areas.Level level = areas.levelForScene(sceneId);
        if (level == null) {                             // a menu or test scene file: no level uses it
            LOG.info(sceneId + " is not a level in data/areas.json; starting at the main menu");
            ctx.scenes().replace(new MainMenuScene());
            return;
        }
        Progress progress = Progress.load(ctx.saves(), ctx.flags(), MainMenuScene.SLOT);
        ctx.scenes().replace(new GameplayScene(new GameSession(areas, progress, "fern", level.id())));
    }
}
```

`replace` inside `enter` is fine: scene changes are queued and happen after this frame. Change `"fern"` to `"juno"`
to test the other character. Release builds ignore Play This Scene.

### `GameComponents` [game]

Every component that prefabs or Tiled may name must be registered here, except the engine's own, which
`ComponentRegistry` registers itself: `Transform`, `Sprite`, `Text`, `Collider`, `Actor`, `Solid`, `Animator`,
`AnimationStateMachine` and `ParticleSource`. Forgetting one gives a clear error when the prefab loads.

```java
package com.hollowpeaks;

import com.hollowpeaks.audio.AmbientSound;
import com.hollowpeaks.boss.*;
import com.hollowpeaks.combat.Knockable;
import com.hollowpeaks.combat.Owner;
import com.hollowpeaks.combat.Projectile;
import com.hollowpeaks.combat.Stompable;
import com.hollowpeaks.enemy.EnemyMotion;
import com.hollowpeaks.enemy.EnemyStats;
import com.hollowpeaks.enemy.Senses;
import com.hollowpeaks.enemy.behaviour.*;
import com.hollowpeaks.hazard.*;
import com.hollowpeaks.level.*;
import com.hollowpeaks.pickup.*;
import com.hollowpeaks.player.*;
import dev.ember2d.camera.CameraFollow;
import dev.ember2d.data.ComponentRegistry;
import dev.ember2d.data.ComponentSetup;
import dev.ember2d.kit.common.CommonKit;
import dev.ember2d.kit.platformer.PlatformerKit;

public final class GameComponents implements ComponentSetup {

    @Override
    public void register(ComponentRegistry registry) {
        PlatformerKit.register(registry);   // PlatformerBody, Patroller, MovingPlatform, Ladder
        CommonKit.register(registry);       // Health, Team, Hitbox, Hurtbox, Lifetime, TriggerZone, Spawner, HitFlash
        registry.register(CameraFollow.class, CameraFollow::new)
                // player
                .register(PlayerControl.class, PlayerControl::new)
                .register(MeleeAttack.class, MeleeAttack::new)
                .register(Glide.class, Glide::new)
                // combat
                .register(Stompable.class, Stompable::new)
                .register(Projectile.class, Projectile::new)
                .register(Owner.class, Owner::new)
                .register(Knockable.class, Knockable::new)
                // enemies
                .register(EnemyStats.class, EnemyStats::new)
                .register(EnemyMotion.class, EnemyMotion::new)
                .register(Senses.class, Senses::new)
                .register(Walker.class, Walker::new)
                .register(Chaser.class, Chaser::new)
                .register(Hopper.class, Hopper::new)
                .register(Flyer.class, Flyer::new)
                .register(Swooper.class, Swooper::new)
                .register(PathFollower.class, PathFollower::new)
                .register(Shooter.class, Shooter::new)
                .register(Charger.class, Charger::new)
                .register(Exploder.class, Exploder::new)
                .register(Shield.class, Shield::new)
                // bosses
                .register(Boss.class, Boss::new)
                .register(BossRun.class, BossRun::new)
                .register(ArenaGate.class, ArenaGate::new)
                .register(ArenaBounds.class, ArenaBounds::new)
                .register(KingSlime.class, KingSlime::new)
                // hazards
                .register(TimedToggle.class, TimedToggle::new)
                .register(Orbit.class, Orbit::new)
                .register(Crumble.class, Crumble::new)
                .register(FallingRock.class, FallingRock::new)
                .register(Armable.class, Armable::new)
                // pickups and level
                .register(Pickup.class, Pickup::new)
                .register(PowerUp.class, PowerUp::new)
                .register(Secret.class, Secret::new)
                .register(PlayerStart.class, PlayerStart::new)
                .register(Checkpoint.class, Checkpoint::new)
                .register(Goal.class, Goal::new)
                .register(LockedDoor.class, LockedDoor::new)
                // audio
                .register(AmbientSound.class, AmbientSound::new);
    }
}
```

### `Layers` and `Teams` [game]

Two separate ideas, kept in two classes:

- **Collision layers** (`Collider.layer`, a bit index 0 to 31, and `Collider.mask`) decide what *moves into* what
  and which actors a trigger notices.
- **Teams** (`kit-common` `Team.id`) decide who *damages* whom: a `Hitbox` never hurts a `Hurtbox` of its own team.

```java
package com.hollowpeaks;

/** Collider layer bits (Collider.layer is a bit index; masks are bit sets). */
public final class Layers {
    public static final int TERRAIN = 0;       // the tile grid is added with layer 0
    public static final int PLAYER = 1;
    public static final int ENEMY = 2;
    public static final int PICKUP = 3;
    public static final int HAZARD = 4;
    public static final int PLATFORM = 5;      // moving and falling platforms (Solid)
    public static final int PROJECTILE = 6;
    public static final int ZONE = 7;          // checkpoints, goals, arena gates

    /** A mask with the given layers. */
    public static int mask(int... layers) {
        int m = 0;
        for (int layer : layers) {
            m |= 1 << layer;
        }
        return m;
    }

    private Layers() {
    }
}
```

```java
package com.hollowpeaks;

/** kit-common Team IDs: hitboxes never hurt their own team. */
public final class Teams {
    public static final int NEUTRAL = 0;   // entities without a Team
    public static final int PLAYER = 1;
    public static final int HOSTILE = 2;   // enemies, bosses, hazards, enemy projectiles

    private Teams() {
    }
}
```

In JSON the values are numbers, so write a comment table in your prefab folder's README: layer 1 is the player, mask
`2` means "only the player" (bit 1), mask `3` means terrain and player, and so on. The
[collision chapter](COLLISION_AND_COMBAT.md#1-layers-masks-and-teams) has the full matrix.

## 5. `scenes/gameplay`

### `GameplaySystems` [game]: the order in one place

```java
package com.hollowpeaks.scenes.gameplay;

import com.hollowpeaks.audio.AmbientSoundSystem;
import com.hollowpeaks.boss.*;
import com.hollowpeaks.combat.*;
import com.hollowpeaks.enemy.*;
import com.hollowpeaks.enemy.behaviour.*;
import com.hollowpeaks.hazard.*;
import com.hollowpeaks.level.*;
import com.hollowpeaks.pickup.*;
import com.hollowpeaks.player.*;
import com.hollowpeaks.session.Areas;
import com.hollowpeaks.util.AnimParams;
import com.badlogic.gdx.math.Rectangle;
import dev.ember2d.animation.*;
import dev.ember2d.app.EngineContext;
import dev.ember2d.camera.CameraFollowSystem;
import dev.ember2d.collision.Collision;
import dev.ember2d.collision.CollisionDebugSystem;
import dev.ember2d.collision.CollisionSystem;
import dev.ember2d.ecs.World;
import dev.ember2d.kit.common.*;
import dev.ember2d.kit.platformer.*;
import dev.ember2d.render.SpriteRenderSystem;
import dev.ember2d.tilemap.TileMap;

/**
 * Adds every gameplay system in run order (ARCHITECTURE.md, "The system order"). Keeping the order in one method
 * makes it reviewable; a system added in the wrong place is the most common cause of one-frame-late bugs.
 */
final class GameplaySystems {

    /** What the scene needs to keep after installing. */
    record Installed(Collision collision, HealthSystem health, SpriteRenderSystem sprites, AnimParams anim,
            CheckpointSystem checkpoints, GoalSystem goal) {
    }

    /**
     * @param map     the level's map (from the scene file, {@code LoadedScene.map()})
     * @param sprites the sprite system the scene file's map is already drawn through; added here in its RENDER place
     */
    static Installed install(World world, EngineContext ctx, TileMap map, Areas.Level level,
            SpriteRenderSystem sprites) {
        Collision collision = new Collision(world, ctx.events());
        collision.addTileGrid(map.collision(), 0);   // terrain on layer 0 (Layers.TERRAIN)
        HealthSystem health = new HealthSystem(world, ctx.events());
        AnimParams anim = new AnimParams();

        // ---- FIXED: movement ----
        world.addSystem(new MovingPlatformSystem(world, collision));
        world.addSystem(new CrumbleSystem(world, collision, ctx.events()));
        world.addSystem(new PlayerInputSystem(world, ctx.input()));
        world.addSystem(new GlideSystem(world, ctx.input()));          // abilities adjust the body before it moves
        world.addSystem(new PlatformerSystem(world, collision, ctx.input(), ctx.events()));
        world.addSystem(new EnemySenseSystem(world, collision));
        world.addSystem(new WalkerSystem(world, collision));
        world.addSystem(new ChaserSystem(world));
        world.addSystem(new HopperSystem(world, ctx.events()));
        world.addSystem(new FlyerSystem(world));
        world.addSystem(new SwooperSystem(world));
        world.addSystem(new PathFollowerSystem(world));
        world.addSystem(new ShooterSystem(world, ctx.prefabs(), ctx.events(), anim));
        world.addSystem(new ChargerSystem(world));
        world.addSystem(new ExploderSystem(world, collision, health, ctx.prefabs(), ctx.events()));
        world.addSystem(new PatrollerSystem(world, collision));
        world.addSystem(new EnemyMotionSystem(world, collision));
        world.addSystem(new ProjectileSystem(world, collision, ctx.events()));
        world.addSystem(new BossPhaseSystem(world, ctx.events()));
        world.addSystem(new BossPatternSystem(world, new BossPatternLibrary(ctx.assets()), ctx.prefabs(),
                ctx.events(), anim, ctx.renderer().camera(), new BossMarks(map, ctx.renderer().pixelsPerUnit())));
        world.addSystem(new ArmableSystem(world, ctx.events()));
        world.addSystem(new TimedToggleSystem(world, ctx.events(), anim));
        world.addSystem(new OrbitSystem(world));
        world.addSystem(new FallingRockSystem(world, collision, ctx.events()));
        world.addSystem(new CollisionSystem(world, collision));          // after ALL movement
        world.addSystem(new TriggerZoneSystem(world, ctx.events()));

        // ---- FIXED: combat and rules ----
        world.addSystem(new PlayerAttackSystem(world, ctx.events()));
        world.addSystem(new ShieldSystem(world));                       // between the attack and HitSystem
        world.addSystem(new StompSystem(world, collision, health, ctx.events()));
        world.addSystem(new HitSystem(world, health));
        world.addSystem(health);
        world.addSystem(new KnockbackSystem(world, ctx.events()));
        world.addSystem(new PlayerStateSystem(world, ctx.events()));
        world.addSystem(new DeathSystem(world, ctx.prefabs(), ctx.events(), anim, ctx.time()));
        world.addSystem(new PickupSystem(world, health, ctx.prefabs(), ctx.events()));
        world.addSystem(new PowerUpSystem(world, collision, ctx.events()));
        CheckpointSystem checkpoints = new CheckpointSystem(world, ctx.events());
        world.addSystem(checkpoints);
        world.addSystem(new DoorSystem(world, ctx.events()));
        GoalSystem goal = new GoalSystem(world, ctx.events(), level.parSeconds());
        world.addSystem(goal);
        world.addSystem(new OutOfBoundsSystem(world, health, map.bounds(new Rectangle()).y));
        world.addSystem(new BossArenaSystem(world, ctx.events()));

        // ---- UPDATE: timers and presentation ----
        world.addSystem(new LifetimeSystem(world));
        world.addSystem(new SpawnerSystem(world, ctx.prefabs(), ctx.events()));
        AnimationLibrary clips = new AnimationLibrary(ctx.assets());
        world.addSystem(new AsmSystem(world, new AsmLibrary(ctx.assets(), clips), ctx.events()));
        world.addSystem(new AnimationSystem(world, clips, ctx.events()));
        world.addSystem(new HitFlashSystem(world, ctx.events()));
        world.addSystem(new InvulnerabilityBlinkSystem(world));

        // ---- LATE and RENDER ----
        world.addSystem(new CameraFollowSystem(world, ctx.renderer().camera(), ctx.time()));
        world.addSystem(new AmbientSoundSystem(world, ctx.audio(), ctx.renderer().camera()));
        world.addSystem(sprites);                                       // SceneLoader attached the map renderer
        world.addSystem(new CollisionDebugSystem(world, collision, ctx.debug(), ctx.renderer()));
        return new Installed(collision, health, sprites, anim, checkpoints, goal);
    }

    private GameplaySystems() {
    }
}
```

You do not write all of this on day one. The [roadmap](DEVELOPMENT_ROADMAP.md) adds systems phase by phase; this is
where the list ends up.

## 6. Class responsibility reference

For each feature: the classes, what each one owns, and why the responsibility sits there.

### Player ([PLAYER_DEVELOPMENT.md](PLAYER_DEVELOPMENT.md))

| Class | Kind | Responsibility | Why here |
| --- | --- | --- | --- |
| `PlatformerBody` [Ember2D] | component | movement tuning and velocity | the kit already moves bodies well |
| `PlatformerSystem` [Ember2D] | system | running, jumping, dash, wall jump, ladders | do not rewrite movement |
| `PlayerControl` [game] | component | character ID, gameplay state, hurt and death timers | the one place the player's gameplay state lives |
| `PlayerStateSystem` [game] | system | picks IDLE/RUN/.../DIE each step; locks input when hurt; sets animation parameters | gameplay state is a rule, so it is a system |
| `PlayerInputSystem` [game] | system | turns "attack pressed" into `MeleeAttack.requested` | keeps input reading out of combat code |
| `MeleeAttack` + `PlayerAttackSystem` [game] | ability | timing and hitbox of an attack | an ability is optional: only characters that have it get the component |

### Combat ([COLLISION_AND_COMBAT.md](COLLISION_AND_COMBAT.md))

| Class | Responsibility |
| --- | --- |
| `Health`, `HealthSystem` [Ember2D] | hit points, invulnerability, `Damaged` and `Died` events; the **only** way to deal damage |
| `Hitbox`, `Hurtbox`, `Team`, `HitSystem` [Ember2D] | overlap damage between teams |
| `Stompable` + `StompSystem` [game] | the stomp rule |
| `KnockbackSystem` [game] | pushes bodies on `Damaged` |
| `Projectile` + `ProjectileSystem` [game] | moves projectiles, stops at walls |
| `Owner` [game] | who spawned an entity, to credit kills |
| `DeathSystem` [game] | death animation, drops, score event, despawn for enemies |

### Enemies ([ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md))

| Class | Responsibility |
| --- | --- |
| `EnemyStats` [game] | score value, drops, defeat clip: what every enemy has |
| `EnemyMotion` + `EnemyMotionSystem` [game] | the one place enemies move with gravity and collision |
| `Senses` + `EnemySenseSystem` [game] | is the player near, visible, on which side |
| behaviour components + systems [game] | each one decides one kind of movement or attack by writing `EnemyMotion` or spawning |

### Remaining features

| Feature | Classes | Chapter |
| --- | --- | --- |
| Bosses | `Boss`, `BossPhaseSystem`, `BossPattern*`, one controller per boss, `BossArenaSystem` | [BOSS_SYSTEM.md](BOSS_SYSTEM.md) |
| Traps | `TimedToggle`, `Orbit`, `Crumble`, `FallingRock` and their systems | [TRAP_AND_HAZARD_SYSTEM.md](TRAP_AND_HAZARD_SYSTEM.md) |
| Pickups, score | `Pickup`, `PowerUp`, `Secret`, `ScoreKeeper`, `Progress` | [COLLECTIBLES_AND_SCORING.md](COLLECTIBLES_AND_SCORING.md) |
| Levels | `LevelLoader`, `Checkpoint`, `Goal`, `LockedDoor` and systems | [LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md) |
| Screens | scenes and overlays | [SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md) |
| UI | `GameSkin`, `Hud`, `BossBar` | [UI_ARCHITECTURE.md](UI_ARCHITECTURE.md) |
| Audio | `GameAudio` | [AUDIO_SYSTEM.md](AUDIO_SYSTEM.md) |

## 7. Entity creation and lifecycle

```mermaid
sequenceDiagram
    participant Tiled as Tiled map
    participant MS as MapSpawner
    participant PL as PrefabLibrary
    participant W as World
    participant Sys as Systems
    Tiled->>MS: object class "enemy/slime", name, properties
    MS->>PL: spawn(world, "enemy/slime", x, y)
    PL->>W: create(), add Transform + prefab components
    MS->>W: apply Tiled property overrides, references
    PL-->>Sys: EntitySpawned (event)
    loop every step
        Sys->>W: family iteration: read and write components
    end
    Sys->>W: Despawn.despawn(world, e) on death (pooled entities return to their pool)
    Note over W: scene exit clears the whole world
```

Ways to create an entity, from most to least preferred:

1. **Placed in the level** (enemies, pickups, hazards, checkpoints): in the editor's Scene View as scene entities
   with a **Prefab** (`SceneSpawner`), or as objects of the map's `entities` layer in Tiled (`MapSpawner`).
   `SceneLoader` spawns both when the level's scene file loads.
2. **Spawned from a prefab in code** (projectiles, drops, summoned enemies): `ctx.prefabs().spawn(world, id, x, y)`.
3. **Pooled** when many spawn per second (projectiles, coins from a chest): `EntityPool.ofPrefab(world, prefabs,
   "projectile/arrow", 16)`, then `pool.obtain(x, y)`; `Despawn.despawn` returns them.
4. **Built in Java** (rare: debug markers, test fixtures): `world.create()` and `world.add(...)`.

**No factory classes are needed** for most entities: the prefab *is* the factory. Write a small factory method only
when spawning needs logic (aiming a projectile, copying a team), and keep it next to the system that uses it (for
example `ShooterSystem.fire(...)`).

**Ending an entity:** call `Despawn.despawn(world, e)` [Ember2D, kit-common] rather than `world.destroy(e)`. It
destroys normal entities and returns pooled ones to their pool, so code does not care which kind it ended.

## 8. Configuration-driven creation

| What changes between instances | Where it lives |
| --- | --- |
| a whole entity kind (slime vs bat) | a prefab file |
| one placed instance (this slime has 4 HP, this platform moves 10 tiles) | the scene entity's Inspector fields (only the changed values are saved), or a Tiled custom property such as `Health.max = 4` |
| one spawned instance from code | `prefabs.spawn(world, id, x, y, Map.of("Projectile.speed", 9f))` |
| a game rule shared by many entities (points per coin, combo window) | `data/scoring.json`, loaded into a record |
| per-character tuning | the character's prefab (`prefabs/player/juno.json`) plus `data/characters.json` |

Prefabs, maps and scene files hot-reload in dev builds: save a file in the editor while the game runs (`F5`) and
the scene restarts with the change.
