# Collision and Combat

A reusable design for everything that touches: terrain, triggers, stomps, hitboxes, projectiles, hazards and
pickups. The central idea is a **separation of detection and damage**:

```mermaid
flowchart LR
    subgraph Detect["Detection (who overlaps whom)"]
        C[Collision: tiles, solids, actors, triggers]
        HS[HitSystem: hitbox vs hurtbox]
        ST[StompSystem]
    end
    subgraph Apply["Damage processing (one place)"]
        H[HealthSystem.damage]
    end
    subgraph React["Reactions (events)"]
        KB[KnockbackSystem]
        PS[PlayerStateSystem]
        DS[DeathSystem]
        FX[HitFlash, sounds, score, HUD]
    end
    C --> ST
    HS --> H
    ST --> H
    EX[ExploderSystem, BossPatternSystem] --> H
    H -->|Damaged| KB & PS & FX
    H -->|Died| DS & PS & FX
```

- **Detection** systems decide *that* something hit something.
- **`HealthSystem.damage(target, amount, source, knockbackX, knockbackY)`** [kit-common] is the **only** way health
  changes. It applies invulnerability, damage multipliers, clamps to zero, and publishes `Damaged` and, once, `Died`.
- **Reactions** subscribe to those events. None of them knows who caused the damage.

A new damage source (a laser, lava, a boss slam) is a new detection; damage processing and every reaction already
work.

## 1. Layers, masks and teams

Two independent filters (classes in [JAVA_PROJECT_STRUCTURE.md](JAVA_PROJECT_STRUCTURE.md#layers-and-teams-game)):

**Collider layers and masks** [Ember2D, `Collider.layer`, `Collider.mask`]:

- `layer` is a **bit index** 0 to 31: which layer this collider is on.
- `mask` is a **bit set**: which layers this collider collides with (actors) or notices (triggers).
- Actors are blocked by solid tiles and `Solid` colliders whose layer is in their mask. **Actors never block each
  other.** In a platformer that is what you want: enemies do not shove the player; contact damage comes from
  hitboxes.
- A trigger reports `TriggerEntered(trigger, actor)` for actors whose layer bit is in the **trigger's** mask.

| Entity | `layer` | `mask` | Value in JSON | Meaning |
| --- | --- | --- | --- | --- |
| Player | 1 PLAYER | TERRAIN + PLATFORM | `33` | walks on tiles and platforms |
| Enemy (walking) | 2 ENEMY | TERRAIN + PLATFORM | `33` | same; passes through the player |
| Enemy (ghost, flies through walls) | 2 ENEMY | none | `0` | moves freely |
| Pickup (trigger) | 3 PICKUP | PLAYER | `2` | only the player collects |
| Hazard zone (trigger) | 4 HAZARD | PLAYER | `2` | only the player triggers it |
| Moving or falling platform (`Solid`) | 5 PLATFORM | | (unused for solids) | blocks actors whose mask has bit 5 |
| Projectile (if it has a collider) | 6 PROJECTILE | | | found by queries |
| Checkpoint, goal, arena gate (trigger) | 7 ZONE | PLAYER | `2` | |

Mask arithmetic: `mask = sum of 2^layer`. TERRAIN (0) + PLATFORM (5) = 1 + 32 = 33. In Java, use
`Layers.mask(Layers.TERRAIN, Layers.PLATFORM)`.

**In the editor**, `Collider.layer`, `Collider.mask` and `Team.id` are plain number fields in the Inspector. Keep the
tables above at hand (or in a `prefabs/README.md`) when you fill them in; a wrong mask is the most common reason
something "does nothing". To check them while playing, press `F3` in the game: it draws every collider. **World ›
Live** shows the live `Health` of a selected entity (`current`, `invulnerableLeft`) while you step with `F7` through
a hit.

**Teams** [kit-common, `Team.id`] filter *damage*: `HitSystem` never lets a `Hitbox` hurt a `Hurtbox` of its own team.
Entities without a `Team` are team 0.

| Entity | Team | Effect |
| --- | --- | --- |
| Player, player's attack | 1 PLAYER | the attack never hurts the player |
| Enemies, their contact hitboxes, their projectiles | 2 HOSTILE | enemy projectiles never hurt enemies |
| Hazards (spikes, saws, fire) | 2 HOSTILE | hazards hurt the player and nothing hostile |
| Crates or breakables that anyone can hit | 0 NEUTRAL | any team's hitbox hurts them |

**Your example: "an enemy projectile should hit the player but not its owner or other enemies."** The projectile has
`Team 2`; the owner and all enemies are team 2; `HitSystem` skips them. The player is team 1 and is hit. No layer or
owner check is needed for the filtering. The `Owner` component (section 6) is only for *credit* (who gets the kill).

## 2. Terrain

The map's collision becomes a `TileGrid` [Ember2D]: a cell is solid if it has a tile in the layer named
`collision`, or a tile with the custom property `solid=true`; one-way if a tile has `oneWay=true`
([LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md)). Add it to the scene's `Collision` on layer 0:

```java
Collision collision = new Collision(world, ctx.events());
collision.addTileGrid(map.collision(), Layers.TERRAIN);
```

`PlatformerSystem` moves the player through `Collision`'s sweeps: no tunnelling, no snagging on tile seams, exact
contact. One-way tiles block only actors coming from above that are not dropping through (down + jump). Moving
platforms are `Solid` colliders moved by `Collision.moveSolid`, which carries riders and pushes actors
(`ActorSquished` when an actor is crushed).

Queries for game code, all allocation-free with a reused output:

```java
collision.overlapBox(rect, mask, outIntArray);       // colliders (triggers included) in an area
collision.overlapPoint(x, y, mask, outIntArray);
collision.nearest(x, y, radius, mask);               // the nearest collider's entity, or World.NONE
collision.raycast(x0, y0, x1, y1, mask, rayHit);     // first solid tile or non-trigger collider
collision.isTouching(actor, Direction.DOWN);         // standing on something?
collision.bounds(entity, outRect);                   // the world-space collider box
```

## 3. Triggers: pickups, zones and hazards that notice the player

A trigger is a `Collider` with `"trigger": true`. It never blocks. After all movement, `CollisionSystem` publishes
`TriggerEntered(trigger, actor)` and `TriggerExited(trigger, actor)` for actors whose layer is in the trigger's mask.

```java
events.on(TriggerEntered.class, e -> {
    Pickup pickup = world.get(e.trigger(), Pickup.class);
    if (pickup != null) { /* ... */ }
});
```

For zones with filters (only once, only a team, only a tagged entity), use `TriggerZone` [kit-common] with
`TriggerZoneSystem`, which publishes `ZoneEntered(zone, entity, name)` and `ZoneExited`. The zone entity still needs a
trigger `Collider`.

**Rule of thumb:** pickups and simple level triggers use `TriggerEntered`; named, one-shot story triggers
("arena_gate", "ambush_1") use `TriggerZone`.

## 4. Hitboxes and hurtboxes

| Component [kit-common] | Fields | Meaning |
| --- | --- | --- |
| `Hitbox` | `box` (relative), `damage`, `knockback`, `active`, `activeSeconds`, `destroyOnHit` | deals damage to hurtboxes it overlaps, once per target per activation |
| `Hurtbox` | `box` (empty = the `Collider` box) | receives damage; the entity also needs `Health` |
| `Health` | `max`, `invulnerableSeconds`, `damageMultiplier`, `destroyOnDeath` | hit points |
| `Team` | `id` | no friendly fire |

Typical setups, all data:

```json
// an enemy's contact damage: always-on hitbox slightly smaller than its body
"Hitbox": { "box": { "x": -0.4, "y": 0.1, "width": 0.8, "height": 0.7 }, "damage": 1, "knockback": 9 }

// spikes: a thin hitbox along the top of the tile
"Hitbox": { "box": { "x": -0.5, "y": 0, "width": 1, "height": 0.35 }, "damage": 1, "knockback": 10 }

// a projectile: despawns after its first damaging hit
"Hitbox": { "box": { "x": -0.2, "y": -0.1, "width": 0.4, "height": 0.2 }, "damage": 1, "knockback": 6, "destroyOnHit": true }

// the player's melee: off until PlayerAttackSystem calls restart(), then on for 0.15 s
"Hitbox": { "box": { "x": 0.3, "y": 0.3, "width": 1.0, "height": 0.7 }, "damage": 1, "knockback": 9,
            "active": false, "activeSeconds": 0.15 }
```

`HitSystem` reports knockback as a vector from the hitbox centre to the hurtbox centre, with length `knockback`.
It does not move anything; `KnockbackSystem` (section 7) does.

**Performance note:** `HitSystem` is a plain loop over hitbox-hurtbox pairs. That is fine for a platformer screen
(tens of hitboxes). For hundreds of bullets, use `kit-bullets` (section 6).

## 5. Stomping

Landing on an enemy from above damages it and bounces the player. The kits do not include this rule, so it is a game
system.

```java
package com.hollowpeaks.combat;

/** Can be defeated or hurt by landing on it. */
public final class Stompable {
    /** Damage per stomp (enemies with more health take several). */
    public int damage = 1;
    /** Upward speed given to the stomper. */
    public float bounce = 12f;
    /** Stomps count only if the stomper's feet were above this fraction of the target's height last step. */
    public float topFraction = 0.5f;
    /** Spiked enemies: false means landing on it hurts instead (the contact hitbox does that). */
    public boolean stompable = true;
}
```

```java
package com.hollowpeaks.combat;

/** The player stomped an enemy (sound, particles, combo score). */
public record Stomped(int player, int target) {
}
```

```java
package com.hollowpeaks.combat;

import com.badlogic.gdx.math.Rectangle;
import com.badlogic.gdx.utils.IntArray;
import com.hollowpeaks.Layers;
import com.hollowpeaks.player.PlayerControl;
import dev.ember2d.collision.Collision;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Health;
import dev.ember2d.kit.common.HealthSystem;
import dev.ember2d.kit.platformer.PlatformerBody;

/**
 * Landing on a Stompable damages it and bounces the player. Runs after CollisionSystem and before HitSystem: a
 * stomp grants the player a short grace so the same step's contact hitbox does not also hurt them.
 */
public final class StompSystem extends EntitySystem {

    /** Seconds the stomper cannot be hurt after a stomp. */
    static final float GRACE_SECONDS = 0.12f;

    private final Collision collision;
    private final HealthSystem health;
    private final EventBus events;
    private final int enemyMask = Layers.mask(Layers.ENEMY);
    private final Rectangle feet = new Rectangle();
    private final Rectangle target = new Rectangle();
    private final IntArray hits = new IntArray();

    public StompSystem(World world, Collision collision, HealthSystem health, EventBus events) {
        super(Phase.FIXED, world.family(PlayerControl.class, PlatformerBody.class, Transform.class));
        this.collision = collision;
        this.health = health;
        this.events = events;
    }

    @Override
    protected void process(int player, float delta) {
        PlatformerBody body = world().get(player, PlatformerBody.class);
        PlayerControl pc = world().get(player, PlayerControl.class);
        if (body.vy >= 0f || !pc.state.controllable()) {
            return;                                    // only while falling, and not while hurt or dead
        }
        Transform t = world().get(player, Transform.class);
        collision.bounds(player, feet);
        hits.clear();
        collision.overlapBox(feet, enemyMask, hits);
        for (int i = 0; i < hits.size; i++) {
            int enemy = hits.get(i);
            Stompable s = world().get(enemy, Stompable.class);
            Health h = world().get(enemy, Health.class);
            if (s == null || !s.stompable || h == null || h.dead) {
                continue;
            }
            collision.bounds(enemy, target);
            // Transform.position is the bottom-centre (feet) for our prefabs; previous = last step's position.
            boolean fromAbove = t.previous.y >= target.y + target.height * s.topFraction;
            if (!fromAbove) {
                continue;
            }
            health.damage(enemy, s.damage, player, 0f, 0f);
            body.vy = s.bounce;
            Health playerHealth = world().get(player, Health.class);
            if (playerHealth != null) {
                playerHealth.invulnerableLeft = Math.max(playerHealth.invulnerableLeft, GRACE_SECONDS);
            }
            events.publish(new Stomped(player, enemy));
            return;                                    // one stomp per step
        }
    }
}
```

Why it is shaped this way:

- **Previous position, not velocity**, decides "from above": a fast fall can sink into an enemy within one step, and
  only last step's feet position tells you where the player came from.
- **The grace period** solves the classic bug where a stomp and the enemy's contact hitbox both register in the same
  step. Because `StompSystem` runs before `HitSystem`, `HealthSystem.damage` then ignores the contact hit.
- **Spiked enemies** set `"stompable": false`; their contact hitbox hurts the player instead.
- **Holding jump to bounce higher** is a one-line extension: `body.vy = input.pressed("jump") ? s.bounce * 1.4f :
  s.bounce` (pass `Input` in).

## 6. Projectiles, owners and teams

### 6.1 Components

```java
package com.hollowpeaks.combat;

/** Moves in a straight line or an arc and stops at walls. Damage comes from its Hitbox (destroyOnHit). */
public final class Projectile {
    public float vx;
    public float vy;
    /** 0 for arrows and bolts; 20 to 40 for thrown rocks and bombs. */
    public float gravity;
    /** Despawn on hitting terrain or a platform. */
    public boolean stopAtWalls = true;
    /** Rotate the sprite to the direction of travel. */
    public boolean faceVelocity = true;
}
```

```java
package com.hollowpeaks.combat;

import dev.ember2d.ecs.EntityRef;

/** Who created this entity (a projectile's shooter, a summoned minion's boss): for credit, never for filtering. */
public final class Owner {
    public EntityRef entity;
}
```

```java
package com.hollowpeaks.combat;

/** A projectile hit terrain (dust, sound). */
public record ProjectileHitWall(int projectile, float x, float y) {
}
```

### 6.2 The system

```java
package com.hollowpeaks.combat;

import com.badlogic.gdx.math.MathUtils;
import com.hollowpeaks.Layers;
import dev.ember2d.collision.Collision;
import dev.ember2d.collision.RayHit;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Despawn;

/**
 * Moves projectiles and stops them at walls with a ray from last step's position, so fast projectiles never pass
 * through thin walls. Hitting characters is HitSystem's job (the projectile's Hitbox and Team).
 */
public final class ProjectileSystem extends EntitySystem {

    private final Collision collision;
    private final EventBus events;
    private final int wallMask = Layers.mask(Layers.TERRAIN, Layers.PLATFORM);
    private final RayHit hit = new RayHit();

    public ProjectileSystem(World world, Collision collision, EventBus events) {
        super(Phase.FIXED, world.family(Projectile.class, Transform.class));
        this.collision = collision;
        this.events = events;
    }

    @Override
    protected void process(int e, float delta) {
        Projectile p = world().get(e, Projectile.class);
        Transform t = world().get(e, Transform.class);
        p.vy -= p.gravity * delta;
        float x0 = t.position.x;
        float y0 = t.position.y;
        float x1 = x0 + p.vx * delta;
        float y1 = y0 + p.vy * delta;
        if (p.stopAtWalls && collision.raycast(x0, y0, x1, y1, wallMask, hit)) {
            events.publish(new ProjectileHitWall(e, hit.x, hit.y));
            Despawn.despawn(world(), e);
            return;
        }
        t.position.set(x1, y1);
        if (p.faceVelocity) {
            t.rotation = MathUtils.atan2(p.vy, p.vx) * MathUtils.radiansToDegrees;
        }
    }
}
```

### 6.3 A projectile prefab

```json
// assets/prefabs/projectile/arrow.json
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.projectiles_arrow", "origin": [8, 2], "z": 4 },
    "Projectile": { "gravity": 0 },
    "Hitbox": { "box": { "x": -0.25, "y": -0.08, "width": 0.5, "height": 0.16 }, "damage": 1, "knockback": 6,
                "destroyOnHit": true },
    "Team": { "id": 2 },
    "Lifetime": { "seconds": 4 },
    "Owner": {} } }
```

`Lifetime` [kit-common] despawns it after 4 seconds if it never hits anything. Firing one (from `ShooterSystem`,
[ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md)):

```java
int arrow = prefabs.spawn(world, "projectile/arrow", x, y);
Projectile p = world.get(arrow, Projectile.class);
p.vx = direction * speed;
p.vy = 0f;
world.get(arrow, Owner.class).entity = world.ref(shooter);
Team team = world.get(shooter, Team.class);
if (team != null) {
    world.get(arrow, Team.class).id = team.id;   // projectiles always fight for their shooter's side
}
```

**Many projectiles?** Pool them: `EntityPool arrows = EntityPool.ofPrefab(world, prefabs, "projectile/arrow", 16)` and
`arrows.obtain(x, y)` instead of `spawn`. `Despawn.despawn` (used by `Hitbox.destroyOnHit`, `Lifetime` and
`ProjectileSystem`) returns pooled entities automatically.

**Bullet-hell boss patterns?** Use `kit-bullets`: `BulletWorld`, `BulletSystem.run(patternId, origin, target, team)`
with JSON patterns (spirals, rings, aimed fans, waves). It keeps thousands of bullets out of the ECS
([BOSS_SYSTEM.md](BOSS_SYSTEM.md#6-bullet-patterns-with-kit-bullets)).

### 6.4 Credit for kills

When an enemy dies, `Died.killer()` is the damage *source*: for a projectile, the projectile entity. To credit its
shooter (score, achievements: "defeated by its own reflected arrow"), resolve the owner:

```java
static int creditedKiller(World world, int killer) {
    Owner owner = world.isAlive(killer) ? world.get(killer, Owner.class) : null;
    if (owner != null && owner.entity != null && owner.entity.isAlive(world)) {
        return owner.entity.entity(world);
    }
    return killer;
}
```

Note: a projectile with `destroyOnHit` is despawned in the same step. Look the owner up in the `Died` handler
(immediately, as `HealthSystem` publishes it) rather than later.

## 7. Knockback

`kit-platformer` does not apply `Damaged` knockback (the top-down kit does), so the game does:

```java
package com.hollowpeaks.combat;

import com.badlogic.gdx.utils.FloatArray;
import com.badlogic.gdx.utils.IntArray;
import com.hollowpeaks.enemy.EnemyMotion;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Damaged;
import dev.ember2d.kit.platformer.PlatformerBody;

/**
 * Applies Damaged knockback to platformer bodies and enemy motion: a horizontal push away from the hit and a fixed
 * upward pop (a platformer knockback reads better with a hop than with the raw hit vector). Damage events are
 * collected while other systems run and applied at this system's place in the order.
 */
public final class KnockbackSystem extends EntitySystem {

    /** Upward speed of a knocked-back character. */
    static final float POP = 7f;
    /** Seconds an enemy ignores its behaviours after a knockback. */
    static final float ENEMY_STUN = 0.25f;

    private final IntArray targets = new IntArray();
    private final FloatArray pushes = new FloatArray();

    public KnockbackSystem(World world, EventBus events) {
        super(Phase.FIXED, world.family(Knockable.class));
        events.on(Damaged.class, e -> {
            if (e.knockbackX() != 0f || e.knockbackY() != 0f) {
                targets.add(e.target());
                pushes.add(e.knockbackX());
            }
        });
    }

    @Override
    protected void begin() {
        World w = world();
        for (int i = 0; i < targets.size; i++) {
            int target = targets.get(i);
            if (!w.isAlive(target)) {
                continue;
            }
            Knockable k = w.get(target, Knockable.class);
            float scale = k == null ? 1f : k.scale;
            if (scale == 0f) {
                continue;                                  // heavy enemies and bosses
            }
            float push = pushes.get(i) * scale;
            PlatformerBody body = w.get(target, PlatformerBody.class);
            if (body != null) {
                body.vx = push;
                body.vy = POP * scale;
            }
            EnemyMotion motion = w.get(target, EnemyMotion.class);
            if (motion != null) {
                motion.vx = push;
                motion.vy = motion.flying ? 0f : POP * scale;
                motion.stunLeft = ENEMY_STUN;
            }
        }
        targets.clear();
        pushes.clear();
    }

    @Override
    protected void process(int entity, float delta) {
    }
}
```

```java
package com.hollowpeaks.combat;

/** How strongly knockback moves this entity: 1 normal, 0.5 heavy, 0 immovable (bosses). */
public final class Knockable {
    public float scale = 1f;
}
```

Register `Knockable` in `GameComponents` and put it on the player and enemies that can be pushed. The system's
family is `Knockable` so the system is honest about what it touches; the work happens in `begin()` because it
processes a queue, not each entity.

The player's push combines with the HIT state: `PlayerStateSystem` locks input for `hurtSeconds`, and
`PlatformerSystem` still applies gravity to the velocity set here, so the player arcs back and lands.

## 8. Death

`HealthSystem` publishes `Died(entity, killer)` exactly once. Two different reactions:

- **The player:** `PlayerStateSystem` enters DIE ([PLAYER_DEVELOPMENT.md](PLAYER_DEVELOPMENT.md#43-the-system)).
- **Enemies:** `DeathSystem` plays the death animation, stops behaviours and contact damage, drops items, publishes
  `EnemyDefeated` for scoring, and despawns after the animation.

```java
package com.hollowpeaks.combat;

/** An enemy was defeated (scoring, combos, quests). */
public record EnemyDefeated(int enemy, String kind, int killer, int scoreValue, float x, float y) {
}
```

```java
package com.hollowpeaks.combat;

import com.badlogic.gdx.utils.IntArray;
import com.badlogic.gdx.utils.IntFloatMap;
import com.hollowpeaks.enemy.EnemyMotion;
import com.hollowpeaks.enemy.EnemyStats;
import com.hollowpeaks.util.AnimParams;
import dev.ember2d.animation.AnimationStateMachine;
import dev.ember2d.collision.Collider;
import dev.ember2d.core.Phase;
import dev.ember2d.core.Time;
import dev.ember2d.data.PrefabLibrary;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Died;
import dev.ember2d.kit.common.Despawn;
import dev.ember2d.kit.common.Hitbox;
import dev.ember2d.kit.common.Hurtbox;

/**
 * Enemy deaths: on Died, the enemy stops hurting and being hurt, plays its "dead" animation, drops its loot and is
 * reported for scoring; after its defeat time it is despawned. The player's death is PlayerStateSystem's job.
 */
public final class DeathSystem extends EntitySystem {

    private final PrefabLibrary prefabs;
    private final EventBus events;
    private final AnimParams anim;
    private final Time time;
    private final IntArray dying = new IntArray();
    private final IntFloatMap timeLeft = new IntFloatMap();

    public DeathSystem(World world, PrefabLibrary prefabs, EventBus events, AnimParams anim, Time time) {
        super(Phase.FIXED, world.family(EnemyStats.class, Transform.class));
        this.prefabs = prefabs;
        this.events = events;
        this.anim = anim;
        this.time = time;
        events.on(Died.class, this::onDied);
    }

    private void onDied(Died e) {
        World w = world();
        EnemyStats stats = w.get(e.entity(), EnemyStats.class);
        if (stats == null) {
            return;                                      // not an enemy (the player, a crate)
        }
        Transform t = w.get(e.entity(), Transform.class);
        events.publish(new EnemyDefeated(e.entity(), stats.kind, e.killer(), stats.scoreValue,
                t.position.x, t.position.y));
        // Stop interacting: removals are queued while systems run, applied after the current one.
        w.remove(e.entity(), Hitbox.class);
        w.remove(e.entity(), Hurtbox.class);
        w.remove(e.entity(), Collider.class);
        EnemyMotion motion = w.get(e.entity(), EnemyMotion.class);
        if (motion != null) {
            motion.targetVx = 0f;
            motion.stunLeft = Float.MAX_VALUE;          // behaviours stop moving it
        }
        anim.setBool(w.get(e.entity(), AnimationStateMachine.class), "dead", true);
        if (!stats.drop.isEmpty()) {
            prefabs.spawn(w, stats.drop, t.position.x, t.position.y + 0.5f);
        }
        dying.add(e.entity());
        timeLeft.put(e.entity(), stats.defeatSeconds);
    }

    @Override
    protected void begin() {
        float delta = time.fixedDelta();   // begin() runs once per fixed step
        for (int i = dying.size - 1; i >= 0; i--) {
            int e = dying.get(i);
            float left = timeLeft.get(e, 0f) - delta;
            if (left <= 0f || !world().isAlive(e)) {
                timeLeft.remove(e, 0f);
                dying.removeIndex(i);
                Despawn.despawn(world(), e);
            } else {
                timeLeft.put(e, left);
            }
        }
    }

    @Override
    protected void process(int entity, float delta) {
    }
}
```

`EnemyStats` holds `kind`, `scoreValue`, `drop` (a prefab ID or empty) and `defeatSeconds`
([ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md#2-shared-components)).

## 9. Feedback: flashing, blinking, shaking

| Feedback | Tool |
| --- | --- |
| Sprite flashes white on damage | `HitFlash` [kit-common] on the prefab + `HitFlashSystem` |
| Player blinks while invulnerable | `InvulnerabilityBlinkSystem` [game], shown in [ECS_FUNDAMENTALS.md](ECS_FUNDAMENTALS.md#4-systems-are-the-logic) |
| Screen shake | `ctx.renderer().camera().addTrauma(0.3f)` [Ember2D `CameraRig`] in a `Damaged` or `Stomped` handler |
| Hit stop (freeze for a few frames) | `HitStop` below: slow time, count the pause in *unscaled* time |
| Enemy "hurt" animation | `anim.trigger(asm, "hurt")` in a `Damaged` handler |
| Numbers popping up | a `Text` entity [Ember2D] spawned at the hit, with `Lifetime` and a small rise |

Hit stop has one trap: a pause counted with a game timer would itself be slowed down. Count it with
`Time.unscaledDelta()`:

```java
package com.hollowpeaks.combat;

import dev.ember2d.core.Time;

/** A short slow-motion on big hits. Call update() from the gameplay scene's update(). */
public final class HitStop {
    private final Time time;
    private float left;

    public HitStop(Time time) {
        this.time = time;
    }

    public void trigger(float seconds) {
        left = Math.max(left, seconds);
        time.setTimeScale(0.05f);
    }

    public void update() {
        if (left > 0f) {
            left -= time.unscaledDelta();
            if (left <= 0f) {
                time.setTimeScale(1f);
            }
        }
    }
}
```

A small presentation class keeps these out of the rules:

```java
package com.hollowpeaks.combat;

import com.hollowpeaks.player.PlayerControl;
import com.hollowpeaks.util.AnimParams;
import dev.ember2d.animation.AnimationStateMachine;
import dev.ember2d.app.EngineContext;
import dev.ember2d.ecs.World;
import dev.ember2d.kit.common.Damaged;

/** Visual reactions to damage. Owns no rules; created by GameplayScene. */
public final class HurtFeedback {

    public HurtFeedback(EngineContext ctx, World world, AnimParams anim) {
        ctx.events().on(Damaged.class, e -> {
            boolean player = world.has(e.target(), PlayerControl.class);
            ctx.renderer().camera().addTrauma(player ? 0.35f : 0.12f);
            if (!player) {
                anim.trigger(world.get(e.target(), AnimationStateMachine.class), "hurt");
            }
        });
        ctx.events().on(Stomped.class, e -> ctx.renderer().camera().addTrauma(0.15f));
    }
}
```

## 10. Hazards and collectibles, in this design

- **Hazards** are hitboxes on team HOSTILE. A spike is `Hitbox + Team 2` and nothing else; the whole damage path
  (invulnerability, knockback, HIT state, death) is shared with enemies.
  [TRAP_AND_HAZARD_SYSTEM.md](TRAP_AND_HAZARD_SYSTEM.md) adds moving, timed and triggered variants.
- **Instant-death hazards** (pits, lava): `health.damage(player, 999, hazard, 0, 0)` from a trigger, or a hitbox with a
  large `damage`; falling below the map is checked by the level rules ([LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md)).
- **Collectibles** are triggers with a mask of the player's layer; `PickupSystem` reacts to `TriggerEntered`
  ([COLLECTIBLES_AND_SCORING.md](COLLECTIBLES_AND_SCORING.md)).

## 11. Checklist

- [ ] Layers and masks follow the table; a pickup never reacts to an enemy.
- [ ] Enemy projectiles never hurt enemies (teams), and still hit the player.
- [ ] Stomping a slime never also hurts the player (grace period, order: Stomp before Hit).
- [ ] A spiked enemy (`stompable: false`) hurts when landed on.
- [ ] Knockback pushes the player away from the source and pops them up; heavy enemies barely move.
- [ ] Every damage goes through `HealthSystem.damage` (search your code: no direct `health.current -=`).
- [ ] Enemies play their death animation, drop loot, award score once, then disappear.
- [ ] Fast projectiles never pass through one-tile walls.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| A field you set in the Inspector has no effect | the scene entity overrides the prefab value, or the prefab was not saved (`*` in the Prefabs list) |
| A pickup never triggers | its collider is not `trigger: true`, its mask lacks the player's layer bit, or the player has no `Actor` |
| The player takes damage from its own attack | the player's `Team` is missing (team 0 hits everything) |
| Enemies hurt each other | an enemy prefab lacks `Team 2` |
| Damage applies every step while overlapping | `invulnerableSeconds` is 0 on the target |
| Knockback does nothing on the player | `KnockbackSystem` added after `PlayerStateSystem` (order) or the prefab lacks `Knockable` |
| `Died` handler sees a destroyed projectile | look up `Owner` immediately in the handler; `destroyOnHit` despawns in the same step |
