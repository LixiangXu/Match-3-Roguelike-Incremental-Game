# Phase 2 walkthrough: levels, goals and results

What's new since Phase 1, and how to work with it in the editor.

---

## 1. Play it

Press **F5**. You start at Level 1 of 5:

| # | Level | Goal | Moves | Board |
|---|---|---|---|---|
| 1 | First Steps | 600 points | 10 | 8×8, 5 colors |
| 2 | Full Spectrum | 760 points | 13 | 8×8, 6 colors |
| 3 | Slime Pit | Slime, 100 HP, weak to Sapphire (blue) | 14 | 8×8, 6 colors |
| 4 | Tight Quarters | 1200 points | 17 | 7×7, 6 colors |
| 5 | Stone Golem | Golem, 172 HP, weak to Emerald (green) | 19 | 8×8, 6 colors |

- A swap that bounces back costs no move.
- Score = tiles × 10 × cascade number. Damage = tiles × 1 × cascade, doubled for the enemy's weak color.
- The level is checked once the board settles, so cascades after your last move still count.
- Win → **Next Level**. Lose → **Retry**. After level 5 → **Play Again** from level 1.
- **Restart Level** resets the current level at any time (except while tiles are moving).

---

## 2. What changed, and who talks to whom

```
                 move_made, tiles_cleared, board_settled
BoardController ─────────────────────────────────────────► Game (main.tscn root)
      ▲                                                     │  owns a LevelSession
      │ start(), lock()                                     │  (moves, score, HP, result)
      └─────────────────────────────────────────────────────┤
                                                            │ level_started, level_updated,
                                                            │ level_ended
                                                            ▼
                                     HUD (labels, HP bar)   ResultPanel (pop-up)
```

- **The board no longer knows about score.** It only reports facts: "a move was made", "these colors were cleared at cascade 2", "the board has settled".
- **`Game`** (`scenes/main/game.gd`) turns those facts into progress through a **`LevelSession`** (`core/level/level_session.gd`), a plain object like `BoardModel` that can be tested without scenes.
- When the board settles, `Game` asks the session whether the level is decided. If it is, `Game` calls `board.lock()`, so the board goes to the new **`LEVEL_END`** state instead of `IDLE`, and the result panel appears.

---

## 3. Making or editing a level (no code)

### Edit an existing level
1. FileSystem dock → `content/levels/level_03.tres` → double-click (or single-click) it.
2. The **Inspector** shows its properties:

| Property | Meaning |
|---|---|
| **Display Name** | Shown at the top of the HUD |
| **Description** | One-line hint under the name |
| **Objective** | `Reach Score` or `Defeat Enemy` |
| **Move Limit** | Moves the player gets |
| Board → **Board Width / Height** | 5–10 cells. Cells shrink automatically to fit. |
| Board → **Num Colors** | Uses the first N tile types (Ruby, Amber, Citrine, Emerald, Sapphire, Amethyst) |
| Board → **Rng Seed** | 0 = different board every time; any other number = always the same starting board |
| Score Goal → **Score Target** | Only used for Reach Score |
| Enemy → **Enemy Name / Enemy Max HP** | Only used for Defeat Enemy |
| Enemy → **Enemy Weakness** | Drag a tile `.tres` from `content/tiles/` here. That color deals ×2 damage. Click the ⌄ arrow → **Clear** to remove it. |

3. Press **Ctrl+S** (**Cmd+S** on Mac) to save the resource, then F5.

### Add a new level
1. FileSystem dock → right-click `content/levels/` → **Create New → Resource…**
2. In the search box type `LevelData` → **Create** → name it `level_06.tres` → **Save**.
3. Fill in its properties as above.
4. Open `scenes/main/main.tscn` → click the root **Main** node → Inspector → **Levels** → expand the array → **Add Element** → drag `level_06.tres` into the new slot.
5. Save the scene (**Cmd+S**).

Or **duplicate** an existing level: right-click `level_04.tres` (bosses now live in `content/bosses/`, see Phase 3) → **Duplicate…** → rename. Then add it to the Levels list.

`LevelData` appears in the Create Resource list because `data/level_data.gd` starts with `class_name LevelData` and `extends Resource`. Any class written that way becomes a resource type you can make in the editor.

---

## 4. Main scene changes (`scenes/main/main.tscn`)

```
Main (Node2D)            script: game.gd   ← new
├── HUD                  instance of ui/hud/hud.tscn (rebuilt)
├── Board                instance of scenes/board/board.tscn
│                        Auto Start = OFF  ← overridden on this instance
└── ResultPanel          instance of ui/result_panel/result_panel.tscn   ← new
```

**Main node Inspector:**
| Property | Value |
|---|---|
| **Levels** | The 5 level resources, in play order |
| Rules → **Points Per Tile** | 10 |
| Rules → **Damage Per Tile** | 1 |

**Instance overrides.** Click **Board** in main.tscn and look at **Default Board → Auto Start**. It's off here, but on inside `board.tscn` itself. An instanced scene can override any exported property. The Inspector marks overridden values with a ↺ "revert" arrow, which resets them to the scene's own value. Auto Start stays on in `board.tscn` so that you can open `board.tscn` and press **F6** (Run Current Scene) to test the board by itself.

---

## 5. The HUD (`ui/hud/hud.tscn`)

```
HUD (CanvasLayer)
└── Margin (MarginContainer, Full Rect, Mouse Filter = Ignore)
    └── VBox (VBoxContainer, Separation = 8)
        ├── %LevelLabel       "Level 3 / 5 · Slime Pit"
        ├── %GoalLabel        level description (Autowrap = Word (Smart))
        ├── StatsRow (HBoxContainer)
        │   ├── %MovesLabel   Horizontal sizing: Expand          → left half
        │   └── %ScoreLabel   Expand + Horizontal Alignment Right → right half
        ├── %EnemyBox (VBoxContainer)   Visible OFF by default; shown on enemy levels
        │   ├── EnemyRow (HBoxContainer)
        │   │   ├── %EnemyLabel      "Slime   HP 62 / 100"
        │   │   └── %WeaknessLabel   colored with the weak tile's color from code
        │   └── %HPBar (ProgressBar)
        ├── %ComboLabel
        ├── Spacer (Control, Vertical Expand)
        ├── %StateLabel
        └── %RestartButton    Focus Mode = None
```

New Inspector techniques:

| Where | Setting | What it does |
|---|---|---|
| HPBar | **Show Percentage** off | Hides the "62%" text |
| HPBar | Theme Overrides → Styles → **Background / Fill** → `New StyleBoxFlat` | Custom bar colors. Click the StyleBoxFlat to edit **Bg Color** and **Corner Radius**. |
| HPBar | **Step** 1 | Whole-number HP |
| MovesLabel / ScoreLabel | Container Sizing → Horizontal → **Expand** | Two labels share a row 50/50 |
| RestartButton | Focus → **Focus Mode** → None | Stops the button keeping keyboard focus after a click |
| EnemyBox | **Visible** off | The script turns it on for enemy levels |

The HP bar slides down smoothly with a tween in `hud.gd`: `create_tween().tween_property(hp_bar, "value", new_hp, 0.3)`.

---

## 6. The result panel (`ui/result_panel/result_panel.tscn`)

```
ResultPanel (CanvasLayer, Layer = 10)        script: result_panel.gd
└── Dim (ColorRect, Full Rect, Color = black at 65% alpha)
    └── Center (CenterContainer, Full Rect, Mouse Filter = Ignore)
        └── Panel (PanelContainer, Custom Minimum Size x = 560)
            └── VBox (Separation = 28)
                ├── %TitleLabel       "Victory!" / "Out of Moves"
                ├── %DetailLabel      Autowrap = Word (Smart)
                └── %ContinueButton   "Next Level" / "Retry" / "Play Again"
```

| Setting | Why |
|---|---|
| CanvasLayer **Layer = 10** | Higher layers draw on top. The HUD is layer 1 (the default), so the panel covers it. |
| Dim's **Mouse Filter = Stop** (the default for ColorRect) | Swallows clicks so the board underneath can't be played |
| CenterContainer | Keeps the panel centered on any screen size |
| Panel → Theme Overrides → Styles → **Panel** = StyleBoxFlat | Rounded corners, border, and **Content Margin** for inner padding |

The panel only emits `continue_pressed`. It doesn't decide what "continue" means; `Game` does. That keeps the pop-up reusable for later screens (run over, chest opened…).

---

## 7. New tools

### Balance simulator: `tools/balance_sim.tscn`
Plays every level 300 times with two bots and prints a table:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tools/balance_sim.tscn
```

- **random** bot: any valid move. The floor for a human.
- **greedy** bot: the move that clears the most tiles right now (counting weakness). Doesn't plan for cascades.

Level numbers were tuned so the random bot's win rate falls 90% → 67% → 65% → 39% → 36%. After editing a level, re-run it to see the effect.

This works because `BoardModel` and `LevelSession` are plain objects: the simulator plays thousands of games in seconds with no animation. The AI solver in Phase 6 will build on the same idea.

### Test Mode
The old preview script became **Test Mode**: start at any level or boss, let a bot play, speed things up and more. See [TESTING.md](TESTING.md).

---

## 8. GDScript lessons from this phase

- **Coroutines must be awaited or called as a statement.** `var x := board.try_swap(a, b)` is a parse error, because `try_swap` returns nothing and pauses partway through. Write `await board.try_swap(a, b)`, or call it bare to "fire and forget".
- **Awaiting a signal resumes you *during* the emit**, before other code reacting to that signal has finished. If you need everyone to be done, also `await get_tree().process_frame`.
- **Autoloads don't exist in `-s` script mode.** Tests that touch `EventBus` run as scenes (`.tscn` with a script on the root).
- **Typed arrays:** `slice()` may return a plain `Array`. Use `typed_array.assign(other)` to copy into an `Array[TileTypeData]` safely.

---

## 9. Enemy avatars and hit effects (added after Phase 2)

### What you see
- Enemy levels show a pixel-art **avatar** that slowly "breathes" (squash and stretch).
- **Weak to** shows the actual tile shape and color, drawn by the same code as the board.
- Each hit flashes the avatar red (gold for weakness hits) and shakes it. A damage number rises ("WEAK! -12" for weakness hits), and pixel particles burst from the avatar.
- Every cleared tile bursts into particles of its color, on every level.
- On victory the avatar tips over and fades.

### The enemy panel (in `ui/hud/hud.tscn`)
```
%EnemyBox (HBoxContainer, Separation = 16)
├── %AvatarFrame (Control, Custom Minimum Size 104×104)
│   └── %Avatar (TextureRect, Full Rect)
└── EnemyInfo (VBoxContainer, Horizontal Expand, Alignment = Center)
    ├── %EnemyLabel
    ├── %HPBar
    └── %WeaknessRow (HBoxContainer)
        ├── WeakText (Label "Weak to")
        ├── %WeaknessIcon (Control + tile_icon.gd, 32×32)
        └── %WeaknessLabel
```

| Node | Setting | Why |
|---|---|---|
| Avatar | **Expand Mode** = Ignore Size, **Stretch Mode** = Keep Aspect Centered | The picture fills the 104×104 frame without stretching |
| Avatar | Layout → Transform → **Pivot Offset** = (52, 104) | Scaling and rotating happen around the bottom center, so the enemy "breathes" from the ground up and tips over at its feet |
| AvatarFrame | a plain **Control**, not a Container | A Container would snap the Avatar back into place every frame; a plain Control lets code shake it with `position` |
| WeaknessIcon | script `ui/components/tile_icon.gd` | A custom Control. Its `@tool` line makes it draw inside the editor too. |

### Giving an enemy a picture
1. Put a PNG or SVG in `assets/enemies/`.
2. Open the level (`content/levels/level_03.tres`) → Inspector → **Enemy → Enemy Avatar** → drag the image in.

The two avatars (`slime.svg`, `golem.svg`) are generated from ASCII grids in `tools/art/make_enemy_svgs.py`. Each character is one pixel. To change the art, edit a grid or palette and run:

```bash
python3 tools/art/make_enemy_svgs.py
```

(`tools/art/` has a `.gdignore` file, so Godot doesn't try to import the Python script.)

SVGs are turned into images when Godot imports them. Each art pixel becomes 8×8 image pixels, and the project's **Nearest** texture filter keeps the edges sharp.

### How the effects are wired
```
LevelSession.register_clear() → {"damage": 12, "weak": true}
        │
Game ───┴──► EventBus.enemy_damaged(12, true) ──► HUD: flash, shake, number, particles
BoardView.animate_clear() ──► ParticleBurst.spawn(...) per tile
```

- `scenes/effects/particle_burst.gd` is a **CPUParticles2D** set up entirely in code: one-shot, all particles at once, gravity, fading out. It deletes itself when done (`finished.connect(queue_free)`). CPU particles behave the same in the Compatibility renderer and in web builds.
- Tile bursts are added to the **Board** node, not BoardView, because BoardView clips its children to the board. Particles would be cut off at the edge.
- The three avatar effects use different properties so they never fight: breathing uses `scale`, shaking uses `position`, flashing uses `modulate`.

### Trying effects quickly
Test Mode can jump to a boss and let a bot play (it prefers the weakness color):

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=golem play=3
```

---

## 10. Player avatar and mega-skill energy

### What you see
- A **Hero** panel under the board: a pixel-art wizard (it breathes too), an **Energy** counter and bar.
- Every match sends up to 6 glowing **orbs** with sparkle trails flying along curved paths from the cleared tiles into the bar. The bar fills when they arrive.
- When the bar is full, it turns **gold**, bursts, sparkles continuously, **MEGA READY!** pulses, and the hero glows.
- Energy: 2 per tile + 5 per cascade step after the first, capacity 100, reset each level. Spending it on mega-skills comes in Phase 3.

### The player panel (in `ui/hud/hud.tscn`)
```
%PlayerBox (HBoxContainer, placed after the Spacer, so it sits under the board)
├── %PlayerAvatarFrame (Control, 96×96)
│   └── %PlayerAvatar (TextureRect, texture = assets/player/hero.svg, Pivot Offset (48, 96))
└── PlayerInfo (VBoxContainer, Horizontal Expand)
    ├── PlayerRow (HBoxContainer)
    │   ├── PlayerLabel "Hero"
    │   └── %EnergyLabel "Energy 40 / 100"
    ├── %EnergyBar (ProgressBar, cyan StyleBoxFlat fill)
    └── %MegaLabel "MEGA READY!"   Modulate alpha 0 (invisible but keeps its space)
```

**Why Modulate alpha instead of Visible?** A hidden node gives up its space, so the layout would jump when it appears. An invisible-but-present one (alpha 0) keeps its space.

**Why duplicate the fill style in code?** `hud.gd` calls `.duplicate()` on the bar's fill StyleBox before turning it gold. StyleBoxes are resources, and resources are shared: without the copy, changing its color would change every bar that uses it.

### How the effects are wired
```
Game: energy.add_from_clear() ──► EventBus.energy_changed(current, capacity, gained)
                                     └─► HUD: wait for the orbs (0.45 s), then fill the bar
BoardView.animate_clear() ──► EventBus.tiles_vanished(positions, colors)
                                     └─► HUD: launch orbs from those positions
```
- `tiles_vanished` is a **visual-only** signal: game rules never listen to it.
- Each orb is a `Node2D` holding a `ColorRect` (the glowing square) and a `CPUParticles2D` trail with **Local Coords off**, so trail particles stay where they were emitted instead of moving with the orb.
- The curved flight uses `tween_method` with a quadratic Bézier: two `lerp`s inside a third.
- The ready sparkles are a `CPUParticles2D` with a **Rectangle** emission shape the size of the bar, added as a child of the bar so they follow it.
