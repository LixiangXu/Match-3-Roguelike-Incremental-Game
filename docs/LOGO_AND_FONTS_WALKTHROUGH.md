# Logo and symbol font: walkthrough

## 1. The logo

![logo](../assets/logo/logo.png)

Pixel art, like the hero and the tiles: three gems lined up for a match (a
red round gem, a gold diamond, a blue hexagon) in front of a sword, with
sparkles, on a rounded purple tile. The gems say match-3; the sword says
roguelike.

| File | Size | Used for |
|---|---|---|
| `assets/logo/icon.png` | 1024×1024 | the app icon (desktop exports), the web page's tab icon and phone home-screen icon |
| `assets/logo/icon.svg` | any | the same, sharp at any size: stores, a website |
| `assets/logo/logo.png` / `.svg` | 1824×432 | the icon with "MATCH-3 / ROGUELIKE": a web page header, a README, store art |
| `assets/logo/splash.png` | 900×1600 | the loading screen (desktop and web) |

Every file comes from `tools/art/make_logo.py`. Change the colours or shapes
there and run it again:

```bash
python3 tools/art/make_logo.py
```

The script draws into a 32×32 grid of colours (Python lists), then writes
each grid pixel as a 32×32 square (PNG) or a `<rect>` (SVG). Pixel art made
of squares stays crisp when it's scaled. The preview sheet I checked showed
it at 16, 32, 64 and 128 pixels, and the gems and sword still read at tab
size.

### Where Godot uses it (Project Settings)

| Setting (Project → Project Settings → Application) | Value |
|---|---|
| Config → Icon | `res://assets/logo/icon.png` |
| Boot Splash → Image | `res://assets/logo/splash.png` |
| Boot Splash → Bg Color | the logo's dark purple |
| Boot Splash → Use Filter | off, so the pixels stay sharp |

The web export (Project → Export → Web, "Export Icon" on) turns the icon
into `index.icon.png` (the tab icon) and `index.apple-touch-icon.png` (an
iPhone home-screen icon), and the splash into the loading screen behind the
progress bar. Desktop exports (macOS, Windows) use Config → Icon for the
app icon. Windows can also take a `.ico` file and macOS an `.icns` file;
both can be made from `icon.png` if you export for them later.

`build/.gdignore` (an empty file) tells Godot not to import the files in
`build/`, so it doesn't make `.import` files for the exported web pictures.

## 2. The symbol font

**The problem:** Godot's built-in font has letters, digits and common
punctuation, but not symbols such as ▶ ★ ✓ ⚔ 🔒. On desktop, Godot quietly
borrows them from the operating system's fonts. A web page can't, so they
showed as boxes.

**The fix:** `assets/fonts/m3_symbols.ttf`, a tiny font (3 KB) with just the
21 symbols the game uses:

▶ ■ ▬ ▲ ▼ ● ○ ◢ ★ ☆ ✦ ✓ ✕ ⚡ ⚔ ← → ↺ ↻ ↶ 🔒

`tools/art/make_symbol_font.py` draws each one from polygons (a star is
points alternating between two radii, a circle is 40 short lines) and
fontTools writes the TrueType file. Every glyph is ours, so there's nothing
to download and no licence to follow.

```bash
pip install fonttools          # once
python3 tools/art/make_symbol_font.py
```

### Fallback fonts

`autoload/fonts.gd` (the `Fonts` autoload, first in the list so it runs
before any text is drawn) adds the symbol font to the built-in font's
**fallbacks**. A Font's `fallbacks` is a list of fonts it asks, in order,
for any character it doesn't have. Python analogy:
`collections.ChainMap(builtin_font, symbol_font)`, where a lookup that
misses in the first goes to the next. Letters still come from the
built-in font; only the missing symbols come from ours.

### Adding a symbol

`tests/test_fonts.gd` reads every script and scene and checks each
character can be drawn **without** system fonts. If you type a new symbol
into the game's text, the test names it and the file it's in. Then:

1. Add an entry to `GLYPHS` in `tools/art/make_symbol_font.py`: the
   character's code and a list of outlines (lists of `(x, y)` points on a
   1000-unit square, y up; `MID` is the middle of a capital letter). Use
   `hole(...)` for an outline that cuts a hole.
2. Run the script, then the test.

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . -s res://tests/test_fonts.gd
```

## 3. Checking it in the web build

Export the web build (docs/WEB_RELEASE_WALKTHROUGH.md), then serve it. The
loading screen shows the logo, the browser tab shows the icon, and in a run
the Auto button reads "▶ Auto" and the spirits' stars show.
