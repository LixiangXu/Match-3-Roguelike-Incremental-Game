# Phase 0 + 1 walkthrough: how the project is put together

This explains every scene, node and Inspector setting in the project so far, with Python comparisons where they help. Read it with Godot open beside it.

---

## 1. Open and run the project

1. Open **Godot** (`/Applications/Godot.app`). The **Project Manager** window appears.
2. Click **Import**. Browse to this folder and select `project.godot`. Click **Open** / **Import & Edit**.
3. The editor opens. Press **F5** (or the ▶ "Run Project" button, top right) to play.
4. To play: click a tile, then click a neighbour. Or press on a tile and drag toward a neighbour.

The first time a folder is opened, Godot creates a hidden `.godot/` folder (its cache). It's in `.gitignore` and you never edit it.

---

## 2. A tour of the editor

| Area | Where | What it's for |
|---|---|---|
| **FileSystem** dock | bottom-left | All project files (`res://` is the project folder) |
| **Scene** dock | top-left | The node tree of the scene you have open |
| **Inspector** | right | Properties of the selected node or resource |
| **Viewport** | center | 2D view of the scene. Switch with **2D / Script** tabs at the top. |
| **Output** panel | bottom | `print()` output and errors |

---

## 3. Godot concepts for a Python programmer

| Godot | Python comparison |
|---|---|
| **Node** | An object that lives in a tree. Every node has a type (`Node2D`, `Label`, `Button`…) and optionally one script. |
| **Script** (`.gd`) | A class. `extends Node2D` = `class Board(Node2D)`. `class_name BoardModel` makes the class name global, like a top-level import you never have to write. |
| **Scene** (`.tscn`) | A saved tree of nodes, like a reusable template. You can drop one scene inside another ("instancing"). |
| **Resource** (`.tres`) | A saved data object, like a `@dataclass` instance written to disk. Edited in the Inspector. |
| `@export var x: int = 5` | Shows `x` in the Inspector so you can change it per node without touching code. |
| `@onready var view = $BoardView` | Looks up the child node named `BoardView` once the node is ready. `$` = "child by path". |
| `%ScoreLabel` | Looks up a node marked "Access as Unique Name" anywhere in the same scene. |
| **Signal** | An observer/event: `signal score_changed(total)`, `.emit(...)`, `.connect(func)`. |
| `await something` | Like `await` in asyncio: the function pauses until a signal fires or a coroutine finishes, and the game keeps running meanwhile. |
| `_ready()` | Called once when the node enters the tree, after its children are ready. Like `__init__` but with the tree available. |
| `_unhandled_input(event)` | Called for each input event that the UI didn't already use. |
| `_draw()` | Custom drawing for a node. Call `queue_redraw()` to have it run again. |
| Autoload | A node created at startup that every script can reach by name, like a module-level singleton. |
| `RefCounted` | A plain object with no node, freed automatically when nothing references it. Closest to a normal Python object. |
| Typed `var x: int`, `:=` | Optional static types. `var n := 3` infers `int`. Types catch bugs early and make code faster. |
| `Array[Vector2i]` | A typed list. `Vector2i` is an (x, y) pair of ints. `Dictionary` = `dict`. |

---

## 4. Project settings (Project → Project Settings)

Already set in `project.godot`. To see them, open **Project → Project Settings** and turn on **Advanced Settings** (toggle at the top right).

| Setting | Value | Why |
|---|---|---|
| Application → Run → **Main Scene** | `res://scenes/main/main.tscn` | The scene F5 starts |
| Display → Window → Size → **Viewport Width / Height** | 720 × 1280 | The design resolution: all positions use this size |
| Display → Window → Size → **Window Width / Height Override** | 1080 × 1920 | The actual window on your desktop. Larger than most laptop screens, so the window is shrunk to fit; lower it (540 × 960) for a smaller window. |
| Display → Window → Stretch → **Mode** | `canvas_items` | Scales the game smoothly to any window size |
| Display → Window → Stretch → **Aspect** | `expand` | Other screen shapes get extra space instead of black bars |
| Rendering → Renderer → **Rendering Method** | `gl_compatibility` | Best for 2D, and required for a web build on GitHub Pages |
| Rendering → Textures → Canvas Textures → **Default Texture Filter** | `Nearest` | Keeps pixel art sharp instead of blurry |
| Rendering → Environment → **Default Clear Color** | dark purple | The background color |
| **Globals → Autoload** tab | `EventBus` → `res://autoload/event_bus.gd` | Makes `EventBus` available in every script |

**How an autoload is added (for future ones):** Project Settings → **Globals** tab → **Autoload** → click the folder icon, pick the script, check the **Node Name**, click **Add**.

---

## 5. The scenes

### `scenes/main/main.tscn`: the scene that starts the game

```
Main (Node2D)
├── HUD     ← instance of ui/hud/hud.tscn
└── Board   ← instance of scenes/board/board.tscn
```

Main has no script. It only puts the two sub-scenes together.

**How you'd build it by hand:**
1. **Scene → New Scene**. In the Scene dock, click **2D Scene**. That creates a `Node2D` root. Double-click it and rename it to `Main`.
2. Drag `ui/hud/hud.tscn` from the FileSystem dock onto `Main` in the Scene dock. Repeat with `scenes/board/board.tscn`.
3. **Scene → Save Scene As** → `scenes/main/main.tscn`.

The 🎬 icon next to HUD and Board in the Scene dock means "this is an instanced scene". To edit what's inside, open its own `.tscn` file.

### `scenes/board/board.tscn`: the board

```
Board (Node2D)            script: board_controller.gd
└── BoardView (Node2D)    script: board_view.gd
    └── (TileView nodes are created by code at runtime, 64 of them)
```

**Board node Inspector settings** (click `Board` with board.tscn open):

| Inspector property | Value | Meaning |
|---|---|---|
| Board → **Board Width / Height** | 8 / 8 | Grid size (slider limited to 5–12) |
| Board → **Cell Size** | 80 | Pixels per cell (8 × 80 = 640 of the 720 width) |
| Board → **Rng Seed** | 0 | 0 = random board each time; any other number = always the same board (handy for testing) |
| Board → **Tile Types** | 6 entries | One `TileTypeData` per color. **The number of entries is the number of colors.** Remove one to play with 5 colors. |
| Layout → **Vertical Offset** | 40 | Pushes the board below center to make room for the score |
| Scoring → **Points Per Tile** | 10 | Score = tiles × points × cascade number |

These headings ("Board", "Layout", "Scoring") come from `@export_group(...)` lines in the script.

**BoardView node Inspector settings:**

| Inspector property | Value | Meaning |
|---|---|---|
| CanvasItem → Visibility → **Clip Children** | `Clip + Draw` | Tiles that fall in from above are hidden until they enter the board. The board's own background (from `_draw()`) acts as the mask. |

**How you'd build it by hand:**
1. New scene → **2D Scene** → rename the root `Board`.
2. Right-click `Board` → **Add Child Node** → search `Node2D` → **Create**. Rename it `BoardView`.
3. Attach scripts: select a node, then drag the `.gd` file from the FileSystem dock onto the node in the Scene dock. (Or right-click → **Attach Script** to create a new one.)
4. Select `BoardView` → Inspector → **CanvasItem → Visibility → Clip Children** → `Clip + Draw`.
5. Select `Board` → Inspector → **Tile Types** → click the array to expand it → set **Size** to 6 → drag each `.tres` from `content/tiles/` into a slot.

### `ui/hud/hud.tscn`: score and buttons

```
HUD (CanvasLayer)                  script: hud.gd
└── Margin (MarginContainer)       Layout: Full Rect
    └── VBox (VBoxContainer)       stacks children top to bottom
        ├── %ScoreLabel  (Label)
        ├── %ComboLabel  (Label)   "Combo x3!" flashes here
        ├── %StateLabel  (Label)   shows the current state machine state
        ├── Spacer       (Control) pushes the button to the bottom
        └── %NewBoardButton (Button)
```

| Node | Inspector property | Value | Why |
|---|---|---|---|
| HUD | (type) | `CanvasLayer` | Draws on top of the game and doesn't move with it |
| Margin | Layout → **Anchors Preset** | `Full Rect` | Fills the whole screen |
| Margin | Theme Overrides → Constants → **Margin Left/Top/Right/Bottom** | 32 / 48 / 32 / 48 | Padding from the screen edges |
| Margin, VBox, Spacer | Mouse → **Filter** | `Ignore` | Clicks pass through to the board instead of being eaten by these invisible boxes |
| ScoreLabel | Theme Overrides → Font Sizes → **Font Size** | 56 | Big score |
| ScoreLabel, ComboLabel, StateLabel | **Horizontal Alignment** | Center | |
| ComboLabel | Theme Overrides → Colors → **Font Color** | yellow | |
| ComboLabel | Layout → **Custom Minimum Size** y | 52 | Reserves space even when empty, so nothing jumps |
| Spacer | Layout → Container Sizing → **Vertical** → **Expand** | on | Takes all spare height |
| NewBoardButton | Container Sizing → **Horizontal** | `Shrink Center` | Centered, not stretched across the screen |
| ScoreLabel, ComboLabel, StateLabel, NewBoardButton | right-click → **Access as Unique Name** | on | Lets `hud.gd` find them with `%Name`. A `%` badge appears next to them. |

---

## 6. The scripts, and who talks to whom

```
         input                              EventBus signals
Player ────────► BoardController ─────────────────────────────► HUD
                  │        │                                   (labels)
     rules        │        │  animate                    ▲
                  ▼        ▼                             │ new_board_requested
             BoardModel  BoardView ──► TileView ×64      │
             (pure data) (tweens)      (draws a shape)   HUD button
```

| File | Role |
|---|---|
| `core/board/board_model.gd` | The rules. A grid of color numbers. Finds matches, applies gravity, refills, shuffles. No nodes. Fully tested. |
| `scenes/board/board_controller.gd` | The **state machine**. Handles clicks and drags, asks the model what happens, tells the view to animate it, adds up score. |
| `scenes/board/board_view.gd` | Creates one `TileView` per cell and animates swaps, clears, falls and spawns with tweens. |
| `scenes/board/tile_view.gd` | Draws one tile shape (or a texture, once you add pixel art). |
| `ui/hud/hud.gd` | Updates labels from `EventBus` signals and sends the button press through `EventBus`. |
| `autoload/event_bus.gd` | Signal declarations only. |
| `data/tile_type_data.gd` + `content/tiles/*.tres` | Tile colors and shapes as data. |

### How one swap flows through the state machine

Watch the **State** label under the score while you play:

1. `IDLE`: you drag a tile. `try_swap(a, b)` is called.
2. `SWAPPING`: the model checks whether the swap makes a match, and the tiles slide.
3. No match → `SWAP_BACK`: they slide back → `IDLE`.
4. Match → `MATCHING` → `CLEARING` (tiles shrink away, score added) → `FALLING` / `REFILLING` (tiles drop, new ones fall in from above).
5. Back to `MATCHING`. If the fallen tiles made new matches, that's a cascade, scored ×2, ×3…
6. `SETTLED`: if no moves are left, `SHUFFLING`. Then `IDLE`.

Each animation step is `await view.animate_...()`, so the code reads top to bottom like a script while the game keeps rendering.

---

## 7. Things to try in the Inspector (no code)

- **Change a color or shape:** FileSystem → `content/tiles/ruby.tres` → Inspector → change **Color** or **Shape**. Press F5.
- **Add pixel art:** drop a PNG into `assets/`, then drag it into a tile's **Texture** slot. It replaces the shape.
- **Bigger board:** open `board.tscn`, select `Board`, set Width/Height to 9 and Cell Size to 70.
- **Fewer colors (easier, more cascades):** in **Tile Types**, remove one entry.
- **Same board every time:** set **Rng Seed** to e.g. 42.

---

## 8. Running the tests

From the project folder in a terminal:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_board_model.gd
```

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . res://tests/board_scene_test.tscn
```

Both print `PASSED` and exit with code 0 when everything works.
