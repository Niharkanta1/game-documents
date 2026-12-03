# Player Development: From an Empty Entity to a Finished Character

This chapter builds the player in six steps. Each step ends with something you can run. Every class is complete;
copy it, then change it. Read [ECS_FUNDAMENTALS.md](ECS_FUNDAMENTALS.md) first, and keep
[STATE_MACHINE.md](STATE_MACHINE.md) open for the "why" behind step 4.

```mermaid
flowchart LR
    S1[1 Entity and prefab] --> S2[2 Sprites and clips]
    S2 --> S3[3 Animation]
    S3 --> S4[4 Gameplay state machine]
    S4 --> S5[5 Movement and abilities]
    S5 --> S6[6 Collision, damage, death]
```

**The player, as ECS:**

| Component | Owner | Holds | Read/written by |
| --- | --- | --- | --- |
| `Transform` | Ember2D | position | everything |
| `Sprite` | Ember2D | image, flip, tint | `SpriteRenderSystem`, `PlatformerSystem` (flip), blink |
| `Collider` + `Actor` | Ember2D | box, layer, mask; "moves with collision" | `Collision`, `PlatformerSystem` |
| `PlatformerBody` | kit-platformer | tuning, velocity, grounded | `PlatformerSystem`, `PlayerStateSystem` |
| `Animator` | Ember2D | current clip | `AnimationSystem` |
| `AnimationStateMachine` | Ember2D | animation states | `AsmSystem`; parameters from `PlatformerSystem` and `PlayerStateSystem` |
| `Health`, `Hurtbox`, `Team` | kit-common | hit points, receiving damage, faction | `HealthSystem`, `HitSystem` |
| `HitFlash` | kit-common | flash on damage | `HitFlashSystem` |
| `PlayerControl` | **game** | character ID, gameplay state, timers | `PlayerStateSystem` |
| `MeleeAttack` + `Hitbox` | **game** + kit-common | an attack ability | `PlayerAttackSystem`, `HitSystem` |
| `Glide` | **game** | a character-specific ability | `GlideSystem` |

---

## Step 1: Create the player entity

### 1.1 The marker for where the player starts

Levels mark the start with a Tiled object. Give it a prefab so `MapSpawner` creates an entity you can find:

```java
package com.hollowpeaks.level;

/** Marks where the player starts a level (placed in Tiled as class "level/start"). */
public final class PlayerStart {
}
```

```json
// assets/prefabs/level/start.json
{ "version": 1, "components": { "PlayerStart": {} } }
```

Register `PlayerStart` in `GameComponents`. In Tiled, place a point object of class `level/start` where the player
appears.

### 1.2 The player component

```java
package com.hollowpeaks.player;

/**
 * The player's gameplay state and the timing of the states the kit does not know: hurt and dying (see
 * STATE_MACHINE.md). Written by PlayerStateSystem only; other systems read it.
 */
public final class PlayerControl {
    /** Which character this is ("fern", "juno"): for saves, HUD portraits and sounds. */
    public String character = "fern";
    /** Seconds the HIT state lasts (input locked, knockback plays). */
    public float hurtSeconds = 0.4f;
    /** Seconds the DIE state plays before PlayerDied is published. */
    public float deathSeconds = 1.2f;
    /** Horizontal speed above which the player counts as running. */
    public float runThreshold = 0.5f;

    /** Runtime: the current gameplay state. */
    public PlayerState state = PlayerState.IDLE;
    /** Runtime: the state before the current one. */
    public PlayerState previous = PlayerState.IDLE;
    /** Runtime: seconds in the current state. */
    public float stateTime;
    /** Runtime: set by the Damaged handler, consumed by the next step. */
    public boolean hurtRequested;
    /** Runtime: set by the Died handler, consumed by the next step. */
    public boolean deathRequested;
    /** Runtime: PlayerDied was published for this death. */
    public boolean deathReported;
}
```

### 1.3 The player prefab

One prefab per character. This is Fern; the comments explain each choice (remove them in the real file, JSON has
no comments).

```json
// assets/prefabs/player/fern.json
{
  "version": 1,
  "components": {
    "Sprite": { "regionId": "tex.fern_idle", "origin": [16, 0], "z": 5 },
    "Collider": {                                   // narrower than the art: forgiving edges
      "box": { "x": -0.375, "y": 0, "width": 0.75, "height": 1.25 },
      "layer": 1,                                   // Layers.PLAYER
      "mask": 33                                    // terrain (bit 0) + platforms (bit 5) = 1 + 32
    },
    "Actor": {},
    "PlatformerBody": {
      "maxSpeed": 7.5, "jumpSpeed": 15.5, "gravity": 42, "fallMultiplier": 1.7, "maxFall": 22,
      "coyoteTicks": 6, "bufferTicks": 6, "jumpCut": 0.45,
      "dash": true, "dashSpeed": 19, "dashTicks": 10, "dashCooldownTicks": 30, "airDashes": 1,
      "inheritPlatformVelocity": true
    },
    "Animator": { "clipSet": "anim.fern", "clip": "idle" },
    "AnimationStateMachine": { "definition": "asm.fern" },
    "Health": { "max": 6, "invulnerableSeconds": 1.2 },
    "Hurtbox": {},                                  // empty box: uses the Collider box
    "Team": { "id": 1 },                            // Teams.PLAYER
    "HitFlash": { "seconds": 0.08 },
    "Hitbox": { "box": { "x": 0.3, "y": 0.3, "width": 1.0, "height": 0.7 },
                "damage": 1, "knockback": 9, "active": false, "activeSeconds": 0.15 },
    "MeleeAttack": { "cooldownSeconds": 0.35, "offsetX": 0.3 },
    "PlayerControl": { "character": "fern", "hurtSeconds": 0.4, "deathSeconds": 1.2 }
  }
}
```

Juno differs only in data: no dash, an air jump, wall slide and wall jump, a glide, no melee.

```json
// assets/prefabs/player/juno.json
{
  "version": 1,
  "components": {
    "Sprite": { "regionId": "tex.juno_idle", "origin": [16, 0], "z": 5 },
    "Collider": { "box": { "x": -0.375, "y": 0, "width": 0.75, "height": 1.3 }, "layer": 1, "mask": 33 },
    "Actor": {},
    "PlatformerBody": {
      "maxSpeed": 7, "jumpSpeed": 14.5, "gravity": 40,
      "airJumps": 1, "airJumpSpeed": 13,
      "wallSlide": true, "wallSlideSpeed": 2.5, "wallJump": true, "wallJumpX": 9, "wallJumpY": 14.5,
      "inheritPlatformVelocity": true
    },
    "Animator": { "clipSet": "anim.juno", "clip": "idle" },
    "AnimationStateMachine": { "definition": "asm.juno" },
    "Health": { "max": 5, "invulnerableSeconds": 1.2 },
    "Hurtbox": {},
    "Team": { "id": 1 },
    "HitFlash": { "seconds": 0.08 },
    "Glide": { "fallSpeed": 2.2 },
    "PlayerControl": { "character": "juno" }
  }
}
```

**Why `asm.fern` and `asm.juno`, not one shared definition?** Both characters have the same states, but an
animation state machine definition names its clip set, and `AsmSystem` sets the `Animator`'s clip set from the
definition when it binds. So each character gets its own small definition, identical except for the `clipSet` line.
See step 3.

### 1.4 Spawning the chosen character

The scene spawns the character the player chose (from `GameSession`, see
[SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md)) at the `PlayerStart`:

```java
// in GameplayScene.enter (excerpt)
IntArray placed = new MapSpawner(ctx.prefabs()).spawn(world, map);   // everything from Tiled

IntArray starts = world.family(PlayerStart.class, Transform.class).entities();
if (starts.size == 0) {
    throw new IllegalStateException(map.source() + ": no level/start object");
}
Transform start = world.get(starts.first(), Transform.class);
int player = ctx.prefabs().spawn(world, "player/" + session.character(), start.position.x, start.position.y);
world.setName(player, "player");

int camera = world.findByName("camera");                  // a level/camera object placed in Tiled
CameraFollow follow = world.get(camera, CameraFollow.class);
follow.target = world.ref(player);
follow.bounds = map.bounds(new Rectangle());
```

The camera prefab:

```json
// assets/prefabs/level/camera.json
{ "version": 1, "components": {
    "CameraFollow": { "deadZone": { "x": -1.5, "y": -1, "width": 3, "height": 2.5 }, "smoothing": 0.12 } } }
```

**Run it.** With only `PlatformerSystem`, `CollisionSystem`, `CameraFollowSystem` and `SpriteRenderSystem` added,
the character stands on the map and moves with a static image. That is step 1.

---

## Step 2: Add the player's sprites

### 2.1 Files and asset IDs

Put each animation strip in its own image, frames side by side, same size:

```
assets/gfx/fern/idle.png      11 frames of 32 x 32
assets/gfx/fern/run.png       12 frames
assets/gfx/fern/jump.png      1 frame
assets/gfx/fern/fall.png      1 frame
assets/gfx/fern/dash.png      6 frames
assets/gfx/fern/hit.png       7 frames
assets/gfx/fern/die.png       8 frames
assets/gfx/fern/attack.png    5 frames
```

Run `./gradlew assetManifest -Pgame=hollow-peaks`. It adds every new file to `assets/manifest.json` with an ID built
from its path: `gfx/fern/idle.png` becomes `tex.fern_idle`. Group them in the `global` group (characters are used in
every level), or in a `fern` group that only the gameplay scene loads.

### 2.2 The clip set

A clip set names clips and says which sheet and frames each uses:

```json
// assets/anim/fern.clips.json  (manifest ID anim.fern, type "clips")
{
  "version": 1,
  "defaults": { "frameDuration": 0.05 },
  "clips": {
    "idle":   { "sheet": "tex.fern_idle",   "frameWidth": 32, "frameHeight": 32, "frames": [0, 10] },
    "run":    { "sheet": "tex.fern_run",    "frameWidth": 32, "frameHeight": 32, "frames": [0, 11],
                "events": { "2": "step", "8": "step" } },
    "jump":   { "sheet": "tex.fern_jump",   "frameWidth": 32, "frameHeight": 32, "frames": [0, 0] },
    "fall":   { "sheet": "tex.fern_fall",   "frameWidth": 32, "frameHeight": 32, "frames": [0, 0] },
    "dash":   { "sheet": "tex.fern_dash",   "frameWidth": 32, "frameHeight": 32, "frames": [0, 5],
                "frameDuration": 0.03, "mode": "once" },
    "hit":    { "sheet": "tex.fern_hit",    "frameWidth": 32, "frameHeight": 32, "frames": [0, 6],
                "frameDuration": 0.06, "mode": "once" },
    "die":    { "sheet": "tex.fern_die",    "frameWidth": 32, "frameHeight": 32, "frames": [0, 7],
                "frameDuration": 0.1, "mode": "once" },
    "attack": { "sheet": "tex.fern_attack", "frameWidth": 32, "frameHeight": 32, "frames": [0, 4],
                "frameDuration": 0.04, "mode": "once", "events": { "1": "swing" } }
  }
}
```

- **`frames`** is the first and last frame index in the strip.
- **`mode`**: `loop` (default), `once` (stays on the last frame and reports finished), `pingpong`.
- **`events`** fire an `AnimationEvent(entity, clip, name)` when that frame starts: footsteps, the swing sound.
  Gameplay never depends on them (animation runs in `UPDATE`); they are for sounds and effects.

Juno's `anim/juno.clips.json` has the **same clip names** with her sheets (and no `attack` clip; she has no melee).

---

## Step 3: Animation

Animation in Ember2D has two layers:

```mermaid
flowchart LR
    GP[Gameplay systems, FIXED] -->|parameters: state, speedX, ...| ASM[AsmSystem, UPDATE]
    ASM -->|Animator.play clip| AS[AnimationSystem, UPDATE]
    AS -->|Sprite.region| SR[SpriteRenderSystem, RENDER]
    AS -->|AnimationEvent| AUD[GameAudio]
```

- `Animator` [Ember2D] plays one clip of a clip set. You can drive it directly: `animator.play("hit")`,
  `animator.playIfNotPlaying("run")`, `animator.isFinished()`.
- `AnimationStateMachine` [Ember2D] is a data file of states (each playing a clip) and transitions with conditions
  on parameters. `AsmSystem` evaluates it each update and calls the `Animator` for you.

For the player, the gameplay state already decides everything, so the state machine's job is small: **mirror** the
gameplay state and handle animation-only details (run speed scaling, one-shot clips). The gameplay state is written
into one `int` parameter, `state`:

```json
// assets/anim/fern.asm.json  (manifest ID asm.fern, type "asm"); juno.asm.json is the same with "anim.juno"
{
  "version": 1,
  "clipSet": "anim.fern",
  "parameters": {
    "state": "int",
    "speedX": "float",
    "attack": "trigger"
  },
  "initial": "idle",
  "states": {
    "idle":   { "clip": "idle" },
    "run":    { "clip": "run", "speed": 0.13, "speedParam": "speedX" },
    "jump":   { "clip": "jump" },
    "fall":   { "clip": "fall" },
    "dash":   { "clip": "dash" },
    "hit":    { "clip": "hit" },
    "die":    { "clip": "die" },
    "attack": { "clip": "attack", "exitOnFinish": true }
  },
  "transitions": [
    { "from": "*", "to": "die",    "when": "state == 6", "priority": 100 },
    { "from": "*", "to": "hit",    "when": "state == 5", "priority": 90 },
    { "from": "*", "to": "dash",   "when": "state == 4", "priority": 80 },
    { "from": "*", "to": "attack", "when": "attack",     "priority": 70 },
    { "from": "*", "to": "jump",   "when": "state == 2" },
    { "from": "*", "to": "fall",   "when": "state == 3" },
    { "from": "*", "to": "run",    "when": "state == 1" },
    { "from": "*", "to": "idle",   "when": "state == 0" }
  ]
}
```

How the definition is evaluated (from `AsmSystem`'s contract):

- The valid transition with the **highest priority** wins; ties go to file order. A `*` transition never re-enters
  the state you are already in, so `state == 1` does not restart the run clip every frame.
- `exitOnFinish: true` returns to `initial` when a `once` clip ends; the next update's transitions then pick the right
  state. That is how the attack plays over the gameplay state and then hands back.
- Conditions are terms joined with `&&` (no `||`): `name` (a bool or trigger), `!name`, or `name OP number` with
  `==`, `!=`, `<`, `<=`, `>`, `>=`. Triggers reset after each evaluation.
- `speedParam` scales the clip speed: `run` at `speed 0.13 x speedX` plays faster as the player runs faster.
- `PlatformerSystem` writes the parameters `grounded`, `speedX`, `velY`, `wallSliding`, `dashing`, `climbing` and
  the triggers `airJump`, `wallJump` **only if the definition declares them**. This one declares `speedX`, so the
  kit keeps it current.

**One definition per character.** A definition names its clip set (`"clipSet": "anim.fern"`), which validates every
clip name when it loads, and `AsmSystem` writes that clip set into the entity's `Animator` when it binds the
definition. So a definition belongs to one clip set: `fern.asm.json` uses `anim.fern`, `juno.asm.json` uses
`anim.juno`. Keep the states, parameters and transitions identical, and a character's extra states (Juno's glide
pose) go only into that character's file. To avoid copying by hand as the files grow, keep one template and a
tiny script in `assets-src/` that writes one file per character with its clip set.

**Add the systems** (in `UPDATE`, after all gameplay):

```java
AnimationLibrary clips = new AnimationLibrary(ctx.assets());
world.addSystem(new AsmSystem(world, new AsmLibrary(ctx.assets(), clips), ctx.events()));
world.addSystem(new AnimationSystem(world, clips, ctx.events()));   // after the state machine
```

---

## Step 4: The player state machine

The full reasoning is in [STATE_MACHINE.md](STATE_MACHINE.md). In short: the **gameplay state** is an enum in
`PlayerControl`, decided by **one system** from the facts other systems produce (the body's velocity, damage events),
and mirrored to the animation state machine.

### 4.1 The states

```java
package com.hollowpeaks.player;

/**
 * The player's gameplay states. Each has a stable code, written to the animation state machine's "state"
 * parameter; never reorder codes, only add new ones (the .asm.json files compare against them).
 */
public enum PlayerState {
    IDLE(0), RUN(1), JUMP(2), FALL(3), DASH(4), HIT(5), DIE(6);

    public final int code;

    PlayerState(int code) {
        this.code = code;
    }

    /** States in which the player controls movement. */
    public boolean controllable() {
        return this != HIT && this != DIE;
    }
}
```

### 4.2 The event

```java
package com.hollowpeaks.player;

/** The player's gameplay state changed: for sounds, effects, HUD and tests. */
public record PlayerStateChanged(int player, PlayerState from, PlayerState to) {
}
```

```java
package com.hollowpeaks.combat;

/** The player's death animation finished: the scene decides between respawn and game over. */
public record PlayerDied(int player) {
}
```

### 4.3 The system

```java
package com.hollowpeaks.player;

import com.hollowpeaks.combat.PlayerDied;
import dev.ember2d.animation.AnimationStateMachine;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Damaged;
import dev.ember2d.kit.common.Died;
import dev.ember2d.kit.platformer.PlatformerBody;

/**
 * Decides the player's gameplay state every fixed step, after movement and combat (ARCHITECTURE.md, system order).
 * Movement states come from the platformer body; HIT and DIE come from kit-common's Damaged and Died events.
 * Entering a state applies its rules (locking input), mirrors it to the animation state machine, and publishes
 * PlayerStateChanged.
 */
public final class PlayerStateSystem extends EntitySystem {

    private final EventBus events;

    public PlayerStateSystem(World world, EventBus events) {
        super(Phase.FIXED, world.family(PlayerControl.class, PlatformerBody.class));
        this.events = events;
        // Event handlers only record what happened; process() applies it in a known order.
        events.on(Damaged.class, e -> {
            PlayerControl pc = world().get(e.target(), PlayerControl.class);
            if (pc != null && e.healthLeft() > 0) {
                pc.hurtRequested = true;
            }
        });
        events.on(Died.class, e -> {
            PlayerControl pc = world().get(e.entity(), PlayerControl.class);
            if (pc != null) {
                pc.deathRequested = true;
            }
        });
    }

    @Override
    protected void process(int player, float delta) {
        PlayerControl pc = world().get(player, PlayerControl.class);
        PlatformerBody body = world().get(player, PlatformerBody.class);
        pc.stateTime += delta;

        PlayerState next = decide(pc, body);
        if (next != pc.state) {
            change(player, pc, body, next);
        }
        if (pc.state == PlayerState.DIE && !pc.deathReported && pc.stateTime >= pc.deathSeconds) {
            pc.deathReported = true;
            events.publish(new PlayerDied(player));   // the scene decides: respawn or game over
        }
        mirror(player, pc);
    }

    /** The transition rules, in priority order. Pure: reads state, changes nothing. */
    static PlayerState decide(PlayerControl pc, PlatformerBody body) {
        if (pc.deathRequested || pc.state == PlayerState.DIE) {
            return PlayerState.DIE;                                   // nothing leaves DIE but a respawn
        }
        if (pc.hurtRequested) {
            return PlayerState.HIT;
        }
        if (pc.state == PlayerState.HIT && pc.stateTime < pc.hurtSeconds) {
            return PlayerState.HIT;                                   // HIT lasts hurtSeconds
        }
        return movementState(pc, body);
    }

    static PlayerState movementState(PlayerControl pc, PlatformerBody body) {
        if (body.dashing()) {
            return PlayerState.DASH;
        }
        if (!body.grounded()) {
            return body.vy > 0f ? PlayerState.JUMP : PlayerState.FALL;
        }
        return Math.abs(body.vx) > pc.runThreshold ? PlayerState.RUN : PlayerState.IDLE;
    }

    private void change(int player, PlayerControl pc, PlatformerBody body, PlayerState next) {
        PlayerState from = pc.state;
        exit(pc, body, from);
        pc.previous = from;
        pc.state = next;
        pc.stateTime = 0f;
        enter(pc, body, next);
        events.publish(new PlayerStateChanged(player, from, next));
    }

    private static void enter(PlayerControl pc, PlatformerBody body, PlayerState state) {
        switch (state) {
            case HIT -> {
                pc.hurtRequested = false;
                body.locked = true;          // input ignored; KnockbackSystem already set the push velocity
            }
            case DIE -> {
                pc.deathRequested = false;
                pc.hurtRequested = false;
                pc.deathReported = false;
                body.locked = true;
                body.vx = 0f;
            }
            default -> {
            }
        }
    }

    private static void exit(PlayerControl pc, PlatformerBody body, PlayerState state) {
        if (state == PlayerState.HIT) {
            body.locked = false;
        }
    }

    private void mirror(int player, PlayerControl pc) {
        AnimationStateMachine asm = world().get(player, AnimationStateMachine.class);
        if (asm != null) {
            asm.setInt("state", pc.state.code);
        }
    }
}
```

What to notice:

- **Event handlers only set flags.** Damage can arrive from several systems in one step; `process` applies it once,
  in the system's place in the order. This avoids "state changed twice in one step" bugs.
- **`decide` is a pure static function.** It can be unit tested with no world at all
  ([TESTING_GUIDELINES.md](TESTING_GUIDELINES.md#4-testing-a-state-machine)).
- **Enter and exit actions are explicit and short.** If a state's enter code grows past a few lines, the logic belongs
  in another system reacting to `PlayerStateChanged`.
- **The kit's movement keeps running.** `body.locked = true` makes `PlatformerSystem` ignore input but still apply
  gravity and the knockback velocity, so a hit player arcs back naturally and lands.

### 4.4 Sounds and effects per state

States do not play sounds themselves. A presentation class reacts to the events (full version in
[AUDIO_SYSTEM.md](AUDIO_SYSTEM.md)):

```java
events.on(PlayerStateChanged.class, e -> {
    switch (e.to()) {
        case HIT -> audio.play("sfx.player_hurt");
        case DIE -> { audio.play("sfx.player_die"); audio.stopMusic(0.5f); }
        case DASH -> audio.playVaried("sfx.dash", 0.05f);
        default -> { }
    }
});
events.on(Jumped.class, e -> audio.playVaried(e.kind() == JumpKind.AIR ? "sfx.double_jump" : "sfx.jump", 0.06f));
events.on(Landed.class, e -> audio.playVaried("sfx.land", 0.08f));
events.on(AnimationEvent.class, e -> {
    if (e.name().equals("step")) audio.playVaried("sfx.step", 0.1f);
});
```

---

## Step 5: Movement

### 5.1 What the kit already does

`PlatformerSystem` [kit-platformer] moves every entity with `Transform`, `PlatformerBody` and `Actor`:

| Mechanic | `PlatformerBody` fields | Notes |
| --- | --- | --- |
| Running with acceleration | `maxSpeed`, `groundAccel`, `groundDecel`, `airAccel`, `airDecel` | input from the `moveAxis` (default `move`) |
| Gravity and falling | `gravity`, `fallMultiplier`, `maxFall` | a heavier fall feels snappier |
| Jumping, variable height | `jumpSpeed`, `jumpCut` | releasing jump while rising multiplies `vy` by `jumpCut` once |
| Coyote time | `coyoteTicks` | jump shortly after leaving a ledge |
| Jump buffering | `bufferTicks` | a jump pressed shortly before landing still happens |
| Air jumps | `airJumps`, `airJumpSpeed` | refilled on landing |
| Dash | `dash`, `dashSpeed`, `dashTicks`, `dashCooldownTicks`, `airDashes` | horizontal, no gravity while dashing |
| Wall slide and jump | `wallSlide`, `wallSlideSpeed`, `wallJump`, `wallJumpX`, `wallJumpY`, `wallJumpLockTicks` | |
| Ladders | `ladders`, `climbSpeed` | needs `Ladder` trigger entities |
| Moving platform momentum | `inheritPlatformVelocity` | jump off a platform with its speed |
| One-way platforms | (map) | down + jump drops through |
| Lock input | `locked` | for hurt, cutscenes, the goal |
| Read state | `grounded()`, `dashing()`, `wallSliding()`, `climbing()`, `facing()`, `vx`, `vy` | |

It also flips the `Sprite` to face the movement and publishes `Jumped(entity, kind)`, `Landed(entity)` and
`Dashed(entity, direction)`.

The input actions it reads (`move`, `jump`, `dash`) are defined in `assets/input.json`:

```json
{ "version": 1,
  "contexts": {
    "gameplay": {
      "actions": {
        "jump":   ["SPACE", "Z", "W", "PAD_A"],
        "dash":   ["X", "L_SHIFT", "PAD_X", "PAD_R1"],
        "attack": ["C", "J", "PAD_B"],
        "pause":  ["P", "PAD_START"],
        "menu":   ["ESCAPE", "BACK", "PAD_BACK"] },
      "axes": {
        "move": { "left": ["LEFT", "A", "PAD_LEFT", "PAD_LSTICK_LEFT"], "right": ["RIGHT", "D", "PAD_RIGHT", "PAD_LSTICK_RIGHT"],
                  "up": ["UP", "W", "PAD_UP", "PAD_LSTICK_UP"], "down": ["DOWN", "S", "PAD_DOWN", "PAD_LSTICK_DOWN"] } } },
    "ui": {
      "actions": { "ui_back": ["ESCAPE", "BACK", "PAD_B"], "ui_confirm": ["ENTER", "SPACE", "Z", "PAD_A"] },
      "axes": { "ui_nav": { "left": ["LEFT", "A", "PAD_LEFT"], "right": ["RIGHT", "D", "PAD_RIGHT"],
                            "up": ["UP", "W", "PAD_UP"], "down": ["DOWN", "S", "PAD_DOWN"] } } } },
  "touchControls": {
    "joystick": { "axis": "move", "mode": "floating", "radius": 56, "deadZone": 0.2 },
    "buttons": [
      { "action": "jump",   "label": "A", "x": 80,  "y": 80, "radius": 44 },
      { "action": "attack", "label": "B", "x": 176, "y": 64, "radius": 34 },
      { "action": "dash",   "label": "X", "x": 160, "y": 150, "radius": 30 },
      { "action": "pause",  "label": "II", "x": 48, "y": -48, "radius": 24 } ] } }
```

Rebinding, gamepad support and touch layout editing come with the engine (`wiki/Input.md`).

### 5.2 Tuning the jump with numbers

Jump height is `jumpSpeed² / (2 x gravity)`. With `jumpSpeed = 15.5` and `gravity = 42`: 15.5² / 84 = **2.86 units**
(about 2.9 tiles). Time to the top: `jumpSpeed / gravity` = 0.37 s. Falling is `fallMultiplier` times faster.

A small table to keep in a comment or a spreadsheet:

| Want | Change |
| --- | --- |
| Higher jump, same feel | raise `jumpSpeed` and `gravity` together (height grows with speed², time with speed/gravity) |
| Floatier | lower `gravity`, lower `fallMultiplier` |
| Snappier landing | raise `fallMultiplier` (1.6 to 2.2) |
| Short hop on a tap | lower `jumpCut` (0.35 to 0.5) |
| More forgiving ledges | raise `coyoteTicks` (6 = 0.1 s) |

Tune live: run a dev build, press **F1**, select the player, and edit `PlatformerBody` fields while playing. Copy the
values you like into the prefab.

### 5.3 A character-specific ability: glide

Juno glides while holding jump in the air. An ability is **one optional component plus one system**; Fern has no
`Glide`, so the system never sees her.

```java
package com.hollowpeaks.player;

/** Holding jump while falling caps the fall speed (Juno's ability). */
public final class Glide {
    /** Fastest fall while gliding. */
    public float fallSpeed = 2.2f;
    /** Runtime: the body's normal maxFall, restored when gliding stops. */
    public float normalMaxFall = -1f;
    /** Runtime: gliding now. */
    public boolean active;
}
```

```java
package com.hollowpeaks.player;

import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;
import dev.ember2d.input.Input;
import dev.ember2d.kit.platformer.PlatformerBody;

/**
 * Glide: lowers the body's maxFall while jump is held in the air and the body is falling. Runs before
 * PlatformerSystem, which then applies the cap. Works through the kit's own field instead of fighting its velocity.
 */
public final class GlideSystem extends EntitySystem {

    private final Input input;

    public GlideSystem(World world, Input input) {
        super(Phase.FIXED, world.family(Glide.class, PlatformerBody.class, PlayerControl.class));
        this.input = input;
    }

    @Override
    protected void process(int entity, float delta) {
        Glide glide = world().get(entity, Glide.class);
        PlatformerBody body = world().get(entity, PlatformerBody.class);
        PlayerControl pc = world().get(entity, PlayerControl.class);
        if (glide.normalMaxFall < 0f) {
            glide.normalMaxFall = body.maxFall;
        }
        boolean wants = pc.state.controllable() && !body.grounded() && body.vy < 0f
                && input.pressed(body.jumpAction);
        if (wants != glide.active) {
            glide.active = wants;
            body.maxFall = wants ? glide.fallSpeed : glide.normalMaxFall;
        }
    }
}
```

Add it **before** `PlatformerSystem`. The same pattern serves other abilities: ground pound (raise `maxFall` and
`gravity` on down + jump), wall climb, a super jump charged by holding down.

**Showing the glide.** Add a `gliding` bool parameter to Juno's own state machine (`asm.juno`), write it from
`GlideSystem` with `asm.setBool("gliding", glide.active)`, and add a `glide` state with
`{ "from": "*", "to": "glide", "when": "gliding && state == 3", "priority": 60 }`.

### 5.4 Ground detection and landing

You never write ground detection: `body.grounded()` is true when the motor touches something below after the step.
For anything that needs "just landed" (dust, a landing sound, a camera bump), subscribe to `Landed`. For "standing
on what?", `Actor.hitEntityY` holds the solid entity hit on the y axis (a moving or crumbling platform), or
`World.NONE` for tiles.

---

## Step 6: Collision and combat for the player

The full design is in [COLLISION_AND_COMBAT.md](COLLISION_AND_COMBAT.md). For the player:

| Concern | How |
| --- | --- |
| Hitting terrain | `Collider` + `Actor`; mask terrain and platforms. Actors never block each other: the player passes through enemies physically, and contact damage comes from hitboxes |
| Receiving damage | `Hurtbox` (empty box = the collider box) + `Health` + `Team PLAYER` |
| Invulnerability frames | `Health.invulnerableSeconds`: `HealthSystem.damage` ignores hits while `invulnerableLeft > 0` |
| Knockback | `KnockbackSystem` sets `PlatformerBody.vx/vy` from `Damaged.knockbackX/Y` |
| Hurt state | `PlayerStateSystem` enters HIT, locks input for `hurtSeconds` |
| Blinking | `InvulnerabilityBlinkSystem` |
| Stomping enemies | `StompSystem` |
| Melee attack | `MeleeAttack` + `PlayerAttackSystem` + the `Hitbox` on the player |
| Death | `Died` → DIE state → after `deathSeconds`, `PlayerDied` → the scene respawns or ends the run |

### 6.1 The attack ability

```java
package com.hollowpeaks.player;

/** A short melee attack using the entity's Hitbox (Fern's tongue lash). */
public final class MeleeAttack {
    /** Seconds before another attack. */
    public float cooldownSeconds = 0.35f;
    /** Hitbox x offset from the entity's centre when facing right; mirrored when facing left. */
    public float offsetX = 0.3f;
    /** Runtime: attack pressed this step (set by PlayerInputSystem). */
    public boolean requested;
    /** Runtime: seconds of cooldown left. */
    public float cooldownLeft;
}
```

```java
package com.hollowpeaks.player;

import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;
import dev.ember2d.input.Input;

/** Turns input into ability requests, so combat systems never read input directly. */
public final class PlayerInputSystem extends EntitySystem {

    private final Input input;

    public PlayerInputSystem(World world, Input input) {
        super(Phase.FIXED, world.family(PlayerControl.class, MeleeAttack.class));
        this.input = input;
    }

    @Override
    protected void process(int player, float delta) {
        MeleeAttack attack = world().get(player, MeleeAttack.class);
        if (input.justPressed("attack")) {
            attack.requested = true;
        }
    }
}
```

```java
package com.hollowpeaks.player;

import dev.ember2d.animation.AnimationStateMachine;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Hitbox;
import dev.ember2d.kit.platformer.PlatformerBody;

/**
 * Fires melee attacks: places the hitbox on the facing side and restarts it (kit-common's HitSystem then damages
 * each enemy hurtbox once per activation). Runs after CollisionSystem and before HitSystem.
 */
public final class PlayerAttackSystem extends EntitySystem {

    private final EventBus events;

    public PlayerAttackSystem(World world, EventBus events) {
        super(Phase.FIXED, world.family(MeleeAttack.class, Hitbox.class, PlatformerBody.class, PlayerControl.class));
        this.events = events;
    }

    @Override
    protected void process(int player, float delta) {
        MeleeAttack attack = world().get(player, MeleeAttack.class);
        Hitbox hitbox = world().get(player, Hitbox.class);
        PlatformerBody body = world().get(player, PlatformerBody.class);
        PlayerControl pc = world().get(player, PlayerControl.class);

        attack.cooldownLeft = Math.max(0f, attack.cooldownLeft - delta);
        // Keep the hitbox on the facing side every step, so a turning attack follows the player.
        hitbox.box.x = body.facing() > 0 ? attack.offsetX : -attack.offsetX - hitbox.box.width;

        if (attack.requested && attack.cooldownLeft == 0f && pc.state.controllable()) {
            hitbox.restart();                      // active again; already-hit targets can be hit again
            attack.cooldownLeft = attack.cooldownSeconds;
            AnimationStateMachine asm = world().get(player, AnimationStateMachine.class);
            if (asm != null) {
                asm.trigger("attack");
            }
            events.publish(new PlayerAttacked(player));
        }
        attack.requested = false;
    }
}
```

```java
package com.hollowpeaks.player;

/** The player started an attack (sound, effects). */
public record PlayerAttacked(int player) {
}
```

The prefab's `Hitbox` has `"active": false` and `"activeSeconds": 0.15`: it switches itself off 0.15 s after each
`restart()`. Its `Team` (the player's) keeps it from hurting the player.

### 6.2 Respawning after death

The gameplay scene listens for `PlayerDied` and decides. A respawn puts the player back at the last checkpoint with
full health:

```java
// in GameplayScene
private void onPlayerDied(PlayerDied e) {
    session.loseLife();
    if (session.lives() <= 0) {
        gameOver.show();                                  // overlay, see SCREEN_MANAGEMENT.md
        return;
    }
    timers().after(0.3f, () -> respawn(e.player()));
}

private void respawn(int player) {
    World w = world();
    Vector2 point = checkpoints.respawnPoint();         // CheckpointSystem, see LEVEL_AND_TERRAIN.md
    w.get(player, Transform.class).teleport(point.x, point.y);
    PlatformerBody body = w.get(player, PlatformerBody.class);
    body.vx = 0f;
    body.vy = 0f;
    body.locked = false;
    Health health = w.get(player, Health.class);
    health.dead = false;                                // Health's runtime fields are public by design
    health.current = health.max;
    health.invulnerableLeft = health.invulnerableSeconds;
    PlayerControl pc = w.get(player, PlayerControl.class);
    pc.state = PlayerState.IDLE;
    pc.previous = PlayerState.DIE;
    pc.stateTime = 0f;
    pc.deathRequested = false;
    pc.deathReported = false;
}
```

Respawning in place keeps the entity, its references (the camera's target) and its pools. Restarting the whole level
instead is one line: `context().scenes().restart()`.

---

## Checklist

- [ ] Both characters spawn at `level/start`; the camera follows and stops at map edges.
- [ ] Idle, run (speed-scaled), jump, fall, dash, hit and die animations all play at the right moments.
- [ ] Variable jump: a tap is clearly shorter than a hold.
- [ ] Coyote time and jump buffering are noticeable on ledges and landings.
- [ ] Fern dashes; Juno double jumps, wall jumps and glides; neither has the other's abilities.
- [ ] Being hit flashes, pushes back, locks input briefly, then blinks while invulnerable.
- [ ] Dying plays the death animation, then respawns at the checkpoint (or game over without lives).
- [ ] `PlayerStateSystemTest` covers the transition table ([TESTING_GUIDELINES.md](TESTING_GUIDELINES.md)).
- [ ] No allocation in the player systems (no `new` inside `process`).

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| The player falls through the floor | the tile grid is not added (`collision.addTileGrid(map.collision(), 0)`), or the collider's `mask` lacks bit 0 |
| Animation stays on `idle` | `AsmSystem` added before the gameplay systems, or the `state` parameter is not declared as `int` |
| Run animation restarts every frame | a transition `from` the state to itself that is not `*`; use `*` (never re-enters) |
| Attack hits only once per enemy | expected: one hit per target per activation; `restart()` starts a new activation |
| Hurt twice from one touch | `invulnerableSeconds` is 0, or two systems call `HealthSystem.damage` without respecting it |
| The player cannot move after a hit | `exit(HIT)` was skipped (state changed elsewhere); only `PlayerStateSystem` may change `PlayerControl.state` |
| "unknown component PlayerControl" when loading the prefab | not registered in `GameComponents` |
