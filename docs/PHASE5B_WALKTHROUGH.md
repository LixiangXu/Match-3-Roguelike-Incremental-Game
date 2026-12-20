# Phase 5b walkthrough: bosses you plan around

The 5a bosses change the **board**. The 5b bosses change **how damage works**.
A shield that only lets the weakness through, armour that only blasts can
break, a mirror that turns long cascades into healing, a titan that can't be
finished with small hits, a bird that comes back from the dead. Each one asks
for a different kind of move. Five new bosses take floors 15–27:

| Boss | Floor | Weak to | Does | Answer it with |
|---|---|---|---|---|
| Shadow Mage | 15 | Citrine (shifts!) | **Fog** hides a 3×3 patch, **Weakness Shift** moves its weakness, **Shield** (only the weakness hurts, 2 moves) | Watch "Weak to"; match next to fog to blow it away |
| Ashen Roc | 18 | Sapphire | **Burn** lights 3 tiles; **Revive** once at 50%. Phase 2: **Inferno** (5 tiles) | Match on or next to fire to put it out before it burns 3 moves; save something for its second life |
| Mirror Serpent | 21 | Ruby | **Regenerate** 2% after each move, **Reflect** (waves past the 4th heal it), **Shield** | Hit Ruby every move (it stops Regenerate); keep cascades short |
| Mountain Titan | 24 | Amethyst | **Armour** (3 pips: no damage until blasts break them), **Colossus** (stops at 1 HP until one hit deals 12% of its HP). Phase 2: Armour + Quake | Make special tiles and blast them; finish it with a mega or a huge wave |
| Storm Herald | 27 | Emerald | **Ward** (only one random colour hurts, 3 moves), **Charging attack** (3 moves, then −3 moves and a Spirit silenced). Phase 2: faster, adds Shield | Match the ward colour; break the charge with a 5-move colour streak or a mega cast |

**Phase 2.** Mage, Roc, Titan and Herald change their rotation when their HP
first drops to half ("Phase 2!" over the board). Their intent switches at
once, often to a faster timer.

All numbers are first guesses for the balance pass at the end.

---

## 1. Play it

Fight a boss straight away (`mage`, `roc`, `serpent`, `titan`, `herald`):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=titan
```

Start at 45% HP to see phase 2 on its first turn:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=herald boss_hp=0.45
```

Every new board mark and HP-bar status at once, one ability per move:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=titan abilities=burn,fog,armour,colossus,revive boss_every=1
```

What to look for:
- **Over the HP bar:** the active rules in colour: `SHIELD 2`, `WARD Ruby 3`,
  `ARMOUR ●●●`, `CHARGING 2`, and near the end of a Colossus fight
  `ONE HIT ≥ n` (the hit size it needs).
- **On the avatar's corner:** small icons for the passives (Regenerate,
  Reflect, Colossus, Revive). Hover one for its rule. Revive greys out once
  used.
- **Pop-ups by the avatar** when a rule steps in: `SHIELDED`, `WARDED`,
  `ARMOUR`, `Armour -1`, `REFLECT +40`, `Too weak! (42)`, `REVIVED!`,
  `Interrupted!`. A rule that fires every wave pops up at most once a second.
- **Fog:** a dark cloud with a "?" over the tile. The tile underneath still
  moves and matches; you just can't see what it is.
- **Fire:** an orange frame and flames that grow with each stack (the dots on
  top). The flames turn red the move before the tile burns away.

---

## 2. How it works

### One door for all damage

Before 5b, two places lowered enemy HP: each wave (`LevelSession.register_clear`)
and Spirit hits (`SpiritContext.damage`). Now both call **one function**,
`LevelSession.hit_enemy()`:

```gdscript
func hit_enemy(amount, weak_part = 0, ward_part = 0, blasts = 0, mega = false, wave = 0) -> int
```

Python analogy: it's like routing every write to a table through one
`save()` method, so validation lives in a single place. The rules run in a
fixed order:

1. **Shield**: only `weak_part` counts (the share from weakness tiles).
2. **Ward**: only `ward_part` counts.
3. **Armour**: `blasts` (special tiles that went off in the wave) break pips,
   a `mega` cast breaks 2. While any are left, the hit does nothing.
4. **Reflect**: if `wave` is past the limit, the damage heals instead.
5. **Colossus**: a hit that would bring HP below 1 stops at 1 unless it's
   big enough.
6. **Revive**: HP 0 for the first time means it comes back.

The boss's state lives on the **session** as plain fields (`shield_moves`,
`ward_color`, `armour`, `reflect_after`, `colossus_threshold`,
`revive_percent`, `weakness_override`). `BossState` sets them and counts them
down. `hit_enemy` only reads them. Each time a rule steps in, it appends to
`session.boss_notes`. Game reads those (`take_boss_notes()`) and emits the new
`EventBus.boss_noted` signal, and the HUD turns that into pop-ups.

**Shield and Ward replace each other.** A new Shield ends any Ward, and a
new Ward ends any Shield. With both up, only damage from a tile that is both
the weakness and the ward colour would count, which is usually none, so the
boss couldn't be hurt at all. (Found by playing Storm Herald's phase 2.)

Spirit hits have no colour, so Shield, Ward and Armour stop them completely.
Reflect never reflects them, because they aren't part of a cascade.

**Weakness Shift** sets `weakness_override`, and `is_weakness()` checks that
first. The bots, Baku and the damage maths all call `is_weakness()`, so they
all follow the new colour without any other changes. The HUD reads
`session.weakness_type()` on every update and flashes the "Weak to" row when
it changes.

### Passives vs. turns

`BossAbilityData.is_passive()` is true for Regenerate, Reflect, Colossus and
Revive. `BossState._set_abilities()` splits the level's list into two:
`abilities` (they take turns) and `passives` (always on).
`BossState.begin(session)` copies the passives into the session's fields at
floor start. Game and the simulator both call it.

A boss with **only** passives has no intent (`intent()` returns null) and the
HUD hides the intent row.

### Phase 2

`LevelData` has two new fields in the **Boss Abilities** group of the
Inspector:
- `phase2_abilities`: the rotation once HP ≤ 50%. Passives listed here are
  added to the ones it already has.
- `phase2_every`: its timer in phase 2 (0 = keep the old one).

At the start of each boss turn, `take_turn()` checks the HP once. The switch
emits a `phase` event (the "Phase 2!" pop-up) and resets the countdown.

### New board marks: fog and fire

These live in the same overlay layer as ice, stone and slime. The layer
stored the kind in 2 bits (4 kinds) and had no room left, so it's now
3 bits:
`OVERLAY_HITS_UNIT` went from 4 to 8, and every `& 3` became `& 7`. Saves are
unaffected, because overlays only exist during a floor.

- **Fog** has 1 hit. Neighbouring matches clear it like slime. Clearing a
  fogged tile also clears every fogged cell in the 3×3 around it, so one good
  match opens a whole patch. It doesn't pin tiles: they swap, fall and match
  normally.
- **Fire** reuses the "hits" number as its **stack count**.
  `BoardModel.tick_fire()` runs every boss turn: each fire grows by 1, and at
  `FIRE_BURNS_AT` (3) the tile becomes EMPTY and the fire jumps to a random
  free neighbour. Any hit puts out a fire whatever its stack count
  (`_hit_cover` special-cases FIRE). `count_colors` skips burning cells, as it
  does slimed ones, so they score nothing.

Burned tiles leave holes, so the boss turn can now need a refill.
`BoardController` collects the `burned` cells from the events. It plays a
quiet clear (`animate_clear(cells, true)`, no score sparks), then drops and
refills, then runs `_resolve_cascades()`. Any match the refill makes plays out
like a normal cascade. The simulator does the same.

### Charging attack and silencing a Spirit

Charge doesn't use the 5a countdown. It starts its own `charge_moves` timer.
When that reaches 0, `_land_charge` steals moves, and with `penalty = 1` it
adds `"silence": true` to the event. Game handles that flag by calling
`SpiritRunner.silence_first()`. The runner keeps a `silenced` list, which
`_entries()` skips when it builds the hook list, and `floor_start` empties it.
The Spirit stays in its slot. It just does nothing for the rest of the floor.

Two things interrupt a charge (`boss.interrupt()`):
- In `_on_move_made`, a move that reaches a 5-move colour streak
  (`note_move` already returns `streak`).
- In `_on_skill_used`, any mega cast.

### Rewind

`boss.snapshot(session)` also saves the charge and the session's boss rules
(shield, ward, armour, weakness override, revived). `restore()` puts them back.

### Data: new `.tres` files

Twelve new files in `content/boss_abilities/`: `shield`, `ward`, `armour`,
`weakness_shift`, `fog`, `burn`, `inferno` (a stronger Burn for phase 2),
`charge`, `regenerate`, `reflect`, `colossus`, `revive`. They are the same
`BossAbilityData` resource as 5a, with new **Kind** values. In the Inspector:
- **Amount** is the main number: pips, fog radius, fires, moves stolen,
  heal %, reflect limit, Colossus %, revive %.
- **Strength** is a duration: Shield / Ward moves, charge moves.
- **Penalty 1** on Charge means it silences a Spirit.

Five new bosses in `content/bosses/`, added to the **Bosses** list in
`content/run_config.tres` (one every 3 floors). The avatars and the 11 new
icons are drawn by `tools/art/make_avatar_svgs.py` and `make_icon_svgs.py`.

### Regenerate's counter-play

In testing, a flat "heal 3% every move" made Mirror Serpent unbeatable: the
greedy bot dealt about as much per move as the boss healed. Now a move that
hits its **weakness** cancels that move's heal ("Regenerate stopped"). Game
and the simulator set `boss.weak_hit_move`, and `take_turn` reads and clears
it. With this rule and 2%, the bot beats it.

---

## 3. Test Mode

| Option | Example | What it does |
|---|---|---|
| `boss_hp` | `boss_hp=0.4` | Enemies start at 40% HP: phase 2 on the first turn; Revive and Colossus come quickly |
| `abilities` | `abilities=burn,fog,charge` | Works with the new ids too. It also clears phase 2 (so your list is the only one) |
| `boss=` | `boss=serpent` | Finds the new bosses by name |

The terminal prints every boss event and rule, for example
`[TestMode]   boss: REFLECT +42` and `[TestMode]   boss: Regenerate stopped`.

Tests: `tests/test_bosses.gd` now has 259 checks (5b adds fog/fire board rules,
every damage rule, each turn ability, charge and silencing, phase 2, Rewind,
and 30 random boards × 30 turns of every 5b ability). `test_mode_test` checks
`boss_hp=` and `boss=herald`.

---

## 4. Known limits

- **Balance is first guesses.** With all permanent upgrades the bot beats all
  five, but some fights are long (Mirror Serpent, Mountain Titan). Shield and
  Colossus make the greedy bot waste many moves. Tuning waits for the
  end-of-mechanics balance pass.
- **The bots don't plan for these rules.** They don't save a mega for
  Colossus, stop cascading against Reflect, or chase the ward colour. That
  comes with Phase 6's rule lists.
- **Fog hides colours only from you.** The bots still see through it.
- Ward and Weakness Shift pick colours at random; they can pick a colour that
  is rare on the board right now.
