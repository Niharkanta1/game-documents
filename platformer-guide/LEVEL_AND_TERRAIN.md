# Levels and Terrain

Six areas, each with several levels, its own tileset, backgrounds, music and boss, all running on the same entity
architecture. The principle: **a level is data**, made in the Ember2D editor: a map (Map tab), a scene file that
names the map and places the entities (Scene tab and Scene View), and one line in `areas.json`. Gameplay systems
never know which area they are in.

```mermaid
flowchart LR
    TS[Tileset PNG] -->|Map tab: New Tileset from Image| TSX[tiles.tsx: solid, oneWay]
    TSX -->|Map tab: New Map, paint| TMX[maps/meadow_1.tmx]
    TMX -->|Scene Settings: Map| SC[scenes/levels/meadow_1.scene.json]
    PF[Prefabs: enemy, pickup, hazard] -->|Scene View: Add Entity| SC
    SC -->|"scene": "scene.levels.meadow_1"| AR[data/areas.json]
    AR --> GP[GameplayScene: SceneLoader + systems]
```

## 1. Areas as data

```json
// assets/data/areas.json  (manifest ID data.areas, type "json")
{
  "version": 1,
  "areas": [
    { "id": "meadow", "title": "Green Meadow", "music": "music.meadow", "ambience": "sfx.amb_birds",
      "group": "area_meadow",
      "levels": [
        { "id": "meadow.1", "title": "First Steps",  "scene": "scene.levels.meadow_1", "par": 90 },
        { "id": "meadow.2", "title": "Hill Run",     "scene": "scene.levels.meadow_2", "par": 110 },
        { "id": "meadow.3", "title": "Slime Pond",   "scene": "scene.levels.meadow_3", "par": 120 },
        { "id": "meadow.boss", "title": "King Slime", "scene": "scene.levels.meadow_boss", "par": 150, "boss": true } ] },
    { "id": "caverns", "title": "Echo Caverns", "music": "music.caverns", "ambience": "sfx.amb_drips",
      "group": "area_caverns",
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

    /** One level; {@code scene} is the manifest ID of its scene file, for example "scene.levels.meadow_1". */
    public record Level(String id, String title, String scene, float parSeconds, boolean boss) {
    }

    public record Area(String id, String title, String music, String ambience, String group, Array<Level> levels) {
    }

    private final Array<Area> areas = new Array<>();

    public static Areas parse(JsonValue root) {
        Areas out = new Areas();
        for (JsonValue a = root.get("areas").child; a != null; a = a.next) {
            Array<Level> levels = new Array<>();
            for (JsonValue l = a.get("levels").child; l != null; l = l.next) {
                levels.add(new Level(l.getString("id"), l.getString("title"), l.getString("scene"),
                        l.getFloat("par", 120f), l.getBoolean("boss", false)));
            }
            out.areas.add(new Area(a.getString("id"), a.getString("title"), a.getString("music"),
                    a.getString("ambience", ""), a.getString("group"), levels));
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

    /** The level whose scene file has this ID, or null (the editor's Play This Scene, JAVA_PROJECT_STRUCTURE.md). */
    public Level levelForScene(String sceneId) {
        for (Area a : areas) {
            for (Level l : a.levels()) {
                if (l.scene().equals(sceneId)) {
                    return l;
                }
            }
        }
        return null;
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

`Areas` is parsed once (the menu does it) and passed to scenes through `GameSession`. `areas.json` is game data, not
an editor document: edit it in your IDE. Its `scene` values are the IDs the editor shows in the Scene panel (and in
the Assets panel's Manifest view).

## 2. Asset groups per area

Each area's art, music and maps belong to its own asset group in the manifest (`"group": "area_meadow"`). The
gameplay scene declares its group, and the scene manager loads it before `enter` and unloads it after `exit` unless
the next scene uses it too.

**Setting the group.** The editor and `assetManifest` put a new map in a group named after the file (`meadow_1`,
which Scene Settings shows with the line to copy) and everything else in `global`. For per-area loading, change the
`"group"` of each area's maps, tiles and music in `manifest.json` in your IDE. Update Manifest keeps entries that
already exist, so your groups stay. A value can be a list when an asset belongs to two areas:
`"group": ["area_meadow", "area_caverns"]`. The Assets panel's **Manifest** view shows the **Group** column, sorted
by a click on its heading: check there that nothing of an area slipped into `global`.

Scene files stay in `global`: they are small, and `SceneLoader` needs the map's group loaded, not the file's.

```java
@Override
protected String assetGroup() {
    return session.area().group();          // "area_meadow"
}
```

Shared assets (characters, UI, common enemies, sounds) stay in `global`. The menu can preload the next area while
the player chooses: `ctx.scenes().preload("area_caverns")`. With a `Transition`, groups load behind the fade, and the
engine's loading screen appears only if loading takes a while.

If the group is wrong, the level fails at once with *Map map.meadow_1 of scene scene.levels.meadow_1 is not loaded:
return its asset group from assetGroup()*: the map is not in the area's group.

## 3. The map in the editor

Every level follows the same layer layout, so one loader serves all areas.

| Layer (top to bottom, as in the Layers panel) | Type | Settings | Purpose |
| --- | --- | --- | --- |
| `front` | tile layer | Render layer `foreground` | grass tufts and leaves drawn over the player |
| `markers` | object layer (Tiled) | custom property `spawn = false` | named points and paths read by code: boss marks, `PathFollower` paths |
| `collision` | tile layer | (never drawn) | any tile here is solid: invisible walls and other exceptions |
| `ground` | tile layer | Render layer `world` | ground and walls; tiles with `solid` / `oneWay` in the tileset collide |
| `back` | tile layer | Render layer `background` | background props |
| `far`, `sky` | tile layers | Render layer `background`; parallax 0.5 and 0.25 | hills and sky |

Enemies, pickups, hazards, checkpoints, the start and the goal are **not** in the map: they are entities of the
level's scene file, placed in the Scene View ([section 4](#4-a-level-is-a-scene-file)). You can still place them as
objects of an `entities` object layer in Tiled; `SceneLoader` spawns both.

### Step by step

1. **Import the tiles.** Drop `meadow_tiles.png` onto the editor, target folder `gfx/meadow`, **Update the manifest**.
2. **The tileset.** Map tab › **File › New Tileset from Image...**: pick `gfx/meadow/meadow_tiles.png`, tile size 16,
   margin and spacing as the sheet has them. The grid is drawn over the image with the tile count; a sheet that does
   not divide evenly gives a warning. It writes `meadow_tiles.tsx` beside the image.
3. **The map.** **File › New Map...**: name `meadow_1`, size 200 x 30 tiles, tile size 16, the tileset, preset
   **Side view**. You get `sky` (parallax 0.25) and `far` (0.5) on `background`, `ground` on `world`, `front` on
   `foreground`, and `collision`. It writes `assets/maps/meadow_1.tmx` and updates the manifest (`map.meadow_1`).
   Map IDs are the file name only, so name every map uniquely (`caverns_1`, not a second `level_1`).
4. **Layers panel.** **+ Tiles** adds `back` (Render layer `background`, parallax 1). Drag layers to order them as in
   the table; the **Draw Order** section shows the order the game will draw in.
5. **Collision flags.** In the tileset palette, click a ground tile and tick **solid**; tick **oneWay** on thin
   platform tiles. Turn on the canvas's **Collision** overlay: solid cells are red, one-way cells yellow.
6. **Paint.** Select the `ground` layer, then **Brush** (`B`), **Rectangle** (`R`) for long floors, **Bucket** (`G`)
   for fills, **Picker** (`I` or `Alt`+click) to pick a tile from the map. `X`, `Y`, `Z` flip and turn the brush.
   One drag is one undo step.
7. **Edges without thinking.** Set up a bitmask table once for the meadow ground in the **Autotile** tab
   (**File › New Autotile Table...**), then paint with the Map tab's **Terrain** tool (`T`); `Shift`+drag removes.
   The neighbours get the right edge and corner tiles, exactly as the game's `TerrainPainter` would pick them.
8. **Parallax check.** Pan the canvas: `sky` and `far` move as in the game. **Parallax off** while you paint them.
9. **Save** (`Ctrl+S`). A running game reloads the map and restarts the level.
10. **Objects** (the `markers` layer: boss marks, path polylines) are made in Tiled: **Open in Tiled** in the Map tab
    opens the same file. Add an object layer `markers` with the property `spawn = false`.

Rules from the engine (`TileMap`, `TileMapRenderer` [Ember2D]):

- **Collision:** a cell is solid if the layer named `collision` has a tile there, or any tile there has the tileset
  property `solid = true`. A cell is one-way if a tile has `oneWay = true` and the cell is not solid.
- **Render layers:** each layer is drawn in the render layer named by its `renderLayer` property (the Layers
  panel's **Render layer**; a group's is inherited), default `world`. Within a render layer, map layers are drawn
  *before* that layer's sprites. The `collision` layer is never drawn.
- **Parallax, offsets and opacity** are applied when drawing, in the editor's canvas and Scene View as in the game.
- **Animated tiles** (water, torches) play on game time. The palette shows a tile's frames and the canvas's
  **Animate** box plays them; the animations themselves are made in Tiled's Tile Animation Editor.
- **Per-tile shapes** (slopes, half blocks: the palette's **Tile Shapes** mode) are read by Box2D, lighting
  occluders and nav grids, **not** by the kinematic collision `kit-platformer` uses. A tile with a half-height shape
  and no `solid` flag does not block Fern. For this game, use shapes for light occluders; keep collision on whole
  cells.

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

The **solid** and **oneWay** boxes in the palette are the tileset properties `solid = true` and `oneWay = true` in
the `.tsx`. Then designers only paint art; collision follows. Keep the `collision` layer for exceptions (an invisible
wall, a secret passage that looks solid but is not: paint art there and leave `collision` empty, with tiles that have
no `solid` property). A tileset is shared by every map that uses it: when other maps use it, saving asks first
(*This tileset is used by N maps*).

### Tiled project and custom types

Only needed when you place objects in Tiled. The editor runs the `tiledTypes` task after every prefab save (or run
`./gradlew :projects:hollow-peaks:core:tiledTypes` after adding a component). It writes every registered component
and prefab into `assets/maps/hollow-peaks.tiled-project`, so in Tiled you pick a prefab as an object's class and see
its fields as typed properties. Open the project file in Tiled once; maps then use it.

## 4. A level is a scene file

The scene file is the level: which map, where the camera may go, and every placed entity with its per-instance
values. The editor writes it; `SceneLoader` [Ember2D] applies it in one call.

### In the editor

1. **New Scene...** (Scene panel or File menu): name `levels/meadow_1`. The dialog shows the file,
   `scenes/levels/meadow_1.scene.json`, and the ID, `scene.levels.meadow_1`. For the next level of the same area,
   **Empty** keeps the open scene's Scene Settings, so only the map changes.
2. **Scene Settings:**
   - **Map** `map.meadow_1`. The panel shows the map's layers and its asset group (see [section 2](#2-asset-groups-per-area)).
   - **Camera › Bounds** `map`: the camera stops at the map's edges.
   - **Music:** leave it empty for levels. `GameAudio` plays the area's music and handles it on death
     ([AUDIO_SYSTEM.md](AUDIO_SYSTEM.md#5-music)); **Preview** is still handy to hear a track against the map.
   - **Lighting:** only for dark areas ([section 11](#11-visual-identity-per-area-without-new-code)).
3. **Fixed entities:** **Add Entity** with **Prefab** `level/start` (name `start`) and `level/camera` (name
   `camera`); `level/goal` at the end; `level/checkpoint` along the way.
4. **Enemies, pickups and hazards:** **Add Entity**, set the **Prefab** (`enemy/slime`, `pickup/coin`,
   `hazard/spikes`), and drag it in the **Scene View** (hold `Ctrl` to snap to the tiles; `F` frames the selection).
   The **Frame** overlay shows the game camera's view, **Bounds** the camera bounds. For collider boxes against the
   tiles, play the level and press `F3` in the game.
5. **Per-instance values:** select one slime and change `Health.max` to 3 in the Inspector. Only the changed value is
   saved; the prefab's value shows dimmed. **Raw JSON** shows the component as text.
6. `Ctrl+S`, then `Ctrl+F5` (**Play This Scene**): the game starts in this level as Fern
   ([JAVA_PROJECT_STRUCTURE.md](JAVA_PROJECT_STRUCTURE.md#playlevelscene-game-play-this-scene)).
7. Add the level to `data/areas.json` with `"scene": "scene.levels.meadow_1"`.

What the editor saves (shortened; each entity has a generated `id`):

```json
{
  "version": 1,
  "settings": {
    "map": "map.meadow_1",
    "camera": { "position": [3, 4], "bounds": "map" }
  },
  "entities": [
    { "id": "5a1f0c2e-...", "name": "start",  "prefab": "level/start",  "position": [3, 4] },
    { "id": "9e3b7d14-...", "name": "camera", "prefab": "level/camera", "position": [3, 4] },
    { "id": "c41d2a07-...", "prefab": "enemy/slime", "position": [24, 3],
      "components": { "Health": { "max": 3 } } },
    { "id": "0b8e5f63-...", "prefab": "pickup/coin", "position": [12, 6] }
  ]
}
```

**Scene entities cannot hold entity references** (`EntityRef` fields, such as `CameraFollow.target`). Set those in
code after loading, as `GameplayScene` does for the camera, or find entities by name (`world.findByName("start")`)
or tag.

### In your game code

```java
package com.hollowpeaks.level;

import dev.ember2d.app.EngineContext;
import dev.ember2d.core.Log;
import dev.ember2d.ecs.World;
import dev.ember2d.render.RenderLayer;
import dev.ember2d.render.SortMode;
import dev.ember2d.render.SpriteRenderSystem;
import dev.ember2d.scene.LoadedScene;
import dev.ember2d.scene.SceneLoader;

/** Loads a level's scene file into a world: render layers, the map, every placed entity, camera bounds. */
public final class LevelLoader {

    private static final Log LOG = Log.get("level");

    private LevelLoader() {
    }

    /**
     * @param sprites the scene's sprite system; the map is drawn through it. Add it to the world in its RENDER place
     *                (GameplaySystems does).
     */
    public static LoadedScene load(EngineContext ctx, World world, String sceneId, SpriteRenderSystem sprites) {
        ctx.renderer().setLayers(
                new RenderLayer("background", SortMode.NONE),
                new RenderLayer("world", SortMode.Z),
                new RenderLayer("fx", SortMode.NONE),
                new RenderLayer("foreground", SortMode.NONE));
        LoadedScene level = new SceneLoader(ctx.assets(), ctx.prefabs(), ctx.renderer(), ctx.audio(), ctx.time())
                .load(world, sceneId, sprites);
        if (level.map() == null) {
            throw new IllegalStateException(sceneId + ": a level needs a map (Scene Settings > Map)");
        }
        LOG.info(sceneId + ": " + level.map().width() + "x" + level.map().height() + " tiles, "
                + level.map().collision().solidCount() + " solid, "
                + (level.mapEntities().size + level.entities().size) + " entities");
        return level;
    }
}
```

`SceneLoader` checks the whole file first and applies nothing if it has a problem (the exception names the field),
then loads the map, spawns the map's objects and the file's entities, attaches the map renderer to `sprites`, and
sets the camera. **Collision from the map is left to the game**: `GameplaySystems.install` adds
`map.collision()` to the `Collision` world.

The full sequence in `GameplayScene.enter` ([SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md#5-the-gameplay-scene)):
load the level's scene file, install the systems (`GameplaySystems.install`, which adds the sprite system last),
spawn the chosen character at `start`, point the camera, then build the HUD and audio. Loading before the systems
are added is fine: a family includes entities that already exist. Only a handler of `EntitySpawned` would miss the
level's entities; subscribe such handlers before `LevelLoader.load`.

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

Check one marker against an entity's placement in the F3 view the first time (place an entity and a marker at the
same spot). Objects that need to *be* something (a trigger, a gate) are scene entities instead.

## 6. Spawn points, enemies and collectibles

Everything gameplay-relevant is a scene entity with a prefab: `level/start`, `enemy/slime`, `pickup/coin`,
`hazard/spikes`, `level/checkpoint`, `level/goal`. Per-instance tweaks are Inspector values (`Health.max = 3`,
`Walker.speed = 2`, `TimedToggle.offset = 0.6`). Polylines referenced by `PathFollower.path` live in the map's
`markers` layer (Tiled).

**Why not spawn enemies from a spawn table in code?** Placement *is* level design; designers place and tune in the
Scene View and see the result after saving (`Ctrl+S` while the game runs restarts the level). Spawners (`Spawner`
[kit-common]) are for waves and ambushes, placed the same way.

**Tuning from a play session.** Play, pause with `F6`, and select an entity in **World › Live**. If a moving platform
or an enemy should start where it is now, **Apply to scene** on its `Transform` copies the live position into the
scene entity with the same name (name the entities you tune this way), then `Ctrl+S`.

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
- **Doors to sub-areas inside a level** (a secret cave): a `LevelExit` component (`targetScene`, `targetSpawn` name),
  touched like the goal. Either replace the scene with the other scene file (simple, the sub-area is its own level),
  or keep sub-areas in the same map and teleport the player plus the camera (`Transform.teleport`, then set
  `CameraFollow.bounds` to the sub-area's marker rectangle). Same-map is faster and keeps level state; prefer it.
- **A connected world instead of levels** (rooms with edge scrolls and doors, Metroidvania style): `kit-common`'s
  world package plays the rooms of a Tiled `.world` file (`MapWorld`, `RoomRunner`, `WorldProgress`); see the
  engine's `demos/demo-map-world`. Hollow Peaks uses levels.
- **Boss arenas** are part of the boss level's map, closed by gates ([BOSS_SYSTEM.md](BOSS_SYSTEM.md#7-the-arena-intro-lock-in-health-bar-victory)).

## 11. Visual identity per area without new code

| Ingredient | Ember2D feature | Where configured |
| --- | --- | --- |
| Ingredient | Ember2D feature | Made in |
| --- | --- | --- |
| Tileset and backgrounds | maps, tile layers with parallax | Map tab (the area's maps) |
| Music and ambience | `Audio.playMusic`, `Audio.loop` | `areas.json`; check the files in the **Audio** panel |
| Background colour | `EngineConfig.backgroundColor` (or a full-screen sky layer) | per area, set in `GameplayScene` |
| Torches, glowing crystals | 2D lighting [Ember2D `ember.light`]: `Lighting`, `Light` components | Scene Settings › **Lighting**; `Light` on torch prefabs (Prefabs panel) |
| Colour mood | post-processing: `ColorGrade`, `Vignette`, `Bloom` | per area, in code |
| Falling leaves, snow, embers | particles [Ember2D `ember.particles`]: `ParticleSource` | **Particle** tab (**New Particle Effect...**); a prefab with `ParticleSource` placed in the scene |
| Rain, snow, day and night | climate [Ember2D `ember.climate`, optional] | `EngineConfig.climate` |
| Swaying grass and water | sprite materials (`*.material.json`) | **Material** tab; tile layer property `material` |

**In the editor, for the Caverns:**
1. In each caverns level: Scene Settings › **Lighting** › **Add lighting block**; ambient colour (0.25, 0.22, 0.35)
   and intensity; no **Sun** underground.
2. **Prefabs** › `level/torch`: `Sprite`, `Animator` (flame clip), `Light` (`color`, `intensity`, `radius`). Place
   torches in the Scene View.
3. Turn on **Lighting** in the Scene View toolbar: the editor draws the lit picture with the game's own lighting
   code, so you place torches by eye.
4. Embers: **File › New Particle Effect...** (preset Sparks), name `embers`; tune it in the **Particle** tab. Then a
   prefab `fx/embers` with a `ParticleSource` whose `effect` is the new effect's ID. The Scene View's **Particles**
   toggle plays it in place.

**In your game code:** the level turns lighting on when its scene file has a lighting block, so the gameplay systems
never know:

```java
// in GameplayScene.enter, after GameplaySystems.install (lighting is a field, disposed in exit())
SceneLightingData block = level.settings().lighting();             // level: the LoadedScene; null without a block
if (block != null) {
    lighting = new Lighting(world, ctx.renderer(), ctx.time(), SceneLighting.settings(block));
    SceneLighting.apply(block, lighting, ctx.assets());               // ambient, sun, as the editor shows it
    lighting.attach(systems.sprites());
    // Light components on torch prefabs light themselves; the player prefab can carry a small Light too.
    // Lighting needs a render layer named "lighting" (LightingSettings.compositeLayer, Composite layer in the
    // editor): add it to setLayers between "foreground" and the unlit layers.
}
```

Read `wiki/Lighting-and-Atmosphere.md`, `wiki/Post-Processing.md` and `documents/guide/06-lighting.md` before using
lighting; dispose the `Lighting` in the scene's `exit()`.

## 12. Checklist

- [ ] Every level is a scene file under `scenes/levels/` named in `areas.json`; a new level needs no code.
- [ ] Every level follows the layer conventions; Project Health shows no problems.
- [ ] Ground and platforms collide from tileset properties; the `collision` layer handles exceptions.
- [ ] Backgrounds scroll with parallax; foreground decorations draw over the player.
- [ ] Each area loads its own asset group and unloads it when leaving (`Ctrl+F5` on a level works without the menus).
- [ ] Checkpoints activate once, show the active one, and set the respawn point.
- [ ] Falling out of the map kills; the goal completes the level once with the time and deaths.
- [ ] Areas differ in tileset, music, mood and lighting through data only.
