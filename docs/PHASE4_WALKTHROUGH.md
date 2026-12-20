# Phase 4 walkthrough: the hub, Skill Points and saving

What's new since Phase 3, and how to work with it in the editor. This is **Phase 4a**: everything that doesn't change how the board works. Phase 4b adds the board-changing upgrades (special tiles, rule-benders).

---

## 1. Play it

Press **F5**. The game now opens on the **hub**:

- **Skill Points** (SP) at the top, with your best floor and run count.
- **Start Run** plays a run like before. When it ends, the Run Over panel shows the SP you earned and **Back to Hub**.
- **Upgrades** tab: the permanent upgrade tree. Tap a card's price to buy the next level. Upgrades last forever and apply to every run.
- **Records** tab: lifetime stats and your 10 best runs (floor, score, bosses, SP, seed).

Your progress is saved after every run and every purchase, so quitting the game loses nothing except a run in progress.

**Skill Points per run:**

| For | SP |
|---|---|
| Finishing a run (any run) | 1 |
| Each floor cleared | 1 |
| Each boss defeated | 3 |
| Every 4000 points scored | 1 |
| Each floor deeper than your previous best | 1 |

A typical first run (dies on floor 2) pays 3–4 SP; later runs on floor 2 pay about 2.

---

## 2. The upgrade tree

The Upgrades tab shows a radial skill tree. The hero is in the middle, and each branch is an arm reaching out from it.

- **Lines** show requirements. A node can only be bought once the node it's connected to (closer to the centre) is owned. Bright lines lead to owned nodes, dim coloured lines to nodes you can buy, and grey lines to locked ones.
- **Nodes:** owned nodes are filled with their branch colour. A **glowing** node is one you can afford right now. The arc segments around a node show its levels (one segment per level, lit when owned).
- **Sizes:** small nodes are stat bonuses. Medium (**Notable**) nodes unlock skills. Big nodes with an inner ring (**Keystones**) are single-level, run-changing nodes.
- **Controls:** drag to move. Use the mouse wheel, trackpad pinch or two-finger pinch to zoom; names appear when you zoom in. **Fit** shows the whole tree again.
- **Buying:** tap a node to see its details under the tree (level, now and next, what it needs), then press **Buy**.

| Branch | Upgrade | Per level | Max | SP cost |
|---|---|---|---|---|
| **Supply** | Supply Pack | +1 Strike at the start of each run | 2 | 3, 6 |
| | Demolition Kit (needs Supply Pack) | +1 Bomb at the start of each run | 2 | 6, 10 |
| | Treasury | +8 starting gold | 3 | 3, 4, 8 |
| | Interest (needs Treasury) | 10% of unspent gold after each floor (max 15) | 2 | 9, 15 |
| **Arsenal** | Long Reach | unlocks the skill in shops | 1 | 4 |
| | Refresh | unlocks the Refresh skill (shuffle the whole board) | 1 | 5 |
| | Coherence (needs Refresh) | Refresh groups same-coloured tiles together | 3 | 4, 7, 11 |
| | Rotate (needs Refresh) | unlocks the Rotate skill (turn the board 90° / 180° / 270°) | 1 | 6 |
| | Recolor (needs Long Reach) | unlocks the skill | 1 | 8 |
| | Color Burst (needs Recolor) | unlocks the skill | 1 | 10 |
| **Engine** | Sharp Edge | +10% damage | 3 | 3, 6, 9 |
| | Scholar | +10% score | 3 | 3, 6, 9 |
| | Extra Time | +1 move on every floor | 2 | 8, 15 |
| | Steady Footing (needs Extra Time) | floors get harder 1% more slowly | 1 | 22 |
| **Chain Master** | Chain Bonus | +10% score per cascade step after the first | 3 | 3, 6, 9 |
| | Chain Charge (needs Chain Bonus) | +2 mega energy per cascade step | 3 | 3, 6, 9 |
| | Chain Strike (needs Chain Bonus) | +10% damage per cascade step after the first | 3 | 4, 8, 10 |
| | Chain Refund (needs Chain Strike) | a cascade of 3 gives back a move (level 2: also at 4) | 2 | 9, 15 |
| **Mega** | Capacitor | mega-skills need 10 less energy | 3 | 4, 8, 10 |
| | Warm Up | start every floor with 20 energy | 2 | 4, 8 |
| | Energy Battery (needs Warm Up) | keep 25% of unused mega energy for the next floor | 4 | 5, 8, 12, 18 |
| | Conductor (needs Capacitor 3) | +1 energy per cleared tile (doubles the base) | 1 | 22 |
| | Time Stop (needs Capacitor) | unlocks the Time Stop mega-skill in shops | 1 | 9 |

**Locked skills.** Long Reach, Recolor, Color Burst and Time Stop now start **locked**: they don't appear in the skill bar or shop until you buy them in the Arsenal / Mega branches. Strike, Bomb and Meteor are always available.

---

## 3. Difficulty and progression (measured)

Phase 4 retuned the balance, because the tree has to be what gets players deeper. Measured with the run simulator (a bot that plays greedy moves, uses skills and buys from the shop):

| Player | Typical run |
|---|---|
| New (no upgrades) | Ends on floor 1 or 2 (about 80% of runs). About 1 in 4 who reach the first boss beat it. |
| Whole tree bought | Median run ends around floor 12 (2–4 bosses beaten). |

And how a new player progresses, spending SP on the cheapest available upgrade after each run (`meta=45` in the run simulator):

| Run | Median floor reached | Upgrade levels owned (of 39, before Energy Battery) |
|---|---|---|
| 1–7 | 2 | 0–6 |
| 10 | 6 | 11 |
| 15 | 7 | 18 |
| 20 | 8 | 28 |
| 25 | 9–11 | 37 |
| 27+ | 11–12 (whole tree owned) | 39 |

So the first handful of runs are short and buy the cheap first levels. Around run 10 players start beating the first boss, and the tree is complete after roughly 27 runs (the full tree costs 314 SP; Energy Battery, added later, brings it to 357). The upcoming systems (special tiles, equipment) are meant to carry players past floor 12.

Changes in this pass:
- **Every floor is 12% harder** than the last (was 8%), and each pass through the level lists doubles targets and HP (Loop Scaling 2.0, was 1.35).
- **Shop prices rise 8% per floor** (new Shop Price Scaling) and deeper floors pay only +1 gold each (was +3), so gold from deep floors can't buy unlimited skills.
- **Shop upgrades are weaker:** Whetstone and Lucky Charm +15% (were +25% / +20%), Hourglass +1 move (was +2), Focus Crystal 1 stack (was 3).
- Full Spectrum (floor 2) target 1150.

---

## 4. Who talks to whom

```
   Hub scene ──Start Run──► main.tscn (Game) ──Back to Hub──► Hub scene
       │                        │  start: RunManager.start_run(…, MetaProgression.perks_for_run())
       │ buy(upgrade)           │  end:   MetaProgression.run_ended(run) → SP
       ▼                        ▼
   MetaProgression (autoload) — holds a MetaState: SP, upgrade levels, stats, best runs
       │ save() / load_data()
       ▼
   SaveManager (autoload) — picks the file — SaveFile (static) — JSON, atomic write, migrations
```

- **`MetaState`** (`core/meta/meta_state.gd`) is plain data like `RunState`: buying, requirements, Skill Points, history, and `to_dict()` / `from_dict()` for the save. Tested directly in `tests/test_meta_and_save.gd`.
- **`Perks`** (`core/meta/perks.gd`) is a snapshot of what the tree adds to *one* run: stat bonuses, starting charges, unlocked skills. `MetaState.perks()` builds it when a run starts; `RunState` reads it. Buying an upgrade mid-run can't change a run already in progress.
- **`RunState.make_session()` / `make_energy()`** apply perks and shop upgrades to each floor's `LevelSession` and `EnergyMeter`. Both `Game` and the run simulator call them, so the simulator can't drift from the real rules.
- **Scenes change** with `get_tree().change_scene_to_file(path)`: like replacing the whole page. Autoloads (EventBus, TestMode, SaveManager, MetaProgression, RunManager) live *outside* the scene, so they survive the switch. That's why progress lives in an autoload.

**Python analogy for the save.** `SaveFile.write()` is like:
```python
tmp = path + ".tmp"
with open(tmp, "w") as f: json.dump(data, f)
shutil.copy(path, path + ".bak")
os.replace(tmp, path)          # atomic: the old file or the new one, never half
```

---

## 5. The save file

- **Where:** `user://save.json`. In Godot, `user://` is a per-game folder; on macOS it's `~/Library/Application Support/Godot/app_userdata/Match-3 Roguelike Incremental/`. **Project → Open User Data Folder** opens it.
- **What:** `schema_version`, `saved_at_unix`, `meta` (skill_points, lifetime_skill_points, upgrades: `{id: level}`), `stats`, `run_history`. It's readable JSON, so you can open it in any editor.
- **Safety:** written to `save.json.tmp` then renamed; the previous save is kept as `save.json.bak`. A file that can't be read is copied to `save.json.corrupt` and the game starts fresh, so nothing is ever lost silently.
- **Changing the format later:** bump `SaveFile.SCHEMA_VERSION` and add a function to `SaveFile.MIGRATIONS` that upgrades the old shape (an example is in the comment there). Old saves are upgraded automatically on load.
- **Reset your progress:** quit the game and delete `save.json` (and `.bak`) in the user data folder.
- **Test Mode never touches it:** see section 7.

---

## 6. Editing the tree (no code)

### Change a node
`content/meta/upgrades/<name>.tres` → Inspector:

| Property | Meaning |
|---|---|
| **Id** | Saved in the save file. Don't rename an id once players have bought it (they'd lose it). |
| **Display Name**, **Description** | `{value}` in the description is replaced by the total at the shown level ("+{value} moves" → "+2 moves"). |
| **Branch** | Which section of the hub it's in |
| **Effect** | What it changes (dropdown). The tooltip lists them all. |
| **Amount Per Level** | Added per level. Percentages are fractions: 0.1 = 10%. |
| **Skill** | For `start_charges` and `unlock_skill`: drag a skill `.tres` from `content/skills/` |
| **Max Level**, **Costs** | Costs is one price per level (Inspector: **Costs → Size**, then fill in each). If it's shorter than Max Level, the last price repeats. |
| Requires → **Requires**, **Requires Level** | Drag another upgrade `.tres` here to make this one wait for it |

### Add a node
1. Right-click an upgrade `.tres` → **Duplicate…** → new name.
2. Change **Id** (must be unique) and the rest.
3. `content/meta_config.tres` → **Upgrades** → **Add Element** → drag the new file in. The hub shows it in its branch, in list order.

### Skill Point rates
`content/meta_config.tres` → Skill Points per run: **Sp Per Run**, **Sp Per Floor Cleared**, **Sp Per Boss**, **Score Per Sp**, **Sp Per New Record Floor**. History → **History Size**.

### Lock or unlock a skill
`content/skills/<skill>.tres` → **Locked**. A locked skill needs an `unlock_skill` upgrade that points at it, or players can never get it.

---

## 7. New scene: the hub (`scenes/hub/hub.tscn`)

```
Hub (Control, Full Rect, hub.gd)            ← the project's Main Scene now
└── Margin (MarginContainer, 24 px)
    └── VBox
        ├── TitleLabel
        ├── HeroRow (HBox)
        │   ├── HeroAvatar (TextureRect, hero.svg, Expand Mode: Ignore Size, Stretch: Keep Aspect Centered)
        │   └── Info (VBox): SPLabel (%), SummaryLabel (%)
        ├── StartButton (%) (green StyleBoxFlat on Normal / Hover / Pressed)
        └── Tabs (TabContainer, Size Flags Vertical: Expand)
            ├── Upgrades (VBox)
            │   ├── UpgradeTree (%) (Control, upgrade_tree_view.gd, Size Flags Vertical: Expand, Clip Contents on)
            │   │   └── FitButton (%) (anchored top-right)
            │   └── Details (PanelContainer, min height 220)
            │       └── Row (HBox)
            │           ├── Text (VBox): NameLabel, LevelLabel, DescriptionLabel, StatusLabel (all %)
            │           └── BuyButton (%)
            └── Records (ScrollContainer)
                └── RecordsBox (%) VBox     ← rows built in code
```

- **TabContainer** makes one tab per child and uses the child's **name** as the tab title. That's why the children are called "Upgrades" and "Records". Rename a child to rename its tab.
- **ScrollContainer** (Records) scrolls its single child when it's taller than the container. Its child needs **Size Flags → Horizontal → Fill + Expand** so rows use the full width.
- **UpgradeTree is one Control that paints the whole tree** in `_draw()` (circles, lines, text) instead of one Button per upgrade. That's like drawing on a canvas (pygame / matplotlib) rather than placing widgets. It makes panning and zooming simple: every point is stored in "tree space" (centre = 0,0) and `to_screen()` applies `pan` and `zoom`. Taps are hit-tested in `upgrade_at()`. **Clip Contents** stops the drawing from spilling outside the box. Its **Hero Texture** property (Inspector) is the picture in the middle.
- **Layout** (`core/meta/tree_layout.gd`, `TreeLayout`): each branch gets a slice of the circle sized by how many end nodes it has, and each requirement step is one ring further out. Add an upgrade and it finds its own place. To place a node by hand, set its **Tree → Tree Position** in the Inspector (centre is 0,0; rings are about 135 apart, the first at 200; up is negative y). **Tree → Short Label** changes the letters in the circle (default: the name's initials).
- The main scene is set in **Project → Project Settings → Application → Run → Main Scene**. It was `main.tscn` and is now `hub.tscn`. You can still press **F6** in `main.tscn` to play a run directly. Its **Hub Scene** property (select Main) is where Back to Hub goes; leave it empty to restart runs in place.

---

## 7b. Icons

Every skill, mega-skill and shop upgrade has a 16×16 pixel-art icon (saved as a 64×64 SVG). Skill buttons show the picture with the charges underneath; hover a button for its name and description. Shop rows show the picture on the left. On the upgrade tree, nodes linked to a skill (Supply Pack, Demolition Kit, the Arsenal unlocks, Time Stop) show that skill's picture instead of letters.

- **Where:** `assets/icons/skills/<id>.svg` and `assets/icons/upgrades/<id>.svg`. Each `.tres` points at its picture in the **Icon** property (Inspector), so you can swap in any image, such as a PNG you draw yourself.
- **Editing the art:** the icons are ASCII grids in `tools/art/make_icon_svgs.py`, one character per pixel; the dark outline is added automatically. Change a grid or palette, then run:
```bash
python3 tools/art/make_icon_svgs.py
```
- **Adding a skill or upgrade:** add a grid named after its id (for example `"skills/freeze"`), run the script, and set **Icon** on the new `.tres`. `test_run_and_skills.gd` fails if anything in the run config has no icon.

---

## 7c. Feedback, cursor and board-moving skills

**Score.** Each wave of cleared tiles pops up "+N" where the tiles were. The number gets bigger and warmer in colour with the combo: white, then gold, orange and pink. Sparks fly to the score, which counts up and pulses when they land. Reaching a score target turns it green with a "Target reached!" burst.

**Gold.** A coin icon sits next to your gold. Earning gold sends coins flying into it, and the number ticks up as each lands. Spending, in the shop or anywhere else, drops the number with a red "-N", and in the shop a few coins fly to what you bought.

All of this lives in `ui/components/reward_fx.gd` (`RewardFx`), a CanvasLayer drawn above everything: `popup()`, `fly()`, `punch()` and `count()`. The HUD and the shop each own one. The numbers in the game rules don't wait for the animations; only the labels do. Test Mode `fx=0` turns the effects off.

**Skill cursor.** While you aim a skill, or pick Rotate's angle, the mouse cursor becomes that skill's icon (48 px), with the click point in the middle. `Input.set_custom_mouse_cursor(image, shape, hotspot)` sets it, and passing null restores the arrow. The HUD does this in `_set_skill_cursor()`.

**Refresh** (shop skill, unlocked in Arsenal) shuffles the whole board, like the automatic shuffle, so it never makes matches and always leaves a move. **Coherence** (3 levels) then swaps tiles to put same-coloured ones next to each other without making a match. It's a "hill climb": try a random swap, keep it only if it adds same-colour neighbours. That sets up big matches. Code: `BoardModel.cluster_colors()` and `ShuffleEffect`.

**Rotate** (shop skill, unlocked after Refresh) opens a small chooser above the skill bar: ↻ 90°, 180°, ↺ 90° or ✕. The board spins, then new tiles keep falling from the top. A quarter turn needs a square board; 180° works on any shape. Code: `BoardModel.rotate_clockwise()`, `RotateEffect`, `BoardView.animate_rotate()`. Skills with options declare them in `SkillEffect.choices()`. Game then emits `skill_choice_requested`, the HUD shows the chooser, and picking emits `skill_choice_picked`.

Neither skill clears tiles, so neither counts as a way to finish a floor once you're out of moves (`SkillEffect.can_clear()`).

**Window size.** The window now opens at 1080×1920. The layout itself is still designed at 720×1280 and scaled up, so everything is the same, just bigger. A laptop screen is shorter than that, so Godot shrinks the window to fit. Change it in **Project Settings → Display → Window → Size → Window Width / Height Override**.

---

## 8. Test Mode and tests

New switches (all in `docs/TESTING.md`):

| Option | Example | Use |
|---|---|---|
| `save` | `save=demo` | Test Mode always uses `save_test.json`, never your real save. `save=demo` picks `save_demo.json`. |
| `fresh` | `fresh=1` | Start that test save from scratch |
| `sp` | `sp=100` | Give yourself Skill Points |
| `perm` | `perm=all` / `perm=none` | Play fully upgraded / as a brand-new player |
| `hub` | `hub=1` | Show the hub (otherwise Test Mode goes straight into runs) |

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 save=tree fresh=1 sp=100
```

New tests: `tests/test_meta_and_save.gd` (save file, tree, perks, SP) and `tests/hub_test.tscn` (no overlapping nodes, tapping, buying, pan/zoom limits). Every scene test now points `SaveManager` at a throwaway file first.

The run simulator gained `perm=` (all, all-except, or only some upgrades) and `meta=N` (a new player's first N runs).

---

## 9. Known limits and what's next

- **A run in progress isn't saved.** Quitting mid-run loses it (and its SP). Resuming runs needs the run itself saved (`active_run` in the design's save schema).
- **The bot spends SP on the cheapest upgrade first.** People will pick differently, so progression speed will vary. Play some runs and tell me if the early runs feel too slow or too fast.
- **Phase 4b** is done: see `PHASE4B_WALKTHROUGH.md`.
