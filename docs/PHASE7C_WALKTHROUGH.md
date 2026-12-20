# Phase 7c walkthrough: Spirit puzzles and evolution

Six Spirits, one per expedition region, now have a **story picture** cut into a 4×4 puzzle. Expeditions drop its pieces. Finish a picture and that Spirit **evolves**: in your runs it does something new, under a new name. A finished picture also becomes a **jigsaw** you can play, with a best time and a small daily reward.

## 1. The six Spirits

| Region | Spirit | Evolves into | What changes |
|---|---|---|---|
| Glacier | Bai Ze | Sage Bai Ze | Each shuffle also gives 20 energy, and every 8th move it shuffles the board itself, grouping colours |
| Bamboo Grove | Jade Rabbit | Moon Rabbit | Two lucky colours each floor; a wave that clears both pays double |
| Clockwork Ruins | Ouroboros | World Serpent | Each echo in a row grows by +50% more |
| Volcano | Salamander | Lava Salamander | From the 3rd wave of a cascade, every wave drops its bombs, special match or not |
| Reef | Koi | Dragon Koi | Every match of 5+ also gives +1 move (3 a floor) |
| Sky Temple | Thunderbird | Storm Thunderbird | Lightning strikes from the 1st wave, and every strike chains through its whole colour group |

Evolving **adds a rule**; the Spirit keeps its stars and everything they do. In runs, the shop and HUD show the evolved name, and the description gets an "Evolved:" line. A Shapeshifter next to an evolved Spirit copies its plain form.

## 2. Pieces, shapes and dust

The 16 pieces come in three shapes, and each comes from a different part of a trip:

| Shape | Pieces | Dropped by | Chance |
|---|---|---|---|
| Corner | 4 | the region's Elite (last floor) | always |
| Edge | 8 | the region's boss | 50% |
| Middle | 4 | other won floors | 5% |

A piece you already have becomes **1 shard dust**. In the **Spirits** tab you can click any missing piece to buy it for **5 dust**, so the last piece never takes forever.

Time away pays pieces too: 1 per whole trip the time allowed, at most 4, in random shapes. The "Welcome back" box and the expedition log say what dropped, and so does the result panel when you Watch a trip.

## 3. The Spirits tab

`scenes/hub/puzzle_panel.gd` (**PuzzlePanel**) is a new hub tab, built in code like the Forge. To fit seven tabs on the 900-wide screen, the tab font went from 26 to 22: select `Margin/VBox/Tabs` in `hub.tscn` and look at **Theme Overrides → Font Sizes** in the Inspector.

Each card shows the picture, the region and piece count, the story line, and what evolving does. Finished cards also have **Play jigsaw** and your best time.

The picture is a **PuzzleBoardView** (`ui/puzzle/puzzle_board_view.gd`), a plain Control that draws itself in `_draw()`:
- `draw_texture_rect_region()` copies one square of the picture into each cell. Missing cells are drawn very dark, with their shape's symbol on top.
- `_gui_input()` turns a click into a piece number and emits `piece_clicked(piece)`.

In Python terms, it's a canvas widget with a paint method and a mouse handler. `queue_redraw()` asks Godot to call `_draw()` again.

## 4. The jigsaw

`ui/puzzle/jigsaw_puzzle.gd` (**JigsawPuzzle**) covers the whole screen. It sits on its own **CanvasLayer** (layer 20). A CanvasLayer is a separate drawing layer; a higher number draws on top, so nothing in the hub can show through.

- **The pieces:** each one is a TextureRect whose texture is an **AtlasTexture**, a "window" onto one region of the picture. No new image files are needed.
- **Dragging:** the jigsaw itself (not the pieces) handles the mouse in `_gui_input`. A press picks the topmost loose piece under the pointer, motion moves it, and a release within 36 pixels of its home **snaps** it in (`place()`).
- **Finishing:** when all 16 are in place, `MetaProgression.finish_jigsaw()` records the best time. The first finish each day pays **10 of that Spirit's region material**.
- **Scatter** throws the pieces out again and restarts the clock.

## 5. The pictures

The pictures are placeholders made by `tools/art/make_puzzle_pictures.py`. Each one takes the region's background, adds a glow and sparkles, and draws the Spirit's pixel-art icon five times larger. Real story art can replace `assets/puzzles/<spirit>.png` later: keep the file name, or drag a new picture onto the Spirit's **Picture** field.

## 6. Making a Spirit evolvable in the Inspector

Open a Spirit, for example `content/spirits/koi.tres`. The Inspector has a new **Evolution (Phase 7c)** group:

- **Puzzle Region:** the expedition region id that drops its pieces (`reef`).
- **Picture:** the story picture, which should be square.
- **Story:** the caption.
- **Evolved Name** and **Evolved Text:** shown once it evolves.

What the evolved Spirit actually *does* lives in its effect script. Each hook gets `ctx.evolved` (true or false), so the Koi's rule is a few lines in `data/spirits/effects/koi_effect.gd`:

```gdscript
if ctx.evolved and int(ctx.state.get("moves", 0)) < EVOLVED_MOVES:
	ctx.state["moves"] = int(ctx.state.get("moves", 0)) + 1
	ctx.moves(1)
```

To give a seventh Spirit a puzzle, there are three steps:
1. Fill in its Evolution fields.
2. Add its path to `PuzzleBook.SPIRIT_PATHS`.
3. Use `ctx.evolved` in its effect.

Each region drops one Spirit's pieces, so a seventh Spirit also needs a region that drops it.

## 7. How the code fits together

```
PuzzleBook (core/spirits/)     pieces (bitmask per Spirit), dust, best times, daily rewards; saved as "puzzles"
  drop_for_floor / drop        what expeditions call (ExpeditionManager)
  evolved()                    → MetaState.perks().evolved → RunState.is_evolved(data)
SpiritRunner._entries          passes "evolved" into each hook's SpiritContext
SpiritData.name_for / describe_for   evolved names and text for the shop and HUD
```

Each Spirit's pieces are stored as one integer **bitmask**: bit *i* set means piece *i* is owned. That's the same trick as Python's `mask |= 1 << i`.

## 8. Test Mode

| Switch | Example | What it does |
|---|---|---|
| `shards=` | `shards=koi,thunder:5`, `shards=all` | Give puzzle pieces: a Spirit's whole picture, or a number of random pieces. `all` evolves all six. |
| `dust=` | `dust=40` | Set shard dust |
| `jigsaw=` | `jigsaw=koi` | Finish that picture and open its jigsaw at launch (use with `hub=1 tab=spirits`) |

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 tab=spirits shards=thunder:11,bai_ze:3 dust=12
```

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 tab=spirits jigsaw=koi
```

To see the evolved Spirits in a run:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- shards=all spirits=koi,thunderbird,salamander auto=script delay=0.6
```

`tests/test_puzzles.gd` (177 checks) covers:
- the six Spirits' data;
- piece shapes and drops;
- duplicates turning into dust, and buying pieces;
- finishing a picture and evolving;
- the jigsaw's best time and daily reward;
- saving;
- every evolved rule against its plain form.

`tests/hub_test` buys a piece by clicking, then plays a jigsaw to the end.

## 9. Not yet

- **Real story art** for the six pictures.
- **Puzzles for the other ten Spirits.**
- **Piece colours tied to region challenges**, as in the design ("win with a 5-streak" drops middles). The shapes come from the floor type for now.
- **Jigsaw piece shapes:** the pieces are plain squares, not tabbed jigsaw shapes.
- **Numbers:** drop chances, dust prices and rewards are placeholders for the balance pass.
