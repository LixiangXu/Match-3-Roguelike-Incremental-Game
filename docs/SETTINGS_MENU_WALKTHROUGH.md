# Pause and settings menu: walkthrough

Press **Esc** during a run and the game pauses under a panel of settings. In
the hub, Esc opens the same panel titled "Settings" (without End run).

| Setting | What it does | Default |
|---|---|---|
| Volume | Everything (the Master audio bus) | 100% |
| Sound effects | Only the sound effects (the SFX bus) | 100% |
| Music (no music yet) | The Music bus, kept for when there is background music | 70% |
| Particle size | Size of every pixel-particle burst, 25%–200% | 100% |
| Particle amount | How many particles, 0%–200% (0 = none) | 100% |
| Screen shake | The board shakes on big blasts and boss hits | On |
| Visual effects | Size of the skill / mega / Spirit / boss effects, 0%–200% (0 = off, jelly tiles too) | 100% |
| Early finish | A floor ends the moment its goal is met, mid-chain | Off |

Buttons: **Resume** (or Esc), **Reset settings**, **End run** (runs only),
**Quit game**.

## 1. The files

| File | What it is |
|---|---|
| `autoload/settings.gd` | `Settings` autoload: the values, saving, putting them into effect |
| `ui/menu/pause_menu.gd` | `PauseMenu`: the panel, built in code |
| `scenes/main/game.gd` | Esc in a run; `can_end_run`, `end_run_text`, `end_run_now`, `leave_run` |
| `scenes/hub/hub.gd` | Esc in the hub |
| `scenes/board/board_controller.gd` | `stop_early`: the Early finish hook in the cascade loop |
| `tests/pause_menu_test.tscn` | The test (25 checks) |

## 2. Settings: an autoload, saved with the player's profile

`Settings` is registered in **Project → Project Settings → Globals →
Autoload** like the others. It sits right **after MetaProgression**, because
it reads the profile that MetaProgression loads. (Autoloads are created top
to bottom, and each one's `_ready` runs as it is added, so a later one can
use an earlier one.) Python analogy: a module-level singleton holding a
`dict`.

The settings are part of the player's profile: `MetaState.settings`, written
to the save file (`user://save.json`) in its own section next to `meta`,
`stats` and the rest:

```json
"settings": { "master_volume": 1.0, "sfx_volume": 0.5, "early_finish": true, ... }
```

So they come back on every launch, a new game starts with them, and each
Test Mode save slot (`save=shots` → `save_shots.json`) and each test has its
own. (Where is `user://`? On a Mac:
`~/Library/Application Support/Godot/app_userdata/<project name>/`.)

Every change goes through one function, and **saves automatically**:

```gdscript
Settings.set_value("early_finish", true)        # applies, saves to the profile now
Settings.set_value("sfx_volume", 0.5, true)     # a slider being dragged: saves once it rests
```

A slider fires `value_changed` many times a second while you drag, so it
asks to save *soon*: a one-shot `Timer` restarts on every change and saves
0.25 s after the last one. (The Python analogy is a debounce.) Closing the
menu, End run, Quit and closing the window call `Settings.flush()`, which
saves at once if a slider save is still waiting.

`load_settings()` runs at startup and whenever `MetaProgression.reload()`
reads the profile again. It checks every value (types, ranges), so a
hand-edited or old save can't break anything. An earlier version kept
settings in `user://settings.cfg`; a profile with no settings yet reads that
file once, so nothing set there is lost.

`apply()` pushes all values into the game. That is the only place that knows
where each setting acts.

## 3. Audio buses (the volume sliders)

Godot mixes sound through **audio buses**, like channels on a mixing desk.
Open the **Audio** tab at the bottom of the editor to see them. There was
only *Master*; `Sfx._ready()` adds **SFX** and **Music** at
startup, both feeding Master. Every `AudioStreamPlayer` in `Sfx` now has
`bus = "SFX"`. Later, a music player only needs `bus = "Music"` and its
slider works.

A slider gives 0–1. Buses want decibels, so `linear_to_db(0.5)` ≈ −6 dB
(half as loud). At 0 the bus is muted (`set_bus_mute`), because 0 linear
would be −∞ dB.

## 4. Particles, shake and effects

* `ParticleBurst` got two **static vars**, `size_scale` and `amount_scale`
  (class-level attributes in Python terms). `spawn()` multiplies by them, so
  every burst in the game follows the sliders without other changes. At
  amount 0, `spawn()` returns `null` and draws nothing.
* `BoardView._shake()` returns at once when Screen shake is off.
* Visual effects works the same way: `Vfx.size_scale` multiplies the size
  of every ring, orb, ray, bolt and title (titles are kept between 50% and
  150% so they stay readable). At 0% it sets the existing switches
  `Vfx.enabled` and `TileView.jelly_enabled` off. Test Mode's `vfx=0` still
  wins. An older settings file that saved it as on/off loads as 100% / 0%.

## 5. Pausing: `get_tree().paused` and process mode

`get_tree().paused = true` freezes every node whose **Process Mode**
(Inspector → Node → Process → Mode) is *Inherit* or *Pausable*: `_process`,
input, tweens and animations stop. Nodes set to **Always** keep running. The
menu, `Settings` and `Sfx` are *Always*, so the menu works and you can hear
the volume while you drag.

One gotcha fixed on the way: `get_tree().create_timer(t)` makes timers that
keep running while paused unless you pass `false` as the second argument
(`process_always`). The board's and the Auto player's timers now pass
`false`, so Auto doesn't keep moving under the menu.

The menu is a `CanvasLayer` at layer 100, above every other layer, including
the score / gold pop-ups and flying coins (`RewardFx`, layer 50). Those
freeze mid-flight while paused, so a lower menu showed them on top of it.
A full-screen `ColorRect` with `MOUSE_FILTER_STOP` dims the game and blocks
clicks, and a `CenterContainer` keeps the panel in the middle.

Esc is the built-in input action `ui_cancel`, already mapped to Escape in
**Project Settings → Input Map** (tick *Show Built-in Actions*). In a run,
Esc first cancels skill targeting if you are picking a target; otherwise it
opens the menu. In the menu, Esc resumes.

## 6. End run and Quit game

The game had no in-progress-run save, so leaving mid-run used to lose the
run. Now:

* **End run** (with a confirm dialog) calls `Game.end_run_now()`. It is the
  same path as losing a floor: this floor's score is added, the run is
  recorded, Skill Points, milestones and records are saved
  (`MetaProgression.run_ended`). Materials, boss drops and Spirit pieces
  were already saved when they dropped, so nothing collected is lost. On a
  watched expedition it ends the trip (`ExpeditionManager.end_watch()`),
  keeping what it gathered. Then `leave_run()` returns to the hub.
* **Quit game** does the same if a run is going, saves, tells the
  ExpeditionManager the time (so offline rewards count from now), and quits.

## 7. Early finish

Normally a swap plays out its whole chain, every wave scored. With Early
finish on, the board asks Game after every wave:

```gdscript
# BoardController._resolve_cascades
if stop_early.is_valid() and stop_early.call():
    break   # the goal is met: stop the chain here

# Game._ready
board.stop_early = func() -> bool:
    return Settings.early_finish() and session != null and session.is_goal_met()
```

`stop_early` is a `Callable`, a function stored in a variable (like passing
a function as an argument in Python). The board still knows nothing about
scores: it just asks. Once the goal is met the floor is won at once, so the
board's leftover matches don't matter. The rest of the chain isn't scored,
which saves time but can mean less overkill gold, so it's off by default.

## 8. Test Mode

| Switch | Example | Effect |
|---|---|---|
| `early` | `early=1` | Early finish on for this session |
| `menu` | `menu=1` | Open the menu at launch (run, or hub with `hub=1`) |

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- menu=1 early=1 auto=script delay=0.6
```

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tests/pause_menu_test.tscn
```

## 9. Try it

1. Start a run, press **Esc**. The board, timers and Auto stop.
2. Drag **Sound effects**: a match sound plays at the new level.
3. Set **Particle amount** to 200% and **size** to 50%, resume, and make a
   match: more, smaller pixels.
4. Turn on **Early finish** and play a score floor: it ends on the wave
   that passes the target.
5. Esc → **End run** → confirm. You're in the hub with the run counted in
   Records and its Skill Points added.
6. Quit and relaunch: the settings are still there.
