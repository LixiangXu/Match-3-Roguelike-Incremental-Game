# Match-3 Roguelike Incremental: Design

Godot 4.8 (GDScript) match-3 game with a roguelike run loop, permanent meta-progression and late-game incremental systems. Solo hobby project.

---

## 0. Decisions so far

| Topic | Decision |
|---|---|
| **Design rule** | **Mechanics first, stats second.** Every skill, spirit and colour-region upgrade must change *what you do or what happens* on the board (a new rule, trigger or option). Numbers (+%, +1) only scale a mechanic through its ranks or stars. Pure stat upgrades live in one place: the General part of the tree. |
| Engine | Godot 4.8 stable, standard build (not .NET), Compatibility renderer |
| Players | **Guest only, offline.** No accounts, no login, no server for now. |
| Saves | Local JSON in `user://save.json`. On desktop that's the Godot user-data folder; in a web build it's the browser's storage (IndexedDB). |
| Online features | Deferred to "Future" (section 8). Gameplay code must not depend on them. |
| Platforms | Desktop (run from the editor) first, then a web build on GitHub Pages |
| Screen | Portrait, 900×1600 design size (was 720×1280 before the 12×12 board), window shown at 1080×1920 (shrunk to fit the screen) |
| Grid | 12×12 (was 8×8 until Phase 6c), 6 colors (to be tuned once playable) |
| Invalid swap | Bounces back. The Free Swap upgrade lets it stay. |
| Shaped matches | Every 2nd 4-in-a-row earns a Strike charge; with the Bomb node, an L / T earns a Bomb charge (Strike and Bomb aren't sold in the shop). A cascade reaching its 3rd wave gives +1 move. |
| Special tiles | Not in the base game. Tile Forge upgrades make shaped matches leave special tiles instead (section 4). |
| Level goals | Both kinds exist: **score target** levels and **enemy HP** levels (damage from matches). Each `LevelData` picks one; bosses always use HP. Score is tracked on every level for records and currency. |
| **Loot** | **No generic equipment.** Bosses and expeditions drop materials and puzzle shards. Materials craft **Divine Weapons**, and every weapon counters specific boss abilities (section 6b). |
| **Idle play** | A **rule-list AI** you program (section 6c). Idle expeditions farm materials; active runs stay the best source of unlocks and rewards. |
| Art | Placeholder shapes in distinct colors (pixel-art style). Each `TileTypeData` has an optional texture slot for real pixel art later. |

---

## 1. Development roadmap

| Phase | Goal | Playable result |
|---|---|---|
| **0. Setup** ✅ | Godot project, folders, git, `EventBus` autoload | A scene that runs |
| **1. Core match-3** ✅ | Grid model, swap, match detection, gravity, refill, cascades, board state machine, score | An endless board you can play |
| **2. Levels** ✅ | `LevelData` resources (moves limit, score target or enemy HP with a weakness color, board size, color count), win and lose screens, balance simulator, enemy avatars with weakness icon and hit effects, tile-clear particles, player avatar with mega-skill energy bar (fills, no spending yet), Test Mode | 5 hand-made levels |
| **3. Roguelike run** ✅ | Seeded run (`RunState` + `RunManager`), floors that loop harder after the 5 hand-made levels, gold rewards, shop between floors (skill charges, upgrades, mega-skill swaps, rerolls), 5 active skills (Strike, Bomb, Color Burst, Recolor, Long Reach), 2 mega-skills (Meteor, Time Stop) spending the energy meter, 7 temporary upgrades, permadeath, a boss fight every 3rd floor (Stone Golem, Frost Wyrm) with a banner and bonus gold. Test Mode: run seed, start gold, mega choice, auto-buy, bot uses skills. | A full run from start to death |
| **4a. Meta-progression and local save** ✅ | Hub scene (main scene), Skill Points from runs, 19-node permanent upgrade tree (Supply, Arsenal skill unlocks, Engine, **Chain Master**, **Mega**), `SaveManager` + `SaveFile` (atomic writes, backups, schema migrations), lifetime stats and best runs, progression simulator, balance pass | Progress survives restarts |
| **4b. Board-changing upgrades** ✅ | Strike / Bomb charges from 4-in-a-row and L / T matches, +1 move per 3-chain, Tile Forge branch (Shape Forge, Line Striker, Blast Core, Prism, Special Combos) and Hands branch (Free Swap, Diagonal Swap, Rewind, Insight) as tree nodes | Special tiles on the board |
| **4c. Spirits (Mythical Beasts)** ✅ | In-run Jokers: shop row, 3 ordered active slots + 4-slot inventory, merge 2 → 1 (same star) up to ★3, sell, rarity, Shapeshifter, base × mult scoring with a low ×1.25 chain step (Spirits raise it), HUD trigger feedback, Test Mode `spirits=` (section 5b) | Runs that snowball differently each time |
| **4d-1. General + Colour Constellations** ✅ | Rebuild the tree: General ring (stats, Luck & Gold) and six colour archetype regions; colour spawn chance 16.7% → cap 25%, constellations at any 3 / 6 nodes (board patterns, cap 50%), constellation pages, SP cap that grows with milestones, free respec, save migration with SP refund (section 4) | Builds you choose and re-choose |
| **4d-2. Region keystones** ✅ | Recipe Book, Second Slot, Afterglow, Royal Flush, Kaleidoscope, Gold Tile | Deeper build-arounds |
| **5a. Board-control bosses** ✅ | Overlay layer (chains, Color Lock, ice, stone, slime, bomb timers), boss turn after each move with an **intent** shown in advance and a red telegraph, 9 abilities, 4 bosses: Stone Golem, Frost Wyrm, Slime King, Clockwork Tyrant (section 6, "As built") | Bosses that change the board |
| **5b. HP-rule bosses** ✅ | Fog, Weakness Shift, Shield, Burn, Revive, Regenerate, Reflect, Colossus, Armour, Ward, Charging attack, 50% HP phases; 5 bosses: Shadow Mage, Ashen Roc, Mirror Serpent, Mountain Titan, Storm Herald (section 6, "As built (Phase 5b)") | Bosses you plan around |
| *5 (whole phase, for reference)* | Board **overlay layer** (lock / ice / stone / fog / slime / burn / bomb timers), boss abilities on turn timers with **intents** shown in advance, armour / ward / reflect / heal / revive / burn / huge-HP bosses, two counters per boss (section 6) | Bosses you plan around |
| **6a. Rule-list AI for moves and skills** ✅ | `IF condition [AND condition] → action` scripts for skills and moves, played by the HUD's **Auto** button; the hub's **AI Script** tab; rule slots (2 → 12) and rule words taught by bosses and milestones; "Test this script" on simulated runs (section 6c, "As built (Phase 6a)") | The game plays itself the way you taught it |
| **6b. Shop rules** ✅ | A third rule list for the shop (buy, merge, sell, move Spirits, buy items, reroll, leave); Auto plays whole runs: result panel → shop → next floor; example scripts in `content/ai_scripts/` (section 6c, "As built (Phase 6b)") | Whole runs on Auto |
| **6c. Expeditions and idle rewards** ✅ | Six expedition regions (each with its own pixel-art background, boss, Elite and material) farmed in the background by your AI script, a Watch mode on the board, offline rewards from measured rates (section 6c, "As built (Phase 6c)") | Progress while away |
| *6 (whole phase, for reference)* | Rule-list AI (`IF condition → DO action`) for moves, skills and the shop; rule slots and rule words as progression; "Test this script" simulation; expedition map regions with their own resource and boss; offline rewards from measured rates (sections 6c, 3) | The game plays itself the way you taught it |
| **Visual Effects pass** ✅ | Jelly tiles (3D shading, spring squash and stretch, breathing, ripples), skill orbs and impacts, mega-skill flash / rays / shockwave / name slam / shake, Spirit orbs from their cards, boss lunge and orbs with ability-styled impacts (docs/VFX_WALKTHROUGH.md) | Juice |
| **Sound effects** ✅ | Generated placeholder sounds (tools/audio/make_sfx.py) for matches (a note higher per cascade wave), special made, line / bomb / prism blasts, skills (cast and hit), mega-skills (charge and boom), boss intro, boss cast and six ability-landing styles, shop buy / sell / reroll / Spirit merge / move; `Sfx` autoload with a voice pool, repeat gap and master limiter (docs/VFX_WALKTHROUGH.md §7) | Sound |
| **7a. Divine Weapons** ✅ | Ten weapons that counter boss abilities (tier 1 → 5: 30% → fully), crafted and upgraded in the hub's Forge tab from region materials (another region's than the boss they beat), 2 carried into runs and expeditions, a `Counters` object the boss rules ask, run bosses drop their region's material, HUD badges and pop-ups (section 6b, "As built (Phase 7a)") | Farmed materials make hard bosses easier |
| **7b. Enchanting and the Hall of Weapons** ✅ | Risky enchanting (Swift, Smite, Keen; 60% / 40%, a failure breaks the weapon, +10% pity per weapon kind), the Hall of Weapons with shareable cards, a weapon loadout per expedition region (section 6b, "As built (Phase 7b)") | Risk and records |
| **7c. Spirit puzzles** ✅ | 4×4 story pictures for six Spirits (one per region), pieces from expeditions (Elite corners, boss edges, rare middles), shard dust buys missing pieces, a finished picture evolves its Spirit (a new rule in runs) and is a playable jigsaw with a best time and daily reward (section 6d, "As built (Phase 7c)") | Long-term goals for Spirits |
| **Pause / settings menu** ✅ | Esc pauses a run (or opens Settings in the hub): master / sound-effects / music volume (audio buses; music is a placeholder until there is music), particle size and amount, screen shake, visual-effect size (0 = off), **Early finish** (a floor ends the moment its goal is met, mid-chain), End run (counts as a lost run: Skill Points and everything collected are kept), Quit game (saves first). Settings are part of the player's profile (the save file's `settings` section) and save automatically on every change (docs/SETTINGS_MENU_WALKTHROUGH.md) | Comfort options |
| **8a. Web build and guest saves** | Web export preset (single-threaded, works on GitHub Pages), guest mode: the profile with its settings kept in the browser's own storage (IndexedDB) in a folder of its own, persistent storage requested; Export save / Import save to and from a local file in the hub's menu (docs/WEB_RELEASE_WALKTHROUGH.md) | Playable in a browser |
| **8b. Farming presets** ✅ | Named saved AI scripts (AI Script tab) and upgrade builds (Upgrades tab: load = free respec + rebuy); each expedition region farms with its own build (as if it were your tree, limited by the SP you own; your tree doesn't change), script and weapons; sets save a region's whole preset to load into any region; a changed preset re-measures the region's rate (docs/FARMING_PRESETS_WALKTHROUGH.md) | Farm each region your way |
| **8c. Polish** ✅ | An expedition region must be cleared by hand once (Auto locked) before the AI may farm it or it shows a preset; bought shop items leave the list; Spirits show a hover card (every star, the current one marked, its evolution) in the shop and the run (docs/POLISH_WALKTHROUGH.md) | Earn your farms; a cleaner shop |
| **8d. Unlocks and tutorial** ✅ | Features open one by one: Upgrades and Records after the first run, Constellations after 3 nodes in one coloured branch, Expeditions after 2 bosses, the AI Script (and Auto) after clearing a region by hand, the Forge after a material, Spirit puzzles after a shard, farming presets once those three are open. A tutorial teaches the board, shop and first boss in the first run, then each feature as it opens (Settings: Tutorial on/off, Replay). After every run, a "New!" list: records, milestones, unlocks (docs/TUTORIAL_WALKTHROUGH.md) | Learn the game a piece at a time |
| **8e. Player avatar** ✅ | A new player makes their hero first: a name, the classic wizard or an avatar built from parts (outfit, headwear, face, held item) and colours (outfit, skin, hair, accent, background shape and colour), drawn as 16×16 pixel art. Tap the avatar in the hub to change it. Saved in the profile, so export and import carry it (docs/AVATAR_WALKTHROUGH.md) | Make the hero yours |
| **8f. Logo and web symbols** ✅ | A pixel-art logo: three gems in a match in front of a sword on a purple tile (app icon, browser tab icon, loading screen), plus a wordmark version. A small bundled symbol font so ▶ ★ ✓ ⚔ 🔒 and friends show on the web (docs/LOGO_AND_FONTS_WALKTHROUGH.md) | Looks finished, everywhere |
| **8g. Run modes and achievements** ✅ | The first run ends after the first boss; later runs generate their floors from the seed; Enter seed; the **Daily Omen** (a shared daily seed, an 80-point build for the day, Divine Weapon picks after bosses, one scored try). **Achievements** from lifetime counters open the tree's colour regions and rings and the shop's Spirits. Bomb unlocked by a Ruby node. Phones: a Menu button, long-press tooltips. Balance: slower energy and Strikes, bosses ×1.3, targets ×1.2, Skill Point cap 195 (docs/MODES_AND_ACHIEVEMENTS_WALKTHROUGH.md) | Every run different; a reason to come back each day |
| **8h. Fiercer bosses** ✅ | Chains, Freeze, Petrify and Trap aim half their tiles at the boss's weak colour. **Trap**: clearing a trapped tile costs moves; only a Strike clears it safely. Bomb Spawn shown as the **Doom Clock**. **Backlash** (passive): each skill you use heals the boss and hurries its next ability. **BossDanger** scores each boss (HP per move, ability weights × how often it acts, passives); generated runs meet the bosses roughly easiest first, jittered by the seed (docs/MODES_AND_ACHIEVEMENTS_WALKTHROUGH.md section 9) | Bosses that push back, and a difficulty curve that still varies |
| **8. Polish and web release** | Balance, juice (particles, sound), web export to GitHub Pages | A public link to play |
| **Future** | Accounts, cloud saves, leaderboards (section 8) | |

---

## 2. Client architecture

### Core rule: keep the board's logic separate from how it's drawn

```
BoardModel (plain GDScript, no nodes)   ← deterministic, seeded, can be tested
   │  returns plain data: lists of matches, falls, spawns
   ▼
BoardController (state machine, input)  ← decides what happens next
   ▼
BoardView (Node2D)                      ← plays changes back as tween animations
```

This split helps three later features:
- **The AI solver** can try thousands of moves on copies of `BoardModel` without animating anything.
- **Skills** only change the model. The view animates the result.
- **Replays and checks:** with a seed and a list of moves, a run can be replayed exactly.

### Folder structure

```
res://
├── autoload/            # global singletons (Project Settings → Globals → Autoload)
│   ├── event_bus.gd
│   └── test_mode.gd     # later: run_manager, meta_progression, save_manager
├── core/
│   ├── board/           # board_model.gd: pure rules, no nodes
│   ├── level/           # level_session.gd (moves, score, HP, win/lose), energy_meter.gd
│   └── ai/              # move_picker.gd: random and greedy bots
│                        # later: stats/, rng/, solver/
├── data/                # Resource *class* definitions (.gd)
│   ├── tile_type_data.gd
│   └── level_data.gd       # later: skill_data + effects/, upgrade_data, …
├── content/             # Resource *instances* (.tres): the actual game data
│   ├── tiles/           # one .tres per tile color
│   ├── levels/          # regular floors: level_01.tres … level_04.tres
│   └── bosses/          # boss floors: stone_golem.tres, frost_wyrm.tres
├── scenes/
│   ├── main/            # main.tscn + game.gd: runs the level sequence
│   └── board/           # board.tscn, board_controller.gd, board_view.gd, tile_view.gd
├── ui/
│   ├── hud/             # hud.tscn, hud.gd
│   └── result_panel/    # win / lose pop-up
├── assets/              # art, audio, fonts (later)
├── tests/               # headless tests
├── tools/               # balance_sim (bot win rates), art/ (avatar SVG generator)
├── test_mode.tres       # Test Mode settings (see docs/TESTING.md)
└── docs/                # this file
```

### Autoloads (global singletons)

| Autoload | Phase | What it does |
|---|---|---|
| `EventBus` | 1 | Holds signals only, such as `tiles_cleared`, `level_updated`, `energy_changed`, `board_state_changed`. UI and gameplay don't reference each other directly. |
| `TestMode` | 2 | Debug-only testing options: start level or boss, level overrides, auto-play bot, game speed, forced results, skill cheats. See `docs/TESTING.md`. |
| `RunManager` | 3 | Holds the current `RunState` (seed, depth, gold, skill charges, upgrades, mega-skill, shop). Replaced when a new run starts. |
| `MetaProgression` | 4 | Permanent state: Skill Points, upgrade levels, unlocks, Divine Weapons, materials, puzzle shards |
| `SaveManager` | 4 | Turns state into JSON, writes `user://save.json` safely (write to a temp file, then rename), migrates old schema versions |

A `BackendService` autoload is **not** created until online features start (section 6).

### Board state machine

```
                ┌──────────────────────────────────────────┐
                ▼                                          │
IDLE ──swap──► SWAPPING ──no match──► SWAP_BACK ──► IDLE   │
  │                │ match                                 │
  │                ▼                                       │
  │            MATCHING ──► CLEARING ──► FALLING ──► REFILLING
  │                ▲                                       │
  │                └────────── cascade found ◄─────────────┤
  │                                                        │ no cascade
  │                                                        ▼
  │                                                   SETTLED
  │                              (check win/lose → boss turn → no moves left? → SHUFFLING)
  │                                                        │
  └──skill button──► SKILL_TARGETING ──► SKILL_RESOLVING ──► CLEARING …   (built in Phase 3)
```

- The machine is an `enum` plus one `async` flow in `board_controller.gd`.
- Input is accepted only in `IDLE` and `SKILL_TARGETING`, which rules out bugs from clicking during an animation.
- Skills, bombs and boss abilities all lead into `CLEARING`, so every source of tile removal reuses the same falling and refilling steps.

### Data-driven skills (built in Phase 3)

```gdscript
class_name SkillData extends Resource
@export var id: StringName
@export var display_name: String
@export var is_mega: bool          # charges (shop) vs. a full energy meter
@export var effect: SkillEffect    # AreaClearEffect, ColorClearEffect, ConvertColorEffect, LongSwapEffect, AddMovesEffect
@export var shop_cost: int
@export var charges_per_purchase: int
```

Each `SkillEffect` subclass says how many cells to pick (`target_count`), checks picks (`is_valid`), highlights cells (`preview`), and changes the model (`apply`), which returns a `SkillResult` (cells to clear, recolored cells, a swap, extra moves). The board then runs the usual `CLEARING` → gravity → cascade pipeline. A new skill is a new `.tres` file made in the Inspector; a new *kind* of skill is one new `SkillEffect` script. Skills use charges, not cooldowns: they are bought in the shop, so the shop is where the run's strategy lives.

---

## 3. Save data (`user://save.json`, Phase 4)

```json
{
  "schema_version": 1,
  "saved_at_unix": 1765897445,
  "meta": {
    "skill_points": 12,
    "lifetime_skill_points": 140,
    "upgrades": { "base_damage": 3, "extra_moves": 1, "unlock_line_tile": 1 },
    "unlocked_skills": ["aoe_bomb", "color_clear"]
  },
  "inventory": {
    "materials": { "gold": 1200, "ore": 40, "ember_gem": 3, "talisman": 1 },
    "weapons": [
      { "instance_id": "wp_7f3a", "weapon_id": "withering_halberd", "tier": 2,
        "enchants": ["revive_seal"] }
    ],
    "enchant_pity": { "withering_halberd": 3 },
    "loadout": ["wp_7f3a"],
    "shards": { "kitsune": [0, 3, 4, 7], "qilin": [1] },
    "shard_dust": 12,
    "evolved": ["kitsune"]
  },
  "incremental": {
    "rule_slots": 3,
    "rule_words": ["colour", "shape", "moves_left", "boss_shield"],
    "scripts": {
      "volcano": [
        { "if": [["boss_shield", ">", 0], ["can_make", "bomb"]], "do": ["make", "bomb"] },
        { "if": [], "do": ["greedy"] }
      ]
    },
    "expedition": { "region": "volcano", "script": "volcano", "rate_per_hour": { "ember_gem": 2.4 } },
    "idle": { "last_claim_unix": 1765897445, "max_seen_unix": 1765897445 }
  },
  "stats": {
    "runs_started": 31, "runs_completed": 4,
    "best_score": 184200, "deepest_level": 17,
    "total_matches": 9120, "bosses_defeated": 3, "playtime_sec": 40211
  },
  "run_history": [
    { "run_id": "run_9c1e", "seed": 829301, "score": 184200, "deepest_level": 17,
      "duration_ms": 1843000, "ended_unix": 1765897000 }
  ],
  "active_run": {
    "run_id": "run_9c1e", "seed": 829301, "level_index": 6,
    "currency": 340, "temp_upgrades": ["swap_range_plus"], "skill_loadout": ["aoe_bomb"]
  }
}
```

- Settings (volumes, effects, Early finish) are saved with the profile, in the save file's `settings` section, so a new game and every launch start with them.
- `run_history` keeps the best N runs. It is shaped like a future leaderboard row, so it can be uploaded later.
- **Idle time without a server:** the device clock can be changed, so: reward elapsed time only when it's positive, cap it (about 12 hours), and keep `max_seen_unix` so moving the clock backwards never earns twice. For a single-player guest game that's enough.

---

## 4. Permanent upgrades: General + Colour Constellations (Phase 4d redesign)

*Status: **4d-1 built** (General ring, six colour regions with 6+ nodes each, spawn chance, constellations, SP cap + milestones, free respec, save migration, constellation page). **4d-2 built:** Recipe Book, Second Slot, Afterglow, Royal Flush, Kaleidoscope, Gold Tile (rules as built in 4.10). The old idea pool is kept below in 4.9. All numbers are first guesses for the balance pass at the end.*

### 4.1 Shape of the tree

```
                 ┌──────── Ruby: Bomb / Explosion ────────┐
   Amethyst:                                               Amber:
   Single-Colour ─┐                                    ┌─ High Combo
                  │        ┌─────────────────┐        │
                  ├─────── │  GENERAL (ring)  │ ───────┤
                  │        │  stats + Luck &  │        │
   Sapphire:     ─┘        │   Gold Farming   │        └─ Citrine:
   Ordered 3-Colour        └─────────────────┘           Ultimate Amplifier
                 └──────── Emerald: Refresh / Shuffle ─────┘
```

- **Centre ring: General.** The only stat upgrades in the game: moves, starting gold, score %, damage %, energy capacity and gain, floor scaling, interest, plus the whole **Luck & Gold Farming** archetype (gold tiles, overkill → gold, shop discounts, reroll luck). Every colour region starts from this ring.
- **Six colour regions**, one per tile colour, each a **build archetype** made only of mechanics:

| Colour | Archetype | Its question |
|---|---|---|
| Ruby (red) | **Bomb / Explosion** | "How do I make things blow up, and chain?" |
| Amber (orange) | **High Combo** | "How do I make cascades longer and pay off more?" |
| Citrine (yellow) | **Ultimate Amplifier** | "How do I cast mega-skills more often and harder?" |
| Emerald (green) | **Board Refresh / Shuffle** | "How do I reshape the board to my advantage?" |
| Sapphire (blue) | **Ordered 3-Colour** | "Which colour sequences (A → B → C) do I chain?" |
| Amethyst (purple) | **Consecutive Single-Colour** | "How long a streak of one colour can I keep?" |

### 4.2 Limited Skill Points, free respec
- **SP is earned by runs** (as now: per run, per floor, per boss, per new record).
- **Lifetime SP is capped.** Runs at the cap still record stats and records but give no more SP. The **cap starts low** (about General + one colour region) and **grows with milestones**. Each milestone raises it once, the first time:

| Milestone | Cap + |
|---|---|
| Defeat the Stone Golem / the Frost Wyrm / a boss in loop II or later | +20 each |
| Reach loop II, loop III | +20 each |
| **Max chain** achievements: a cascade of 5 / 7 / 9 | +10 / +15 / +25 |
| Five moves in a row with the same main colour, a completed 3-colour sequence | +10 each |
| Own a ★3 Spirit, fill all 3 Spirit slots with Rares or better | +10 each |
| Clear 10, 15, 20 floors in one run | +20 each |

  As built: the cap starts at **380** (`MetaConfig.sp_cap_base`) and the milestones add up to +270. SP past the cap are lost (the Run Over screen says how many). Exact numbers come from the balance pass. Target: all milestones together allow General + about **three** colour regions, never the whole tree.
- The hub's Records tab lists milestones (done ✓ / not yet) and the current cap ("SP 64 / cap 90").
- **Respec is free** in the hub (one button, refunds every point), so players can try other builds.
- The cap is what makes a build: you pick one or two colours to go deep in, and milestones let you widen later.

### 4.3 What every colour node does twice
Each node in a colour region gives its **mechanic**, and **also** passively:

1. **Colour spawn chance (absolute).** With 6 colours each colour spawns 1/6 ≈ **16.7%** of the time, in refills and new boards. Every node bought in a colour region raises that colour's chance by about **+1.5 percentage points**, **capped at 25%** of all spawns. The other colours share the rest evenly. So a red build sees more red, and its red mechanics fire more often. *Tuning knobs:* the per-node step and the 25% cap are `MetaConfig` values; if 25% doesn't feel noticeable in play tests, raise it (the simulator reports how often the build's colour actually matched).
2. **Constellations: any N nodes.** The nodes of a region are drawn as the stars of its constellation, but a constellation doesn't need specific stars. It **activates once you own any N nodes of the region**:
   - **Minor** constellation: any **3** nodes.
   - **Major** constellation: any **6** nodes.
   Each active constellation gives every fresh board (start of floor, auto-shuffle, Refresh skill) a **+25% chance to include that pattern** in that colour **one swap away from completing**, **capped at 50% per board** (minor + major). It's never a ready-made match, because boards still start without matches. It's a planted setup the build wants.

| Region | Minor constellation (pattern planted) | Major constellation |
|---|---|---|
| Ruby | **T** (sets up a Bomb) | **Great T** (a 5-wide bar: Prism + Bomb) |
| Amber | **Twin** (one swap completes two lines) | **Twin Four** (a 4-line and a 3-line) |
| Citrine | **Corner** (an L) | **Double Corner** (two L's) |
| Emerald | **Pair** (two lines, each one swap away) | **Grove** (four lines) |
| Sapphire | **Triad** (three lines in three colours) | **Rainbow** (five lines in five colours) |
| Amethyst | **Four** (sets up a Strike / Line tile) | **Five** (sets up a Prism) |

*As built (4d-1):* the first sketches (cross, staircase, ring, zig-zag, spiral) were changed to shapes a single swap can complete. Before the swap no line may already be 3 long, so the missing tile is always where two lines cross or inside a long line, never at an end. That rules out the plus (all four neighbours of its centre are in the shape) and a 5-long L arm. Each active constellation is planted with a 25% chance per fresh board (`MetaConfig.constellation_chance`).

**Five-colour floors** (like floor 1) drop one colour. They drop the colour you have **invested least** in, so your build is always on the board. Base chance there is 1/5 = 20%; the 25% cap still applies.

### 4.4 Region contents (mechanics, then their ranks)

Names are working titles; ✦ = keystone (big, single rank).

**Ruby: Bomb / Explosion**
| Node | Mechanic | Ranks scale |
|---|---|---|
| Bomb (was Blast Core) | Unlocks the Bomb skill: L / T matches earn Bomb charges | — |
| Shape Forge | Every Nth charge-earning shape also leaves a tile | N = 4 → 1 |
| Line Striker | 4-in-a-row makes a Line tile | — |
| Chain Detonation | A bomb hit by another blast goes off as 5×5 | — |
| Shrapnel | Each bomb blast throws 1–3 sparks that hit random tiles | sparks |
| Demolition Kit | Start each run with Bomb charges | charges |
| ✦ Special Combos | Swapping two specials together combines them | — |

**Amber: High Combo**
| Node | Mechanic | Ranks scale |
|---|---|---|
| Chain Refund | 4-chain (5-chain) gives +1 move (the base game already gives one at 3) | chain lengths |
| Streak | Moves that cascade build a streak multiplier; a move without a cascade resets it | step size |
| Lucky Fall | After a cascade, refills lean toward making another match | lean strength |
| Chain Charge | Each cascade step adds mega energy | energy |
| Chain Strike | Cascades of 3+ hit the enemy for bonus damage | damage |
| ✦ Afterglow | The last wave of a cascade of 4+ repeats once | — |

**Citrine: Ultimate Amplifier**
| Node | Mechanic | Ranks scale |
|---|---|---|
| Time Stop | Unlocks the Time Stop mega-skill | — |
| Energy Battery | Unused energy carries to the next floor | % kept |
| Overcharge | Energy past the cap is banked for a stronger cast | bank size |
| Recipe Book | Sequence triggers ("recipes", section 5) fire mega-skills without energy | recipes known |
| Echo | A mega-skill cast has a chance to cast again for free | chance |
| ✦ Second Slot | Equip two mega-skills | — |

**Emerald: Board Refresh / Shuffle**
| Node | Mechanic | Ranks scale |
|---|---|---|
| Refresh | Unlocks the Refresh skill | — |
| Coherence | Refresh groups same colours together | strength |
| Rotate | Unlocks the Rotate skill | — |
| Free Swap | No-match swaps stay (cost a move → free) | 2 ranks |
| Diagonal Swap | Swap diagonally | — |
| Long Reach | Unlocks Long Reach (swap two cells away) | — |
| Rewind / Insight | Undo a swap / hint after idling | uses, delay |
| ✦ Shuffle Surge | Every shuffle (auto, Refresh, Rotate) gives +1 move and +X energy | — |

**Sapphire: Ordered 3-Colour**
| Node | Mechanic | Ranks scale |
|---|---|---|
| Sequence Sight | The HUD shows your last 3 matched colours; matching A → B → C (all different) in 3 moves scores ×2 on the 3rd | multiplier |
| Recolor | Unlocks Recolor (paint tiles), to steer the sequence | — |
| Triad | A completed sequence gives +1 move | moves |
| Spectrum Gold | A completed sequence drops gold | gold |
| Prism Nova | A sequence of red → blue → green fires a free mini-Meteor | — |
| ✦ Kaleidoscope | Sequences may repeat a colour if it was a special match | — |

**Amethyst: Consecutive Single-Colour**
| Node | Mechanic | Ranks scale |
|---|---|---|
| Monochrome | Matching the same colour on consecutive moves stacks +X% score each time (resets on another colour) | step |
| Prism | 5-in-a-row makes a Prism tile | — |
| Color Burst | Unlocks Color Burst (clear one colour) | — |
| Deep Hue | At a streak of 3, the streak colour's tiles count double for energy | — |
| Tunnel Vision | At a streak of 4, every new tile has a chance to be the streak colour | chance |
| ✦ Royal Flush | A streak of 5 turns the next match into a Prism blast of that colour | — |

**General (centre ring): stats + Luck & Gold Farming.** Extra Time, Treasury, Interest, Steady Footing, Sharp Edge, Scholar, Chain Bonus %, Capacitor, Conductor, Warm Up, Supply Pack, and for Luck & Gold: Gold Tile (new tiles may carry a coin), Overkill Bank (extra damage → gold), Lucky Shop (better rarity odds for Spirits, see 5b), Bargain (rerolls cost less).

### 4.10 Keystones as built (Phase 4d-2)
| Node | Region | Rule |
|---|---|---|
| Gold Tile (3 levels) | General | 3 / 6 / 9% of new tiles fall as gold (a coin badge). Clearing a gold tile pays 1 gold. Gold rides along with swaps, gravity, shuffles and rotation, and can sit on a special tile |
| ✦ Afterglow | Amber | A move whose cascade reaches 4+ waves repeats its last wave once: its score and damage count again |
| Recipe Book (3 levels) | Citrine | Recipes cast the first mega-skill for free (no energy): **Tsunami** (3 moves in a row with the same main colour), then **Earthquake** (two moves in a row that each made a 4+ match), then **Full Spectrum** (every floor colour as a main colour within colours + 1 moves). The history resets after a recipe fires |
| ✦ Second Slot | Citrine | A second mega-skill slot. Buying a mega fills the empty slot (afterwards it replaces the first). Both share one energy meter; Echo recasts the one just cast |
| ✦ Kaleidoscope | Sapphire | In a sequence, a colour may repeat if one of the two moves was a special match (4+, L or T) |
| ✦ Royal Flush | Amethyst | Every 5th move of a colour streak (5, 10…) arms it; the next move also clears every tile of its main colour (a free wave, specials among them fire) |

### 4.5 Synergy with Spirits, without overlap
Colour regions are **permanent, slow and broad**: they set what your board looks like and which rules exist. Spirits (5b) are **in-run, fast and narrow**: they bend one rule for this run. They connect in two ways:
- Every Spirit has **archetype tags** (Bomb, Combo, Ultimate, Shuffle, Sequence, Mono, Gold). Each colour region you've gone deep in (5+ nodes) **raises the shop chance** of Spirits with its tag.
- Spirits **read** the same events the regions create (special tiles, cascades, sequences, streaks, shuffles), so a Ruby build makes bomb Spirits fire more. No Spirit gives the exact mechanic of a tree node.

### 4.6 Migration from today's tree
Save schema +1: every spent SP is refunded, then the player respecs into the new tree. Phase 4a/4b nodes keep their ids where they move (Blast Core → Ruby, Free Swap → Emerald…), so the code that reads perks barely changes; only `branch` and layout change.

### 4.7 Hub layout
The radial view stays. The centre ring holds General, and six wedges hold the colours, each wedge tinted its colour; faint lines join the stars into the constellation's picture.

Tapping a wedge's name opens its **constellation page**:
- the region's archetype and a short "how this build plays" line;
- **"Ruby spawn chance: 20.5% (cap 25%)"**, with a bar showing base 16.7%, your bonus, and the cap;
- the two constellations, each shown as its tile pattern, with progress ("Minor: 2 / 3 nodes", "Major: 2 / 6 nodes") and, once active, "+25% chance per board";
- the Spirits whose shop odds this region raises (4.5).

### 4.8 Settled questions
- **SP cap:** grows with milestones (bosses defeated, max-chain and other achievements); see 4.2.
- **Constellations:** any N nodes of the region (minor 3, major 6); spawn chance shown on the constellation page; see 4.3 and 4.7.
- **Colour cap:** absolute. Base 16.7% on 6 colours, capped at 25%, to be tuned if it isn't felt.

### 4.9 Idea pool (from the Phase 4a/4b tree)

Ideas used to build the current tree. Names are working titles.

**Balance target (set in the Phase 3 balance pass).** With no permanent upgrades, most runs end on floor 1 or 2 (79% in the run simulator) and about 1 in 11 beats the first boss. The tree is what lets players go deeper, so early nodes should give clear, felt help. Good first-tier candidates, because they undo the base nerfs:
- **Supply Pack:** start each run with +1 Strike, then +1 Bomb (the starting loadout is now just 1 Strike).
- **Battery:** +1 mega energy per tile (base is 1), or −10 capacity (base is 120).
- **Extra Time:** +1 move on every floor.
- **Treasury:** +5 starting gold per level.
- **Steady Footing:** Floor Scaling −1% (base +8% per floor).

#### Special tiles ("Tile Forge" branch)
| Upgrade | Effect |
|---|---|
| Line Striker | A 4-in-a-row creates a tile that clears its row or column |
| Blast Core | An L or T shaped match creates a bomb that clears 3×3 |
| Prism | A 5-in-a-row creates a color bomb (swap it with a color to clear that color) |
| Special Combos | Swapping two specials together combines them (line + line = cross, bomb + bomb = 5×5, prism + prism = clear the board) |
| Gold Tile | Small chance a new tile is gold: matching it gives in-run currency |
| Multiplier Tile | Small chance a new tile carries ×2 score for its match |
| Wildcard | Rare tile that matches any color |

#### Rule benders ("Hands" branch)
| Upgrade | Effect |
|---|---|
| Free Swap | Swaps that make no match are allowed (first level: costs a move; max level: free) |
| Long Reach | Swap a tile two cells away |
| Diagonal Swap | Swap diagonally |
| Rewind | One undo per level |
| Insight | Hint arrow after a few idle seconds |
| Extra Moves | +1 move per level, per rank |
| Shuffle Charge | One free manual shuffle per level |

#### Passives ("Engine" branch)
| Upgrade | Effect |
|---|---|
| Chain Reactor | Each cascade step adds more score or damage |
| Color Affinity | Choose a color: its matches deal bonus damage |
| Overkill Bank | Damage beyond an enemy's HP turns into currency |
| Interest | Earn a % of unspent currency between levels |
| Lucky Refill | New tiles lean slightly toward the color you matched last |
| Starting Fund | Start each run with extra currency |

#### Chain branch ("Chain Master")
Rewards cascades (chain reactions). The base game already multiplies score and damage by the cascade number.
| Upgrade | Effect |
|---|---|
| Chain Bonus | Each cascade step adds +X% extra score on top of the normal multiplier |
| Chain Refund | A cascade of 3+ gives back 1 move (once per move; higher ranks: cascade 4+ gives 2) |
| Chain Charge | Each cascade step adds extra mega-skill energy (section 5) |
| Chain Strike | Cascades of 3+ deal bonus damage to the enemy |
| Chain Gold | Cascades of 4+ drop in-run currency |
| Streak | Consecutive moves that each cascade build a streak counter; the streak adds to the multiplier until a move without a cascade |
| Lucky Fall | New tiles after a cascade lean slightly toward making another match |

#### Active skills (bought in runs, unlocked in the tree)
AoE bomb, single-tile strike, clear one color, convert color A into B, row laser, column laser, paint (recolor one tile), teleport (swap any two tiles), +3 moves, freeze the boss for a turn, chain lightning (hits N random tiles of one color).

#### Incremental branch (late game)
*Replaced by the rule-list AI (section 6c): rule slots and rule words are the idle progression, not solver speed / depth levels.*

#### Mega branch
| Upgrade | Effect |
|---|---|
| Unlock mega-skills | Each mega-skill is unlocked here first, then can be equipped for runs |
| Capacitor | Mega-skills need less energy |
| Conductor | +X% energy from every match |
| Head Start | Begin each level with some energy |
| Second Slot | Equip two mega-skills |
| Recipe Book | Unlock sequence triggers (section 5) |
| Overcharge | Energy beyond the cap is kept for a stronger cast |

---

## 5. Mega-skills (energy and sequences)

Mega-skills are big, rare abilities, separate from the cheap active skills bought in the shop.

**Two ways to charge them**
1. **Energy meter** (built in Phase 2: `core/level/energy_meter.gd`, 1 energy per tile + 3 per cascade step, capacity 120 (since the Phase 3 balance pass), resets each level; orbs fly from cleared tiles to the bar, and the bar turns gold and sparkles when full). Every cleared tile adds energy. Bigger matches add more (4-match ×1.5, 5-match ×2, L/T shapes ×1.5), and so do cascades (Chain Charge). When the meter is full, the mega-skill button lights up.
2. **Sequences ("recipes").** Clearing a specific pattern of matches in consecutive moves fires a mega-skill instantly, without energy. Examples:
   - **Prism Nova:** match Red, then Blue, then Green in three moves in a row.
   - **Tsunami:** three Blue matches in a row.
   - **Earthquake:** a 4-match, then another 4-match on the next move.
   - **Full Spectrum:** match every color at least once within 5 moves.
   The HUD shows the recipe's progress as small tile icons that fill in.

**Mega-skill ideas**
| Mega-skill | Effect |
|---|---|
| Meteor | Clears a 5×5 area and deals heavy damage |
| Rainbow Storm | Clears two chosen colors |
| Time Stop | +5 moves |
| Overdrive | The next 3 moves score and damage ×2 |
| Purge | Removes every boss effect (locks, ice, stone) from the board |
| Transmute | Turns every tile of one color into the enemy's weakness color |

**Architecture.** An `EnergyMeter` (plain object, like `LevelSession`) listens to `tiles_cleared`. A `SequenceTracker` keeps the last N matches (color, size, shape) and checks them against `RecipeData` resources. Mega-skills are `SkillData` resources with a larger effect, so they reuse the same targeting and `CLEARING` pipeline as active skills.

---

## 5b. Spirits (Mythical Beasts), in-run "Jokers" (Phase 4c)

*Status: built in Phase 4c (see `docs/PHASE4C_WALKTHROUGH.md`). Where the build differs from the plan below, the "As built" notes say so.*

Spirits are companions bought in the shop that **bend a rule for the rest of the run**, like Jokers in Balatro. They are the run's main build engine. Skills and upgrades in the shop stay, but Spirits are the exciting buys.

### Rules
- **3 active slots**, ordered **left to right**. Only active Spirits do anything. Order matters: Spirits trigger left to right, and some read their neighbours.
- **Inventory** (the "den"): **4 slots** for Spirits you've bought but aren't using. Spirits there do nothing; they wait to be swapped in or merged. A General node (*Bigger Den*) could add slots.
- **Buying** puts a Spirit into a free active slot, or into the inventory if the active slots are full. *As built:* if both are full, the Buy button says "No room" until you sell or rearrange.
- **No duplicates active.** Two copies of the same Spirit can't both be in active slots, but a copy can wait in the inventory.
- **Merging 2 into 1.** Two copies of the same Spirit **at the same star** merge into one at the next star: ★1 + ★1 → ★2, ★2 + ★2 → ★3 (max). So a ★3 takes four ★1 copies. Merging happens when you buy the second copy (the shop shows "merges to ★★☆"), and chains (★2 + ★1 owned, buy a ★1 → ★3). *As built:* there is no separate Merge button, since two same-star copies can never sit unmerged. The merged Spirit takes the active one's place. Stars upgrade the **mechanic**, not just its numbers.
- **Selling** works from active slots and the inventory: 50% of everything paid into it (including merged copies).
- **Arranging** happens between floors in the shop. *As built:* drag a Spirit onto an empty slot to move it, or onto another Spirit to swap them (active ↔ den too). Legal drop slots glow while dragging. Each card has a Sell button.
- **Rarity:** Common (60%), Uncommon (30%), Rare (9%), Legendary (1%). Rarer Spirits appear more on deeper floors. General's *Lucky Shop* and colour regions (4.5) shift the odds.
- **Shop:** 2 Spirit offers per shop, on their own row above the usual items. Rerolls refresh both rows.
- **HUD:** the 3 active Spirit icons (*as built:* in the Hero row, between gold and energy, since there was no room above the skill bar) (the inventory is only shown in the shop). A Spirit that triggers shakes and flashes, with its effect text ("×3!") popping above it, so the player always sees *why* something happened.

### Scoring with Spirits
Phase 4c splits each wave's score into two numbers, like Balatro's chips × mult:
`score = base (tiles × points, + flat bonuses) × mult`.

**Chain multiplier.** Today a cascade's *n*-th wave scores ×*n* (×2, ×3, ×4…), which already snowballs. Phase 4c makes the general rule **low**: each wave after the first multiplies by **×1.25 per step**, so wave *n* has `mult = 1.25^(n−1)` (×1, ×1.25, ×1.56, ×1.95, ×2.44…). The same step applies to enemy damage and energy. Big chain payoffs then come from **Spirits** (Kitsune, Dragon) and the Amber tree, not from the base game. Level targets get rebalanced with the simulator when this lands.

Spirits add to `base`, add to `mult`, or **multiply** `mult`. They are applied left to right, so order matters (add first, then multiply).

### Spirit list (first set)

| Spirit | Rarity | Tags | ★1 | ★2 | ★3 |
|---|---|---|---|---|---|
| **Thunderbird** | Common | Combo | From the 2nd wave of a cascade, lightning strikes 1 random tile | 2 tiles, each arcing to a touching tile of its colour | 3 tiles, chaining through every touching tile of their colour |
| **Salamander** | Common | Bomb | Every **special match** (4, L/T, 5) also drops 1 **Bomb tile** on a random tile | 2 bombs | 3 bombs |
| **Kitsune** | Uncommon | Combo | **Raises the chain step**: from the 3rd wave on, ×1.5 instead of ×1.25 | ×1.75 from the 2nd wave | ×2 from the 2nd wave |
| **Phoenix** | Rare | Ultimate | After you cast the mega-skill, its energy **refills** once per floor | and every floor starts at 25% energy | refills twice per floor |
| **Shapeshifter** | Rare | — | **Copies the Spirit to its left** at ★1 (leftmost: nothing) | at up to ★2 | at the neighbour's own star |
| **Koi** | Common | Gold | Every match of 5+ tiles drops 1 gold | 5+ → 2, 4 → 1 | 5+ → 3, 4 → 2 |
| **Baku** | Common | Ultimate | Weakness-colour tiles give **double mega energy** | triple | triple, and they score double |
| **Hydra** | Uncommon | Bomb | **Line tiles clear their row and column** | and Bomb tiles clear 5×5 | and line tiles clear 3 rows + 3 columns |
| **Jade Rabbit** | Common | Luck, Gold | Picks a **lucky colour** each floor: every wave that clears it drops 1 gold | 2 gold | 3 gold |
| **Kraken** | Uncommon | Bomb | An L / T match also clears the **row of its corner** | row and column | and the corner becomes a Bomb tile |
| **Nine-Coloured Deer** | Uncommon | Sequence | Three moves with three different main colours (A → B → C) **paint 3 tiles** into C | 5 tiles | 7 tiles |
| **Tengu** | Uncommon | Shuffle | Every 5th move a gust **shuffles the board**, +1 move | every 4th | every 3rd, grouping colours (Coherence 3) |
| **Bai Ze** | Rare | Shuffle, Luck | Every **shuffle** (no moves, Refresh, Rotate, Tengu) gives a Strike charge | + a Bomb charge | + 1 move |
| **Ouroboros** | Rare | Mono | A move with the same main colour as the last one **echoes 50%** of that move's score | 100% | 150% |
| **Dragon** | Legendary | Combo | Every cascade counts **1 wave longer** (score, chain bonuses, chain moves) | 2 waves | 3 waves |
| **Qilin** | Legendary | Ultimate, Gold | The mega-skill's own clears drop 1 gold per 5 tiles | 1 per 3 tiles | 1 per 3, and half the energy comes back |

*As built, changed from the first draft to avoid new tile kinds and keep each star a different mechanic where it mattered:* Jade Rabbit uses a lucky colour instead of Lucky tiles; Bai Ze rewards shuffles instead of showing upcoming tiles; Hydra makes specials bigger instead of firing twice; Qilin drops gold instead of making gold tiles; Phoenix refills energy instead of a free second cast; Salamander ★3 and Kraken ★3, Ouroboros and the Deer were simplified. A "main colour" is the colour with the most tiles in a swap's first wave.

### Architecture (for Phase 4c)
- `SpiritData` resource (id, name, rarity, tags, icon, price, `effect: SpiritEffect`), like `SkillData`.
- `SpiritEffect` subclasses with **hooks**: `on_floor_start`, `on_move`, `on_wave(plan, cascade)`, `on_special_created`, `on_shape`, `on_mega_cast`, `on_shuffle`, `modify_score(ctx)`, `modify_refill(model, cells)`. Each receives its own `star` (1–3). The base class does nothing, so each Spirit only overrides what it needs.
- `RunState.spirits: Array[SpiritInstance]` (data, star, total paid), at most 3, in slot order, and `RunState.den: Array[SpiritInstance]` for the inventory (at most 4). Only `spirits` get hook calls; `RunState.merge(a, b)` checks same id and same star. The save format already has a slot for the active run (Phase 4a design), so Spirits are saved with it.
- `Game` calls the hooks in slot order. Shapeshifter's hook calls the left neighbour's effect with the copied star.
- The chain multiplier lives in one function, `LevelSession.chain_mult(wave)` (base `1.25^(wave−1)`); Kitsune and Dragon change the step or the wave number passed in, so tests can check every combination.
- Every hook is plain data in and out, like `BoardModel` plans, so the run simulator and bots can use Spirits too, and they can be tested headless.
- Test Mode: `spirits=thunderbird:2,kitsune` (start with these at these stars), `spirit_shop=1` (4 Spirit offers per shop instead of 2).
- *As built:* hooks are `floor_start`, `modify_plan(plan, wave)`, `after_wave(info)`, `after_move(move)`, `after_mega(cleared)`, `after_shuffle`. Score changes go through `LevelSession` (`boost_step`, `extra_waves`, `add_bonus_score`), so there is no separate `modify_score`. Spirits that rearrange the board (Tengu, Deer) *ask* for it (`SpiritContext.request_shuffle / request_paint`) and `BoardController.reshape()` does it once the board is still.

### Balance notes
- Most of a run's power should come from **Spirits**, the tree just shapes the board. Shop prices: Common ≈ 2 regular skills, Legendary ≈ a whole floor's gold.
- Kitsune × Dragon and Phoenix × Qilin are the intended "break the game" combos. Allow them, but keep them Rare / Legendary.
- *Interim (Phase 4c):* the ×1.25 chain step cut a new player's floor-2 clear rate from ~22% to ~7%, so level targets and enemy HP were scaled to 0.8× (floor 1 to 0.9×) to keep the game playable: ~20% without Spirits, ~28% with the bot buying them. The full balance pass waits until most mechanics are in.

---

## 6. Boss design

### Visuals (built in Phase 2)
- Each enemy has a pixel-art **avatar** (SVG in `assets/enemies/`, set in `LevelData → Enemy Avatar`). It breathes while idle.
- The **weakness** shows as the tile's own shape and color next to "Weak to".
- **Hit effects:** the avatar flashes and shakes, a floating damage number rises ("WEAK! -12" in gold for weakness hits), and particles burst from the avatar. Cleared tiles burst into particles of their color on every level.
- On defeat, the avatar fades and tips over.
- Later: attack telegraphs (the avatar glows a turn before an ability), and an intro slide-in.

### Design rules (Phase 5)
1. **A boss changes what "the best move" is.** If the greedy bot that maximises score already beats a boss, the boss adds nothing. Each mechanic should make players (and their AI scripts, section 6c) reorder priorities.
2. **Reward one style, punish another.** For example, Reflect punishes long Amber cascades, and Armour rewards Ruby blasts. Different bosses favour different colour regions and Spirits, so builds get swapped.
3. **Two counters, never a hard gate.** No boss *requires* one specific skill. Each one can be answered by a board play (a shape, colour, streak or blast) **or** by a **Divine Weapon** built to counter it (6b). Owning the right weapon makes the fight easier; it is never the only way through. *One deliberate exception:* the **Colossus** threshold is built so that a crit weapon is close to required (without one it takes an unusually strong run), as a long-term goal that makes players craft.
4. **Show it first (intents).** The boss shows its next action and the countdown, like Slay the Spire's intents. The same information is a condition AI scripts can read (`boss.intent = freeze`).
5. **One mechanic per region boss**, two or three for elites and later loops. Phases (at 50% HP the rules change) give scripts a reason to branch.

### Boss abilities (Phase 5)
Bosses act every N moves (a countdown shown under the avatar). Ideas, each a `BossAbilityData` resource:

| Ability | Effect on the board | How the player counters it |
|---|---|---|
| Lock | Chains N random tiles: they can't be swapped | Match next to them, or include them in a match made by others falling |
| Color Lock | Every tile of one color is chained for 2 turns | Wait it out, or match that color via cascades |
| Freeze | Ice on N tiles: they can't move or fall | Two adjacent matches break the ice |
| Petrify | Turns tiles into stone blockers that don't match | Adjacent matches crack, then break them |
| Fog | Hides the color of tiles in an area | Clearing a tile in the fog clears the fog around it |
| Bomb Spawn | Drops bomb tiles with a countdown | Match them before the countdown ends, or lose moves |
| Shield | Immune to all damage except the weakness color for 2 turns | Use the weakness color |
| Weakness Shift | Changes its weakness color each phase | Watch the weakness icon |
| Drain | Steals 1 move | Kill it faster, or Chain Refund |
| Quake | Shuffles the board | — |
| Ooze | Slime spreads to neighbouring tiles each turn; slimed tiles score nothing | Matches next to slime clean it |
| Heal | Recovers HP if the player didn't hit the weakness last turn | Hit the weakness regularly |
| **Regenerate** | Recovers a % of max HP every turn | Out-damage it; **Anti-Heal** weapon |
| **Burn** | Fire on N tiles spreads each turn; burning tiles are destroyed at 3 stacks and score nothing | Match next to fire to put it out; **Extinguish** weapon |
| **Revive** | The first time it reaches 0 HP it comes back with part of its HP | Kill it twice; **Holy** weapon |
| **Colossus** | A huge HP pool, and it **can't be finished off by small hits**: its HP stops at 1 until a **single hit** deals at least a high threshold (shown as a line on its HP bar). A hit is one wave of a cascade, one skill or one mega cast. | One huge hit: the **Crit** weapon's multiplier is the reliable way; without it, a mega cast boosted by Spirits on a big wave can just reach it |
| **Armour** | Plain matches do no damage until special-tile blasts break its armour pips | Make shapes / blasts, or a mega cast |
| **Ward** | Takes damage only from the colour shown; the ward colour rotates every few moves | Follow the ward (Sapphire sequences help) |
| **Reflect** | Waves past the 4th of a cascade heal it instead of hurting it | Short, controlled moves; stop cascading |
| **Charging attack** | Counts down, then destroys a Spirit's effect for the floor or steals moves | Interrupt it: a 5-move colour streak or a mega cast before the countdown ends |

**Bosses (examples)**
| Boss | Weakness | Abilities |
|---|---|---|
| Slime King | Sapphire | Ooze, Heal |
| Stone Golem | Emerald | Petrify, Quake |
| Frost Wyrm | Ruby | Freeze, Color Lock |
| Shadow Mage | Citrine | Fog, Weakness Shift, Shield |
| Clockwork Tyrant | Amethyst | Bomb Spawn, Drain, Lock |
| Ashen Roc | Sapphire | Burn, Revive |
| Mirror Serpent | Ruby | Regenerate, Reflect |
| Mountain Titan | Amethyst | Colossus, Armour |

*Note:* boss names must not repeat Spirit names (Phoenix and Hydra are Spirits). Phase 5b renamed the placeholders to Ashen Roc and Mirror Serpent.

**As built (Phase 5a).**
| Ability | Rule as built | First numbers |
|---|---|---|
| Lock | Chains tiles: can't be swapped, still fall and match. Hit (matched, or a match next to it) → the chain breaks, the tile stays | 4 tiles |
| Color Lock | Every tile of one random colour can't be swapped (padlock icon); they still match by falling into line | 2 moves |
| Freeze | Ice: the tile can't move, swap or fall (it holds up the tiles above), still matches. Each hit takes one off; shielded while iced | 4 tiles, 2 hits |
| Petrify | Stone: can't move, fall or match. Two hits (matches next to it, or a skill / blast on it) break it and the tile comes back | 3 tiles, 2 hits |
| Ooze | Slime on cells (not tiles): tiles there score nothing, deal no damage and give no energy. Spreads next to existing slime. Cleared by a match on or next to it | +3 cells |
| Bomb Spawn | A fuse on a tile (shown as a corner badge, travels with the tile). Clear the tile to defuse. At 0 it goes off: moves lost | 2 bombs, 5 moves, −2 moves each |
| Drain | Steals moves | 1 move |
| Heal | Heals unless its weakness was hit since its last ability | 10% max HP |
| Quake | Shuffles; pinned tiles stay | — |

| Boss | Floor | Weakness | Abilities (every 3 moves, in turn) |
|---|---|---|---|
| Stone Golem | 3 | Emerald | Petrify, Quake |
| Frost Wyrm | 6 | Ruby | Freeze, Color Lock |
| Slime King | 9 | Sapphire | Ooze, Heal |
| Clockwork Tyrant | 12 | Amethyst | Doom Clock (was Bomb Spawn), Lock, Drain; phase 2 (every 2): Trap, Doom Clock, Lock, Drain |

Rules shared by all overlays: one hit per cell per wave; a match hits the cells it clears (cover takes the hit instead of the tile) and their four neighbours; skills and blasts hit what they reach. Bombs and Color Lock count down after every move; abilities come every `ability_every` moves. A board left with no possible move is shuffled after the boss turn; if even that can't find one, chains and Color Lock are released.

**As built (Phase 5b).** Passive abilities (Regenerate, Reflect, Colossus, Revive) never take a turn: they're always on and shown as small icons on the boss's avatar. The others take turns as in 5a.

| Ability | Rule as built | First numbers |
|---|---|---|
| Shield | For N moves only weakness-colour damage counts (Spirits' colourless hits are stopped too). HP bar shows `SHIELD n` | 2 moves |
| Ward | For N moves only one random colour's damage counts, even the weakness is stopped. `WARD Ruby n`. Shield and Ward replace each other (both at once would block every colour) | 3 moves |
| Armour | Pips: no damage at all while any are left. Each special-tile blast breaks 1, a mega cast 2; the hit that breaks the last one gets through. `ARMOUR ●●●` | 3 pips |
| Weakness Shift | The weakness becomes a different random colour; the HUD's "Weak to" changes (and flashes) | — |
| Fog | Covers a 3×3 square (cells with no other overlay): the tiles are hidden but move and match normally. 1 hit; clearing a fogged tile also clears the fog in the 8 cells around it | radius 1 |
| Burn | Fire on N tiles. Every move each fire grows a stack; at 3 the tile burns away (no score) and the fire jumps to one free neighbour. Burning tiles score nothing. Any hit (match on or next to it) puts it out | 3 tiles (Inferno: 5) |
| Charging attack | `CHARGING n` for N moves, then steals moves; with Penalty 1 it also silences your leftmost active Spirit for the rest of the floor. A 5-move colour streak or a mega cast interrupts it | 3 moves, −3 moves |
| Regenerate (passive) | Heals a % of max HP after every move that **doesn't** hit its weakness | 2% |
| Reflect (passive) | Waves after the Nth of one cascade heal it instead (hits outside a cascade, like Spirits', are never reflected) | after wave 4 |
| Colossus (passive) | HP can't go below 1 unless a single hit (one wave, one skill, one Spirit hit) deals at least N% of max HP. `ONE HIT ≥ n` appears near the end | 12% |
| Revive (passive) | The first time HP reaches 0, it comes back with N% (the floor isn't won) | 50% |
| **Phase 2** | At its first turn with HP ≤ 50%: "Phase 2!" banner, its rotation becomes `phase2_abilities` (passives there are added), optionally a faster `phase2_every` | — |

Damage rules all run in one place, `LevelSession.hit_enemy()`, in this order: Shield → Ward → Armour → Reflect → Colossus → Revive. Waves (`register_clear`) and Spirits (`SpiritContext.damage`) both go through it.

| Boss | Floor | Weakness | Abilities | Phase 2 |
|---|---|---|---|---|
| Shadow Mage | 15 | Citrine | Fog, Weakness Shift, Shield (every 3) | Shield, Fog, Weakness Shift (every 2) |
| Ashen Roc | 18 | Sapphire | Revive; Burn (every 3) | Inferno (every 3) |
| Mirror Serpent | 21 | Ruby | Backlash, Regenerate, Reflect; Shield (every 4) | — |
| Mountain Titan | 24 | Amethyst | Colossus; Armour (every 4) | Armour, Quake (every 3) |
| Storm Herald | 27 | Emerald | Ward, Charge (every 3) | Charge, Ward, Shield (every 2) |

**Architecture.** `BoardModel` gets a second per-cell layer of **overlays** (`NONE`, `LOCK`, `ICE(hits)`, `STONE(hits)`, `FOG`, `BOMB(timer)`, `SLIME`). The swap, gravity and match rules check overlays (stone doesn't fall or match, locked tiles can't swap, and so on). After `SETTLED`, the controller enters a new `BOSS_TURN` state, where the boss's abilities change the overlays and the view animates them. Bosses with abilities are more `LevelData` fields: `abilities: Array[BossAbilityData]`, `ability_every`. *As built:* chains and bomb timers are flag bits on the cell value (like gold), so they travel with their tile; ice, stone and slime live in the second layer (`_overlays`). The turn logic is `BossState` (plain data, shared by Game, the simulator and tests); `BoardController.boss_turn` asks Game for the turn after `board_settled`, then animates it in the `BOSS_TURN` state.

---

## 6b. Divine Weapons (Phase 7)

**Every Divine Weapon counters boss abilities.** No generic +damage or +HP. A weapon matters when you face what it counters and does nothing elsewhere, so choosing the weapons for a region boss is a real decision. This replaces the old equipment and chest loot.

| Counter | Weapon (placeholder name) | Partly (low tiers) | Fully (top tier) |
|---|---|---|---|
| **Anti-Heal** | Withering Halberd | Boss healing and regeneration −50% | Healing blocked |
| **Freeze immunity** | Sunfire Brazier | Ice takes 1 fewer hit to break; frozen tiles still fall | Ice can't form |
| **Extinguish** | Rainbell | Fire spreads every other turn; matching next to fire puts out 2 tiles | Fire can't spread; it fades in 2 turns |
| **Holy** | Dawn Mirror | A revived boss comes back with half its HP | No revive |
| **Crit** | Starpiercer | Some hits crit for ×2 | More crits, ×3, and crits ignore armour. Needed to reach the Colossus's one-hit threshold |
| Unlock | Key of Hours | Chains break after 1 turn | No locks |
| Clear sight | Lantern of Truth | Fog shrinks each turn | No fog |
| Purify | Jade Censer | Slime spreads every other turn | Slime can't spread |
| Mirror-break | Shattering Bell | Reflect heals half as much | No reflect |
| Ward-pierce | Prism Fang | Off-colour hits do 25% damage through a ward | 60% |

- **Loadout:** carry **2 weapons** into a run or an expedition (a third slot comes later). Expeditions show the region boss's abilities before you choose.
- **Crafting:** each weapon has a recipe of materials from the regions whose bosses it counters. For example, the Rainbell is made from reef materials and counters the volcano's fire. This makes players farm one region to beat another.
- **Upgrading** (tiers 1–5) moves a counter from *partly* to *fully*. Costs grow with each tier.
- **Enchanting** adds up to 2 small side effects, also counter-themed (e.g. "while a boss is frozen-out, +1 move"). Success is a chance (e.g. 60% / 40% / 25%). **A failed enchant breaks the weapon**: it's destroyed with its tiers and enchants, and the materials spent are gone. Rebuilding it sends players back to the regions to farm, which is the point. To keep that fair:
  - the odds and "breaks on failure" are shown before every try, with a confirm step;
  - **pity is kept per weapon kind**, not per weapon: each failure adds +10% to that kind's next enchant, and it survives the break, so a rebuilt weapon starts luckier;
  - the Hall of Weapons remembers your best version of each weapon even after it breaks.
- **Hall of Weapons:** a local showcase of your weapons and their stats (and a shareable card). A real leaderboard needs the online layer and verified runs (section 8), so it's deferred. Weapon data is shaped so it can be uploaded later.

**Architecture.** `DivineWeaponData` resources (id, counters `{ability_id: [partly, …, fully] effects}`, recipe, tiers, enchant pool). Boss abilities ask the run's `Counters` object, e.g. `counters.heal_factor()` or `counters.ice_hits_bonus()`, so ability code doesn't need to know about specific weapons. The same object also feeds the AI's rule words (`have counter: fire`).

### As built (Phase 7a)

- **Ten weapons**, one per counter: Withering Halberd (Heal, Regenerate), Sunfire Brazier (Freeze), Rainbell (Burn, Inferno), Dawn Mirror (Revive), Starpiercer (Colossus, Armour), Key of Hours (Lock, Colour Lock), Lantern of Truth (Fog), Jade Censer (Ooze), Shattering Bell (Reflect), Prism Fang (Ward). Petrify, Quake, Bomb Spawn, Drain, Shield, Weakness Shift and Charge have no weapon: board play answers them.
- **Tiers 1–5 counter 30 / 45 / 60 / 80 / 100%.** Tile abilities lose that share of their tiles (the last ones picked). Heals and revives shrink by it. Colour Lock gets that much shorter. Reflect heals that much less, and at tier 5 the reflected waves hurt the boss. Prism Fang lets 15–60% of off-colour damage through a ward. Starpiercer crits 10–30% of hits for ×2–×3, only against a boss with Colossus or armour, and at tier 5 crits go through armour. Extras from tier 3: Brazier ice needs 1 hit less, and Rainbell fire grows every other move.
- **Recipes** use two materials from other regions than the boss's own (Brazier: Ember Gem + Gear Core). Costs per tier: 20/10, 40/15, 70/25, 110/40, 160/60.
- **Loadout:** 2 weapons, one global loadout shared by runs and expeditions. Owning is per weapon kind (one of each).
- **Drops:** a region boss beaten in your own run drops `per_boss × 2` (6) of its material at once. The run-only bosses map to a region: Stone Golem → Frost Shard, Shadow Mage → Thunder Feather, Mountain Titan → Gear Core.
- **Code:** `DivineWeaponData` (data/), `Armory` and `Counters` (core/weapons/). `Perks.counters` carries the loadout into every run (runs, simulator, expeditions, offline). `RunState.make_session` gives each floor the counters and seeds the crit dice. BossState and LevelSession ask Counters (`trim`, `heal_factor`, `ice_hits_off`, `slow_fire`, `color_lock_moves`, `revive_factor`, `reflect_factor`, `ward_pierce`, `roll_crit`). The save gets `inventory.weapons` and `inventory.loadout` (older saves load with none). UI: the hub's Forge tab, weapon hints on expedition cards, badges on the boss avatar, gold pop-ups.
- **Not yet:** AI rule words about weapons.

### As built (Phase 7b)

- **Enchants** (`Enchanting`, core/weapons/): Swift (+1 move when the weapon steps in), Smite (the boss loses 3% of max HP when it steps in, never the last HP), Keen (counts a tier higher, up to 5). "Steps in" = any time the weapon counters something; Swift and Smite fire at most 3 times a floor each (`LevelSession.weapon_uses`, kept by Rewind). Two per weapon, each kind once.
- **Odds:** 60% for the 1st, 40% for the 2nd, +10% per failure on that weapon kind since its last success (pity, kept after a break and in the save). Costs: the 1st enchant costs like tier 3, the 2nd like tier 4, paid either way. A failure destroys the weapon (tiers, enchants, loadout slots). The Forge's dialog shows the odds, cost and break warning before every try.
- **Hall of Weapons:** a second view of the Forge tab. Per weapon kind: best tier + enchants ever (with the date), forged / enchant tries / successes / breaks, now (tier or broken). Hall score = tiers + 2 per enchant. "Copy card" copies a text line.
- **Region loadouts:** each expedition region can carry its own 2 weapons (`MetaState.region_loadouts`, toggles on the region card); without one it carries the main loadout. `MetaProgression.perks_for_run(region)` is used by background trips, estimates and Watch.
- **Save:** `inventory.enchants`, `inventory.pity`, `inventory.hall`, `inventory.region_loadouts` (older saves load with none).

---

## 6c. Programmable AI and expeditions (Phase 6)

### Rule lists, not a text language
The idle AI follows an **ordered list of rules**, like Final Fantasy XII's Gambits: `IF condition → DO action`. Each turn it goes down the list and does the first rule whose condition is true. The last row is always the built-in greedy bot (`MovePicker`). This works with taps on a phone. A text scripting language like Stone Story's could come later for power users, but the rule list comes first.

```
1. IF boss.armour > 0 AND can make Bomb        → make Bomb
2. IF energy full AND board has ≥ 12 Ruby       → cast mega at the Ruby cluster
3. IF boss.intent = charge AND streak ≥ 3       → keep the streak colour
4. IF moves left ≤ 3                            → maximise damage
5. (always)                                     → greedy best score
```

Three kinds of lists share one editor:
- **Move rules:** colour and shape priorities, where on the board to play, keeping a streak or sequence.
- **Skill rules:** when to cast which skill and where (`IF board has X → use skill Y at X`).
- **Shop rules:** which Spirits to buy, merge, sell or move, and when to reroll (`IF Spirit has tag Bomb AND Ruby nodes ≥ 5 → buy`).

**Progression (the main idle sink):**
- **Rule slots:** start with 2, buy up to about 12.
- **Rule words:** conditions and actions are unlocked one by one. You start with colour, shape and moves left. Boss intent, armour, ward, streak, sequence, energy, owned Spirit and so on are unlocked by milestones and by beating each region boss (that boss "teaches" the words for its own mechanic).
- **"Test this script":** runs about 50 simulated runs with the script (the run simulator already does this headless) and shows the clear rate, resources per hour and where runs failed. Tweaking a script and seeing the number move is the core idle loop.
- **Saved loadouts:** a script, a build (colour region focus) and 2 weapons saved per region.

**As built (Phase 6a).** One script (`MetaState.ai_script`, saved in the save file) with **skill rules** (checked first, before each move) and **move rules**, then a fixed last row: the most damage (the greedy bot). The HUD's **Auto** button plays it (`AutoPlayer`, also used by Test Mode's bots); the line above the board says which rule fired. The shop stays manual until 6b.

| Words | Known from the start | Taught by |
|---|---|---|
| Conditions | moves left ≤ N · board has ≥ N of a colour · enemy HP ≤ N% · energy is full · it's a boss floor · a move makes a special tile | any boss: boss uses X in ≤ N moves · each boss: its board mark in "board has ≥ N …" (Golem stone, Wyrm ice, Slime King slime, Clockwork chains and bombs, Mage fog, Roc fire) and its status in "boss has …" (Mage shield, Roc phase 2, Titan armour, Herald ward and charging) · 5-streak milestone: colour streak ≥ N |
| Move actions | match a colour · the biggest match · make a special tile · the most damage | Slime King: hit the weakness · each board-mark boss: clear that mark · Herald: hit the ward colour · 5-wave cascade milestone: play low · 5-streak milestone: keep the colour streak |
| Skill actions | cast the mega-skill · use a targeted skill · use (a named skill) · use nothing | — |

**As built (Phase 6b).** A third list, **shop rules**, shares the same rule slots. While the shop is open the AI does the first shop rule that fires, one action at a time, until a rule says **leave the shop** or none fires; then the fixed last row, the **starting shopper** (Spirits that merge or fill an empty active slot, then every item it can afford: the simulator's old policy), runs once and it presses Next. At most 40 actions per visit.

| Shop conditions | Shop actions |
|---|---|
| gold ≥ N · floor ≥ N · an active Spirit slot is free · a Spirit offer would merge · a (rarity) Spirit is offered · a (tag) Spirit is offered* · rerolled < N times here · the den has a Spirit · (colour) region has ≥ N nodes | buy a Spirit that merges · buy a Spirit for a free slot · buy the rarest Spirit · buy a (tag) Spirit* · buy (skill) charges · buy an upgrade · buy a mega-skill · reroll the shop · sell the weakest Spirit · move the best den Spirit up · leave the shop |

\* taught by owning a ★3 Spirit. "Weakest" / "best" = rarity first, then stars. With a script, Auto plays whole runs: it continues from the result panel, shops, starts the next floor, and hands back to you at Run Over.

Rule slots: 2, +1 for each different boss ever beaten (up to 9), +1 for clearing 20 floors in a run: 12. A rule has up to 2 conditions. Colours are stored by name, because floors with fewer colours drop some. The starting script is the old bot: the mega when energy is full, a targeted skill in the last 3 moves. **Test this script** plays 20 simulated runs with your script and 20 with the starting script (same seeds, your upgrades) and compares the median floor; `RunSimulator` (core/sim) is the same code as the balance simulator.

### Expeditions (regions to farm)
The map has **expedition regions** (placeholders: Volcano, Reef, Glacier, Bamboo Grove, Clockwork Ruins, Sky Temple). They are separate from the six colour regions of the upgrade tree. Each region has:
- a **resource** (materials for Divine Weapons) and the **puzzle shards** of a few Spirits;
- a **region boss** with one signature mechanic (section 6), and elites that add a second;
- a leaning towards one colour archetype (e.g. the Volcano's armoured bosses reward Ruby), so the best build differs per region.

The AI plays expedition floors on its own, in the background or with the game closed. You pick a region, a script and a loadout.

### Idle rewards
- While the game is open, the AI really plays (you can watch it, sped up).
- Offline: the game does **not** simulate the hours. It pays the script's **measured rate** (from its recent real expedition runs, first estimated by "Test this script") × time away, capped (about 12 h) and protected against clock changes (section 3).
- **Active play stays best:** idle gives materials and shards. Skill Points, milestones, new regions and rule words come from active runs, and active runs also pay more per minute. Otherwise the best strategy would be never to play.


### As built (Phase 6c)

| Region | Boss (home floor) | Trip | Elite adds | Material |
|---|---|---|---|---|
| Glacier | Frost Wyrm (6) | floors 1–6 | Petrify | Frost Shard |
| Bamboo Grove | Slime King (9) | floors 4–9 | Lock | Jade Sap |
| Clockwork Ruins | Clockwork Tyrant (12) | floors 7–12 | Quake | Gear Core |
| Volcano | Ashen Roc (18) | floors 13–18 | Armour | Ember Gem |
| Reef | Mirror Serpent (21) | floors 16–21 | Drain | Pearl |
| Sky Temple | Storm Herald (27) | floors 22–27 | Fog | Thunder Feather |

- A **trip** is 6 floors ending on the boss's home floor: the normal floors of that depth, the region boss on the first boss floor and its **Elite** (+the added ability, ×1.3 HP) on the last. Rewards: 1 per floor, 3 per boss, 6 per Elite, nothing for a loss. A region **opens** when you beat its boss in one of your own runs.
- **Background:** `ExpeditionManager` (autoload) plays one floor every 20 s in `RunSimulator` (now steppable: `begin` / `play_next` / `finished`) with your AI script (moves, skills and shop) and upgrades, wherever you are in the game. A new trip starts when one ends.
- **Rate:** each finished trip is measured (materials ÷ floors × 20 s); the last 5 per region give its rate per hour. Starting a region with no measurements simulates 3 trips at once to estimate it (pays nothing).
- **Offline:** at launch, rate × time since the latest clock time ever seen (`max_seen_unix`), capped at 12 h; a clock set back pays nothing. A "Welcome back" dialog in the hub reports it.
- **Watch** plays a trip on the real board with Auto on, the region's background behind it; materials are paid per floor, the trip ends on a loss or after its last floor ("Back to Hub"), and it counts as a measured trip. The background trip waits meanwhile. No Skill Points or milestones come from trips.
- **Not yet:** puzzle shards (Phase 7), loadouts (Divine Weapons, Phase 7), several saved scripts, colour-leaning per region beyond the boss weakness.
- **Balance notes:** with 12×12 boards the early floors are much easier (fresh-save median floor 8 instead of 2), energy fills fast enough for endless extra-move loops against healing bosses (the simulator calls a floor lost after 300 swaps), and the Glacier pays about 260 Frost Shards an hour. Gold also runs high on big boards: **Overkill Bank** pays on uncapped overkill (the killing wave's extra damage, plus every cascade wave after the enemy is dead), worth hundreds of gold on a boss floor with long chains, and a ★2 Koi pays on the frequent 4- and 5-matches. Likely fix: cap overkill gold (per floor, or relative to the enemy's HP). **The chain multiplier is uncapped and exponential** (×1.25 per wave, Kitsune ×1.5–×2): 12×12 boards with specials reach 25–30-wave cascades, so a single move can score millions (seen: 17.3M on floor 4 with Kitsune ★1, and 983k gold through Overkill Bank). Likely fix: cap the multiplier (e.g. ×50), or make steps after wave ~10 add instead of multiply. All for the final balance pass.
---

## 6d. Puzzle shards and Spirit evolution (Phase 7)

- Each Spirit has a **story picture**, cut into a jigsaw (about 12–24 pieces). **Each picture tells a story about its Spirit**, like a scene from its legend: the Kitsune gaining its ninth tail, the Jade Rabbit pounding herbs on the moon. The art comes later; until then, placeholders use the Spirit icon.
- **Shards drop in expeditions.** Each region drops pieces of the Spirits tied to it. Pieces have a shape (edge, corner, middle) and a colour, matching the region challenge that drops them. For example, a region's "win with a 5-streak" challenge drops middle pieces.
- **Duplicates turn into shard dust**, which buys a chosen missing piece. The last piece never takes forever.
- **Completing the picture evolves the Spirit.** An evolved Spirit **changes what it does**, not just its numbers. For example, an evolved Thunderbird's lightning chains through tiles of the colour it hits. In runs, the evolved form replaces the base Spirit in the shop.
- **The finished picture becomes a playable jigsaw.** Shake it to scatter the pieces, then drag them back (the shop's drag-and-drop code carries over). Pieces snap when close. Finishing it gives a small reward the first time each day, plus a "best time" per picture.

### As built (Phase 7c)

- **Six Spirits**, one per region: Glacier → Bai Ze, Bamboo Grove → Jade Rabbit, Clockwork Ruins → Ouroboros, Volcano → Salamander, Reef → Koi, Sky Temple → Thunderbird. Each has `puzzle_region`, `picture`, `story`, `evolved_name`, `evolved_text` (SpiritData, "Evolution" group).
- **Pictures** are 4×4 (16 pieces: 4 corners, 8 edges, 4 middles), placeholders from `tools/art/make_puzzle_pictures.py` (the region background + the Spirit's icon, large).
- **Drops** (`PuzzleBook.drop_for_floor`): won Elite floors → a corner (always), region boss floors → an edge (50%), other won floors → a middle (5%). Offline time: 1 random piece per whole trip, at most 4. Piece shapes come from floor types, not region challenges (none exist yet).
- **Dust:** a duplicate piece gives 1 shard dust; a chosen missing piece costs 5 (click it in the Spirits tab).
- **Evolution** adds a rule (stars keep theirs): Sage Bai Ze (shuffles give 20 energy; every 8th move it shuffles, grouping colours), Moon Rabbit (two lucky colours; both in a wave → double), World Serpent (each echo in a row +50% more), Lava Salamander (from wave 3, every wave drops its bombs), Dragon Koi (5+ matches give +1 move, 3 a floor), Storm Thunderbird (from wave 1; every strike chains through its colour group). In runs: `Perks.evolved` → `RunState.is_evolved` → `SpiritContext.evolved`; the shop and HUD show the evolved name and text. Shapeshifter copies the plain form.
- **Jigsaw** (`JigsawPuzzle`): square pieces (AtlasTextures of the picture) scattered below a frame, dragged, snapped within 36 px; best time per picture; the first finish each day pays 10 of the Spirit's region material.
- **UI:** the hub's Spirits tab (PuzzlePanel, PuzzleBoardView); tab font 26 → 22 to fit seven tabs. **Save:** `puzzles` {pieces (bitmask per Spirit), dust, best_times, rewarded_on}.
- **Not yet:** real story art, puzzles for the other ten Spirits, region challenges that drop specific shapes, tabbed jigsaw piece shapes.

---

## 7. Testing

- `tests/test_board_model.gd`: pure logic tests (initial boards, match finding, gravity, refill, swaps, 300 random moves, determinism).
- `tests/test_level_session.gd`: score, moves, enemy damage, weakness, win/lose rules.
- `tests/board_scene_test.tscn`: plays real swaps on the real board scene with animations, then checks the view matches the model. Also checks locking and restarting.
- `tests/game_flow_test.tscn`: plays the Main scene through win, lose, retry, restart and wrap-around.

Pure-logic tests run as scripts (`-s`). Anything that touches the `EventBus` autoload must run as a scene, because autoloads aren't loaded in `-s` mode.

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_board_model.gd
```

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_level_session.gd
```

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tests/board_scene_test.tscn
```

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tests/game_flow_test.tscn
```

### Balance

`tools/balance_sim.tscn` plays every level 300 times with a random bot and a greedy bot and prints win rates. Current targets (random / greedy win rate): L1 90/97%, L2 67/81%, L3 65/75%, L4 39/49%, L5 36/49%.

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tools/balance_sim.tscn
```

---

## 8. Future: online layer (deferred)

Not built now. Notes kept so later work fits in cleanly.

- Every online call will go through one `BackendService` autoload using `await`, so gameplay code never talks to a provider directly.
- Candidate providers: **Supabase** (managed Postgres, anonymous and email login, Edge Functions for checks), **Nakama** (self-hosted game server, built-in leaderboards), **Talo** (Godot-focused, easiest).
- Guest data already lives in `user://save.json`, so a later "link account" step can upload it.
- Leaderboard rows can reuse the `run_history` shape, plus a server-issued run token and server timestamps.
- Idle rewards would then use server time instead of the device clock.
