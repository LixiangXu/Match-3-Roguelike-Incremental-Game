# Polish: clearing regions, a tidier shop, Spirit hover cards

| Change | Where you see it |
|---|---|
| A region must be **cleared by hand** once before the AI may farm it | Expedition cards: "Clear it by hand" until then; Start, the weapons row and "Farm with" appear after |
| A bought shop item **leaves the list** | The shop between floors (items and Spirits) |
| Spirits show a **hover card**: every star, the current one marked, the evolution | Shop offers, shop slots and den, and the Spirit bar in a run |

## 1. Clearing a region by hand

Beating a region's boss in a run **opens** the region. Now it must also
be **cleared**: play one whole trip there yourself (all its floors, usually
6) with Auto off. Then:

- Start (background farming) and Watch with the AI work;
- the card shows the weapons row, the "Farm with" build and script pickers
  and Sets….

### The data

`MetaState.cleared_regions` is a dictionary used as a set (Python:
`set[str]`), saved in the profile's `"idle"` section as `"cleared": [...]`.
`is_cleared(region)` asks it.

Older saves have no `"cleared"` key. For those, `from_dict()` counts every
region you already farmed (it has trips) as cleared, so nobody loses a farm
after updating.

### The rule in code

- `ExpeditionManager.start(id)` refuses an uncleared region (the same way
  it refuses a closed one).
- `ExpeditionPanel` builds an uncleared card with only a hint and a
  **Clear it by hand** button. That button calls `watch(id)`, the same
  watched trip as Watch, and changes scene to the board.
- `Game` notes `_clearing` when the trip starts. It **disables** the HUD's
  Auto button (with a tooltip saying why) and does not start the AI.
- When the trip ends, `won` and `run.depth >= expedition.home_floor` mean
  every floor was cleared. Game then calls
  `ExpeditionManager.clear_region(id)` (saves, logs, emits `meta_changed`)
  and the summary says **Region Cleared!**

### Test Mode

`cleared=all` or `cleared=glacier,reef` marks regions as cleared. `exped=`
and `watch=` clear their own region (watch= plays on Auto).

## 2. Bought items leave the shop

`ShopPanel.refresh()` builds a row only for offers whose `"sold"` is
false. When every offer is bought, a line says "All bought. Reroll for new
offers."

A Godot detail met here: `queue_free()` deletes a node at the **end of the
frame**, not at once. The old rows were still children while the new list
was counted, so "is the list empty?" was wrong. Now each old row is
`remove_child()`-ed first (gone from the tree at once), then
`queue_free()`-d. Python analogy: removing an item from a list right away
versus marking it for a cleanup pass later.

## 3. Spirit hover cards

`ui/components/spirit_hover_card.gd`: `SpiritHoverCard extends
PanelContainer`. Three places use it:

| Where | How |
|---|---|
| HUD Spirit bar (a run) | `SpiritHoverCard.new()` instead of `PanelContainer.new()` |
| Shop Spirit offer rows | the same; it marks the star buying would give ("buying gives this") |
| Shop slots and den | `SpiritSlotCard` now `extends SpiritHoverCard` (inheritance, like a Python subclass), so drag and drop and hover both work |

`show_spirit(data, star, evolved, next_star)` sets what it shows.

### How the hover works

- **Brighter on hover:** the card connects its own `mouse_entered` /
  `mouse_exited` signals and sets `self_modulate`. `modulate` tints a node
  *and its children*; `self_modulate` tints only the node itself (here the
  panel's box and border), so the icon and text stay as they are.
- **The tooltip:** Godot shows a plain-text tooltip from `tooltip_text`.
  A control can draw its own instead by overriding
  `_make_custom_tooltip(for_text)`: Godot calls it when the pointer rests
  on the control and shows whatever Control it returns. Here that's a
  panel with the icon, name, rarity, one line per star (the current one in
  gold) and the evolution. `tooltip_text` still has to be set (the same
  text, plainly), or Godot shows no tooltip at all.

On a phone or touch screen there's no hover, so these tooltips don't show
there. That's a later job (a long press).

## 4. Try it

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 tab=exped regions=1
```
Expeditions: each card says "Clear it by hand". Play a trip; Auto is
greyed out. Win every floor: "Region Cleared!", and back in the hub the
card has Start, Watch and Farm with.

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- spirits=koi,thunderbird spirit_shop=2 gold=500 result=win
```
Rest the pointer on a Spirit in the bar above the board, then win the
floor: in the shop, buy something (its row goes) and hover the Spirits.
