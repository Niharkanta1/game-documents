# Audio Architecture

Sounds for the player, enemies, bosses, hazards and UI; ambience and music per area; variations and volume groups.
The design rule matches the HUD's: **gameplay publishes events, one audio class turns events into sounds**. No
gameplay system ever calls `audio.play`.

## 1. What Ember2D's `Audio` gives you

`ctx.audio()` [Ember2D, `ember.audio.Audio`], by asset ID:

| Call | Use |
| --- | --- |
| `play(id)`, `play(id, volume, pitch, pan)` | one-shot sounds |
| `playVaried(id, variation)` | random pitch and volume within ±variation, for sounds that repeat (steps, coins) |
| `playAt(id, worldX, worldY)` | panned by position relative to the camera; skipped when more than one view away |
| `loop(id, volume)` → handle; `setLoopVolume(handle, v)`; `stopLoop(handle)` | ambience, machinery, a burning torch |
| `setLimit(id, n)` (or `"maxInstances"` in the manifest) | at most n instances; a new one stops the oldest |
| `playMusic(id, fadeSeconds[, loop])`, `stopMusic(fade)`, `pauseMusic()`, `resumeMusic()`, `currentMusic()` | music with crossfades |
| `setVolume(AudioCategory.MASTER / MUSIC / SFX, v)`, `volume(category)` | volume groups, saved by `ctx.saveSettings()` |

Facts that shape the design:

- Volumes multiply: master x category x the call's volume.
- **Pausing the game does not touch audio.** The pause menu pauses music explicitly; ambience loops keep playing
  unless you lower them.
- Fades run on real time, so they finish while the game is paused.
- Everything pauses while the app is suspended (Android background).
- Sound and music files are manifest entries of type `sound` and `music`; sounds are loaded in memory, music streams.

### In the editor: import and check the files

1. Drop the `sfx` and `music` folders onto the editor and accept **Update the manifest**: `sfx/jump.wav` becomes
   `sfx.jump` (type `sound`), `music/meadow.ogg` becomes `music.meadow` (type `music`).
2. **View › Audio** opens the **Audio** panel: every sound and music asset with its length, format and size.
   Double-click to play; set **Master**, **Music** and **Sfx** to hear the mix as the game would play it.
3. Fix what it flags before the files spread through the game:
   - errors: a missing file, a format other than WAV, OGG or MP3, a WAV that is not 8- or 16-bit PCM;
   - a warning for a sound effect bigger than about 1 MB decoded: Android's SoundPool may not play it. Make it music
     or shorten it.
4. **Crossfade test:** **From** `music.meadow`, **To** `music.boss`, 1.5 s: the same fade as
   `audio.playMusic(id, 1.5f)`. Pick the fade times in section 5 by ear here.
5. **Used by** lists the scene files, data files (`sounds.json`, `areas.json`) and code lines that name the selected
   ID. A sound with no use is shown in grey: a candidate to delete.

The Audio panel writes nothing. `maxInstances` (section 8) is set in `manifest.json` in your IDE; the panel shows it.

## 2. Sounds as data

Game events map to sound IDs in a data file, so sound design changes without code:

```json
// assets/data/sounds.json  (manifest ID data.sounds, type "json")
{
  "version": 1,
  "sounds": {
    "player.jump":        { "ids": ["sfx.jump"], "variation": 0.06 },
    "player.double_jump": { "ids": ["sfx.double_jump"] },
    "player.land":        { "ids": ["sfx.land_1", "sfx.land_2"], "variation": 0.08 },
    "player.step":        { "ids": ["sfx.step_1", "sfx.step_2", "sfx.step_3", "sfx.step_4"], "variation": 0.1, "volume": 0.5 },
    "player.dash":        { "ids": ["sfx.dash"], "variation": 0.05 },
    "player.attack":      { "ids": ["sfx.swing_1", "sfx.swing_2"], "variation": 0.05 },
    "player.hurt":        { "ids": ["sfx.player_hurt"] },
    "player.die":         { "ids": ["sfx.player_die"] },
    "enemy.hurt":         { "ids": ["sfx.enemy_hit_1", "sfx.enemy_hit_2"], "variation": 0.08, "positional": true },
    "enemy.defeated":     { "ids": ["sfx.enemy_pop"], "variation": 0.05, "positional": true },
    "enemy.shot":         { "ids": ["sfx.bow"], "positional": true },
    "enemy.jump":         { "ids": ["sfx.boing"], "variation": 0.1, "positional": true },
    "stomp":              { "ids": ["sfx.stomp"], "variation": 0.05 },
    "explosion":          { "ids": ["sfx.explosion"], "positional": true },
    "pickup.coin":        { "ids": ["sfx.coin"], "variation": 0.04 },
    "pickup.gem":         { "ids": ["sfx.gem"] },
    "pickup.heal":        { "ids": ["sfx.heal"] },
    "pickup.powerup":     { "ids": ["sfx.powerup"] },
    "pickup.key":         { "ids": ["sfx.key"] },
    "pickup.secret":      { "ids": ["sfx.secret"] },
    "checkpoint":         { "ids": ["sfx.checkpoint"] },
    "door.open":          { "ids": ["sfx.door"], "positional": true },
    "hazard.on":          { "ids": ["sfx.fire_jet"], "positional": true, "volume": 0.7 },
    "hazard.crumble":     { "ids": ["sfx.crumble"], "positional": true },
    "hazard.rock":        { "ids": ["sfx.rock_smash"], "positional": true },
    "projectile.wall":    { "ids": ["sfx.thunk"], "variation": 0.1, "positional": true },
    "boss.phase":         { "ids": ["sfx.boss_roar"] },
    "boss.defeated":      { "ids": ["sfx.boss_defeated"] },
    "level.complete":     { "ids": ["sfx.goal"] },
    "ui.move":            { "ids": ["sfx.ui_move"], "volume": 0.6 },
    "ui.select":          { "ids": ["sfx.ui_select"] }
  }
}
```

- **`ids`**: one or more variants; one is picked at random each time (no immediate repeat).
- **`variation`**: pitch and volume jitter through `playVaried`.
- **`positional`**: played with `playAt` at the event's position (needs an event with coordinates).
- **`volume`**: a base volume for that cue.

### The sound bank

```java
package com.hollowpeaks.audio;

import com.badlogic.gdx.math.MathUtils;
import com.badlogic.gdx.utils.JsonValue;
import com.badlogic.gdx.utils.ObjectMap;
import dev.ember2d.audio.Audio;
import dev.ember2d.core.Log;

/** Cues from data/sounds.json: each cue picks a variant, applies variation and volume, optionally positional. */
public final class SoundBank {

    private static final Log LOG = Log.get("audio");

    record Cue(String[] ids, float variation, float volume, boolean positional) {
    }

    private final Audio audio;
    private final ObjectMap<String, Cue> cues = new ObjectMap<>();
    private final ObjectMap<String, Integer> lastVariant = new ObjectMap<>();

    public SoundBank(Audio audio, JsonValue root) {
        this.audio = audio;
        for (JsonValue c = root.get("sounds").child; c != null; c = c.next) {
            cues.put(c.name, new Cue(c.get("ids").asStringArray(), c.getFloat("variation", 0f),
                    c.getFloat("volume", 1f), c.getBoolean("positional", false)));
        }
    }

    /** Plays a cue centred (UI, player sounds). */
    public void play(String cue) {
        Cue c = cue(cue);
        if (c == null) {
            return;
        }
        String id = pick(cue, c);
        if (c.variation() > 0f) {
            audio.playVaried(id, c.variation());          // varied pitch and volume; base volume via the category
        } else {
            audio.play(id, c.volume(), 1f, 0f);
        }
    }

    /** Plays a cue at a world position (panned, silent far away) when positional, centred otherwise. */
    public void playAt(String cue, float x, float y) {
        Cue c = cue(cue);
        if (c == null) {
            return;
        }
        if (c.positional()) {
            audio.playAt(pick(cue, c), x, y);
        } else {
            play(cue);
        }
    }

    private Cue cue(String name) {
        Cue c = cues.get(name);
        if (c == null) {
            LOG.warn("no sound cue \"" + name + "\" in data/sounds.json");
            cues.put(name, new Cue(new String[0], 0f, 0f, false));   // warn once
            return null;
        }
        return c.ids().length == 0 ? null : c;
    }

    /** A random variant, never the same as last time when there are several. */
    private String pick(String name, Cue c) {
        if (c.ids().length == 1) {
            return c.ids()[0];
        }
        int last = lastVariant.get(name, -1);
        int i = MathUtils.random(c.ids().length - 2);
        if (i >= last) {
            i++;
        }
        lastVariant.put(name, i);
        return c.ids()[i];
    }
}
```

`playVaried` and `playAt` do not take a base volume. For cues whose base volume matters (quiet footsteps), keep the
volume in the sound file itself, or use `play(id, volume, pitch, pan)` with your own jitter:
`audio.play(id, c.volume() * MathUtils.random(0.9f, 1f), MathUtils.random(0.95f, 1.05f), 0f)`.

## 3. `GameAudio`: events to sounds

```java
package com.hollowpeaks.audio;

import com.badlogic.gdx.utils.JsonValue;
import com.hollowpeaks.boss.BossDefeated;
import com.hollowpeaks.boss.BossPhaseChanged;
import com.hollowpeaks.boss.BossStarted;
import com.hollowpeaks.combat.EnemyDefeated;
import com.hollowpeaks.combat.ProjectileHitWall;
import com.hollowpeaks.combat.Stomped;
import com.hollowpeaks.enemy.behaviour.EnemyJumped;
import com.hollowpeaks.enemy.behaviour.EnemyShot;
import com.hollowpeaks.enemy.behaviour.Exploded;
import com.hollowpeaks.hazard.HazardToggled;
import com.hollowpeaks.hazard.PlatformCrumbling;
import com.hollowpeaks.hazard.RockShattered;
import com.hollowpeaks.level.CheckpointReached;
import com.hollowpeaks.level.DoorOpened;
import com.hollowpeaks.level.LevelCompleted;
import com.hollowpeaks.pickup.PickedUp;
import com.hollowpeaks.player.PlayerAttacked;
import com.hollowpeaks.player.PlayerControl;
import com.hollowpeaks.player.PlayerStateChanged;
import com.hollowpeaks.session.Areas;
import dev.ember2d.animation.AnimationEvent;
import dev.ember2d.app.EngineContext;
import dev.ember2d.audio.Audio;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;
import dev.ember2d.event.EventBus;
import dev.ember2d.kit.common.Damaged;
import dev.ember2d.kit.platformer.JumpKind;
import dev.ember2d.kit.platformer.Jumped;
import dev.ember2d.kit.platformer.Landed;
import dev.ember2d.kit.platformer.Dashed;

/**
 * Every sound of a gameplay scene, from events. Starts the area's music and ambience; dispose() stops the loops it
 * started (music is left to the next scene, which crossfades it).
 */
public final class GameAudio {

    private final Audio audio;
    private final SoundBank sounds;
    private final World world;
    private long ambience = -1;

    public GameAudio(EngineContext ctx, World world, Areas.Area area) {
        this.audio = ctx.audio();
        this.world = world;
        this.sounds = new SoundBank(audio, ctx.assets().get("data.sounds", JsonValue.class));
        audio.playMusic(area.music(), 1f);
        if (!area.ambience().isEmpty()) {
            ambience = audio.loop(area.ambience(), 0.5f);
        }
        subscribe(ctx.events());
    }

    private void subscribe(EventBus events) {
        // player
        events.on(Jumped.class, e -> {
            if (isPlayer(e.entity())) {
                sounds.play(e.kind() == JumpKind.AIR ? "player.double_jump" : "player.jump");
            }
        });
        events.on(Landed.class, e -> {
            if (isPlayer(e.entity())) {
                sounds.play("player.land");
            }
        });
        events.on(Dashed.class, e -> sounds.play("player.dash"));
        events.on(PlayerAttacked.class, e -> sounds.play("player.attack"));
        events.on(PlayerStateChanged.class, e -> {
            switch (e.to()) {
                case HIT -> sounds.play("player.hurt");
                case DIE -> {
                    sounds.play("player.die");
                    audio.stopMusic(0.5f);
                }
                default -> { }
            }
        });
        events.on(AnimationEvent.class, e -> {
            if (e.name().equals("step") && isPlayer(e.entity())) {
                sounds.play("player.step");
            }
        });
        // combat
        events.on(Stomped.class, e -> sounds.play("stomp"));
        events.on(Damaged.class, e -> {
            if (!isPlayer(e.target())) {
                Transform t = world.get(e.target(), Transform.class);
                if (t != null) {
                    sounds.playAt("enemy.hurt", t.position.x, t.position.y);
                }
            }
        });
        events.on(EnemyDefeated.class, e -> sounds.playAt("enemy.defeated", e.x(), e.y()));
        events.on(EnemyShot.class, e -> sounds.playAt("enemy.shot", e.x(), e.y()));
        events.on(EnemyJumped.class, e -> at("enemy.jump", e.enemy()));
        events.on(Exploded.class, e -> sounds.playAt("explosion", e.x(), e.y()));
        events.on(ProjectileHitWall.class, e -> sounds.playAt("projectile.wall", e.x(), e.y()));
        // pickups and level
        events.on(PickedUp.class, e -> sounds.play("pickup." + e.effect()));
        events.on(CheckpointReached.class, e -> sounds.play("checkpoint"));
        events.on(DoorOpened.class, e -> at("door.open", e.door()));
        events.on(LevelCompleted.class, e -> {
            audio.stopMusic(0.5f);
            sounds.play("level.complete");
        });
        // hazards
        events.on(HazardToggled.class, e -> {
            if (e.on()) {
                sounds.playAt("hazard.on", e.x(), e.y());
            }
        });
        events.on(PlatformCrumbling.class, e -> sounds.playAt("hazard.crumble", e.x(), e.y()));
        events.on(RockShattered.class, e -> sounds.playAt("hazard.rock", e.x(), e.y()));
        // bosses
        events.on(BossStarted.class, e -> audio.playMusic("music.boss", 0.5f));
        events.on(BossPhaseChanged.class, e -> sounds.play("boss.phase"));
        events.on(BossDefeated.class, e -> {
            audio.stopMusic(1f);
            sounds.play("boss.defeated");
        });
    }

    private boolean isPlayer(int entity) {
        return world.has(entity, PlayerControl.class);
    }

    private void at(String cue, int entity) {
        Transform t = world.get(entity, Transform.class);
        if (t != null) {
            sounds.playAt(cue, t.position.x, t.position.y);
        }
    }

    /** Lowers the ambience under the pause menu (the game's pause does not touch audio). */
    public void setPaused(boolean paused) {
        if (ambience != -1) {
            audio.setLoopVolume(ambience, paused ? 0.15f : 0.5f);
        }
    }

    public void dispose() {
        if (ambience != -1) {
            audio.stopLoop(ambience);
            ambience = -1;
        }
    }
}
```

`GameplayScene` calls `audio.setPaused(true/false)` in `openPause()` and `resume()`, next to `pauseMusic` and
`resumeMusic`.

`Damaged` for an enemy that also dies plays the hurt sound and then the defeat sound in the same step; that layering
usually sounds right. If not, skip the hurt cue when `e.healthLeft() == 0`.

## 4. Ambience and loops

- **Area ambience** (wind, cave drips, lava rumble): one loop per scene, started by `GameAudio`, from `areas.json`.
- **Local loops** (a waterfall, a machine, a torch): do **not** start a loop for every one in the level. A small
  system keeps loops only for sources near the camera:

```java
package com.hollowpeaks.audio;

/** A looping sound at this entity's position, audible within `range` of the camera centre. */
public final class AmbientSound {
    public String sound = "";
    public float range = 10f;
    public float volume = 0.6f;
    /** Runtime: the loop handle, -1 when not playing. */
    public long handle = -1;
}
```

```java
package com.hollowpeaks.audio;

import dev.ember2d.audio.Audio;
import dev.ember2d.camera.CameraRig;
import dev.ember2d.core.Phase;
import dev.ember2d.ecs.EntitySystem;
import dev.ember2d.ecs.Transform;
import dev.ember2d.ecs.World;

/** Starts, fades and stops AmbientSound loops by distance to the camera; few loops play at once. */
public final class AmbientSoundSystem extends EntitySystem {

    private final Audio audio;
    private final CameraRig camera;

    public AmbientSoundSystem(World world, Audio audio, CameraRig camera) {
        super(Phase.LATE, world.family(AmbientSound.class, Transform.class));
        this.audio = audio;
        this.camera = camera;
    }

    @Override
    protected void process(int e, float delta) {
        AmbientSound s = world().get(e, AmbientSound.class);
        Transform t = world().get(e, Transform.class);
        float dx = t.position.x - camera.position.x;
        float dy = t.position.y - camera.position.y;
        float distance = (float) Math.sqrt(dx * dx + dy * dy);
        float volume = distance >= s.range ? 0f : s.volume * (1f - distance / s.range);
        if (volume > 0f && s.handle == -1) {
            s.handle = audio.loop(s.sound, volume);
        } else if (volume == 0f && s.handle != -1) {
            audio.stopLoop(s.handle);
            s.handle = -1;
        } else if (s.handle != -1) {
            audio.setLoopVolume(s.handle, volume);
        }
    }
}
```

Stop every remaining handle when the scene exits (iterate the family in `GameAudio.dispose`, or give the system a
`stopAll()` the scene calls). `CameraRig.position` [Ember2D] is the camera's centre in world units.

## 5. Music

| Moment | Call |
| --- | --- |
| Menu | `audio.playMusic("music.title", 0.5f)` in `MainMenuScene.enter` |
| Entering a level | `playMusic(area.music(), 1f)`: crossfades from whatever plays (levels leave Scene Settings › Music empty, so the scene file starts nothing) |
| Boss fight starts | `playMusic("music.boss", 0.5f)` |
| Boss defeated, level complete | `stopMusic(0.5f..1f)`, then a jingle sound, then `playMusic("music.victory", 0.5f)` |
| Pause | `pauseMusic()` / `resumeMusic()` |
| Death | `stopMusic(0.5f)`; on respawn, `playMusic(area.music(), 0.5f)` |

Calling `playMusic` with the music already playing restarts nothing harmful (it crossfades to the same track); to
keep the position across a retry, check `audio.currentMusic()` first.

## 6. UI sounds

`MenuList.add` returns the `TextButton` [libGDX] it created, so a click sound is a listener:

```java
TextButton play = menu.add("Play", this::play);
play.addListener(new com.badlogic.gdx.scenes.scene2d.utils.ChangeListener() {
    @Override
    public void changed(ChangeEvent event, com.badlogic.gdx.scenes.scene2d.Actor actor) {
        sounds.play("ui.select");
    }
});
```

Write a helper `Menus.withSounds(menu, sounds)` that adds the listener to every button, and play `"ui.move"` when the
focused index changes (check `menu.focused()` in the scene's `update` and compare with the last value).

## 7. Volume groups and settings

Three categories: `MASTER`, `MUSIC`, `SFX` [Ember2D `AudioCategory`]. The settings screen changes them with
`audio.setVolume(...)` and `ctx.saveSettings()` persists them; the engine restores them at startup
([SCREEN_MANAGEMENT.md](SCREEN_MANAGEMENT.md#settings-pushed)). Everything that is not music is `SFX` (UI, ambience,
effects); if you want a separate ambience slider, scale ambience loops by a game setting stored in
`ctx.saves().settings()` (`getFloat("ambience", 1f)`).

## 8. Pooling and limits

- Sounds are loaded once by the asset manager and played as instances; there is nothing to pool yourself.
- Limit noisy sounds in the manifest: `{"id": "sfx.coin", ..., "maxInstances": 3}` (or `audio.setLimit`). A magnet
  pulling 30 coins then plays at most three overlapping coin sounds.
- `playAt` skips sounds far outside the view, so off-screen enemies do not fill the mix.

## 9. Resource lifecycle

- Sounds and music belong to asset groups: global for shared sounds, the area's group for its music and ambience.
- Stop loops you started (`dispose()` in the scene's `exit`); music continues into the next scene, which crossfades.
- Never dispose `Sound` or `Music` objects yourself; the asset manager owns them.

## 10. Checklist

- [ ] No gameplay system calls `ctx.audio()`; all sounds come from `GameAudio`.
- [ ] Every cue used in code exists in `sounds.json` (the log warns once otherwise).
- [ ] Footsteps, jumps and coins vary; the same variant never plays twice in a row.
- [ ] Off-screen enemies and hazards are silent; nearby ones pan left and right.
- [ ] Music crossfades between menu, level, boss and victory; the pause menu pauses it and lowers ambience.
- [ ] No ambience loop keeps playing after leaving a level.
- [ ] The Audio panel shows no errors or warnings, and every sound is used by something.
