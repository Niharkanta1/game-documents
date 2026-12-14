# Boss Architecture

Six bosses, one per area, each with its own mechanics, built on shared systems without forcing them into one
behaviour.

## 1. What is shared and what is unique

```mermaid
flowchart TB
    subgraph Shared["Shared by every boss (write once)"]
        B[Boss component: name, phase thresholds]
        BPS[BossPhaseSystem: health to phase]
        PAT[BossPattern data + BossPatternSystem: attack sequences]
        ARENA[BossArenaSystem: intro, lock, health bar, victory]
        HP[Health, Hurtbox, Hitbox, Team 2: kit-common]
        EM[EnemyMotion + EnemyMotionSystem]
    end
    subgraph Unique["Per boss (only what is truly special)"]
        KS[KingSlimeSystem: splits into slimes]
        GOLEM[GolemSystem: weak point opens after slams]
        NONE[Storm Bird: data only, no Java]
    end
    Shared --> Unique
```

- **Phases** (health thresholds), **attack sequences** (data), the **arena** (intro, gates, health bar, music, victory)
  and **damage** are the same for every boss.
- What makes a boss special goes in **one small controller system per boss**, or nowhere: a boss whose fight is only
  a sequence of standard moves is pure data.

## 2. Components

```java
package com.hollowpeaks.boss;

/** A boss: its display name and phases. Health lives in kit-common's Health. */
public final class Boss {
    public String name = "Boss";
    /** Health fractions at which the next phase starts, descending: [0.66, 0.33] gives phases 0, 1, 2. */
    public float[] phaseThresholds = {0.5f};
    /** Pattern asset ID per phase ("boss.king_slime_1", ...); the last one repeats if there are fewer. */
    public String[] patterns = {};
    /** Seconds of invulnerability and pause at each phase change (a roar, a transformation). */
    public float phaseTransitionSeconds = 1.5f;
    /** Runtime: current phase, 0-based. */
    public int phase;
    /** Runtime: the fight started (the arena closed). */
    public boolean active;
}
```

```java
package com.hollowpeaks.boss;

/** Runtime position in the current attack pattern (BossPatternSystem). */
public final class BossRun {
    public String pattern = "";
    public int step;
    public float stepTime;
    /** A step that waits for something (landing, arrival) sets this until done. */
    public boolean waiting;
    /** Landings counted by a multi-hop step. */
    public int hops;
}
```

Events:

```java
public record BossStarted(int boss, String name) { }
public record BossPhaseChanged(int boss, int from, int to) { }
public record BossDefeated(int boss, String name, float fightSeconds) { }
```

## 3. Phases from health

```java
package com.hollowpeaks.boss;

import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Health;

/** Moves a boss to its next phase when health falls below a threshold; one phase per step at most. */
public final class BossPhaseSystem extends EntitySystem {

    private final EventBus events;

    public BossPhaseSystem(World world, EventBus events) {
        super(Phase.FIXED, world.family(Boss.class, Health.class));
        this.events = events;
    }

    @Override
    protected void process(int e, float delta) {
        Boss boss = world().get(e, Boss.class);
        Health h = world().get(e, Health.class);
        if (!boss.active || h.dead || h.current < 0) {
            return;                                  // current is -1 until HealthSystem first sees it
        }
        float fraction = h.current / (float) h.max;
        int next = boss.phase;
        while (next < boss.phaseThresholds.length && fraction <= boss.phaseThresholds[next]) {
            next++;
        }
        if (next != boss.phase) {
            int from = boss.phase;
            boss.phase = next;
            h.invulnerableLeft = Math.max(h.invulnerableLeft, boss.phaseTransitionSeconds);
            BossRun run = world().get(e, BossRun.class);
            if (run != null) {
                run.pattern = "";                    // BossPatternSystem picks the new phase's pattern
            }
            events.publish(new BossPhaseChanged(e, from, next));
        }
    }
}
```

Phase effects (a roar animation, a colour change, new minions) subscribe to `BossPhaseChanged`. The invulnerability
window makes the transition readable and prevents skipping a phase with one big hit.

## 4. Attack patterns as data

Most boss attacks are sequences of a few standard moves. Writing them as data lets you tune a fight without
recompiling (patterns hot-reload in dev builds). Pattern files are your game's own format, so the editor has no tab
for them: edit them in your IDE while the game runs from the editor (`Ctrl+F5` on the boss level), and save. The
boss's prefab, clips and animation state machine are made in the editor like an enemy's
([ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md#4-three-complete-enemies-no-new-java)).

```json
// assets/boss/king_slime_1.pattern.json  (manifest ID boss.king_slime_1, type "json")
{
  "version": 1,
  "loop": true,
  "steps": [
    { "do": "anim",   "trigger": "taunt" },
    { "do": "wait",   "seconds": 0.8 },
    { "do": "hop",    "towards": "player", "speedX": 4, "speedY": 14, "times": 3 },
    { "do": "wait",   "seconds": 0.5 },
    { "do": "jump",   "towards": "player", "speedX": 6, "speedY": 20 },
    { "do": "slam",   "prefab": "boss/shockwave", "shake": 0.6 },
    { "do": "wait",   "seconds": 1.2 },
    { "do": "fire",   "prefab": "projectile/slime_ball", "count": 5, "spread": 30, "angle": 90, "speed": 8 },
    { "do": "wait",   "seconds": 1.5 }
  ]
}
```

| Step | Parameters | Effect |
| --- | --- | --- |
| `wait` | `seconds` | does nothing |
| `anim` | `trigger` | triggers an animation parameter |
| `moveTo` | `mark` (a named point in the map's `markers` layer, drawn in Tiled) or `towards: player`, `speed` | walks or flies until it arrives |
| `hop` | `towards`, `speedX`, `speedY`, `times` | small jumps, waiting for each landing |
| `jump` | `towards`, `speedX`, `speedY` | one jump, waits for the landing |
| `slam` | `prefab`, `shake` | spawns an area-of-effect hitbox at the feet, shakes the camera |
| `fire` | `prefab`, `count`, `spread`, `angle` (degrees, or `"player"`), `speed` | a volley of projectiles |
| `bullets` | `pattern` | starts a `kit-bullets` pattern (section 6) |
| `summon` | `prefab`, `count`, `at` (mark) | spawns minions |
| `event` | `name` | publishes `BossCue(boss, name)` for a boss-specific controller |
| `vulnerable` | `seconds` | opens a weak point (removes invulnerability) |

The `event` step is the bridge to unique mechanics: the data says *when*, a controller system says *what*.

### The pattern library

```java
package com.hollowpeaks.boss;

import com.badlogic.gdx.utils.JsonValue;
import com.badlogic.gdx.utils.ObjectMap;
import dev.ember2d.assets.Assets;

/** Boss patterns from JSON assets (manifest type "json"), parsed on first use and cached. */
public final class BossPatternLibrary {

    /** One parsed pattern: its steps as JSON objects (read with JsonValue getters) and whether it loops. */
    public record Pattern(String id, boolean loop, JsonValue[] steps) {
    }

    private final Assets assets;
    private final ObjectMap<String, Pattern> cache = new ObjectMap<>();

    public BossPatternLibrary(Assets assets) {
        this.assets = assets;
    }

    public Pattern get(String id) {
        Pattern p = cache.get(id);
        if (p == null) {
            JsonValue root = assets.get(id, JsonValue.class);
            JsonValue list = root.get("steps");
            if (list == null || list.size == 0) {
                throw new IllegalArgumentException(id + ": a boss pattern needs at least one step");
            }
            JsonValue[] steps = new JsonValue[list.size];
            int i = 0;
            for (JsonValue s = list.child; s != null; s = s.next) {
                if (!s.has("do")) {
                    throw new IllegalArgumentException(id + ": step " + i + " has no \"do\"");
                }
                steps[i++] = s;
            }
            p = new Pattern(id, root.getBoolean("loop", true), steps);
            cache.put(id, p);
        }
        return p;
    }

    /** Hot reload: forget parsed patterns (GameplayScene calls this on AssetReloaded). */
    public void clear() {
        cache.clear();
    }
}
```

### The pattern runner

```java
package com.hollowpeaks.boss;

import com.badlogic.gdx.math.MathUtils;
import com.badlogic.gdx.utils.JsonValue;
import com.hollowpeaks.combat.Owner;
import com.hollowpeaks.combat.Projectile;
import com.hollowpeaks.enemy.EnemyMotion;
import com.hollowpeaks.enemy.Senses;
import com.hollowpeaks.util.AnimParams;
import dev.ember2d.animation.AnimationStateMachine;
import dev.ember2d.camera.CameraRig;
import dev.ember2d.core.Phase;
import dev.ember2d.data.PrefabLibrary;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Health;

/**
 * Runs each active boss's pattern for its phase, one step at a time. Each step either finishes at once (fire,
 * slam, summon) or keeps the runner waiting (wait, hop, jump, moveTo) until its condition holds.
 */
public final class BossPatternSystem extends EntitySystem {

    private final BossPatternLibrary library;
    private final PrefabLibrary prefabs;
    private final EventBus events;
    private final AnimParams anim;
    private final CameraRig camera;
    private final BossMarks marks;

    public BossPatternSystem(World world, BossPatternLibrary library, PrefabLibrary prefabs, EventBus events,
            AnimParams anim, CameraRig camera, BossMarks marks) {
        super(Phase.FIXED, world.family(Boss.class, BossRun.class, Transform.class));
        this.library = library;
        this.prefabs = prefabs;
        this.events = events;
        this.anim = anim;
        this.camera = camera;
        this.marks = marks;
    }

    @Override
    protected void process(int e, float delta) {
        Boss boss = world().get(e, Boss.class);
        Health h = world().get(e, Health.class);
        if (!boss.active || (h != null && h.dead) || boss.patterns.length == 0) {
            return;
        }
        BossRun run = world().get(e, BossRun.class);
        String wanted = boss.patterns[Math.min(boss.phase, boss.patterns.length - 1)];
        if (!wanted.equals(run.pattern)) {
            run.pattern = wanted;
            run.step = 0;
            run.stepTime = 0f;
            run.waiting = false;
        }
        BossPatternLibrary.Pattern pattern = library.get(run.pattern);
        if (run.step >= pattern.steps().length) {
            if (!pattern.loop()) {
                return;
            }
            run.step = 0;
        }
        JsonValue step = pattern.steps()[run.step];
        run.stepTime += delta;
        if (execute(e, step, run)) {
            run.step++;
            run.stepTime = 0f;
            run.waiting = false;
        }
    }

    /** Runs one step; true when it is finished. */
    private boolean execute(int e, JsonValue step, BossRun run) {
        World w = world();
        Transform t = w.get(e, Transform.class);
        EnemyMotion m = w.get(e, EnemyMotion.class);
        switch (step.getString("do")) {
            case "wait" -> {
                return run.stepTime >= step.getFloat("seconds", 1f);
            }
            case "anim" -> {
                anim.trigger(w.get(e, AnimationStateMachine.class), step.getString("trigger"));
                return true;
            }
            case "jump", "hop" -> {
                int times = step.getInt("times", 1);
                if (!run.waiting) {
                    if (m == null || !m.grounded) {
                        return false;                          // wait to be on the ground before jumping
                    }
                    jump(e, t, m, step);
                    run.waiting = true;
                    return false;
                }
                boolean landed = m.grounded && run.stepTime > 0.1f;   // ignore the take-off step itself
                return landed && countHop(run, times);
            }
            case "moveTo" -> {
                float targetX = targetX(e, step);
                float speed = step.getFloat("speed", 3f);
                float dx = targetX - t.position.x;
                if (Math.abs(dx) < 0.3f || run.stepTime > step.getFloat("timeout", 5f)) {
                    if (m != null) {
                        m.targetVx = 0f;
                    }
                    return true;
                }
                if (m != null) {
                    m.targetVx = Math.signum(dx) * speed;
                }
                return false;
            }
            case "slam" -> {
                prefabs.spawn(w, step.getString("prefab"), t.position.x, t.position.y);
                camera.addTrauma(step.getFloat("shake", 0.5f));
                return true;
            }
            case "fire" -> {
                fire(e, t, step);
                return true;
            }
            case "summon" -> {
                int count = step.getInt("count", 1);
                for (int i = 0; i < count; i++) {
                    float x = marks.x(step.getString("at", ""), t.position.x) + (i - (count - 1) / 2f) * 1.5f;
                    float y = marks.y(step.getString("at", ""), t.position.y);
                    int minion = prefabs.spawn(w, step.getString("prefab"), x, y);
                    Owner owner = w.get(minion, Owner.class);
                    if (owner != null) {
                        owner.entity = w.ref(e);
                    }
                }
                return true;
            }
            case "event" -> {
                events.publish(new BossCue(e, step.getString("name")));
                return true;
            }
            case "vulnerable" -> {
                Health h = w.get(e, Health.class);
                if (h != null) {
                    h.invulnerableLeft = 0f;
                }
                return run.stepTime >= step.getFloat("seconds", 2f);
            }
            default -> throw new IllegalArgumentException("unknown boss step \"" + step.getString("do") + "\"");
        }
    }
    // jump(...), countHop(...), fire(...), targetX(...): below
}
```

The helper methods, kept short:

```java
    private void jump(int e, Transform t, EnemyMotion m, JsonValue step) {
        float dir = direction(e, t, step);
        m.vy = step.getFloat("speedY", 14f);
        m.vx = dir * step.getFloat("speedX", 4f);
        m.targetVx = m.vx;
    }

    /** Counts a landing; the step finishes after `times` landings, otherwise the next process() starts a hop. */
    private boolean countHop(BossRun run, int times) {
        run.hops++;
        run.waiting = false;
        run.stepTime = 0f;
        if (run.hops >= times) {
            run.hops = 0;
            return true;
        }
        return false;
    }

    private void fire(int e, Transform t, JsonValue step) {
        World w = world();
        int count = step.getInt("count", 1);
        float spread = step.getFloat("spread", 0f);
        float speed = step.getFloat("speed", 8f);
        float base;
        if ("player".equals(step.getString("angle", ""))) {
            Senses s = w.get(e, Senses.class);
            base = s == null ? 180f
                    : MathUtils.atan2(s.playerY - t.position.y - 1f, s.playerX - t.position.x) * MathUtils.radiansToDegrees;
        } else {
            base = step.getFloat("angle", 180f);
        }
        for (int i = 0; i < count; i++) {
            float angle = base + (i - (count - 1) / 2f) * (count > 1 ? spread / (count - 1) : 0f);
            int shot = prefabs.spawn(w, step.getString("prefab"), t.position.x, t.position.y + 1f);
            Projectile p = w.get(shot, Projectile.class);
            p.vx = MathUtils.cosDeg(angle) * speed;
            p.vy = MathUtils.sinDeg(angle) * speed;
        }
    }

    private float direction(int e, Transform t, JsonValue step) {
        if ("player".equals(step.getString("towards", ""))) {
            Senses s = world().get(e, Senses.class);
            return s == null ? -1f : s.playerSide;
        }
        return step.getFloat("direction", -1f);
    }

    private float targetX(int e, JsonValue step) {
        if ("player".equals(step.getString("towards", ""))) {
            Senses s = world().get(e, Senses.class);
            return s == null ? world().get(e, Transform.class).position.x : s.playerX;
        }
        return marks.x(step.getString("mark", ""), world().get(e, Transform.class).position.x);
    }
```

`BossMarks` [game] resolves named points from the map (objects in a non-spawning layer, see
[LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md#5-markers-that-are-not-entities)): `x(name, fallback)`, `y(name, fallback)`.
`BossCue` is `public record BossCue(int boss, String name) { }`.

### The area-of-effect slam

```json
// assets/prefabs/boss/shockwave.json: a wide, short-lived hitbox along the floor
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.fx_shockwave", "origin": [48, 0], "z": 6 },
    "Animator": { "clipSet": "anim.fx", "clip": "shockwave" },
    "Hitbox": { "box": { "x": -3, "y": 0, "width": 6, "height": 0.6 }, "damage": 1, "knockback": 12 },
    "Team": { "id": 2 },
    "Lifetime": { "seconds": 0.35 } } }
```

No code: the hitbox damages the player if they are on the ground nearby, `Lifetime` removes it. Jumping over it is
the counterplay.

## 5. A boss with a unique mechanic: King Slime splits

Phase 2 of King Slime splits off two small slimes each time it lands from a big jump. The pattern says *when* with
an `event` step; the controller says *what*:

```json
// boss/king_slime_2.pattern.json (excerpt)
{ "do": "jump", "towards": "player", "speedX": 6, "speedY": 20 },
{ "do": "slam", "prefab": "boss/shockwave", "shake": 0.7 },
{ "do": "event", "name": "split" },
```

```java
package com.hollowpeaks.boss;

import dev.ember2d.data.PrefabLibrary;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;

/** King Slime's own rules. Not an EntitySystem: it only reacts to its cues. Created by the boss level's scene. */
public final class KingSlimeController {

    public KingSlimeController(World world, PrefabLibrary prefabs, EventBus events) {
        events.on(BossCue.class, cue -> {
            if (!cue.name().equals("split") || !world.has(cue.boss(), KingSlime.class)) {
                return;
            }
            Transform t = world.get(cue.boss(), Transform.class);
            prefabs.spawn(world, "enemy/slime_small", t.position.x - 1.5f, t.position.y + 0.5f);
            prefabs.spawn(world, "enemy/slime_small", t.position.x + 1.5f, t.position.y + 0.5f);
        });
    }
}

/** Marker: this boss is King Slime. */
public final class KingSlime {
}
```

When a boss's special rule needs to run every step (a weak point that tracks the player, a shrinking arena), make it
an `EntitySystem` over the boss's marker component instead, as shown with `StateMachine<S>` in
[STATE_MACHINE.md](STATE_MACHINE.md#5-boss-state-machines-with-statemachines).

## 6. Bullet patterns with kit-bullets

For bullet-hell moments (the Storm Bird's spirals, the Forge Lord's rings), use `kit-bullets` [Ember2D]: bullets
live in a data-oriented `BulletWorld` outside the ECS, so hundreds cost little, and patterns are JSON.

Setup in the boss level (once per scene):

```java
// assets: bullets.json (bullet types) and patterns/*.json, both in the manifest
BulletTypes types = BulletTypes.parse(ctx.assets().get("bullets", JsonValue.class), ctx.assets().path("bullets"));
BulletWorld bullets = new BulletWorld(2048, types);
BulletSystem bulletSystem = new BulletSystem(world, bullets, new BulletPatterns(ctx.assets(), types),
        ctx.events(), health, ctx.time());   // health: hits go through HealthSystem.damage like everything else
world.addSystem(bulletSystem);
sprites.addLayerContent(new BulletRenderer(bullets, ctx.assets(), "bullets", ctx.renderer().pixelsPerUnit()));
// the player needs a BulletTarget component: { "BulletTarget": { "radius": 0.3 } }
```

A pattern file:

```json
// assets/patterns/storm_spiral.json  (manifest ID pattern.storm_spiral)
{ "version": 1, "emit": { "type": "spiral", "bullet": "spark", "count": 4, "speed": 4,
                          "repeat": 40, "interval": 0.08, "angleStep": 11 } }
```

Start it from a pattern step (`{ "do": "bullets", "pattern": "pattern.storm_spiral" }`), which calls
`bulletSystem.run("pattern.storm_spiral", boss, player, Teams.HOSTILE)`. Add the case to `BossPatternSystem` and pass
the `BulletSystem` into its constructor when a level uses bullets. Add a `"bullets"` render layer to the scene's
layers. Read `wiki/Kit-Bullets.md` for the pattern types (ring, spiral, aimed, wave) and their parameters.

## 7. The arena: intro, lock-in, health bar, victory

```mermaid
sequenceDiagram
    participant P as Player
    participant Z as Arena TriggerZone
    participant A as BossArenaSystem
    participant B as Boss
    participant UI as BossBar (HUD)
    P->>Z: enters (ZoneEntered "arena")
    Z->>A: event
    A->>A: close gates, lock camera to the arena, boss music
    A->>B: intro animation, then Boss.active = true
    A->>UI: BossStarted(name)
    B-->>UI: Damaged (health) updates the bar
    B->>A: Died
    A->>A: slow motion, explosions, open gates, BossDefeated
    A->>UI: hide bar, show "Victory"
```

```java
package com.hollowpeaks.boss;

import com.badlogic.gdx.math.Rectangle;
import com.badlogic.gdx.utils.IntArray;
import dev.ember2d.animation.AnimationStateMachine;
import dev.ember2d.camera.CameraFollow;
import dev.ember2d.collision.Collider;
import dev.ember2d.collision.Solid;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.Family;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Died;
import dev.ember2d.kit.common.ZoneEntered;

/**
 * Starts and ends boss fights. The arena is a TriggerZone named "arena"; an ArenaBounds rectangle named
 * "arena_bounds" bounds the camera during the fight. Gates are ArenaGate entities with a (non-trigger) Collider on
 * the PLATFORM layer: closing a gate adds a Solid component, which makes it block actors; opening removes it.
 */
public final class BossArenaSystem extends EntitySystem {

    static final float INTRO_SECONDS = 2f;

    private final EventBus events;
    private final Family gates;
    private Rectangle savedBounds;
    private int boss = World.NONE;
    private float introLeft = -1f;
    private float fightTime;

    public BossArenaSystem(World world, EventBus events) {
        super(Phase.FIXED, world.family(Boss.class));
        this.events = events;
        this.gates = world.family(ArenaGate.class, Collider.class);
        events.on(ZoneEntered.class, e -> {
            if (e.name().equals("arena") && boss == World.NONE) {
                start();
            }
        });
        events.on(Died.class, e -> {
            if (e.entity() == boss) {
                finish();
            }
        });
    }

    private void start() {
        World w = world();
        IntArray bosses = family().entities();
        if (bosses.size == 0) {
            return;
        }
        boss = bosses.first();
        introLeft = INTRO_SECONDS;
        setGates(true);
        CameraFollow follow = w.get(w.findByName("camera"), CameraFollow.class);
        Rectangle arena = w.get(w.findByName("arena_bounds"), ArenaBounds.class).area;
        savedBounds = follow.bounds;
        follow.bounds = arena;
        events.publish(new ArenaClosed(boss));               // music, intro text
    }

    @Override
    protected void process(int e, float delta) {
        if (e != boss) {
            return;
        }
        Boss b = world().get(e, Boss.class);
        if (introLeft > 0f) {
            introLeft -= delta;
            if (introLeft <= 0f) {
                b.active = true;
                events.publish(new BossStarted(e, b.name));
            }
            return;
        }
        if (b.active) {
            fightTime += delta;
        }
    }

    private void finish() {
        World w = world();
        Boss b = w.get(boss, Boss.class);
        b.active = false;
        setGates(false);
        CameraFollow follow = w.get(w.findByName("camera"), CameraFollow.class);
        follow.bounds = savedBounds;
        events.publish(new BossDefeated(boss, b.name, fightTime));
        boss = World.NONE;
    }

    private void setGates(boolean closed) {
        IntArray list = gates.entities();
        for (int i = 0; i < list.size; i++) {
            int gate = list.get(i);
            if (closed && !world().has(gate, Solid.class)) {
                world().add(gate, new Solid());              // queued if a system is running; applied right after
            } else if (!closed && world().has(gate, Solid.class)) {
                world().remove(gate, Solid.class);
            }
            AnimationStateMachine asm = world().get(gate, AnimationStateMachine.class);
            if (asm != null) {
                asm.setBool("closed", closed);               // gate prefabs declare "closed" in their .asm.json
            }
        }
    }
}
```

The player's mask includes `PLATFORM` (bit 5), so a gate with `Solid` blocks them. Verify it once in the F3 collider
view: closed gates draw as solids.

Supporting pieces:

```java
/** Marks a boss arena gate (prefab level/arena_gate: Sprite, Collider on layer 5, ArenaGate, animation). */
public final class ArenaGate {
}

/** The camera bounds during a boss fight (a Tiled rectangle object; Rectangle fields get the object's bounds). */
public final class ArenaBounds {
    public final com.badlogic.gdx.math.Rectangle area = new com.badlogic.gdx.math.Rectangle();
}

public record ArenaClosed(int boss) { }
```

Register `ArenaGate` and `ArenaBounds` in `GameComponents`, then place the arena in the boss level. Two ways:

- **In the editor** (Scene View): an entity named `arena` with prefab `level/arena_zone` (a `TriggerZone` + trigger
  `Collider` with mask 2) whose `Collider.box` covers the entrance; an entity named `arena_bounds` with prefab
  `level/arena_bounds` and `ArenaBounds.area` typed in the Inspector (x, y, width, height in world units; the Scene
  View's **Bounds** overlay and the positions in the Inspector help to read them off); and the gates, prefab
  `level/arena_gate`.
- **In Tiled** (when you want to draw the rectangles): a rectangle object `arena` of class `level/arena_zone`, a
  rectangle object `arena_bounds` of class `level/arena_bounds` whose custom property `ArenaBounds.area` is an object
  reference to a second, class-less rectangle drawn over the arena (MapSpawner fills a `Rectangle` field with the
  referenced object's bounds), and gates of class `level/arena_gate`.

### The victory sequence

The scene (presentation) reacts to `BossDefeated`:

```java
ctx.events().on(BossDefeated.class, e -> {
    hitStop.trigger(0.6f);                                   // HitStop from COLLISION_AND_COMBAT.md
    audio.stopMusic(1f);
    audio.play("sfx.boss_defeated");
    bossBar.hide();
    timers().after(2.5f, () -> {
        audio.playMusic("music.victory", 0.5f);
        progress.markBossDefeated(session.area());           // saved: see COLLECTIBLES_AND_SCORING.md
        hud.showBanner("VICTORY");
    });
});
```

`ScoreKeeper` also listens to `BossDefeated` for the boss bonus (faster fights score more:
`bonus = max(0, 30000 - fightSeconds * 100)`).

## 8. The six bosses

| Area | Boss | Phases | Mechanics | Java beyond the shared systems |
| --- | --- | --- | --- | --- |
| Meadow | King Slime | 2 | hops, big jump + shockwave, phase 2 splits | `KingSlimeController` (cue "split") |
| Caverns | Rock Golem | 3 | slams, falling rocks, weak point opens after slams | `GolemSystem`: hurtbox only on the head during `vulnerable` |
| Sunken Ruins | Drowned King | 2 | summons skeletons, water rises in phase 2 | `RisingWaterSystem` (moves a hazard rectangle up) |
| Frost Peaks | Storm Bird | 3 | flies (EnemyMotion flying), dives, spiral bullets | none: data only (`Flyer`, `Swooper`, patterns with `bullets`) |
| Ember Forge | Forge Lord | 3 | fire rings (bullets), lava geysers (TimedToggle hazards he enables) | `GeyserCueController` (cue "geysers") |
| Sky Citadel | The Hollow King | 3 | mirrors the player's character abilities, teleports between marks | `HollowKingSystem` with `StateMachine` |

Each row uses `Boss`, `BossRun`, `Health`, `Hurtbox`, `Hitbox`, `Team 2`, `EnemyMotion`, `Senses`, `Knockable`
(scale 0: bosses are not pushed) and the shared systems. Only the last column is new code.

## 9. Checklist

- [ ] The arena closes on entry, the camera locks, the intro plays, then the fight starts.
- [ ] The boss health bar shows the name and follows `Damaged`.
- [ ] Phase changes at the right thresholds, with a short invulnerable transition and a visible change.
- [ ] Every pattern step type works and patterns hot-reload while you tune.
- [ ] The boss is never pushed by knockback (`Knockable.scale` 0).
- [ ] Defeat: slow motion, gates open, `BossDefeated` scored and saved, victory banner.
- [ ] Dying mid-fight resets the fight: on respawn, the scene restarts the level or resets the boss's health and
      `Boss.phase` and reopens the arena (choose one rule and test it).
