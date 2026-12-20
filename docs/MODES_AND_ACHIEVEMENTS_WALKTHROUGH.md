# Run modes, achievements and balance: walkthrough

This batch changes how a player moves through the game:

| Change | In short |
|---|---|
| Bomb | The Bomb skill starts locked. The Ruby node **Bomb** (was Blast Core) unlocks it: L / T matches then earn Bomb charges |
| Phones | A **Menu** button in the corner (no Esc key on a phone). **Long-press** anything to see its tooltip; **tap** a Spirit to see its stars |
| First run | Plays the hand-made floors and **ends after the first boss** ("Run Complete!") |
| Floors | Every later run **generates** its regular floors from the run seed. Bosses stay in order |
| Seeds | **Enter seed** in the hub plays any seed (a friend's, the Daily Omen's, a past run's). The menu shows the current run's seed |
| Daily Omen | One shared seed a day, an 80-point tree built for today only, no weapons or evolutions from home, 1 of 3 Divine Weapons after each boss. The first finished try is the day's result |
| Achievements | Lifetime goals open the tree's colour regions and rings, and the shop's Spirits |
| Balance | Slower mega energy, Strikes every 2nd 4-in-a-row, bosses ×1.3 HP, score targets ×1.2, Skill Points capped at 195 |

## 1. Files

| File | What it is |
|---|---|
| `core/run/level_generator.gd` | `generated_for_depth()`: floors from a seed |
| `core/run/run_state.gd` | `last_depth` / `is_complete()` (first run), `handmade`, `mode`, `counts`, Strike pacing |
| `core/meta/daily_omen.gd` | `DailyOmen`: the day's seed, the build, weapon offers, results |
| `core/meta/achievements.gd` | `Achievements`: counters, goals, tree and Spirit gates |
| `scenes/hub/daily_omen_dialog.gd` | the Omen's build screen (the hub's tree view on a throwaway profile) |
| `ui/components/seed_dialog.gd` | Enter seed |
| `ui/components/weapon_picker.gd` | pick 1 of 3 Divine Weapons |
| `ui/components/menu_corner.gd` | the Menu button |
| `autoload/touch_tips.gd` | long-press tooltips on touch screens |
| `tests/test_modes_and_achievements.gd` | tests |

## 2. Generated floors

`LevelGenerator.generated_for_depth(config, depth, seed)` makes a regular
floor from the seed and the depth:

```gdscript
var rng := RandomNumberGenerator.new()
rng.seed = hash([run_seed, depth, "floor"])
```

Python analogy: `random.Random(hash((seed, depth)))`. The same seed always
gives the same floors, which is what makes seeds shareable. Each floor
picks a board size (8–12), 5 or 6 colours, 10–16 moves and a goal (score,
or an enemy 30% of the time). Its target is moves × points per move
(`SCORE_PER_MOVE`), scaled by board size and depth. Names come from two
word lists ("Copper Shrine"). Boss floors are unchanged, so the difficulty
curve stays.

`RunState.handmade` picks which: `true` (the default, used by tests and
expeditions) plays the config's hand-made levels; `Game.start_run` sets it
`false` for every run but the first.

## 3. The first run

`MetaProgression.is_first_run()` is true while the profile has no finished
run. `Game.start_run` then sets `run.last_depth` to the first boss floor.
After a win, `run.is_complete()` turns the win into "Run Complete!": Skill
Points and news are recorded like any finished run, and Continue goes back
to the hub.

## 4. The Daily Omen

- **Seed:** `DailyOmen.seed_for(date)` hashes the UTC date into a 6-digit
  number, so every player shares the day.
- **Build:** `DailyOmen.new_build()` is a brand-new `MetaState` with 80
  Skill Points and `ignore_achievements = true`. The build screen reuses
  `UpgradeTreeView` by calling `set_state(build)` (the same widget, another
  model). A new MetaState has no weapons and no evolved Spirits, so its
  `perks()` brings none.
- **Hand-off:** the hub sets `RunManager.next_mode / next_seed / next_perks`
  and changes scene; `Game.start_run` reads and clears them. Autoloads
  survive scene changes, which makes them the natural mailbox.
- **Weapons:** after a boss, `Game._offer_omen_weapon()` opens a
  `WeaponPicker` before the shop; the pick goes into `run.perks.counters`
  at tier 3.
- **Result:** `MetaProgression.daily_ended()` saves the first finished try
  of the day in `MetaState.daily` (key `"daily"`). Later tries say
  "practice". No Skill Points: the Omen is its own challenge, but its play
  counts toward achievements.

## 5. Achievements

Runs count things in `run.counts` (`run.count("chain3")`), and
`Achievements.add_run()` adds them to the profile's `counts` when the run
ends. Python analogy: `collections.Counter`, plus `max()` for the bests.

| Counter | Counted in |
|---|---|
| `chain3` (moves reaching a 3rd wave), `shapes`, `bombs` | `Game._count_wave()`, from each wave's plan |
| `streak3` | `RunState.note_move()` |
| `skills`, `megas`, `bombs` (the skill) | `Game._on_skill_used()` |
| `shuffles` | `Game._on_board_shuffled()` |
| `gold` | `RunState.complete_level()` |
| `sequences`, `floors`, `bosses`, `runs`, `best_cascade`, `best_streak` | `Achievements.add_run()`, from the run |

**The tree.** `TREE_GATES` gives each colour region a ladder: ring 0
(nodes that need nothing else) needs the first rung, ring 1 the next.
Amber, the chain region: a 3-wave cascade, then 5, then 7.
`MetaState.can_buy()` checks `achievement_met()`; the tree draws sealed
nodes as locked, and the details panel says what to do ("Achievement
"Cascade": Make a cascade of 5 waves (best 3 / 5)"). Nodes you already
own are never sealed.

**Spirits.** `SPIRIT_GOALS` maps a Spirit's first tag to a counter, and its
rarity to the goal: Combo Spirits count `chain3` (Kitsune, Uncommon: 40;
Rare: 100; Dragon, Legendary: 200). Commons are open from the start.
`Perks.spirit_open()` filters the shop.

**Old saves** start their counters from their records and milestones
(`MetaState._counts_from_old_save`).

The Records tab lists every achievement, what it opens, and the Spirits
still sealed. Run news reports new achievements and new Spirits.

## 6. Touch screens

Godot shows a tooltip when the mouse rests on a Control. `TouchTips` (an
autoload) watches touches in `_input`, which runs before the GUI gets the
event: a finger held still for 0.45 s finds the Control under it
(`tip_target`) and shows its tooltip as a card (the Control's own
`_make_custom_tooltip()` if it has one, so Spirit cards look the same).
It then marks the release as handled so the button underneath isn't
pressed. Only touch events count, so the mouse keeps its hover tooltips.

## 7. Balance

| Dial | Where | Now |
|---|---|---|
| Energy per tile | `RunState.BASE_STATS` | 0.75 (was 1); fractions add up in `EnergyMeter` |
| Meter size | `RunState.BASE_STATS` | 150 (was 120) |
| Conductor | `content/meta/upgrades/conductor.tres` | +0.25 per tile (was +1) |
| Strikes | Run Config → Line Bonus Every | every 2nd 4-in-a-row |
| Boss HP | Run Config → Boss Hp Mult | ×1.3 |
| Score targets | Run Config → Score Target Mult | ×1.2 |
| Generated floors | `LevelGenerator.SCORE_PER_MOVE` | 170 (5 colours) / 135 (6) per move |
| Skill Point cap | Meta Config → Sp Cap Base | 195 |

Measured with a probe like `tools/balance_sim.gd`: plain play earns about
11 energy a move at the old rates (1 per tile + 3 per cascade step), so a
14-move floor filled the 120 meter about 1.3 times before upgrades, and
upgraded builds several times more. At the new rates, plain play fills the
150 meter about 0.8 times a floor; an energy build reaches about 3.

**The cap.** 195 buys the General region's first levels (104 SP) and about
1.5 colour regions (about 60 each, first levels): a build has to choose.
Milestones no longer raise the cap.

## 8. Test Mode

| Switch | Does |
|---|---|
| `first_run=short` / `endless` | force the first-run rule on or off (`keep`: as for the profile) |
| `omen=1` | start straight into today's Daily Omen (empty build; with `perm=all`, the whole tree) |
| `run=123456` | a run seed (also for the Omen) |
| `unlock=all` | (default) also completes every achievement |

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- omen=1
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 unlock=none fresh=1
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_modes_and_achievements.gd
```

## 9. Fiercer bosses

| Change | Where |
|---|---|
| **Guarding the weak colour.** Chain, Freeze, Petrify and Trap pick half their tiles from the boss's weakness colour | `BossAbilityData.weak_share` (Inspector: Weak Share 0–1), `BossState._targets()` |
| **Trap.** A flag bit on the tile (`BoardModel.TRAP_FLAG`), so it falls with the tile like a chain. `clear_cells()` counts every trapped tile it clears in `traps_sprung`; on its next turn the boss charges Penalty moves for each. A Strike (`AreaClearEffect` with Radius 0) removes the flag first, so it clears safely | `board_model.gd`, `boss_state.gd`, `area_clear_effect.gd`, `content/boss_abilities/trap.tres` |
| **Doom Clock.** The old Bomb Spawn, renamed and drawn as a clock so it isn't mistaken for your Bomb skill. Same rules: clear the tile before its clock runs out | `content/boss_abilities/bomb_spawn.tres`, `TileView._draw_bomb()` |
| **Backlash** (passive). Every skill you use heals the boss Amount % and sets its countdown to 1 | `BossState.on_skill_used()`, called from `Game._on_skill_used()` |

Who has what: Clockwork Tyrant gains a phase 2 (every 2 moves) with Trap; Shadow Mage's phase 2 adds Trap; Frost Wyrm adds a Doom Clock; Mirror Serpent has Backlash, and so does Storm Herald's phase 2.

**Danger order.** `BossDanger.score(boss)` adds three numbers (see the comment in `core/boss/boss_danger.gd`):

- HP per move ÷ 10;
- the mean weight of its abilities × 3 ÷ Ability Every (phase 2 at half weight);
- its passives' weights.

| Boss | Danger |
|---|---|
| Stone Golem | 2.8 |
| Slime King | 3.3 |
| Frost Wyrm | 3.4 |
| Shadow Mage | 4.3 |
| Clockwork Tyrant | 5.0 |
| Mountain Titan | 5.9 |
| Storm Herald | 6.2 |
| Ashen Roc | 8.2 |
| Mirror Serpent | 8.4 |

`BossDanger.order_for_run(bosses, seed)` sorts by rank + a seeded random nudge of up to ±1.5 ranks. The first boss is always one of the 3 easiest and the last one of the 3 hardest, but the order changes from seed to seed. Python analogy: `sorted(bosses, key=lambda b: rank[b] + rng.uniform(-1.5, 1.5))`. Generated runs (roguelike, Daily Omen) use it; the first run keeps the Run Config's order. To change a ranking, edit `KIND_WEIGHT` or the boss's HP and Ability Every.
