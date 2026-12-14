# Enemy Architecture: 18 Enemies from Reusable Behaviours

The goal: an enemy *type* is a prefab (data), and a new type usually needs **no new Java class**. New Java appears
only for a new *behaviour*, and each behaviour is one small component and one system that every enemy can use.

## 1. The design in one picture

```mermaid
flowchart TB
    subgraph Shared["Shared by every enemy"]
        ES[EnemyStats: kind, score, drop]
        H[Health + Hurtbox + Team 2]
        HB[Hitbox: contact damage]
        EM[EnemyMotion: velocity, gravity, stun]
        SE[Senses: sees the player?]
    end
    subgraph Behaviours["Behaviours: pick any"]
        W[Walker] --- C[Chaser] --- HO[Hopper]
        F[Flyer] --- SW[Swooper] --- PF[PathFollower]
        SH[Shooter] --- CH[Charger] --- EX[Exploder]
    end
    Behaviours -->|write targetVx / targetVy, spawn, damage| EM
    SE -->|read by| Behaviours
    EM --> EMS[EnemyMotionSystem: the only mover]
```

Three rules make it work:

1. **One mover.** Behaviours never move entities. They write *intent* (`EnemyMotion.targetVx`, `targetVy`, or an
   impulse to `vy`), and `EnemyMotionSystem` moves every enemy with gravity and collision. Movement bugs have one
   place to live.
2. **One sense.** `EnemySenseSystem` answers "where is the player, can I see them" once per enemy; behaviours read
   `Senses`, never search for the player themselves.
3. **Later behaviours win.** When two behaviours both write `targetVx` (a Walker that also Chases), the system added
   later overwrites the earlier one. The order in `GameplaySystems` is therefore the priority order: patrol first,
   chase after it, attacks last (an attack can stop movement).

**Why not inheritance?** With `Enemy -> WalkingEnemy -> ShootingWalkingEnemy`, a flying shooter needs a new branch,
and a walker that becomes a flyer in phase 2 is impossible. With components, a flying shooter is `Flyer + Shooter`,
and changing behaviour at run time is `world.add` / `world.remove`.

## 2. Shared components

### `EnemyStats` [game]

```java
package com.hollowpeaks.enemy;

/** What every enemy has: identity, reward, drop, and how long its defeat animation lasts. */
public final class EnemyStats {
    /** Kind ID for scoring, achievements and logs: "slime", "bat". */
    public String kind = "enemy";
    /** Points for defeating it. */
    public int scoreValue = 100;
    /** Prefab ID dropped on defeat ("pickup/coin"), or empty for none. */
    public String drop = "";
    /** Seconds the defeat animation plays before the entity is removed. */
    public float defeatSeconds = 0.4f;
    /** The sprite art faces left (most Pixel Adventure enemies do). */
    public boolean artFacesLeft;
}
```

### `EnemyMotion` [game] and the one mover

```java
package com.hollowpeaks.enemy;

/** An enemy's velocity and movement intent. Behaviours write targets; EnemyMotionSystem moves. */
public final class EnemyMotion {
    public float gravity = 40f;
    public float maxFall = 20f;
    /** How fast vx (and vy when flying) approaches its target, in units per second squared. */
    public float accel = 60f;
    /** No gravity; vy follows targetVy. */
    public boolean flying;

    /** Runtime: desired horizontal speed (behaviours write). */
    public float targetVx;
    /** Runtime: desired vertical speed when flying (behaviours write). */
    public float targetVy;
    /** Runtime: velocity. Behaviours may set vy directly for jumps. */
    public float vx;
    public float vy;
    /** Runtime: standing on something after the last move. */
    public boolean grounded;
    /** Runtime: +1 right, -1 left. Follows movement unless faceTowards is set. */
    public int facing = 1;
    /** Runtime: a behaviour can make the enemy face a side (+1/-1) regardless of movement; 0 = follow movement. */
    public int faceTowards;
    /** Runtime: seconds during which targets are ignored (knockback, death). */
    public float stunLeft;
}
```

```java
package com.hollowpeaks.enemy;

import dev.ember2d.collision.Collision;
import dev.ember2d.collision.MoveResult;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;
import dev.ember2d.render.Sprite;

/**
 * Moves every enemy: velocity towards the behaviours' targets, gravity unless flying, collision through
 * Collision.moveAndSlide (which also updates the Actor's hitX/hitY flags that behaviours read), and sprite facing.
 * Runs after all behaviour systems.
 */
public final class EnemyMotionSystem extends EntitySystem {

    private final Collision collision;

    public EnemyMotionSystem(World world, Collision collision) {
        super(Phase.FIXED, world.family(EnemyMotion.class, EnemyStats.class));
        this.collision = collision;
    }

    @Override
    protected void process(int e, float delta) {
        EnemyMotion m = world().get(e, EnemyMotion.class);
        if (m.stunLeft > 0f) {
            m.stunLeft -= delta;
        } else {
            m.vx = approach(m.vx, m.targetVx, m.accel * delta);
            if (m.flying) {
                m.vy = approach(m.vy, m.targetVy, m.accel * delta);
            }
        }
        if (!m.flying) {
            m.vy = Math.max(m.vy - m.gravity * delta, -m.maxFall);
        }
        if (world().has(e, dev.ember2d.collision.Actor.class)) {
            MoveResult r = collision.moveAndSlide(e, m.vx * delta, m.vy * delta);
            m.grounded = r.hitY && r.normalY > 0f;
            if (r.hitY) {
                m.vy = 0f;
            }
            if (r.hitX) {
                m.vx = 0f;
            }
        } else {
            // No Actor (ghosts that pass through walls): move freely.
            dev.ember2d.ecs.Transform t = world().get(e, dev.ember2d.ecs.Transform.class);
            t.position.add(m.vx * delta, m.vy * delta);
            m.grounded = false;
        }
        updateFacing(e, m);
    }

    private void updateFacing(int e, EnemyMotion m) {
        if (m.faceTowards != 0) {
            m.facing = m.faceTowards;
        } else if (Math.abs(m.vx) > 0.05f) {
            m.facing = m.vx > 0f ? 1 : -1;
        }
        Sprite sprite = world().get(e, Sprite.class);
        if (sprite != null) {
            boolean artLeft = world().get(e, EnemyStats.class).artFacesLeft;
            sprite.flipX = (m.facing < 0) != artLeft;
        }
    }

    static float approach(float value, float target, float step) {
        if (value < target) {
            return Math.min(value + step, target);
        }
        return Math.max(value - step, target);
    }
}
```

### `Senses` [game] and the one sense

```java
package com.hollowpeaks.enemy;

/** What an enemy knows about the player, refreshed by EnemySenseSystem. */
public final class Senses {
    /** Notices the player within this distance (world units). */
    public float detectRange = 7f;
    /** Forgets the player beyond this distance. */
    public float loseRange = 10f;
    /** Walls block sight. */
    public boolean needsLineOfSight = true;
    /** Only notices the player in front of it (ignores the player behind its back). */
    public boolean frontOnly;
    /** Seconds it keeps chasing after losing sight. */
    public float memorySeconds = 2f;

    /** Runtime: aware of the player (sees them, or saw them recently). */
    public boolean aware;
    /** Runtime: sees the player this step. */
    public boolean seesPlayer;
    /** Runtime: distance to the player's centre. */
    public float distance = Float.MAX_VALUE;
    /** Runtime: +1 player to the right, -1 to the left. */
    public int playerSide = 1;
    /** Runtime: the player's position (centre) when last seen. */
    public float playerX;
    public float playerY;
    /** Runtime: seconds since last seen. */
    public float sinceSeen = Float.MAX_VALUE;
}
```

```java
package com.hollowpeaks.enemy;

import com.badlogic.gdx.utils.IntArray;
import com.hollowpeaks.Layers;
import com.hollowpeaks.player.PlayerControl;
import dev.ember2d.collision.Collision;
import dev.ember2d.collision.RayHit;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Family;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.kit.common.Health;

/**
 * Refreshes every enemy's Senses. Line of sight is a ray against terrain only; it is re-checked every
 * SIGHT_INTERVAL steps per enemy, staggered by entity, so 50 enemies cost a few rays per step.
 */
public final class EnemySenseSystem extends EntitySystem {

    static final int SIGHT_INTERVAL = 6;
    /** Eye height above the feet. */
    static final float EYE = 0.6f;

    private final Collision collision;
    private final Family players;
    private final RayHit hit = new RayHit();
    private final int terrain = Layers.mask(Layers.TERRAIN);
    private int player = World.NONE;
    private float px;
    private float py;
    private long step;

    public EnemySenseSystem(World world, Collision collision) {
        super(Phase.FIXED, world.family(Senses.class, Transform.class));
        this.collision = collision;
        this.players = world.family(PlayerControl.class, Transform.class);
    }

    @Override
    protected void begin() {
        step++;
        IntArray list = players.entities();
        player = list.size > 0 ? list.first() : World.NONE;
        if (player != World.NONE) {
            Transform t = world().get(player, Transform.class);
            px = t.position.x;
            py = t.position.y + EYE;
        }
    }

    @Override
    protected void process(int e, float delta) {
        Senses s = world().get(e, Senses.class);
        Health playerHealth = player == World.NONE ? null : world().get(player, Health.class);
        if (player == World.NONE || (playerHealth != null && playerHealth.dead)) {
            s.seesPlayer = false;
            s.aware = false;
            return;
        }
        Transform t = world().get(e, Transform.class);
        float ex = t.position.x;
        float ey = t.position.y + EYE;
        float dx = px - ex;
        float dy = py - ey;
        s.distance = (float) Math.sqrt(dx * dx + dy * dy);
        s.playerSide = dx >= 0f ? 1 : -1;

        boolean inRange = s.distance <= (s.aware ? s.loseRange : s.detectRange);
        boolean inFront = true;
        if (s.frontOnly) {
            EnemyMotion m = world().get(e, EnemyMotion.class);
            inFront = m == null || m.facing == s.playerSide;
        }
        boolean sees = inRange && inFront;
        if (sees && s.needsLineOfSight) {
            // Re-check sight every few steps, staggered by entity, and keep the last answer in between.
            if ((step + e) % SIGHT_INTERVAL == 0) {
                sees = !collision.raycast(ex, ey, px, py, terrain, hit);
            } else {
                sees = s.seesPlayer;
            }
        }
        s.seesPlayer = sees;
        if (sees) {
            s.sinceSeen = 0f;
            s.playerX = px;
            s.playerY = py;
        } else {
            s.sinceSeen += delta;
        }
        s.aware = sees || s.sinceSeen <= s.memorySeconds;
    }
}
```

## 3. The behaviours

Each behaviour: a component with tuning fields and runtime state, and a system over `Behaviour + EnemyMotion` (plus
`Senses` when it reacts to the player). All are in `com.hollowpeaks.enemy.behaviour`.

### Walker: patrol back and forth, turn at walls and ledges

```java
public final class Walker {
    public float speed = 2f;
    /** Turn around at ledges instead of walking off. */
    public boolean turnAtLedges = true;
    /** Stop patrolling while aware of the player (a Chaser or Shooter takes over). */
    public boolean pauseWhenAware = false;
    /** Runtime. */
    public int direction = -1;
}
```

```java
public final class WalkerSystem extends EntitySystem {

    private final Collision collision;
    private final RayHit hit = new RayHit();
    private final Rectangle box = new Rectangle();
    private final int ground = Layers.mask(Layers.TERRAIN, Layers.PLATFORM);

    public WalkerSystem(World world, Collision collision) {
        super(Phase.FIXED, world.family(Walker.class, EnemyMotion.class, Transform.class));
        this.collision = collision;
    }

    @Override
    protected void process(int e, float delta) {
        Walker w = world().get(e, Walker.class);
        EnemyMotion m = world().get(e, EnemyMotion.class);
        Senses senses = world().get(e, Senses.class);
        if (w.pauseWhenAware && senses != null && senses.aware) {
            m.targetVx = 0f;
            return;
        }
        Actor actor = world().get(e, Actor.class);
        if (actor != null && actor.hitX) {
            w.direction = -w.direction;                       // bumped into a wall last move
        } else if (w.turnAtLedges && m.grounded && !groundAhead(e, w.direction)) {
            w.direction = -w.direction;
        }
        m.targetVx = w.direction * w.speed;
    }

    /** A short ray down from just in front of the leading foot. */
    private boolean groundAhead(int e, int direction) {
        collision.bounds(e, box);
        float x = direction > 0 ? box.x + box.width + 0.05f : box.x - 0.05f;
        return collision.raycast(x, box.y + 0.1f, x, box.y - 0.6f, ground, hit);
    }
}
```

*(Imports for the systems in this chapter follow the pattern of `EnemyMotionSystem` above: `dev.ember2d.collision.*`,
`dev.ember2d.core.Phase`, `dev.ember2d.ecs.*`, `com.badlogic.gdx.math.Rectangle`, `com.hollowpeaks.Layers`.)*

### Chaser: run at the player while aware

```java
public final class Chaser {
    public float speed = 4f;
    /** Stop this close to the player (horizontal distance). */
    public float stopDistance = 0.6f;
}

public final class ChaserSystem extends EntitySystem {
    public ChaserSystem(World world) {
        super(Phase.FIXED, world.family(Chaser.class, Senses.class, EnemyMotion.class, Transform.class));
    }

    @Override
    protected void process(int e, float delta) {
        Senses s = world().get(e, Senses.class);
        if (!s.aware) {
            return;                                            // leave targetVx to a Walker, or to 0
        }
        Chaser c = world().get(e, Chaser.class);
        EnemyMotion m = world().get(e, EnemyMotion.class);
        float dx = s.playerX - world().get(e, Transform.class).position.x;
        m.targetVx = Math.abs(dx) <= c.stopDistance ? 0f : Math.signum(dx) * c.speed;
    }
}
```

### Hopper: jumps, towards the player when aware

```java
public final class Hopper {
    public float jumpSpeed = 11f;
    public float jumpX = 3f;
    public float interval = 1.2f;
    /** Runtime. */
    public float wait = 0.5f;
    public int direction = -1;
}

public final class HopperSystem extends EntitySystem {
    private final EventBus events;

    public HopperSystem(World world, EventBus events) {
        super(Phase.FIXED, world.family(Hopper.class, EnemyMotion.class));
        this.events = events;
    }

    @Override
    protected void process(int e, float delta) {
        Hopper h = world().get(e, Hopper.class);
        EnemyMotion m = world().get(e, EnemyMotion.class);
        if (!m.grounded) {
            return;                                            // keep the jump's horizontal speed in the air
        }
        m.targetVx = 0f;                                       // stand still between hops
        h.wait -= delta;
        if (h.wait > 0f) {
            return;
        }
        Senses s = world().get(e, Senses.class);
        if (s != null && s.aware) {
            h.direction = s.playerSide;
        } else {
            Actor a = world().get(e, Actor.class);
            if (a != null && a.hitX) {
                h.direction = -h.direction;
            }
        }
        m.vy = h.jumpSpeed;                                    // an impulse: write the velocity directly
        m.vx = h.direction * h.jumpX;
        m.targetVx = m.vx;
        h.wait = h.interval;
        events.publish(new EnemyJumped(e));
    }
}

public record EnemyJumped(int enemy) { }
```

### Flyer: hover around home, drift towards the player when aware

```java
public final class Flyer {
    public float speed = 2.5f;
    public float bobAmplitude = 0.4f;
    public float bobFrequency = 1.5f;
    /** Horizontal patrol half-width around home; 0 to hover in place. */
    public float patrolRange = 3f;
    /** Follow the player while aware, staying this far above them. */
    public boolean followPlayer;
    public float followHeight = 2.5f;
    /** Runtime. */
    public float homeX = Float.NaN;
    public float homeY;
    public float time;
    public int direction = 1;
}

public final class FlyerSystem extends EntitySystem {
    public FlyerSystem(World world) {
        super(Phase.FIXED, world.family(Flyer.class, EnemyMotion.class, Transform.class));
    }

    @Override
    protected void process(int e, float delta) {
        Flyer f = world().get(e, Flyer.class);
        EnemyMotion m = world().get(e, EnemyMotion.class);
        Transform t = world().get(e, Transform.class);
        m.flying = true;
        if (Float.isNaN(f.homeX)) {
            f.homeX = t.position.x;
            f.homeY = t.position.y;
        }
        f.time += delta;
        float bob = MathUtils.cos(f.time * f.bobFrequency * MathUtils.PI2) * f.bobAmplitude * f.bobFrequency;

        Senses s = world().get(e, Senses.class);
        if (f.followPlayer && s != null && s.aware) {
            float tx = s.playerX - t.position.x;
            float ty = (s.playerY + f.followHeight) - t.position.y;
            m.targetVx = MathUtils.clamp(tx, -1f, 1f) * f.speed;
            m.targetVy = MathUtils.clamp(ty, -1f, 1f) * f.speed + bob;
            return;
        }
        if (f.patrolRange > 0f) {
            if (t.position.x > f.homeX + f.patrolRange) {
                f.direction = -1;
            } else if (t.position.x < f.homeX - f.patrolRange) {
                f.direction = 1;
            }
            m.targetVx = f.direction * f.speed;
        } else {
            m.targetVx = 0f;
        }
        m.targetVy = (f.homeY - t.position.y) * 2f + bob;       // spring back to home height
    }
}
```

### Swooper: dives at the player from above, then returns

```java
public final class Swooper {
    public enum Step { WAIT, DIVE, RETURN }
    public float diveSpeed = 9f;
    public float returnSpeed = 4f;
    /** Dives only when the player is below and within this horizontal distance. */
    public float triggerX = 4f;
    public float cooldown = 1.5f;
    /** Runtime. */
    public Step step = Step.WAIT;
    public float stepTime;
    public float targetX;
    public float targetY;
}

public final class SwooperSystem extends EntitySystem {
    public SwooperSystem(World world) {
        super(Phase.FIXED, world.family(Swooper.class, Flyer.class, Senses.class, EnemyMotion.class, Transform.class));
    }

    @Override
    protected void process(int e, float delta) {
        Swooper sw = world().get(e, Swooper.class);
        Senses s = world().get(e, Senses.class);
        EnemyMotion m = world().get(e, EnemyMotion.class);
        Transform t = world().get(e, Transform.class);
        Flyer f = world().get(e, Flyer.class);
        sw.stepTime += delta;
        switch (sw.step) {
            case WAIT -> {
                boolean below = s.seesPlayer && s.playerY < t.position.y
                        && Math.abs(s.playerX - t.position.x) <= sw.triggerX;
                if (below && sw.stepTime >= sw.cooldown) {
                    sw.targetX = s.playerX;
                    sw.targetY = s.playerY;
                    enter(sw, Swooper.Step.DIVE);
                }
            }
            case DIVE -> {
                steer(m, t, sw.targetX, sw.targetY, sw.diveSpeed);
                if (t.position.dst(sw.targetX, sw.targetY) < 0.3f || sw.stepTime > 1.2f) {
                    enter(sw, Swooper.Step.RETURN);
                }
            }
            case RETURN -> {
                steer(m, t, f.homeX, f.homeY, sw.returnSpeed);
                if (t.position.dst(f.homeX, f.homeY) < 0.3f) {
                    enter(sw, Swooper.Step.WAIT);
                }
            }
        }
    }

    private static void steer(EnemyMotion m, Transform t, float x, float y, float speed) {
        float dx = x - t.position.x;
        float dy = y - t.position.y;
        float len = Math.max(0.0001f, (float) Math.sqrt(dx * dx + dy * dy));
        m.targetVx = dx / len * speed;
        m.targetVy = dy / len * speed;
    }

    private static void enter(Swooper sw, Swooper.Step next) {
        sw.step = next;
        sw.stepTime = 0f;
    }
}
```

`SwooperSystem` is added **after** `FlyerSystem`, so during a dive its targets win; while waiting it writes
nothing and the Flyer hovers. That is the "later behaviours win" rule doing the arbitration.

### PathFollower: follows a path drawn in Tiled

Two ways to give it a path:

- **In Tiled** (when the path follows the level's shape): draw a polyline object (no class) in the `markers` layer and
  give the enemy object a custom property `PathFollower.path` that references it. `MapSpawner` fills the `float[]`
  field with the referenced object's vertices in world units. The enemy is then a map object, not a scene entity.
- **In the editor** (short paths): a scene entity with the prefab, and `PathFollower.path` typed in the Inspector as
  numbers (`x0, y0, x1, y1, ...` in world units; **Raw JSON** shows `"path": [10, 4, 14, 4, 14, 7]`). Read the points
  off the Scene View: the Inspector shows the position of whatever you drag.

```java
public final class PathFollower {
    /** x0, y0, x1, y1, ... in world units (from a Tiled polyline reference). */
    public float[] path;
    public float speed = 3f;
    /** Ping-pong along the path instead of looping back to the first point. */
    public boolean pingPong = true;
    /** Runtime. */
    public int target = 1;
    public int step = 1;
}

public final class PathFollowerSystem extends EntitySystem {
    public PathFollowerSystem(World world) {
        super(Phase.FIXED, world.family(PathFollower.class, EnemyMotion.class, Transform.class));
    }

    @Override
    protected void process(int e, float delta) {
        PathFollower p = world().get(e, PathFollower.class);
        if (p.path == null || p.path.length < 4) {
            return;
        }
        EnemyMotion m = world().get(e, EnemyMotion.class);
        Transform t = world().get(e, Transform.class);
        m.flying = true;
        float tx = p.path[p.target * 2];
        float ty = p.path[p.target * 2 + 1];
        float dx = tx - t.position.x;
        float dy = ty - t.position.y;
        float dist = (float) Math.sqrt(dx * dx + dy * dy);
        if (dist < p.speed * delta * 1.5f) {
            advance(p);
            return;
        }
        m.targetVx = dx / dist * p.speed;
        m.targetVy = dy / dist * p.speed;
        m.accel = 1000f;                                        // follow the path exactly
    }

    private static void advance(PathFollower p) {
        int count = p.path.length / 2;
        int next = p.target + p.step;
        if (next >= count || next < 0) {
            if (p.pingPong) {
                p.step = -p.step;
                next = p.target + p.step;
            } else {
                next = 0;
            }
        }
        p.target = next;
    }
}
```

For path followers that should ignore walls (a saw on a rail, a ghost), leave `Actor` out of the prefab;
`EnemyMotionSystem` then moves them without collision.

### Shooter: aims and fires projectiles

```java
public final class Shooter {
    /** Projectile prefab ID. */
    public String projectile = "projectile/arrow";
    public float projectileSpeed = 8f;
    /** Fires only when the player is within this distance and seen. */
    public float range = 8f;
    public float cooldown = 2f;
    /** Seconds of aiming (animation "aim") before the shot; the enemy stops moving. */
    public float windup = 0.4f;
    /** Shots per volley, and the spread between them in degrees. */
    public int volley = 1;
    public float spreadDegrees = 10f;
    /** Aim at the player in 2D; false shoots horizontally. */
    public boolean aimAtPlayer;
    /** Projectile start, relative to the feet, x mirrored by facing. */
    public float muzzleX = 0.5f;
    public float muzzleY = 0.6f;
    /** Fire without seeing the player (turrets, trap launchers). */
    public boolean alwaysFire;
    /** Runtime. */
    public float cooldownLeft = 1f;
    public float windupLeft = -1f;
}
```

```java
public final class ShooterSystem extends EntitySystem {

    private final PrefabLibrary prefabs;
    private final EventBus events;
    private final AnimParams anim;

    public ShooterSystem(World world, PrefabLibrary prefabs, EventBus events, AnimParams anim) {
        super(Phase.FIXED, world.family(Shooter.class, Transform.class));
        this.prefabs = prefabs;
        this.events = events;
        this.anim = anim;
    }

    @Override
    protected void process(int e, float delta) {
        if (!Armable.armed(world(), e)) {
            return;                                             // trap launchers wait for their zone (traps chapter)
        }
        Shooter s = world().get(e, Shooter.class);
        Senses senses = world().get(e, Senses.class);
        EnemyMotion m = world().get(e, EnemyMotion.class);
        boolean canSee = s.alwaysFire || (senses != null && senses.seesPlayer && senses.distance <= s.range);
        s.cooldownLeft -= delta;

        if (s.windupLeft >= 0f) {                               // aiming
            if (m != null) {
                m.targetVx = 0f;                                // stand still while aiming (runs after movers)
                if (senses != null) {
                    m.faceTowards = senses.playerSide;
                }
            }
            s.windupLeft -= delta;
            if (s.windupLeft < 0f) {
                fire(e, s, senses, m);
                s.cooldownLeft = s.cooldown;
                if (m != null) {
                    m.faceTowards = 0;
                }
            }
            return;
        }
        if (canSee && s.cooldownLeft <= 0f) {
            s.windupLeft = s.windup;
            anim.trigger(world().get(e, AnimationStateMachine.class), "aim");
        }
    }

    private void fire(int shooter, Shooter s, Senses senses, EnemyMotion m) {
        World w = world();
        Transform t = w.get(shooter, Transform.class);
        int facing = m != null ? m.facing : (senses != null ? senses.playerSide : 1);
        float x = t.position.x + s.muzzleX * facing;
        float y = t.position.y + s.muzzleY;
        float baseAngle = facing > 0 ? 0f : 180f;
        if (s.aimAtPlayer && senses != null) {
            baseAngle = MathUtils.atan2(senses.playerY - y, senses.playerX - x) * MathUtils.radiansToDegrees;
        }
        for (int i = 0; i < s.volley; i++) {
            float angle = baseAngle + (i - (s.volley - 1) / 2f) * s.spreadDegrees;
            int shot = prefabs.spawn(w, s.projectile, x, y);
            Projectile p = w.get(shot, Projectile.class);
            p.vx = MathUtils.cosDeg(angle) * s.projectileSpeed;
            p.vy = MathUtils.sinDeg(angle) * s.projectileSpeed;
            Owner owner = w.get(shot, Owner.class);
            if (owner != null) {
                owner.entity = w.ref(shooter);
            }
            Team shooterTeam = w.get(shooter, Team.class);
            Team shotTeam = w.get(shot, Team.class);
            if (shooterTeam != null && shotTeam != null) {
                shotTeam.id = shooterTeam.id;
            }
        }
        anim.trigger(w.get(shooter, AnimationStateMachine.class), "shoot");
        events.publish(new EnemyShot(shooter, x, y));
    }
}

public record EnemyShot(int enemy, float x, float y) { }
```

`Shooter` does not require `EnemyMotion` or `Senses`: a wall-mounted arrow trap is `Shooter (alwaysFire) +
Transform + Sprite`, which is how [traps](TRAP_AND_HAZARD_SYSTEM.md) reuse it.

### Charger

Shown in full in [STATE_MACHINE.md](STATE_MACHINE.md#4-enemy-state-machines): wind up, rush, stunned on hitting a
wall.

### Exploder: arms near the player, blinks, explodes

```java
public final class Exploder {
    public enum Step { IDLE, ARMED }
    public float triggerRange = 2f;
    public float fuseSeconds = 1.2f;
    public float radius = 2f;
    public int damage = 2;
    public float knockback = 12f;
    /** Prefab spawned at the explosion (visual only), or empty. */
    public String effect = "fx/explosion";
    /** Runtime. */
    public Step step = Step.IDLE;
    public float fuseLeft;
}

public record Exploded(int source, float x, float y, float radius) { }
```

```java
public final class ExploderSystem extends EntitySystem {

    private final Collision collision;
    private final HealthSystem health;
    private final PrefabLibrary prefabs;
    private final EventBus events;
    private final Rectangle area = new Rectangle();
    private final IntArray hits = new IntArray();
    private final int victims = Layers.mask(Layers.PLAYER, Layers.ENEMY);

    public ExploderSystem(World world, Collision collision, HealthSystem health, PrefabLibrary prefabs,
            EventBus events) {
        super(Phase.FIXED, world.family(Exploder.class, Transform.class));
        this.collision = collision;
        this.health = health;
        this.prefabs = prefabs;
        this.events = events;
    }

    @Override
    protected void process(int e, float delta) {
        Exploder x = world().get(e, Exploder.class);
        Senses s = world().get(e, Senses.class);
        switch (x.step) {
            case IDLE -> {
                if (s != null && s.seesPlayer && s.distance <= x.triggerRange) {
                    x.step = Exploder.Step.ARMED;
                    x.fuseLeft = x.fuseSeconds;
                    HitFlash flash = world().get(e, HitFlash.class);   // reuse kit-common's flash: glows while armed
                    if (flash != null) {
                        flash.left = x.fuseSeconds;
                    }
                }
            }
            case ARMED -> {
                EnemyMotion m = world().get(e, EnemyMotion.class);
                if (m != null) {
                    m.targetVx = 0f;
                }
                x.fuseLeft -= delta;
                if (x.fuseLeft <= 0f) {
                    explode(e, x);
                }
            }
        }
    }

    private void explode(int e, Exploder x) {
        World w = world();
        Transform t = w.get(e, Transform.class);
        float cx = t.position.x;
        float cy = t.position.y + 0.5f;
        area.set(cx - x.radius, cy - x.radius, x.radius * 2f, x.radius * 2f);
        hits.clear();
        collision.overlapBox(area, victims, hits);
        for (int i = 0; i < hits.size; i++) {
            int target = hits.get(i);
            if (target == e || !w.has(target, Health.class)) {
                continue;
            }
            Transform tt = w.get(target, Transform.class);
            float dir = Math.signum(tt.position.x - cx);
            health.damage(target, x.damage, e, dir * x.knockback, 0f);   // hurts the player AND other enemies
        }
        if (!x.effect.isEmpty()) {
            prefabs.spawn(w, x.effect, cx, cy);
        }
        events.publish(new Exploded(e, cx, cy, x.radius));
        Despawn.despawn(w, e);                                  // no score: it blew itself up
    }
}
```

The explosion hurts other enemies on purpose (luring a bomber into a group is a strategy). To make it hurt only the
player, change `victims` to `Layers.mask(Layers.PLAYER)`.

## 4. Three complete enemies, no new Java

Once the behaviour systems exist, an enemy is made entirely in the editor:

1. **Sprites and clips:** import `gfx/slime/` (drop the folder on the editor), then Animation tab › **Make Clips...**
   from `gfx/slime` → `anim.slime`. Set `once` on `hit` and `die`.
2. **Animation state machine:** **File › New Animation...** on `anim.slime`, name `slime`. Parameters `hurt`
   (trigger) and `dead` (bool), the transitions to `hit` and `die`. Try them in the simulator.
3. **Prefab:** **Prefabs** › **New...** `enemy/slime`, then **Add Component** for each component below. `layer` 2,
   `mask` 33 and `Team.id` 2 are the same for every enemy: make the first enemy, then **Duplicate...** it for the
   next one and change only what differs.
4. **Check:** **Preview** (the collider over the art), no *[error]* in the list, Problems empty.
5. **Place:** in a level's scene file, **Add Entity** with **Prefab** `enemy/slime`, drag it in the Scene View.
6. **Play** (`Ctrl+F5` on the level). While it runs, change `Walker.speed` in the prefab and `Ctrl+S`: the level
   restarts with the new speed. `F6` and **World › Live** show `EnemyMotion` and `Senses` values as the game has them.

What the editor saves for each:

### Slime: a walker you can stomp

```json
// prefabs/enemy/slime.json
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.slime_idle", "origin": [22, 0], "z": 2 },
    "Collider": { "box": { "x": -0.55, "y": 0, "width": 1.1, "height": 0.9 }, "layer": 2, "mask": 33 },
    "Actor": {},
    "Animator": { "clipSet": "anim.slime", "clip": "walk" },
    "AnimationStateMachine": { "definition": "asm.slime" },
    "EnemyStats": { "kind": "slime", "scoreValue": 100, "drop": "pickup/coin", "artFacesLeft": true },
    "EnemyMotion": {},
    "Walker": { "speed": 1.5, "turnAtLedges": true },
    "Health": { "max": 1 },
    "Hurtbox": {},
    "Team": { "id": 2 },
    "Hitbox": { "box": { "x": -0.45, "y": 0.1, "width": 0.9, "height": 0.6 }, "damage": 1, "knockback": 9 },
    "Stompable": { "bounce": 12 },
    "Knockable": { "scale": 1 },
    "HitFlash": {} } }
```

### Bat: hovers, swoops at the player

```json
// prefabs/enemy/bat.json
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.bat_fly", "origin": [23, 0], "z": 3 },
    "Collider": { "box": { "x": -0.4, "y": 0.2, "width": 0.8, "height": 0.6 }, "layer": 2, "mask": 33 },
    "Actor": {},
    "Animator": { "clipSet": "anim.bat", "clip": "fly" },
    "AnimationStateMachine": { "definition": "asm.bat" },
    "EnemyStats": { "kind": "bat", "scoreValue": 150, "artFacesLeft": true },
    "EnemyMotion": { "flying": true, "accel": 30 },
    "Senses": { "detectRange": 6, "needsLineOfSight": true },
    "Flyer": { "speed": 1.5, "patrolRange": 2, "bobAmplitude": 0.3 },
    "Swooper": { "diveSpeed": 9, "triggerX": 3.5 },
    "Health": { "max": 1 }, "Hurtbox": {}, "Team": { "id": 2 },
    "Hitbox": { "box": { "x": -0.35, "y": 0.25, "width": 0.7, "height": 0.5 }, "damage": 1, "knockback": 8 },
    "Stompable": { "bounce": 11 },
    "Knockable": {}, "HitFlash": {} } }
```

### Goblin archer: patrols, stops and shoots when it sees you

```json
// prefabs/enemy/goblin_archer.json
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.goblin_idle", "origin": [16, 0], "z": 2 },
    "Collider": { "box": { "x": -0.4, "y": 0, "width": 0.8, "height": 1.2 }, "layer": 2, "mask": 33 },
    "Actor": {},
    "Animator": { "clipSet": "anim.goblin", "clip": "walk" },
    "AnimationStateMachine": { "definition": "asm.goblin" },
    "EnemyStats": { "kind": "goblin_archer", "scoreValue": 250, "drop": "pickup/coin" },
    "EnemyMotion": {},
    "Senses": { "detectRange": 9, "loseRange": 11, "frontOnly": true },
    "Walker": { "speed": 1.2, "pauseWhenAware": true },
    "Shooter": { "projectile": "projectile/arrow", "projectileSpeed": 9, "range": 9, "cooldown": 1.8,
                 "windup": 0.45, "muzzleX": 0.5, "muzzleY": 0.7 },
    "Health": { "max": 2 }, "Hurtbox": {}, "Team": { "id": 2 },
    "Hitbox": { "box": { "x": -0.35, "y": 0.1, "width": 0.7, "height": 1.0 }, "damage": 1, "knockback": 8 },
    "Stompable": {}, "Knockable": {}, "HitFlash": {} } }
```

The goblin's `.asm.json` declares `aim` and `shoot` triggers (the `ShooterSystem` writes them through `AnimParams`),
`hurt` and `dead`.

## 5. The full roster

Eighteen enemies across six areas from ten behaviours. Bold marks the behaviour that makes each one different.

| # | Enemy | Area | Components (beyond the shared set) | New Java? |
| --- | --- | --- | --- | --- |
| 1 | Slime | Meadow | Walker, Stompable | no |
| 2 | Angry Pig | Meadow | Walker, **Chaser** (speeds up when it sees you), Senses | no |
| 3 | Bunny | Meadow | **Hopper**, Senses | no |
| 4 | Bat | Caverns | Flyer, **Swooper**, Senses | no |
| 5 | Rock Head | Caverns | **Charger** (vertical variant: a crusher), no Stompable | small: `vertical` flag in Charger |
| 6 | Mushroom | Caverns | Walker, **Stompable false**, spores via Shooter (`alwaysFire`, slow puff) | no |
| 7 | Goblin Archer | Ruins | Walker, **Shooter** (aim), Senses | no |
| 8 | Ghost | Ruins | **PathFollower** without Actor (through walls), invisible until near (a `Sprite.tint` fade in a tiny system) | small: `FadeNearPlayer` |
| 9 | Turtle | Ruins | Walker, **spiked phase**: `TimedToggle` switching `Stompable.stompable` | reuses the trap's TimedToggle |
| 10 | Snowball Yeti | Frost | Walker, **Shooter** (`gravity` projectiles thrown in an arc, `aimAtPlayer`) | no |
| 11 | Ice Bird | Frost | Flyer (`followPlayer`), Shooter (drops icicles straight down: angle -90) | no |
| 12 | Penguin Slider | Frost | **Charger** (slides on ice, long `maxChargeSeconds`) | no |
| 13 | Bomb Beetle | Forge | Chaser, **Exploder** | no |
| 14 | Fire Imp | Forge | Hopper, Shooter (fireball volley of 3) | no |
| 15 | Magma Worm | Forge | **Burrower**: hides (no Hurtbox) and erupts under the player | yes: `Burrower` + system |
| 16 | Cloud Spirit | Sky | Flyer, PathFollower, Shooter (lightning straight down) | no |
| 17 | Sky Knight | Sky | Walker, Chaser, **Shield**: blocks damage from the front | yes: `Shield` + system |
| 18 | Mimic Chest | any | Senses, Hopper (wakes when near), **disguise** (looks like a pickup until aware) | small: `Disguise` |

Only three enemies need a genuinely new behaviour (`Burrower`, `Shield`, and the small `FadeNearPlayer` and
`Disguise` helpers). Each is written with the recipe below, and each becomes available to every future enemy.

### Writing a new behaviour: Shield

A worked example of the recipe: a component, a system, registration, ordering.

```java
/** Blocks damage that comes from the direction it faces. */
public final class Shield {
    /** Damage from the front is ignored; from behind applies. */
    public boolean blocksFront = true;
}
```

Damage goes through `HealthSystem.damage`, which you do not control. The clean way to block is to make the enemy
briefly invulnerable *before* the hit is processed, when an attack is coming from the front: the player's attack
hitbox is placed by `PlayerAttackSystem`, which runs before `HitSystem`, so a `ShieldSystem` placed between them can
check the player's facing and the shield's facing and set `Health.invulnerableLeft` for that step:

```java
public final class ShieldSystem extends EntitySystem {
    private final Family attackers;

    public ShieldSystem(World world) {
        super(Phase.FIXED, world.family(Shield.class, Health.class, EnemyMotion.class, Transform.class));
        this.attackers = world.family(PlayerControl.class, Hitbox.class, Transform.class);
    }

    @Override
    protected void process(int e, float delta) {
        EnemyMotion m = world().get(e, EnemyMotion.class);
        Transform t = world().get(e, Transform.class);
        IntArray list = attackers.entities();
        for (int i = 0; i < list.size; i++) {
            int a = list.get(i);
            Hitbox hb = world().get(a, Hitbox.class);
            if (!hb.active) {
                continue;
            }
            float side = Math.signum(world().get(a, Transform.class).position.x - t.position.x);
            if (side == m.facing) {                              // attacker in front of the shield
                Health h = world().get(e, Health.class);
                h.invulnerableLeft = Math.max(h.invulnerableLeft, 0.05f);
            }
        }
    }
}
```

Register `Shield`, add `ShieldSystem` right after `PlayerAttackSystem` and before `HitSystem`, publish a
`ShieldBlocked` event if you want a "clang" sound, and every future enemy can carry a shield.

## 6. Configuration without prefab inheritance

Ember2D prefabs have no `extends`. Three ways to keep variants manageable, from simplest:

1. **Per-instance values.** A tougher slime in level 4 is the same `enemy/slime` scene entity with `Health.max = 3`
   and `Walker.speed = 2.2` set in the Inspector (only those two values are saved in the scene file; the rest still
   come from the prefab). On a Tiled object, the same is two custom properties. Best for one-off variants.
2. **Small variant prefabs.** Prefabs › **Duplicate...** `enemy/slime` → `enemy/slime_red` and change the values.
   Repetition in data is acceptable; keep variants next to their base and compare them when you change the base.
3. **Generated prefabs.** When an enemy family grows (eight slime colours), write the variants from one template with
   a script in `assets-src/` (Python or a Gradle task), the same way the engine's demos generate their assets. The
   generated JSON is committed; the template is the source.

**Stats and difficulty.** Prefer component fields over a separate stats table: `Health.max`, `Walker.speed`,
`Shooter.cooldown` are already data, editable in the Prefabs panel, per instance in the Inspector, and live in the
game's F1 dev tools. Global difficulty uses
`Health.damageMultiplier` [kit-common] on the player (easy 1, hard 2 with doubled hit points), or a
`DifficultySystem` that scales fields once when enemies spawn (listen to `EntitySpawned`, subscribed before the level's
scene file loads).

**Renaming and deleting enemies.** Prefabs › **Rename...** moves the file and changes the ID in every scene file;
map objects that use it are listed in Problems to fix in Tiled, and code that names the ID (`"enemy/slime"`) is
yours to change. **Delete...** lists every use first.

**Prefab versions.** Every prefab carries `"version"`. When you change a component in a way old files cannot load,
raise the game's version (`PrefabLibrary.setVersion`) and add a migration (`addMigration`). The Prefabs panel marks
files below the highest version as `[old v1]`; it does not migrate them for you.

## 7. Enemy factories

The prefab is the factory. Code that spawns enemies (bosses summoning, spawners) calls
`prefabs.spawn(world, "enemy/slime", x, y)`. When spawning needs setup, write a short function next to the caller:

```java
/** Summons a minion that is immediately aware of the player (no wake-up delay). */
static int summon(World world, PrefabLibrary prefabs, String prefab, float x, float y, int boss) {
    int minion = prefabs.spawn(world, prefab, x, y);
    Senses s = world.get(minion, Senses.class);
    if (s != null) {
        s.detectRange = 999f;                                    // the boss tells it where you are
    }
    Owner owner = world.get(minion, Owner.class);
    if (owner != null) {
        owner.entity = world.ref(boss);
    }
    return minion;
}
```

For waves (an ambush), place an entity with a `Spawner` [kit-common] in the level (Scene View) with `prefab`,
`interval`, `burst`, `total`, `maxAlive` and `waitFor` (the name of a `TriggerZone` entity): data-driven waves
without code.

## 8. When to use `kit-ai`

`kit-ai` [Ember2D] offers blackboards, senses, behaviour trees and utility AI, all from JSON. It shines when an enemy
has many options and must choose by situation. For most platformer enemies the behaviours above are simpler and
easier to tune. Consider `kit-ai` for elite enemies or bosses with many moves.

What you would need to add: `kit-ai`'s behaviour trees move agents through a `Mover` interface, and Ember2D ships only
a top-down implementation. A platformer version is small:

```java
package com.hollowpeaks.enemy;

import com.badlogic.gdx.utils.IntFloatMap;
import dev.ember2d.collision.Actor;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.kit.ai.tree.Mover;

/**
 * Lets kit-ai behaviour trees ("move_to") walk platformer enemies through EnemyMotion. Horizontal only: the target's
 * y is ignored, so a tree jumps with its own action. Arrives within ARRIVE_DISTANCE, or when a wall stops it.
 */
public final class PlatformerMover implements Mover {

    static final float ARRIVE_DISTANCE = 0.25f;

    private final World world;
    private final float walkSpeed;
    private final IntFloatMap targetX = new IntFloatMap();

    public PlatformerMover(World world, float walkSpeed) {
        this.world = world;
        this.walkSpeed = walkSpeed;
    }

    @Override
    public void moveTo(int agent, float x, float y, float speedScale) {
        targetX.put(agent, x);
        EnemyMotion m = world.get(agent, EnemyMotion.class);
        Transform t = world.get(agent, Transform.class);
        if (m != null && t != null) {
            float dx = x - t.position.x;
            m.targetVx = Math.abs(dx) <= ARRIVE_DISTANCE ? 0f : Math.signum(dx) * walkSpeed * speedScale;
        }
    }

    @Override
    public boolean arrived(int agent) {
        if (!targetX.containsKey(agent)) {
            return true;
        }
        Transform t = world.get(agent, Transform.class);
        Actor actor = world.get(agent, Actor.class);
        boolean blocked = actor != null && actor.hitX;
        return t == null || blocked || Math.abs(targetX.get(agent, 0f) - t.position.x) <= ARRIVE_DISTANCE;
    }

    @Override
    public void stop(int agent) {
        targetX.remove(agent, 0f);
        EnemyMotion m = world.get(agent, EnemyMotion.class);
        if (m != null) {
            m.targetVx = 0f;
        }
    }
}
```

`moveTo` sets the target velocity once; because trees re-issue `move_to` while running, the direction stays current.
Give it to `kit-ai`'s `BehaviourSystem` as its mover (see the kit's javadoc for the constructor), and let
`EnemyMotionSystem` do the moving as for every other enemy.

Read `wiki/AI-Behaviours.md` and `documents/guide/06-ai.md` before adopting it.

## 9. Checklist

- [ ] Every enemy prefab has `EnemyStats`, `EnemyMotion` (or is static), `Health`, `Hurtbox`, `Team 2`, a contact
      `Hitbox`, and is registered on layer 2.
- [ ] Behaviour systems are added in priority order, before `EnemyMotionSystem`.
- [ ] No behaviour system moves a `Transform` directly (except free-moving ghosts through `EnemyMotionSystem`).
- [ ] Line of sight is throttled; 50 enemies on screen keep the fixed step under 1 ms on desktop.
- [ ] Each of the three example enemies works from its prefab alone.
- [ ] A new enemy built from existing behaviours takes one prefab (Prefabs panel), one clip set and state machine
      (Animation tab), and one placement in the Scene View: no Java.
