# Traps, Hazards and Environmental Objects

A hazard is anything that hurts the player without being an enemy. In this architecture a hazard is **a hitbox on
the hostile team**, plus at most one small component that makes it move or switch. Damage, invulnerability,
knockback, the HIT state and death are all inherited from the combat design for free.

## 1. The building blocks

| Block | Kind | Gives |
| --- | --- | --- |
| `Hitbox` + `Team 2` | kit-common | hurts the player (and never enemies) |
| `MovingPlatform` | kit-platformer | back-and-forth motion along x or y, carrying riders when `Solid` |
| `PathFollower` (no `Actor`) | game, from the enemy chapter | motion along any Tiled polyline |
| `Shooter` (`alwaysFire`) | game, from the enemy chapter | projectile launchers |
| `Lifetime` | kit-common | temporary hazards (a shockwave, a falling icicle) |
| **`TimedToggle`** | game, new | on/off cycles: fire jets, retracting spikes, lasers |
| **`Orbit`** | game, new | circles and pendulums: rotating blades, swinging maces |
| **`Crumble`** | game, new | platforms that shake, fall and respawn |
| **`FallingRock`** | game, new | objects that drop when the player passes below |
| **`Armable`** | game, new | "only when switched on by a zone" for any of the above |

## 2. The twelve hazards of Hollow Peaks

| # | Hazard | Components | New code? |
| --- | --- | --- | --- |
| 1 | Spikes | `Hitbox`, `Team 2`, `Sprite` | no |
| 2 | Retracting spikes | spikes + `TimedToggle` | no (TimedToggle once) |
| 3 | Saw on a rail | `Hitbox`, `Team 2`, `PathFollower`, `EnemyMotion` (no `Actor`), `Orbit` (spin only) | no |
| 4 | Rotating blade | `Hitbox`, `Team 2`, `Orbit` | no (Orbit once) |
| 5 | Swinging mace | `Hitbox`, `Team 2`, `Orbit` (`pendulum`) | no |
| 6 | Fire jet | `Hitbox`, `Team 2`, `TimedToggle` with warning | no |
| 7 | Arrow launcher | `Shooter` (`alwaysFire`), `Sprite` | no |
| 8 | Falling platform | `Collider` (layer 5), `Solid`, `Crumble` | no (Crumble once) |
| 9 | Moving platform | `Collider` (layer 5), `Solid`, `MovingPlatform` | no (kit) |
| 10 | Falling rocks / icicles | `Hitbox`, `Team 2`, `FallingRock` | no (FallingRock once) |
| 11 | Lava / bottomless water | `Hitbox` with `damage` 99, `Team 2` | no |
| 12 | Trap room (darts start when you enter) | arrow launchers + `Armable` + a `TriggerZone` | no (Armable once) |

Four short components and systems, written once, cover every hazard.

## 3. Data-only hazards

These need no Java: each is a prefab made in the editor's **Prefabs** panel (**New...** `hazard/spikes`, then
**Add Component** for `Sprite`, `Hitbox`, `Team`) and placed in a level's Scene View. **Preview** shows the hitbox
over the art, so a spike's box can match the drawn points. What the editor saves:

```json
// prefabs/hazard/spikes.json: one tile; place a row of them in the Scene View (Ctrl+drag snaps to tiles)
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.traps_spikes", "origin": [8, 0], "z": 1 },
    "Hitbox": { "box": { "x": -0.45, "y": 0, "width": 0.9, "height": 0.4 }, "damage": 1, "knockback": 11 },
    "Team": { "id": 2 } } }
```

```json
// prefabs/hazard/lava.json: each placed pool sets its own hitbox size
{ "version": 1, "components": {
    "Hitbox": { "box": { "x": -0.5, "y": 0, "width": 1, "height": 0.8 }, "damage": 99, "knockback": 0 },
    "Team": { "id": 2 } } }
```

For long spikes or lava pools, place one entity and set its `Hitbox.box` in the Inspector (four numbers: x, y,
width, height in world units) instead of placing one entity per tile: fewer entities, fewer hitbox checks. In Tiled
the same is a rectangle object with a `Hitbox.box` override.

```json
// prefabs/hazard/arrow_launcher.json: fires left every 2 seconds, forever
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.traps_launcher", "origin": [8, 0] },
    "Shooter": { "projectile": "projectile/arrow", "projectileSpeed": 9, "cooldown": 2, "windup": 0.2,
                 "alwaysFire": true, "muzzleX": -0.6, "muzzleY": 0.5 },
    "Team": { "id": 2 } } }
```

A launcher has no `EnemyMotion`, so `ShooterSystem` fires in the direction `muzzleX` and its facing give (facing
defaults to 1 without motion; for left-facing launchers set per instance in the Inspector `Shooter.muzzleX = -0.6`,
plus `Sprite.flipX = true`).

## 4. `TimedToggle`: fire jets, retracting spikes, lasers

```java
package com.hollowpeaks.hazard;

/** Switches the entity's Hitbox on and off on a cycle, with an optional warning before turning on. */
public final class TimedToggle {
    public float onSeconds = 1f;
    public float offSeconds = 2f;
    /** Warning time before turning on (a flicker, a hiss), part of offSeconds. */
    public float warnSeconds = 0.5f;
    /** Start offset in seconds, to make rows of jets fire in sequence (set per object in Tiled). */
    public float offset;
    public boolean startOn;
    /** Runtime. */
    public boolean on;
    public boolean warning;
    public float time = -1f;
}
```

```java
package com.hollowpeaks.hazard;

import com.hollowpeaks.util.AnimParams;
import dev.ember2d.animation.AnimationStateMachine;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Hitbox;

/**
 * Runs every TimedToggle: on and off phases, the warning before "on", the hitbox, the animation parameters "on"
 * and "warning", and a HazardToggled event for sound. Respects Armable (section 8).
 */
public final class TimedToggleSystem extends EntitySystem {

    private final EventBus events;
    private final AnimParams anim;

    public TimedToggleSystem(World world, EventBus events, AnimParams anim) {
        super(Phase.FIXED, world.family(TimedToggle.class, Hitbox.class, Transform.class));
        this.events = events;
        this.anim = anim;
    }

    @Override
    protected void process(int e, float delta) {
        if (!Armable.armed(world(), e)) {
            return;
        }
        TimedToggle tt = world().get(e, TimedToggle.class);
        Hitbox hb = world().get(e, Hitbox.class);
        if (tt.time < 0f) {                                   // first step: apply the offset
            tt.on = tt.startOn;
            tt.time = -tt.offset;
            hb.active = tt.on;
        }
        tt.time += delta;
        float length = tt.on ? tt.onSeconds : tt.offSeconds;
        boolean warning = !tt.on && tt.time >= tt.offSeconds - tt.warnSeconds && tt.time >= 0f;
        if (warning != tt.warning) {
            tt.warning = warning;
            anim.setBool(world().get(e, AnimationStateMachine.class), "warning", warning);
        }
        if (tt.time >= length) {
            tt.time = 0f;
            tt.on = !tt.on;
            tt.warning = false;
            if (tt.on) {
                hb.restart();                                 // a new activation: can hit again
            } else {
                hb.active = false;
            }
            AnimationStateMachine asm = world().get(e, AnimationStateMachine.class);
            anim.setBool(asm, "on", tt.on);
            anim.setBool(asm, "warning", false);
            Transform t = world().get(e, Transform.class);
            events.publish(new HazardToggled(e, tt.on, t.position.x, t.position.y));
        }
    }
}
```

```java
package com.hollowpeaks.hazard;

/** A timed hazard switched on or off (positional sound in GameAudio). */
public record HazardToggled(int hazard, boolean on, float x, float y) {
}
```

```json
// prefabs/hazard/fire_jet.json
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.traps_fire_off", "origin": [8, 0], "z": 2 },
    "Animator": { "clipSet": "anim.fire_jet", "clip": "off" },
    "AnimationStateMachine": { "definition": "asm.fire_jet" },
    "Hitbox": { "box": { "x": -0.35, "y": 0.2, "width": 0.7, "height": 2.2 }, "damage": 1, "knockback": 9,
                "active": false },
    "Team": { "id": 2 },
    "TimedToggle": { "onSeconds": 1.2, "offSeconds": 2.0, "warnSeconds": 0.6 } } }
```

```json
// anim/fire_jet.asm.json
{ "version": 1, "clipSet": "anim.fire_jet",
  "parameters": { "on": "bool", "warning": "bool" },
  "initial": "off",
  "states": { "off": { "clip": "off" }, "warn": { "clip": "sputter" }, "on": { "clip": "burn" } },
  "transitions": [
    { "from": "*", "to": "on",   "when": "on", "priority": 10 },
    { "from": "*", "to": "warn", "when": "warning && !on" },
    { "from": "*", "to": "off",  "when": "!on && !warning" } ] }
```

Retracting spikes are the same prefab with the spike art and `"warnSeconds": 0.3`. A row of five jets firing in a
wave: five placements with `TimedToggle.offset` 0, 0.3, 0.6, 0.9, 1.2.

## 5. `Orbit`: rotating blades and swinging maces

```java
package com.hollowpeaks.hazard;

/** Moves the entity around a centre (its start position): a full circle, or a pendulum arc. Also spins the sprite. */
public final class Orbit {
    public float radius = 2f;
    /** Degrees per second (circle), or swing frequency in degrees of phase per second (pendulum). */
    public float speed = 90f;
    public float startAngle;
    /** Swing between -amplitude and +amplitude degrees below the centre, instead of circling. */
    public boolean pendulum;
    public float amplitude = 60f;
    /** Degrees per second of sprite spin (saw blades), independent of the orbit. */
    public float spin;
    /** Runtime. */
    public float centreX = Float.NaN;
    public float centreY;
    public float angle;
}
```

```java
package com.hollowpeaks.hazard;

import com.badlogic.gdx.math.MathUtils;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;

/** Moves Orbit entities. Hitbox and sprite follow the Transform, so the blade hurts wherever it is drawn. */
public final class OrbitSystem extends EntitySystem {

    public OrbitSystem(World world) {
        super(Phase.FIXED, world.family(Orbit.class, Transform.class));
    }

    @Override
    protected void process(int e, float delta) {
        if (!Armable.armed(world(), e)) {
            return;
        }
        Orbit o = world().get(e, Orbit.class);
        Transform t = world().get(e, Transform.class);
        if (Float.isNaN(o.centreX)) {
            o.centreX = t.position.x;
            o.centreY = t.position.y;
            o.angle = o.startAngle;
        }
        o.angle += o.speed * delta;
        float a = o.pendulum ? -90f + MathUtils.sinDeg(o.angle) * o.amplitude : o.angle;
        if (o.radius > 0f) {
            t.position.set(o.centreX + MathUtils.cosDeg(a) * o.radius, o.centreY + MathUtils.sinDeg(a) * o.radius);
        }
        if (o.spin != 0f) {
            t.rotation += o.spin * delta;
        }
    }
}
```

A saw on a rail uses `PathFollower` for the motion and `Orbit` with `radius 0` only for the spin. A mace on a chain
draws the chain with a few `Sprite`-only entities placed by a tiny `ChainLinkSystem`, or bakes the chain into the
mace's sprite for short swings.

**Hitbox shape.** `Hitbox.box` is an axis-aligned rectangle relative to the entity's position: it does not rotate.
For a round saw, a square box slightly smaller than the blade feels right. For a long rotating bar, use several
blade entities sharing a centre with different radii (one hitbox each).

## 6. `Crumble`: falling platforms

```java
package com.hollowpeaks.hazard;

/** A platform that shakes when stood on, falls, and comes back. Needs a Collider (layer 5) and starts with Solid. */
public final class Crumble {
    public enum Step { SOLID, SHAKING, FALLING, GONE }
    public float shakeSeconds = 0.5f;
    public float fallSpeed = 12f;
    public float fallSeconds = 1.2f;
    /** Seconds until it reappears; 0 for never. */
    public float respawnSeconds = 3f;
    /** Runtime. */
    public Step step = Step.SOLID;
    public float stepTime;
    public float homeX = Float.NaN;
    public float homeY;
}
```

```java
package com.hollowpeaks.hazard;

import com.badlogic.gdx.math.MathUtils;
import com.badlogic.gdx.utils.IntArray;
import com.hollowpeaks.player.PlayerControl;
import dev.ember2d.collision.Actor;
import dev.ember2d.collision.Collision;
import dev.ember2d.collision.Direction;
import dev.ember2d.collision.Solid;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Family;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.render.Sprite;

/** Runs falling platforms. "Stood on" = the player's Actor reports this platform as what it hit on y, while grounded. */
public final class CrumbleSystem extends EntitySystem {

    private final Collision collision;
    private final EventBus events;
    private final Family players;

    public CrumbleSystem(World world, Collision collision, EventBus events) {
        super(Phase.FIXED, world.family(Crumble.class, Transform.class));
        this.collision = collision;
        this.events = events;
        this.players = world.family(PlayerControl.class, Actor.class);
    }

    @Override
    protected void process(int e, float delta) {
        Crumble c = world().get(e, Crumble.class);
        Transform t = world().get(e, Transform.class);
        Sprite sprite = world().get(e, Sprite.class);
        if (Float.isNaN(c.homeX)) {
            c.homeX = t.position.x;
            c.homeY = t.position.y;
        }
        c.stepTime += delta;
        switch (c.step) {
            case SOLID -> {
                if (stoodOn(e)) {
                    enter(c, Crumble.Step.SHAKING);
                    events.publish(new PlatformCrumbling(e, t.position.x, t.position.y));
                }
            }
            case SHAKING -> {
                t.position.x = c.homeX + MathUtils.random(-0.05f, 0.05f);
                if (c.stepTime >= c.shakeSeconds) {
                    t.position.x = c.homeX;
                    world().remove(e, Solid.class);            // riders fall with gravity from now on
                    enter(c, Crumble.Step.FALLING);
                }
            }
            case FALLING -> {
                t.position.y -= c.fallSpeed * delta;
                if (c.stepTime >= c.fallSeconds) {
                    if (sprite != null) {
                        sprite.visible = false;
                    }
                    enter(c, Crumble.Step.GONE);
                }
            }
            case GONE -> {
                if (c.respawnSeconds > 0f && c.stepTime >= c.respawnSeconds) {
                    t.teleport(c.homeX, c.homeY);
                    world().add(e, new Solid());
                    if (sprite != null) {
                        sprite.visible = true;
                    }
                    enter(c, Crumble.Step.SOLID);
                }
            }
        }
    }

    private boolean stoodOn(int platform) {
        IntArray list = players.entities();
        for (int i = 0; i < list.size; i++) {
            int p = list.get(i);
            Actor actor = world().get(p, Actor.class);
            if (actor.hitEntityY == platform && collision.isTouching(p, Direction.DOWN)) {
                return true;
            }
        }
        return false;
    }

    private static void enter(Crumble c, Crumble.Step next) {
        c.step = next;
        c.stepTime = 0f;
    }
}

public record PlatformCrumbling(int platform, float x, float y) { }
```

```json
// prefabs/hazard/crumble_platform.json
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.traps_crumble", "origin": [16, 0] },
    "Collider": { "box": { "x": -1, "y": 0.6, "width": 2, "height": 0.4 }, "layer": 5 },
    "Solid": { "oneWay": true },
    "Crumble": { "shakeSeconds": 0.5, "respawnSeconds": 3 } } }
```

**Why it moves its `Transform` directly while falling:** once `Solid` is removed it no longer interacts with actors,
so `Collision.moveSolid` (which carries and pushes riders) is unnecessary. While it is solid it does not move except
for the tiny shake, which is visual only. If you want a platform that sinks *with* the player on it, keep `Solid`
and move it with `collision.moveSolid(e, 0f, -speed * delta)` instead.

> The engine's `ComponentRegistry` already registers `Transform`, `Sprite`, `Text`, `Collider`, `Actor`, `Solid`,
> `Animator`, `AnimationStateMachine` and `ParticleSource`, so prefabs can name them without any registration. Kit and
> game components (`CameraFollow`, `Health`, `Crumble`) must be registered in `GameComponents`.

## 7. `FallingRock`: drops when the player passes below

```java
package com.hollowpeaks.hazard;

/** Hangs until the player passes underneath, shakes, falls, shatters on the ground, and respawns. */
public final class FallingRock {
    public enum Step { HANGING, SHAKING, FALLING, GONE }
    /** Triggers when the player is below within this horizontal distance and this far down. */
    public float triggerHalfWidth = 0.8f;
    public float triggerDepth = 10f;
    public float shakeSeconds = 0.4f;
    public float gravity = 40f;
    public float respawnSeconds = 4f;
    /** Runtime. */
    public Step step = Step.HANGING;
    public float stepTime;
    public float vy;
    public float homeX = Float.NaN;
    public float homeY;
}
```

```java
package com.hollowpeaks.hazard;

import com.badlogic.gdx.math.MathUtils;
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
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Hitbox;
import dev.ember2d.render.Sprite;

/**
 * Runs falling rocks and icicles: hang, shake when the player passes below, fall (hitbox on), shatter on the ground
 * (found with a ray from last step's position, so it never passes through a floor), then respawn.
 */
public final class FallingRockSystem extends EntitySystem {

    private final Collision collision;
    private final EventBus events;
    private final Family players;
    private final RayHit hit = new RayHit();
    private final int ground = Layers.mask(Layers.TERRAIN, Layers.PLATFORM);
    private float playerX;
    private float playerY;
    private boolean hasPlayer;

    public FallingRockSystem(World world, Collision collision, EventBus events) {
        super(Phase.FIXED, world.family(FallingRock.class, Hitbox.class, Transform.class));
        this.collision = collision;
        this.events = events;
        this.players = world.family(PlayerControl.class, Transform.class);
    }

    @Override
    protected void begin() {
        IntArray list = players.entities();
        hasPlayer = list.size > 0;
        if (hasPlayer) {
            Transform t = world().get(list.first(), Transform.class);
            playerX = t.position.x;
            playerY = t.position.y;
        }
    }

    @Override
    protected void process(int e, float delta) {
        if (!Armable.armed(world(), e)) {
            return;
        }
        FallingRock r = world().get(e, FallingRock.class);
        Transform t = world().get(e, Transform.class);
        Hitbox hb = world().get(e, Hitbox.class);
        Sprite sprite = world().get(e, Sprite.class);
        if (Float.isNaN(r.homeX)) {
            r.homeX = t.position.x;
            r.homeY = t.position.y;
            hb.active = false;
        }
        r.stepTime += delta;
        switch (r.step) {
            case HANGING -> {
                boolean below = hasPlayer && Math.abs(playerX - r.homeX) <= r.triggerHalfWidth
                        && playerY < r.homeY && r.homeY - playerY <= r.triggerDepth;
                if (below) {
                    enter(r, FallingRock.Step.SHAKING);
                }
            }
            case SHAKING -> {
                t.position.x = r.homeX + MathUtils.random(-0.04f, 0.04f);
                if (r.stepTime >= r.shakeSeconds) {
                    t.position.x = r.homeX;
                    r.vy = 0f;
                    hb.restart();
                    enter(r, FallingRock.Step.FALLING);
                }
            }
            case FALLING -> {
                r.vy -= r.gravity * delta;
                float y0 = t.position.y;
                float y1 = y0 + r.vy * delta;
                if (collision.raycast(t.position.x, y0, t.position.x, y1, ground, hit)) {
                    t.position.y = hit.y;
                    hb.active = false;
                    if (sprite != null) {
                        sprite.visible = false;
                    }
                    events.publish(new RockShattered(e, t.position.x, hit.y));
                    enter(r, FallingRock.Step.GONE);
                } else {
                    t.position.y = y1;
                }
            }
            case GONE -> {
                if (r.stepTime >= r.respawnSeconds) {
                    t.teleport(r.homeX, r.homeY);
                    if (sprite != null) {
                        sprite.visible = true;
                    }
                    enter(r, FallingRock.Step.HANGING);
                }
            }
        }
    }

    private static void enter(FallingRock r, FallingRock.Step next) {
        r.step = next;
        r.stepTime = 0f;
    }
}

public record RockShattered(int rock, float x, float y) { }
```

```json
// prefabs/hazard/icicle.json
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.traps_icicle", "origin": [8, 16] },
    "Hitbox": { "box": { "x": -0.25, "y": -1, "width": 0.5, "height": 0.9 }, "damage": 1, "knockback": 6,
                "active": false },
    "Team": { "id": 2 },
    "FallingRock": { "triggerHalfWidth": 0.7, "shakeSeconds": 0.35, "respawnSeconds": 5 } } }
```

The origin at the top of the sprite (`[8, 16]`) makes the entity's position the icicle's base on the ceiling, so it
hangs where it is placed in Tiled.

## 8. Activation conditions: `Armable`

Some traps run only after something happens: the trap room's darts start when you step in, a boss enables lava
geysers. One component and a tiny system add that to *every* trap system above.

```java
package com.hollowpeaks.hazard;

import dev.ember2d.ecs.World;

/** A trap that waits for a zone (by name) or a cue before working. Without this component, traps always run. */
public final class Armable {
    /** The TriggerZone name that arms it ("trap_room_1"); empty to arm only from code. */
    public String zone = "";
    /** Disarm again when the player leaves the zone. */
    public boolean disarmOnExit;
    /** Runtime. */
    public boolean armed;

    /** True for traps without Armable, or armed ones. Trap systems call this first. */
    public static boolean armed(World world, int entity) {
        Armable a = world.get(entity, Armable.class);
        return a == null || a.armed;
    }
}
```

```java
package com.hollowpeaks.hazard;

import com.badlogic.gdx.utils.IntArray;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.ZoneEntered;
import dev.ember2d.kit.common.ZoneExited;

/** Arms and disarms Armable traps from TriggerZone events. */
public final class ArmableSystem extends EntitySystem {

    public ArmableSystem(World world, EventBus events) {
        super(Phase.FIXED, world.family(Armable.class));
        events.on(ZoneEntered.class, e -> set(e.name(), true, false));
        events.on(ZoneExited.class, e -> set(e.name(), false, true));
    }

    private void set(String zone, boolean armed, boolean onlyIfDisarmOnExit) {
        IntArray list = family().entities();
        for (int i = 0; i < list.size; i++) {
            Armable a = world().get(list.get(i), Armable.class);
            if (a.zone.equals(zone) && (!onlyIfDisarmOnExit || a.disarmOnExit)) {
                a.armed = armed;
            }
        }
    }

    @Override
    protected void process(int entity, float delta) {
    }
}
```

`ZoneEntered(zone, entity, name)` and `ZoneExited(zone, entity, name)` [kit-common] both carry the zone's name.
`ShooterSystem` already starts with the same `Armable.armed` check, so launchers are armable too.

Other activation conditions reuse what exists:

| Condition | How |
| --- | --- |
| Always | no `Armable` |
| Timed | `TimedToggle` |
| Player nearby | a `Senses` component on the trap, and the trap system checks `senses.aware` |
| Player stands on it | `Actor.hitEntityY` (as `CrumbleSystem`) |
| Player passes below | position check (as `FallingRock`) |
| Entering an area | `Armable` + `TriggerZone` |
| A boss or script says so | set `Armable.armed = true` from a `BossCue` handler |
| A switch or lever | a `Pickup`-like trigger that publishes `SwitchFlipped(name)`; `ArmableSystem` listens to it too |

## 9. Sound and animation for hazards

Hazards publish events (`HazardToggled`, `PlatformCrumbling`, `RockShattered`); `GameAudio` plays sounds at their
position with `audio.playAt(soundId, x, y)` [Ember2D], which pans and attenuates by distance to the camera, so a jet
far off-screen is quiet. Do not play looping hazard sounds for every hazard in the level: start loops only for
hazards near the camera (see [AUDIO_SYSTEM.md](AUDIO_SYSTEM.md#4-ambience-and-loops)).

**Tuning timings.** A row of fire jets is the same prefab placed five times with `TimedToggle.offset` 0, 0.3, 0.6,
... set per instance in the Inspector. Play the level (`Ctrl+F5`), slow it down with the **time ×** slider, and
adjust the offsets; each `Ctrl+S` restarts the level with the new values.

## 10. Checklist

- [ ] Every hazard is on team 2 and never hurts enemies.
- [ ] Retracting spikes and fire jets warn before turning on; a row fires in sequence via `offset`.
- [ ] Rotating blades and maces follow their path smoothly; hitboxes match what is drawn.
- [ ] Falling platforms shake, drop the player, and respawn; the player can never get stuck inside one.
- [ ] Trap rooms start only when entered and (optionally) stop when left.
- [ ] Lava kills in one touch regardless of remaining health.
- [ ] Hazards off screen are silent.
