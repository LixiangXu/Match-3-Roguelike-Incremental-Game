# Phase 4d-2 walkthrough: region keystones

Phase 4d-1 rebuilt the tree. This part adds the six nodes that were left:
each region's big build-around (keystone), plus Gold Tile for the General ring.

| Node | Region | Cost | Rule |
|---|---|---|---|
| Gold Tile | General (after Treasury) | 6 / 10 / 14 | 3 / 6 / 9% of new tiles fall as **gold tiles** (a coin badge). Clearing one pays 1 gold |
| ✦ Afterglow | Amber (after Chain Gold) | 16 | A move whose cascade reaches **4+ waves** repeats its last wave: that wave's score and damage count again |
| Recipe Book | Citrine (after Overcharge) | 8 / 12 / 16 | Move patterns cast your mega-skill **for free**: Tsunami, then Earthquake, then Full Spectrum (one more per level) |
| ✦ Second Slot | Citrine (after Echo) | 16 | Carry **two mega-skills** on one energy meter |
| ✦ Kaleidoscope | Sapphire (after Chromatic Charge) | 16 | A sequence may **repeat a colour** if one of the two moves was a special match (4+, L or T) |
| ✦ Royal Flush | Amethyst (after Tunnel Vision) | 16 | Every 5th move of a colour streak arms it: your next move also **clears every tile of its main colour** |

All numbers are first guesses for the balance pass at the end.

---

## 1. Play it

Two mega-skills, plenty of gold tiles, and recipes, Afterglow and Royal Flush on top:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- give=second_slot,echo,overcharge,recipe_book,afterglow,chain_gold,momentum,royal_flush,tunnel_vision,deep_hue,monochrome mega2=time gold_tiles=0.3
```
- Gold tiles have a small coin in their top-right corner.
- The skill bar ends with **two** mega buttons. Both light up when the meter is full, and casting either one uses it.
- Pop-ups over the board tell you when a keystone fires: "Recipe: Tsunami!", "Afterglow!", "Royal Flush ready", "Royal Flush!".

### The three recipes

| Recipe | Level | Pattern |
|---|---|---|
| Tsunami | 1 | 3 moves in a row with the same main colour |
| Earthquake | 2 | 2 moves in a row that each made a 4+ match |
| Full Spectrum | 3 | Every colour of the floor as a main colour within (colours + 1) moves |

A recipe casts your **first** mega-skill at its best target, without spending
energy. After a recipe fires, the history starts again. A move's **main colour**
is the colour that cleared the most tiles in its first wave.

---

## 2. How it works (the code)

### Gold tiles: one more bit on the cell
Each board cell is one integer: `colour + special × 16`. That's why gravity,
swaps and shuffles carry specials along without knowing about them. Gold uses
the same trick with a flag bit, `GOLD_FLAG = 128`. In Python terms it's
`value | 128` to set it and `value & 128` to test it.

- `BoardModel.is_gold(cell)` / `set_gold(cell, on)`. `get_tile` and
  `get_special` ignore the bit, so matching works exactly as before.
- `refill()` makes a new tile gold with `gold_chance`. When the chance is 0 the
  random number generator isn't touched, so old seeds give the same boards.
- `TileView.gold` draws the coin. `BoardView` sets it when it builds the
  board, when tiles fall in, and on recolours.
- **Paying out:** `gold_tile_effect.gd` is a tree effect (like the 4d-1
  ones). Its `after_wave` hook runs *before* the wave's tiles are removed, so
  it can still see which cleared cells were gold.

### Keystones as tree effects
In `core/meta/tree_effects/`, next to the 4d-1 effects:
- `afterglow_effect.gd` remembers each wave's score and damage, then repeats
  the last one in `after_move` if the move had 4+ waves. It uses a new
  `ctx.damage()` helper. Game shows that damage like any other hit.
- `recipe_effect.gd` keeps the floor's move history. Its static
  `match_recipe()` is a pure function the tests call directly. A match sends
  the `"free_cast"` request.
- `royal_flush_effect.gd` arms on streak 5, 10, 15… Then it asks for a
  `"clear"` of every tile of the next move's colour (the same free wave
  Prism Nova uses).

### Kaleidoscope: `RunState.note_move(color, special)`
Each move now also records whether it was a special match. Game works this out
from the first wave's plan: a group of 4+, or an L / T. `_is_sequence()`
lets a repeated colour pass when Kaleidoscope is owned and one of the two moves
was special.

### Second Slot: `RunState.second_mega` and `megas()`
- `run.megas()` lists the equipped mega-skills. Game's `can_use_skill`, the
  bot and the simulator all go through it.
- Buying a mega fills the empty second slot first, and after that replaces the
  first one. The shop never offers a mega you already have.
- The HUD has a second mega button. Its key in the button dictionary is a
  placeholder `SkillData` (`_second_mega_key`). It's like using a sentinel
  object in a Python dict, because `null` already means "slot 1".
- Free casts: Echo recasts the mega **just cast**, and a recipe casts the
  **first** one. Game passes the skill to `_echo(skill)`.

---

## 3. Test Mode

| Option | What it does |
|---|---|
| `mega2=time` | Equip that mega-skill in the second slot (needs `give=second_slot`) |
| `gold_tiles=0.3` | 30% of new tiles are gold and pay out, without owning Gold Tile |

They're also in `test_mode.tres`. Tests: `tests/test_constellations.gd` has
gold tiles (with the board model), Afterglow, all three recipes, Kaleidoscope,
Royal Flush and Second Slot (1254 checks in total).

---

## 4. Known limits

- Recipes always cast the **first** mega-skill, even with two equipped.
- With everything maxed, scores get very high (floor 1 scored 78,633 for the
  bot). Royal Flush and recipes chain into each other. That's for the balance
  pass.
- Gold tiles come only from refills, never from a fresh board.
