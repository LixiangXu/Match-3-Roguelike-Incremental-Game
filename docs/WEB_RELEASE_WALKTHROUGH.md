# Web build and guest saves: walkthrough

Goal: the game runs in a browser from GitHub Pages, with no accounts. A
player's profile (progress, settings) stays in their browser ("guest
mode"), and they can export it to a file and import it again, for backups
or to move to another device.

## 1. Where a browser game keeps its save

You asked about cookies. Cookies are the wrong tool here: each one holds at
most about 4 KB, and the browser sends every cookie to the server with every
request. Browsers have proper storage for web apps instead: **IndexedDB**, a
small database per website.

Godot does this for you. In a web build, `user://` is a folder that Godot
keeps inside IndexedDB. The save code didn't change: `SaveFile.write()`
still writes `user://.../save.json`, and Godot copies it into IndexedDB a
moment later. The player sees nothing; it's just there next time.

Two web-only details, in `autoload/save_manager.gd`:

* **A folder of its own.** IndexedDB is per *site*, and GitHub Pages puts
  all your projects on one site (`yourname.github.io`). Godot already files
  `user://` under the project's name: in the browser the save is
  `/userfs/godot/app_userdata/Match-3 Roguelike Incremental/...`. The web
  build adds its own folder too (`user://match3_roguelike_incremental/`),
  so a renamed project or a copy under the same name can't touch these
  saves. (The desktop build keeps `user://save.json`, so existing saves stay
  where they are.)
* **Asking to keep the storage.** Browsers can clear a site's storage when
  the disk is nearly full. `navigator.storage.persist()` asks the browser to
  keep it. It may say no, so Export save is the real backup.

What clears a guest save: the player clearing site data or browsing
history, a private / incognito window (gone when it closes), or a different
browser or device (each has its own storage). The menu says so in a line.

## 2. Export save / Import save

In the hub, press **Esc**: the menu has a **Save** section. It isn't there
during a run, so a floor in progress can't end up mixed with an imported
profile.

| Piece | File | What it does |
|---|---|---|
| Save text | `core/save/save_file.gd` | `to_text(data)`: the save as JSON (what `write()` stores). `parse_text(text)`: checks a file (valid JSON, has `meta`, not from a newer version), upgrades older ones |
| Profile | `autoload/meta_progression.gd` | `export_text()`, `import_text(text)` (returns "" or why not), `describe_save(data)` |
| Files | `ui/menu/save_transfer.gd` | `SaveTransfer`: gets the file to and from the player's computer |
| Menu | `ui/menu/pause_menu.gd` | The Save section, the confirm dialog |

Importing:

1. The file is checked first. A bad file shows a message and nothing
   changes.
2. A dialog shows what the file holds and what it replaces ("77 Skill
   Points · 5 runs · deepest floor 9 · saved 2026-12-18 10:41"). Nothing
   changes until you press **Replace my progress**.
3. The current profile is kept next to the save as
   `save_before_import.json`, just in case.
4. The new profile is saved and loaded: settings apply at once, and the
   menu's sliders move to match.
5. The background expedition starts its trip over from the new profile
   (`ExpeditionManager.profile_replaced()`), and offline rewards count from
   now, so an old file can't pay out hours of idle time.

### How the file gets in and out

**Desktop:** a `FileDialog` (Godot's file chooser node). With
`use_native_dialog = true`, macOS shows its own Save / Open window.

**Web:** a web page can't browse the disk, so the browser does it:

* Export calls `JavaScriptBridge.download_buffer(bytes, name, mime)`, which
  downloads `match3-roguelike-save-2026-12-18.json` like any download.
* Import needs JavaScript. `JavaScriptBridge.eval()` runs a few lines that
  make a hidden `<input type="file">` and click it, so the browser's file
  picker opens. When a file is chosen, the JavaScript reads its text and
  calls a GDScript function that `JavaScriptBridge.create_callback()`
  wrapped for it. Python analogy: passing a Python function into a C
  library as a callback; keep a reference (`_js_callback`) or it gets
  collected.

Browsers only open a file picker right after a click or key press. The
Import button counts, because Godot handles the click in the same moment.

The web menu also hides **Quit game**, because a web page can't close
itself; the player closes the tab.

## 3. The web export preset

`export_presets.cfg` (in the project folder, committed) has a preset named
**Web**. See it in **Project → Export…**. The settings that matter:

| Setting | Value | Why |
|---|---|---|
| Variant → Thread Support | off | Threaded web builds need two special HTTP headers (COOP / COEP) that GitHub Pages can't send. The single-threaded build runs anywhere |
| Export Path | `build/web/index.html` | `build/` is in `.gitignore` |
| Exclude filter | `tests/*, tools/*, docs/*, *.md` | Tests, simulators and docs stay out of the download |
| VRAM compression for desktop | on | The default; mobile (ETC2) isn't needed for pixel art |
| Canvas resize policy | Adaptive | The game fills the browser window |

The game already uses the **Compatibility** renderer (WebGL 2), which the
web build needs.

### Export templates

To export, Godot needs **export templates**: the pre-built engine for each
platform, about 1 GB for all of them, kept outside the project. Install them
once from **Editor → Manage Export Templates… → Download and Install**.
They must match the editor version exactly (4.8.stable).

### Building and trying it

```bash
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . --export-release "Web" build/web/index.html
```

A web build won't run from `file://`; it needs a web server:

```bash
python3 -m http.server 8060 --directory build/web
```

Then open http://localhost:8060.

## 4. Test Mode

| Switch | Example | Effect |
|---|---|---|
| `import` | `import=/Users/me/Downloads/save.json` | Import that file into the test slot when the hub opens |
| `export` | `export=/tmp/out.json` | Write the profile to that file when the hub opens |

`tests/pause_menu_test.tscn` covers the round trip, refused files, the
backup, the offline-time reset and the confirm dialog. The browser-only
parts (download, file picker, IndexedDB) can only be checked in a browser.

### Checked in a browser

The build was tried in a Chromium-based browser served from `localhost`: the
hub and a run work, there are no console errors, the menu shows the
guest-mode line and no Quit button, and a changed setting was in IndexedDB
and still there after reloading the page. To look at the save yourself, open
the browser's developer tools → Application → IndexedDB → `/userfs`.

Symbols such as ▶ and ★: on desktop, Godot borrows them from the system's
fonts, and a web page can't. The game bundles its own symbol font for them
(docs/LOGO_AND_FONTS_WALKTHROUGH.md). The page's tab icon and loading
screen use the game's logo.

## 5. Next steps

1. Install the export templates and build (section 3).
2. Put the project on GitHub and turn on Pages; a GitHub Actions workflow
   can build and publish on every push.
3. Phase 8: the balance pass, an on-screen menu button for phones (there is
   no Esc key), and polish.
