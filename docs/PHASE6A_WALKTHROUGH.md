# Phase 6a walkthrough: teach the game to play itself

You can now write a small **AI script** in the hub and press **Auto** during a
run to let it play. A script is two short lists of rules:

```
Skill rules (checked first, before every move)
  1. IF energy is full                       → cast the mega-skill
  2. IF moves left ≤ 3                       → use a targeted skill
Move rules
  1. IF boss has a shield                    → hit the weakness
  2. IF board has ≥ 1 bombs                  → clear bombs
  3. IF board has ≥ 14 Ruby AND it's a boss floor → match Ruby
  (always, last)                             → the most damage
```

Before each move the AI goes down the skill rules and does the **first** one
whose conditions all hold and whose action is possible. If none fires, it does
the same with the move rules. If no move rule fires either, the fixed last row
plays the greedy move. This is the Gambit system from Final Fantasy XII. In
Python terms it's an ordered list of `(predicate, action)` pairs and a
`next(...)` that takes the first match.

**Progression.** You start with 2 rule slots (used by the starting script) and
the basic words. Each **different boss you beat** gives a slot and teaches the
words for its own mechanic: the Stone Golem teaches "stone", the Slime King
"hit the weakness" and "slime", the Storm Herald "a ward", "a charging attack"
and "hit the ward colour". Two milestones teach the streak and cascade words.
Clearing 20 floors in a run gives the 12th slot. The AI Script tab lists what
is still to learn under "Words to learn".

**Test this script** plays 20 quick simulated runs with your script and 20
with the starting script, on the same seeds and with your current upgrades.
It shows your median floor, how it compares, and the floors where runs ended
most often. Change a rule, test again, and watch the number move.

The shop is still yours to run; shop rules are Phase 6b.

---

## 1. Try it

Open the hub on the AI Script tab, with every word unlocked:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- tab=ai words=1
```

Then watch that script fight the Golem (it prints the script first):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=golem auto=script delay=0.6
```

Or just play normally: start a run and press **▶ Auto** next to Undo. While
it's on, the button reads **■ Auto**, and the yellow line above the board
shows which rule made the last choice, e.g. `AI · Move 2: IF board has ≥ 1
bombs → clear bombs` (or `AI · greedy` for the last row). Press it again to
take over. Auto keeps going from floor to floor; it waits while the shop is
open.

---

## 2. How it works

### The pieces

| File | Class | What it is |
|---|---|---|
| `core/ai/rule_words.gd` | `RuleWords` | The catalogue: every condition and action, its text, its number and argument, and what unlocks it. Plain constant data. |
| `core/ai/ai_script.gd` | `AiScript` | A script: `skill_rules` and `move_rules`, each an `Array[Dictionary]`. Saves as JSON as-is. |
| `core/ai/script_player.gd` | `ScriptPlayer` | Runs a script against a board: `choose_skill()` and `choose_move(rng)`. No nodes, so tests and the simulator can use it. |
| `scenes/main/auto_player.gd` | `AutoPlayer` | A Node, a child of Game, that loops: wait → skill rules → move rules → swap. The HUD's Auto button and Test Mode's bots both use it. |
| `core/sim/run_simulator.gd` | `RunSimulator` | Plays whole runs without animation. It used to live inside `tools/run_sim.gd`; it's now a class so the hub can use it too. |
| `scenes/hub/ai_editor.gd` | `AiEditor` | The hub's AI Script tab. |

### A rule is a dictionary

```gdscript
{"if": [{"w": "color_count", "arg": "ruby", "n": 14}, {"w": "boss_floor"}],
 "do": {"w": "color", "arg": "ruby"}}
```
`w` is the word's id in `RuleWords`, `arg` its argument, `n` its number.
This is like keeping JSON-ready dicts in Python instead of custom objects:
the save file stores them directly (`MetaState.to_dict()` → `"ai_script"`).
`AiScript.from_dict()` cleans what it reads. It drops unknown words, keeps at
most 2 conditions, and turns JSON's floats back into ints, so an old or
hand-edited save can't break the AI.

**Colours are stored by name** (`"ruby"`), not by number. Floors with fewer
colours drop some, so colour index 0 isn't always Ruby.
`ScriptPlayer.color_index()` finds the colour on the current floor. If the
floor doesn't have it, rules about that colour simply don't fire.

### How a move action picks its move

`ScriptPlayer._analyse(move)` tries each possible swap the way the greedy bot
does: swap, plan the first wave, swap back. It records the colours cleared,
the special tiles made, how low on the board the swap is, and which board
marks it touches. Each action turns that into a score
(`_value(action, info)`), and `-1` means the move doesn't do what the action
asks:

| Action | Picks the move that… |
|---|---|
| match a colour | clears the most of that colour |
| the biggest match | clears the most tiles |
| make a special tile | makes a special tile (the most) |
| the most damage | weakness counts ×2, same as greedy |
| hit the weakness | clears the weakness colour |
| play low | is lowest on the board (more cascades from above) |
| keep the colour streak | clears your streak's colour |
| clear (a mark) | clears or touches that mark (stone, fire, bombs…) |
| hit the ward colour | clears the ward colour while a ward is up |

If no move scores ≥ 0, the rule doesn't fire and the AI tries the next rule.

### Unlocks

`RuleWords.unlocked_keys(meta)` makes a set of keys from what you've done:
`boss:Slime King` for each boss in `MetaState.bosses_beaten`, `ms:streak_5`
for each milestone, `any_boss` once you've beaten one. Each word (and each
board mark and boss status option) has an `unlock` key. The editor greys out
anything you don't have yet and adds a 🔒.

`bosses_beaten` is new in the save. Older saves only know the Golem and the
Wyrm, from their milestones, and `from_dict` adds those two.

### Test this script

`AiEditor.test_script()` builds a simulator with
`RunSimulator.from_main_scene()`. This instantiates `main.tscn` just to read
the game's numbers (points and damage per tile, the palette), then frees it.
It plays one run per frame (`await get_tree().process_frame`) so the hub keeps
drawing; the button shows "Testing… 7 / 40". A run takes well under a second
here, so the whole test takes a few seconds.

---

## 3. The editor, node by node

Open `scenes/hub/hub.tscn`. In the Scene dock, under **Margin → VBox → Tabs**,
there's a new **AI Script** node. It's a `ScrollContainer`, and
`TabContainer` uses each child's **name** as its tab title, which is why the
node name has a space. Inside it, **AiEditor** is a `VBoxContainer` with
`scenes/hub/ai_editor.gd` attached (the 📜 icon next to it). Its % sign means
**Unique Name in Owner** is on, so `hub.gd` can find it with `%AiEditor`, like
a dictionary lookup instead of a path.

Everything inside AiEditor is built in code, because the rows depend on your
saved script:
- each rule is a `PanelContainer` holding a `VBoxContainer` of lines (`IF …`,
  `AND …`, `→ …`);
- a word is an `OptionButton` (a drop-down). Locked words use
  `set_item_disabled`. A word with an argument gets a second `OptionButton`,
  and one with a number gets a `SpinBox`;
- ▲ ▼ ✕ reorder and delete; **+ AND** adds a second condition; picking
  "always" removes one.

Every change saves right away through `MetaProgression.set_ai_script()`.
Changing a number doesn't rebuild the rows, so you can keep typing in the box.

---

## 4. Test Mode

| Option | Example | What it does |
|---|---|---|
| `auto=script` | `auto=script` | Test Mode's bot plays your saved script (skills included) |
| `words=1` | `words=1` | Every word and all 12 slots |
| `tab=` | `tab=ai` | Open the hub on that tab (also shows the hub) |

Tests: `tests/test_ai.tscn` (72 checks) covers the words, unlocks, slots,
saving, every condition and action, and the simulator. `hub_test` adds checks
for the editor (slots, add, delete, save, words to learn, Test this script).
`game_flow_test` plays one move with the Auto button.

---

## 5. Known limits

- **The shop isn't scripted yet** (6b): on Auto you still buy and press Next.
- Skills that need two targets or a choice from a menu (like Rotate's angle)
  are never cast by the AI; "use a targeted skill" means one-target skills.
- "Test this script" uses the same simple shop policy as the balance
  simulator, not your choices.
- Test Mode's `greedy` bot is now the starting script, so with `bot_skills`
  it plays exactly as before; the balance simulator's numbers didn't change.
