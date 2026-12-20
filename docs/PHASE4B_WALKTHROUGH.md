# Phase 4b walkthrough: shaped matches, special tiles and rule-benders

Phase 4b changes what happens *on the board*. Shaped matches now pay out
right away, and two new tree branches change the rules: **Tile Forge**
(special tiles) and **Hands** (how you're allowed to swap).

---

## 1. Play it

Fresh profile with every Phase 4b node owned, and some special tiles to play with:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- save=4b fresh=1 specials=8 give=shape_forge,line_striker,prism_core,special_combos,blast_core,free_swap,diagonal_swap,rewind,insight
```
Base game only (no upgrades), to feel the new Strike/Bomb charges:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- save=4b fresh=1 perm=none
```

---

## 2. What changed for everyone

| Match | Reward | Effect on screen |
|---|---|---|
| 4 (or 5) in a row | +1 **Strike** charge | "+1 Strike" pops up where it happened, the hammer flies into its button and the button pops |
| L or T shape | +1 **Bomb** charge | the same, with the bomb |
| A cascade reaching its 3rd wave ("3-chain") | +1 move, once per swap | "Chain! +1 move", green sparks fly to Moves |

- **Strike and Bomb are no longer sold in the shop.** You still start with 1 Strike, and Supply Pack / Demolition Kit still add more.
- **Chain Refund** (Chain Master) now builds on the free 3-chain move: +1 more at a 4-chain, and at level 2 another at a 5-chain.
- **Rebalance.** These bonuses made the game a lot easier: floor 2 went from a 20% clear rate to 54% for a new player. Floors 2 and up now need 1.8× the score / enemy HP (floor 1 is unchanged). That puts a new player back where they were: about 22% clear floor 2 and almost nobody gets past the first boss. With every upgrade maxed, a run ends around floor 10.

---

## 3. The Tile Forge branch (pink)

| Node | Levels | SP | What it does |
|---|---|---|---|
| Shape Forge | 4 | 5, 8, 12, 18 | Every 4th / 3rd / 2nd / every shaped match that earns a charge **also** leaves a tile: a 4-in-a-row leaves a **Slash** (line) tile, an L / T a **Bomb** tile. Counted per floor. |
| Line Striker | 1 | 8 | A 4-in-a-row makes a Line tile **instead of** a Strike charge |
| Prism (needs Line Striker) | 1 | 12 | A 5-in-a-row makes a Prism |
| Special Combos (needs Prism) | 1 | 15 | Swapping two special tiles together combines them |
| Blast Core | 1 | 8 | An L / T makes a Bomb tile **instead of** a Bomb charge |

Shape Forge gives you both the charge and (sometimes) a tile. Line Striker and Blast Core trade the charge for a tile every time. That's a real choice: a charge can be aimed anywhere, while a tile clears more but you have to match it.

**Special tiles**

| Tile | Looks like | When matched (or hit by another blast, or by a skill) |
|---|---|---|
| Line (Slash) | white double arrow | clears its whole row (↔) or column (↕) |
| Bomb | dark bomb with a lit fuse | clears the 3×3 around it |
| Prism | spinning rainbow star | never matches; **swap** it with any tile to clear every tile of that colour |

Blasts chain: a blast that hits another special sets it off too.

**Combos** (Special Combos): line + line = cross; line + bomb = 3-wide cross; bomb + bomb = 5×5; prism + line/bomb = every tile of that colour becomes that special and goes off; prism + prism = the whole board.

---

## 4. The Hands branch (teal)

| Node | Levels | SP | What it does |
|---|---|---|---|
| Free Swap | 2 | 8, 16 | A swap that makes no match stays put instead of bouncing back. Level 1 costs a move, level 2 is free. |
| Diagonal Swap (needs Free Swap) | 1 | 12 | Swap diagonal neighbours too: drag at about 45°, or click one tile then a diagonal one |
| Rewind | 2 | 6, 12 | An **↶ Undo** button next to Moves takes back your last swap: tiles, moves, score, enemy HP, energy and any charges it earned. 1 (2) per floor. Using a skill clears the undo. |
| Insight | 2 | 3, 6 | After 6 s idle the two tiles of a good move nudge toward each other. Level 2: after 3 s, and it shows the move that clears the most. |

The design's "Shuffle Charge" idea is covered by the Refresh skill from Phase 4a, so it isn't a separate node.

---

## 5. How it works (the code)

### Specials live inside the cell number
`BoardModel` stores each cell as one int. Before, it was just the colour. Now it is
`colour + special × 16` (`SPECIAL_STRIDE`). Python analogy: packing two small
numbers into one int, like `divmod(value, 16)` to unpack them.

- `get_tile(p)` still returns only the colour, so all old code keeps working.
- `get_special(p)` / `set_special(p, kind)` read and write the special part.
- `swap`, `apply_gravity`, `shuffle` and `rotate_clockwise` move the whole int, so
  specials travel with their tile for free. A quarter turn flips row tiles into
  column tiles.

### A "clear plan" for every wave
Before, a wave was "find matches → clear those cells". Now the board first
**plans** the wave, then **applies** it (`BoardModel.plan_clear`, `apply_plan`):

```
{"cleared": cells that disappear,
 "created": {cell: special} for cells that stay and become special,
 "blasts":  specials that went off (for the flashes),
 "bonuses": [{"shape": "line"|"cross", "cell"}] for Strike / Bomb charges,
 "shape_count": the Shape Forge counter after this wave}
```

Planning never changes the board. That matters because the bot's move picker
plans every possible move to score it. `plan_special_swap(a, b)` makes the plan
for a prism swap or a combo; `expand_clear(cells)` does it for a skill, so a
Strike on a line tile sets the line off.

### Who does what
```
BoardController._clear_and_refill(plan)
  ├─ EventBus.tiles_cleared        → Game scores it (and +1 move at cascade 3)
  ├─ EventBus.shape_matched        → Game: run.bonus_charge() → bonus_charge_earned → HUD flies the icon
  ├─ EventBus.specials_fired       → (for sound later)
  ├─ view.show_blasts()            → BlastFx flashes (beam, ring, prism rays)
  ├─ model.apply_plan()            → clears cells, makes new specials
  └─ view.forge_specials()         → the new special tile pops with sparkles
```
`RunState.apply_board_rules(model)` copies the tree's switches (`forge_line`,
`forge_bomb`, `forge_prism`, `forge_combos`, `diagonal_swaps`, `shape_tile_every`)
onto the board each floor. `Game` and the simulator both call it, so they always agree.

**Rewind:** just before a swap, `BoardController` keeps `model.copy()` in
`last_snapshot` and emits `swap_committed`. `Game` saves moves, score, HP,
energy and charges. `Game.rewind()` puts all of that back, then
`board.rewind()` rebuilds the tiles.

**Insight:** `BoardController._process` counts idle seconds while the board is
`IDLE`. Any click or state change resets the count.

### New files
| File | What |
|---|---|
| `scenes/board/blast_fx.gd` | One-shot flash for a special going off. A Node2D that draws itself in `_draw()`, fades out and frees itself. |
| `content/meta/upgrades/{shape_forge, line_striker, blast_core, prism_core, special_combos, free_swap, diagonal_swap, rewind, insight}.tres` | The new tree nodes |
| `assets/icons/perks/*.svg` | Their icons. Drawn in code in `tools/art/make_icon_svgs.py`. `PermUpgradeData` gained an **Icon** slot (Inspector → Tree). |
| `tests/test_special_tiles.gd`, `tests/board_rules_test.tscn` | Tests (see TESTING.md) |

### Inspector things to know
- **SkillData → Shop → In Shop** (new): untick it to keep a skill out of the shop. Strike and Bomb have it off.
- **RunConfig → Shape Bonuses → Line Bonus Skill / Cross Bonus Skill** (new): which skill a 4-in-a-row and an L / T give. Drag in another skill to change it, or clear it to turn the bonus off.
- **LevelSession.CHAIN_MOVE_CASCADE** (a constant in code, 3): the cascade wave that gives the free move.

---

## 6. Test Mode

| Option | Example | What |
|---|---|---|
| `give` | `give=rewind,insight` | Own these tree nodes at max level, by file name |
| `specials` | `specials=10` | Scatter 10 special tiles on each new floor |

---

## 7. Known limits

- The bots (Test Mode auto-play and the simulator) do use special tiles and
  prisms, because the move picker scores whole plans, but they never use Free
  Swap, Rewind or Insight.
- Shape Forge's counter resets every floor.
- Filling the whole tree now takes more runs (Phase 4b adds 9 nodes, about 150 SP).
