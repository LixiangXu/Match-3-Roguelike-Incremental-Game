# Visual Effects walkthrough: jelly tiles and juicier skills

This pass changes only how things look and move. No game rule changed, so the simulator's numbers are the same as before.

## 1. Jelly tiles

### The 3D look

`TileView.draw_tile()` (`scenes/board/tile_view.gd`) now draws each tile in layers, from back to front:

1. **Side**: the same shape, shifted down a little and darkened, so the tile looks thick.
2. **Body**: `draw_polygon(points, colors)` with one colour per corner, lighter at the top and darker at the bottom. Godot blends the colours across the shape, which gives a smooth gradient without a shader.
3. **Inner glow**: a smaller, lighter copy of the shape, shifted up and left, like light inside the jelly.
4. **Outline, highlight and glint**: a tilted white ellipse and a small white dot.

A soft oval **shadow** is drawn on the tile node itself, so it stays on the "floor" while the body squashes above it. The HUD's tile icons use the same function, so they're shiny too.

### The wobble: a spring

Each tile now has a child Node2D, `_body`, and everything except the shadow is drawn on it. Its `scale` comes from a **damped spring**, worked out every frame in `TileView._process()`:

```python
# The same idea in Python
velocity_s += (STIFFNESS * (target - stretch) - DAMPING * velocity_s) * dt
stretch    += velocity_s * dt
body.scale  = (1 + stretch.x, 1 + stretch.y)
```

- **Moving fast** sets the target: falling makes it tall and thin, and sliding in a swap makes it wide.
- **Stopping suddenly** (landing, or the end of a swap) kicks the spring the other way, so it squashes flat, overshoots and wobbles back. The tile works this out by itself from how its position changes, so every tween (falls, swaps, shuffles, hints) wobbles it without any extra code.
- **`poke(impulse)`** shakes it on purpose. Tiles next to a popped tile get poked (a ripple), and so do tiles hit by a skill or a boss.
- **Selected** tiles bounce, and every tile **breathes** a little at rest, each out of step with its neighbours.

The body is scaled from the tile's **bottom** (`_body.position` is moved down and the drawing moved back up), so squashes sit on the ground instead of shrinking towards the middle.

Why a child node? BoardView's tweens already animate the tile's own `scale` (popping, specials) and `modulate`. Putting the spring on a separate node means they never fight over the same property.

To tune the feel, change the constants at the top of `tile_view.gd`. **Jelly Stiffness** sets how fast it springs back, **Jelly Damping** how quickly the wobble dies down (lower is wobblier), and **Stretch Per Speed** / **Max Stretch** how much movement stretches it.

### Popping

A cleared tile now swells to 122% and then squeezes away. Each one also gets a coloured ring, on top of the old sparks.

## 2. The effects toolkit: Vfx

`scenes/effects/vfx.gd` (class **Vfx**) makes one-shot effects. Each is a Node2D that draws itself in `_draw()`, animates for its duration and then frees itself. Like ParticleBurst, it uses no scene file:

| Call | Effect |
|---|---|
| `Vfx.ring(parent, at, color, from_r, to_r)` | an expanding shockwave ring |
| `await Vfx.fly(parent, from, to, color)` | a glowing orb with a trail; waits until it lands |
| `Vfx.orb(...)` | the same orb, without waiting (several at once); has an `arrived` signal |
| `Vfx.rays(parent, at, color, length)` | turning rays of light |
| `Vfx.flash(parent, rect, color)` | a fading flash of colour |
| `Vfx.bolt(parent, from, to, color)` | flickering lightning |
| `Vfx.slam(parent, "TEXT", at, color)` | a big title that slams in and fades |
| `Vfx.burst(parent, at, color, style)` | sparks in a style: `ice`, `dust`, `slime`, `fire`, `metal`, `magic` |

`fly()` is a coroutine, like an `async def` in Python: `await Vfx.fly(...)` pauses the caller until the orb arrives, so the skill hits *after* its orb lands.

## 3. Where the effects play

| When | What you see | Code |
|---|---|---|
| **A skill** | its button punches; an orb flies from the button to the target, then a ring and sparks at the target and a small ring on each tile it hits | `BoardView.animate_skill()`, called by `BoardController.use_skill()` before the skill's own animation |
| **A mega-skill** | an orb from the button, a screen flash, turning rays, two shockwaves, its name slammed over the board ("METEOR!"), sparkles, a screen shake | `BoardView._mega_fx()` |
| **A Spirit acting** | its card punches and glows with a ring; an orb of its colour flies to where the last match was, with a burst of sparkles | `HUD._spirit_fx()` |
| **A boss ability** | the avatar lunges (swells, tilts and flashes red) with a ring; one orb per affected tile flies from the avatar; each lands with sparks in the ability's style (Freeze: ice, Petrify / Quake: dust and a shake, Ooze: slime, Burn / Inferno: rising embers, Lock and bombs: metal sparks, others: magic) before the mark appears | `HUD._lunge()`, `BoardView._boss_orbs()` |

The board needs to know where the skill buttons and the boss avatar are on screen, and those live in the HUD. Game connects the two in `_ready()` with `board.view.fx_origin = $HUD.fx_origin`. That stores the HUD's method as a **Callable** (like passing a bound method in Python), which the board calls whenever it needs an origin point.

## 4. Special tiles

**At rest** (`TileView._draw_glow`, `_draw_special_mark`, `_draw_prism`) every special glows softly under the tile, so they stand out on a busy board:

- **Line tiles:** a glowing capsule along the way it clears (dark rim, light body, a white core that pulses), with two chevrons at each end that keep rippling outwards. The gem stays visible around it.
- **Bombs:** a dark metal ball with a shine and an orange rim. Its fuse sputters (sparks circle the flame), and the whole tile fidgets as if about to go off.
- **Prisms:** a rainbow ring turning one way, a rainbow star spinning the other, and three twinkling sparkles circling it.

**When one is made** (`BoardView.forge_specials`) the tile pops, and a ring, short rays and sparkles burst out in its colour.

**When one goes off:**

| Special | BlastFx draws | Extras (`BoardView._blast_extras`) |
|---|---|---|
| Line | a beam that **sweeps** out from the tile to both edges: glow, white-hot core and a bright head at each end | lightning along the line; sparks and a wobble on each tile as the beam passes it |
| Bomb | a fireball (orange glow, hot white core) and a ring | two shockwaves, rising embers, falling dust, a shake |
| Prism | rainbow rays to every tile it takes | lightning to up to 8 of them, a white ring, sparkles |
| Prism + prism | a full-board flash | a screen flash, rays, six rainbow rings, a big shake |

**Keeping big chains readable:** in one wave only the first 3 specials (`FULL_BLASTS`) get the extras. Later ones get just their beam, fireball or rays and a ring. A clear of more than 16 tiles (`MAX_CLEAR_RINGS`) also skips the ring on each popped tile. Both constants are at the top of the special-effects part of `board_view.gd`.

## 5. Turning it off

- Test Mode **`vfx=0`** turns off the jelly and every new effect: flat, still tiles and no orbs, so bots run faster. `fx=0` still only switches off the reward effects (score numbers, coins).
- In code, the two switches are `Vfx.enabled` and `TileView.jelly_enabled`. Both are `static var`, which means one value shared by every instance, like a class attribute in Python.

## 6. Try it

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=golem auto=script delay=0.6 skills=all spirits=koi:2,dragon,tengu
```

This is a Stone Golem fight on Auto with every skill and three Spirits. It shows skill orbs, the mega-skill when energy fills, Spirits flying to the board, and the Golem's petrify dust.

To try it yourself, play a normal run and watch the tiles land and pop.

Special tiles going off, with 14 scattered on each board:
```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- specials=14 auto=script delay=0.6
```

## 7. Sound effects

### Where the sounds come from

There are no recorded sounds. `tools/audio/make_sfx.py` builds every sound from code with numpy and scipy: sine waves, sawtooth waves, noise, pitch sweeps and filters. It writes them to `assets/audio/*.wav`. Like the art scripts, it means there's nothing to license, and you can change a sound by editing a few numbers:

```bash
python3 tools/audio/make_sfx.py
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . --import
```

Each sound is one Python function. For example, `bomb_blast()` mixes a deep tone falling from 140 to 38 Hz (the thump), a burst of filtered noise (the crack) and low noise that fades slowly (the rumble). `save()` levels every file to the same loudness, so no sound is much louder than the others.

| Sound | When | What it is |
|---|---|---|
| `match` | every wave of a cascade | a bubbly blip, **one note higher each wave** (a pentatonic scale, so a long chain plays a little tune), a bit louder for bigger clears |
| `special_made` | a special tile is made | three rising bell notes |
| `line_blast` / `bomb_blast` / `prism_blast` / `prism_prism` | a special goes off | a laser zap / a boom / a rising rainbow shimmer / a chord, boom and shimmer together |
| `skill_cast`, `skill_hit` | a skill | a whoosh as the orb leaves, a thump and ping when it lands |
| `mega_charge`, `mega_boom` | a mega-skill | rising energy, then a huge boom under a bright chord |
| `boss_intro` | the BOSS FIGHT banner | two low drum hits and a dark brass chord |
| `boss_cast` | the boss acts | a short growl |
| `boss_ice`, `_dust`, `_slime`, `_fire`, `_metal`, `_magic` | the ability lands (with its first orb) | glassy chimes, a thud and gravel, a squelch, a roaring whoosh, a clank, a falling shimmer |
| `shop_buy` | buying anything | two coin clinks and a register bell ("cha-ching") |
| `shop_sell` | selling a Spirit | a rising little cascade of coins |
| `shop_reroll` | Reroll | a card-shuffle flutter and a coin |
| `spirit_merge` | a bought Spirit merges into a stronger one | a bright rising arpeggio with sparkle (after the buy) |
| `spirit_move` | dragging a Spirit to another slot | a soft wooden tap |

### Playing them: the Sfx autoload

`autoload/sfx.gd` is a new autoload, a single object every script can use, like a Python module-level singleton. Any script can call:

```gdscript
Sfx.play(&"bomb_blast")
Sfx.play(&"match", Sfx.cascade_pitch(cascade))   # higher for later waves
```

How it works, in the Godot editor terms:

- **AudioStreamPlayer** is the node that plays a sound (its **Stream** is the WAV file). One player plays one sound at a time, so Sfx makes a **pool of 12** in `_ready()` and uses whichever is free. When all 12 are busy, it cuts off the one that has played longest. This is like a fixed-size thread pool in Python.
- **pitch_scale** plays a sound faster or slower: 2.0 is an octave up. Every play also gets a ±3% random change, so repeated sounds don't sound like a machine.
- **The same sound twice within 45 ms** plays once. A big chain may ask for six line blasts at once, and one is enough. BoardView also plays only one sound per kind of blast in each wave.
- **Limiter:** Sfx puts an `AudioEffectHardLimiter` on the **Master** audio bus. Godot's audio buses are like mixer channels. Open the **Audio** tab at the bottom of the editor to see them. When several sounds stack up, the limiter turns them down smoothly instead of letting them clip and crackle. `volume_db` (−3 dB by default) leaves some room too.

**Shop sounds** are worked out from what changed rather than from which button was pressed. `Game.shop_snapshot()` notes the gold and every Spirit's stars, the action runs, and `Game.play_shop_sound(before)` compares: gold went down means a buy, gold went up means a sell, and an existing Spirit gaining a star means a merge. That way Auto's shopper, which calls RunState directly, sounds exactly like your clicks. Shop sounds play 4 dB quieter than the board's.

Sounds play from game code: BoardController for matches, BoardView for specials, skills and boss abilities, and the HUD for the boss intro and boss cast. They play even when the visual effects are off (`vfx=0`). Test Mode **`sfx=0`** turns the sound off.

Next step for players: a mute or volume button. The game has no settings screen yet. It would set `Sfx.enabled` / `Sfx.volume_db` and save them.
