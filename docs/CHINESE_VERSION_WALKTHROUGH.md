# The Chinese version (三消肉鸽): walkthrough

Goal: the same game in Simplified Chinese, at its own address
(`…/Match-3-Roguelike-Incremental-Game/CN/`), with a Chinese logo and
loading screen. The English game stays exactly as it was.

The short version: English stays the source text everywhere in the code.
One table, `locale/zh_CN.json`, maps English to Chinese. Godot looks up
every text it shows in that table before drawing it. A second web export
preset, "Web CN", builds the game with that table turned on.

## 1. How Godot translates text

Every Control (Label, Button, RichTextLabel, tooltips, window titles) has
**Auto Translate** on by default. You can see it in the Inspector under
*Localization → Auto Translate Mode*. Before drawing `text`, the control
asks the **TranslationServer** (an engine singleton) for the translated
string. With no translations loaded, the server returns the English text
unchanged, which is why the English game was unaffected all along.

Python analogy: every widget wraps its text in `gettext._()`. The
TranslationServer is the installed catalog.

Godot's usual catalogs (`.po` or CSV files) only know whole strings. Our
code builds a lot of text with `%`, though:

```gdscript
label.text = "Moves: %d" % moves          # "Moves: 12"
```

A plain catalog can't know "Moves: 12". So the game has its own
Translation class.

## 2. PatternTranslation: gettext plus regexes

`core/i18n/pattern_translation.gd` (`class_name PatternTranslation`)
**extends Translation** and overrides one method, `_get_message()`. That
is the method the TranslationServer calls. Python analogy: subclassing
`gettext.NullTranslations` and overriding `gettext()`.

How it finds the Chinese for a text:

1. **An exact match.** `"Paused"` → `"已暂停"`, a dict lookup.
2. **A format key.** Any key containing `%d %s %f %.1f %+d %02d %%` or
   `{name}` is compiled into a regular expression. `"Moves: %d"` becomes
   `^Moves: (-?\d+)$`. When `"Moves: 12"` matches, `12` goes into the
   Chinese `"步数：%d"`. A `%s` value is translated in turn, so
   `"%s (%s)"` turns `"Kitsune (Uncommon)"` into `九尾狐（罕见）`.
   Keys with the longest fixed text are tried first.
3. **Reordering.** Chinese word order differs. In the Chinese text,
   `{1} {2}` fill placeholders by position, and `{value}` fills them by
   name. That also lets a translation drop an English plural `%s`.
4. **Splitting.** Text that doesn't match as a whole is split by line,
   around `[bbcode]` tags, and around separators such as `"  ·  "` or
   `"  →  "`. The separator wins only if every piece really translates.
   Edge spaces are kept. Symbols in front (`✓ ★ 🔒`) are kept. English
   punctuation at the end becomes full-width (`：` `。` `！`). A list like
   `"Freeze, Lock"` becomes `冻结、锁定`.
5. **Misses.** Whatever is still English is remembered in `misses`
   (`Lang.misses()`), which is how the gaps were found (section 5).

Results are cached, because a label asks again every time it redraws.

## 3. The Lang autoload

`autoload/lang.gd` is registered in *Project Settings → Globals →
Autoload*, right after `Fonts`. At start-up it decides the language:

* **`OS.has_feature("cn")`**: true in a build from the "Web CN" preset
  (section 4).
* **`lang=zh`** after `--` on the command line, for testing on the
  desktop.

For Chinese, `use("zh")` does four things:

1. Reads the JSON table.
2. Builds a PatternTranslation from it.
3. Adds it to the TranslationServer and sets the locale to `zh_CN`.
4. Adds the Chinese font as a fallback of the default font.

Text the game draws itself with `draw_string()` doesn't pass through a
Control, so it calls `Lang.text(...)` directly. That covers the big
"slam" words in `scenes/effects/vfx.gd` and the node letters in the
upgrade tree.

## 4. The Chinese font

The web build has no system fonts, and Godot's built-in font has no
Chinese. The Chinese glyphs come from **Noto Sans SC** (SIL Open Font
License, which allows shipping it). The full font is 8 MB, too big for a
web download, so `tools/i18n/subset_cjk.py` keeps only the characters the
table and scripts use. The result is about 1000 characters and 245 KB, in
`assets/fonts/cjk_subset.otf`.

The full font lives in `tools/i18n/source_fonts/`. A `.gdignore` file
there tells Godot not to import it. The licence is shipped as
`assets/fonts/OFL-NotoSansSC.txt`.

**After adding translations, run the subset tool again**, or new
characters show as boxes:

```bash
python3 tools/i18n/subset_cjk.py
```

`tests/test_fonts.gd` fails if any character in the table or the scripts
can't be drawn.

## 5. The table, and finding what's missing

`locale/zh_CN.json` is a flat `{"English": "中文"}` object, about 1400
entries. Glossary choices kept throughout:

| English | Chinese |
|---|---|
| Spirit | 灵兽 |
| Divine Weapon | 神器 |
| cascade | 连锁 |
| boss | 首领 |
| run | 局 |
| Skill Points | 技能点 |
| Strike / Bomb | 锤击 / 炸弹 |
| mega-skill | 大招 |
| the six tiles | 红宝石 琥珀 黄晶 祖母绿 蓝宝石 紫水晶 |

To find gaps, a temporary crawler scene ran the game in Chinese:

1. It opened every hub tab, every upgrade node, the Daily Omen, the seed
   box, the menu and the avatar maker.
2. It called every description function: upgrades at every level, every
   Spirit star and story, every weapon tier, boss abilities and
   achievements.
3. It let Auto play a run at 4× speed.
4. It listed every shown text that still had English words.

Each round's list was translated and added, until nothing was left.

To add or fix a translation, edit the JSON directly. Keep the
placeholders, since `tests/test_lang.gd` checks that each entry keeps its
`%d` / `%s` count. Then run the subset tool.

## 6. Logo and loading screen

`tools/art/make_logo.py` also draws `assets/logo/logo_cn.png` / `.svg`
and `splash_cn.png`. They use the same pixel icon, with 三消肉鸽 beside it
in the same gold. The glyphs are drawn from Noto Sans SC at 26 pixels,
thresholded to the pixel grid, then outlined and shadowed like the English
letters.

## 7. One project, two builds: feature tags

Godot lets a project setting have a per-feature value. You write the key
with `.feature` appended. In `project.godot`:

```ini
config/name="Match-3 Roguelike Incremental"
config/name.cn="三消肉鸽"
boot_splash/image="res://assets/logo/splash.png"
boot_splash/image.cn="res://assets/logo/splash_cn.png"
```

In the editor: *Project Settings*, pick the setting, then use the
**+ (Add override)** button next to it and choose a feature. Python
analogy: a config file with an environment-specific section that wins when
that environment is active.

`export_presets.cfg` now has two Web presets:

| Preset | Custom features | Builds to |
|---|---|---|
| Web | (none) | `build/web/` |
| Web CN | `cn` | `build/web_cn/` |

You'll find them in *Project → Export*, in the **Features** tab under
"Custom". Both presets include `locale/*.json` in the build: JSON isn't a
Godot resource, so it needs the *Resources → Filters to export
non-resource files* setting. Because of `config/name.cn`, the Chinese
build's page title is 三消肉鸽 and its loading screen is the Chinese one.

Building both:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . --export-release "Web" build/web/index.html
```

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . --export-release "Web CN" build/web_cn/index.html
```

To publish, copy `build/web_cn/` into the Pages repository's `CN/`
folder, next to the English files.

**Saves:** Godot files `user://` under the project's name, and the name
differs per build. So `/CN` keeps its own browser save, apart from the
English one. To move a profile between them, use *Menu → Export save* in
one and *Import save* in the other.

## 8. Test Mode

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 lang=zh
```

`lang=zh` works with every other option (`save=`, `unlock=`, …). It's
listed in `docs/TESTING.md`, along with `tests/test_lang.gd`.
