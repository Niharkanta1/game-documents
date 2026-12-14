# ECS Fundamentals, Explained Through Ember2D

You know Godot: a scene tree of nodes, each node a class with its own `_process` and `_physics_process`, and
inheritance (`CharacterBody2D`, `Area2D`). ECS splits those three things apart. This chapter explains each part with
Ember2D's real API and maps it to what you already know.

## 1. The three parts

| ECS part | What it is | In Ember2D | Godot comparison |
| --- | --- | --- | --- |
| **Entity** | An ID. Nothing else. | an `int` from `world.create()` | a node, without its script or type |
| **Component** | Plain data attached to an entity | any Java object: `world.add(entity, new Health())` | the exported variables of a node |
| **System** | Logic that runs over all entities with certain components | a subclass of `EntitySystem` | the `_physics_process` code, but written once for all nodes that have the data |

```mermaid
flowchart LR
    subgraph Entities
        P((player 1))
        E1((pig 7))
        E2((bat 9))
        C((coin 12))
    end
    subgraph Components
        T[Transform]
        H[Health]
        PB[PlatformerBody]
        HB[Hurtbox]
        PU[Pickup]
    end
    subgraph Systems
        PS[PlatformerSystem]
        HS[HealthSystem]
        PKS[PickupSystem]
    end
    P --- T & H & PB & HB
    E1 --- T & H & HB
    E2 --- T & H & HB
    C --- T & PU
    PS -->|reads/writes| PB
    HS -->|reads/writes| H
    PKS -->|reads| PU
```

**Why this helps a game with 18 enemies:** instead of 18 enemy classes (or a deep `Enemy -> FlyingEnemy ->
ShootingFlyingEnemy` hierarchy), you write about 10 small behaviour components and their systems, and an enemy *type*
is just a list of components with values, written in JSON. A bat is `Flyer + Swooper`; a gunner bat is
`Flyer + Shooter`. No new Java class is needed for the second one.

## 2. The world

Every scene owns one `World` **[Ember2D, `ember.ecs.World`]**. Inside a scene you reach it with `world()`.

```java
int player = world().create();                                   // a new entity: an int handle
Transform t = world().add(player, Transform.class);              // add by class (registered types)
t.teleport(3f, 2f);                                              // position without interpolation smear
Health health = world().add(player, new Health());               // add an instance: always works
health.max = 5;

Health h = world().get(player, Health.class);                    // null if the entity has none
boolean hurtable = world().has(player, Hurtbox.class);
world().remove(player, HitFlash.class);
world().destroy(player);                                         // the handle becomes "not alive"
```

Facts about entities that matter in practice:

- **An entity is an `int`** made of a slot index and a generation. When an entity is destroyed and its slot reused,
  old handles report `world.isAlive(old) == false`. Never keep an entity `int` across frames without checking
  `isAlive`, or use an `EntityRef` **[Ember2D]**: `world.ref(entity)`, then `ref.isAlive(world)` and
  `ref.entity(world)`.
- **Names and tags** help you find special entities: `world.setName(e, "player")`, `world.findByName("player")`,
  `world.tag(e, "boss")`, `world.findByTag("boss", out)`. Entities placed in the editor get the **Name** and **Tags**
you type in the Inspector; objects placed in Tiled get their Tiled name automatically.
- **`World.NONE`** is the "no entity" value (used, for example, as the killer of an entity that fell into a pit).

### Structural changes are deferred while a system runs

Adding, removing and destroying while a system is running are **queued and applied after that system finishes**.
Creating is immediate. This is why you can safely destroy an enemy inside the loop that is iterating enemies: the
loop never sees a half-changed entity.

```java
@Override
protected void process(int coin, float delta) {
    if (collected(coin)) {
        Despawn.despawn(world(), coin);    // queued until this system finishes; safe inside the loop
    }
}
```

## 3. Components are plain data

A component is a small class with public fields and no logic beyond trivial helpers. Ember2D's own components look
like this:

```java
// kit-common (real): Health
public final class Health {
    public int max = 3;
    public int current = -1;             // -1 starts full
    public float invulnerableSeconds = 0.5f;
    public int damageMultiplier = 1;
    public boolean destroyOnDeath;
    public float invulnerableLeft;       // runtime
    public boolean dead;                 // runtime
}
```

Rules that make components work well:

1. **Public fields with defaults.** Prefabs and Tiled properties set fields by name, so public fields are what
   makes them data-driven. The dev tools inspector edits them live.
2. **No references to systems or services.** A component never holds an `EventBus` or `Collision`.
3. **Refer to other entities through `EntityRef`**, not raw `int`s, when the reference outlives a frame
   (`CameraFollow.target` is an `EntityRef`).
4. **Mark runtime state.** Fields the game changes while running (`vx`, `dead`, `invulnerableLeft`) are commented
   "runtime", so designers know not to set them in data.
5. **Small and focused.** `Health` knows nothing about hitboxes; `Hitbox` knows nothing about health. Systems combine
   them.

To create a component by class (`world.add(e, Foo.class)`), from prefabs or from Tiled, it must be **registered**.
That is done once in your game's `ComponentSetup` **[Ember2D, `ember.data`]**:

```java
public final class GameComponents implements ComponentSetup {
    @Override
    public void register(ComponentRegistry registry) {
        PlatformerKit.register(registry);   // PlatformerBody, Patroller, MovingPlatform, Ladder
        CommonKit.register(registry);       // Health, Team, Hitbox, Hurtbox, Lifetime, TriggerZone, Spawner, HitFlash
        registry.register(PlayerControl.class, PlayerControl::new)
                .register(Stompable.class, Stompable::new)
                .register(Pickup.class, Pickup::new);
    }
}
// and in your EngineConfig: config.components = new GameComponents();
```

The registration also feeds the tools:
- **the editor's component schema** (the `componentSchema` task, run when you open the ECS World or press **Refresh
  schema**): the Inspector's **Add Component** list and its typed fields come from your registered classes. A
  component you forgot to register is not in the list;
- Tiled custom types (`./gradlew :projects:<game>:core:tiledTypes`, which the editor also runs after each prefab save),
  so designers pick components and fields from menus in Tiled;
- the R8 keep rules for Android release builds.

## 4. Systems are the logic

A system extends `EntitySystem` **[Ember2D]**, declares the **phase** it runs in and the **family** of entities it
processes (the entities that have all the listed components):

```java
public final class InvulnerabilityBlinkSystem extends EntitySystem {

    public InvulnerabilityBlinkSystem(World world) {
        super(Phase.UPDATE, world.family(Health.class, Sprite.class, PlayerControl.class));
    }

    @Override
    protected void process(int entity, float delta) {
        Health health = world().get(entity, Health.class);
        Sprite sprite = world().get(entity, Sprite.class);
        boolean blink = health.invulnerableLeft > 0f && ((int) (health.invulnerableLeft * 10f)) % 2 == 0;
        sprite.tint.a = blink ? 0.35f : 1f;
    }
}
```

- `process(entity, delta)` runs once per entity of the family; `begin()` and `end()` run before and after.
- `enabled = false` skips a system without removing it.
- `world()` gives the world; everything else (collision, events, input) is passed **into the constructor**. That
  makes dependencies explicit and tests easy.
- A family can exclude components: `world.family(Enemy.class, Transform.class).exclude(Frozen.class)`.
- A world holds **one system per class**. To run the same logic twice, use two classes.

### Phases: when systems run

```mermaid
sequenceDiagram
    participant Loop as Engine loop (one frame)
    participant IN as INPUT
    participant FX as FIXED (0..n steps)
    participant UP as UPDATE
    participant LA as LATE
    participant RE as RENDER
    Loop->>IN: read input, touch controls
    loop as many 1/60 s steps as real time needs
        Loop->>FX: movement, collision, combat, game rules
    end
    Loop->>UP: animation state machine, animation, timers, UI-facing logic
    Loop->>LA: camera follow, effects that follow objects
    Loop->>RE: sprites, tiles, text, lighting
```

| Phase **[Ember2D, `ember.core.Phase`]** | Delta | Use it for |
| --- | --- | --- |
| `INPUT` | scaled frame delta | rarely needed by games |
| `FIXED` | the fixed step (1/60 s) | **all gameplay**: movement, collision, damage, AI, timers that affect rules |
| `UPDATE` | scaled frame delta | animation, visual timers, things that only look |
| `LATE` | scaled frame delta | camera, effects that follow positions |
| `RENDER` | unscaled delta | drawing |

**Fixed step matters.** Gameplay in `FIXED` runs identically at 30 or 144 fps, so jumps reach the same height on
every device and tests are deterministic. Positions are interpolated for drawing automatically
(`Transform.previous` is filled before each fixed step).

**Pause.** `context.time().setPaused(true)` stops `FIXED` steps, and `UPDATE` and `LATE` systems are skipped unless
they override `runsWhenPaused()`. Rendering continues, so a paused game stays on screen under the pause menu.

**Order inside a phase** is the order you call `world.addSystem(...)`. The order is a design decision; the
[architecture document](ARCHITECTURE.md#the-system-order) gives the full order for the game.

## 5. Events: systems talking without knowing each other

Systems should not call each other. When something happens that others care about, publish an event on the
`EventBus` **[Ember2D, `ember.event`]**:

```java
// an event is any object; records are ideal
public record CoinCollected(int coin, int value, float x, float y) { }

// publisher (in PickupSystem)
events.publish(new CoinCollected(coin, pickup.value, t.position.x, t.position.y));

// subscribers, anywhere (a scene, a service, another system's constructor)
context.events().on(CoinCollected.class, e -> audio.play("sfx.coin"));
context.events().on(CoinCollected.class, e -> score.add(e.value()));
```

- `publish` delivers immediately; `queue` delivers later in the frame (use it when publishing from inside a
  handler would cause re-entrancy).
- Subscriptions made with `context.events().on(...)` during a scene are **released automatically when the scene
  exits**. `onGlobal` subscriptions live across scenes (for long-lived services).
- `on` returns a `Subscription` you can close early.

Ember2D's kits already publish the events a platformer needs:

| Event **[Ember2D]** | Published by | When |
| --- | --- | --- |
| `Jumped(entity, kind)`, `Landed(entity)`, `Dashed(entity, direction)` | `PlatformerSystem` | movement moments: sounds, dust |
| `Damaged(target, source, amount, healthLeft, knockbackX, knockbackY)` | `HealthSystem` | any damage |
| `Died(entity, killer)` | `HealthSystem` | health reached 0, exactly once |
| `TriggerEntered(trigger, actor)`, `TriggerExited` | `CollisionSystem` | an actor enters a trigger collider |
| `ZoneEntered(zone, entity, name)` | `TriggerZoneSystem` | a filtered trigger zone fires |
| `AnimationEvent(entity, clip, name)` | `AnimationSystem` | a frame event from a clip (footsteps) |
| `AnimationStateEntered(entity, state)` | `AsmSystem` | the animation state machine changed state |
| `EntitySpawned` | `PrefabLibrary` | a prefab instance was created |

### When to use what

```mermaid
flowchart TD
    Q{How do two parts of the game need to interact?}
    Q -->|Every frame, about the same entity| C[Share a component: one system writes, another reads]
    Q -->|Something happened once| E[Publish an event]
    Q -->|Need a service: collision query, spawn, sound| S[Pass the service into the system's constructor]
    Q -->|Need another entity| R[Store an EntityRef in a component]
```

**Shared components** are the fastest and most common link: `PlatformerSystem` writes `PlatformerBody.vy`,
`PlayerStateSystem` reads it. **Events** are for moments: a stomp, a pickup, a death. Do not publish an event every
frame for continuous data.

## 6. Prefabs: entity definitions as data

A prefab is a JSON list of components with values **[Ember2D, `PrefabLibrary`]**:

```json
{
  "version": 1,
  "components": {
    "Sprite": { "regionId": "tex.slime_idle", "origin": [16, 0], "z": 1 },
    "Collider": { "box": { "x": -0.5, "y": 0, "width": 1, "height": 0.9 } },
    "Actor": {},
    "Health": { "max": 2 },
    "Hurtbox": {},
    "Team": { "id": 2 },
    "Hitbox": { "box": { "x": -0.45, "y": 0.1, "width": 0.9, "height": 0.7 }, "damage": 1, "knockback": 8 },
    "Stompable": { "bounce": 12 },
    "Animator": { "clipSet": "anim.slime", "clip": "idle" }
  }
}
```

In practice you make this file in the editor: **Prefabs** › **New...** `enemy/slime`, then **Add Component** and the
typed fields in the Inspector; the editor saves exactly this JSON. The file is listed in the asset manifest with an
ID (`enemy/slime`) and spawned from code, `context.prefabs().spawn(world, "enemy/slime", x, y)`, or placed in a
level: a scene entity whose **Prefab** is `enemy/slime` (Scene View; `SceneLoader` spawns it), or a Tiled object whose
**class** is `enemy/slime` (`MapSpawner`). A placed entity overrides fields for that one instance: Inspector values
in the scene file, or Tiled custom properties such as `Health.max = 4`.

There is **no prefab inheritance** in Ember2D (no `extends` key). Variants are separate files, or one prefab plus
per-instance overrides in the scene file (or Tiled), or overrides from code: `prefabs.spawn(world, id, x, y, Map.of("Health.max", 4))`.
The [enemy chapter](ENEMY_ARCHITECTURE.md#6-configuration-without-prefab-inheritance) shows how to keep variants
manageable.

## 7. A tiny but complete example

A coin that spins and is collected by the player, with everything in its proper place:

```java
// [game] component: what kind of pickup this is
public final class Pickup {
    public String kind = "coin";
    public int value = 1;
}

// [game] system: turns trigger events into a game event, then removes the pickup
public final class PickupSystem extends EntitySystem {
    private final EventBus events;

    public PickupSystem(World world, EventBus events) {
        super(Phase.FIXED, world.family(Pickup.class, Transform.class));
        this.events = events;
        events.on(TriggerEntered.class, this::entered);   // CollisionSystem reports actors entering triggers
    }

    private void entered(TriggerEntered e) {
        World w = world();
        Pickup pickup = w.get(e.trigger(), Pickup.class);
        if (pickup == null || !w.has(e.actor(), PlayerControl.class)) {
            return;                                       // not a pickup, or not the player
        }
        Transform t = w.get(e.trigger(), Transform.class);
        events.publish(new PickedUp(e.actor(), pickup.kind, pickup.value, t.position.x, t.position.y));
        Despawn.despawn(w, e.trigger());
    }

    @Override
    protected void process(int entity, float delta) {
        // nothing per frame: this system reacts to events. The family keeps it honest about what it handles.
    }
}

// [game] event
public record PickedUp(int player, String kind, int value, float x, float y) { }
```

```json
// prefabs/pickup/coin.json: a trigger collider that only reacts to the player's layer
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.coin", "origin": [8, 0] },
    "Collider": { "box": { "x": -0.3, "y": 0.1, "width": 0.6, "height": 0.6 }, "trigger": true, "mask": 2 },
    "Pickup": { "kind": "coin", "value": 1 },
    "Animator": { "clipSet": "anim.pickups", "clip": "coin_spin" } } }
```

The sound, the score and the HUD counter each subscribe to `PickedUp` in their own place. The pickup system
knows nothing about any of them.

## 8. Common ECS mistakes, and the Ember2D way

| Mistake | Why it hurts | Instead |
| --- | --- | --- |
| A `Player` component with 40 fields and a `PlayerSystem` with all the rules | the "god object" returns, now spread over two files | small components (`PlayerControl`, `Health`, `PlatformerBody`, `Hurtbox`) and focused systems |
| Systems calling each other's methods | hidden order dependencies, hard tests | events, shared components, constructor-injected services |
| Logic inside components | logic is spread; data stops being data | logic in systems; components hold values |
| Keeping entity `int`s in fields across frames | the entity may be destroyed and its slot reused | check `world.isAlive(e)` or keep an `EntityRef` |
| Gameplay in `UPDATE` | frame-rate dependent jumps and timers | gameplay in `FIXED` |
| `new` objects every frame (vectors, lists) | garbage collection hitches on phones | preallocate in fields (`private final Vector2 tmp = new Vector2()`) |
| One giant `Enemy` class hierarchy | every new enemy fights the hierarchy | behaviour components composed in prefabs |

## 9. Where to go deeper

- Engine reference: `wiki/Entity-Component-System.md`, `wiki/Events.md`, `wiki/Frame-and-Data-Flow.md`,
  `wiki/Prefabs-and-Data.md`.
- The core loop chapter: `documents/guide/01-core-loop-ecs-scenes.md`.
- Next in this guide: [ARCHITECTURE.md](ARCHITECTURE.md).
