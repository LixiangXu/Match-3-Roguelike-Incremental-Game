# Phase 6c walkthrough: expeditions and idle rewards

Your AI can now farm on its own. Pick a region in the hub's new **Expeditions** tab and press **Start**. Every 20 seconds the AI plays one floor there with your AI script and upgrades, and pays that region's material. It keeps going while you play your own runs, and it keeps earning while the game is closed. **Watch** plays one trip on the real board instead, so you can see how your script handles that region's boss.

This phase also made two changes you asked for along the way: the board is now **12×12**, and the screen's design size grew from 720×1280 to **900×1600** to fit it.

## 1. The six regions

| Region | Boss | Trip | Elite adds | Material |
|---|---|---|---|---|
| Glacier | Frost Wyrm | floors 1–6 | Petrify | Frost Shard |
| Bamboo Grove | Slime King | floors 4–9 | Lock | Jade Sap |
| Clockwork Ruins | Clockwork Tyrant | floors 7–12 | Quake | Gear Core |
| Volcano | Ashen Roc | floors 13–18 | Armour | Ember Gem |
| Reef | Mirror Serpent | floors 16–21 | Drain | Pearl |
| Sky Temple | Storm Herald | floors 22–27 | Fog | Thunder Feather |

A **trip** is 6 floors that end on the floor where that boss lives in a normal run, so later regions are harder. The region boss appears on the first boss floor of the trip, and its **Elite** (one extra ability, 30% more HP) on the last. Each won floor pays 1 material, a boss pays 3 and the Elite 6. A region **opens** once you've beaten its boss in one of your own runs.

Each region has its own pixel-art background, drawn by `tools/art/make_region_backgrounds.py`: an aurora over icy peaks, a misty bamboo grove with fireflies, giant gears and broken pillars, a lava-streaked volcano, a coral reef, and floating temple islands. The background shows on the region's card and behind the board when you Watch. To change one, edit its function in the script and run `python3 tools/art/make_region_backgrounds.py`.

## 2. Making a region in the Inspector

Regions are Resources, like levels and bosses. `content/expeditions/glacier.tres` is an **ExpeditionRegionData** (`data/expedition_region_data.gd`). Click it in the FileSystem dock and the Inspector shows:

- **Background**: drag a PNG from `assets/regions/` here.
- **Boss**: drag a boss `.tres` from `content/bosses/`. **Home Floor** is where that boss is fought in a normal run (3, 6, 9…).
- **Elite Abilities**: drag ability `.tres` files from `content/boss_abilities/`.
- **Trip**: the number of floors, the material's id and name, and the rewards.

To add a seventh region: right-click `content/expeditions/` → **New Resource…** → ExpeditionRegionData, fill it in, then add its path to `REGION_PATHS` in `autoload/expedition_manager.gd`.

### How a trip gets its bosses

The game picks levels with `LevelGenerator.for_depth(config, depth)`. Every 3rd floor takes the next entry of `config.bosses`. A region doesn't need its own generator: `trip_config()` copies the game's RunConfig and replaces the boss list, so every boss floor of the trip is the region boss and the last one is the Elite. In Python terms it's `dataclasses.replace(config, bosses=[boss, boss, …, elite])`. The level list stays shared and nothing else changes.

## 3. The new autoload: ExpeditionManager

**Project → Project Settings → Globals** (the Autoload list) now has `ExpeditionManager` after `MetaProgression`. An autoload is a Node that Godot creates once at startup and keeps across scene changes, like a module-level singleton in Python. That's why an expedition keeps running when you go from the hub into a run.

Its `_process(delta)` runs every frame. It adds up the time, and every 20 seconds it calls `play_floor()`:

```
result = sim.play_next(run)        # one floor, no animation
pay region.reward_for(level, won)
if the trip is over: measure it, start a new one
save
```

`RunSimulator` used to play a whole run in one call. It now has three steps, `begin(run)`, `play_next(run)` and `finished(run)`, so it can play one floor at a time without the game freezing. It's like turning a function into a generator (`yield` per floor), and `play_run()` is now just a loop over those steps.

## 4. Offline rewards without cheating the clock

The game never simulates the hours you're away. `core/expedition/idle_rewards.gd` (IdleRewards, plain static functions) does three small things:

- **Rate** = materials ÷ time, over the region's last 5 measured trips. A floor always counts as 20 s, even when Test Mode's `floor_secs=2` speeds things up.
- **Time away** = now − `max_seen_unix`, the latest clock time the game has ever seen. It's never negative and is capped at 12 hours. Because `max_seen_unix` only ever goes up, setting your clock back pays nothing, and setting it forward pays at most 12 hours once.
- **Pay** = rate × hours, rounded down.

The first time you start a region, 3 trips are simulated at once to estimate its rate. They pay nothing, so offline time is never priced at 0. When you come back, the hub shows a **Welcome back** dialog (an `AcceptDialog`, Godot's OK-button popup).

The save file has two new parts: `"inventory": {"materials": …}` and `"idle": {"expedition", "trips", "max_seen_unix"}`. Old saves load with no expedition.

## 5. Watch

**Watch** sets `ExpeditionManager.watching` and switches to the board scene. When `Game.start_run()` finds a region there, it starts that region's trip config at the trip's first floor, puts the region's background on a `CanvasLayer` with `layer = -10` (drawn behind everything, like a lower z-index), and turns Auto on. Each finished floor pays its material. A loss or the last floor ends the trip with a summary and **Back to Hub**, and the trip counts as a measured trip. The background expedition waits while you watch. If you leave the board early, `Game._exit_tree()` resumes it.

## 6. 12×12 boards and the bigger screen

- `LevelData` now defaults to 12×12 (the range goes up to 16), and the levels and bosses no longer set their own size.
- **Project Settings → Display → Window → Viewport Width/Height** is now 900×1600. With the `canvas_items` stretch mode this is the design size. Everything is laid out in these units and then scaled to the window, so the board gets room while text and buttons keep their pixel size.
- **Board → Max Board Size** is now 864×864, so cells are 72 px.

The bigger board changes balance a lot: early floors are much easier, and energy fills fast. One side effect needed a fix now. Against the Mirror Serpent, the AI could keep winning back moves with Time Stop while the Serpent kept healing, so a simulated floor never ended. The simulator now calls a floor lost after 300 swaps (`RunSimulator.MAX_SWAPS`). The real tuning is left for the final balance pass.

## 7. Try it

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- tab=exp regions=1 exped=glacier away=3
```
This opens the Expeditions tab after a pretend 3 hours away, with every region open.

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- watch=volcano regions=1 delay=0.4
```
This plays a Volcano trip on the board in front of the lava background.

Faster background floors: add `floor_secs=2`.
