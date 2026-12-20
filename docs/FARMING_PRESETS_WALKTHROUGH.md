# Farming presets: walkthrough

Each expedition region can farm with its own **build** (upgrade tree),
**script** (AI) and **weapons**, and a whole preset can be saved as a
**set** and loaded into any region. All of it lives in the player's
profile, so it saves automatically and travels with Export / Import save.

| Where | New | What it does |
|---|---|---|
| AI Script tab | **Saved scripts…** | Save your script by name; Load makes a saved one yours; Delete |
| Upgrades tab | **Builds…** (next to Respec) | Save your tree by name; Load = free respec + buy the build again; Delete |
| Expedition card | **Farm with: Build ▾ Script ▾** | Pick what this region's trips use ("same as runs" = your own) |
| Expedition card | **Sets…** | Save this region's build, script and weapons as a set; load a set here |

Weapons per region already existed (Phase 7b, "Carry here").

## 1. The files

| File | What it is |
|---|---|
| `core/meta/farm_presets.gd` | `FarmPresets`: the saved scripts, builds, region presets and sets, and their save format |
| `core/meta/meta_state.gd` | `presets` field; `load_build`, `build_levels`, `build_missing`, `farming_perks`, `script_for`, `load_set` |
| `autoload/meta_progression.gd` | What the UI calls: `save_script`, `load_build`, `set_region_part`, `save_set`… (each saves and refreshes) |
| `autoload/expedition_manager.gd` | Trips use `script_for(region)` and `perks_for_run(region)`; `preset_changed(region)` |
| `ui/components/preset_dialog.gd` | `PresetDialog`: the list-with-Load/Delete-and-a-name-box window all three use |
| `scenes/hub/hub.tscn` | The new **BuildsButton** node |
| `tests/test_presets.gd`, `tests/hub_test.tscn` | Tests |

## 2. The data

`FarmPresets` is a plain `RefCounted` class (Python analogy: a dataclass
with `to_dict()` / `from_dict()`). MetaState owns one, and the save file
gets a `"presets"` section:

```json
"presets": {
  "scripts": { "Slime farmer": { ...an AI script... } },
  "builds":  { "Boss rush": { "treasury": 2, "unlock_bomb": 1 } },
  "regions": { "bamboo": { "build": "Boss rush", "script": "Slime farmer" } },
  "sets":    { "Kit": { "build": "Boss rush", "weapons": ["key_of_hours"] } }
}
```

A missing `build` or `script` means **same as runs**. Names are trimmed,
24 characters at most, 20 saved of each kind. Saving under an existing name
replaces it (the button says **Replace**). Deleting a build or script also
clears it from every region and set that used it, so nothing ever points at
something gone.

## 3. Loading a build: respec and rebuy

`MetaState.load_build(name)` does what you'd do by hand: `respec()`
(refund everything, free), then buy the build's nodes. A node can need
another one first, and that one may come later in the tree's list, so
`_buy_towards()` goes over the list **pass after pass** until a pass buys
nothing:

```gdscript
while progress:
    progress = false
    for upgrade in config.upgrades:
        while target.level_of(upgrade) < want and target.buy(upgrade):
            progress = true
```

If you don't have enough Skill Points, it buys what it can, and a message
lists what's missing ("Treasury 1/3").

## 4. Farming "as if": the region's build

A region's build doesn't touch your tree. When a trip starts,
`MetaState.farming_perks(region)`:

1. builds a **scratch** MetaState with all the SP you own (`total_sp()`:
   spent + unspent) and runs `_buy_towards()` on it, so the build never
   costs more than you've earned;
2. swaps those levels in, reads `perks()`, and swaps your own levels back;
3. adds the region's weapons.

`MetaProgression.perks_for_run(region)` calls it for expeditions (and the
Watch button); normal runs still call `perks_for_run()` and get your tree.
The region's script comes from `script_for(region)` the same way.

## 5. A changed preset re-measures the rate

Offline rewards pay at a region's **measured** rate, from its last trips.
Those trips were played with the old preset, so `preset_changed(region)`
drops them. If that region is the one farming, it measures again at once
(3 quick simulated trips, like the first Start) and starts a new trip.
That covers the build, the script and the weapons, so a weaker preset can't
keep a stronger preset's rate.

## 6. One dialog for three lists

`PresetDialog` extends `AcceptDialog` (a small window with a Close button).
It has three **signals**: `load_requested`, `delete_requested` and
`save_requested`. The dialog only shows the list and reports clicks; the
tab that opened it decides what Save / Load / Delete mean. Python analogy:
a generic list widget that takes callbacks. Delete needs a second click
("Sure?"), like Respec.

A Godot gotcha met on the way: every Node already has a `name` property,
and this project treats warnings as errors. So a variable called `name` in a
node script fails to compile ("shadows a property"). These scripts say
`preset_name`, `build_name`, `set_name` instead.

## 7. Test Mode

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 tab=exped regions=1 presets=1
```

`presets=1` adds saved scripts "Shopper" and "Specials" (from
`content/ai_scripts/`), builds "Current" and "Everything" (every node
maxed) and a set "Demo" (Everything + Specials).

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_presets.gd
```

## 8. Try it

1. Upgrades → **Builds…** → type "Starter" → Save.
2. Respec, buy something else, then **Builds…** → Load "Starter": the old
   tree is back.
3. AI Script → change a rule → **Saved scripts…** → save it as "Farmer".
4. Expeditions → a card → **Farm with: Build: Starter, Script: Farmer**.
   Start it: the log says the rate was measured again.
5. **Sets…** on that card → save "My kit". On another card, **Sets…** →
   Load here.
