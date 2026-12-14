# State Machines: Player, Enemies and Bosses

You know the switch-case state machine: an enum, a `switch` in `update()`, and transitions inside each case. That
pattern is still right in ECS. What changes is **where its pieces live**: the state is data (a component), the
`switch` is logic (a system), and the animation is a separate, data-driven machine that follows the gameplay state.

## 1. Two kinds of state

```mermaid
flowchart LR
    subgraph Gameplay["Gameplay state (rules)"]
        GS[IDLE RUN JUMP FALL DASH HIT DIE]
    end
    subgraph Animation["Animation state (looks)"]
        AS[idle run jump fall dash hit die attack]
    end
    Gameplay -- "one int parameter: state" --> Animation
    Animation -. "never back" .-> Gameplay
```

| | Gameplay state | Animation state |
| --- | --- | --- |
| Answers | "What is the player allowed to do? What rules apply?" | "Which clip is playing?" |
| Examples | HIT locks input; DIE ends the run | `attack` plays over `run`; the run clip speeds up with speed |
| Lives in | `PlayerControl.state` (a game component) | `AnimationStateMachine` (an Ember2D component and `.asm.json`) |
| Decided by | `PlayerStateSystem`, `FIXED` | `AsmSystem`, `UPDATE` |
| May depend on the other? | **no** | yes, through parameters |

**The golden rule: animation never drives gameplay.** Animation runs in `UPDATE` at the display rate; gameplay runs
in `FIXED`. If a rule waited for "the hit clip finished", the rule would behave differently at 30 and 144 fps and
in headless tests (no animation at all). Gameplay states use their own timers (`hurtSeconds`); the clip lengths are
tuned to match them.

## 2. Four tools, and when to use each

Ember2D offers several state machine tools. Use the simplest that fits.

| Tool | What it is | Use for | Do not use for |
| --- | --- | --- | --- |
| **enum in a component + `switch` in a system** [game] | the classic pattern, ECS style | the player, enemies with a few modes, traps with phases | logic that needs different code per instance |
| **`StateMachine<S>`** [Ember2D, `ember.core`] | an object with enter/exit actions per enum state and time in state | one-of-a-kind flows: a boss controller, game flow, a cutscene | thousands of entities (each instance holds closures) |
| **`AnimationStateMachine`** [Ember2D, `ember.animation`] | data-driven animation states and transitions | which clip plays | gameplay rules |
| **Behaviour trees, utility AI** [Ember2D, `kit-ai`] | data-driven decision making | enemies with many options and priorities | simple patrol-and-chase; the player |

**Recommendation for this game:** the player and enemies use enum + system; bosses use `StateMachine<S>` inside
their controller system; animation uses `.asm.json` files everywhere.

## 3. The player state machine

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RUN: |vx| > runThreshold
    RUN --> IDLE: |vx| <= runThreshold
    IDLE --> JUMP: !grounded and vy > 0
    RUN --> JUMP: !grounded and vy > 0
    JUMP --> FALL: vy <= 0
    IDLE --> FALL: walked off a ledge
    RUN --> FALL: walked off a ledge
    FALL --> IDLE: grounded
    FALL --> RUN: grounded and moving
    IDLE --> DASH: dashing
    RUN --> DASH: dashing
    JUMP --> DASH: dashing
    FALL --> DASH: dashing
    DASH --> FALL: dash over, airborne
    DASH --> RUN: dash over, grounded
    IDLE --> HIT: Damaged (alive)
    RUN --> HIT
    JUMP --> HIT
    FALL --> HIT
    DASH --> HIT
    HIT --> FALL: after hurtSeconds, airborne
    HIT --> IDLE: after hurtSeconds, grounded
    IDLE --> DIE: Died
    HIT --> DIE: Died
    DIE --> [*]: PlayerDied after deathSeconds
```

The implementation is in [PLAYER_DEVELOPMENT.md, step 4](PLAYER_DEVELOPMENT.md#step-4-the-player-state-machine).
Its structure, which you will reuse for every state machine in the game:

```java
// 1. State as data, in a component
public final class PlayerControl {
    public PlayerState state = PlayerState.IDLE;
    public float stateTime;
    public boolean hurtRequested;   // inputs from events
}

// 2. One system owns transitions
@Override
protected void process(int e, float delta) {
    pc.stateTime += delta;
    PlayerState next = decide(pc, body);       // pure function: the transition table
    if (next != pc.state) {
        change(e, pc, body, next);             // exit(old), set, enter(new), publish event
    }
    mirror(e, pc);                             // tell the animation
}
```

### Answers to your questions

**1. How to represent player states in ECS?** As an enum field in a component (`PlayerControl.state`), plus the
timers and request flags the states need. The enum has stable codes so data files can refer to them.

**2. Component, system, or separate class?** All three, each doing one job: the *state* is a component field, the
*transition logic* is a system (`PlayerStateSystem`), and the *transition table* is a pure static method you can test
alone. There is no `PlayerStateMachine` object per entity.

**3. How do animation state and gameplay state communicate?** One way only: the gameplay system writes parameters
(`asm.setInt("state", code)`, `asm.trigger("attack")`); the `.asm.json` maps them to clips.

**4. How to handle transitions and conditions?** In `decide(...)`, in priority order: death beats hurt beats timed
states beats movement. Conditions read facts other systems produced (`PlatformerBody.grounded()`, `vy`,
`dashing()`), never input directly (the kit already turned input into movement).

**5. How to avoid one massive class?** Each concern is its own small system reacting to the state or its events:

| Concern | Where |
| --- | --- |
| Movement physics | `PlatformerSystem` (kit) |
| Which state | `PlayerStateSystem` |
| Attacking | `PlayerAttackSystem` |
| Gliding, other abilities | one system per ability |
| Knockback | `KnockbackSystem` |
| Blinking | `InvulnerabilityBlinkSystem` |
| Sounds | `GameAudio` (events) |
| Respawn, lives | `GameplayScene` (on `PlayerDied`) |

**6. Different playable characters?** Same components and systems; different prefab values; optional ability
components (`Glide`, `MeleeAttack`) only on the characters that have them. A third character with a new ability is
a new prefab plus one component and one system; nothing existing changes.

### Extending the player's states

Adding `WALL_SLIDE` as a gameplay state (for example, because wall sliding should block attacks):

1. Add `WALL_SLIDE(7)` to `PlayerState` (new code, never renumber).
2. In `movementState`: `if (body.wallSliding()) return PlayerState.WALL_SLIDE;` before the airborne check.
3. In each character's `.asm.json`: a `wall_slide` state and `{ "from": "*", "to": "wall_slide", "when": "state ==
   7" }`.
4. Add a case to the state machine test.

If a state only changes the *look* (a different idle after 5 seconds of standing), do not add a gameplay state: use
the animation state machine alone (`"when": "state == 0"` plus an `exitTime`, or a game-written `idleTime` float
parameter).

## 4. Enemy state machines

Most enemies need no explicit state machine: a walker walks, a flyer hovers. They combine behaviour components
([ENEMY_ARCHITECTURE.md](ENEMY_ARCHITECTURE.md)). When one behaviour has a **sequence** (wind up, act, recover),
that sequence lives in the behaviour's own component as a small enum:

```java
package com.hollowpeaks.enemy.behaviour;

/** Rushes at the player when it sees them: wind up, charge, then stunned if it hits a wall (the Ram, the Boar). */
public final class Charger {
    public enum Step { IDLE, WINDUP, CHARGE, STUNNED }

    public float windupSeconds = 0.5f;
    public float chargeSpeed = 10f;
    public float maxChargeSeconds = 1.5f;
    public float stunSeconds = 1.2f;
    /** Detect range (world units) that starts a charge. */
    public float triggerRange = 7f;

    /** Runtime. */
    public Step step = Step.IDLE;
    public float stepTime;
    public int direction = 1;
}
```

```java
package com.hollowpeaks.enemy.behaviour;

import com.hollowpeaks.enemy.EnemyMotion;
import com.hollowpeaks.enemy.Senses;
import dev.ember2d.animation.AnimationStateMachine;
import dev.ember2d.collision.Actor;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;

/** Runs every Charger's sequence; movement goes through EnemyMotion like every other behaviour. */
public final class ChargerSystem extends EntitySystem {

    public ChargerSystem(World world) {
        super(Phase.FIXED, world.family(Charger.class, Senses.class, EnemyMotion.class));
    }

    @Override
    protected void process(int e, float delta) {
        Charger c = world().get(e, Charger.class);
        Senses senses = world().get(e, Senses.class);
        EnemyMotion motion = world().get(e, EnemyMotion.class);
        c.stepTime += delta;

        switch (c.step) {
            case IDLE -> {
                motion.targetVx = 0f;
                if (senses.seesPlayer && senses.distance <= c.triggerRange) {
                    c.direction = senses.playerSide;
                    enter(e, c, Charger.Step.WINDUP);
                }
            }
            case WINDUP -> {
                motion.targetVx = 0f;
                if (c.stepTime >= c.windupSeconds) {
                    enter(e, c, Charger.Step.CHARGE);
                }
            }
            case CHARGE -> {
                motion.targetVx = c.direction * c.chargeSpeed;
                Actor actor = world().get(e, Actor.class);
                if (actor != null && actor.hitX) {
                    enter(e, c, Charger.Step.STUNNED);       // hit a wall
                } else if (c.stepTime >= c.maxChargeSeconds) {
                    enter(e, c, Charger.Step.IDLE);
                }
            }
            case STUNNED -> {
                motion.targetVx = 0f;
                if (c.stepTime >= c.stunSeconds) {
                    enter(e, c, Charger.Step.IDLE);
                }
            }
        }
    }

    private void enter(int e, Charger c, Charger.Step next) {
        c.step = next;
        c.stepTime = 0f;
        AnimationStateMachine asm = world().get(e, AnimationStateMachine.class);
        if (asm != null) {
            asm.setInt("charge", next.ordinal());   // the enemy's .asm.json maps 0..3 to clips
        }
    }
}
```

The same shape, enum in the behaviour component and `switch` in its system, covers the Shooter (aim, fire, reload),
the Exploder (armed, fuse, boom), the Hopper (crouch, leap, land) and the crumbling platform (solid, shaking,
falling, respawning).

**Why `actor.hitX` works here:** `EnemyMotionSystem` moves the enemy with `Collision.moveAndSlide`, which updates the
`Actor` component's `hitX`/`hitY` flags each move. Behaviours read them on the next step.

## 5. Boss state machines with `StateMachine<S>`

A boss is unique and there is one at a time, so a controller system can own an `ember.core.StateMachine` and use
its enter and exit actions:

```java
package com.hollowpeaks.boss;

import dev.ember2d.core.Phase;
import dev.ember2d.core.StateMachine;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;

/** King Slime: bounces, slams, splits into slimes in phase 2. One controller for the one King Slime in a level. */
public final class KingSlimeSystem extends EntitySystem {

    enum Mode { INTRO, BOUNCE, SLAM_RISE, SLAM_FALL, SPLIT, RECOVER, DEAD }

    private final StateMachine<Mode> fsm = new StateMachine<>(Mode.INTRO);
    private int boss = World.NONE;

    public KingSlimeSystem(World world /*, services */) {
        super(Phase.FIXED, world.family(KingSlime.class, Boss.class));
        fsm.onEnter(Mode.SLAM_RISE, () -> /* jump high, aim at the player */ { });
        fsm.onEnter(Mode.SLAM_FALL, () -> /* fall fast */ { });
        fsm.onExit(Mode.SLAM_FALL, () -> /* shockwave hitbox, camera shake */ { });
        fsm.onEnter(Mode.SPLIT, () -> /* spawn two small slimes */ { });
    }

    @Override
    protected void process(int e, float delta) {
        boss = e;
        fsm.update(delta);                        // advances timeInState
        switch (fsm.current()) {
            case INTRO -> { if (fsm.timeInState() > 2f) fsm.change(Mode.BOUNCE); }
            case BOUNCE -> { /* hop towards the player; after 3 hops: */ }
            case SLAM_RISE -> { /* when vy < 0: */ fsm.change(Mode.SLAM_FALL); }
            case SLAM_FALL -> { /* when grounded: */ fsm.change(Mode.RECOVER); }
            case SPLIT, RECOVER -> { if (fsm.timeInState() > 1f) fsm.change(Mode.BOUNCE); }
            case DEAD -> { }
        }
    }
}
```

Behaviour of `StateMachine` worth knowing (from its contract):

- `change(next)` runs the exit actions of the current state, then the enter actions of `next`, and resets
  `timeInState()`. Changing to the current state does nothing.
- A `change` called from inside an enter or exit action is applied after the running change completes.
- **The initial state's enter actions do not run** (they are registered after construction): set up the initial
  state directly.
- `update(delta)` only advances the timer; your `switch` decides transitions.

The full boss design, including phases and data-driven attack patterns, is in [BOSS_SYSTEM.md](BOSS_SYSTEM.md).

## 6. Animation state machines for enemies

Each enemy kind has a small `.asm.json`, made in the editor's **Animation** tab like the player's
([PLAYER_DEVELOPMENT.md](PLAYER_DEVELOPMENT.md#step-3-animation)): **Make Clips...** on the enemy's sprite folder,
then **File › New Animation...** on that clip set, then parameters, states and transitions. Before writing the
enemy's system, drive the machine in the **simulator**: set `charge` to 1 and 2, press `hurt`, tick `dead`, and read
the log. The parameters you needed there are the ones the system must write.

A Charger's, driven by the int parameter its system writes:

```json
{
  "version": 1,
  "clipSet": "anim.ram",
  "parameters": { "charge": "int", "hurt": "trigger", "dead": "bool" },
  "initial": "idle",
  "states": {
    "idle":   { "clip": "idle" },
    "windup": { "clip": "windup" },
    "charge": { "clip": "run", "speed": 1.6 },
    "stun":   { "clip": "stunned" },
    "hit":    { "clip": "hit", "exitOnFinish": true },
    "die":    { "clip": "die" }
  },
  "transitions": [
    { "from": "*", "to": "die",    "when": "dead",       "priority": 100 },
    { "from": "*", "to": "hit",    "when": "hurt",       "priority": 50 },
    { "from": "*", "to": "windup", "when": "charge == 1" },
    { "from": "*", "to": "charge", "when": "charge == 2" },
    { "from": "*", "to": "stun",   "when": "charge == 3" },
    { "from": "*", "to": "idle",   "when": "charge == 0" }
  ]
}
```

`hurt` and `dead` are set by shared systems for every enemy: a `Damaged` handler triggers `hurt`, and
`DeathSystem` sets `dead`. That needs care, because **setting a parameter the definition does not declare throws an
`IllegalArgumentException`** (Ember2D checks every parameter against the definition, which catches typos early). A
shared system must therefore only write parameters a definition declares. `AnimationStateMachine.parameterTypes()`
tells you which, but it is empty until the machine's first update and builds a new map on every call, so cache it.
This helper is what `PlatformerSystem` does internally, packaged for your systems:

```java
package com.hollowpeaks.util;

import dev.ember2d.animation.AnimationStateMachine;
import com.badlogic.gdx.utils.ObjectMap;
import java.util.Map;

/**
 * Writes animation parameters only when the entity's definition declares them, so shared systems (hurt, death)
 * work with every enemy's .asm.json. Caches each definition's parameter types; call clear() after a hot reload of
 * an .asm.json (GameplayScene does it on AssetReloaded).
 */
public final class AnimParams {

    private final ObjectMap<String, Map<String, String>> types = new ObjectMap<>();

    public void trigger(AnimationStateMachine asm, String name) {
        if ("trigger".equals(typeOf(asm, name))) {
            asm.trigger(name);
        }
    }

    public void setBool(AnimationStateMachine asm, String name, boolean value) {
        if ("bool".equals(typeOf(asm, name))) {
            asm.setBool(name, value);
        }
    }

    public void setInt(AnimationStateMachine asm, String name, int value) {
        if ("int".equals(typeOf(asm, name))) {
            asm.setInt(name, value);
        }
    }

    public void setFloat(AnimationStateMachine asm, String name, float value) {
        if ("float".equals(typeOf(asm, name))) {
            asm.setFloat(name, value);
        }
    }

    public void clear() {
        types.clear();
    }

    private String typeOf(AnimationStateMachine asm, String name) {
        if (asm == null || asm.definition == null) {
            return null;
        }
        Map<String, String> t = types.get(asm.definition);
        if (t == null) {
            t = asm.parameterTypes();
            if (t.isEmpty()) {
                return null;           // not bound yet (before its first update): skip this one write
            }
            types.put(asm.definition, t);
        }
        return t.get(name);
    }
}
```

Create one `AnimParams` per gameplay scene and pass it to the systems that write shared parameters (`HurtFeedback`,
`DeathSystem`, behaviours shared by many enemies). A system that writes parameters only for its *own* kind of entity
(the player's `state`, a Charger's `charge`) can call `asm.setInt(...)` directly: there, a missing declaration is a
bug you want to see immediately.

## 7. Debugging state machines

- **The editor's simulator** (Animation tab) runs the game's own `AsmSystem` on the file, with the parameters you
  set by hand. If a transition does not fire there, it will not fire in the game: check **Prio**, the row order and
  **Min t** / **Exit t**. Problems shown above the file (*unknown parameter "groundd"*) are what the game would refuse.
- **While the game runs** from the editor (`F5`): `F6` pauses, `F7` steps one frame, and **World › Live** shows the
  player's `PlayerControl.state` and `stateTime` (refreshed ten times a second). Step through a hit frame by frame
  to see the order of state changes.

- **Log transitions** while developing: subscribe to `PlayerStateChanged` and `AnimationStateEntered` and log them
  with `Log.get("states").debug(...)`.
- **F1 dev tools**: select the player; `PlayerControl.state`, `stateTime` and the animation state machine's
  `currentState()` and `lastTransition()` are visible live.
- **Test the table**: `PlayerStateSystem.decide(...)` is static and pure; a table-driven unit test covers every row
  ([TESTING_GUIDELINES.md](TESTING_GUIDELINES.md#4-testing-a-state-machine)).
