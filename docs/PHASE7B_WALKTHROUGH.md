# Phase 7b walkthrough: enchanting and the Hall of Weapons

Divine Weapons can now carry **enchants**. Enchanting is a gamble: if it fails, the weapon **breaks**. The **Hall of Weapons** keeps a record of the best version of each weapon you've ever had, even after it breaks. Each expedition region can also carry **its own two weapons**.

## 1. Enchants

A weapon can hold **2 enchants**, each kind once:

| Enchant | What it does |
|---|---|
| **Swift** | When the weapon steps in: +1 move (3 times a floor) |
| **Smite** | When the weapon steps in: the boss loses 3% of its max HP (3 times a floor; never the last HP) |
| **Keen** | The weapon counters as if it were one tier higher (up to tier 5) |

"Steps in" means the moment the weapon counters something. That's the same moment its gold pop-up shows in a fight: fewer ice tiles, a smaller heal, a crit, a pierce, a blocked revive, a broken or weakened reflect. The enchant's text joins that pop-up ("Sunfire Brazier: -2 tiles  +1 move  Smite -19"), or pops up on its own in purple ("✦ +1 move").

**The odds:**
- The 1st enchant works 60% of the time, the 2nd 40%.
- Every failure adds **+10%** to that weapon kind's next try, until a try works. This is the **pity**.
- Pity belongs to the weapon *kind*, so it survives the break: a rebuilt Sunfire Brazier starts luckier.

**The cost:** the 1st enchant costs what tier 3 costs (70 + 25), the 2nd what tier 4 costs (110 + 40). You pay whether it works or not.

**Breaking:** the weapon is gone, with all its tiers and enchants. It also leaves your loadouts. Rebuilding it sends you back to the regions, which is the point of the risk.

## 2. Pressing Enchant…

On a weapon card in the Forge, **Enchant…** opens a **ConfirmationDialog**. That's Godot's ready-made OK/Cancel popup window, built in code in `ForgePanel.open_enchant()`. Its parts:

- An **OptionButton** (a drop-down list) to pick the enchant.
- A Label with the chance (and the pity part), the cost, and the break warning in capitals.
- The OK button, renamed **Try (60%)**. It's disabled if you can't afford the try.

`_dialog.popup_centered()` shows it. Pressing Try emits the dialog's `confirmed` signal, which calls `_try_enchant()`. That calls `MetaProgression.enchant(weapon, enchant)`, which rolls `randf()`, saves, and returns `"added"` or `"broken"`. A second dialog, an **AcceptDialog** (OK only), then tells you what happened.

In Python terms, the dialog is a modal confirm box whose OK button is wired to a callback.

## 3. How the code fits together

```
Enchanting                       the rules: the three kinds, odds, pity step, costs, limit
MetaState.enchants               weapon id → [enchant ids]          (saved)
MetaState.pity                   weapon id → failures since last success (saved)
MetaState.enchant(w, e, roll)    pays, rolls, adds or breaks; updates the Hall
Counters.from_list(... enchants) Keen raises the tier; enchants_of(counter)
LevelSession.weapon_stepped_in   Swift / Smite, at most 3 a floor (weapon_uses)
BossState._note_counter          calls it when a weapon trims an ability
```

`MetaState.enchant()` takes the dice roll as an argument (`roll`) instead of rolling inside. Tests can then pass 0.59 or 0.41 and know the outcome, the way you'd inject a random source in Python. `MetaProgression.enchant()` is the only place that rolls a real `randf()`.

`LevelSession.weapon_uses` counts how often each enchant fired this floor. `BossState.snapshot()` saves it, so Rewind can't be used to fire Swift a 4th time.

## 4. The Hall of Weapons

The Forge tab has two buttons at the top: **Forge** and **Hall of Weapons**. They're toggle Buttons; `refresh()` builds whichever view `_view` names.

The Hall has one card per weapon, best first. Each card shows:
- the best tier and enchants it ever reached, and on which date;
- how many times you forged it, enchant tries and successes, and breaks;
- what it is now (its current tier, or "broken").

The **Hall score** adds up every record's tier, plus 2 per enchant. **Copy card** puts a line of text on the clipboard (`DisplayServer.clipboard_set`) to paste anywhere:

```
⚔ Key of Hours ★★★☆☆ ✦ Swift — forged 2×, 1 enchant in 2 tries, broken 1×
```

A real leaderboard needs the online layer (DESIGN section 8). The records are shaped so they could be uploaded later.

## 5. A loadout per region

Each open region card in the **Expeditions** tab now has a **Carry here** row with a toggle button for each weapon you own:
- At first a region carries your main loadout ("same as runs").
- Your first toggle gives the region its own pair. A Glacier pair could be the Sunfire Brazier and the Key of Hours, while your runs carry something else.
- **Same as runs** goes back to the main loadout.

The row is an **HFlowContainer**: like an HBox, but it wraps to a new line when it runs out of width. A wrapping Label inside one shrinks to a single letter per line, so the "Carry here" label has wrapping turned off.

In code, `MetaProgression.perks_for_run(region_id)` builds that region's counters from `MetaState.loadout_for(region)`. Background trips, rate estimates and **Watch** all pass their region id.

## 6. Test Mode

| Switch | Example | What it does |
|---|---|---|
| `enchant=` | `enchant=1`, `enchant=0` | Every enchant works (1) or fails and breaks the weapon (0). Values in between are a fixed chance. |
| `enchants=` | `enchants=brazier:swift+smite` | Give weapons enchants. If you don't own the weapon, you get it at tier 1. |

Try the fight with an enchanted Brazier:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=wyrm weapons=brazier:3,key:2 enchants=brazier:swift+smite auto=script delay=0.6
```

Try breaking a weapon on purpose:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 tab=forge materials=1000 weapons=key:3 enchant=0
```

`tests/test_weapons.gd` (now 198 checks) covers:
- the odds, pity and costs;
- adding, the limit of 2, and breaking;
- Keen;
- Swift and Smite in fights, their limits, and Rewind;
- the Hall's records;
- region loadouts;
- saving.

`tests/hub_test` drives the dialog, the Hall view and a region toggle.

## 7. Not yet

- **More enchants.** The three are a first set, and more counter-themed ones (like "while a boss is frozen out, +1 move") can be added in `Enchanting.KINDS` and `LevelSession.weapon_stepped_in`.
- **A third loadout slot.**
- **Numbers.** Odds, costs, limits and the Smite share are placeholders for the balance pass.
