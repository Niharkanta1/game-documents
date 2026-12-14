# Testing Guidelines

ECS makes games unusually testable: systems are plain classes over plain data, and the fixed step is
deterministic. Most of Hollow Peaks can be tested **headless** (no window, no GPU), the way Ember2D's own demos are
tested. This chapter gives the harness, a test for each kind of system, data tests, architecture tests, performance
checks, and the manual checklists that tests cannot replace.

## 1. The test pyramid for this game

| Level | What | Speed | Examples |
| --- | --- | --- | --- |
| Unit | pure functions and single components | milliseconds | `PlayerStateSystem.decide`, `ScoreRules.parse`, `Keyring`, `EnemyMotionSystem.approach` |
| System | one or a few systems on a small world | milliseconds | stomping, knockback, a Walker turning at a ledge, a pickup collected once |
| Scenario | many systems on a small level, scripted input, many steps | under a second | "jump on three slimes in a row gives the chain bonus", "a boss reaches phase 2 at 66 %" |
| Data | every JSON and map file validates | seconds | every prefab names registered components, every map has a start and a goal |
| Architecture | package rules | seconds | gameplay never imports UI |
| Manual | feel, look, sound, devices | minutes | the checklists at the end |

Write the unit and system tests as you build each feature; they cost minutes and catch most regressions.

## 2. Setup

`core/build.gradle` (the generated project already has the first line):

```groovy
dependencies {
    testImplementation testFixtures(project(':ember-core'))   // JUnit 5, ArchUnit, Ember2D's architecture rules
    // AssertJ comes from the root build.gradle for every project
}
```

Tests live in `core/src/test/java/com/hollowpeaks/...`, mirroring the main packages. Run them with
`./gradlew :projects:hollow-peaks:core:test`, and everything with `./gradlew build`. In the editor, the **Build**
panel's **Tests** target runs the same task and shows the output; Task Output keeps it.

## 3. The headless harness

One small class builds a world exactly as the game does, minus rendering, with scripted input. Ember2D's own demo
tests use the same pieces: `World(false)`, `DefaultEventBus(false)` and `TimeState(1/60)` from the engine's internal
packages (allowed in tests), and a proxy `Input`.

```java
package com.hollowpeaks.testing;

import com.badlogic.gdx.math.Vector2;
import com.hollowpeaks.Layers;
import dev.ember2d.collision.Collision;
import dev.ember2d.collision.TileGrid;
import dev.ember2d.core.Phase;
import dev.ember2d.core.internal.TimeState;
import dev.ember2d.ecs.World;
import dev.ember2d.event.internal.DefaultEventBus;
import dev.ember2d.input.Input;
import java.lang.reflect.Proxy;
import java.util.ArrayList;
import java.util.List;

/** A headless gameplay world: a tile floor, collision, scripted input, captured events, fixed steps. */
public final class TestWorld {

    public static final float DT = 1f / 60f;

    public final World world = new World(false);
    public final DefaultEventBus events = new DefaultEventBus(false);
    public final TimeState time = new TimeState(DT);
    public final TileGrid grid;
    public final Collision collision;
    public final ScriptedInput input = new ScriptedInput();
    private final List<Object> published = new ArrayList<>();

    /** A width x height grid with a solid floor row at y = 0 (its top at y = 1). */
    public TestWorld(int width, int height) {
        grid = new TileGrid(width, height, 1f, 1f);
        for (int x = 0; x < width; x++) {
            grid.setSolid(x, 0, true);
        }
        collision = new Collision(world, events);
        collision.addTileGrid(grid, Layers.TERRAIN);
        events.monitor(published::add);                      // every published event, in order
    }

    /** Runs n fixed steps (gameplay phases only, as the engine's loop does each fixed step). */
    public void steps(int n) {
        for (int i = 0; i < n; i++) {
            world.runPhase(Phase.FIXED, time);
            input.endStep();
        }
    }

    /** Runs a full frame including UPDATE (animation state machines, lifetimes). */
    public void frame() {
        world.runPhase(Phase.INPUT, time);
        world.runPhase(Phase.FIXED, time);
        world.runPhase(Phase.UPDATE, time);
        world.runPhase(Phase.LATE, time);
        input.endStep();
    }

    @SuppressWarnings("unchecked")
    public <E> List<E> events(Class<E> type) {
        List<E> out = new ArrayList<>();
        for (Object o : published) {
            if (type.isInstance(o)) {
                out.add((E) o);
            }
        }
        return out;
    }

    /** Input driven by the test: hold axes and buttons; justPressed fires once per press. */
    public static final class ScriptedInput {
        public float moveX;
        public float moveY;
        private final java.util.Set<String> held = new java.util.HashSet<>();
        private final java.util.Set<String> previous = new java.util.HashSet<>();

        public void press(String action) { held.add(action); }
        public void release(String action) { held.remove(action); }

        void endStep() {
            previous.clear();
            previous.addAll(held);
        }

        public Input input() {
            return (Input) Proxy.newProxyInstance(Input.class.getClassLoader(), new Class<?>[] {Input.class},
                    (proxy, method, args) -> switch (method.getName()) {
                        case "pressed" -> held.contains((String) args[0]);
                        case "justPressed" -> held.contains((String) args[0]) && !previous.contains((String) args[0]);
                        case "justReleased" -> !held.contains((String) args[0]) && previous.contains((String) args[0]);
                        case "axis2" -> ((Vector2) args[1]).set(moveX, moveY);
                        case "axis" -> moveX;
                        case "hasAction" -> true;
                        case "topContext" -> "gameplay";
                        default -> method.getReturnType() == boolean.class ? false
                                : method.getReturnType() == float.class ? 0f
                                : method.getReturnType() == int.class ? 0 : null;
                    });
        }
    }
}
```

`EventBus.monitor` [Ember2D] sees every published event, which makes "was X published?" assertions trivial.
Entities in tests are built in Java (no asset manager): write small builder methods next to the tests, mirroring the
prefabs.

```java
/** A player like the prefab, minus rendering. */
static int player(TestWorld t, float x, float y) {
    World w = t.world;
    int p = w.create();
    w.add(p, new Transform()).teleport(x, y);
    Collider c = w.add(p, new Collider());
    c.box.set(-0.375f, 0f, 0.75f, 1.25f);
    c.layer = Layers.PLAYER;
    c.mask = Layers.mask(Layers.TERRAIN, Layers.PLATFORM);
    w.add(p, new Actor());
    w.add(p, new PlatformerBody());
    Health h = w.add(p, new Health());
    h.max = 6;
    w.add(p, new Hurtbox());
    w.add(p, new Team()).id = Teams.PLAYER;
    w.add(p, new PlayerControl());
    return p;
}
```

## 4. Testing a state machine

`PlayerStateSystem.decide` is pure, so a table covers it without a world:

```java
class PlayerStateRulesTest {

    static PlayerControl control(PlayerState state, float time) {
        PlayerControl pc = new PlayerControl();
        pc.state = state;
        pc.stateTime = time;
        return pc;
    }

    @Test
    void deathBeatsEverything() {
        PlayerControl pc = control(PlayerState.HIT, 0.1f);
        pc.deathRequested = true;
        pc.hurtRequested = true;
        assertThat(PlayerStateSystem.decide(pc, new PlatformerBody())).isEqualTo(PlayerState.DIE);
    }

    @Test
    void hitLastsHurtSecondsThenMovementDecides() {
        PlayerControl pc = control(PlayerState.HIT, 0.2f);
        pc.hurtSeconds = 0.4f;
        assertThat(PlayerStateSystem.decide(pc, new PlatformerBody())).isEqualTo(PlayerState.HIT);
        pc.stateTime = 0.41f;
        assertThat(PlayerStateSystem.decide(pc, new PlatformerBody())).isNotEqualTo(PlayerState.HIT);
    }

    @Test
    void dieIsFinal() {
        assertThat(PlayerStateSystem.decide(control(PlayerState.DIE, 10f), new PlatformerBody()))
                .isEqualTo(PlayerState.DIE);
    }
}
```

`PlatformerBody.grounded()` is set only by `PlatformerSystem` (its field is package-private), so movement states
(IDLE, RUN, JUMP, FALL) are best tested through a system test that runs real steps:

```java
@Test
void jumpThenFallThenLand() {
    TestWorld t = new TestWorld(30, 10);
    t.world.addSystem(new PlatformerSystem(t.world, t.collision, t.input.input(), t.events));
    t.world.addSystem(new PlayerStateSystem(t.world, t.events));
    int p = player(t, 5f, 1f);
    t.steps(2);
    assertThat(t.world.get(p, PlayerControl.class).state).isEqualTo(PlayerState.IDLE);

    t.input.press("jump");
    t.steps(3);
    assertThat(t.world.get(p, PlayerControl.class).state).isEqualTo(PlayerState.JUMP);

    t.input.release("jump");
    t.steps(60);                                              // up, down, landed
    assertThat(t.events(PlayerStateChanged.class)).extracting(PlayerStateChanged::to)
            .containsSubsequence(PlayerState.JUMP, PlayerState.FALL, PlayerState.IDLE);
}
```

## 5. System tests for combat

```java
class StompTest {

    final TestWorld t = new TestWorld(30, 10);
    final HealthSystem health = new HealthSystem(t.world, t.events);

    StompTest() {
        t.world.addSystem(new PlatformerSystem(t.world, t.collision, t.input.input(), t.events));
        t.world.addSystem(new CollisionSystem(t.world, t.collision));
        t.world.addSystem(new StompSystem(t.world, t.collision, health, t.events));
        t.world.addSystem(new HitSystem(t.world, health));
        t.world.addSystem(health);
    }

    @Test
    void landingOnASlimeDefeatsItBouncesThePlayerAndDoesNotHurtThem() {
        int slime = slime(t, 5f, 1f);                         // contact hitbox, Stompable, 1 HP, team 2
        int p = player(t, 5f, 4f);                            // above it, falling
        t.steps(40);
        assertThat(t.world.get(slime, Health.class).dead).isTrue();
        assertThat(t.events(Stomped.class)).hasSize(1);
        assertThat(t.world.get(p, Health.class).current).as("no contact damage").isEqualTo(6);
    }

    @Test
    void walkingIntoASlimeHurtsThePlayer() {
        int slime = slime(t, 6f, 1f);
        int p = player(t, 4f, 1f);
        t.input.moveX = 1f;
        t.steps(40);
        assertThat(t.world.get(p, Health.class).current).isLessThan(6);
        assertThat(t.world.get(slime, Health.class).dead).isFalse();
    }
}
```

The same shape tests knockback (velocity after `Damaged`), projectiles (stop at a wall built with
`t.grid.setSolid(x, y, true)`; never hurt their own team), pickups (collected once even with two overlapping
triggers), crumbling platforms (the player falls after `shakeSeconds`), the falling rock (triggers only below,
respawns), and each enemy behaviour (a Walker turns at a wall and at a ledge; a Shooter fires only when it sees the
player; an Exploder damages everything in range).

## 6. Scenario tests

Longer scripts that check rules working together:

```java
@Test
void threeStompsWithoutLandingGiveTheChainBonus() {
    // three slimes in a staircase, the player bouncing from one to the next
    // assert: ScoreChanged events include stompChainBonus x1 and x2
}

@Test
void bossEntersPhaseTwoAtTwoThirdsAndBecomesBrieflyInvulnerable() {
    // a Boss with phaseThresholds [0.66], Health 30; damage it 11 times through HealthSystem
    // assert: BossPhaseChanged(0 -> 1) once; invulnerableLeft >= phaseTransitionSeconds right after
}
```

Keep scenarios few and meaningful; they are the slowest tests and the hardest to maintain.

## 7. Data tests

Content errors are the most common bugs in a data-driven game. Test the data the way the engine's demos do:

| Test | How |
| --- | --- |
| Every level in `areas.json` names a scene file in the manifest | read `areas.json` and `manifest.json`; each `scene` is an entry of type `scene` |
| Every level's scene file has one `level/start`, one `level/goal` and a map | parse each `scenes/levels/*.scene.json`: `settings.map` is set, and its entities' `prefab` values include `level/start` and `level/goal` once each |
| Every map's objects name an existing prefab | parse the `.tmx` XML (like the platformer demo's `LevelMapTest`) and check classes against `manifest.json` |
| Every prefab names registered components and existing fields | read each prefab's JSON; compare component names with `new GameComponents()` registered into a `ComponentRegistry` (`registry.contains(name)`, `registry.fields(name)`) |
| `areas.json`, `scoring.json`, `sounds.json` parse | call `Areas.parse`, `ScoreRules.parse`, `new SoundBank(...)` on the files (libGDX `JsonReader` works headless) |
| Every sound cue's IDs exist in the manifest | read `sounds.json` and `manifest.json` |
| Every `.asm.json` declares the parameters shared systems write | `hurt`, `dead` for enemies; `state` for players |
| Boss patterns use known steps | parse each pattern; check each `"do"` against the list in `BossPatternSystem` |

The asset manifest itself is checked by the engine's tools (`assetManifest` reports missing and unlisted files).

**What the editor checks for you** (keep these at zero before a commit; they are not a substitute for the tests
above, which also run on a build server):

| Check | Where |
| --- | --- |
| prefab fields and types, unknown fields, old prefab versions | Prefabs panel marks, Problems |
| scene files: unknown components, missing prefabs and assets | Problems while the scene is open; Scene View draws missing art magenta |
| clip sets and state machines the game would refuse | Animation tab, *The game will refuse this file* |
| layouts, input bindings, touch controls off the safe area | UI Layout and Input tabs, Problems |
| sound formats and sizes for Android | Audio panel |
| missing files, IDs the manifest lacks, the component schema, build prerequisites | **Project Health** (whole game) |

### Saves

`Progress` is tested with an in-memory store, as the demo does:

```java
final MemorySaveFiles files = new MemorySaveFiles();                     // dev.ember2d.save.internal
FileSaveStore store() { return new FileSaveStore(files, 3, 1, () -> 0L); }

@Test
void completingALevelUnlocksTheNextAndSurvivesReload() {
    WorldFlags flags = new WorldFlags(null);
    Progress p = Progress.load(store(), flags, 0);
    p.levelCompleted("meadow.1", "meadow.2", 1200, 80f);
    p.addSecrets(List.of("meadow.1.gem_a"));
    p.save("test");
    Progress again = Progress.load(store(), new WorldFlags(null), 0);
    assertThat(again.isUnlocked("meadow.2")).isTrue();
    assertThat(again.bestScore("meadow.1")).isEqualTo(1200);
    assertThat(again.hasSecret("meadow.1.gem_a")).isTrue();
}
```

## 8. Architecture tests

The generated project includes an `ArchitectureTest` with Ember2D's rules for game code (Android-safe APIs, no
reflection outside data, no file access outside saves). Add your own rules with ArchUnit, which comes with the test
fixtures:

```java
@Test
void gameplayNeverDependsOnTheUi() {
    JavaClasses classes = new ClassFileImporter().importPackages("com.hollowpeaks");
    noClasses().that().resideOutsideOfPackages("com.hollowpeaks.ui..", "com.hollowpeaks.scenes..")
            .should().dependOnClassesThat().resideInAPackage("com.hollowpeaks.ui..")
            .check(classes);
}

@Test
void onlyGameAudioPlaysSounds() {
    JavaClasses classes = new ClassFileImporter().importPackages("com.hollowpeaks");
    noClasses().that().resideOutsideOfPackages("com.hollowpeaks.audio..", "com.hollowpeaks.scenes..")
            .should().dependOnClassesThat().haveFullyQualifiedName("dev.ember2d.audio.Audio")
            .check(classes);
}
```

(Imports: `com.tngtech.archunit.core.importer.ClassFileImporter`, `com.tngtech.archunit.core.domain.JavaClasses`,
`static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses`.) ArchUnit and JUnit 5 reach your tests through
`testFixtures(project(':ember-core'))` (exported with `testFixturesApi`); AssertJ is added to every Java project's tests
by the repository's root `build.gradle`.

## 9. Performance checks

- **No allocation in hot systems.** The engine's own tests measure it with the JVM's per-thread allocation counter;
  do the same for your systems:

```java
@Test
void enemySystemsAllocateNothingPerStep() {
    TestWorld t = /* 50 enemies, a player, every enemy system */;
    t.steps(120);                                            // warm up: caches, first-time paths
    com.sun.management.ThreadMXBean mx =
            (com.sun.management.ThreadMXBean) java.lang.management.ManagementFactory.getThreadMXBean();
    long before = mx.getThreadAllocatedBytes(Thread.currentThread().getId());
    t.steps(600);
    long allocated = mx.getThreadAllocatedBytes(Thread.currentThread().getId()) - before;
    assertThat(allocated).as("bytes over 600 steps").isLessThan(16 * 1024);
}
```

- **Phase times in the game.** Press **F3** in a dev build: the overlay shows frame time, fixed steps, the fixed,
  update and render phase times, draw calls and entity count. Watch them in the busiest spot of each level.
- **Release builds on a phone** are the real measure. Ember2D's Stress Lab (`demos/demo-stress-lab`,
  `wiki/Performance-and-Stress-Lab.md`) shows how to measure a boundary; your game's budget is simpler: the busiest
  screen must hold 60 fps on your target phone with the F3 overlay showing average and worst frame times.

## 10. Manual checklists

Automated tests cannot judge feel. Before each milestone, play through these on desktop and on a phone:

**Feel:** jump arcs feel right; coyote time and buffering are noticeable but not floaty; the camera never jerks;
knockback is readable; stomps feel crunchy (sound, shake, bounce); dash and glide are clear.

**Readability:** every hazard warns before it hurts; enemy attacks have a windup; the player can tell when they are
invulnerable; pickups are visible against every area's background.

**Robustness:** pause anywhere (mid-air, mid-hit, during a boss phase change) and resume; die during every boss phase;
quit and restart from every screen; switch the app to the background on Android during play.

**Audio:** no sound plays twice by accident; nothing loops after leaving a level; volumes persist.

**Saves:** progress after each area survives a restart; a deleted or damaged save starts cleanly.

## 11. Debugging tools you already have

| Tool | How |
| --- | --- |
| Play from the editor | `F5` (first scene) or `Ctrl+F5` (the open scene file), docked in the Game panel; `Shift+F5` stops |
| Pause and step | `F6` pauses game time, `F7` runs one frame, **time ×** 0.1 to 4: walk through a hit or a jump frame by frame |
| Live values | **World › Live**: the running game's entities; the Inspector shows their component values ten times a second (read-only). **Apply to scene** copies a live position or values into the scene file |
| System Pipeline | **View › System Pipeline**: the systems per phase in run order, entity counts, each phase's time last frame, *disabled* / *paused* badges |
| On a device | toolbar **Phone** / **Emulator**: build, install, start; the app's log streams into Task Output |
| Debug overlay | F3: frame and phase times, draw calls, entities, collider view (`CollisionDebugSystem`) |
| Dev tools | F1 (desktop dev builds): inspect and edit any entity's components live |
| Hot reload | save a map, scene file, prefab, clip set, state machine, layout or bindings in the editor while the game runs: the scene restarts or updates |
| Logs | `Log.get("enemy").debug(...)`; dev runs write `logs/<game>-dev.log` |
| Event monitor | `ctx.events().monitor(e -> Log.get("events").debug(e.toString()))` while chasing an event-order bug |
