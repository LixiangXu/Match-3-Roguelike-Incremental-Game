# Phase 3 walkthrough: the roguelike run

What's new since Phase 2, and how to work with it in the editor.

---

## 1. Play it

Press **F5**. Each press starts a **run**: you go floor by floor until you lose one level. Losing ends the run (permadeath). Then **New Run** starts again from floor 1.

- **Every 3rd floor is a boss fight.** The run goes:

  | Floor | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | … |
  |---|---|---|---|---|---|---|---|---|---|---|
  | Level | First Steps | Full Spectrum | **BOSS Stone Golem** | Slime Pit | Tight Quarters | **BOSS Frost Wyrm** | First Steps II | Full Spectrum II | **BOSS Stone Golem II** | … |

  Regular floors and bosses each repeat, harder, once their list runs out ("II", "III"…). Score targets and enemy HP are ×1.35 per loop (×1.35, ×1.82, ×2.46…).
- **Boss floors** open with a **BOSS FIGHT** banner and show "BOSS" in red in the floor title. Regular floors count down ("boss in 2", "boss next!"). Beating a boss pays **+15 bonus gold** and shows **Boss Defeated!**
- **Frost Wyrm** (new, `content/bosses/frost_wyrm.tres`): 250 HP, 20 moves, weak to Ruby (red). The Stone Golem moved from `content/levels/level_05.tres` to `content/bosses/stone_golem.tres`. Boss *abilities* (locking tiles, freezing…) are still planned for Phase 5.
- **Gold.** Winning a floor pays 8 + 1 per move left + 3 per floor depth, plus 5 for enemy floors and 15 more for bosses.
- **Every floor is 8% harder** than the one before (Floor Scaling): floor 5 targets and HP are ×1.36 the level file's numbers, floor 10 ×2.0.
- **Shop** between floors: 4 random offers, a **Reroll** and **Enter Floor N**. Rerolls in the same shop get pricier: 5 → 8 → 11 → 17g (×1.5 each), back to 5g in the next shop.
- **Skill bar** (bottom): five active skills and your mega-skill.

| Skill | Shop | What it does | How to target |
|---|---|---|---|
| Strike | 10g, +1 charge | Clears one tile | Tap a tile |
| Bomb | 18g, +1 | Clears a 3×3 area | Tap the center |
| Color Burst | 28g, +1 | Clears every tile of one color | Tap a tile of that color |
| Recolor | 22g, +1 | Turns every tile of color A into color B | Tap an A tile, then a B tile |
| Long Reach | 12g, +1 | Swaps two tiles two cells apart in a line (must make a match) | Tap a tile, then one two cells away |
| ★ Meteor (mega) | 30g swap | Clears a 5×5 area | Tap the center |
| ★ Time Stop (mega) | 30g swap | +5 moves | Fires immediately |

- You start each run with **1 Strike and Meteor** equipped.
- **Mega energy:** 1 per cleared tile, +3 per cascade step, 120 to fill. Expect about one mega-skill per floor, if any.
- Skills **never use a move**. Their clears score, deal damage (with the weakness bonus) and cause cascades, just like matches.
- A skill that does nothing (a Long Reach with no match) bounces back and **costs nothing**.
- To cancel targeting, tap the same skill button again, tap outside the board, or right-click.
- With a mouse, hovering shows which tiles the skill will hit. On a touch screen the first tap fires.
- **Out of moves?** If you still have a skill charge or a ready mega-skill, the floor isn't lost yet. Swaps stop working, but you can keep using skills to reach the goal. An **End Floor** button appears next to the move counter to give up. Once no usable skill is left, the floor is lost automatically. Time Stop gives moves back, so swaps work again.
- A mega-skill needs a **full energy bar**. Using it empties the bar, and the mega's own clears don't refill it.

**Upgrades** last until the run ends. Each can be bought 2–3 times, and every copy you own makes the next one ×1.5 pricier (Whetstone: 20 → 30 → 45g):

| Upgrade | Effect per stack | First copy |
|---|---|---|
| Whetstone | +25% damage | 20g |
| Lucky Charm | +20% points | 20g |
| Hourglass | +2 moves per floor | 25g |
| Focus Crystal | +1 energy per tile | 18g |
| Head Start | start each floor with 25 energy | 15g |
| Overcharge Coil | mega needs 15 less energy | 22g |
| Golden Touch | +25% gold | 15g |

The **Restart Level** button is gone, since restarting would undo a loss. In Test Mode, press **R** to restart the floor.

---

## 2. Who talks to whom

```
                      skill_requested (button)
        HUD ─────────────────────────────────────────► Game
         ▲  run_started, run_updated,                  │ owns RunState (via RunManager),
         │  skill_targeting_changed,                   │ LevelSession, EnergyMeter
         │  skill_used, skill_failed                   │
         │                                             │ begin_targeting(skill)
         │                                             ▼
         │                                       BoardController ── SKILL_TARGETING
         │                                             │            (player picks cells)
         │                                             │            SKILL_RESOLVING
         │                                             │            skill.effect.apply(model)
         │◄──────────────── skill_used ────────────────┤            → CLEARING → cascades
                                                       │
     ShopPanel ── buy_pressed / reroll_pressed / next_pressed ──► Game ──► RunState.buy()
```

- **`RunState`** (`core/run/run_state.gd`) is a plain object like `LevelSession`: depth, gold, skill charges, upgrade stacks, the equipped mega, the shop's offers. It has no nodes, so `tests/test_run_and_skills.gd` tests it directly. Python analogy: a `@dataclass` with methods; no Godot scene needed.
- **`RunManager`** (`autoload/run_manager.gd`) just holds the current `RunState`. It's an autoload so the run will survive scene changes once Phase 4 adds a hub scene.
- **`LevelGenerator`** (`core/run/level_generator.gd`) turns a depth into a level: picks the hand-made level, scales it for later loops, and gives it a board seed made from the run seed. Same run seed → same boards and shops.
- **Running out of moves** goes through `LevelSession.evaluate(can_continue)`: `Game` passes `has_usable_skill()`, so the session only says LOST when no skill is left. Meanwhile `Game` sets `board.swaps_allowed = false` and emits `out_of_moves_changed(true)`, which the HUD uses to show **End Floor** (`HUD → Margin/VBox/StatsRow/EndButton`, hidden by default). The button emits `end_floor_requested`, and `Game` ends the floor as a loss.
- **The board still knows nothing about gold or charges.** `Game` checks whether a skill may be used, the board runs it, and when it takes effect the board emits `skill_used`. Only then does `Game` spend the charge or energy. If the skill fails, nothing is spent.

---

## 3. How a skill works (the code path)

1. The HUD's button emits `EventBus.skill_requested(skill)`.
2. `Game._on_skill_requested` checks charges or energy, then calls `board.begin_targeting(skill)`.
3. The board enters **`SKILL_TARGETING`**. Mouse movement calls `skill.effect.preview(...)` to draw the highlight; each tap calls `pick_target(cell)`, which checks `skill.effect.is_valid(...)`.
4. When enough cells are picked, `use_skill` runs: **`SKILL_RESOLVING`** → `skill.effect.apply(model, targets)` returns a **`SkillResult`**:
   - `cleared`: cells to clear (they go through the same `CLEARING` → fall → refill steps as a match),
   - `recolored`: cells whose color changed (animated with a pop),
   - `swapped`: a pair of cells that swapped,
   - `extra_moves`: moves to add,
   - `ok = false` if the skill had no effect.
5. Then the normal cascade loop runs, so new matches made by the skill chain on.

The effects are in `data/skills/effects/`. Each one is ~30 lines and only touches `BoardModel`.

---

## 4. Making a new skill (no code)

Example: a "Big Bomb" active skill that clears 5×5.

1. FileSystem dock → right-click `content/skills/bomb.tres` → **Duplicate…** → name it `big_bomb.tres`.
2. Double-click it. In the Inspector:
   - **Id**: `big_bomb` (must be unique: charges are stored by id).
   - **Display Name** `Big Bomb`, **Short Name** `Big` (button text), **Description**, **Hint**, **Color**.
   - **Effect**: click the `AreaClearEffect` resource to expand it, then **right-click → Make Unique**. Otherwise it is shared with `bomb.tres` and changing it changes both. Set **Radius** to `2`.
   - Shop → **Shop Cost** `25`, **Charges Per Purchase** `1`.
3. Open `content/run_config.tres` → **Active Skills** → **Add Element** → drag `big_bomb.tres` from the FileSystem dock into the new slot.

A new button appears in the skill bar, and the shop can offer it. For a mega-skill, tick **Is Mega** and add it to **Mega Skills** instead.

To make a **new kind** of effect (e.g. "clear a whole row"), create a script that `extends SkillEffect`, override `target_count`, `preview` and `apply` (copy `area_clear_effect.gd` as a start), and pick it in the Effect slot with **New RowClearEffect**.

---

## 5. The run config (`content/run_config.tres`)

Everything about a run in one Inspector page:

| Property | Meaning |
|---|---|
| **Levels** | The regular floors in order. After the last, they repeat (harder). |
| **Bosses** | The boss fights in order, one every Boss Interval floors. They also repeat (harder). Empty = no bosses. |
| **Boss Interval** | 3 = floors 3, 6, 9… are bosses. 0 = no bosses. |
| **Active Skills** | Skills shown in the skill bar and sold in the shop |
| **Mega Skills** | Mega-skills that can be bought (swapping the equipped one) |
| **Upgrades** | Upgrades the shop can offer |
| Start → **Starting Gold / Starting Skills / Starting Mega** | The run's opening loadout. List a skill twice in Starting Skills for 2 charges. |
| Economy → **Gold Per Win / Per Move Left / Per Depth / Enemy Bonus / Boss Bonus** | Rewards |
| Economy → **Shop Offer Count** | Offers per shop |
| Economy → **Reroll Base Cost, Reroll Cost Growth, Reroll Cost Step** | First reroll price; ×Growth per reroll in the same shop; optional flat +Step per reroll |
| Difficulty → **Loop Scaling** | Score target and HP multiplier per loop through the levels |

`main.tscn` → select **Main** → Inspector → **Run Config** points at this file. (In Phase 2 Main had a **Levels** list; that moved into the run config.)

**Upgrades** (`content/upgrades/*.tres`): each has a **Stat** dropdown (`damage_mult`, `score_mult`, `bonus_moves`, `energy_per_tile`, `energy_start`, `energy_capacity`, `gold_mult`), an **Amount** added per stack, a **Cost** (first copy), a **Cost Growth** (each owned copy multiplies the next price; 1 = flat) and **Max Stacks**. A new upgrade on an existing stat needs no code: duplicate a `.tres`, change it, add it to the run config's **Upgrades**. The base values are in `RunState.BASE_STATS`.

---

### Adding a boss (no code)
1. FileSystem dock → right-click `content/bosses/frost_wyrm.tres` → **Duplicate…** → e.g. `shadow_mage.tres`.
2. Inspector: **Display Name**, **Description**, **Move Limit**; Enemy → **Enemy Name**, **Enemy Max Hp**, **Enemy Weakness** (drag a tile from `content/tiles/`), **Enemy Avatar** (drag an SVG from `assets/enemies/`). **Is Boss** is set automatically for anything in the Bosses list.
3. `content/run_config.tres` → **Bosses** → **Add Element** → drag it in. The order of the list is the order you meet them.
4. New avatar art: add a 16×16 grid to `tools/art/make_avatar_svgs.py` and run `python3 tools/art/make_avatar_svgs.py`.
5. Check its difficulty: `Godot --headless --path . res://tools/balance_sim.tscn` (bosses are listed after the regular levels).

---

## 6. New scene: the shop panel (`ui/shop/shop_panel.tscn`)

Built like the result panel:

```
ShopPanel (CanvasLayer, Layer 10)          ← drawn above the board and HUD
└── Dim (ColorRect, Full Rect, black 75%)  ← blocks clicks on the board
    └── Center (CenterContainer, Full Rect, Mouse Filter: Ignore)
        └── Panel (PanelContainer, min width 640, gold-bordered StyleBoxFlat)
            └── VBox
                ├── TitleLabel  "Shop"
                ├── GoldLabel   (%)        ← "%" = Unique Name in Owner, so the script
                ├── Offers      (%) VBox      can write %GoldLabel from anywhere
                ├── OwnedLabel  (%)
                └── Buttons (HBox, Alignment: Center)
                    ├── RerollButton (%)
                    └── NextButton   (%)
```

- The offer rows are **built in code** (`_make_row`) every time the shop refreshes, since the number and kind of offers change. Each row: `PanelContainer` → `HBox` → [`VBox` with title + description] + Buy `Button`.
- `buy.pressed.connect(buy_pressed.emit.bind(index))`: `bind` attaches the row number to the signal, like `functools.partial(emit, index)` in Python.
- The shop never changes gold itself. It emits signals, and `Game` calls `run.buy(i)` then `shop_panel.refresh(run)`.

**HUD changes** (`ui/hud/hud.tscn`): `StateLabel` and `RestartButton` were removed. A `GoldLabel` sits in the hero row, and two nodes were added at the bottom of `Margin/VBox`: `HintLabel` (skill hints and "No charges left") and `SkillBar` (an `HBoxContainer`; the buttons are created in `hud.gd → _on_run_started`). Each button has **Size Flags → Horizontal → Expand + Fill** so all six share the width equally.

**Board changes:** `BoardView` gained an overlay `Node2D` (`z_index = 5`, above the tiles) that draws the skill highlight, and `animate_recolor`. `BoardController.vertical_offset` went from 40 to 20 to make room for the skill bar.

---

## 7. Test Mode for runs

New switches (full table in `docs/TESTING.md`):

| Option | Example | Use |
|---|---|---|
| `run` | `run=1234` | Replay the exact same run |
| `gold` | `gold=300` | Test the shop with money |
| `mega` | `mega=time` | Start with Time Stop equipped |
| `buy` | `buy=1` | With `continue=1`, the bot buys from each shop |
| `bot_skills` | `bot_skills=1` | The bot uses skills too |
| `level` | `level=8` | Can now go past the level list into the repeats |
| `boss` | `boss=wyrm` | Jumps to the floor where that boss (or a regular enemy like `slime`) is first met |
| `skills`, `energy`, `free_shop` | `skills=all energy=inf free_shop=1` | Now working: unlimited charges, always-full mega, free shop |
| `result` | `result=win` | A forced win now pays gold and opens the shop |

Try all skills freely:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- skills=all energy=inf
```

Watch a bot play a whole run, shopping and using skills:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- auto=greedy continue=1 buy=1 bot_skills=1 speed=3
```

---

## 8. Difficulty

> **Superseded by Phase 4:** the numbers below were retuned when the permanent upgrade tree arrived (floor scaling 12%, loop scaling 2.0, shop price scaling, weaker shop upgrades, locked skills). See `docs/PHASE4_WALKTHROUGH.md` section 3.

The game is tuned so that **without permanent upgrades, most runs end on floor 1 or 2**. Permanent upgrades (Phase 4) are what let players go deeper. Measured with the run simulator (300 runs, a bot that plays greedy moves, uses skills and buys what it can):

| Floor | Level | Cleared (of all runs) | Cleared if reached |
|---|---|---|---|
| 1 | First Steps (800 pts, 10 moves) | 89% | 89% |
| 2 | Full Spectrum (1200 pts, 12 moves) | 21% | 24% |
| 3 | BOSS Stone Golem (210 HP, 19 moves) | 9% | 42% |
| 4 | Slime Pit (125 HP, 14 moves) | 7% | 78% |
| 5 | Tight Quarters (1200 pts, 17 moves) | 4% | 62% |
| 6 | BOSS Frost Wyrm (250 HP, 20 moves) | 2% | 46% |
| 9 | BOSS Stone Golem II | 0% | |

About 79% of runs end by floor 2, and about 1 in 11 gets past the first boss. To make it easier or harder:

| Dial | Where | Effect |
|---|---|---|
| Score Target / Enemy Max Hp / Move Limit | each level `.tres` | That floor only |
| **Floor Scaling** | `run_config.tres` → Difficulty | How fast every floor gets harder (1.08 = +8% per floor) |
| Loop Scaling | `run_config.tres` → Difficulty | Extra jump each time the level lists repeat |
| Starting Skills, gold rewards, skill Shop Cost | `run_config.tres`, `content/skills/` | How much help a run gets |
| Energy per tile / capacity | `RunState.BASE_STATS`; cascade energy in Main → Energy Per Cascade Step | How often mega-skills fire |

Check a change with the run simulator (section 7 of `docs/TESTING.md`):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tools/run_sim.tscn
```

---

## 9. Known limits and what's next

- **Balance is tuned against a bot.** People may plan cascades better than the greedy bot, or use Recolor and Long Reach (the bot doesn't), so the real numbers will differ. Play a few runs and tell me how it feels.
- No icons yet: buttons show short names.
- Runs aren't saved: closing the game ends the run. Phase 4 adds saving, Skill Points earned from runs, and the permanent upgrade tree (special tiles, Chain branch, Mega branch).
