# Collectibles and Scoring

Pickups, power-ups, keys, secrets, score, combos, bonuses, and saving progress, designed so that gameplay never
talks to the UI and every number is data.

```mermaid
flowchart LR
    T[CollisionSystem: TriggerEntered] --> PS[PickupSystem]
    PS -->|PickedUp| SK[ScoreKeeper]
    PS -->|Healed| HUD
    PS -->|adds| PU[PowerUp on the player]
    ST[StompSystem: Stomped] --> SK
    DS[DeathSystem: EnemyDefeated] --> SK
    BA[BossArenaSystem: BossDefeated] --> SK
    GS[GoalSystem: LevelCompleted] --> SK
    SK -->|ScoreChanged, ComboChanged| HUD[Hud]
    SK -->|run total| SESSION[GameSession]
    SESSION -->|level end| PR[Progress: save slot]
```

## 1. The pickup component

One component for every pickup kind. Kinds differ in data, and the system has one small branch per *effect*, not
per item.

```java
package com.hollowpeaks.pickup;

/** Something the player collects by touching it. The entity also needs a trigger Collider with mask 2 (player). */
public final class Pickup {
    /** What it does: "coin", "gem", "heal", "powerup", "key", "life". */
    public String effect = "coin";
    /** Amount: coins, points, health, seconds (power-ups). */
    public int value = 1;
    /** For keys and power-ups: which one ("red", "magnet", "shield", "double_score"). */
    public String id = "";
    /** Sound to play (positional), or empty for the effect's default. */
    public String sound = "";
    /** Prefab spawned where it was collected (a sparkle), or empty. */
    public String effectPrefab = "fx/pickup_sparkle";
}
```

```java
package com.hollowpeaks.pickup;

/** Something was collected. Score, HUD, audio and quests react to this. */
public record PickedUp(int player, String effect, String id, int value, float x, float y) {
}

/** The player was healed (HealthSystem.heal publishes nothing, so the pickup does). */
public record Healed(int player, int amount, int healthNow) {
}

/** The player's Keyring changed (a key picked up or used). */
public record KeysChanged(int player) {
}
```

## 2. The pickup system

```java
package com.hollowpeaks.pickup;

import com.hollowpeaks.player.PlayerControl;
import dev.ember2d.collision.TriggerEntered;
import dev.ember2d.core.Phase;
import dev.ember2d.data.PrefabLibrary;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Despawn;
import dev.ember2d.kit.common.Health;
import dev.ember2d.kit.common.HealthSystem;

/**
 * Collects pickups the player touches: applies the effect, publishes PickedUp (and Healed), spawns the sparkle and
 * despawns the pickup. A pickup is collected once even if two triggers fire in the same step.
 */
public final class PickupSystem extends EntitySystem {

    private final HealthSystem health;
    private final PrefabLibrary prefabs;
    private final EventBus events;

    public PickupSystem(World world, HealthSystem health, PrefabLibrary prefabs, EventBus events) {
        super(Phase.FIXED, world.family(Pickup.class, Transform.class));
        this.health = health;
        this.prefabs = prefabs;
        this.events = events;
        events.on(TriggerEntered.class, e -> collect(e.trigger(), e.actor()));
    }

    private void collect(int pickupEntity, int player) {
        World w = world();
        Pickup pickup = w.get(pickupEntity, Pickup.class);
        if (pickup == null || !w.has(player, PlayerControl.class)) {
            return;
        }
        Health h = w.get(player, Health.class);
        if (h != null && h.dead) {
            return;                                          // the dead collect nothing
        }
        if ("heal".equals(pickup.effect) && h != null && h.current >= h.max) {
            return;                                          // full health: leave the heart for later
        }
        Transform t = w.get(pickupEntity, Transform.class);
        float x = t.position.x;
        float y = t.position.y;
        apply(player, pickup);
        events.publish(new PickedUp(player, pickup.effect, pickup.id, pickup.value, x, y));
        if (!pickup.effectPrefab.isEmpty()) {
            prefabs.spawn(w, pickup.effectPrefab, x, y);
        }
        w.remove(pickupEntity, Pickup.class);                // no second collection this step
        Despawn.despawn(w, pickupEntity);
    }

    private void apply(int player, Pickup pickup) {
        World w = world();
        switch (pickup.effect) {
            case "heal" -> {
                health.heal(player, pickup.value);
                Health h = w.get(player, Health.class);
                events.publish(new Healed(player, pickup.value, h.current));
            }
            case "powerup" -> {
                PowerUp p = w.get(player, PowerUp.class);
                if (p == null) {
                    p = w.add(player, new PowerUp());
                }
                p.id = pickup.id;
                p.secondsLeft = pickup.value;
            }
            case "key" -> {
                Keyring keys = w.get(player, Keyring.class);
                if (keys == null) {
                    keys = w.add(player, new Keyring());
                }
                keys.add(pickup.id);
                events.publish(new KeysChanged(player));
            }
            default -> {
                // coins, gems, lives: nothing on the entity; ScoreKeeper and GameSession react to PickedUp
            }
        }
    }

    @Override
    protected void process(int entity, float delta) {
    }
}
```

Note `w.remove(pickupEntity, Pickup.class)`: the event handler runs during `CollisionSystem`, so the removal and the
despawn are queued and applied when that system finishes. Removing `Pickup` first makes a second `TriggerEntered`
in the same step (two overlapping triggers) find no `Pickup` and do nothing.

### Pickup prefabs

**In the editor:** import the pickup sheet to `gfx/pickups/`, **Make Clips...** (one clip per image: `coin`, `heart`,
...), then one prefab per pickup kind in the **Prefabs** panel. Make the coin first and **Duplicate...** it for the
others; usually only `Sprite`, `Animator.clip` and the `Pickup` fields change. Place them in the levels' Scene View.
What the editor saves:

```json
// prefabs/pickup/coin.json
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.pickups_coin", "origin": [8, 0], "z": 1 },
    "Animator": { "clipSet": "anim.pickups", "clip": "coin" },
    "Collider": { "box": { "x": -0.3, "y": 0.1, "width": 0.6, "height": 0.6 }, "trigger": true, "layer": 3, "mask": 2 },
    "Pickup": { "effect": "coin", "value": 1 } } }

// prefabs/pickup/heart.json
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.pickups_heart", "origin": [8, 0] },
    "Animator": { "clipSet": "anim.pickups", "clip": "heart" },
    "Collider": { "box": { "x": -0.35, "y": 0, "width": 0.7, "height": 0.7 }, "trigger": true, "layer": 3, "mask": 2 },
    "Pickup": { "effect": "heal", "value": 2 } } }

// prefabs/pickup/magnet.json
{ "version": 1, "components": {
    "Sprite": { "regionId": "tex.pickups_magnet", "origin": [8, 0] },
    "Collider": { "box": { "x": -0.35, "y": 0, "width": 0.7, "height": 0.7 }, "trigger": true, "layer": 3, "mask": 2 },
    "Pickup": { "effect": "powerup", "id": "magnet", "value": 10 } } }
```

**Coins from a chest or an enemy** are spawned in code (`DeathSystem` spawns `EnemyStats.drop`). For many coins at
once, pool them: `EntityPool.ofPrefab(world, prefabs, "pickup/coin", 20)` and `pool.obtain(x, y)`; `Despawn` returns
them.

## 3. Power-ups

```java
package com.hollowpeaks.pickup;

/** A timed power-up on the player (one at a time; a new one replaces the old). */
public final class PowerUp {
    /** "magnet", "shield", "double_score", "speed". */
    public String id = "";
    /** Runtime. */
    public float secondsLeft;
    public boolean applied;
}
```

```java
package com.hollowpeaks.pickup;

import com.badlogic.gdx.math.Rectangle;
import com.badlogic.gdx.utils.IntArray;
import com.hollowpeaks.Layers;
import dev.ember2d.collision.Collision;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Health;
import dev.ember2d.kit.platformer.PlatformerBody;

/** Applies, runs and removes power-ups. Each effect is a few lines; a new power-up adds a case. */
public final class PowerUpSystem extends EntitySystem {

    static final float MAGNET_RANGE = 4f;
    static final float MAGNET_SPEED = 10f;

    private final Collision collision;
    private final EventBus events;
    private final Rectangle area = new Rectangle();
    private final IntArray found = new IntArray();
    private final int pickups = Layers.mask(Layers.PICKUP);

    public PowerUpSystem(World world, Collision collision, EventBus events) {
        super(Phase.FIXED, world.family(PowerUp.class, Transform.class));
        this.collision = collision;
        this.events = events;
    }

    @Override
    protected void process(int player, float delta) {
        PowerUp p = world().get(player, PowerUp.class);
        if (!p.applied) {
            start(player, p);
            p.applied = true;
            events.publish(new PowerUpStarted(player, p.id, p.secondsLeft));
        }
        if ("magnet".equals(p.id)) {
            pull(player, delta);
        }
        if ("shield".equals(p.id)) {
            Health h = world().get(player, Health.class);
            h.invulnerableLeft = Math.max(h.invulnerableLeft, 0.1f);   // refreshed every step while active
        }
        p.secondsLeft -= delta;
        if (p.secondsLeft <= 0f) {
            stop(player, p);
            world().remove(player, PowerUp.class);
            events.publish(new PowerUpEnded(player, p.id));
        }
    }

    private void start(int player, PowerUp p) {
        if ("speed".equals(p.id)) {
            world().get(player, PlatformerBody.class).maxSpeed *= 1.4f;
        }
    }

    private void stop(int player, PowerUp p) {
        if ("speed".equals(p.id)) {
            world().get(player, PlatformerBody.class).maxSpeed /= 1.4f;
        }
    }

    /** Coins within range fly to the player. */
    private void pull(int player, float delta) {
        Transform pt = world().get(player, Transform.class);
        area.set(pt.position.x - MAGNET_RANGE, pt.position.y - MAGNET_RANGE, MAGNET_RANGE * 2, MAGNET_RANGE * 2);
        found.clear();
        collision.overlapBox(area, pickups, found);
        for (int i = 0; i < found.size; i++) {
            int coin = found.get(i);
            Pickup pickup = world().get(coin, Pickup.class);
            if (pickup == null || !"coin".equals(pickup.effect)) {
                continue;
            }
            Transform ct = world().get(coin, Transform.class);
            float dx = pt.position.x - ct.position.x;
            float dy = pt.position.y + 0.5f - ct.position.y;
            float len = Math.max(0.001f, (float) Math.sqrt(dx * dx + dy * dy));
            ct.position.add(dx / len * MAGNET_SPEED * delta, dy / len * MAGNET_SPEED * delta);
        }
    }
}

public record PowerUpStarted(int player, String id, float seconds) { }
public record PowerUpEnded(int player, String id) { }
```

`double_score` needs no code here: `ScoreKeeper` checks the player's `PowerUp` when it awards points. The shield and
speed show the two kinds of effect: per-step (refresh invulnerability) and start/stop (change a field and restore
it). Keep start/stop symmetric; a test that runs a power-up to the end and compares the fields catches mistakes.

## 4. Keys and locked doors

Keys are level-scoped (lost when the level ends), so they live on the player, not in the save.

```java
package com.hollowpeaks.pickup;

import com.badlogic.gdx.utils.ObjectSet;

/** Keys the player carries in this level. */
public final class Keyring {
    public final ObjectSet<String> keys = new ObjectSet<>();

    public void add(String key) {
        keys.add(key);
    }

    public boolean has(String key) {
        return keys.contains(key);
    }

    /** Uses a key: true if it was there. */
    public boolean use(String key) {
        return keys.remove(key);
    }
}
```

```java
package com.hollowpeaks.level;

/** A door that blocks (Collider on layer 5 + Solid) until the player touches it holding the key. */
public final class LockedDoor {
    public String key = "red";
    /** Keep the key after opening (master keys). */
    public boolean keepKey;
    /** Runtime. */
    public boolean open;
}
```

```java
package com.hollowpeaks.level;

import com.badlogic.gdx.utils.IntArray;
import com.hollowpeaks.pickup.Keyring;
import com.hollowpeaks.pickup.KeysChanged;
import com.hollowpeaks.player.PlayerControl;
import dev.ember2d.animation.AnimationStateMachine;
import dev.ember2d.collision.Actor;
import dev.ember2d.collision.Solid;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Family;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;

/** Opens locked doors the player bumps into while holding the matching key. */
public final class DoorSystem extends EntitySystem {

    private final EventBus events;
    private final Family players;

    public DoorSystem(World world, EventBus events) {
        super(Phase.FIXED, world.family(LockedDoor.class));
        this.events = events;
        this.players = world.family(PlayerControl.class, Actor.class);
    }

    @Override
    protected void process(int door, float delta) {
        LockedDoor d = world().get(door, LockedDoor.class);
        if (d.open) {
            return;
        }
        IntArray list = players.entities();
        for (int i = 0; i < list.size; i++) {
            int player = list.get(i);
            Actor actor = world().get(player, Actor.class);
            boolean touching = actor.hitEntityX == door || actor.hitEntityY == door;
            Keyring keys = world().get(player, Keyring.class);
            if (!touching || keys == null || !keys.has(d.key)) {
                continue;
            }
            if (!d.keepKey) {
                keys.use(d.key);
                events.publish(new KeysChanged(player));
            }
            d.open = true;
            world().remove(door, Solid.class);
            AnimationStateMachine asm = world().get(door, AnimationStateMachine.class);
            if (asm != null) {
                asm.setBool("open", true);
            }
            events.publish(new DoorOpened(door, d.key));
        }
    }
}

public record DoorOpened(int door, String key) { }
```

`Actor.hitEntityX` is set when the player's last horizontal move was stopped by that door, which is exactly "bumped
into it". Doors in [DoorSystem's wiring](JAVA_PROJECT_STRUCTURE.md#gameplaysystems-game-the-order-in-one-place) need
only the event bus; permanent unlocks (a shortcut gate that stays open) use `WorldFlags` instead (section 7).

## 5. Hidden collectibles (secrets)

Each area hides three gems. Once found, a secret stays found across plays.

```java
package com.hollowpeaks.pickup;

/** Marks a pickup as a secret with a save key ("meadow.1.gem_a"). */
public final class Secret {
    public String key = "";
}
```

The level loader asks `Progress` which secrets are already found, right after spawning the map:

```java
// in GameplayScene.enter, after LevelLoader.load(...)
IntArray secrets = world.family(Secret.class, Sprite.class).entities();
for (int i = 0; i < secrets.size; i++) {
    int e = secrets.get(i);
    if (progress.hasSecret(world.get(e, Secret.class).key)) {
        world.get(e, Sprite.class).tint.a = 0.35f;     // shown as a "ghost": already found
        world.get(e, Pickup.class).effect = "coin";      // collecting it again only gives a coin
        world.get(e, Pickup.class).value = 1;
    }
}
```

And records new finds:

```java
ctx.events().on(PickedUp.class, e -> {
    if (e.effect().equals("secret")) {
        session.foundSecret(e.id());                     // id = the Secret key; saved at the level's end
    }
});
```

For a secret, make one prefab `pickup/gem_secret` with `Pickup.effect` `"secret"`, and on each placed gem set
`Secret.key` and `Pickup.id` to the same key (`meadow.1.gem_a`) in the Inspector. Name the entity after the key too:
**World**'s filter then finds every secret of a level.

## 6. Score, combos and bonuses

### The rules as data

```json
// assets/data/scoring.json  (manifest ID data.scoring, type "json")
{
  "version": 1,
  "pickups": { "coin": 10, "gem": 500, "secret": 1000, "life": 0, "heal": 50, "powerup": 100, "key": 100 },
  "comboWindowSeconds": 2.0,
  "comboStep": 1,
  "maxComboMultiplier": 8,
  "stompChainBonus": 200,
  "bossBase": 10000,
  "bossTimeBonus": 30000,
  "bossTimeBonusLossPerSecond": 100,
  "levelTimeBonusPerSecondUnderPar": 50,
  "noDamageBonus": 5000
}
```

```java
package com.hollowpeaks.score;

import com.badlogic.gdx.utils.JsonValue;
import com.badlogic.gdx.utils.ObjectIntMap;

/** data/scoring.json as an immutable object. */
public record ScoreRules(ObjectIntMap<String> pickups, float comboWindowSeconds, int maxComboMultiplier,
        int stompChainBonus, int bossBase, int bossTimeBonus, int bossTimeBonusLossPerSecond,
        int levelTimeBonusPerSecondUnderPar, int noDamageBonus) {

    public static ScoreRules parse(JsonValue root) {
        ObjectIntMap<String> pickups = new ObjectIntMap<>();
        for (JsonValue p = root.get("pickups").child; p != null; p = p.next) {
            pickups.put(p.name, p.asInt());
        }
        return new ScoreRules(pickups,
                root.getFloat("comboWindowSeconds", 2f),
                root.getInt("maxComboMultiplier", 8),
                root.getInt("stompChainBonus", 200),
                root.getInt("bossBase", 10000),
                root.getInt("bossTimeBonus", 30000),
                root.getInt("bossTimeBonusLossPerSecond", 100),
                root.getInt("levelTimeBonusPerSecondUnderPar", 50),
                root.getInt("noDamageBonus", 5000));
    }

    public int pickup(String effect) {
        return pickups.get(effect, 0);
    }
}
```

### The score keeper

Not an `EntitySystem`: it holds no per-entity data, only reacts to events and counts time. It lives as long as the
gameplay scene.

```java
package com.hollowpeaks.score;

import com.hollowpeaks.boss.BossDefeated;
import com.hollowpeaks.combat.EnemyDefeated;
import com.hollowpeaks.combat.Stomped;
import com.hollowpeaks.level.LevelCompleted;
import com.hollowpeaks.pickup.PickedUp;
import com.hollowpeaks.pickup.PowerUp;
import com.hollowpeaks.player.PlayerControl;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Damaged;
import dev.ember2d.kit.platformer.Landed;

/**
 * The level's score: points from events, a combo multiplier that grows while defeats and pickups come within the
 * combo window, a stomp chain (consecutive stomps without landing), and end-of-level bonuses. Publishes ScoreChanged
 * and ComboChanged; never touches the UI.
 */
public final class ScoreKeeper {

    private final ScoreRules rules;
    private final EventBus events;
    private final World world;
    private int score;
    private int combo;              // 0 = no combo; the multiplier is 1 + combo, capped
    private float comboTimeLeft;
    private int stompChain;
    private boolean damaged;

    public ScoreKeeper(ScoreRules rules, World world, EventBus events) {
        this.rules = rules;
        this.world = world;
        this.events = events;
        events.on(PickedUp.class, e -> award(rules.pickup(e.effect()), true, e.player()));
        events.on(EnemyDefeated.class, e -> award(e.scoreValue(), true, World.NONE));
        events.on(Stomped.class, e -> {
            stompChain++;
            if (stompChain > 1) {
                award(rules.stompChainBonus() * (stompChain - 1), false, e.player());
            }
        });
        events.on(Landed.class, e -> {
            if (world.has(e.entity(), PlayerControl.class)) {
                stompChain = 0;                                  // the chain ends on touching the ground
            }
        });
        events.on(Damaged.class, e -> {
            if (world.has(e.target(), PlayerControl.class)) {
                damaged = true;
                breakCombo();
            }
        });
        events.on(BossDefeated.class, e -> {
            int timeBonus = Math.max(0, rules.bossTimeBonus()
                    - Math.round(e.fightSeconds() * rules.bossTimeBonusLossPerSecond()));
            award(rules.bossBase() + timeBonus, false, World.NONE);
        });
        events.on(LevelCompleted.class, e -> {
            int underPar = Math.max(0, Math.round(e.parSeconds() - e.seconds()));
            award(underPar * rules.levelTimeBonusPerSecondUnderPar(), false, World.NONE);
            if (!damaged) {
                award(rules.noDamageBonus(), false, World.NONE);
            }
        });
    }

    /** Call every frame from the scene (combo timer on game time: it stops while paused). */
    public void update(float delta) {
        if (combo > 0) {
            comboTimeLeft -= delta;
            if (comboTimeLeft <= 0f) {
                breakCombo();
            }
        }
    }

    private void award(int base, boolean feedsCombo, int player) {
        if (base <= 0) {
            return;
        }
        int multiplier = 1 + Math.min(combo, rules.maxComboMultiplier() - 1);
        if (player != World.NONE && hasDoubleScore(player)) {
            multiplier *= 2;
        }
        int gained = base * multiplier;
        score += gained;
        events.publish(new ScoreChanged(score, gained, multiplier));
        if (feedsCombo) {
            combo++;
            comboTimeLeft = rules.comboWindowSeconds();
            events.publish(new ComboChanged(combo, 1 + Math.min(combo, rules.maxComboMultiplier() - 1)));
        }
    }

    private boolean hasDoubleScore(int player) {
        PowerUp p = world.get(player, PowerUp.class);
        return p != null && "double_score".equals(p.id);
    }

    private void breakCombo() {
        if (combo > 0) {
            combo = 0;
            events.publish(new ComboChanged(0, 1));
        }
    }

    public int score() {
        return score;
    }
}

public record ScoreChanged(int score, int gained, int multiplier) { }
public record ComboChanged(int combo, int multiplier) { }
```

`LevelCompleted` carries `seconds` and `parSeconds` (the level's target time from `areas.json`), published by
`GoalSystem` ([LEVEL_AND_TERRAIN.md](LEVEL_AND_TERRAIN.md#8-goal-and-level-completion)). Enemy kill credit for score
does not depend on the killer here; if only the *player's* kills should score, check
`creditedKiller(...)` ([COLLISION_AND_COMBAT.md](COLLISION_AND_COMBAT.md#64-credit-for-kills)) inside the
`EnemyDefeated` handler.

**Why events and not a score component?** Score belongs to the level run, not to an entity. A service fed by events
keeps every source of points (pickups, enemies, bosses, bonuses) unaware of scoring, and the HUD unaware of
gameplay. Adding a source is one `events.on(...)` line here.

## 7. Saving progress

Three kinds of persistence, three places:

| What | Where | Ember2D API |
| --- | --- | --- |
| Settings (volumes, controls, language) | global settings | `ctx.saves().settings()`, `ctx.saveSettings()` |
| Progress of a play-through (unlocked areas, best scores, secrets, coins banked, bosses beaten) | a save slot | `ctx.saves().save(slot, meta, data)` / `load(slot)` |
| World state of a play-through (shortcut gates opened, NPC flags) | world flags, written into the same slot | `ctx.flags()`, `flags.save(data)` / `flags.load(data)` |

```java
package com.hollowpeaks.session;

import com.badlogic.gdx.utils.ObjectIntMap;
import com.badlogic.gdx.utils.ObjectSet;
import dev.ember2d.core.Log;
import dev.ember2d.save.LoadResult;
import dev.ember2d.save.SaveData;
import dev.ember2d.save.SaveResult;
import dev.ember2d.save.SaveStore;
import dev.ember2d.save.SlotMeta;
import dev.ember2d.save.WorldFlags;

/**
 * One play-through's progress in a save slot: unlocked levels, best scores, secrets, banked coins, defeated bosses,
 * and the world flags. Never throws: a damaged slot falls back to its backup, then to a fresh start (logged).
 */
public final class Progress {

    private static final Log LOG = Log.get("progress");

    private final SaveStore saves;
    private final WorldFlags flags;
    private final int slot;
    private final ObjectSet<String> unlockedLevels = new ObjectSet<>();
    private final ObjectIntMap<String> bestScores = new ObjectIntMap<>();
    private final ObjectSet<String> secrets = new ObjectSet<>();
    private final ObjectSet<String> bosses = new ObjectSet<>();
    private int coins;
    private float playSeconds;

    private Progress(SaveStore saves, WorldFlags flags, int slot) {
        this.saves = saves;
        this.flags = flags;
        this.slot = slot;
    }

    public static Progress load(SaveStore saves, WorldFlags flags, int slot) {
        Progress p = new Progress(saves, flags, slot);
        LoadResult r = saves.load(slot);
        if (!r.ok() && r.info() != null && r.info().backupAvailable()) {
            LOG.warn("Slot " + slot + ": " + r.info().problem() + "; using the backup");
            r = saves.loadBackup(slot);
        }
        if (r.ok()) {
            p.read(r.data());
        } else {
            p.unlockedLevels.add("meadow.1");                // a fresh start
            flags.clear();
        }
        return p;
    }

    private void read(SaveData d) {
        for (SaveData level : d.list("levels")) {
            String id = level.getString("id", "");
            unlockedLevels.add(id);
            bestScores.put(id, level.getInt("best", 0));
        }
        for (SaveData s : d.list("secrets")) {
            secrets.add(s.getString("key", ""));
        }
        for (SaveData b : d.list("bosses")) {
            bosses.add(b.getString("area", ""));
        }
        coins = d.getInt("coins", 0);
        playSeconds = d.getFloat("playSeconds", 0f);
        flags.load(d);
        if (unlockedLevels.isEmpty()) {
            unlockedLevels.add("meadow.1");
        }
    }

    /** Writes the slot. Call at the end of a level and on quitting to the menu, not every frame. */
    public SaveResult save(String summary) {
        SaveData d = new SaveData();
        for (String id : unlockedLevels) {
            d.list("levels").add(new SaveData().set("id", id).set("best", bestScores.get(id, 0)));
        }
        for (String s : secrets) {
            d.list("secrets").add(new SaveData().set("key", s));
        }
        for (String b : bosses) {
            d.list("bosses").add(new SaveData().set("area", b));
        }
        d.set("coins", coins).set("playSeconds", playSeconds);
        flags.save(d);
        SaveResult result = saves.save(slot, new SlotMeta("progress", playSeconds, summary), d);
        if (!result.ok()) {
            LOG.error("Saving slot " + slot + " failed: " + result.error());
        }
        return result;
    }

    // ---- updates from a finished level (called by GameplayScene) ----
    public void levelCompleted(String level, String nextLevel, int score, float seconds) {
        unlockedLevels.add(nextLevel);
        if (score > bestScores.get(level, 0)) {
            bestScores.put(level, score);
        }
        playSeconds += seconds;
    }

    public void addSecrets(Iterable<String> found) {
        for (String s : found) {
            secrets.add(s);
        }
    }

    public void bankCoins(int amount) {
        coins += amount;
    }

    public void markBossDefeated(String area) {
        bosses.add(area);
    }

    // ---- queries ----
    public boolean isUnlocked(String level) {
        return unlockedLevels.contains(level);
    }

    public int bestScore(String level) {
        return bestScores.get(level, 0);
    }

    public boolean hasSecret(String key) {
        return secrets.contains(key);
    }

    public boolean bossDefeated(String area) {
        return bosses.contains(area);
    }

    public int coins() {
        return coins;
    }
}
```

**Versioning.** Set `EngineConfig.saveVersion` and register migrations with `saves.addMigration(fromVersion,
migration)` when the save format changes (for example, adding "coins" in version 2), so old saves load.

**When to save:** at the end of a level (after the results), on a boss victory, and when quitting to the menu. Never
mid-level for a platformer that restarts levels; the level's run state (`GameSession`) is in memory.

## 8. The HUD stays decoupled

The HUD subscribes to events; gameplay never references it:

```java
ctx.events().on(ScoreChanged.class, e -> hud.setScore(e.score()));
ctx.events().on(ComboChanged.class, e -> hud.setCombo(e.multiplier()));
ctx.events().on(PickedUp.class, e -> { if (e.effect().equals("coin")) hud.setCoins(session.addCoin()); });
ctx.events().on(Damaged.class, e -> { if (e.target() == player) hud.setHealth(e.healthLeft()); });
ctx.events().on(Healed.class, e -> hud.setHealth(e.healthNow()));
ctx.events().on(PowerUpStarted.class, e -> hud.showPowerUp(e.id(), e.seconds()));
ctx.events().on(PowerUpEnded.class, e -> hud.hidePowerUp());
```

These lines live in `GameplayScene` (or a `HudBinder` class if they grow). The `Hud` class is in
[UI_ARCHITECTURE.md](UI_ARCHITECTURE.md#5-the-gameplay-hud).

## 9. Checklist

- [ ] Every pickup kind is one prefab; no pickup-specific Java beyond the effect branches.
- [ ] Every secret's `Secret.key` is unique across the game (search the scene files for the key).
- [ ] A pickup is collected exactly once, even when it overlaps two triggers.
- [ ] Hearts stay when health is full; healing updates the HUD.
- [ ] Power-ups expire and restore the fields they changed (speed back to normal).
- [ ] Keys open the matching door and are consumed; doors stay open.
- [ ] Found secrets show as ghosts next time and are saved.
- [ ] The combo grows within its window, breaks on damage or timeout, and multiplies points.
- [ ] Stomping three enemies without landing gives the chain bonus.
- [ ] Progress survives quitting and a damaged save (backup) as the tests show.
