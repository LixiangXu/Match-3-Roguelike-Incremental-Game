# Phase 4c walkthrough: Spirits (Mythical Beasts)

Spirits are the in-run "Jokers". You buy them in the shop, and while they sit in
one of your **3 active slots** each one bends a rule for the rest of the run.
This phase also lowers the base chain multiplier so the big combos come from
Spirits.

---

## 1. Play it

Start with a combo already active, and get 4 Spirit offers in every shop:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- spirits=kitsune:3,dragon,shapeshifter spirit_shop=1 gold=300
```
Go straight to a shop with Spirits in both the slots and the den, to try buying, merging, moving and selling:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- spirits=thunderbird:2,kitsune,shapeshifter,koi,koi,baku,hydra spirit_shop=1 gold=300 result=win
```
(`koi,koi` merges into one ★2 Koi straight away. Press **To the Shop**.)

Normal play: no options. Spirits show up in the shop from floor 1 on.

---

## 2. Scoring changed for everyone

Before, the *n*-th wave of a cascade scored ×*n* (×2, ×3, ×4…). Now each wave
after the first multiplies by **×1.25**:

| Wave | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Before | ×1 | ×2 | ×3 | ×4 | ×5 |
| Now | ×1 | ×1.25 | ×1.56 | ×1.95 | ×2.44 |

The same multiplier applies to enemy damage. Kitsune raises the step and Dragon
makes every cascade count as longer.

**Interim balance.** This made the game much harder (a new player cleared floor 2
about 7% of the time instead of 22%). To keep it playable until the full balance
pass, level targets and enemy HP are now 0.8× (floor 1: 0.9×). The bot then
clears floor 2 about 20% of the time without Spirits and 28% when it buys them.
Real tuning comes later, after most mechanics are in.

---

## 3. Owning Spirits (rules)

- **Active slots: 3, left to right.** Only these do anything. Hooks run left to
  right, so order matters (Shapeshifter copies its left neighbour).
- **Den: 4 slots.** Bought Spirits waiting. They do nothing there.
- **Buying** puts a Spirit in a free active slot (if no copy of it is active),
  otherwise in the den. If there's no room at all, the button says **No room**.
- **No active duplicates.** A second copy waits in the den.
- **Merging is automatic:** buying a copy at the same star as one you own makes
  one Spirit a star higher. It chains: owning ★2 + ★1 and buying a ★1 gives ★3.
  The merged Spirit keeps the active slot it was in. ★3 is the max, and a ★3
  Spirit is no longer offered.
- **Selling** gives back half of all gold paid into it, merged copies included.
- **Rarity:** Common 60%, Uncommon 30%, Rare 9%, Legendary 1%. Each floor deeper
  makes Rare and Legendary 12% more likely. Prices: 12 / 18 / 26 / 36 gold,
  raised with depth like other shop items.

### The shop
Below the usual offers, a **Spirits** section shows the 2 Spirit offers (rarity
in the title colour; "merges to ★★☆" when buying would merge, with the text for
that star). Under it are your **Active** cards and your **Den** cards.

**Drag to arrange** (changed after 4d-1; this used to be ◀ ▶ ↑ ↓ buttons):
press and hold a Spirit, drag it onto another slot and let go.

| Drop it on | Does |
|---|---|
| an empty slot | moves it there (to the end of that row) |
| another Spirit | swaps the two: the other one takes the dragged one's old place, active or den |

While you drag, the dragged card fades and every slot it may go to glows cyan.
A slot doesn't glow if the drop isn't allowed: that row is full, or the drop
would make two copies of one Spirit active. Each card keeps a **Sell +Ng**
button. It works the same with a finger on a touch screen.

How it's built: each slot is a `SpiritSlotCard` (`ui/shop/spirit_slot_card.gd`).
It uses Godot's three drag-and-drop methods, `_get_drag_data`, `_can_drop_data`
and `_drop_data`, which Godot calls for you, like callbacks in a Python GUI
library. The rules live in `RunState.move_spirit()` and `can_move_spirit()`.
They work out the new rows on copies and only keep them if the move is legal.

Hover a card to read what it does at its star. The shop scrolls when it gets tall.

### In a floor
Your active Spirits sit in the **Hero row**, between gold and energy. When one
does something, its card jumps and flashes and a short text pops above it
("⚡ ×2", "+2 gold", "Echo +120"…), so you can always see *why* something happened.

---

## 4. The 16 Spirits

| Spirit | Rarity | ★1 | ★2 | ★3 |
|---|---|---|---|---|
| Thunderbird | Common | From wave 2, lightning clears 1 random tile | 2 tiles, each arcing to a touching same-colour tile | 3 tiles, chaining through whole same-colour groups |
| Salamander | Common | Each special match drops 1 Bomb tile | 2 | 3 |
| Koi | Common | 5+ match → 1 gold | 5+ → 2, 4 → 1 | 5+ → 3, 4 → 2 |
| Baku | Common | Weakness tiles give 2× mega energy | 3× | 3×, and score double |
| Jade Rabbit | Common | Lucky colour each floor: each wave clearing it → 1 gold | 2 gold | 3 gold |
| Kitsune | Uncommon | Chain step ×1.5 from wave 3 | ×1.75 from wave 2 | ×2 from wave 2 |
| Hydra | Uncommon | Line tiles clear row + column | + Bombs clear 5×5 | + lines 3 wide |
| Kraken | Uncommon | L / T also clears the corner's row | row + column | + corner becomes a Bomb tile |
| Nine-Coloured Deer | Uncommon | Moves with main colours A → B → C paint 3 tiles into C | 5 tiles | 7 tiles |
| Tengu | Uncommon | Every 5th move: shuffle + 1 move | every 4th | every 3rd, colours grouped |
| Phoenix | Rare | Mega energy refills after a cast, once per floor | + floors start at 25% energy | twice per floor |
| Shapeshifter | Rare | Copies its left neighbour at ★1 | up to ★2 | at the neighbour's star |
| Bai Ze | Rare | Every shuffle → +1 Strike charge | + Bomb charge | + 1 move |
| Ouroboros | Rare | Same main colour as last move → echoes 50% of its score | 100% | 150% |
| Dragon | Legendary | Every cascade counts 1 wave longer | 2 | 3 |
| Qilin | Legendary | Mega clears drop 1 gold / 5 tiles | 1 / 3 tiles | 1 / 3, + half the energy back |

"Main colour" = the colour with the most tiles in a swap's first wave.
"Shuffle" = the automatic no-moves shuffle, Refresh, Rotate or Tengu's gust.

---

## 5. How it works (the code)

### Data: one resource per Spirit
`content/spirits/*.tres` are **SpiritData** resources (`data/spirits/spirit_data.gd`):
id, name, rarity, tags, colour, icon, **Star Text** (3 lines) and an **Effect**
sub-resource. Open `content/spirits/kitsune.tres` in the Inspector to see them.
The list of Spirits that can appear is `content/run_config.tres` → **Spirits**
group (with slot counts, prices by rarity, rarity weights).

Python analogy: SpiritData is a dataclass; the Effect is a strategy object
(an instance of a subclass) stored inside it.

### Effects: hooks you override
`data/spirits/spirit_effect.gd` (**SpiritEffect**) has empty methods. Each Spirit
script in `data/spirits/effects/` overrides only what it needs:

| Hook | When | Used by |
|---|---|---|
| `floor_start(ctx)` | each floor starts | Kitsune, Dragon, Hydra, Phoenix, Jade Rabbit |
| `modify_plan(ctx, plan, wave)` | before a wave is cleared; may add cells / specials | Thunderbird, Salamander, Kraken, Hydra (flash) |
| `after_wave(ctx, info)` | a wave was scored | Koi, Baku, Jade Rabbit, Kitsune / Dragon (flash) |
| `after_move(ctx, move)` | a swap and all its cascades finished | Tengu, Ouroboros, Deer |
| `after_mega(ctx, cleared)` | mega-skill cast | Phoenix, Qilin |
| `after_shuffle(ctx)` | board shuffled | Bai Ze |

`ctx` is a **SpiritContext** (`core/spirits/spirit_context.gd`): the run, session,
energy, board model, this Spirit's star and its per-floor `state` dict, plus
helpers `gold()`, `moves()`, `add_energy()`, `score()`, `charge()`, `flash()`,
`request_shuffle()`, `request_paint()`, `random_cells()`.

To add a Spirit: write a new `extends SpiritEffect` script, make a SpiritData
`.tres` with it as the Effect, add an icon to `tools/art/make_icon_svgs.py`, and add
the `.tres` to the run config's Spirits list.

### Who calls the hooks
```
SpiritRunner (core/spirits/spirit_runner.gd), one per run
  ├─ _entries(): active Spirits in slot order; a Shapeshifter becomes
  │              [left neighbour's effect, min(stars)]
  ├─ floor_start / modify_plan / after_wave / after_move / after_mega / after_shuffle
  └─ outputs: gold_gained, score_gained, events (HUD flashes), requests (shuffle / paint)

Game
  ├─ board.plan_filter = runner.modify_plan   (BoardController calls it per wave)
  ├─ _on_tiles_cleared → runner.after_wave
  ├─ _on_board_settled → runner.after_move    (the swap's main colour + score)
  ├─ _on_skill_used (mega) → runner.after_mega
  ├─ EventBus.board_shuffled → runner.after_shuffle
  ├─ _flush_spirits(): outputs → EventBus (spirit_triggered, score, run_updated…)
  └─ requests → board.reshape() once the board is IDLE (Tengu, Deer)
```
The run simulator (`tools/run_sim.gd`) uses the same SpiritRunner, so bot runs
play by the same rules.

### Scoring changes in LevelSession
`chain_mult(wave)` multiplies 1.25 for each wave after the first, or `boost_step`
from `boost_from_wave` on (Kitsune). `effective_wave(wave)` adds `extra_waves`
(Dragon). `register_clear` returns `base` and `mult` too.

### Board changes
- `BoardModel.extend_plan(plan, cells)` adds cells to a wave and sets off any
  specials among them (Thunderbird, Kraken).
- `BoardModel.hydra_level` makes line / bomb blasts bigger.
- Plans now also carry `"crosses"` (L / T corners) and `"group_sizes"`.

### Owning Spirits: RunState
`run.spirits` (active, in order) and `run.den` hold **SpiritInstance**s (data,
star, paid, state). `add_spirit()` does the merging, `buy_spirit()`,
`sell_spirit()`, `move_spirit()`, `star_after_buying()`, `has_room_for()`,
`spirit_offers` (rolled in `open_shop()`).

### Inspector things to know
- **ShopPanel** (`ui/shop/shop_panel.tscn`): the offers now sit inside **Scroll →
  Content**, with new nodes **SpiritTitle, SpiritOffers, ActiveLabel,
  SpiritSlots, DenLabel, DenSlots**. The `%` in the script (`%SpiritOffers`)
  works because each has **Access as Unique Name** on.
- **HUD** (`ui/hud/hud.tscn`): **SpiritBar** is in `PlayerBox/PlayerInfo/PlayerRow`.
- The game's logical screen is **720×1280** (shown at 1080×1920). Shop content
  must fit 720 wide; that's why the panel is 660.

---

## 6. Test Mode

| Option | Example | Does |
|---|---|---|
| `spirits` | `spirits=thunderbird:2,kitsune` | Start with these Spirits (id or name, `:star` 1–3) |
| `spirit_shop` | `spirit_shop=1` | 4 Spirit offers per shop |

Both are also in `test_mode.tres` (Inspector → **Spirits** group).

Tests: `tests/test_spirits.gd` (181 checks) covers owning rules, offers,
Shapeshifter and every effect. Run simulator: `spirits=0` turns off buying,
`spirits=kitsune:3,dragon` starts every run with them.

---

## 7. Known limits
- No drag-and-drop in the shop; buttons only.
- The bot in Test Mode never buys Spirits (`buy=1` buys regular offers only); the run simulator does.
- Spirits aren't saved mid-run (runs aren't saved mid-run yet at all).
- Hooks' text pop-ups have no sounds yet.
