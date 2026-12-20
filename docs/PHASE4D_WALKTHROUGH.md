# Phase 4d-1 walkthrough: General ring and Colour Constellations

The permanent upgrade tree is rebuilt. The old branches (Supply, Arsenal, Engine,
Chain Master, Mega, Hands, Tile Forge) are gone. In their place:

- a **General ring** around the hero, holding the stat nodes plus Luck & Gold;
- six **colour regions** (Ruby, Amber, Citrine, Emerald, Sapphire, Amethyst),
  one per tile colour, each a build style made of mechanics.

Every colour node also makes its colour **spawn more often**. Owning 3 or 6
nodes of a region turns on its **constellations**: tile patterns planted on
fresh boards, one swap from completing.

Lifetime Skill Points now have a **cap** that **milestones** raise.
**Respec** is free, and old saves get every point refunded.

This is part 1 of 2. Part 2 (4d-2) adds the region keystones: Recipe Book,
Second Slot, Afterglow, Royal Flush, Kaleidoscope and Gold Tile.

---

## 1. Play it

See the new tree and the Constellations page with a few regions owned:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 fresh=1 sp=40 give=blast_core,shrapnel,chain_detonation,monochrome,deep_hue,treasury
```
Play with Ruby and Sapphire built up, with their patterns planted on every board:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- give=blast_core,shrapnel,chain_detonation,shape_forge,line_striker,special_combos,sequence_sight,triad,spectrum_gold,chromatic_charge,prism_nova,unlock_recolor plant=1
```
Look for a red T shape with one gap: swap the red tile next to the gap into it.
Under the energy bar, **Sequence ● ● ○** shows your last main colours.

Normal play: no options. Your first launch after this update refunds all your
Skill Points, so you can rebuild the tree.

---

## 2. The tree's new shape

```
                ┌──── Ruby ────┐
     Amethyst                       Amber
                 ( General ring )
     Sapphire        (hero)         Citrine
                └─── Emerald ──┘
```

- **General** (11 old nodes + 3 new): moves, gold, score, damage, energy,
  interest… plus Overkill Bank, Bargain and Lucky Shop.
- **Colour regions:** each sits in its own wedge outside the ring. A region's
  first nodes need nothing, or a General node, and never another colour's
  node. The wedge gets brighter as you buy into it.

| Region | Build | Old nodes moved in | New nodes |
|---|---|---|---|
| Ruby | Bombs | Blast Core, Shape Forge, Line Striker, Demolition Kit, Special Combos | Chain Detonation, Shrapnel |
| Amber | Long cascades | Chain Refund, Chain Charge, Chain Strike | Momentum, Lucky Fall, Chain Gold |
| Citrine | Mega-skills | Time Stop, Energy Battery | Overcharge, Static Charge, Echo, Quickening |
| Emerald | Shuffles | Refresh, Coherence, Rotate, Free Swap, Diagonal Swap, Long Reach, Rewind, Insight | Shuffle Surge |
| Sapphire | A → B → C sequences | Recolor | Sequence Sight, Triad, Spectrum Gold, Chromatic Charge, Prism Nova |
| Amethyst | One colour in a row | Prism Core, Color Burst | Monochrome, Deep Hue, Tunnel Vision, Steadfast |

Every region has at least 6 nodes, enough for both of its constellations.

### What the new nodes do

| Node | Effect |
|---|---|
| Overkill Bank | Damage past an enemy's last HP pays 25% of it back as gold |
| Bargain | Rerolls cost 1 gold less per level |
| Lucky Shop | +50% odds of Rare and Legendary Spirits per level |
| Chain Detonation | A Bomb set off by another blast clears 5×5 |
| Shrapnel | Every Bomb blast also clears 1–3 random tiles ("sparks") |
| Momentum | Moves in a row that cascade (2+ waves) score +10% per move in the row |
| Lucky Fall | New tiles sometimes fall as a colour that completes a line |
| Chain Gold | A move with 4+ waves drops gold |
| Overcharge | Energy keeps filling past full (+25% per level); a cast uses one full meter |
| Static Charge | Each special tile that goes off gives 3 energy per level |
| Echo | A mega cast may cast again for free (15% per level) |
| Quickening | +1 move per mega cast |
| Shuffle Surge | Every shuffle gives +1 move and 10 energy |
| Sequence Sight | Three moves with three different main colours: +50% score on the third |
| Triad / Spectrum Gold / Chromatic Charge | A sequence also gives +1 move / gold / energy |
| Prism Nova | A Ruby → Sapphire → Emerald sequence clears 3×3 for free |
| Monochrome | Moves in a row with the same main colour: +15% per move in the streak |
| Deep Hue | At a streak of 3+, that colour gives double energy |
| Tunnel Vision | At a streak of 4+, new tiles lean to that colour |
| Steadfast | The streak survives 1 off-colour move per level |

A move's **main colour** is the colour that cleared the most tiles in its first wave.

---

## 3. Spawn chance and constellations

**Spawn chance.** With 6 colours each one falls 16.7% of the time. Each node you
own in a region adds +1.5 points to its colour, up to **25%**. The other colours
share what's left. So a Ruby build sees more red and its red mechanics fire more often.

**Five-colour floors** drop the colour you've put the fewest nodes into (never the
enemy's weakness). Before, they always dropped the last colour.

**Constellations.** Owning **any 3** nodes of a region turns on its *minor*
constellation; **any 6** turns on its *major* one. Each active one has a **25%
chance** per fresh board (floor start, auto-shuffle, Refresh) to be planted:

| Region | Minor | Major |
|---|---|---|
| Ruby | T | Great T (5-wide bar) |
| Amber | Twin (one swap, two lines) | Twin Four |
| Citrine | Corner (L) | Double Corner |
| Emerald | Pair (2 lines) | Grove (4 lines) |
| Sapphire | Triad (3 lines, 3 colours) | Rainbow (5 lines, 5 colours) |
| Amethyst | Four | Five |

A planted pattern is never a ready-made match. It's one swap away, and the gap is
always where two lines cross (or in the middle of a long line).

**Tag boost.** With 5+ nodes in a region, Spirits with that region's tag (Ruby →
Bomb, Amber → Combo, Citrine → Ultimate, Emerald → Shuffle, Sapphire → Sequence,
Amethyst → Mono) show up more often in the shop.

The hub's **Constellations** tab shows all of this per region: spawn chance bar,
pattern pictures (dim until active) and the tag.

---

## 4. Skill Point cap, milestones, respec

- **Cap:** you can own at most 380 SP (spent + unspent). The hub shows
  "Skill Point cap: 211 / 380". SP past the cap are lost, and the Run Over
  screen says how many.
- **Milestones** raise the cap once each: beating each boss, reaching loops,
  cascades of 5 / 7 / 9, a 5-move colour streak, a sequence, a ★3 Spirit, a full
  row of Rare Spirits, 10 / 15 / 20 floors in a run. The full list is in
  **Records**, with ✓ for the ones done.
- **Respec** (top-left of the tree): tap it, then tap again within 3 seconds.
  Every point comes back.
- **Old saves:** the save format is now version 2. Loading a version-1 save
  refunds the whole tree. If you had more SP than the new cap, the extra becomes
  a permanent cap bonus, so nobody loses points.

All the numbers here are first guesses. They get tuned in the balance pass at the end.

---

## 5. How it works (the code)

### Data
- `data/perm_upgrade_data.gd`: `BRANCHES` is now General + the six colours.
  The new effects are listed in its enum. Each node is still one `.tres` in
  `content/meta/upgrades/`, listed in `content/meta_config.tres`.
- `data/meta_config.gd` has two new Inspector groups:
  - **Colour Constellations:** spawn step 0.015, cap 0.25, 3 / 6 nodes,
    25% plant chance, tag boost.
  - **Skill Point cap:** base 380.

  Open `content/meta_config.tres` in the Inspector to change them, with no code.
- `core/board/board_patterns.gd`: the pattern shapes, as dictionaries of cell offsets:
  - `"c"`: the shape;
  - `"m"`: its missing cell;
  - `"f"`: the tile that swaps in;
  - `"d"`: the second line, for twins.

  It's like a Python dict of tuples.

### Board (`BoardModel`)
- `color_weights` (empty = the old uniform random). `_refill_color()` checks, in order:
  1. Tunnel Vision;
  2. Lucky Fall (colours that would complete a line);
  3. the weights.

  With nothing switched on, the rng is called exactly as before, so old seeds give
  the same boards (a test checks this).
- `plants` plus `plant_constellations()`, called by `fill_random()` and by every
  shuffle. `plant()` tries 40 spots. For each one it:
  1. paints the pattern;
  2. checks there's no match yet;
  3. does the swap and checks there is a match;
  4. swaps back.

  If no spot works, it puts the tiles back.
- `chain_detonation` and `shrapnel` live inside `_expand()`, the function that
  sets off specials. The sparks come from a hash rather than the rng, so the bot
  planning moves can't change what falls next.

### Mechanic nodes are "built-in Spirits"
Momentum, Monochrome, sequences, Echo and the other mechanic nodes need the same
moments Spirits use: after a wave, after a move, after a mega cast, after a
shuffle. So each one is a `SpiritEffect` subclass in `core/meta/tree_effects/`
with an `active_for(perks)` check. `SpiritRunner` runs the ones you own
**before** your Spirits, each with its own per-floor `state` dictionary.

In Python terms: they're extra plugins registered ahead of the user's plugins,
through the same hook interface. Game and the run simulator needed no new hook calls.

New outputs a tree effect can ask for:
- `ctx.request_clear(cells)`: a free wave (Prism Nova). Handled by
  `BoardController.reshape()`, like Kraken's paint.
- `ctx.request("recast")`: Echo. Game casts the mega again at the bot's best
  target, without spending energy.

### Colour tracking (`RunState.note_move`)
After every move, Game passes the move's main colour to `run.note_move()`. It
returns `{"streak", "sequence", "colors"}` and keeps records for milestones
(longest streak, sequences, longest cascade, bosses beaten). Steadfast's forgiving
is handled here. The HUD listens to `EventBus.colors_tracked` to draw the streak
and sequence line under the energy bar, and only for builds that use them.

### Meta (`MetaState`, `Milestones`, `SaveFile`)
- `perks()` now also fills `region_nodes`, `constellations` and `colour_rules`,
  so a run knows your colour investment.
- `sp_cap()`, `total_sp()`, `spent_sp()`, `respec()` and `new_milestones(run)`.
- `record_run_ended()` records milestones first (raising the cap), then clamps the SP.
- `core/meta/milestones.gd`: the list (id, text, bonus) and `reached_by(run)`.
- `SaveFile._migrate_step(1, data)` marks a version-1 save with
  `respec_pending`. `MetaState.from_dict` does the refund, because only it knows
  the prices. It's like a database migration that sets a flag, with the app
  finishing the job on load.

### Hub
- `TreeLayout` now places General as a full ring and each colour region in a
  60° wedge outside it. `TreeLayout.wedges()` gives the wedge shapes the tree
  view tints.
- New **Constellations** tab: a `ScrollContainer` → `VBoxContainer`
  (`%ConstellationBox`), filled by `hub.gd` with one card per region.
  `PatternPicture` (`scenes/hub/pattern_picture.gd`) is a small `Control`
  that draws a pattern in `_draw()`, like the tree view does.
- **Respec** button: a `Button` inside the tree view's corner, like **Fit**.

### Inspector things to know
- To move a node to another region, change its **Branch** dropdown in the
  Inspector. Keep its **Requires** inside that region or General: the
  constellation test fails otherwise.
- New node: duplicate a `.tres` in `content/meta/upgrades/` (right-click →
  Duplicate). Change **Id**, name, effect and icon, then add it to the
  **Upgrades** list of `content/meta_config.tres`.

---

## 6. Test Mode

| Option | What it does |
|---|---|
| `plant=1` | Every active constellation is planted on every fresh board |
| `uncapped=1` | No SP cap |
| `milestones=1` | Every milestone counts as reached |

They're also in `test_mode.tres` under **Colour regions**.

Tests: `tests/test_constellations.gd` (1153 checks), plus the updated hub and
Test Mode tests.

---

## 7. Known limits

- No balancing yet (by design). The cap, milestone bonuses, spawn step and
  pattern chance are all first guesses.
- Older nodes in General and the moved nodes still use the old drawn
  initials, not icons.
- Echo picks its target the same way the bot does.
- Tunnel Vision and Lucky Fall only shape refills, not the first board of a floor.
