# Phase 5a walkthrough: bosses that change the board

Bosses now **act**. After each of your moves, the boss counts down. Every
3 moves it uses its next ability: chains, ice, stone, slime, bombs, a locked
colour, stolen moves, healing or a quake. You always see what's coming. Under
the HP bar, next to "Weak to", there's an **intent**: the next ability's icon
and "Petrify 3 in 2". When the ability comes after your next move, the text
turns red ("… next!") and the boss's avatar pulses red.

| Boss | Floor | Weak to | Does | Answer it with |
|---|---|---|---|---|
| Stone Golem | 3 | Emerald | **Petrify** 3 tiles to stone, then **Quake** (shuffle) | Matches next to stone crack it (2 hits); a Quake can unstick a bad board |
| Frost Wyrm | 6 | Ruby | **Freeze** 4 tiles, then **Color Lock** one colour for 2 moves | Iced tiles still match; locked colours still match when tiles fall into line |
| Slime King | 9 | Sapphire | **Ooze** (slime spreads), then **Heal** 10% | Hit Sapphire between its turns and the Heal fails; match on or next to slime to clean it |
| Clockwork Tyrant | 12 | Amethyst | **Bomb Spawn** (2 bombs, 5-move fuse), **Lock** 4 tiles, **Drain** 1 move | Match the bomb tiles before they go off (−2 moves each) |

Most of these mean the best move isn't simply the biggest match any more.
Defusing a bomb, cracking stone or hitting the weakness before a Heal can be
worth more. The greedy bot doesn't know that yet, which is why it loses to
them on a fresh save. Teaching it is Phase 6 (rule lists). All numbers are
first guesses for the balance pass.

---

## 1. Play it

Fight a boss straight away:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=clockwork
```
See every overlay at once, one ability per move, against a boss that won't die:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=golem abilities=freeze,petrify,ooze,bomb_spawn,lock,color_lock boss_every=1 hp=5000
```

What you'll see on the board:

| Mark | Meaning |
|---|---|
| Crossed chains over a tile | **Chained**: can't be swapped. A match on it or next to it breaks the chain (the tile stays) |
| Small padlock | **Color Lock**: this colour can't be swapped for now |
| Pale blue glass | **Ice**: the tile can't move or fall, but it still matches. 2 hits; cracked = 1 left |
| Grey block | **Stone**: can't move or match. 2 hits, then the tile underneath comes back |
| Green goo on the lower half | **Slime**: tiles here score nothing. A match on or next to it cleans it |
| Red ring and a bomb badge with a number | **Bomb**: moves left on the fuse. Clear that tile to defuse it |

Trying to drag a frozen, stone or chained tile makes it wiggle instead of moving.

---

## 2. How it works

### The overlay layer: two kinds of marks
Some marks belong to **the tile** and move with it, like a sticker. Others
belong to **the cell** and stay put, like a puddle.

- **Tile marks:** chains and bomb fuses. They're stored like gold tiles, as
  extra bits on the cell's integer (`LOCK_FLAG = 256`, the fuse in bits 9–12).
  Gravity, swaps and shuffles move whole integers, so these marks move with
  their tile for free.
- **Cell marks:** ice, stone and slime. They're in a second array of the same
  size, `_overlays`. Each entry is `kind + hits * 4`. In Python terms it's a
  parallel list, `overlays[i] = (kind, hits)`, packed into one int.

Both live in `BoardModel`, so the rules stay out of the scene tree, and the
simulator, the bot and the tests all see the same board.

### Rules the overlays change
| Rule | Where |
|---|---|
| Pinned tiles (ice, stone, chain, Color Lock) can't be swapped | `is_pinned()`, used by `swap_is_valid()` and `BoardController.try_swap()` (wiggle + `EventBus.swap_blocked`) |
| Stone doesn't match | `_match_color()` |
| Ice and stone are anchors: they don't fall and hold up the tiles above | `apply_gravity()` treats them as a floor; `refill()` fills each stretch of a column between anchors |
| A clear on a covered tile hits the cover instead | `_expand()` puts those cells in `plan["shielded"]`, not `plan["cleared"]` |
| One hit per cell per wave, on and next to every cleared cell | `hit_overlays()`, called by `apply_plan()`; the cells hit go in `plan["overlays_hit"]` for the view |
| Slimed tiles score nothing | `count_colors()` skips them, which covers score, damage and energy in one place |
| Shuffles leave pinned tiles where they are | `shuffle()` only shuffles the free cells |

### The boss's turn
`core/boss/boss_state.gd` (`BossState`, a plain RefCounted like `LevelSession`)
holds the countdown and does the work in `take_turn(model, session)`:
1. Bombs count down. Any that reach 0 go off and cost moves.
2. Color Lock counts down.
3. The countdown drops by 1. At 0, the boss uses `abilities[next_index]` and
   then moves on to the next one.

It returns a list of events (`{"kind", "cells", "text", …}`), which the view
animates and the HUD shows as pop-ups.

The flow through the scenes: `BoardController._resolve_cascades()` emits
`board_settled` as before, and `Game` checks for a win or loss. If the floor
goes on, the controller calls `boss_turn`, a `Callable` that `Game` sets, like
a callback in Python. `Game._boss_turn()` only acts if a **move** was made
since the boss's last turn, so skills and Spirit board changes don't trigger
it. The controller enters the new `BOSS_TURN` state, awaits
`view.animate_boss()`, and emits `EventBus.boss_acted`. `Game` then checks
again, because a bomb or Drain can end the floor.

**Rewind:** a turn that only counted down can be rewound (`BossState.snapshot()`
/ `restore()`). Once the boss has changed the board, the move can't be undone.

### Data: one `.tres` per ability
`data/boss_ability_data.gd` (`BossAbilityData`): `kind`, `amount` (tiles,
moves or heal %), `strength` (hits, Color Lock moves, fuse length), `penalty`
(moves per bomb), `icon` and `color`. The nine abilities are in
`content/boss_abilities/`. A boss is still a `LevelData`, with two new fields
in the Inspector under **Boss Abilities**: `abilities` and `ability_every`.

To give a boss a different ability in the editor: open
`content/bosses/stone_golem.tres`, expand **Boss Abilities → Abilities**, click
*Add Element*, and drag a `.tres` from `content/boss_abilities/` onto the new
slot. Change `Ability Every` to set how often the boss acts.

### Drawing
- `TileView` draws chains, padlocks and bomb badges (`locked`, `color_locked`
  and `bomb` properties).
- `BoardView` has a new layer, `_marks` (z_index 2, above the tiles and below
  the skill preview), that draws ice, stone and slime from the model.
  `sync_marks(model)` brings everything in line after a build, after each drop
  and after a boss turn.
- The HUD builds the intent row in code (`_build_intent()`). Its label trims
  itself with "…", because a long label once pushed the whole HUD off-screen.

---

## 3. Test Mode

| Option | What it does |
|---|---|
| `abilities=freeze,lock` | Every enemy floor uses these abilities instead of its own (`none` = never acts) |
| `boss_every=1` | Moves between abilities |
| `boss=slime` | Now finds the Slime King (floor 9). Bosses are searched before regular enemies |

Every boss turn is printed: `[TestMode]   boss: Bomb! -2 moves`.

Tests: `tests/test_bosses.gd` (111 checks) covers the overlay rules,
`BossState`, all nine abilities, the four bosses' content, and 40 random boards
× 25 boss turns that must stay full and playable. `game_flow_test.tscn` plays a
real boss turn (Drain) through the scene and checks it can end the floor.

---

## 4. Known limits

- The bot doesn't plan around bosses yet (no defusing, no healing checks). That
  comes with the rule-list AI in Phase 6.
- Bomb and Color Lock timers count moves, not boss turns.
- A Recolor or paint on a chained or bomb tile removes the chain or the fuse.
- New tiles below ice or stone slide in from that stretch of the column, not
  from the top of the board.
