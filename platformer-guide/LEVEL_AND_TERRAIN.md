# Levels and Terrain

Six areas, each with several levels, its own tileset, backgrounds, music and boss, all running on the same entity
architecture. The principle: **a level is data** (a Tiled map plus an entry in `areas.json`), and gameplay systems
never know which area they are in.

## 1. Areas as data

```json
// assets/data/areas.json  (manifest ID data.areas, type "json")
{
  "version": 1,
  "areas": [
    { "id": "meadow", "title": "Green Meadow", "music": "music.meadow", "ambience": "sfx.amb_birds",
      "group": "area_meadow",
      "levels": [
        { "id": "meadow.1", "title": "First Steps",  "map": "map.meadow_1", "par": 90 },
        { "id": "meadow.2", "title": "Hill Run",     "map": "map.meadow_2", "par": 110 },
        { "id": "meadow.3", "title": "Slime Pond",   "map": "map.meadow_3", "par": 120 },
        { "id": "meadow.boss", "title": "King Slime", "map": "map.meadow_boss", "par": 150, "boss": true } ] },
    { "id": "caverns", "title": "Echo Caverns", "music": "music.caverns", "ambience": "sfx.amb_drips",
      "group": "area_caverns", "lighting": "dark",
      "levels": [ /* ... */ ] }
  ]
}
```

```java
package com.hollowpeaks.session;

import com.badlogic.gdx.utils.Array;
import com.badlogic.gdx.utils.JsonValue;

/** data/areas.json: areas in order, each with its levels in order. */
public final class Areas {

    public record Level(String id, String title, String map, float parSeconds, boolean boss) {
    }

    public record Area(String id, String title, String music, String ambience, String group, String lighting,
            Array<Level> levels) {
    }

    private final Array<Area> areas = new Array<>();

    public static Areas parse(JsonValue root) {
        Areas out = new Areas();
        for (JsonValue a = root.get("areas").child; a != null; a = a.next) {
            Array<Level> levels = new Array<>();
            for (JsonValue l = a.get("levels").child; l != null; l = l.next) {
                levels.add(new Level(l.getString("id"), l.getString("title"), l.getString("map"),
                        l.getFloat("par", 120f), l.getBoolean("boss", false)));
            }
            out.areas.add(new Area(a.getString("id"), a.getString("title"), a.getString("music"),
                    a.getString("ambience", ""), a.getString("group"), a.getString("lighting", ""), levels));
        }
        return out;
    }

    public Array<Area> all() {
        return areas;
    }

    public Area area(String id) {
        for (Area a : areas) {
            if (a.id().equals(id)) {
                return a;
            }
        }
        throw new IllegalArgumentException("no area " + id);
    }

    /** The level after this one (the next area's first level after a boss), or null at the end of the game. */
    public Level next(String levelId) {
        boolean found = false;
        for (Area a : areas) {
            for (Level l : a.levels()) {
                if (found) {
                    return l;
                }
                found = l.id().equals(levelId);
            }
        }
        return null;
    }

    public Level level(String levelId) {
        for (Area a : areas) {
            for (Level l : a.levels()) {
                if (l.id().equals(levelId)) {
                    return l;
                }
            }
        }
        throw new IllegalArgumentException("no level " + levelId);
    }

    public Area areaOf(String levelId) {
        for (Area a : areas) {
            for (Level l : a.levels()) {
                if (l.id().equals(levelId)) {
                    return a;
                }
            }
        }
        throw new IllegalArgumentException("no level " + levelId);
    }
}
```

`Areas` is parsed once (the menu does it) and passed to scenes through `GameSession`.

## 2. Asset groups per area

Each area's art, music and maps belong to its own asset group in the manifest (`"group": "area_meadow"`). The
gameplay scene declares its group, and the scene manager loads it before `enter` and unloads it after `exit` unless
the next scene uses it too:

```java
@Override
protected String assetGroup() {
    return session.area().group();          // "area_meadow"
}
```

Shared assets (characters, UI, common enemies, sounds) stay in `global`. The menu can preload the next area while
the player chooses: `ctx.scenes().preload("area_caverns")`. With a `Transition`, groups load behind the fade, and the
engine's loading screen appears only if loading takes a while.

## 3. The Tiled map conventions

Every level follows the same layer layout, so one loader serves all areas.

| Tiled layer (top to bottom in Tiled) | Type | Custom properties | Purpose |
| --- | --- | --- | --- |
| `fg_decor` | tile layer | `renderLayer = foreground` | grass tufts and leaves drawn over the player |
| `entities` | object layer | | enemies, pickups, hazards, checkpoints, the start, the goal: objects with a prefab class |
| `markers` | object layer | `spawn = false` | named points and areas read by code: boss marks, camera zones |
| `collision` | tile layer | (hidden in game) | any tile here is solid: paint collision separately from art if you like |
| `terrain` | tile layer | | ground and walls; tiles with `solid=true` / `oneWay=true` in the tileset also collide |
| `bg_decor` | tile layer | `renderLayer = background` | background props |
| `bg_far`, `bg_near` | image layers | `renderLayer = background`; Tiled parallax X/Y | sky and hills with parallax |

Rules from the engine (`TileMap`, `TileMapRenderer` [Ember2D]):

- **Collision:** a cell is solid if the layer named `collision` has a tile there, or any tile there has the tileset
  property `solid = true`. A cell is one-way if a tile has `oneWay = true` and the cell is not solid.
- **Render layers:** each Tiled layer is drawn in the render layer named by its `renderLayer` property (or its group
  layer's), default `world`. Within a render layer, map layers are drawn in Tiled order *before* that layer's sprites.
  The `collision` layer is never drawn.
- **Parallax, offsets and opacity** set in Tiled are applied when drawing (libGDX's orthogonal renderer). Set a
  background layer's parallax factor to 0.2 for distant mountains, 0.5 for hills.
- **Animated tiles** (Tiled tile animations: water, torches) play on game time.

The scene declares the render layers in drawing order:

```java
ctx.renderer().setLayers(
        new RenderLayer("background", SortMode.NONE),
        new RenderLayer("world", SortMode.Z),          // sprites sorted by Sprite.z
        new RenderLayer("fx", SortMode.NONE),
        new RenderLayer("foreground", SortMode.NONE));
```

Sprites go to `world` unless their `Sprite.layer` says otherwise; particles and hit effects go to `fx`.

### Tileset properties

In the tileset (`.tsx`), select the ground tiles and add `solid = true`; select the thin platform tiles and add
`oneWay = true`. Then designers only paint art; collision follows. Keep a `collision` layer for exceptions (an
invisible wall, a secret passage that looks solid but is not: paint art there and leave `collision` empty, with
tiles that have no `solid` property).

### Tiled project and custom types

Run `./gradlew :demos:hollow-peaks:core:tiledTypes` after adding components. It writes every registered component
(and prefab) into `assets/maps/hollow-peaks.tiled-project`, so in Tiled you pick a prefab as an object's class and see
its fields as typed properties. Open the project file in Tiled once; maps then use it.

## 4. Loading a level

```java
package com.hollowpeaks.level;

import com.badlogic.gdx.math.Rectangle;
import com.badlogic.gdx.utils.IntArray;
import dev.ember2d.app.EngineContext;
import dev.ember2d.core.Log;
import dev.ember2d.data.MapSpawner;
import dev.ember2d.ecs.World;
import dev.ember2d.render.RenderLayer;
import dev.ember2d.render.SortMode;
import dev.ember2d.tilemap.TileMap;

/** Loads a level map into a world: render layers, the map, and every placed entity. Systems are added elsewhere. */
public final class LevelLoader {

    private static final Log LOG = Log.get("level");

    private LevelLoader() {
    }

    public static TileMap load(EngineContext ctx, String mapId) {
        ctx.renderer().setLayers(
                new RenderLayer("background", SortMode.NONE),
                new RenderLayer("world", SortMode.Z),
                new RenderLayer("fx", SortMode.NONE),
                new RenderLayer("foreground", SortMode.NONE));
        TileMap map = TileMap.load(ctx.assets(), mapId, ctx.renderer().pixelsPerUnit());
        LOG.info(map.source() + ": " + map.width() + "x" + map.height() + " tiles, "
                + map.collision().solidCount() + " solid, " + map.collision().oneWayCount() + " one-way");
        return map;
    }

    /** Spawns every prefab object of the map; must run after the systems' families exist (any order is fine). */
    public static IntArray spawn(EngineContext ctx, World world, TileMap map) {
        IntArray placed = new MapSpawner(ctx.prefabs()).spawn(world, map);
        LOG.info("spawned " + placed.size + " entities");
        return placed;
    }

    public static Rectangle bounds(TileMap map) {
        return map.bounds(new Rectangle());
    }
}
```

The full sequence in `GameplayScene.enter` ([SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md#5-the-gameplay-scene)):
load the map, install the systems (`GameplaySystems.install`), spawn the map's entities, spawn the chosen character
at `level/start`, point the camera, then build the HUD and audio.

## 5. Markers that are not entities

Boss positions, teleport points and camera zones are named objects in the `markers` layer (`spawn = false`, so
`MapSpawner` ignores them). Read them with libGDX's map objects, whose properties `x`, `y`, `width` and `height` are
in pixels with y up:

```java
package com.hollowpeaks.boss;

import com.badlogic.gdx.maps.MapLayer;
import com.badlogic.gdx.maps.MapObject;
import com.badlogic.gdx.maps.MapProperties;
import com.badlogic.gdx.utils.ObjectMap;
import com.badlogic.gdx.math.Vector2;
import dev.ember2d.tilemap.TileMap;

/** Named points from the map's "markers" layer, in world units (the object's bottom-centre). */
public final class BossMarks {

    private final ObjectMap<String, Vector2> points = new ObjectMap<>();

    public BossMarks(TileMap map, float pixelsPerUnit) {
        MapLayer layer = map.tiled().getLayers().get("markers");
        if (layer == null) {
            return;
        }
        for (MapObject o : layer.getObjects()) {
            MapProperties p = o.getProperties();
            float x = p.get("x", 0f, Float.class);
            float y = p.get("y", 0f, Float.class);
            float w = p.get("width", 0f, Float.class);
            points.put(o.getName(), new Vector2((x + w / 2f) / pixelsPerUnit, y / pixelsPerUnit));
        }
    }

    public float x(String name, float fallback) {
        Vector2 v = points.get(name);
        return v == null ? fallback : v.x;
    }

    public float y(String name, float fallback) {
        Vector2 v = points.get(name);
        return v == null ? fallback : v.y;
    }
}
```

Check one marker against `MapSpawner`'s placement in the F3 view the first time (place an entity and a marker at the
same spot). Objects that need to *be* something (a trigger, a gate) are entities in the `entities` layer instead.

## 6. Spawn points, enemies and collectibles

Everything gameplay-relevant is an object in the `entities` layer whose class is a prefab ID: `level/start`,
`enemy/slime`, `pickup/coin`, `hazard/spikes`, `level/checkpoint`, `level/goal`. Per-object tweaks are custom
properties (`Health.max = 3`, `Walker.speed = 2`, `TimedToggle.offset = 0.6`). Polylines referenced by
`PathFollower.path` live in the `markers` layer.

**Why not spawn enemies from a spawn table in code?** Placement *is* level design; designers place and tune in Tiled
and see the result after saving (hot reload restarts the level in dev builds). Spawners (`Spawner` [kit-common]) are
for waves and ambushes, placed in Tiled too.

## 7. Checkpoints

```java
package com.hollowpeaks.level;

/** A flag that becomes the respawn point when the player touches it (trigger Collider, mask 2). */
public final class Checkpoint {
    /** Runtime. */
    public boolean active;
}

public record CheckpointReached(int checkpoint, float x, float y) { }
```

```java
package com.hollowpeaks.level;

import com.badlogic.gdx.math.Vector2;
import com.badlogic.gdx.utils.IntArray;
import com.hollowpeaks.player.PlayerControl;
import dev.ember2d.animation.AnimationStateMachine;
import dev.ember2d.collision.TriggerEntered;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Family;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;

/** Activates checkpoints the player touches and remembers the respawn point (starting at level/start). */
public final class CheckpointSystem extends EntitySystem {

    private final EventBus events;
    private final Family starts;
    private final Vector2 respawn = new Vector2();
    private boolean respawnSet;

    public CheckpointSystem(World world, EventBus events) {
        super(Phase.FIXED, world.family(Checkpoint.class, Transform.class));
        this.events = events;
        this.starts = world.family(PlayerStart.class, Transform.class);
        events.on(TriggerEntered.class, e -> {
            Checkpoint c = world().get(e.trigger(), Checkpoint.class);
            if (c != null && !c.active && world().has(e.actor(), PlayerControl.class)) {
                activate(e.trigger(), c);
            }
        });
    }

    @Override
    protected void begin() {
        if (!respawnSet) {
            IntArray list = starts.entities();
            if (list.size > 0) {
                respawn.set(world().get(list.first(), Transform.class).position);
                respawnSet = true;
            }
        }
    }

    private void activate(int e, Checkpoint c) {
        IntArray all = family().entities();
        for (int i = 0; i < all.size; i++) {                    // only the latest checkpoint shows as active
            Checkpoint other = world().get(all.get(i), Checkpoint.class);
            other.active = false;
            setAnim(all.get(i), false);
        }
        c.active = true;
        setAnim(e, true);
        Transform t = world().get(e, Transform.class);
        respawn.set(t.position);
        respawnSet = true;
        events.publish(new CheckpointReached(e, t.position.x, t.position.y));
    }

    private void setAnim(int e, boolean active) {
        AnimationStateMachine asm = world().get(e, AnimationStateMachine.class);
        if (asm != null) {
            asm.setBool("active", active);
        }
    }

    public Vector2 respawnPoint() {
        return respawn;
    }

    @Override
    protected void process(int entity, float delta) {
    }
}
```

`GameplayScene` keeps a reference to this system to respawn the player ([PLAYER_DEVELOPMENT.md](PLAYER_DEVELOPMENT.md#62-respawning-after-death)).

## 8. Goal and level completion

```java
package com.hollowpeaks.level;

/** The level's end (a trophy, a door): touching it completes the level. */
public final class Goal {
}

/** The level was completed: time in level and the level's target time (from areas.json). */
public record LevelCompleted(float seconds, float parSeconds, int deaths) {
}
```

```java
package com.hollowpeaks.level;

import com.hollowpeaks.combat.PlayerDied;
import com.hollowpeaks.player.PlayerControl;
import dev.ember2d.collision.TriggerEntered;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.platformer.PlatformerBody;

/** Counts level time and deaths, and completes the level when the player touches the goal (once). */
public final class GoalSystem extends EntitySystem {

    private final EventBus events;
    private final float parSeconds;
    private float seconds;
    private int deaths;
    private boolean complete;

    public GoalSystem(World world, EventBus events, float parSeconds) {
        super(Phase.FIXED, world.family(PlayerControl.class, PlatformerBody.class));
        this.events = events;
        this.parSeconds = parSeconds;
        events.on(PlayerDied.class, e -> deaths++);
        events.on(TriggerEntered.class, e -> {
            if (!complete && world().has(e.trigger(), Goal.class) && world().has(e.actor(), PlayerControl.class)) {
                complete = true;
                PlatformerBody body = world().get(e.actor(), PlatformerBody.class);
                body.locked = true;
                body.vx = 0f;
                events.publish(new LevelCompleted(seconds, parSeconds, deaths));
            }
        });
    }

    @Override
    protected void process(int player, float delta) {
        if (!complete) {
            seconds += delta;                                   // FIXED: stops while paused
        }
    }

    public boolean complete() {
        return complete;
    }

    public float seconds() {
        return seconds;
    }
}
```

Construct it with the level's par: `new GoalSystem(world, ctx.events(), level.parSeconds())`. Update the
`GameplaySystems.install` signature to receive the `Areas.Level` for that.

## 9. Falling out of the level

A pit kills. Two choices:

- **Kill zones:** a `hazard/pit` rectangle object below each pit (`Hitbox` with `damage` 99, team 2). Visible in Tiled,
  precise per pit.
- **A floor for the whole map:** a small system that kills the player below the map's bottom:

```java
public final class OutOfBoundsSystem extends EntitySystem {
    private final HealthSystem health;
    private final float bottom;

    public OutOfBoundsSystem(World world, HealthSystem health, float mapBottom) {
        super(Phase.FIXED, world.family(PlayerControl.class, Transform.class, Health.class));
        this.health = health;
        this.bottom = mapBottom - 2f;
    }

    @Override
    protected void process(int player, float delta) {
        Health h = world().get(player, Health.class);
        if (!h.dead && world().get(player, Transform.class).position.y < bottom) {
            h.invulnerableLeft = 0f;                             // falling ignores invulnerability
            health.damage(player, 999, World.NONE, 0f, 0f);
        }
    }
}
```

Use both: the system as a safety net, kill zones where a pit should feel deliberate. Remember the map's `bounds`
bottom is usually 0.

## 10. Level transitions

- **End of level:** `LevelCompleted` → results overlay → "Next" → `ctx.scenes().replace(new GameplayScene(session.next()),
  Transition.fade(0.5f))`. `GameSession.next()` asks `Areas.next(levelId)`.
- **Doors to sub-areas inside a level** (a secret cave): a `LevelExit` component (`targetMap`, `targetSpawn` name),
  touched like the goal. Either replace the scene with the other map (simple, the sub-area is its own level), or keep
  sub-areas in the same map and teleport the player plus the camera (`Transform.teleport`, then set
  `CameraFollow.bounds` to the sub-area's marker rectangle). Same-map is faster and keeps level state; prefer it.
- **Boss arenas** are part of the boss level's map, closed by gates ([BOSS_SYSTEM.md](BOSS_SYSTEM.md#7-the-arena-intro-lock-in-health-bar-victory)).

## 11. Visual identity per area without new code

| Ingredient | Ember2D feature | Where configured |
| --- | --- | --- |
| Tileset and backgrounds | Tiled maps, image layers with parallax | the area's maps |
| Music and ambience | `Audio.playMusic`, `Audio.loop` | `areas.json` |
| Background colour | `EngineConfig.backgroundColor` (or a full-screen sky layer) | per area, set in `GameplayScene` |
| Torches, glowing crystals | 2D lighting [Ember2D `ember.light`]: `Lighting`, `Light` components from Tiled | `"lighting": "dark"` in `areas.json` |
| Colour mood | post-processing: `ColorGrade`, `Vignette`, `Bloom` | per area |
| Falling leaves, snow, embers | particles [Ember2D `ember.particles`] | `ParticleSource` objects in Tiled |
| Rain, snow, day and night | climate [Ember2D `ember.climate`, optional] | `EngineConfig.climate` |
| Swaying grass and water | sprite materials (`material.wind`, `material.water`) | tile layer property `material` |

Example: the Caverns turn lighting on from the area data, without the gameplay systems knowing:

```java
if ("dark".equals(area.lighting())) {
    Lighting lighting = new Lighting(world, ctx.renderer(), ctx.time(), new LightingSettings());
    lighting.environment().ambient.set(0.25f, 0.22f, 0.35f, 1f);
    lighting.attach(installed.sprites());
    // Light components on torch prefabs light themselves; the player prefab can carry a small Light too.
    // Lighting needs a render layer named "lighting" (LightingSettings.compositeLayer); add it to setLayers.
}
```

Read `wiki/Lighting-and-Atmosphere.md`, `wiki/Post-Processing.md` and `documents/guide/06-lighting.md` before using
lighting; dispose the `Lighting` in the scene's `exit()`.

## 12. Checklist

- [ ] Every level follows the layer conventions; a new level needs no code.
- [ ] Ground and platforms collide from tileset properties; the `collision` layer handles exceptions.
- [ ] Backgrounds scroll with parallax; foreground decorations draw over the player.
- [ ] Each area loads its own asset group and unloads it when leaving.
- [ ] Checkpoints activate once, show the active one, and set the respawn point.
- [ ] Falling out of the map kills; the goal completes the level once with the time and deaths.
- [ ] Areas differ in tileset, music, mood and lighting through data only.
