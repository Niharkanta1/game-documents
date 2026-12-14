# UI Architecture: Pixel-Art UI with Ember2D

Ember2D's UI is **Scene2D** (libGDX) with engine helpers on top. This chapter builds a reusable pixel-art UI for
Hollow Peaks: a skin from your own sprite art, nine-patch panels and buttons, a HUD, a boss bar, menus, an inventory
row and dialogs, all driven by events so gameplay never touches the UI.

## 1. What Ember2D provides

| Piece [Ember2D, `ember.ui`] | What it is |
| --- | --- |
| `Ui` (`scene.ui()`) | the scene's Scene2D stage: `root()` table, `skin()`, `setSkin(skin, disposeWithUi)`, `dp()`, `safeInsets()` |
| `UiSkins.pixel(font[, palette])` | a complete generated skin (flat colours) with every style the engine widgets use |
| `MenuList` | a vertical menu driven by input actions (keyboard, gamepad, touch): `add`, `addValue`, `onBack`, `focus`, `setDisabled` |
| `HudBar` | a bar from the skin's `bar-bg` and `bar-fill` drawables: `setValue(0..1)` |
| `HudCounter` | an icon, an optional prefix and a number or time: `setValue`, `setSeconds` (allocation-free updates) |
| `ConfirmDialog.show(ui, message, yes, no, onYes)` | a yes/no dialog |
| `DialogueBox` | typewriter dialogue with a speaker name |
| `RebindMenu`, `TouchLayoutEditor` | control settings |
| `EngineConfig.uiMode`, `uiScale` | how the UI scales with the screen |

What you build: **`GameSkin`** (the skin from your art), **`Menus`** (shared layouts), **`Hud`**, **`BossBar`**,
**`HudBinder`** (events to HUD).

## 2. Scaling and resolution

`EngineConfig.uiMode` defaults to `UiMode.VIRTUAL`: the UI uses the game's virtual resolution (384 x 216 here) and
scales with the world, so pixel art stays crisp at integer scales. `ui.safeInsets()` gives the notch and system-bar
insets on phones; `Menus` pads the root by them. For dense desktop UI you can raise `uiScale`; read `wiki/UI.md` for
the other modes before changing them.

Rules for pixel-perfect UI:

- Design every UI image at the virtual resolution (a 16 px heart is 16 virtual pixels).
- Keep widget sizes and paddings whole numbers.
- Use one bitmap or pixel TTF font at its native size; do not scale labels by fractions.

## 3. The skin from your art: `GameSkin`

Ember2D widgets look up their styles by name, so a skin that defines the **same names** as `UiSkins.pixel` makes
every engine widget use your art:

| Name | Type | Used by |
| --- | --- | --- |
| `default`, `title`, `dim` | `Label.LabelStyle` | labels, counters |
| `default`, `focused` | `TextButton.TextButtonStyle` | `MenuList` (focused item), dialogs |
| `default` | `ImageButton.ImageButtonStyle` | icon buttons |
| `default-horizontal` | `Slider.SliderStyle`, `ProgressBar.ProgressBarStyle` | sliders, progress |
| `default` | `Window.WindowStyle`, `ScrollPane.ScrollPaneStyle` | dialogs, scrolling lists |
| `white`, `panel`, `button`, `button-over`, `button-down`, `button-focused`, `button-disabled`, `bar-bg`, `bar-fill`, `knob` | `Drawable` | `HudBar`, dialogs, `Menus` |

The art: one atlas `gfx/ui/ui.atlas` (manifest ID `atlas.ui`) packed from small images:

```
panel.png            24 x 24   a framed panel, 6 px border       -> nine-patch 6,6,6,6
button.png           16 x 16   a button, 4 px border              -> nine-patch 4,4,4,4
button_over.png, button_down.png, button_focused.png, button_disabled.png  same size
bar_bg.png           8 x 8     the empty bar frame, 2 px border   -> nine-patch 2,2,2,2
bar_fill.png         4 x 4     the bar's fill                     -> nine-patch 1,1,1,1
knob.png             8 x 8
heart_full.png, heart_half.png, heart_empty.png, coin.png, key_red.png, ...   HUD icons
```

```java
package com.hollowpeaks.ui;

import com.badlogic.gdx.graphics.Color;
import com.badlogic.gdx.graphics.g2d.BitmapFont;
import com.badlogic.gdx.graphics.g2d.NinePatch;
import com.badlogic.gdx.graphics.g2d.TextureAtlas;
import com.badlogic.gdx.scenes.scene2d.ui.ImageButton;
import com.badlogic.gdx.scenes.scene2d.ui.Label;
import com.badlogic.gdx.scenes.scene2d.ui.ProgressBar;
import com.badlogic.gdx.scenes.scene2d.ui.ScrollPane;
import com.badlogic.gdx.scenes.scene2d.ui.Skin;
import com.badlogic.gdx.scenes.scene2d.ui.Slider;
import com.badlogic.gdx.scenes.scene2d.ui.TextButton;
import com.badlogic.gdx.scenes.scene2d.ui.Window;
import com.badlogic.gdx.scenes.scene2d.utils.Drawable;
import com.badlogic.gdx.scenes.scene2d.utils.NinePatchDrawable;
import com.badlogic.gdx.scenes.scene2d.utils.TextureRegionDrawable;
import dev.ember2d.assets.Assets;
import dev.ember2d.ui.Ui;

/**
 * The game's skin, built from the UI atlas with the style names Ember2D's widgets expect (the same names as
 * UiSkins.pixel), so MenuList, HudBar, dialogs and counters all use the game's art.
 */
public final class GameSkin {

    public static final Color TEXT = Color.valueOf("f4ead5");
    public static final Color ACCENT = Color.valueOf("ffcf4a");
    public static final Color DIM = Color.valueOf("9a8fa8");
    public static final Color DISABLED = Color.valueOf("5d5468");

    private GameSkin() {
    }

    /** Builds the skin and gives it to the scene's UI, which disposes it with the scene. */
    public static void apply(Ui ui, Assets assets) {
        ui.setSkin(create(assets), true);
    }

    public static Skin create(Assets assets) {
        TextureAtlas atlas = assets.get("atlas.ui", TextureAtlas.class);
        BitmapFont font = assets.get("font.pixel", BitmapFont.class);
        Skin skin = new Skin();

        Drawable panel = nine(atlas, "panel", 6);
        Drawable button = nine(atlas, "button", 4);
        Drawable over = nine(atlas, "button_over", 4);
        Drawable down = nine(atlas, "button_down", 4);
        Drawable focused = nine(atlas, "button_focused", 4);
        Drawable disabled = nine(atlas, "button_disabled", 4);
        Drawable barBg = nine(atlas, "bar_bg", 2);
        Drawable barFill = nine(atlas, "bar_fill", 1);
        Drawable knob = new TextureRegionDrawable(atlas.findRegion("knob"));

        skin.add("white", new TextureRegionDrawable(atlas.findRegion("white")), Drawable.class);
        skin.add("panel", panel, Drawable.class);
        skin.add("button", button, Drawable.class);
        skin.add("button-over", over, Drawable.class);
        skin.add("button-down", down, Drawable.class);
        skin.add("button-focused", focused, Drawable.class);
        skin.add("button-disabled", disabled, Drawable.class);
        skin.add("bar-bg", barBg, Drawable.class);
        skin.add("bar-fill", barFill, Drawable.class);
        skin.add("knob", knob, Drawable.class);

        skin.add("default", new Label.LabelStyle(font, TEXT));
        skin.add("title", new Label.LabelStyle(font, ACCENT));
        skin.add("dim", new Label.LabelStyle(font, DIM));

        TextButton.TextButtonStyle text = new TextButton.TextButtonStyle(button, down, null, font);
        text.over = over;
        text.disabled = disabled;
        text.fontColor = new Color(TEXT);
        text.overFontColor = new Color(ACCENT);
        text.downFontColor = new Color(ACCENT);
        text.disabledFontColor = new Color(DISABLED);
        skin.add("default", text);
        TextButton.TextButtonStyle focusedText = new TextButton.TextButtonStyle(text);
        focusedText.up = focused;
        focusedText.over = focused;
        focusedText.fontColor = new Color(ACCENT);
        skin.add("focused", focusedText);

        ImageButton.ImageButtonStyle image = new ImageButton.ImageButtonStyle(button, down, null, null, null, null);
        image.over = over;
        image.disabled = disabled;
        skin.add("default", image);

        skin.add("default-horizontal", new Slider.SliderStyle(barBg, knob));
        ProgressBar.ProgressBarStyle bar = new ProgressBar.ProgressBarStyle(barBg, null);
        bar.knobBefore = barFill;
        skin.add("default-horizontal", bar);
        skin.add("default", new Window.WindowStyle(font, TEXT, panel));
        skin.add("default", new ScrollPane.ScrollPaneStyle(null, null, null, barBg, knob));

        // HUD icons, by name: skin.getDrawable("icon.coin")
        for (String icon : new String[] {"heart_full", "heart_half", "heart_empty", "coin", "gem", "key_red",
                "key_blue", "key_gold", "life", "powerup_magnet", "powerup_shield", "powerup_double_score",
                "powerup_speed"}) {
            skin.add("icon." + icon, new TextureRegionDrawable(atlas.findRegion(icon)), Drawable.class);
        }
        return skin;
    }

    private static Drawable nine(TextureAtlas atlas, String region, int border) {
        TextureAtlas.AtlasRegion r = atlas.findRegion(region);
        if (r == null) {
            throw new IllegalArgumentException("atlas.ui has no region \"" + region + "\"");
        }
        return new NinePatchDrawable(new NinePatch(r, border, border, border, border));
    }
}
```

**Nine-patches** keep the corners and stretch the edges and centre, so one 24 px panel image frames a window of any
size. Ember2D does not ship a sprite-skin loader; `GameSkin` uses libGDX's `NinePatch` and `Skin` directly, which is
all it takes. If you pack with TexturePacker using `.9.png` files, `atlas.createPatch("panel")` reads the borders
from the atlas instead of the hard-coded numbers.

**The skin is created per scene** and disposed with it (`setSkin(skin, true)`). Creating it is cheap; it only wraps
regions of an atlas the asset manager owns. Do not dispose the atlas or the font yourself.

**Button states** come from the style: `up` (normal), `over` (mouse hover), `down` (pressed), `disabled`, and the
`focused` style that `MenuList` swaps in for the keyboard/gamepad selection. Colours of the text per state are the
`*FontColor` fields.

## 4. Shared layouts: `Menus`

```java
package com.hollowpeaks.ui;

import com.badlogic.gdx.scenes.scene2d.Actor;
import com.badlogic.gdx.scenes.scene2d.ui.Label;
import com.badlogic.gdx.scenes.scene2d.ui.ScrollPane;
import com.badlogic.gdx.scenes.scene2d.ui.Table;
import dev.ember2d.ui.Insets;
import dev.ember2d.ui.Ui;

/** The few layouts every screen shares, so screens stay consistent and short. */
public final class Menus {

    private Menus() {
    }

    /** A full screen: the title above a framed panel with the content, centred, inside the safe area. */
    public static Table screen(Ui ui, String title, Actor content) {
        Table root = ui.root();
        root.clearChildren();
        Insets safe = ui.safeInsets();
        root.pad(safe.top(), safe.left(), safe.bottom(), safe.right());
        root.add(new Label(title, ui.skin(), "title")).padBottom(10f).row();
        root.add(panel(ui, content));
        return root;
    }

    /** A dimmed full-screen layer with a framed panel and a title: pause, results, game over. */
    public static Table overlay(Ui ui, String title, Actor content) {
        Table layer = new Table(ui.skin());
        layer.setFillParent(true);
        layer.setBackground(ui.skin().newDrawable("white", 0f, 0f, 0f, 0.55f));
        Table box = panel(ui, null);
        box.add(new Label(title, ui.skin(), "title")).padBottom(6f).row();
        box.add(content);
        layer.add(box);
        ui.stage().addActor(layer);
        return layer;
    }

    /** A framed panel. */
    public static Table panel(Ui ui, Actor content) {
        Table box = new Table(ui.skin());
        box.setBackground("panel");
        box.pad(8f, 10f, 8f, 10f);
        if (content != null) {
            box.add(content);
        }
        return box;
    }

    /** A content that scrolls vertically when taller than the screen (long level lists). */
    public static ScrollPane scrolling(Ui ui, Actor content) {
        ScrollPane pane = new ScrollPane(content, ui.skin());
        pane.setFadeScrollBars(false);
        pane.setScrollingDisabled(true, false);
        return pane;
    }
}
```

`Insets` [Ember2D] is a record (`left()`, `top()`, `right()`, `bottom()`), in UI units.

## 5. The gameplay HUD

```mermaid
flowchart LR
    subgraph Gameplay
        HS[HealthSystem] -->|Damaged| B
        PS[PickupSystem] -->|PickedUp, Healed| B
        SK[ScoreKeeper] -->|ScoreChanged, ComboChanged| B
        PU[PowerUpSystem] -->|PowerUpStarted/Ended| B
        BA[BossArenaSystem] -->|BossStarted, BossDefeated| B
    end
    B[HudBinder] --> H[Hud widgets]
    B --> BB[BossBar]
```

```java
package com.hollowpeaks.ui;

import com.badlogic.gdx.scenes.scene2d.actions.Actions;
import com.badlogic.gdx.scenes.scene2d.ui.Container;
import com.badlogic.gdx.scenes.scene2d.ui.Image;
import com.badlogic.gdx.scenes.scene2d.ui.Label;
import com.badlogic.gdx.scenes.scene2d.ui.Table;
import com.badlogic.gdx.utils.Align;
import com.badlogic.gdx.utils.Array;
import dev.ember2d.assets.Assets;
import dev.ember2d.ui.HudCounter;
import dev.ember2d.ui.Ui;

/**
 * The gameplay HUD: hearts, coins, score, combo, time, lives, keys and a power-up timer, plus a banner and the boss
 * bar. Only setters; it never reads the world. Allocation-free updates (HudCounter, cached hearts).
 */
public final class Hud {

    static final int MAX_HEARTS = 10;

    private final Ui ui;
    private final Array<Image> hearts = new Array<>();
    private final HudCounter coins;
    private final HudCounter score;
    private final HudCounter time;
    private final HudCounter lives;
    private final Label combo;
    private final Container<Label> comboBox;
    private final Table keys;
    private final Label banner;
    private final BossBar bossBar;
    private int maxHealth = 6;

    public Hud(Ui ui, Assets assets) {
        this.ui = ui;
        Table root = ui.root();
        root.clearChildren();
        root.top().pad(4f);

        Table left = new Table(ui.skin());
        Table heartRow = new Table(ui.skin());
        for (int i = 0; i < MAX_HEARTS; i++) {
            Image heart = new Image(ui.skin().getDrawable("icon.heart_full"));
            hearts.add(heart);
            heartRow.add(heart).padRight(1f);
        }
        left.add(heartRow).left().row();
        coins = new HudCounter(ui.skin(), ui.skin().getDrawable("icon.coin"));
        left.add(coins).left().padTop(2f).row();
        keys = new Table(ui.skin());
        left.add(keys).left().padTop(2f);

        Table right = new Table(ui.skin());
        score = new HudCounter(ui.skin(), null);
        time = new HudCounter(ui.skin(), "", null);
        lives = new HudCounter(ui.skin(), ui.skin().getDrawable("icon.life"));
        combo = new Label("", ui.skin(), "title");
        comboBox = new Container<>(combo);
        comboBox.setTransform(true);                 // Scene2D widgets only scale inside a transforming group
        right.add(score).right().row();
        right.add(comboBox).right().row();
        right.add(time).right().row();
        right.add(lives).right();

        root.add(left).expandX().left().top();
        root.add(right).right().top();
        root.row();
        banner = new Label("", ui.skin(), "title");
        banner.setAlignment(Align.center);
        root.add(banner).colspan(2).expand().center();
        root.row();
        bossBar = new BossBar(ui.skin());
        root.add(bossBar).colspan(2).bottom().padBottom(6f);
        bossBar.setVisible(false);
    }

    public void setMaxHealth(int max) {
        maxHealth = Math.min(max, MAX_HEARTS * 2);
    }

    /** Health in half-heart units: 6 = three full hearts. */
    public void setHealth(int health) {
        int heartsShown = (maxHealth + 1) / 2;
        for (int i = 0; i < hearts.size; i++) {
            Image heart = hearts.get(i);
            heart.setVisible(i < heartsShown);
            int units = health - i * 2;
            String icon = units >= 2 ? "icon.heart_full" : units == 1 ? "icon.heart_half" : "icon.heart_empty";
            heart.setDrawable(ui.skin().getDrawable(icon));
        }
    }

    public void setCoins(int value) {
        coins.setValue(value);
    }

    public void setScore(int value) {
        score.setValue(value);
    }

    public void setTime(float seconds) {
        time.setSeconds(seconds);
    }

    public void setLives(int value) {
        lives.setValue(value);
    }

    /** Shows "x3" with a pop; hides at x1. */
    public void setCombo(int multiplier) {
        if (multiplier <= 1) {
            combo.setText("");
            return;
        }
        combo.setText("x" + multiplier);                 // only on change: a small string is fine here
        comboBox.clearActions();
        comboBox.setOrigin(Align.center);
        comboBox.setScale(2f);
        comboBox.addAction(Actions.scaleTo(1f, 1f, 0.15f));
    }

    public void setKeys(Iterable<String> held) {
        keys.clearChildren();
        for (String key : held) {
            keys.add(new Image(ui.skin().getDrawable("icon.key_" + key))).padRight(2f);
        }
    }

    public void showBanner(String text) {
        banner.setText(text);
        banner.clearActions();
        banner.getColor().a = 0f;
        banner.addAction(Actions.sequence(Actions.fadeIn(0.3f), Actions.delay(1.5f), Actions.fadeOut(0.5f)));
    }

    public BossBar bossBar() {
        return bossBar;
    }
}
```

**Allocation note.** `HudCounter.setValue` and `setSeconds` update their label without allocating when the value is
unchanged and with minimal work when it changes; the time counter can be set every frame. Strings built in
`setCombo` and `setKeys` run only on change, which is rare enough not to matter.

**Scaling widgets.** Scene2D widgets draw without their scale unless a parent group has transform enabled. The combo
label therefore sits in a `Container` with `setTransform(true)`, and the pop animates the container. The same applies
to any widget you want to bump or rotate.

### The boss bar

```java
package com.hollowpeaks.ui;

import com.badlogic.gdx.scenes.scene2d.actions.Actions;
import com.badlogic.gdx.scenes.scene2d.ui.Label;
import com.badlogic.gdx.scenes.scene2d.ui.Skin;
import com.badlogic.gdx.scenes.scene2d.ui.Table;
import dev.ember2d.ui.HudBar;

/** The boss's name over a wide health bar, with a trailing "damage" bar that catches up (a classic touch). */
public final class BossBar extends Table {

    private final Label name;
    private final HudBar health;
    private final HudBar trail;
    private float target = 1f;
    private float trailValue = 1f;

    public BossBar(Skin skin) {
        super(skin);
        name = new Label("", skin, "title");
        health = new HudBar(skin);
        trail = new HudBar(skin);
        add(name).padBottom(2f).row();
        com.badlogic.gdx.scenes.scene2d.ui.Stack bars = new com.badlogic.gdx.scenes.scene2d.ui.Stack();
        bars.add(trail);
        bars.add(health);
        add(bars).width(220f).height(8f);
        trail.getColor().set(1f, 0.4f, 0.3f, 1f);
    }

    public void show(String bossName) {
        name.setText(bossName);
        target = 1f;
        trailValue = 1f;
        health.setValue(1f);
        trail.setValue(1f);
        setVisible(true);
        getColor().a = 0f;
        clearActions();
        addAction(Actions.fadeIn(0.5f));
    }

    public void setHealth(float fraction) {
        target = fraction;
        health.setValue(fraction);
    }

    public void hide() {
        clearActions();
        addAction(Actions.sequence(Actions.fadeOut(0.6f), Actions.visible(false)));
    }

    @Override
    public void act(float delta) {
        super.act(delta);
        if (trailValue > target) {
            trailValue = Math.max(target, trailValue - delta * 0.5f);   // the red part shrinks behind
            trail.setValue(trailValue);
        }
    }
}
```

### Binding events to the HUD

```java
package com.hollowpeaks.ui;

import com.hollowpeaks.boss.BossDefeated;
import com.hollowpeaks.boss.BossStarted;
import com.hollowpeaks.pickup.Healed;
import com.hollowpeaks.pickup.Keyring;
import com.hollowpeaks.pickup.KeysChanged;
import com.hollowpeaks.pickup.PickedUp;
import com.hollowpeaks.pickup.PowerUpStarted;
import com.hollowpeaks.score.ComboChanged;
import com.hollowpeaks.score.ScoreChanged;
import com.hollowpeaks.session.GameSession;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Damaged;
import dev.ember2d.kit.common.Health;

/** Connects gameplay events to the HUD. The only class that knows both; subscriptions end with the scene. */
public final class HudBinder {

    public HudBinder(EventBus events, Hud hud, World world, int player, GameSession session) {
        Health health = world.get(player, Health.class);
        hud.setMaxHealth(health.max);
        hud.setHealth(health.max);
        hud.setLives(session.lives());
        hud.setScore(0);
        hud.setCoins(0);

        events.on(Damaged.class, e -> {
            if (e.target() == player) {
                hud.setHealth(e.healthLeft());
            } else if (world.has(e.target(), com.hollowpeaks.boss.Boss.class)) {
                Health h = world.get(e.target(), Health.class);
                hud.bossBar().setHealth(e.healthLeft() / (float) h.max);
            }
        });
        events.on(Healed.class, e -> hud.setHealth(e.healthNow()));
        events.on(ScoreChanged.class, e -> hud.setScore(e.score()));
        events.on(ComboChanged.class, e -> hud.setCombo(e.multiplier()));
        events.on(PickedUp.class, e -> {
            if (e.effect().equals("coin")) {
                hud.setCoins(session.addCoin());
            }
        });
        events.on(KeysChanged.class, e -> {
            Keyring keys = world.get(e.player(), Keyring.class);
            hud.setKeys(keys == null ? java.util.List.of() : keys.keys);
        });
        events.on(PowerUpStarted.class, e -> hud.showBanner(e.id().replace('_', ' ').toUpperCase()));
        events.on(BossStarted.class, e -> hud.bossBar().show(e.name()));
        events.on(BossDefeated.class, e -> hud.bossBar().hide());
    }
}
```

Keys refresh from `KeysChanged`, which `PickupSystem` publishes after adding a key and `DoorSystem` after using one.
Publishing "the keys changed" from the code that changed them avoids depending on the order of event handlers.

## 6. Inventory UI

A platformer's inventory is small: keys, the current power-up, collected gems per level. The HUD shows keys (a row of
icons) and the power-up (a banner and an optional countdown bar). A full-screen inventory (in the pause menu) is a
`Table` of `Image` + `Label` pairs built from `Progress` and `Keyring` when the pause opens:

```java
static Table inventory(Ui ui, Keyring keys, Progress progress, String area) {
    Table t = new Table(ui.skin());
    t.add(new Label("Keys", ui.skin(), "dim")).left().row();
    Table row = new Table(ui.skin());
    if (keys != null) {
        for (String key : keys.keys) {
            row.add(new Image(ui.skin().getDrawable("icon.key_" + key))).padRight(3f);
        }
    }
    t.add(row).left().padBottom(6f).row();
    t.add(new Label("Coins  " + progress.coins(), ui.skin())).left().row();
    return t;
}
```

## 7. Dialog boxes

```java
DialogueBox box = new DialogueBox(ui());                       // [Ember2D]
box.setTextSpeed(40f);                                         // characters per second
box.setOnAdvance(() -> nextLine());
box.show("Old Toad", GameSkin.ACCENT, "The King Slime guards the meadow's end. Jump on him, then run!");
```

For conversations with branches, Ember2D's `kit-common` `DialogueRunner` runs Ink stories (see `wiki/Kit-Common.md`).
For a platformer, signposts and a few NPC lines usually only need `DialogueBox` with lines from a JSON file or the
localisation strings (`ctx.strings()`).

## 8. UI animations

Use Scene2D actions (libGDX) for UI motion: `Actions.fadeIn`, `fadeOut`, `moveBy`, `scaleTo`, `sequence`, `delay`,
`forever`. They run on the UI's real time, also while the game is paused, which is right for menus. Examples:

```java
panel.setPosition(panel.getX(), -panel.getHeight());              // slide a panel in from the bottom
panel.addAction(Actions.moveTo(panel.getX(), 20f, 0.3f, com.badlogic.gdx.math.Interpolation.swingOut));

coinIcon.addAction(Actions.sequence(Actions.scaleTo(1.4f, 1.4f, 0.05f), Actions.scaleTo(1f, 1f, 0.1f)));  // bump
```

For values tied to game time (a slow-motion effect), use the scene's `tweens()` [Ember2D] instead.

## 9. Keeping UI and gameplay apart

| Rule | Why |
| --- | --- |
| Gameplay code never imports `com.hollowpeaks.ui` | the HUD can be redesigned without touching rules |
| The HUD never reads the `World` each frame; it receives values | no hidden dependencies on component layouts |
| `HudBinder` is the only bridge | one place to look when a number on screen is wrong |
| Menus call `Runnable`s given by the scene | overlays do not know what "restart" means |

An architecture test can enforce the first rule: add a check that no class outside `ui` and `scenes` depends on
`com.hollowpeaks.ui` (see [TESTING_GUIDELINES.md](TESTING_GUIDELINES.md#8-architecture-tests)).

## 11. Layouts from the editor

Everything above is built in code, which suits the parts that change with the game (hearts with halves, the boss bar,
the combo counter). Fixed screens are quicker to make as **layout files** (`ui/*.ui.json`) in the editor's
**UI Layout** tab, where you see them on a phone, a tablet and a desktop while you edit. Hollow Peaks uses layouts for
the pause panel, the results panels and the settings screen; the HUD stays in code.

### The pause panel in the editor

1. **File › New UI Layout...** › template **Menu** › name `pause`. It writes `ui/pause.ui.json` and the manifest gets
   `ui.pause`.
2. In the tab: a **Label** `title` (style `title`, text `PAUSED`), then the **Menu** named `menu` with three
   **TextButton**s whose **event** is `resume`, `restart` and `quit`. Set the Menu's **Back** event to `resume`.
3. Set **Skin** (top line) to *the game's UI skin*: the layout then uses the skin of the scene that loads it, your
   `GameSkin`. The editor cannot run `GameSkin` (it is code), so its preview uses the engine's pixel skin; style
   names you pick must exist in `GameSkin` too (`title`, `default`).
4. **Preview:** switch the profile to *Phone 2400x1080* (the red frame is the safe area) and **Portrait**. Tick
   **Interact**, press the buttons, and read the **Events** list: `resume`, `restart`, `quit`.
5. Problems under the preview (an unknown style, a duplicate name, a missing image) are what the game's `UiLayouts`
   would refuse. `Ctrl+S`. While the game runs, saving reloads the layout and restarts the level.

### The pause overlay from the layout

Same API as the code version in [SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md#7-overlays-inside-the-gameplay-scene),
plus the `EngineContext`; `GameplayScene` creates it with
`new PauseOverlay(ui(), ctx, this::resume, () -> ctx.scenes().restart(), this::quitToLevels)` and is otherwise unchanged:

```java
package com.hollowpeaks.scenes.gameplay;

import com.badlogic.gdx.scenes.scene2d.Actor;
import com.badlogic.gdx.scenes.scene2d.ui.Table;
import dev.ember2d.app.EngineContext;
import dev.ember2d.ui.ConfirmDialog;
import dev.ember2d.ui.MenuList;
import dev.ember2d.ui.Ui;
import dev.ember2d.ui.UiLayout;
import dev.ember2d.ui.UiLayouts;

/** The pause panel from ui/pause.ui.json, made in the editor's UI Layout tab. */
final class PauseOverlay {

    private final Ui ui;
    private final UiLayouts layouts;
    private Actor layer;

    PauseOverlay(Ui ui, EngineContext ctx, Runnable resume, Runnable restart, Runnable quit) {
        this.ui = ui;
        this.layouts = new UiLayouts(ctx.assets(), ui, ctx.strings(), ctx.events());
        layouts.listen(e -> {                                   // the buttons' events, by name
            if (layer == null || !e.layout().equals("ui.pause")) {
                return;
            }
            switch (e.event()) {
                case "resume" -> resume.run();
                case "restart" -> ConfirmDialog.show(ui, "Restart this level?", "Yes", "No", restart);
                case "quit" -> ConfirmDialog.show(ui, "Quit? Progress in this level is lost.", "Yes", "No", quit);
                default -> { }
            }
        });
    }

    void show() {
        UiLayout pause = layouts.load("ui.pause");             // new widgets each time: the file may have changed
        layer = pause.root();
        ((Table) layer).setFillParent(true);
        ui.stage().addActor(layer);
        pause.find("menu", MenuList.class).focus(0);
    }

    void hide() {
        if (layer != null) {
            layer.remove();
            layer = null;
        }
    }
}
```

The button texts are data now: a designer can reword or restyle the panel without Java. The *meaning* of each event
stays in code, in one switch. For translated texts tick **Key** beside a text field and pick a string key; the
**language** list in the preview shows each translation.

The same pattern shared between scenes (one HUD class, two levels, a pause panel) is worked through in the engine
wiki's *Shared HUD and Pause Menu* page.

## 12. Checklist

- [ ] One `GameSkin` drives every screen; `MenuList` focus, hover and disabled states use your art.
- [ ] Panels and buttons scale to any size without stretched corners.
- [ ] The HUD shows hearts (with halves), coins, score, combo, time, lives and keys, all from events.
- [ ] The boss bar appears with the fight, follows damage with a trailing bar, fades out on victory.
- [ ] Menus and HUD respect the safe area on a phone with a notch.
- [ ] No class outside `ui`/`scenes` imports the UI package.
- [ ] Every `ui/*.ui.json` shows no problems in the UI Layout tab on the Phone, Portrait and Tablet profiles.
