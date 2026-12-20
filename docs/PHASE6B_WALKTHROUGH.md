# Phase 6b walkthrough: shop rules

Phase 6a gave your AI rules for **moves** and **skills**. Phase 6b adds a third list, **shop rules**. With a script, Auto now plays a whole run by itself: it plays a floor, clicks Continue, shops, presses Next, and keeps going until Run Over, when it hands control back to you.

No new scenes or nodes this time. Everything is code, so you won't need the Inspector.

## 1. How the shop AI thinks

While the shop is open, the AI repeats this loop (at most 40 times):

```
for each shop rule, top to bottom:
    if all its conditions hold:
        if the action is "leave the shop": stop
        try the action; if it did something: start the loop again
if no rule did anything: run the starting shopper once, then stop
```

In Python terms, `ScriptPlayer.shop_step()` is a single pass of that `for`, and `shop_all()` is `while not done: shop_step()`. A rule whose action can't happen (for example "buy a Spirit that merges" when you're short on gold) just falls through to the next rule, the same way move rules do.

**The starting shopper** is the fixed last row, like "the most damage" for moves. It buys Spirits that merge or fill a free active slot, then every item it can afford. This is the exact policy the balance simulator always used, so a script with no shop rules plays the same as before. `run_sim` still gives floor 16 (perm=all) and floor 2 (fresh save).

## 2. The words

| Conditions | Actions |
|---|---|
| gold ≥ N | buy a Spirit that merges |
| floor ≥ N | buy a Spirit for a free slot |
| an active Spirit slot is free | buy the rarest Spirit |
| a Spirit offer would merge | buy a (tag) Spirit * |
| a (rarity) Spirit is offered | buy (skill) charges |
| a (tag) Spirit is offered * | buy an upgrade |
| rerolled < N times here | buy a mega-skill |
| the den has a Spirit | reroll the shop |
| (colour) region has ≥ N nodes | sell the weakest Spirit |
| | move the best den Spirit up |
| | leave the shop |

\* Learned by owning a ★3 Spirit. "Weakest" and "best" compare rarity first, then stars.

Shop rules share your **rule slots** with move and skill rules.

## 3. Code map

| File | What changed |
|---|---|
| `core/ai/rule_words.gd` | `SHOP_CONDITIONS`, `SHOP_ACTIONS`, `TAGS`. The lists are picked by a *kind* string (`"skill"`, `"move"` or `"shop"`, in `KINDS`) instead of the old `is_skill` bool. |
| `core/ai/ai_script.gd` | `shop_rules`, saved under `"shop"`. `rules(kind)` returns any of the three lists. |
| `core/ai/script_player.gd` | `shop_step()`, `shop_all()`, `default_shop()` (the starting shopper), `shop_condition_holds()`, `_shop_action()`, `_promote()`. |
| `core/sim/run_simulator.gd` | `_shop()` is now four lines: open the shop, then `ScriptPlayer.shop_all()`. |
| `scenes/main/auto_player.gd` | Listens to `EventBus.level_ended` (Continue after a win, stop after a loss) and `shop_opened` (one shop step every `delay` seconds, so you can watch, then Next). |
| `scenes/hub/ai_editor.gd` | A third section, "Shop rules". **New rules now start as "IF always → first action"**; pick a condition from the IF menu to narrow one down. |
| `autoload/test_mode.gd` | `ai=` option; prints each shop action. |
| `content/ai_scripts/*.json` | Example scripts: `specials` and `shopper`. |

### Why a "kind" string instead of a bool?

With two lists, `is_skill: bool` worked fine. With three, it would need another flag. In Python you'd swap the bool for `kind: Literal["skill", "move", "shop"]`, and GDScript works the same way: `rules("shop")`. Dictionaries in the editor (`_lists["shop"]`) are keyed by the same string.

### `await` with a token: stopping a coroutine safely

`AutoPlayer._on_shop_opened` is a coroutine, like a Python `async def`. It runs `await get_tree().create_timer(...).timeout` between steps. If you press "■ Auto" halfway through, the coroutine is still suspended in its `await`. To handle that, each loop saves `var token := _token` first, and `stop()` increments `_token`. When the coroutine wakes up, it checks `token != _token` and returns. This is the same trick as checking a cancellation flag after each `await asyncio.sleep()`.

## 4. Try it

Watch a whole run with the example shopper:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- auto=script ai=shopper delay=0.4
```

The HUD's AI line shows which rule fired and what it did, for example `Shop 2: IF an active Spirit slot is free → buy a Spirit for a free slot  (bought Koi)`.

Write your own: open the hub's **AI Script** tab (`-- tab=ai words=1` unlocks every word). Shop rules are at the bottom.

## 5. What the comparison says

Each shop script runs on top of the best move script ("make specials"). 30 new players, first 12 runs, floors capped at 20 (`tools/ai_compare.tscn -- set=shop meta=12 players=30 max_floor=20`):

| Shop script | Mean floor | Bosses beaten |
|---|---|---|
| starting shopper | **10.98** | 34.0 |
| shopper.json (merge, fill slots, promote) | 9.44 | 28.1 |
| Spirits only (then leave) | 7.51 | 20.7 |
| hunt rares (reroll for Rare+) | 4.55 | 9.3 |
| items only (no Spirits) | 2.75 | 2.3 |
| never shop | 2.61 | 1.7 |

For comparison, the idle script with no move rules gets 7.11.

What this shows:

- Shopping matters as much as how you play. A script that never shops barely gets past floor 2.
- Spirits matter much more than items, but you need both. Leaving after buying Spirits costs about a third of your progress.
- Rerolling to hunt for rares is a trap at current prices.
- Nothing beats the starting shopper yet. That's a balance question (prices, reroll cost, Spirit strength), so it's left for the final balance pass.
