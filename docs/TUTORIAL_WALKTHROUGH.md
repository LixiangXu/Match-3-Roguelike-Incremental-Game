# Unlocks, tutorial and run news: walkthrough

A new player starts with only **Start Run**. The rest of the game opens a
piece at a time, and a tutorial explains each piece when it opens. After
every run, a "New!" list says what the run achieved.

## 1. What opens when

| Feature | Opens when | What appears |
|---|---|---|
| Upgrades and Records | the first run ends | the Upgrades and Records tabs |
| Constellations | 3 upgrades bought in one coloured branch | the Constellations tab |
| Expeditions | 2 bosses defeated (all runs together) | the Expeditions tab ("Clear it by hand" on each open region) |
| AI Script | an expedition region cleared by hand | the AI Script tab, Start and Watch on cards, Auto in runs |
| The Forge | the first material | the Forge tab, a region's weapons row |
| Spirit puzzles | the first Spirit shard | the Spirits tab |
| Farming presets | AI Script, Forge and Spirits all open | Builds…, Saved scripts…, "Farm with" and Sets… on cards |

Under the Skill Points, the hub always names the next one, e.g. "Next to
unlock: Expeditions (Defeat 2 bosses)". Once open, a feature stays open: a
respec doesn't close Constellations, and spending your materials doesn't
close the Forge.

**Existing saves:** a profile from before this change opens everything it
has already earned, with those lessons marked as seen. Nobody loses a tab,
and nobody gets a tutorial for things they already use.

## 2. The files

| File | What it is |
|---|---|
| `core/meta/unlocks.gd` | `Unlocks`: what's open, the lessons seen, the rules (`earned()`), the names and "how to open" texts |
| `core/meta/run_news.gd` | `RunNews`: compares the profile before and after a run → "New record…", "Milestone…", "Unlocked…" |
| `ui/components/tutorial.gd` | `Tutorial`: the lesson overlay, plus `toast()` |
| `scenes/hub/hub_lessons.gd` | The hub's lessons, one per feature |
| `scenes/main/run_lessons.gd` | The run's lessons: the board, the shop, the first boss |
| `tests/test_unlocks.gd` | Rules and run news (headless) |

## 3. How unlocking works

`Unlocks` is a plain class like `FarmPresets`: two dictionaries used as
sets (Python: `set[str]`), `unlocked` and `lessons`, saved in the profile as
`"progress"`.

`Unlocks.earned(state, feature)` is the rules table: a `match` on the
feature name (Python: a `match` statement, or a dict of lambdas).
`check(state)` opens everything earned and returns what's new.

Every save checks: `MetaProgression.save()` calls `check_unlocks()`, which
emits the **signal** `EventBus.feature_unlocked(feature)` for each new one.
A signal is Godot's publish/subscribe: anything can `connect()` a function
to it, like registering a callback. Listening to it:

- **the hub** redraws (the tab appears) and plays the feature's lesson;
- **a run** shows a toast, "Unlocked in the hub: Expeditions".

Hiding a tab: `TabContainer.set_tab_hidden(index, true)`. The tab's page
stays in the scene tree (its nodes still exist and work), only its header
is hidden. When every tab is hidden, the hub hides the whole TabContainer
and shows a welcome text instead.

## 4. The tutorial overlay

`Tutorial extends CanvasLayer`. A **CanvasLayer** draws on its own layer
above (or below) the rest, whatever the scene tree order. The tutorial uses
layer 90: above the hub and board, below the pause menu (100). Its parts:

- **Shade**: a full-screen Control that draws four dark bands around the
  target, leaving a hole, plus a pulsing frame on the target. Its
  `mouse_filter` is `IGNORE`, so clicks go through it to the game. The
  player can always do what the step says, and can't get stuck.
- **Panel**: the title, "2 / 4", the text, **Skip lesson** and
  **Next** / **Got it**. It sits below the target if the target is in the
  top half of the screen, else above it.

A lesson is a list of steps. Each step is a Dictionary:

```gdscript
{"text": "Swap two neighbouring tiles…",
 "target": func() -> Variant: return game.board.view.screen_rect(),
 "wait": EventBus.move_made}
```

- `target` is a **Callable** (a function value, like a Python lambda) that
  returns a Control, a Rect2, or null. It's called every frame, so the frame
  follows things that move or get rebuilt.
- `before` (optional) runs when the step starts, e.g. switch to the right
  tab.
- `wait` (optional) is a Signal. The step moves on by itself when it
  fires. Different signals pass different arguments, so the handler is a
  **variadic** function, `func _on_waited(..._args: Array)` (Python:
  `def f(*args)`).

The board is a `Node2D`, not a Control, so it has no `get_global_rect()`.
`BoardView.screen_rect()` works it out from `get_global_transform_with_canvas()`.

Lessons play once each. `Tutorial.play()` does nothing if the lesson was
seen or the Tutorial setting is off. If a lesson is already showing, the
new one waits its turn (`_queue`). Skip counts as seen.

The overlay is added to the scene that asked for it (`host.add_child`), so
it goes away with that scene: a lesson cut short by leaving the hub plays
again next time.

## 5. The lessons

| Lesson | When |
|---|---|
| How to play | the first floor: swap tiles (waits for a match), the goal, skills, gold |
| The shop | the first shop: items, Spirits (hover them), active slots and selling, your run, Enter floor |
| A boss! | the first boss floor: HP and weakness, its next action |
| One per feature | when it opens, in the hub (the tab, then its main parts) |

## 6. Settings

The Esc menu's Gameplay section has a **Tutorial** switch (on by default)
and **Replay tutorial**. Replay forgets the lessons seen, so each one plays
again when you next reach it. With the tutorial off, a new feature just
shows a toast; its lesson waits in case you turn the tutorial on again.

## 7. Run news

`MetaProgression.run_ended()` snapshots the profile, records the run, saves
(which opens what the run earned), then compares: `RunNews.compare()`. The
result waits in `MetaProgression.run_news`:

- the **Run Over** panel shows it under "New!";
- if the run ended from the menu (**End run**, no Run Over panel), the
  **hub** shows it in a window as you arrive, then plays the new lessons.

`take_run_news()` returns it and clears it, so it shows once. News lines:

- `New record: reached floor 9 (best was 6)`; the same for best score and
  most bosses in one run. The first run has no records, since everything
  would be one.
- `Milestone: …  (+10 Skill Point cap)`
- `Unlocked: Expeditions  (in the hub)`

## 8. Test Mode

| Switch | Does |
|---|---|
| `unlock=all` | everything open (the **default** in Test Mode, so every other recipe still sees everything) |
| `unlock=none` | a new player's progression, with lessons |
| `unlock=upgrades,forge` | just those |
| `lessons=1` | play every lesson again |

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 unlock=none save=newbie fresh=1
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 lessons=1 regions=1 cleared=all
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_unlocks.gd
```
