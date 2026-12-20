# Testing guide

The ways to test the game, from quick manual checks to fully automatic runs.

| I want to… | Use |
|---|---|
| Jump to a floor or boss, let a bot play (and shop), cheat skills | **Test Mode** (section 1) |
| Check nothing broke after a change | **Automated tests** (section 2) |
| See if levels are too easy or hard | **Balance simulator** (section 3) and **run simulator** (section 3b) |
| Grab screenshots or a short clip | **Movie Maker** (section 4) |

---

## 1. Test Mode

A built-in debug mode (`autoload/test_mode.gd`). It works when you run from the editor or a debug export, and is **always off in release exports**. While it's on, a red **TEST MODE** tag in the top-left corner lists the active options. Each finished floor is also printed to the Output panel / terminal, like `[TestMode] Floor 5 (Stone Golem): WON  score 640  moves left 3  enemy HP 0  gold 37`. Press **R** in Test Mode to restart the current floor.

### Way A: in the editor (no typing)
1. FileSystem dock → double-click **`test_mode.tres`** (in the project root).
2. In the Inspector, tick **Enabled**, then set any options below.
3. Press **F5**.
4. Untick **Enabled** to go back to normal play. Leave it unticked before you commit, so others don't start in test mode by accident.

### Way B: command line
Put options after `--`. Any option turns Test Mode on (no need to touch `test_mode.tres`).

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=golem hp=20 play=5
```

To use command-line options with **F5** in the editor: **Project → Project Settings → Editor → Run → Main Run Args**, e.g. `-- level=4 speed=3`. (Turn on **Advanced Settings** to see it.)

### Options
| Inspector property | Command line | Example | What it does |
|---|---|---|---|
| Run Seed | `run` | `run=42` | Same run every time: same boards and same shop offers |
| Start Level | `level` | `level=4` | Start the run at floor 4 (1 = first). `level=8` goes past the 5 levels into the harder repeats ("Full Spectrum II"). |
| Boss | `boss` | `boss=wyrm` | Start on the floor where the boss (or a regular enemy) whose name contains this is first met (case ignored, bosses first): `golem` = floor 3, `wyrm` = floor 6, `slime` = the Slime King on floor 9, `clockwork` = floor 12, `mage` 15, `roc` 18, `serpent` 21, `titan` 24, `herald` 27. Wins over `level`. |
| Boss Abilities | `abilities` | `abilities=freeze,lock` | Every enemy floor uses these boss abilities (ids from `content/boss_abilities/`) instead of its own; `none` = it never acts. Every boss turn is printed as `[TestMode]   boss: …` |
| Boss Every | `boss_every` | `boss_every=1` | Moves between boss abilities (0 = the level's own) |
| Boss HP | `boss_hp` | `boss_hp=0.4` | Enemies start with this share of their HP (0 = full). Below 0.5 a boss with a phase 2 switches on its first turn; low values reach Revive and Colossus quickly. Boss rules (SHIELDED, ARMOUR, REFLECT, REVIVED!…) print as `boss:` lines too |
| Start Gold | `gold` | `gold=200` | Gold at the start of the run (to test the shop) |
| Board Seed | `seed` | `seed=42` | Same starting board on every floor |
| Move Limit | `moves` | `moves=99` | Override the level's moves ("god mode" for long tests) |
| Enemy Hp | `hp` | `hp=1` | Override enemy HP (`hp=1` = win on the first hit) |
| Score Target | `target` | `target=50` | Override the score goal |
| Auto Play | `auto` | `auto=greedy` | Bot plays: `random`, `greedy` (prefers big matches and the weakness), `script` (your AI script from the hub's AI Script tab, printed at the start; it also uses skills as the script says), or `off` |
| Auto Moves | `play` | `play=5` | Bot makes this many moves per level, then hands over to you. `play=` alone also turns the greedy bot on. 0 = until the level ends. |
| Move Delay | `delay` | `delay=0.1` | Seconds between bot moves |
| Auto Continue | `continue` | `continue=1` | Press To the Shop / New Run and leave the shop automatically |
| Auto Buy | `buy` | `buy=1` | With `continue=1`: buy the first offers you can afford in each shop |
| Bot Skills | `bot_skills` | `bot_skills=1` | The bot uses the mega-skill when ready, and one-target active skills in the last 3 moves (and after its last move). Without it, the bot presses End Floor when out of moves. |
| Game Speed | `speed` | `speed=4` | Speeds up everything (animations, timers, bot) |
| Force Result | `result` | `result=win` | End the floor straight away as a win (gold, then the shop) or a loss (Run Over) |
| Quit After Levels | `quit_after` | `quit_after=5` | Quit after this many level results |
| All Skills Unlocked | `skills` | `skills=all` | Unlimited charges of every active skill |
| Infinite Energy | `energy` | `energy=inf` | Mega-skill energy always full, refilled after each use |
| Mega | `mega` | `mega=time` | Equip the mega-skill whose id or name contains this (`meteor`, `time`) |
| Free Shop | `free_shop` | `free_shop=1` | Shop items and rerolls cost 0 |
| Give Upgrades | `give` | `give=line_striker,prism_core,rewind` | Own these tree upgrades at max level for this test (ids are the file names in `content/meta/upgrades/`), on top of Perm |
| Special Tiles | `specials` | `specials=10` | Scatter this many special tiles (line, bomb, prism) on every new floor, to try them without making the matches |
| Start Spirits | `spirits` | `spirits=thunderbird:2,kitsune` | Start the run with these Spirits (id or name, optional `:star` 1–3), as if bought: active slots first, then the den. Copies merge like in the shop |
| Spirit Shop | `spirit_shop` | `spirit_shop=1` | 4 Spirit offers per shop instead of 2 |
| Always Plant | `plant` | `plant=1` | Every active Colour Constellation is planted on every fresh board (instead of 25% each). Needs 3+ nodes in that region (e.g. `perm=all` or `give=`) |
| Second Mega | `mega2` | `mega2=time` | Equip this mega-skill in the second slot (needs the Second Slot node, e.g. `give=second_slot`) |
| Gold Tiles | `gold_tiles` | `gold_tiles=0.3` | 30% of new tiles are gold (and pay gold), without owning Gold Tile |
| Uncapped SP | `uncapped` | `uncapped=1` | No lifetime Skill Point cap |
| All Milestones | `milestones` | `milestones=1` | Every milestone counts as reached (the cap at its highest) |
| Reward Effects | `fx` | `fx=0` | Turn off floating score numbers, flying coins and counting labels (the numbers update at once) |
| Save Slot | `save` | `save=demo` | Test Mode always uses its own save file, `user://save_test.json`, never your real `save.json`. `save=demo` uses `save_demo.json` instead, so you can keep several test profiles. |
| Fresh Save | `fresh` | `fresh=1` | Delete the Test Mode save first (a brand-new player) |
| Skill Points | `sp` | `sp=50` | Set Skill Points to this (to try the upgrade tree) |
| Perm | `perm` | `perm=all` | Permanent upgrades: `saved` (default), `all` (every one maxed), `none` (ignore them) |
| Show Hub | `hub` | `hub=1` | Show the hub first. Without it, Test Mode jumps straight into a run (and back into a new one after Run Over). |
| Hub Tab | `tab` | `tab=ai` | Open the hub on this tab (the start of its name: `ai`, `records`, `const`…). Implies `hub=1` |
| All Rule Words | `words` | `words=1` | Every AI rule word and all 12 rule slots, without beating the bosses |
| AI Script | `ai` | `ai=shopper` | Play with a ready-made script from `content/ai_scripts/` (`specials`, `shopper`) instead of your saved one (not saved). With `auto=script`, Auto also shops; each shop action prints as `[TestMode]   shop: …` |
| Sound Effects | `sfx` | `sfx=0` | Turns off every sound effect (matches, specials, skills, mega-skills, boss intro and abilities, shop) |
| Visual Effects | `vfx` | `vfx=0` | Turns off the jelly tiles and the skill, mega-skill, Spirit and boss effects (flat, still tiles; no flying orbs, so bots run faster) |
| Divine Weapons | `weapons` | `weapons=brazier:3,key` | Own these weapons (id or part of it, `:tier`, default 5) and carry the first two. `weapons=all`: all ten at tier 5 |
| Materials | `materials` | `materials=500` | Set every region material to this amount, to try the Forge |
| Enchant odds | `enchant` | `enchant=1` / `enchant=0` | Every enchant works (1), or fails and breaks the weapon (0); in between = that chance. Default: the real odds with pity |
| Enchants | `enchants` | `enchants=brazier:swift+smite` | Give weapons enchants (`swift`, `smite`, `keen`); owns the weapon at tier 1 if needed |
| Puzzle pieces | `shards` | `shards=koi,thunder:5` / `shards=all` | Give a Spirit's whole picture (evolves it) or N random pieces; `all` evolves all six |
| Shard dust | `dust` | `dust=40` | Set shard dust (buys missing pieces) |
| Jigsaw | `jigsaw` | `jigsaw=koi` | Finish that picture and open its jigsaw at launch (with `hub=1 tab=spirits`) |
| Expedition | `exped` | `exped=volcano` | Start this expedition at launch (opens the region). Ids: `glacier`, `bamboo`, `clockwork`, `volcano`, `reef`, `sky` |
| All Regions | `regions` | `regions=1` | Every expedition region open |
| Floor Seconds | `floor_secs` | `floor_secs=2` | Seconds per background expedition floor (normal 20); the measured rate still counts 20 |
| Away Hours | `away` | `away=3` | Pretend the game was closed this long: offline rewards at launch (needs a running expedition, e.g. with `exped=`) |
| Watch | `watch` | `watch=reef` | Open the board on this region's trip with Auto on, like the Watch button |
| Early Finish | `early` | `early=1` | Turn on the Early finish setting for this session: a floor ends the moment its goal is met, mid-chain |
| First run | `first_run` | `first_run=short`, `first_run=endless` | A player's first run ends after the first boss. `keep` (default) follows that rule for the profile; `short` / `endless` force it |
| Daily Omen | `omen` | `omen=1` | Start straight into today's Daily Omen (an empty build; with `perm=all` the whole tree). `run=` sets another seed |
| Avatar | `avatar` | `avatar=ask`, `avatar=random`, `avatar=classic` | The avatar maker. Test Mode doesn't ask by default (`keep`); `ask` opens it as for a new player, `random` rolls an avatar, `classic` is the wizard |
| Unlocks | `unlock` | `unlock=all` (default in Test Mode), `unlock=none`, `unlock=upgrades,forge` | Which features are open (Unlocks.FEATURES: upgrades, constellations, expeditions, ai_script, forge, spirits, presets). `none` is a new player's progression, with lessons. Features Test Mode opens get no lesson. `all` also completes every achievement (tree regions and Spirits open) |
| Replay Lessons | `lessons` | `lessons=1` | Play every tutorial lesson again, even ones seen and for features `unlock=` opened |
| Language | `lang` | `lang=zh` | Play the Chinese version (as the `/CN` web build does with its `cn` feature). Works outside Test Mode too. Use its own `save=` if you like: the language isn't saved |
| Cleared Regions | `cleared` | `cleared=all`, `cleared=glacier,reef` | Mark expedition regions as cleared by hand, so they can be farmed and show their presets (`exped=` and `watch=` clear their own region) |
| Sample Presets | `presets` | `presets=1` | Sample farming presets: saved scripts "Shopper" and "Specials", builds "Current" and "Everything" (every node maxed), a set "Demo" |
| Import Save | `import` | `import=/Users/me/Downloads/save.json` | Import this save file into the test slot when the hub opens (like Export / Import save in the hub's Esc menu, without the dialogs) |
| Export Save | `export` | `export=/tmp/out.json` | Write the profile to this file when the hub opens |
| Open Menu | `menu` | `menu=1` | Open the pause / settings menu at launch (in a run, or in the hub with `hub=1`) |

The level `.tres` files are never changed. Test Mode works on a copy of each level. `skills=all` also unlocks every locked skill for the run.

Try the upgrade tree with plenty of Skill Points, on a throwaway profile:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 save=tree fresh=1 sp=100
```

Play as a fully upgraded player:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- perm=all
```

### Recipes
The avatar maker as a new player sees it (or tap the avatar in any hub):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 avatar=ask
```

Play as a brand-new player (everything locked, every lesson):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 unlock=none save=newbie fresh=1
# The Chinese version
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 lang=zh
```
Every feature open, every lesson again (walk through all the hub lessons):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 lessons=1 regions=1 cleared=all
```

Clear a region by hand (Auto locked; the summary says "Region Cleared!"), then see it farmable:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 tab=exped regions=1
```
Spirit hover cards in the shop and the run (rest the pointer on a Spirit):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- spirits=koi,thunderbird spirit_shop=2 gold=500 result=win
```

See farming presets with sample data (Expeditions tab: Farm with, Sets…; Upgrades: Builds…; AI Script: Saved scripts…):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 tab=exped regions=1 cleared=all presets=1
```

Move a profile between slots (or check a file a player sent you): export one, import it into a fresh slot:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 export=/tmp/my_save.json
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 save=copy fresh=1 import=/tmp/my_save.json
```

Open the pause menu (Esc) at launch, and play with Early finish on so floors end mid-chain:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- menu=1 early=1 auto=script delay=0.6
```
Settings are saved with the profile, so Test Mode's save slot keeps its own settings and slider changes here never touch your real ones.

Fight the golem right away, and win on the first hit:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=golem hp=1
```

See every boss overlay at once (ice, stone, slime, bombs, chains, Color Lock), one per move, on a boss that won't die:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=golem abilities=freeze,petrify,ooze,bomb_spawn,lock,color_lock boss_every=1 hp=5000
```

See the Phase 5b board marks (fire, fog) and the HP-bar statuses on an armoured boss that can't drop below 1 HP until a big hit:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=titan abilities=burn,fog,armour,colossus,revive boss_every=1
```

Jump straight to a boss's phase 2:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=herald boss_hp=0.45
```

See the Expeditions tab after "3 hours away", with every region open and the Glacier running:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- tab=exp regions=1 exped=glacier away=3
```

Watch a Volcano trip on the board:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- watch=volcano regions=1 delay=0.4
```

Watch a whole run on Auto with the example shopping script (it shops and goes on by itself):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- auto=script ai=shopper delay=0.4
```

Write an AI script with every word unlocked, then watch it play:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- tab=ai words=1
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=golem auto=script delay=0.6
```

Watch the bot play the slime level at double speed:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=slime auto=greedy speed=2
```

Let the bot set up 5 moves, then take over yourself:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- level=4 play=5
```

Check the "MEGA READY" effects:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- energy=inf
```

Check the Run Over panel on floor 4:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- level=4 result=lose
```

Try every skill, as often as you like, with the mega always ready:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- skills=all energy=inf
```

Check the out-of-moves phase (1 move, unreachable target, the bot makes the one move):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- target=99999 moves=1 play=1
```

Go straight to a shop with plenty of gold:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- result=win gold=300
```

See Colour Constellations on every board (Ruby's T and Great T, Sapphire's Triad and Rainbow), and the streak / sequence readout under the energy bar:
```
/Applications/Godot.app/Contents/MacOS/Godot --path . -- give=blast_core,shrapnel,chain_detonation,shape_forge,line_striker,special_combos,sequence_sight,triad,spectrum_gold,chromatic_charge,prism_nova,unlock_recolor plant=1
```

Try the 4d-2 keystones: two mega-skills, lots of gold tiles, and recipes, Afterglow and Royal Flush on top:
```
/Applications/Godot.app/Contents/MacOS/Godot --path . -- give=second_slot,echo,overcharge,recipe_book,afterglow,chain_gold,momentum,royal_flush,tunnel_vision,deep_hue,monochrome mega2=time gold_tiles=0.3
```

Look at the hub's Constellations tab and the new tree with some regions owned:
```
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 fresh=1 sp=40 give=blast_core,shrapnel,chain_detonation,monochrome,deep_hue,treasury
```

Try a Spirit combo, then visit a shop full of Spirits:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- spirits=kitsune:3,dragon,shapeshifter spirit_shop=1 gold=300
```

Replay exactly the same run (boards and shops) to chase a bug:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- run=1234
```

Soak test: the bot plays a whole run non-stop at 10× speed, with no window: it shops, uses skills, and quits after 10 floors:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -- auto=greedy continue=1 buy=1 bot_skills=1 speed=10 delay=0.05 quit_after=10
```

### Adding options for new features
Each new system should add its test switch here:
1. Add an `@export` to `data/test_mode_config.gd` (with a `##` comment, which becomes its Inspector tooltip).
2. Add its command-line name to `ARG_TO_PROPERTY` in `autoload/test_mode.gd`.
3. In the feature's code, check `TestMode.active and TestMode.config.<option>`.
4. Add a check to `tests/test_mode_test.gd` and a row to the table above.

---

## 2. Automated tests

Run from the project folder. Each prints `PASSED` and exits with code 0 when everything works. The scene tests stop themselves after 60 seconds if something hangs.

Pure logic (fast, no scenes):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_board_model.gd
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_level_session.gd
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_run_and_skills.gd
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_meta_and_save.gd
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_special_tiles.gd
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_spirits.gd
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_bosses.gd
```

Real scenes (animations sped up):
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tests/board_scene_test.tscn
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tests/game_flow_test.tscn
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tests/test_mode_test.tscn
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tests/hub_test.tscn
```
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tests/board_rules_test.tscn
```

| Test | Covers |
|---|---|
| `test_modes_and_achievements.gd` | Generated floors (same seed same floors, bosses unchanged, in range, harder deeper); the first run's end; the Daily Omen (seeds, the build and its budget, no weapons or evolutions, weapon offers and tier, the saved result); achievements (gates, counting, bests, saving, old saves, owned nodes); Spirit gates and the shop; fractional energy, Strike pacing, the Bomb unlock, the difficulty dials, the Skill Point cap |
| `test_fonts.gd` | Every character in the game's scripts and scenes, and in the Chinese table, can be drawn without system fonts (as on the web), by the built-in font, the bundled symbol font or the Chinese subset font; the symbol font is added once; the logo files (English and Chinese), app icon and loading screen settings |
| `test_lang.gd` | The Chinese translation layer: exact lookups, `%d` / `%s` / `{name}` patterns (numbers carried over, `%s` translated in turn, `{1}` reordering), lines, separators, symbols at the edges, full-width punctuation, names joined from known words, misses recorded; the table loads and every entry keeps its placeholders |
| `test_board_model.gd` | Matches, swaps, gravity, refill, shuffles, 300 random moves, determinism |
| `test_level_session.gd` | Score, moves, damage, weakness, win/lose, energy meter; NumberText.score (in full below 1M, scientific "1.73e7" from 1M, rounding up to the next power, negatives) |
| `board_scene_test.tscn` | Board animations stay in sync with the rules; invalid swaps; locking; restarting |
| `test_run_and_skills.gd` | Floors and loop scaling, run seeds, gold rewards, upgrades and stats, the shop, every skill effect, the bot's skill targeting |
| `test_meta_and_save.gd` | Save file (atomic write, backup, corrupt file, migration), buying upgrades and requirements, perks, Skill Points, history, save round trip, perks inside a run, chain upgrades, shop price scaling |
| `game_flow_test.tscn` | A run through the real scene: skills (charges, cancel, refusal, mega), win → shop → next floor, restart, a boss turn after each move (Drain) that can end the floor, lose → Run Over (Skill Points saved) → new run, looping floors; a bought item leaves the shop list (a sold-out line when all are bought); Spirit hover cards (every star, the current one marked, own tooltip, brighten on hover); the first floor plays the How to play lesson (pointing at the board, waiting for a match); no Auto button before the AI Script; Run Over lists what's new; the HUD shows the player's avatar and name |
| `hub_test.tscn` | Upgrade tree layout (no overlaps, arms point outwards), SP and cap labels, tapping nodes, details panel, buying spends and saves SP, locked → unlocked, pan/zoom limits, Records; Phase 7: the enchant dialog (odds, break warning, success, a break), the Hall view, a region's own weapon toggle, buying a puzzle piece by clicking, a jigsaw played to the end (best time, daily reward); farming presets: Saved scripts… (save, list, load), Builds… (save, load), the Farm with pickers and Sets… on a card, the farming region re-measured, the trip plays the region's script, Delete asks once more; an uncleared region shows only "Clear it by hand" and can't be farmed; unlocks: a new player sees only the welcome text and the next unlock, a feature opening shows its tabs and plays its lesson (Next, Skip, one after another, once each; a toast with the tutorial off), a run's news shows in the hub; the avatar maker: opens first for a new player (no Cancel), picking a part, Done saves the avatar and name (the hub updates), tapping the avatar opens it again, Cancel changes nothing |
| `test_special_tiles.gd` | Special tiles: stored with the colour, moved by swaps / gravity / rotation; made by 4, L / T and 5 matches; blasts and chains; prism; every combo; Shape Forge counting; diagonal moves; 30 random games with every rule on |
| `test_constellations.gd` | Phase 4d: regions (no requirement crosses between colours, every colour region reaches 6 nodes, layout wedges), spawn chance and weights, Lucky Fall and Tunnel Vision refills, every constellation pattern planted one swap away (never a ready match) on 20 boards, 5-colour floors drop the least-invested colour, Chain Detonation and Shrapnel, colour streaks / sequences / Steadfast, every tree mechanic node through SpiritRunner, the 4d-2 keystones (gold tiles in the board model and their payout, Afterglow, every recipe, Kaleidoscope, Royal Flush, Second Slot shop and slots), Overcharge, Bargain / Lucky Shop / tag boost odds, SP cap and milestones, respec, the v1 → v2 save migration (refund, legacy cap) |
| `test_ai.tscn` | Phase 6a: starting words, what each boss and milestone teaches, `words=all`; rule slots (2, +1 per boss up to 9, +1 for floor 20); bosses beaten and the script survive saving, old saves get the Golem / Wyrm from their milestones; scripts load cleanly from bad or old JSON (unknown words dropped, at most 2 conditions); every condition; colours by name on floors with fewer colours; every move action picks a move that does what it says (30 random boards), impossible or false rules fall through to greedy; skill rules (default script, `use nothing`, a named skill); RunSimulator is deterministic and a different script plays differently. Phase 6b: no shop rules = the old simulator shop exactly; leave; every shop condition; reroll, buy the rarest, buy upgrades, promote, sell; an endless free reroll stops at 40; shop words and saving; the simulator shops with the rules |
| `vfx_test.tscn` | Visual Effects pass: a tile at rest only breathes; falling stretches it, landing squashes it, it settles; sliding stretches it sideways; poke() wobbles it; selected tiles bounce; jelly off keeps it still. Every Vfx effect (ring, rays, flash, bolt, slam, burst, orb) frees itself, fly() waits for the orb to land, and effects off makes nothing. Special tiles: every blast gets its beam, only the first 3 in a wave get lightning, bombs get shockwaves and embers, and it all cleans up. Sound: all 23 sounds load, a repeat within 45 ms is skipped, sound off plays nothing, cascade pitches climb, every blast kind and boss ability has a sound, a wave plays one sound per blast kind, a skill plays its cast and hit; in the shop, spending plays the buy sound, a second copy of a Spirit plays buy then merge, getting gold plays sell, a move plays the tap, and nothing changed plays nothing |
| `test_weapons.gd` | Phase 7a and 7b: the 10 weapon files (unique ids, a real counter, 5 tier texts, icon, two region materials, one weapon per counter, every region boss answered); Counters (no weapons = no change, best tier wins, trimming); inside the boss rules: Freeze / Lock / Ooze / Burn / Fog trimmed, thinner ice, "blocked" text, Heal and Regenerate cut, Colour Lock shortened or gone, slow fire (and Rewind), Revive / Reflect / Ward countered, Starpiercer crits only vs Colossus or armour and pierce armour at tier 5; crafting, upgrading to 5, spending, carrying 2, perks and run sessions get the counters; saving, old and broken saves; boss material drops for every run boss; 7b: enchant odds (60/40, +10% pity, capped), costs, adding (each kind once, 2 at most), breaking (tiers, enchants, loadout slots gone; pity kept), Keen raises the tier, Swift and Smite in fights (3 a floor, kept by Rewind, Smite never kills), the Hall (best record kept after a break, score, card text), region loadouts, saving all of it |
| `test_puzzles.gd` | Phase 7c: the six puzzle Spirits (region, square picture, story, evolved name and text, buyable in runs), piece shapes, the puzzle book (new piece, duplicate → dust, buying with dust, finishing evolves, perks carry it), drops (Elite corners always, boss edges ~50%, floor middles ~5%), the jigsaw record (best time, one reward a day), saving and old saves, every evolved rule vs the plain Spirit (Thunderbird, Salamander, Koi, Jade Rabbit, Ouroboros, Bai Ze), Shapeshifter copies the plain form |
| `test_expeditions.tscn` | Phase 6c: idle-reward arithmetic (rate, time away, clock set back, 12 h cap); six regions with their own boss, material, background and a new Elite ability; trip floors (boss, Elite, regular floors), rewards, opening by beating the boss; background floors pay and log, trips are measured (last 5), saved as they come; offline pay, report once, clock protection, no expedition no pay; saving and old saves; Watch pauses and pays; the Expeditions tab (cards, Start, Stop, Welcome back); regions must be cleared by hand before farming (saved; old saves count regions they already farmed) |
| `test_bosses.gd` | Phase 5a: chain / bomb bits keep colour, special and gold; pinned tiles can't swap (chain, ice, stone, Color Lock); stone doesn't match, ice does but is shielded; one hit per wave on and next to a match; slime scores nothing and is cleaned; gravity and refill around ice and stone; bombs and Color Lock count down; shuffle / rotation / copy keep overlays; a stuck board frees its pins; BossState turn order, intents, every ability, Heal vs a weakness hit, snapshot / restore; 40 random boards × 25 boss turns stay full and playable. Phase 5b: fog and fire overlays (3-bit kinds, fog clears around a cleared tile, fire stacks, burns and jumps, any hit puts it out, burning tiles score nothing); every damage rule (Shield, Ward, Armour pips and breaks, Reflect, Colossus, Revive, Weakness Shift); turn rules (shield / ward count down, fog area, burn timing, Regenerate and its weakness block, passive-only bosses); the charging attack, interrupts and Spirit silencing; phase 2; Rewind of the new state; all 9 bosses' content; 30 random boards × 30 turns of every 5b ability. 8h: traps (spring on any clear, cost moves on the boss's turn, a Strike disarms, a Bomb doesn't, fall with their tile, copies and snapshots keep them); the Doom Clock name; weak-colour targeting; Backlash (heal, hurried turn); the danger ranking and the seeded boss order (first boss among the 3 easiest, last among the 3 hardest, first run keeps the hand-made order) |
| `test_spirits.gd` | Spirits: content (16, icons, texts), slots and den, merging (★1+★1, chains, slot kept), no active duplicates, selling, moving, shop offers and rarity odds, depth pricing, Shapeshifter copying, and every Spirit's effect |
| `board_rules_test.tscn` | Phase 4b in the real scene: 4-in-a-row → Strike, L → Bomb, 3-chain move, Line Striker tiles, prism swap, a Strike setting off a line tile, Free Swap 1 and 2, Diagonal Swap, Rewind (tiles, moves, score), Insight hint |
| `test_avatar.gd` | The avatar: every part grid is 16×16 with known letters; the classic wizard and custom pictures (sizes, backgrounds, the colours used, kept until a part changes); picking parts, Random, names; the save round trip, an exported save, broken data, old saves (the wizard, no asking) and new ones (asks) |
| `test_unlocks.gd` | Unlocks: each feature's rule (first run, 3 nodes in one coloured branch, 2 bosses, a region cleared, a material, a shard; presets need the other three), unlock order, features stay open, the save round trip, old saves (what they earned opens, lessons seen), new ones (all closed); run news (records, milestones, unlocks; none on the first run or a worse run) |
| `test_presets.gd` | Farming presets: names (trimmed, length, 20 at most, replacing), saved scripts are copies, a region's script, deleting a script or build clears it from regions and sets; loading a build (respec + rebuy, requirements in any order, nodes outside refunded, short of SP: a part and what's missing); the "as if" farming build (your tree and SP unchanged, limited by the SP you own, only that region); a region's weapons; sets (save, empty, describe, load, weapons you no longer own, delete); the save round trip and broken data |
| `pause_menu_test.tscn` | Settings: defaults, saved automatically with the profile and loaded back (a dragged slider saves once it rests, or on flush), old settings.cfg read in, SFX / Music buses (volume → dB, 0 mutes), particle size and amount (0 = none), visual-effect size (150% rings, 0% = off), old on/off value migrated, saved and loaded, unknown keys ignored, Reset; Export save / Import save (the whole profile with settings, bad files refused and nothing changed, progress and settings restored, the old profile kept as `_before_import`, offline time reset, the hub menu's Save section asks before replacing, no Save section in a run); Esc opens the menu and pauses, the menu draws above every other layer (frozen score / gold pop-ups), Resume unpauses, End run is offered; Early finish (off, goal not met, on) and a real swap that stops after one wave and wins; End run counts a lost run, pays Skill Points, unpauses, starts fresh; the Tutorial switch and Replay tutorial |
| `test_mode_test.tscn` | Option parsing, floor/boss selection, run seed/gold/mega/free shop, overrides, the bot winning, infinite energy; unlock= and lessons=; avatar= |

Scene tests call `TestMode.reset()` first, so a ticked `test_mode.tres` can't affect them, and point `SaveManager` at a throwaway file (`SaveManager.use_path(...)`), so they never touch your progress.

**Why two kinds?** `-s` runs a script without loading autoloads (`EventBus`, `TestMode`), which is faster but only works for code that doesn't use them. Anything touching the game's scenes runs as a `.tscn`.

---

## 3. Balance simulator

Plays every level 300 times with a random bot and a greedy bot (the same bots as Test Mode, in `core/ai/move_picker.gd`) and prints win rates:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tools/balance_sim.tscn
```

Re-run it after changing a level's moves, target or HP. It plays each level file as written, without skills, upgrades or floor scaling. Current greedy-bot win rates: First Steps 90%, Full Spectrum 28%, Slime Pit 51%, Tight Quarters 49%, Stone Golem 25%, Frost Wyrm 14%.

### 3b. Run simulator

Plays 300 whole runs (floor scaling, gold, shop, skills, mega-skills) with a bot that makes greedy moves, uses the mega-skill when ready and one-target skills near the end of a floor, and buys whatever it can afford. Prints how many runs reach and clear each floor:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tools/run_sim.tscn
```

Options after `--`: `runs=300`, `max_floor=15`, `skills=0` (never use skills), `shop=0` (never buy), `perm=all` (every permanent upgrade maxed), `perm=all-chain_refund,interest` (all except those), `perm=scholar,capacitor` (only those), `spirits=0` (never buy Spirits), `spirits=kitsune:3,dragon` (every run starts with these). For example, to see how a run goes with no help at all:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tools/run_sim.tscn -- skills=0 shop=0
```
Test Mode prints a warning that it is ignoring these options; that's expected.

**Progression mode.** `meta=45` plays a new player's first 45 runs in a row, averaged over `players=8`: after each run the Skill Points are added and spent (cheapest available upgrade first). It prints the median floor per run number and how many upgrade levels were owned. It's slow (several minutes), so run it in the background:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tools/run_sim.tscn -- meta=45 players=8 max_floor=20
```

Targets: without permanent upgrades, most runs end on floor 1 or 2 and about 1 in 4 who reach the first boss beat it; with every upgrade maxed, the median run ends around floor 12; the whole tree takes roughly 27 runs (see `docs/PHASE4_WALKTHROUGH.md`). `tools/run_sim.gd` copies the rules from `Game` and `BoardController` without animations, so keep it in step when those rules change.

---

### Comparing AI scripts

`tools/ai_compare.tscn` plays the same seeds with several AI scripts (the starting "idle" script, hand-written ones, an optional random search). `meta=N` plays new players' first N runs, spending Skill Points between runs, which shows how much a script speeds up progress:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tools/ai_compare.tscn -- meta=12 players=30 max_floor=20
```
`set=shop` compares shop scripts instead (each on top of "make specials"). `only=text` runs only the scripts whose name contains it. Other options: `runs=`, `tree=0,0.5,1` (fixed upgrade levels as a share of the tree), `search=N` (random scripts), `idle_only=1`, `verbose=1`.

## 4. Screenshots and clips (Movie Maker)

Godot can record every frame to PNG files. Combine it with Test Mode to capture exactly the moment you want:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . --write-movie /tmp/shots/frame.png --quit-after 90 --resolution 540x960 -- boss=slime play=1
```

- `--write-movie` saves `frame00000000.png`, `frame00000001.png`, … at 60 frames per second of game time. The folder must exist.
- `--quit-after 90` stops after 90 frames (1.5 seconds).
- Use a `.avi` file name instead of `.png` to get a video.
