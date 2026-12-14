# Screens and Scene Management

How Hollow Peaks' screens are built on Ember2D scenes: lifecycle, transitions, input per screen, worlds, pause,
assets, and the separation of UI from gameplay.

## 1. Ember2D's scene model, in brief

| Fact [Ember2D, `ember.app`] | Consequence for the game |
| --- | --- |
| A `Scene` owns a `World`, its timers and tweens, and the event subscriptions made during it; all are released when it exits | no manual cleanup of systems, entities or subscriptions |
| The scene manager keeps a **stack**; **only the top scene runs** | a pushed scene fully replaces what is seen; overlays that show the level belong *inside* the gameplay scene |
| `push`, `pop`, `replace` take effect at the start of the next frame | calling them from a button or an event handler is safe |
| `Transition.fade(seconds)` covers the switch; the incoming asset group loads behind the cover, with a loading screen only if it takes a while | smooth switches without loading code |
| `assetGroup()` names the scene's asset group: loaded before `enter`, unloaded after `exit` unless still needed | per-area art in memory only while used |
| `update(delta)` runs every frame in `UPDATE`, after the systems; `delta` is 0 while paused | pause input and timers that must stop while paused |
| `ui()` is the scene's Scene2D stage, drawn after the world (and post-processing) | menus and HUD never mix with gameplay rendering |

```mermaid
flowchart LR
    MM[MainMenuScene] -->|replace| CS[CharacterSelectScene]
    CS -->|replace| LS[LevelSelectScene]
    LS -->|replace + fade| GP[GameplayScene]
    GP -->|replace: next level / retry| GP
    GP -->|replace| LS
    MM -->|push| ST[SettingsScene]
    ST -->|pop| MM
    subgraph GP_inside[inside GameplayScene, overlays in its UI]
        P[Pause] --- LC[Level complete] --- GO[Game over]
    end
```

**Push or replace?** Push when the screen below must come back exactly as it was (settings over the menu). Replace
for everything else: a replaced scene frees its world and assets.

**Scene classes and scene files.** A `Scene` class is code: what runs (systems, rules, UI). A *scene file*
(`scenes/**/*.scene.json`, made in the editor's Scene tab) is data that a scene class loads with `SceneLoader`: a map,
placed entities, camera and music. In Hollow Peaks:

| Screen | Scene class | Scene file | UI |
| --- | --- | --- | --- |
| Main menu, character select, level select, settings | one class each | none | code (`Menus`) or a UI layout ([UI_ARCHITECTURE.md](UI_ARCHITECTURE.md#11-layouts-from-the-editor)) |
| A level | `GameplayScene` (one class for all levels) | `scenes/levels/<level>.scene.json`, named in `areas.json` | HUD and overlays |
| Play This Scene (dev) | `PlayLevelScene` | the open file | none |

The editor never changes Java code, so "which scene comes next" is always code: `GameplayScene` gets the next
level's scene ID from `Areas`. A menu that should show the level behind it can load a scene file too (a title screen
over the first level's map): `new SceneLoader(...).load(world(), "scene.title", sprites)`.

## 2. State that crosses scenes: `GameSession`

Scenes are created with what they need. No static globals.

```java
package com.hollowpeaks.session;

import com.badlogic.gdx.utils.ObjectSet;

/** One run of the game: the chosen character, the current level, lives and the run's totals. Passed between scenes. */
public final class GameSession {

    public static final int START_LIVES = 3;

    private final Areas areas;
    private final Progress progress;
    private final String character;
    private String levelId;
    private int lives = START_LIVES;
    private int levelCoins;
    private final ObjectSet<String> levelSecrets = new ObjectSet<>();

    public GameSession(Areas areas, Progress progress, String character, String levelId) {
        this.areas = areas;
        this.progress = progress;
        this.character = character;
        this.levelId = levelId;
    }

    public Areas areas() { return areas; }
    public Progress progress() { return progress; }
    public String character() { return character; }
    public Areas.Level level() { return areas.level(levelId); }
    public Areas.Area area() { return areas.areaOf(levelId); }
    public int lives() { return lives; }

    public void loseLife() { lives = Math.max(0, lives - 1); }
    public void addLife() { lives++; }
    public int addCoin() { return ++levelCoins; }
    public void foundSecret(String key) { levelSecrets.add(key); }

    /** Starts the level again: level-scoped totals reset, lives refilled. */
    public void restartLevel() {
        levelCoins = 0;
        levelSecrets.clear();
        lives = START_LIVES;
    }

    /** Records the finished level in Progress and saves; moves to the next level. False at the end of the game. */
    public boolean finishLevel(int score, float seconds) {
        Areas.Level next = areas.next(levelId);
        progress.levelCompleted(levelId, next == null ? levelId : next.id(), score, seconds);
        progress.addSecrets(levelSecrets);
        progress.bankCoins(levelCoins);
        if (level().boss()) {
            progress.markBossDefeated(area().id());
        }
        progress.save(area().title() + " - " + level().title());
        if (next == null) {
            return false;
        }
        levelId = next.id();
        levelCoins = 0;
        levelSecrets.clear();
        return true;
    }

    /** A new session on another level, same character and progress (level select). */
    public GameSession withLevel(String id) {
        return new GameSession(areas, progress, character, id);
    }
}
```

## 3. The menu scenes

All menus share a skin and a panel layout from `ui/` ([UI_ARCHITECTURE.md](UI_ARCHITECTURE.md)): `GameSkin.apply(ui,
assets)` and `Menus.screen(ui, title, content)`.

### Main menu

```java
package com.hollowpeaks.scenes;

import com.badlogic.gdx.Application;
import com.badlogic.gdx.Gdx;
import com.badlogic.gdx.utils.JsonValue;
import com.hollowpeaks.session.Areas;
import com.hollowpeaks.session.Progress;
import com.hollowpeaks.ui.GameSkin;
import com.hollowpeaks.ui.Menus;
import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Scene;
import dev.ember2d.app.Transition;
import dev.ember2d.ui.MenuList;

/** Title, Play, Settings and Quit (desktop). Loads areas and the progress of save slot 0. */
public final class MainMenuScene extends Scene {

    static final int SLOT = 0;

    @Override
    protected void enter(EngineContext ctx) {
        ctx.input().pushContext("ui");
        GameSkin.apply(ui(), ctx.assets());
        ctx.audio().playMusic("music.title", 0.5f);

        Areas areas = Areas.parse(ctx.assets().get("data.areas", JsonValue.class));
        Progress progress = Progress.load(ctx.saves(), ctx.flags(), SLOT);

        MenuList menu = new MenuList(ui());
        menu.add("Play", () -> ctx.scenes().replace(new CharacterSelectScene(areas, progress), Transition.fade(0.3f)));
        menu.add("Settings", () -> ctx.scenes().push(new SettingsScene()));
        boolean android = Gdx.app != null && Gdx.app.getType() == Application.ApplicationType.Android;
        if (android) {
            menu.onBack(() -> Gdx.app.exit());               // Android: Back leaves from the title
        } else {
            menu.add("Quit", () -> Gdx.app.exit());
        }
        Menus.screen(ui(), "HOLLOW PEAKS", menu);
    }

    @Override
    protected void exit() {
        context().input().popContext();
    }
}
```

### Character selection

```java
package com.hollowpeaks.scenes;

import com.badlogic.gdx.scenes.scene2d.ui.Image;
import com.badlogic.gdx.scenes.scene2d.ui.Label;
import com.badlogic.gdx.scenes.scene2d.ui.Table;
import com.hollowpeaks.session.Areas;
import com.hollowpeaks.session.GameSession;
import com.hollowpeaks.session.Progress;
import com.hollowpeaks.ui.GameSkin;
import com.hollowpeaks.ui.Menus;
import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Scene;
import dev.ember2d.app.Transition;
import dev.ember2d.ui.MenuList;

/** Picks Fern or Juno; shows each one's portrait and abilities. */
public final class CharacterSelectScene extends Scene {

    private final Areas areas;
    private final Progress progress;

    public CharacterSelectScene(Areas areas, Progress progress) {
        this.areas = areas;
        this.progress = progress;
    }

    @Override
    protected void enter(EngineContext ctx) {
        ctx.input().pushContext("ui");
        GameSkin.apply(ui(), ctx.assets());
        Label about = new Label("", ui().skin());
        Image portrait = new Image(ctx.assets().region("tex.ui_portrait_fern"));

        MenuList menu = new MenuList(ui());
        menu.add("Fern  (dash, tongue attack)", () -> choose(ctx, "fern"));
        menu.add("Juno  (double jump, wall jump, glide)", () -> choose(ctx, "juno"));
        menu.add("Back", () -> ctx.scenes().replace(new MainMenuScene(), Transition.fade(0.3f)));
        menu.onBack(() -> ctx.scenes().replace(new MainMenuScene(), Transition.fade(0.3f)));

        Table content = new Table();
        content.add(portrait).size(64f).padRight(12f);
        content.add(menu);
        content.row();
        content.add(about).colspan(2).padTop(6f);
        Menus.screen(ui(), "CHOOSE YOUR HERO", content);
    }

    private void choose(EngineContext ctx, String character) {
        GameSession session = new GameSession(areas, progress, character, "meadow.1");
        ctx.scenes().replace(new LevelSelectScene(session), Transition.fade(0.3f));
    }

    @Override
    protected void exit() {
        context().input().popContext();
    }
}
```

The portrait swapping on focus is a small extension: listen to the focused button (`menu.focused()` each frame in
`update`, or Scene2D focus listeners) and set the `Image`'s drawable.

### Level selection

```java
package com.hollowpeaks.scenes;

import com.hollowpeaks.scenes.gameplay.GameplayScene;
import com.hollowpeaks.session.Areas;
import com.hollowpeaks.session.GameSession;
import com.hollowpeaks.ui.GameSkin;
import com.hollowpeaks.ui.Menus;
import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Scene;
import dev.ember2d.app.Transition;
import dev.ember2d.ui.MenuList;

/** Every level of every area; locked ones disabled; best scores shown. Preloads the newest unlocked area. */
public final class LevelSelectScene extends Scene {

    private final GameSession session;

    public LevelSelectScene(GameSession session) {
        this.session = session;
    }

    @Override
    protected void enter(EngineContext ctx) {
        ctx.input().pushContext("ui");
        GameSkin.apply(ui(), ctx.assets());
        MenuList menu = new MenuList(ui());
        int index = 0;
        int newest = 0;
        for (Areas.Area area : session.areas().all()) {
            for (Areas.Level level : area.levels()) {
                boolean open = session.progress().isUnlocked(level.id());
                int best = session.progress().bestScore(level.id());
                String label = area.title() + " - " + level.title() + (best > 0 ? "   " + best : "");
                menu.add(label, () -> ctx.scenes().replace(new GameplayScene(session.withLevel(level.id())),
                        Transition.fade(0.5f)));
                menu.setDisabled(index, !open);
                if (open) {
                    newest = index;
                }
                index++;
            }
        }
        menu.add("Back", () -> ctx.scenes().replace(new MainMenuScene(), Transition.fade(0.3f)));
        menu.onBack(() -> ctx.scenes().replace(new MainMenuScene(), Transition.fade(0.3f)));
        menu.focus(newest);
        Menus.screen(ui(), "SELECT LEVEL", Menus.scrolling(ui(), menu));
    }

    @Override
    protected void exit() {
        context().input().popContext();
    }
}
```

With 6 areas of 4 to 5 levels, one long list scrolls. A nicer world map (area cards, then levels) is the same idea
with two menus.

### Settings (pushed)

```java
package com.hollowpeaks.scenes;

import com.hollowpeaks.ui.GameSkin;
import com.hollowpeaks.ui.Menus;
import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Scene;
import dev.ember2d.audio.Audio;
import dev.ember2d.audio.AudioCategory;
import dev.ember2d.ui.MenuList;
import dev.ember2d.ui.RebindMenu;
import dev.ember2d.ui.TouchLayoutEditor;
import java.util.List;

/** Volumes, controls, touch layout. Pushed over the menu; Back saves and pops. */
public final class SettingsScene extends Scene {

    static final List<RebindMenu.Entry> CONTROLS = List.of(
            RebindMenu.axis("move", "left", "Left"),
            RebindMenu.axis("move", "right", "Right"),
            RebindMenu.action("jump", "Jump"),
            RebindMenu.action("attack", "Attack"),
            RebindMenu.action("dash", "Dash"),
            RebindMenu.action("pause", "Pause"));

    @Override
    protected void enter(EngineContext ctx) {
        ctx.input().pushContext("ui");
        GameSkin.apply(ui(), ctx.assets());
        Audio audio = ctx.audio();
        Runnable back = () -> {
            ctx.saveSettings();                            // volumes, bindings, vibration, touch layout
            ctx.scenes().pop();
        };
        MenuList menu = new MenuList(ui());
        menu.addValue("Music", () -> percent(audio.volume(AudioCategory.MUSIC)),
                v -> audio.setVolume(AudioCategory.MUSIC, v / 100f), 0, 100, 10);
        menu.addValue("Sounds", () -> percent(audio.volume(AudioCategory.SFX)),
                v -> audio.setVolume(AudioCategory.SFX, v / 100f), 0, 100, 10);
        menu.add("Controls", () -> RebindMenu.open(ui(), CONTROLS, ctx::saveSettings));
        if (ctx.input().touchControlsActive()) {
            menu.add("Edit touch controls", () -> TouchLayoutEditor.open(ui(), ctx.input(), ctx::saveSettings));
        }
        menu.add("Back", back);
        menu.onBack(back);
        Menus.screen(ui(), "SETTINGS", menu);
    }

    @Override
    protected void exit() {
        context().input().popContext();
    }

    private static int percent(float volume) {
        return Math.round(volume * 100f);
    }
}
```

The engine restores saved volumes, bindings and the touch layout at startup; `saveSettings()` copies the current
values into the settings save and writes them.

## 4. Input per screen

`input.json` has two contexts: `gameplay` (move, jump, dash, attack, pause, menu) and `ui` (`ui_nav`, `ui_confirm`,
`ui_back`). Menus use the `ui` context; `MenuList` reads it for keyboard and gamepad navigation.

- **Every menu scene pushes `ui` in `enter` and pops it in `exit`.** The stack of input contexts then always matches
  the stack of scenes.
- **The gameplay scene** runs on `gameplay`, and pushes `ui` while a pause or results overlay is open, popping it when
  the overlay closes.
- `input.topContext()` tells a scene whether gameplay input is live (`"gameplay".equals(input.topContext())`).

Both contexts are edited in the editor's **Input** tab ([PLAYER_DEVELOPMENT.md](PLAYER_DEVELOPMENT.md#51-what-the-kit-already-does)
shows the steps and the saved file). A key used in both contexts is fine (Escape is `menu` in gameplay and `ui_back`
in menus); only a key used twice in one context is flagged.

## 5. The gameplay scene

The composition root of a level. It *wires*; it holds no rules.

```java
package com.hollowpeaks.scenes.gameplay;

import com.badlogic.gdx.math.Rectangle;
import com.badlogic.gdx.utils.IntArray;
import com.badlogic.gdx.utils.JsonValue;
import com.hollowpeaks.audio.GameAudio;
import com.hollowpeaks.combat.HitStop;
import com.hollowpeaks.combat.HurtFeedback;
import com.hollowpeaks.combat.PlayerDied;
import com.hollowpeaks.level.LevelCompleted;
import com.hollowpeaks.level.LevelLoader;
import com.hollowpeaks.level.PlayerStart;
import com.hollowpeaks.player.PlayerControl;
import com.hollowpeaks.player.PlayerState;
import com.hollowpeaks.scenes.LevelSelectScene;
import com.hollowpeaks.score.ScoreKeeper;
import com.hollowpeaks.score.ScoreRules;
import com.hollowpeaks.session.Areas;
import com.hollowpeaks.session.GameSession;
import com.hollowpeaks.ui.GameSkin;
import com.hollowpeaks.ui.Hud;
import com.hollowpeaks.ui.HudBinder;
import dev.ember2d.app.EngineContext;
import dev.ember2d.app.Scene;
import dev.ember2d.app.Transition;
import dev.ember2d.assets.AssetReloaded;
import dev.ember2d.camera.CameraFollow;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.input.Input;
import dev.ember2d.kit.common.Health;
import dev.ember2d.kit.platformer.PlatformerBody;
import dev.ember2d.render.SpriteRenderSystem;
import dev.ember2d.scene.LoadedScene;
import dev.ember2d.tilemap.TileMap;

/** One level: map, systems, player, HUD, audio, and the pause, results and game-over overlays. */
public final class GameplayScene extends Scene {

    private final GameSession session;
    private Input input;
    private GameplaySystems.Installed systems;
    private ScoreKeeper score;
    private HitStop hitStop;
    private GameAudio audio;
    private Hud hud;
    private PauseOverlay pause;
    private ResultsOverlay results;
    private int player;
    private boolean paused;
    /** Input contexts this scene pushed and has not popped (pause, results). */
    private int pushedContexts;

    public GameplayScene(GameSession session) {
        this.session = session;
    }

    @Override
    protected String assetGroup() {
        return session.area().group();
    }

    @Override
    protected void enter(EngineContext ctx) {
        input = ctx.input();
        World world = world();
        Areas.Level level = session.level();

        // 1. The level's scene file (made in the editor): map, placed entities, camera bounds; then the systems
        SpriteRenderSystem sprites = new SpriteRenderSystem(world, ctx.renderer(), ctx.assets(), ctx.time());
        LoadedScene loaded = LevelLoader.load(ctx, world, level.scene(), sprites);
        TileMap map = loaded.map();
        systems = GameplaySystems.install(world, ctx, map, level, sprites);

        // 2. The player at the start, the camera on the player
        player = spawnPlayer(ctx, world, map);

        // 3. Services that react to events (no rules)
        score = new ScoreKeeper(ScoreRules.parse(ctx.assets().get("data.scoring", JsonValue.class)), world,
                ctx.events());
        hitStop = new HitStop(ctx.time());
        new HurtFeedback(ctx, world, systems.anim());
        audio = new GameAudio(ctx, world, session.area());

        // 4. UI
        GameSkin.apply(ui(), ctx.assets());
        hud = new Hud(ui(), ctx.assets());
        new HudBinder(ctx.events(), hud, world, player, session);
        pause = new PauseOverlay(ui(), this::resume, () -> ctx.scenes().restart(), this::quitToLevels);
        results = new ResultsOverlay(ui());

        // 5. Scene-level rules: what happens on death and completion
        ctx.events().on(PlayerDied.class, e -> onPlayerDied());
        ctx.events().on(LevelCompleted.class, this::onLevelCompleted);
    }

    private int spawnPlayer(EngineContext ctx, World world, TileMap map) {
        IntArray starts = world.family(PlayerStart.class, Transform.class).entities();
        if (starts.size == 0) {
            throw new IllegalStateException(session.level().scene() + ": no level/start entity");
        }
        Transform start = world.get(starts.first(), Transform.class);
        int p = ctx.prefabs().spawn(world, "player/" + session.character(), start.position.x, start.position.y);
        world.setName(p, "player");
        CameraFollow follow = world.get(world.findByName("camera"), CameraFollow.class);
        follow.target = world.ref(p);
        if (follow.bounds == null) {                           // Scene Settings > Camera > Bounds "map" sets it
            follow.bounds = map.bounds(new Rectangle());
        }
        return p;
    }

    @Override
    protected void update(float delta) {
        boolean gameplayInput = "gameplay".equals(input.topContext());
        if (gameplayInput && !systems.goal().complete() && (input.justPressed("pause") || input.justPressed("menu"))) {
            openPause();
        }
        score.update(delta);                                   // delta is 0 while paused: the combo timer stops
        hitStop.update();
        hud.setTime(systems.goal().seconds());
    }

    // ---- pause ----

    private void openPause() {
        paused = true;
        context().time().setPaused(true);
        context().audio().pauseMusic();
        audio.setPaused(true);
        pushUi();
        pause.show();
    }

    private void resume() {
        pause.hide();
        popUi();
        context().audio().resumeMusic();
        audio.setPaused(false);
        context().time().setPaused(false);
        paused = false;
    }

    // ---- death and completion ----

    private void onPlayerDied() {
        session.loseLife();
        hud.setLives(session.lives());
        if (session.lives() > 0) {
            timers().after(0.3f, this::respawn);
            return;
        }
        pushUi();
        results.showGameOver(() -> {
            session.restartLevel();
            context().scenes().restart();
        }, this::quitToLevels);
    }

    private void respawn() {
        World w = world();
        Vector2 point = systems.checkpoints().respawnPoint();
        w.get(player, Transform.class).teleport(point.x, point.y);
        PlatformerBody body = w.get(player, PlatformerBody.class);
        body.vx = 0f;
        body.vy = 0f;
        body.locked = false;
        Health health = w.get(player, Health.class);
        health.dead = false;
        health.current = health.max;
        health.invulnerableLeft = health.invulnerableSeconds;
        PlayerControl pc = w.get(player, PlayerControl.class);
        pc.state = PlayerState.IDLE;
        pc.previous = PlayerState.DIE;
        pc.stateTime = 0f;
        pc.deathRequested = false;
        pc.deathReported = false;
        hud.setHealth(health.current);
    }

    private void onLevelCompleted(LevelCompleted e) {
        pushUi();
        String finished = session.level().id();                       // before finishLevel moves the session on
        boolean more = session.finishLevel(score.score(), e.seconds()); // saves progress
        Runnable next = more
                ? () -> context().scenes().replace(new GameplayScene(session), Transition.fade(0.5f))
                : null;                                                 // the last level: no "Next" button
        Runnable retry = () -> context().scenes().replace(new GameplayScene(session.withLevel(finished)),
                Transition.fade(0.5f));
        results.showLevelComplete(e, score.score(), next, retry, this::quitToLevels);
        if (more) {
            context().scenes().preload(session.area().group());        // load the next level's area meanwhile
        }
    }

    private void pushUi() {
        input.pushContext("ui");
        pushedContexts++;
    }

    private void popUi() {
        if (pushedContexts > 0) {
            input.popContext();
            pushedContexts--;
        }
    }

    private void quitToLevels() {
        context().scenes().replace(new LevelSelectScene(session), Transition.fade(0.4f));
    }

    // ---- lifecycle ----

    @Override
    protected boolean onAssetReloaded(AssetReloaded event) {
        if ("asm".equals(event.type())) {
            systems.anim().clear();                            // re-read declared animation parameters
        }
        return false;                                          // the engine restarts the scene for maps and scene files
    }

    @Override
    protected void exit() {
        // Time and input are engine-wide: leave them as this scene found them.
        if (paused) {
            context().time().setPaused(false);
        }
        while (pushedContexts > 0) {
            popUi();
        }
        context().time().setTimeScale(1f);
        context().renderer().post().clear();
        audio.dispose();                                       // stops ambience loops this scene started
    }
}
```

`finishLevel` moves the session to the next level, so "Next" uses `session` as is, and "Retry" uses the ID captured
before the call. Add `import com.badlogic.gdx.math.Vector2;` with the other imports.

What `GameplayScene` deliberately does **not** do: move anything, decide damage, count score, or know about
enemies. Each of those is a system or service it creates. If the scene grows past about 250 lines, move groups of
wiring into small classes (`HudBinder` already does that for the HUD).

## 6. Pausing correctly

| Step | Why |
| --- | --- |
| `ctx.time().setPaused(true)` | stops `FIXED` steps and skips `UPDATE`/`LATE` systems: the world freezes but still draws |
| `ctx.audio().pauseMusic()` | music pauses with the game |
| `input.pushContext("ui")` | gameplay actions stop; menu navigation starts |
| show the overlay in `ui()` | the UI still runs while paused (it is not an ECS system) |
| resume: the same in reverse | |
| `exit()`: unpause, pop contexts, reset time scale | `Time` and `Input` are engine-wide; a scene that leaves them paused breaks the next scene |

Systems that must animate under a pause (a pause-menu particle, a blinking cursor in the world) override
`runsWhenPaused()` to return true.

**Android:** when the app goes to the background the engine suspends it separately (it publishes
`dev.ember2d.event.AppSuspended` and saves settings). Open your pause menu then, so the player returns to a paused
game. Add to `GameplayScene.enter`:

```java
ctx.events().on(AppSuspended.class, e -> {
    if (!paused && !systems.goal().complete() && "gameplay".equals(input.topContext())) {
        openPause();
    }
});
```

## 7. Overlays inside the gameplay scene

```java
package com.hollowpeaks.scenes.gameplay;

import com.badlogic.gdx.scenes.scene2d.ui.Table;
import com.hollowpeaks.ui.Menus;
import dev.ember2d.ui.ConfirmDialog;
import dev.ember2d.ui.MenuList;
import dev.ember2d.ui.Ui;

/** The pause menu: Resume, Restart, Quit (with confirmation). A dimmed panel over the frozen level. */
final class PauseOverlay {

    private final Ui ui;
    private final Runnable resume;
    private final Runnable restart;
    private final Runnable quit;
    private Table layer;

    PauseOverlay(Ui ui, Runnable resume, Runnable restart, Runnable quit) {
        this.ui = ui;
        this.resume = resume;
        this.restart = restart;
        this.quit = quit;
    }

    void show() {
        MenuList menu = new MenuList(ui);
        menu.add("Resume", resume);
        menu.add("Restart level", () -> ConfirmDialog.show(ui, "Restart this level?", "Yes", "No", restart));
        menu.add("Quit to levels", () -> ConfirmDialog.show(ui, "Quit? Progress in this level is lost.", "Yes", "No",
                quit));
        menu.onBack(resume);
        layer = Menus.overlay(ui, "PAUSED", menu);
    }

    void hide() {
        if (layer != null) {
            layer.remove();
            layer = null;
        }
    }
}
```

```java
package com.hollowpeaks.scenes.gameplay;

import com.badlogic.gdx.scenes.scene2d.ui.Label;
import com.badlogic.gdx.scenes.scene2d.ui.Table;
import com.hollowpeaks.level.LevelCompleted;
import com.hollowpeaks.ui.Menus;
import dev.ember2d.ui.HudCounter;
import dev.ember2d.ui.MenuList;
import dev.ember2d.ui.Ui;

/** The level-complete and game-over panels. */
final class ResultsOverlay {

    private final Ui ui;
    private Table layer;

    ResultsOverlay(Ui ui) {
        this.ui = ui;
    }

    /** {@code next} may be null on the last level: no "Next" button then. */
    void showLevelComplete(LevelCompleted e, int score, Runnable next, Runnable retry, Runnable quit) {
        hide();
        Table stats = new Table(ui.skin());
        HudCounter time = new HudCounter(ui.skin(), "Time", null);
        time.setSeconds(e.seconds());
        stats.add(time).left().row();
        stats.add(new Label("Par    " + Math.round(e.parSeconds()) + " s", ui.skin(), "dim")).left().row();
        stats.add(new Label("Deaths " + e.deaths(), ui.skin())).left().row();
        stats.add(new Label("Score  " + score, ui.skin(), "title")).left().padTop(4f).row();

        MenuList menu = new MenuList(ui);
        if (next != null) {
            menu.add("Next level", next);
        }
        menu.add("Play again", retry);
        menu.add("Level select", quit);
        menu.onBack(quit);

        Table content = new Table(ui.skin());
        content.add(stats).padBottom(8f).row();
        content.add(menu);
        layer = Menus.overlay(ui, next != null ? "LEVEL COMPLETE" : "THE END", content);
    }

    void showGameOver(Runnable retry, Runnable quit) {
        hide();
        MenuList menu = new MenuList(ui);
        menu.add("Try again", retry);
        menu.add("Level select", quit);
        menu.onBack(quit);
        layer = Menus.overlay(ui, "GAME OVER", menu);
    }

    void hide() {
        if (layer != null) {
            layer.remove();
            layer = null;
        }
    }
}
```

The label styles `"dim"` and `"title"` come from the engine's pixel skin (and `GameSkin`); `HudCounter.setSeconds`
formats a time as minutes and seconds.

## 8. Worlds across screens

Each scene has its own `World`, cleared when the scene exits. Nothing from one level's world survives into the next,
which is what you want: no leaks, no stale entities. Anything that must survive lives outside worlds:

| Survives | Where |
| --- | --- |
| The run (character, level, lives) | `GameSession`, passed by constructor |
| Saved progress | `Progress` (save slot) |
| Settings | the engine's settings save |
| World flags (opened shortcuts) | `ctx.flags()`, saved into the slot |

## 9. Assets: loading and disposal

- Assets come from the manifest and are owned by the asset manager. **Never call `dispose()` on a texture, sound or
  map you got from `ctx.assets()`.**
- Group them per area; `assetGroup()` loads and unloads them with the scene.
- Objects *you* create that hold native resources (a `Lighting`, post effects, a `Skin` you build, a `Pixmap`) are
  yours to dispose in `exit()`. `Ui.setSkin(skin, true)` lets the UI dispose a skin with the scene.
- Preload the next area during the results screen: `ctx.scenes().preload(nextArea.group())`.
- In the editor, **Project Health** lists IDs used in scene files and prefabs that the manifest lacks, and missing
  files. The Assets panel's **Used by** answers "which levels use this tileset?" before you change it.

## 10. Checklist

- [ ] Every menu pushes and pops the `ui` input context; gameplay never responds to input under a menu.
- [ ] Pause freezes the level, pauses music, and resumes exactly; `exit()` leaves time and input clean.
- [ ] Going to the background on Android returns to the pause menu.
- [ ] Next level, retry and quit all work from the results; game over offers retry and quit.
- [ ] Settings persist across restarts (volumes, bindings, touch layout).
- [ ] Each area's assets load with its first level and unload when leaving the area.
- [ ] `Ctrl+F5` on any level's scene file starts that level; on a menu scene file it starts at the main menu.
- [ ] Saving a level's scene file while it plays restarts the level with the change.
