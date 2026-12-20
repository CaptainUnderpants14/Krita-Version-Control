# Version History for Krita

A Krita plugin that keeps earlier versions of your paintings on your own computer. Every time you save a `.kra` file, the plugin records a version. You can browse versions with thumbnails, open any of them as a new painting, name the ones that matter, and delete the ones that don't.

It works like Git's storage, adapted to how Krita saves pixels: a version stores only the parts of the painting that changed, so a long history usually takes less space than one extra copy of the file.

- **Local only.** Nothing is uploaded. Versions live in Krita's own data folder.
- **No extra files next to your artwork.** No `painting_v2_final.kra`, no hidden folders beside your files.
- **No Git or other software needed.** It uses only what ships with Krita.

## Contents

1. [Install](#install)
2. [How to use it](#how-to-use-it)
3. [How it works](#how-it-works)
4. [What it was tested on](#what-it-was-tested-on)
5. [Limits and what has not been tested](#limits-and-what-has-not-been-tested)
6. [Files in this folder](#files-in-this-folder)

## Install

Works with Krita 5.x on macOS and Windows (tested on Krita 5.3.5 on both).

1. In Krita, choose **Tools > Scripts > Import Python Plugin from File…** and pick `VersionHistory.zip`.
2. Say yes when Krita offers to enable it, or enable **Version History** under **Settings > Configure Krita > Python Plugin Manager** (on macOS: **Krita > Preferences**).
3. Restart Krita.
4. Show the panel with **Settings > Dockers > Version History**.

To install by hand instead, copy `versionhistory.desktop` and the `versionhistory` folder into the `pykrita` folder inside Krita's resource folder (**Settings > Manage Resources > Open Resource Folder**).

To remove it, turn it off in the Python Plugin Manager and delete those two items from `pykrita`. To also delete all stored versions, delete the `version-history` folder next to `pykrita`.

## How to use it

Open a painting and look at the **Version History** panel.

| Control | What it does |
|---|---|
| *(saving normally)* | Each **File > Save** of a `.kra` file adds a version, if anything in the painting changed. Saving without changes adds nothing. Exports (PNG, JPEG, a `.kra` copy) add nothing. |
| **Save Version…** | Records the painting as it is right now and lets you name it. It does not save or change your file. |
| **Open** (or double-click) | Opens the selected version as a new, unsaved painting in its own tab. Your current painting is not touched, so layers you added later are still there. |
| **Rename…** | Names a version. Named versions are shown in bold and are never removed by Clean Up. |
| **Delete…** | Deletes the selected versions (hold ⌘ or Ctrl to select several) and frees their disk space right away. |
| **Clean Up…** | Removes older unnamed versions. It always keeps the latest version, every named version, everything from the last 24 hours, one version per day for 30 days, and one per week before that. Nothing is ever removed automatically. |

Each row shows a thumbnail, the date, the file name, and how much that version added to the history (for example `+18 KB`).

The lines under the buttons show the space used:

```
All 57 versions: 46.9 MB
Painting (.kra): 57.7 MB
Combined: 104.6 MB
```

The painting's file and its versions are stored separately, so the painting together with its whole history takes the combined amount. Hover over these lines to see how much the versions of all your paintings take.

## How it works

### A version stores only what changed

A `.kra` file is a ZIP archive. Inside it, every pixel layer is saved as a list of 64×64-pixel **tiles**, each compressed separately. The plugin stores a version as three levels, each found by the SHA-256 hash of its contents:

```
version   ->  list of the files inside the .kra
layer     ->  list of its tiles (position + which stored tile)
tile      ->  the compressed pixels
```

Anything already stored is never stored twice. A brush stroke that touches 20 tiles adds those 20 tiles, a new tile list for that layer, and a few small records. Every older version stays complete, because nothing is ever overwritten.

Krita writes a layer's tiles in an order that can change between saves, so the plugin sorts them by position before storing the list. An unchanged layer therefore always produces the same list, even after closing and reopening the file.

A few parts of the file are handled specially:

- `mergedimage.png` (a flattened copy that changes on nearly every save) is not stored. Krita rebuilds it.
- `preview.png` (Krita's 256-pixel thumbnail, close to 100 KB for a detailed painting) is replaced by a 128-pixel JPEG of a few KB, used for the panel.
- Details that change without the painting changing (editing time, which layer is selected) are ignored when deciding whether a save is a new version.

### Saving is fast because unchanged layers are not even read

The ZIP directory already holds a checksum and size for every entry. The plugin remembers these from the previous save, so on the next save it reads only the entries whose checksum or size changed, plus three small ones. The file is opened only for the moment it takes to read those entries, which matters on Windows, where Krita cannot save over a file another program holds open.

All of this happens on a background thread after Krita has finished saving, so saving never waits for the history.

### Where versions are kept

Everything is in one SQLite database, `version-history/history.db`, in Krita's data folder:

- macOS: `~/Library/Application Support/krita`
- Windows: `%APPDATA%\krita`

Each painting gets a random ID, stored inside the `.kra` file itself, so its history follows it when you rename or move the file. A copy made with Save As shares the original's history.

### Opening and deleting

**Open** rebuilds a complete `.kra` from the stored pieces, checks every piece against its hash, and opens it as a new painting without a file name, so saving it asks for a location and cannot overwrite anything.

**Delete** removes the versions, then every stored piece that no remaining version of any painting uses, and shrinks the database file.

## What it was tested on

It was tested twice with the same kind of painting session: first on macOS, then on Windows. The macOS run comes first; the [Windows run](#on-windows) follows it.

### Environment

| | |
|---|---|
| Krita | 5.3.5 (official macOS build) |
| Python / Qt binding | 3.13.5 / PyQt5 5.15.11 (the ones bundled with Krita) |
| Computer | A Mac (Darwin 27.3) |
| Date | 19 December 2026 |

### The painting session

A script drove the real Krita window through a painting session using Krita's own brush engines, saved after each step with the plugin installed the normal way, and recorded what each version cost. Strokes were kept to amounts a person would paint between saves.

| Parameter | Value |
|---|---|
| Canvas | 4000 × 3000 px, 300 ppi, RGBA 8-bit |
| Layers | 41 in total: 33 paint layers, 5 groups, 1 vector layer, 2 transparency masks |
| Blending modes | normal, multiply, screen, overlay, soft light, colour dodge, burn, addition, darken, lighten, colour |
| Brushes (Krita's default presets) | Pencil-2, Pencil-4 Soft, Charcoal pencil large, Ink-2 Fineliner, Ink-7 Brush Rough, Basic-5 Size Opacity, Airbrush Soft, Marker Details, Bristles-2 Flat Rough, Dry Bristles, Chalk Details, Wet Bristles Rough, Waterpaint Soft Edges, RGBA 03 Rake, Blender Blur, Blender Smear, Eraser Circle, Eraser Soft |
| Kinds of work | Sketching, inking, hatching, flat colours, airbrushed backgrounds, shading and light on blended layers, blending and smearing, erasing, texture, small touch-ups, and layer operations (duplicate, move, add, delete, merge, a Gaussian blur filter) |
| Saves | 58 (56 normal saves, 1 save with no changes, 1 named **Save Version…**) |

### Results

| | |
|---|---|
| Finished painting (`.kra`) | 57.7 MB |
| All 57 versions together | 46.9 MB |
| History file on disk | 54.6 MB |
| Keeping 57 full copies instead | 1,838 MB |
| Typical version | 234 KB (median); 24 were under 100 KB, 35 under 500 KB |
| Largest versions | 8 were over 2 MB, the largest 5.31 MB (soft brushes covering much of the canvas) |
| A touch-up of a few strokes | 12–35 KB with small brushes, up to 144 KB with an airbrush |
| Plugin's work per save | 0.015 s on average, 0.084 s at most (in the background) |
| Krita's own save, for comparison | 0.4–1.65 s |
| Opening an old version | 0.3–0.8 s |
| Panel refresh with 57 versions | 0.003 s |
| Correctness | 5 versions from across the session were reopened and compared with the original pixel for pixel; all were identical, with all layers present |
| Deleting | Deleting the 57 versions shrank the history file from 54.6 MB back to 0.7 MB, about its size before the test |

The size of a version follows how much of the canvas the strokes covered, not how many layers the painting has.

Every save of the session:

| # | What was done | Version added | Painting file |
|---|---|---|---|
| 1 | New file: 36 empty layers | 18 KB | 0.5 MB |
| 2 | Construction lines (pencil) | 553 KB | 1.6 MB |
| 3 | Rough sketch: 20 pencil strokes | 234 KB | 1.9 MB |
| 4 | Rough sketch: 20 more strokes | 434 KB | 2.7 MB |
| 5 | Rough sketch: 8 strokes on the head | 60 KB | 2.7 MB |
| 6 | One short pencil stroke | 12 KB | 2.7 MB |
| 7 | Erase part of the sketch | 30 KB | 2.7 MB |
| 8 | Clean sketch: 25 strokes | 313 KB | 3.2 MB |
| 9 | Charcoal background sketch | 547 KB | 4.2 MB |
| 10 | Ink lines: 15 curves | 706 KB | 5.3 MB |
| 11 | Ink lines: 15 more | 400 KB | 5.6 MB |
| 12 | Ink details: 30 small strokes | 81 KB | 5.8 MB |
| 13 | Hatching | 130 KB | 6.2 MB |
| 14 | One ink stroke | 12 KB | 6.2 MB |
| 15 | Flat colours: skin | 120 KB | 6.3 MB |
| 16 | Flat colours: hair | 45 KB | 6.4 MB |
| 17 | Flat colours: clothes | 318 KB | 7.0 MB |
| 18 | Flat colours: props | 412 KB | 7.9 MB |
| 19 | Sky: airbrush gradient | 3.07 MB | 11.0 MB |
| 20 | Sky: second colour | 5.28 MB | 15.0 MB |
| 21 | Clouds (wet brush) | 1.58 MB | 16.9 MB |
| 22 | Far hills (dry bristles) | 2.42 MB | 21.8 MB |
| 23 | Mid ground (bristles) | 1.28 MB | 24.4 MB |
| 24 | Ground texture (chalk) | 1.00 MB | 25.9 MB |
| 25 | Fog (water brush) | 2.98 MB | 29.6 MB |
| 26 | Shading: multiply layer | 1.12 MB | 31.2 MB |
| 27 | Shading: second pass | 300 KB | 31.6 MB |
| 28 | Light: screen layer | 968 KB | 33.0 MB |
| 29 | Soft light + overlay tint | 5.31 MB | 39.6 MB |
| 30 | Paint on the blend layer | 1.40 MB | 41.7 MB |
| 31 | Blend with the blender brush | 817 KB | 41.9 MB |
| 32 | Smear a small area | 82 KB | 41.9 MB |
| 33 | Glow + rim light | 622 KB | 42.7 MB |
| 34 | Highlights: 12 small strokes | 42 KB | 42.7 MB |
| 35 | Deep shadows | 651 KB | 43.4 MB |
| 36 | Grain texture | 4.08 MB | 48.4 MB |
| 37 | Vignette | 2.72 MB | 51.8 MB |
| 38 | Colour grade layer | 3.16 MB | 55.2 MB |
| 39 | Sparks and dust | 65 KB | 55.3 MB |
| 40 | Touch-up 1: 3 strokes with pencil | 30 KB | 55.3 MB |
| 41 | Touch-up 2: 3 strokes with ink | 21 KB | 55.4 MB |
| 42 | Touch-up 3: 3 strokes with basic | 21 KB | 55.4 MB |
| 43 | Touch-up 4: 3 strokes with airbrush | 144 KB | 55.5 MB |
| 44 | Touch-up 5: 3 strokes with eraser | 16 KB | 55.5 MB |
| 45 | Touch-up 6: 3 strokes with blender | 65 KB | 55.5 MB |
| 46 | Save with no changes | no new version | 55.5 MB |
| 47 | Save Version… (named, no file save) | 33 KB | 55.5 MB |
| 48 | Only layer settings changed | 20 KB | 55.5 MB |
| 49 | Touch-up on 5 layers at once | 153 KB | 55.6 MB |
| 50 | Duplicate a painted layer | 21 KB | 56.7 MB |
| 51 | Move a layer by 37 x 21 px | 16 KB | 56.7 MB |
| 52 | New layer + 10 strokes | 100 KB | 56.8 MB |
| 53 | Delete a layer | 21 KB | 56.8 MB |
| 54 | Blur filter on one full layer | 1.33 MB | 57.5 MB |
| 55 | Merge two shading layers | 1.40 MB | 57.7 MB |
| 56 | Soften an edge with the blur brush | 48 KB | 57.7 MB |
| 57 | Erase and redraw a small part | 35 KB | 57.7 MB |
| 58 | Final touch-up | 18 KB | 57.7 MB |

### On Windows

The same kind of session was then run on a Windows PC, with the plugin installed from `VersionHistory.zip` through **Tools > Scripts > Import Python Plugin from File…** and the panel docked in the right sidebar.

| | |
|---|---|
| Krita | 5.3.5 (official Windows x64 build) |
| Python / Qt binding | 3.13.5 / PyQt5 5.15.11 (the ones bundled with Krita) |
| Computer | A PC with Windows 11 (build 26300) |
| Date | 20 December 2026 |

The session was a little heavier than the macOS one. Strokes were curved, with pressure that swells and tapers like a hand's, and included a drawn figure (head, body, limbs) that was sketched, cleaned up and inked. It also added pixel art, the pixelize brush and the pixelize filter.

| Parameter | Value |
|---|---|
| Canvas | 4000 × 3000 px, 300 ppi, RGBA 8-bit |
| Layers | 43 at the end: 34 paint layers, 5 groups, 1 vector layer, 3 transparency masks |
| Brushes (Krita's default presets) | The 18 used on macOS, plus Pixel Art, Pixel Art Dithering and Blender Pixelize |
| File name | `Session painting é.kra`, with a space and a non-ASCII letter on purpose |
| Saves | 62 (60 normal saves, 1 save with no changes, 1 named **Save Version…**) |

| | |
|---|---|
| Finished painting (`.kra`) | 72.2 MB |
| All 61 versions together | 65.2 MB |
| History file on disk | 76.9 MB (18% larger than its contents) |
| Keeping 61 full copies instead | 2,597 MB |
| Typical version | 131 KB (median); 29 were under 100 KB, 41 under 500 KB |
| Largest versions | 7 were over 2 MB, the largest 10.69 MB (soft brushes covering the whole canvas) |
| A touch-up of a few strokes | 2–17 KB with small brushes, 35–37 KB with an airbrush or blender |
| Plugin's work per save | 0.024 s typically (median), 0.067 s on average, 0.59 s at most (in the background). The slowest were saves that added, deleted, duplicated or merged a layer (0.2–0.6 s). |
| Krita's own save, for comparison | 1.2–5.0 s |
| Opening an old version | 0.3–3.4 s (0.03–0.4 s to rebuild the file, the rest is Krita opening it) |
| Panel refresh with 60 versions | 0.022 s |
| Correctness | 6 versions from across the session were reopened and compared with the original pixel for pixel; all were identical, with all layers present |
| Deleting | Deleting every version shrank the history file from 72.0 MB back to 0.18 MB, its size before the test |

Every save of the Windows session:

| # | What was done | Version added | Painting file |
|---|---|---|---|
| 1 | New file: 34 empty paint layers, groups, masks, a vector layer | 47 KB | 0.6 MB |
| 2 | Construction lines (pencil) | 1.25 MB | 2.6 MB |
| 3 | Rough sketch: 20 pencil strokes | 310 KB | 3.1 MB |
| 4 | Rough sketch: 20 more strokes | 357 KB | 3.5 MB |
| 5 | Rough sketch: 8 strokes on the head | 53 KB | 3.6 MB |
| 6 | One short pencil stroke | 9 KB | 3.6 MB |
| 7 | Erase part of the sketch | 12 KB | 3.6 MB |
| 8 | Clean sketch: 25 strokes | 806 KB | 4.7 MB |
| 9 | Charcoal background sketch | 1.08 MB | 7.0 MB |
| 10 | Ink lines: figure outline + 15 curves | 391 KB | 7.5 MB |
| 11 | Ink lines: 15 more | 295 KB | 7.9 MB |
| 12 | Ink details: 30 small strokes | 49 KB | 7.9 MB |
| 13 | Hatching | 70 KB | 8.1 MB |
| 14 | One ink stroke | 13 KB | 8.1 MB |
| 15 | Flat colours: skin | 72 KB | 8.1 MB |
| 16 | Flat colours: hair | 67 KB | 8.2 MB |
| 17 | Flat colours: clothes | 230 KB | 8.5 MB |
| 18 | Flat colours: props | 422 KB | 9.5 MB |
| 19 | Sky: airbrush gradient | 4.43 MB | 15.9 MB |
| 20 | Sky: second colour | 7.94 MB | 20.9 MB |
| 21 | Clouds (wet brush) | 1.25 MB | 22.8 MB |
| 22 | Far hills (dry bristles) | 2.09 MB | 26.6 MB |
| 23 | Mid ground (bristles) | 1.02 MB | 28.8 MB |
| 24 | Ground texture (chalk) | 1.15 MB | 31.0 MB |
| 25 | Fog (water brush) | 892 KB | 32.1 MB |
| 26 | Shading: multiply layer | 835 KB | 32.9 MB |
| 27 | Shading: second pass | 253 KB | 33.1 MB |
| 28 | Light: screen layer | 1.04 MB | 34.4 MB |
| 29 | Soft light + overlay tint | 10.69 MB | 46.5 MB |
| 30 | Paint on the blend layer | 1.35 MB | 48.3 MB |
| 31 | Blend with the blender brush | 895 KB | 48.6 MB |
| 32 | Smear a small area | 81 KB | 48.6 MB |
| 33 | Glow + rim light | 539 KB | 49.2 MB |
| 34 | Highlights: 12 small strokes | 45 KB | 49.3 MB |
| 35 | Deep shadows | 492 KB | 50.1 MB |
| 36 | Grain texture | 10.15 MB | 60.3 MB |
| 37 | Vignette | 5.98 MB | 66.3 MB |
| 38 | Colour grade layer | 6.09 MB | 73.2 MB |
| 39 | Sparks and dust | 36 KB | 73.3 MB |
| 40 | Pixel art: two sprites (pixel brush) | 118 KB | 73.3 MB |
| 41 | Pixel art: dithered shading | 74 KB | 73.3 MB |
| 42 | Pixelize brush over painted area | 294 KB | 73.1 MB |
| 43 | Pixelize filter on part of a layer | 99 KB | 72.7 MB |
| 44 | Touch-up 1: 3 strokes with pencil | 15 KB | 72.8 MB |
| 45 | Touch-up 2: 3 strokes with ink | 13 KB | 72.8 MB |
| 46 | Touch-up 3: 3 strokes with basic | 17 KB | 72.8 MB |
| 47 | Touch-up 4: 3 strokes with airbrush | 37 KB | 72.8 MB |
| 48 | Touch-up 5: 3 strokes with eraser | 2 KB | 72.8 MB |
| 49 | Touch-up 6: 3 strokes with blender | 35 KB | 72.8 MB |
| 50 | Save with no changes | no new version | 72.8 MB |
| 51 | Save Version… (named, no file save) | 8 KB | 72.8 MB |
| 52 | Only layer settings changed | 40 KB | 72.7 MB |
| 53 | Touch-up on 5 layers at once | 42 KB | 72.7 MB |
| 54 | Duplicate a painted layer | 35 KB | 73.0 MB |
| 55 | Move a layer by 37 x 21 px | 35 KB | 73.0 MB |
| 56 | New layer + 10 strokes | 131 KB | 73.1 MB |
| 57 | Delete a layer | 41 KB | 71.6 MB |
| 58 | Blur filter on one full layer | 1.05 MB | 72.2 MB |
| 59 | Merge two shading layers | 290 KB | 72.3 MB |
| 60 | Soften an edge with the blur brush | 36 KB | 72.2 MB |
| 61 | Erase and redraw a small part | 26 KB | 72.2 MB |
| 62 | Final touch-up | 12 KB | 72.2 MB |

After the session, these were checked in the same Krita window:

| Check | Result |
|---|---|
| The panel's buttons, clicked by hand | **Save Version…** on an unchanged painting named the latest version (shown in bold) without adding one. **Rename…** renamed a version. **Open** opened a version in a new unsaved tab and left the painting alone. **Delete…** asked first, then removed one version (61 → 60). **Clean Up…** answered that there was nothing to clean up, as every version was from the last 24 hours. |
| Strokes drawn with the mouse, then Ctrl+S | Two saves added two versions. A third Ctrl+S with nothing changed added none. |
| Export to PNG, and export of a `.kra` copy | No version added. |
| Clean Up with old versions | The versions' dates were set back in the database to spread them over 80 days. Clean Up then removed 27 of 61, kept both named versions and the latest, and the latest still opened with all 43 layers. |
| Save As to a new file | The copy kept the same history, and its save was added to it. |
| Renaming and moving the file | The file was renamed, moved to another folder and opened with a different spelling of its path (forward slashes, different letter case). All 35 versions were listed, and the next save joined the same history. |
| Five saves in a row from a script, with no pause | All five saves succeeded and no error was shown, so the plugin never kept the file from Krita. One version was recorded, holding the final state: a script keeps the plugin from running until it stops, so the plugin only saw the last save. |
| Save, then quit at once | The version was recorded while Krita closed, and it restored to a valid file afterwards. |

### What the test changed in the plugin

The first run of the macOS session showed three things, which were then fixed and measured again in a second run (the numbers above):

| | First run | After |
|---|---|---|
| A touch-up of a few strokes | about 100 KB, most of it Krita's preview image | 12–35 KB (small thumbnail instead) |
| All 57 versions | 49.8 MB | 46.9 MB |
| History file on disk | 77.7 MB (36% larger than its contents) | 54.6 MB (16% larger; 16 KB database pages) |

Earlier, on a synthetic 130 MB painting, reading only what changed cut the plugin's work for a small edit from about 0.2–0.4 s to about 0.02 s, and removed a temporary full copy of the file on every save.

### Automated tests

- **27 unit tests** of the storage (`tests/test_store.py`), which pass on macOS and on Windows (Python 3.14.5): exact restore of every version, reordered tiles, renamed files, damaged or half-written files, deletion and freeing space, two programs writing at once, Windows path spelling, and upgrading a history made by the first release.
- **26 end-to-end checks** run inside Krita 5.3.5's own script runner on macOS: save, save without changes, small edit, named version, restore of three versions pixel for pixel (with groups, a vector layer and a mask), rename and reopen, the panel, and deletion.
- **Old and new versions of the plugin** were run in turn on the same history and both restored every version identically.

## Limits and what has not been tested

- **It is not a backup.** The history is on the same disk as your paintings. If the disk fails, or Krita's data folder is deleted, the history is gone.
- **Deleting a painting's file does not delete its versions.** The panel only shows the history of an open painting, so delete a painting's versions before deleting its file.
- **The history stays on one computer.** Sending someone a `.kra` does not send its versions.
- **Nearly all test strokes were generated by a script** through Krita's brush engines: straight segments with varying pressure on macOS, curved strokes with tapering pressure on Windows, where a few more were drawn with the mouse. A hand with a tablet will produce different sizes, though the pattern (size follows the area painted) held on both.
- **Not tested:** animation, 16-bit and CMYK paintings, file layers and other content stored outside the `.kra`, canvases much larger than 4000 × 3000, Linux, and Krita 6.
- **Whole-canvas changes are as large as the painting.** Resizing, rotating, or adjusting every layer changes every tile, so that version stores nearly everything again.

## Files in this folder

| | |
|---|---|
| `VersionHistory.zip` | The plugin, ready to import into Krita |
| `versionhistory.desktop` | Tells Krita about the plugin |
| `versionhistory/store.py` | The storage: versions, tiles, restore, deletion. Does not depend on Krita. |
| `versionhistory/controller.py` | Connects Krita to the storage: reacts to saves, runs the background thread |
| `versionhistory/docker.py` | The panel |
| `tests/test_store.py` | Unit tests. Run with `python3 -m unittest discover tests` |

Licence: GPL-3.0-or-later.
