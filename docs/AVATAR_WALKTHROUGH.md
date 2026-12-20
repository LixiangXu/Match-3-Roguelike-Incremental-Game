# Player avatar: walkthrough

A new player's first screen is **Make your hero**: a name, then either
the **Classic wizard** (the original picture) or a hero built from parts
and colours. Tap your avatar in the hub any time to change it. The avatar
and name show in the hub and next to the energy bar in runs.

| Choice | Options |
|---|---|
| Outfit | Robe, Armour, Tunic |
| Headwear | Wizard hat, Helmet, Hood, Crown, Hair |
| Face | Plain, Beard, Glasses |
| Holding | Staff, Sword, Bow, Orb, None |
| Colours | Outfit (8), Skin (6), Hair (6), Accent (6) |
| Background | None, Circle, Square, Diamond, in 6 colours |

**Random** rolls everything. Picking any part switches from Classic to
custom.

## 1. The files

| File | What it is |
|---|---|
| `core/meta/avatar.gd` | `Avatar`: the choices, the part grids, drawing, saving |
| `ui/components/avatar_maker.gd` | `AvatarMaker`: the window |
| `core/meta/meta_state.gd` | `avatar` field, saved as `"avatar"` |
| `autoload/meta_progression.gd` | `set_avatar()`: save it, redraw the hub |
| `scenes/hub/hub.gd` | first launch, tap to edit, the hero's name |
| `ui/hud/hud.gd` | the avatar and name in runs |
| `tests/test_avatar.gd` | tests |

## 2. Pixel art from text

The original hero was drawn as a 16×16 grid of letters
(`tools/art/make_avatar_svgs.py`). The avatar works the same way, at
runtime. Each part is 16 strings of 16 characters, one character per
pixel:

```gdscript
"helmet": [
	"................",
	".......aa.......",   # a = accent (the plume)
	"......aAa.......",
	".....oooooo.....",   # o = outline
	"....oMmmmmmo....",   # m/M = metal, light/dark
	...
```

A letter is a colour **role**, not a colour: `p` outfit, `P` outfit light,
`d` outfit dark, `s` skin, `h` hair, `a` accent, `m` metal, `w` wood,
`b` beard, `.` see-through. `_palette()` turns the player's choices into
role → colour. Light and dark shades come from `Color.lightened()` and
`darkened()`, so one choice colours a whole outfit.

`image()` makes an `Image` (Python analogy: a PIL image) and draws the
layers in order (outfit, head, face, headwear, held item), later ones on
top. A background makes the image 20×20, with the shape drawn first
(a circle is just "distance from the centre ≤ radius" per pixel).

`texture()` wraps the image in an `ImageTexture` (what a TextureRect
shows) and keeps it until a choice changes. The TextureRects use
`texture_filter = NEAREST`: when Godot scales 16 pixels up to 96, each
pixel stays a sharp square instead of a blur.

The choices are **saved by name** ("crimson", "hood"), not as colours or
numbers, so a palette or a grid can be redrawn later without breaking
anyone's save.

## 3. Saving, export and import

`MetaState.avatar` goes into the profile like the settings and presets:
`"avatar": {"name": "Rowan", "style": "custom", "outfit": "tunic", …}`.
Export save / Import save in the Esc menu carry the whole profile, so the
avatar comes along with no extra code.

- **A brand-new profile** has `chosen = false`, so the hub opens the
  maker first.
- **A save from before avatars** that has runs keeps the wizard and isn't
  asked.
- **Unknown values** in a save (a removed outfit, say) keep the defaults.

## 4. The window

`AvatarMaker extends CanvasLayer` at layer 95: above the tutorial (90),
below the pause menu (100). It edits a **copy** of your avatar:

- **Done** calls `MetaProgression.set_avatar(copy)`. That saves the
  profile and emits `meta_changed`, so the hub redraws.
- **Cancel** just frees the window. It isn't offered on a new player's
  first launch.

Each part's row is an HFlowContainer of toggle buttons; colour buttons
hold a ColorRect swatch. Every button state (normal, hover, pressed) gets
the same padding, so the gold "picked" border doesn't squeeze the text.

The base screen is 900 wide (Project Settings → Display → Window), so the
window measures the screen and fits inside it. The choices scroll; Cancel
and Done stay in view below them.

**Tap to edit:** the hub's `HeroAvatar` is a TextureRect. TextureRects
ignore the mouse by default, so the hub sets `mouse_filter = STOP` and
listens to its `gui_input` signal for a left click.

## 5. Test Mode

| Switch | Does |
|---|---|
| (none) | `keep`: Test Mode never asks, so other recipes aren't interrupted |
| `avatar=ask` | the maker opens as for a new player |
| `avatar=random` | a random avatar |
| `avatar=classic` | the wizard |

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 avatar=ask
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_avatar.gd
```

## 6. Adding a part

Add an entry to `OUTFITS`, `HEADWEAR`, `FACES` or `ITEMS`: 16 strings of
16 characters using the letters above. The maker shows it automatically,
and `test_avatar.gd` checks its size and letters (`Avatar.grid_problems()`).
