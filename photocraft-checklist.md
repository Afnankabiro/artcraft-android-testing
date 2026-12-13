# PhotoCraft checklist

Use this with the [Tester handbook](tester-handbook.md) — it explains how to edit
this file, how to download CI builds from GitHub, how to send your finished checklist
back to us, and lists the checklists for our other apps (see
[Checklists in this folder](tester-handbook.md#checklists-in-this-folder)). This file
only covers **PhotoCraft**: opening photos and graphics files, painting, layers,
selections, adjustments and filters, type and shapes, camera RAW photos, exporting
and printing, and the phone-specific bits around them (touch, pen, mouse, real
keyboard, turning the phone, and so on).

Fill in the test record below first, then work through the checklist in a Markdown
editor — tick a box by changing `[ ]` to `[x]` (handbook:
[“Editing the checklist”](tester-handbook.md#editing-the-checklist)). If anything
goes wrong, write what happened beside that line — no separate report is needed.

## Your test record — fill this in first

| | |
|---|---|
| Your name | |
| Date | |
| CI build tested (the name or date we gave you) | |
| PhotoCraft version shown in About (if shown) | |
| Device (model + Android version) | |
| Installed fresh, or over the previous version? | |
| Quick check, Full check, or Extra checks? | |
| Anything else about how you tested (pen, mouse, real keyboard, keyboard app — only if relevant) | |
| **Ready to release?** Yes / No | |

**Files to have ready** (made-up test files only — see the handbook):

Most of these are already in the **`samples/` folder in this repo** — copy that folder to your test device (see [`samples/README.md`](samples/README.md) for what each file is and where it came from):

- **Photos:** `samples/photo-great-wave.jpg`, `samples/photo-sunrise.jpg`, `samples/portrait-pearl-earring.jpg`, the transparent `samples/transparent.png`, plus `samples/photo.webp` and `samples/photo.tiff`.
- **Layered files from other programs:** `samples/layered-2layers.psd`, `samples/layered-adjustment-mask.psd`, `samples/layered-clipping-mask.psd`, `samples/layered-text.psd`, and `samples/layered.ora`. (These are small test documents built to exercise layers/masks/text — they look simple on purpose.)
- **A very large photo:** `samples/large-photo.jpg` (8,000 pixels wide). If you also have your own large layered file (around 20 MB), use that for the section 21 checks too.
- **Camera RAW:** `samples/raw/leica-m8-sample.dng` (one DNG). A `.cr2` from your own camera is a useful extra if you have one.
- **Several photos at once:** `samples/multi/photo-a.jpg`, `photo-b.jpg`, and `photo-c.jpg`, plus `samples/drawing.svg` for the vector checks.
- **Damaged copies** for section 21 are ready-made in `samples/corrupt/` — copy one to your device before using it, and never rely on the repo copy as your only one.
- A font file you are allowed to use for testing, for the type checks (no font sample is bundled).

## Not in PhotoCraft — please don't report these as broken

PhotoCraft is still being built, and some Photoshop features are simply not there yet.
Mark them **“Not in this version”**. They are only a problem if they worked in the last
version you tested, or if tapping where they should be crashes the app.

- Face-slimming / face Liquify tools.
- Third-party plugins (not expected in builds yet — opening the plugins menu must not crash the app).
- Opening AVIF or JPEG XL files (a clear message that it can't open them is fine; opening them silently as a blank or wrong picture is not).
- Saving back to Affinity formats (`.afphoto` and friends open read-only in this version).

Also, rendered results can differ a little from Photoshop on some real-world layered
files. Note it if you see it, but it only stops a release if layers, text, or masks are
**lost**, the saved file **won't open again** — in PhotoCraft **or in another app** — or
the app **closes or freezes**.

---

## Quick check — about 20 minutes, every new version

- [ ] 1. Install the new version over the old one. Open PhotoCraft. It opens without closing straight away, usable, with the Home screen or your last workspace — and the canvas shows your picture, not a blank grey screen.
- [ ] 2. Create a new document, then open your test photo. The photo is actually visible on the canvas (not grey/blank with only layers listed).
- [ ] 3. Pick the Brush tool. Paint a stroke with finger, pen, or mouse. It appears under your hand and follows without glitching or tearing. Change the brush size slider — the next stroke really is that size, not always 1 pixel.
- [ ] 4. Press Undo once: the stroke (only the stroke) disappears. Redo brings it back.
- [ ] 5. Add a new layer, paint on it, then hide it with the eye icon (picture returns to before), show it again, and drag it below the photo layer in the Layers panel.
- [ ] 6. Make a rectangular or lasso selection, fill it with a bright color. Only the selected area changes.
- [ ] 7. Add a Brightness/Contrast adjustment layer. Move a slider — the preview updates live. Turn the layer off — the picture returns to before.
- [ ] 8. Pick the Type tool, tap the canvas: a text cursor appears and the on-screen keyboard opens. Type a word, select it all, and delete it with Backspace. Tap the word again later and edit it — you can change the existing text, not only start a new text layer.
- [ ] 9. Use the Crop tool: drag an edge handle, commit the crop, then Undo it back.
- [ ] 10. Save the project (one file-choosing screen, right name/place). Close and reopen it: layers, text, and adjustment are all still there.
- [ ] 11. Quick Export as PNG: one file screen, then open the exported file in your gallery or another viewer — it is not empty and looks like your picture.
- [ ] 12. Turn the phone sideways and back, and pinch-zoom while sliding the canvas — both work at once without stiffness or jumps, and nothing important is cut off.
- [ ] 13. Paint more without saving, wait past the autosave time you set, then close PhotoCraft completely (handbook: Force stop). Reopen it: your unsaved work is offered back for recovery.
- [ ] 14. Try to open the empty/damaged copies. PhotoCraft shows a clear message and stays open, with your current picture untouched.

If any of these fail, that's a serious problem — see the handbook and tell us straight away.

---

## Full check

### 1. Opening PhotoCraft

- [ ] First ever opening on a phone is usable: buttons and tool icons are big enough to tap, panels are not squeezed off the screen, and the canvas gets a sensible share of the screen. (Text and buttons starting very small — a full computer layout shrunk to a phone — is a problem to report.)
- [ ] The Home screen (if it shows — it can be turned off in preferences) shows recent files as thumbnails, and opening from there works. Turning “Auto Show Home Screen” on/off changes what you see on next launch as described.
- [ ] Installing a new version over the old keeps your settings, recent files, brush presets, and export presets.
- [ ] On Android 11 (if you have a device on it): installing the new CI build over the previous version completes without errors, and PhotoCraft opens afterwards. If you don't have an Android 11 device, write “Not tested”.
- [ ] On slower/smaller-memory devices (for example a 4 GB RAM phone, if you have one): PhotoCraft launches and stays open instead of closing immediately after tapping its icon; opening your test photo doesn't close it either.
- [ ] Airplane mode: PhotoCraft still opens, opens files, edits, and saves locally. Smart selections, filters, and RAW developing must also work offline.
- [ ] Closing and reopening returns you to a usable state. Note which document comes back.

### 2. New, open, save, and close documents

- [ ] **New document:** the new-file dialog's choices work — custom size, preset paper/photo sizes, resolution, color mode (RGB, CMYK, grayscale) and bit depth (8/16/32-bit, as offered), transparent or white background, and an artboard document if offered. The created document matches what you picked (check Image Size afterwards, below).
- [ ] **Open a photo:** the picture appears on the canvas at a sensible zoom (fit-to-screen), correct colors and orientation (including photos taken sideways, which should turn the right way up).
- [ ] **Recently saved works reopen:** save a project and an exported image, close PhotoCraft completely, reopen it, and open both again from Recent and from Files. Saved works/images must load every time — not just in the session they were saved in.
- [ ] **Save:** a brand-new document shows **one** file-choosing screen; the file lands exactly where and with the name you chose and reopens correctly. Saving an opened file overwrites the same file in place — no file screen interrupting you, no second copy elsewhere.
- [ ] **Save As:** the copy gets a new name/place/format, later saves go to the copy, and the original file is untouched. **Save a Copy** (if offered) makes a copy without switching your working document to it.
- [ ] **Image Size / Canvas Size on an existing document:** change the size after creating/opening — Image Size resizes picture content (with resampling on/off behaving as described), Canvas Size adds or cuts canvas space around the content, anchored where you chose. The result matches the numbers you entered.
- [ ] **Recent files** lists what you opened, in order; tapping reopens after a restart; a deleted/moved file fails politely. Clearing the recent list works and doesn't delete the real files.
- [ ] Open two documents at once. Switch between them, edit both, save both — neither steals the other's file or undo history.
- [ ] Closing a document **with unsaved changes** (File → Close, phone Back button, window ✕ in a desktop-style window) always asks about saving first; “Cancel” keeps editing. Closing a **saved** document asks nothing.
- [ ] If the file you opened was deleted by another app while PhotoCraft had it open, saving fails clearly (or offers Save As) — never a silent success.

### 3. Choosing a file (the Android file screen)

Every one of these must bring you back to a working, correctly drawn canvas — choosing a
file, including cancelling, must never close or freeze the app.

- [ ] **Browse buttons must actually open the file screen:** in File → Open, Save, Save As, Export, Place/Insert Picture, Add Font, brushes/patterns/actions import, and folder-choosing buttons, tapping must bring up the Android file screen every time. If tapping does nothing at all, or the screen flashes and cancels by itself without you pressing Cancel, that is a problem — write beside this line which button it was, and try once more to check whether it happens every time.
- [ ] **Open:** works from phone storage, SD card (if you have one), and a cloud folder (if shown). **Several files at once:** every file you picked opens or is placed — none silently goes missing, and none is opened twice.
- [ ] **Save / Save As / Export / Quick Export:** the screen starts with a sensible suggested name (and, where shown, starts in the last folder you used). Names with spaces, accents (for example `Résumé photo.jpg`), capital letters, very long names, and brackets save correctly. Choosing a taken name asks before replacing it.
- [ ] Renaming a save to a name **without** an ending, or with a different one (exporting `photo.png` while the suggested name was `photo.jpg`): the file that appears has the right ending and contents. There is never a useless empty file left at the first place you chose, and never a second surprise file screen for one save.
- [ ] **Cancel** in every kind of file screen: you return to the document exactly as it was. No blank replacement document, no waiting spinner forever.
- [ ] Turn the phone, or go to the home screen and come back, **while a file screen is open**. Coming back still finishes the job you started.
- [ ] **If no folders/files show, or a permission message appears:** PhotoCraft must lead you to the Android permission screen, or **Settings → Apps → PhotoCraft → Permissions** must offer the storage/file choice there. A permission warning that keeps showing even after you granted access in Android settings — while imports still fail — is a problem. An unexplained empty file screen with no permission anywhere to allow is also a problem.
- [ ] **Folders:** choosing a folder (for fonts, presets, batch processing, or exporting) works, and cancelling is harmless.

### 4. Opening files from other apps

PhotoCraft should offer itself for picture and graphics files: photos (`.jpg`, `.png`, `.webp`, `.heic`, `.tif`, …), layered files (`.psd`, `.psb`, `.tif`, `.ora`, `.kra`, `.pdn`, `.xcf`), camera RAW files (`.dng`, `.cr2`, …), and more (section 5).

- [ ] In your gallery or Files app, choose **Open with → PhotoCraft** for a photo, a `.psd`, and a camera RAW file (if you have one of each). They open correctly, including names with spaces/accents and names ending in capital letters.
- [ ] Share one photo, and then **several photos at once**, to PhotoCraft from gallery, chat, or email. All of them open or are placed — not only the first.
- [ ] Send a file to PhotoCraft **while it is already running in the background, without touching it**: the file opens on its own. (It must not sit hidden until you tap the screen.) Receiving a file while you have unsaved work open must not throw that work away.
- [ ] **Drag and drop** (split screen, from Files, Gallery, or a browser): dropping one picture places it as a new layer/document; dropping **several at once** places/opens every one of them, also after restarting the app. Dropping onto the Home screen places the pictures as layers. If a drop only ever keeps the first file, write that beside this line.
- [ ] Opening a file this way and then saving it back to its original place works (section 2) — including after restarting the app (the file must still be reachable, not lost with the share).

### 5. File types: open, change something, save, reopen

For each row: open the file, make a small visible change (paint a dot, or move a slider), save/export in the same type, then reopen it in PhotoCraft **and** in another app. The change should survive, the file must never be empty, and — for layered types — layers/masks/text must still be there. One row failing on fancy details is worth reporting; an empty, damaged, or won't-open file is a serious problem.

| File type | Open | Change, save, reopen elsewhere |
|---|---|---|
| **PhotoCraft project (`.pcraft`)** | Layers, masks, text, adjustments intact | Round trip keeps everything editable |
| **Photoshop (`.psd` / `.psb`)** | Layers, groups, masks, text, adjustments, styles present and correct-looking | **Must also open in another app** (Photopea, Photoshop, or a viewer with one if you have it) — a `.psd` that only PhotoCraft itself can open is a serious problem |
| **Layered TIFF** | Layers readable | Saving keeps layers where the format supports them; opened by other apps |
| **JPEG** | Photo correct, orientation right | Export quality/scale respected; reopened file looks right in gallery/other app |
| **PNG** | Transparency (see-through areas) shown correctly | Alpha preserved on export; 16-bit PNG keeps its depth where offered |
| **WebP** | Opens, transparency correct | Lossy and lossless export both open elsewhere |
| **Flat types (`.gif`, `.bmp`, `.tga`, `.ico`, `.qoi`, `.pnm`)** | Each opens as a picture | Exporting to at least GIF and BMP gives usable files elsewhere |
| **OpenRaster (`.ora`), Krita (`.kra`), Paint.NET (`.pdn`), GIMP (`.xcf`)** | Opens with layers/groups/masks as far as your sample file has them | `.ora` saved here reopens with layers; read-only types (`.pdn`, `.kra`, `.xcf`) open without losing layer contents |
| **SVG** | Opens as shape layers / places cleanly | Zoomed way in, shapes stay sharp |
| **Camera RAW (`.dng`, `.cr2`)** | See section 13 | Developed export keeps your settings |
| **HEIC photo** | Opens as a picture (if this version offers it) | Exported copy opens in gallery/other app |
| **OpenEXR (`.exr`), Radiance HDR (`.hdr`), FITS** | Opens without a crash or blank canvas (Extra — only if you have samples) | Exported HDR opens elsewhere if you can check |
| **Affinity (`.afphoto` and friends)** | Opens read-only with a clear note of anything it couldn't carry over (effects/adjustments may be listed as unsupported) | Saving back to Affinity is not offered — PhotoCraft must say so clearly, never corrupt the original |

- [ ] A layered file made by someone else (Photoshop, Photopea, Krita, GIMP) opens with its pictures, masks, and text — report anything that vanishes or turns blank.
- [ ] **Same-name safety:** open `photo.cr2` (or `photo.png`), then export/save a copy called `photo.xmp`, `photo.jpg`, or `photo.png` in the same folder. The original file on disk must be unchanged until you actually save it, and the exported file must contain the export. The two must never overwrite each other by mistake.
- [ ] Transparency on export: a picture with see-through areas exported to JPEG (no transparency in JPEG) shows a sensible background in the preview and the file — not black, errors, or a checkerboard baked in sideways.
- [ ] A higher-depth document (16-bit) exported to JPEG/WebP shows the expected “reduced to 8-bit” style warning where offered, and the exported picture still looks right — never washed out or inverted.

### 6. Canvas, view, and finding your way around

- [ ] The canvas actually **displays** the picture/document (not a grey/blank canvas while the Layers panel shows your layers). Try this with a new document and with an imported photo — and note your device model in the test record, especially on devices where the canvas might render blank.
- [ ] Zoom: fit-to-screen, actual pixels (100%), and larger (200%+) all render correctly — the picture stays sharp/correct, no permanently blank or grey tiles at high zoom.
- [ ] **Pinch zoom and pan together:** pinch-zoom while sliding with your fingers at the same time works fluidly — you can zoom and move the view in one motion, not only one gesture at a time. Zoom centers where your fingers are.
- [ ] Hand tool (and temporary hand by holding Space, where offered) pans the canvas without painting or selecting anything. Scrollbars: dragging the canvas scrollbar thumbs with a finger works.
- [ ] Rotate View tilts the canvas (two-finger rotate, or the tool/setting if offered); resetting the view puts it straight again. Rotating the **device** afterward does not lose your place, zoom, or canvas rotation.
- [ ] Rulers, guides (drag a new guide out of a ruler), grid, and snapping toggle and behave as labeled. Zooming right in shows clean pixels, not a blurry stretched smear that never sharpens.
- [ ] **Panels scroll by touch:** the left tool strip/panel, Layers panel, adjustments list, brushes list, and every popup menu scroll smoothly with one finger — scrolling must not require hovering exactly on a scrollbar, and taps inside a panel must still hit the right row. Resizing panel dividers with a finger works.

### 7. Painting and brushes

- [ ] **Brush size really changes:** set the brush to a small size and to a large size (slider, and `[` / `]` keys on a real keyboard where offered) — strokes are visibly those sizes, measured against the ruler. A brush stuck at 1 pixel no matter the setting is a problem.
- [ ] Brush, Pencil, and Mixer Brush each paint as described: soft brush edges are soft, pencil is hard, mixer blends existing colors instead of just laying new ones. **Eraser** removes pixels to transparency on a normal layer; **Background Eraser** / **Magic Eraser** behave as labeled on your transparent test picture.
- [ ] The brush cursor (circle/preview) follows mouse/stylus/finger position and shows the true brush size. With a mouse, the cursor doesn't freeze, lag behind, or vanish mid-stroke.
- [ ] Painting fast with a big brush on the large test file does not glitch, tear, flicker, or leave trails/lagging smears on the canvas (take a short video if it does, and put it in your zip).
- [ ] Brush settings change strokes visibly: opacity/flow lower = fainter stroke; smoothing on = steadier line; wet edges/build-up if you try them make a visible difference. Undo removes exactly one stroke.
- [ ] Retouch tools on the test photo: Spot Healing and Clone Stamp can hide a small spot (clone source follows the cursor; Alt/Option-click setting the source works with mouse/pen where applicable); Healing Brush and Patch behave sensibly; Red Eye (if offered) reduces a red pupil in a test picture without painting the whole face.
- [ ] **History Brush** restores one earlier state onto part of the picture (paint back a removed detail), and History panel steps can be clicked to jump back/forward. Undo history survives switching tools, but a fresh Undo after closing/reopening is not expected.

### 8. Layers, masks, and layer styles

- [ ] **Basics:** add, delete, duplicate (Ctrl+J / menu), rename, hide/show (eye), lock, and reorder layers by dragging in the Layers panel with finger and mouse. Deleting layers asks or undoes cleanly; nothing deletes the last background layer by accident.
- [ ] **Opacity, fill, and blend modes:** opacity and fill sliders fade a layer visibly; changing blend mode (try Multiply and Screen on a bright layer over the photo) changes the composite live. Both survive save/reopen (`.pcraft`/`.psd`).
- [ ] **Groups and clipping:** group layers into a folder group, collapse/expand it, set group opacity; create a clipping mask so an adjustment/color layer only affects the layer below it.
- [ ] **Masks:** add a layer mask (white = show, black = hide) to a photo layer; paint on the mask with black to hide part of the photo and white to bring it back; invert the mask (Ctrl+I where offered) swaps hidden/shown. An adjustment layer with a mask only affects the unmasked area. Removing a mask asks/undoes cleanly. Masks survive save/reopen.
- [ ] **Fill layers:** solid color, gradient, and pattern fill layers fill as labeled and stay editable (double-clicking the fill reopens its settings).
- [ ] **Layer styles:** add a Drop Shadow and a Stroke to a text or shape layer — both render live on the canvas and after saving/reopening (including in `.psd`). Copy the style to another layer (Copy/Paste Layer Style); toggle all effects off/on with the eye — the layer returns to plain.
- [ ] **Smart Objects** (if offered by this version): placing a picture as a Smart Object lets you double-click back into its contents, edit, return, and the main document updates.
- [ ] **Merge/flatten/rasterize** do what the menu promises, warn where they destroy layers, and undo restores the layered state. Link two layers and move them together; align/distribute multiple selected layers (top/center edges line up as labeled).
- [ ] **Layer via Copy / Cut** (selection → new layer) and **Paste Into** (pasted picture fills a selection and is masked by it) work on your test photo.

### 9. Selections and paths

- [ ] Marquee (rectangle/ellipse), Lasso, Polygonal Lasso, and Magic Wand each select the area you indicate by touch, pen, and mouse — the marching-ants outline matches your gesture. Shift adds to, Alt/Ctrl subtracts from a selection where those modifiers are offered.
- [ ] Quick Selection / Object Selection / **Select Subject** on the portrait or test photo: a sensible subject outline is created (a few stray areas is acceptable to note, but a completely blank or whole-canvas selection is a problem). This works in airplane mode, offline.
- [ ] **Select and Mask:** refining a selection's edge (radius/feather/output preview) visibly improves hair/edge accuracy in the preview, and “New Layer with Mask” (or the chosen output) produces the expected masked layer.
- [ ] Selection tweaks: feather, expand, contract, smooth, grow/shrink (where offered), inverse, deselect, and reselect all do what the menu says; the selection survives tool switches until you deselect.
- [ ] Turn a selection into a layer mask (section 8), a shape, and a **work path** (**Make Work Path** from the selection/path panel): the path appears in the Paths panel, can be stroked (paint along it) or filled, and survives save/reopen. (Extra: if VectorCraft is installed, copying that path there produces a usable vector shape — otherwise write “Not tested”.)

### 10. Adjustments, color, and filters

- [ ] **Adjustment layers stay live:** add Levels — dragging input sliders changes the picture and the histogram preview together; turn the eye off and the original pixels are the picture again. Stack a second adjustment (for example Vibrance or Hue/Saturation) — both apply, reorder by dragging in the panel, and neither damages the photo layer underneath after saving/reopening.
- [ ] Spot-check several adjustments actually change the image visibly: Curves (drag a control point with finger/mouse; per-channel curve if offered edits only that channel's cast), Black & White, Channel Mixer, Gradient Map, Photo Filter, Selective Color, Color Lookup (`.cube` file if you have one to import), Shadows/Highlights, and Auto Tone/Contrast/Color.
- [ ] Applying an adjustment **directly to pixels** (not an adjustment layer) warns/undoes sensibly and bakes the change into that layer only.
- [ ] **Filters preview live before applying:** open a blur (Gaussian) and a sharpen filter — sliders update the canvas preview inside your selection; Cancel leaves the picture untouched, Apply affects only the selected/feathered area, not the whole canvas. Try one distortion (Twirl/Wave) and one stylize (Oil Paint) on the test photo the same way.
- [ ] Filters on a Smart Object (if offered) stay editable: reopen the filter dialog from the layer and change its settings.
- [ ] (Extra) **Actions:** record a tiny action (for example “add Brightness adjustment”), stop recording, play it on a copy of the test photo — the same steps happen. A saved `.atn` action file you import (if you have one) plays without hanging.

### 11. Text, shapes, and vector paths

- [ ] **Type tool by touch:** selecting the Horizontal Type tool and tapping/dragging on the canvas creates a text cursor and brings up the on-screen keyboard. (A highlighted Type tool button that does literally nothing on tap is a serious problem — say so beside this line.)
- [ ] Type, then **delete with Backspace** using both the on-screen and a real keyboard — text deletes normally in the type tool. Select all text in the box (Ctrl+A on a real keyboard; long-press select on touch) and delete/replace it.
- [ ] **Editing existing text:** tap back into a word you already typed and change letters; double-click selects the word. You can edit and erase your first text instead of having to cover it with a new text layer.
- [ ] Point text vs paragraph text (dragged box): paragraph text wraps inside its box and grows the box as labeled. Character/Paragraph controls work: font, size, bold/weight if the font has it, tracking (letter spacing), leading (line spacing), alignment, color (color picker and eyedropper/loupe sampling a color from the canvas if offered).
- [ ] Type layers take layer styles (section 8) and round-trip through `.psd` as editable text (reopen and retype).
- [ ] **Shapes:** rectangle, ellipse, triangle/star/polygon, and line tools create shape layers with the fill/stroke colors you pick; changing fill/stroke afterwards updates the shape; dashed stroke settings show. Zooming right in, shape edges stay crisp (they are vectors, not pixels).
- [ ] **Pen tools:** click/tap to place anchor points making a path, drag a point to bend its handles into a curve, convert a smooth point to a corner point. Paths show in the Paths panel, can be stroked with the brush and filled, and saved paths reopen in `.psd`/`.pcraft`.
- [ ] Combine shapes (unite/subtract/intersect) if offered: the combined outline matches the operation you picked, and it undoes in one step.

### 12. Transform, crop, and document size

- [ ] **Free Transform:** scale (corner drag, Shift keeps proportions where offered), rotate by dragging outside the corners, and commit/cancel (Enter/✓ commits, Esc cancels) all behave. Exact 90°/180° rotations and flips from the menu are exact — a photo rotated 90° is sideways-correct, not skewed.
- [ ] Skew/distort/perspective handles (where offered) visibly slant the layer as dragged, with a live preview; Transform Again repeats the last transform on another layer.
- [ ] **Crop tool:** drag edges/corners and the crop handles; straighten angle tilts the crop frame (and the picture straightens on commit); committing crops away the outside, Undo brings it all back. Perspective Crop (if offered) on a photo of a sign/poster straightens it sensibly.
- [ ] **Image Size / Canvas Size** (see also section 2): after changing size, proportions and content are as labeled; turning resampling off keeps actual pixels 1:1.

### 13. Camera RAW photos (developing)

Skip this section (write “Not tested”) if you have no `.dng`/`.cr2` test file.

- [ ] Opening a RAW file shows the developed picture on the canvas — not black, blank, grey, or a tiny embedded thumbnail stretched blurry. Large RAW files open without freezing the app (note the time beside this line if it takes more than a few seconds).
- [ ] Developing sliders preview live: white balance (temperature/tint) warms/cools the picture, Exposure brightens/darkens, Highlights/Shadows/Whites/Blacks recover or crush detail as labeled. Dragging by touch and by mouse both work.
- [ ] Zoom to 100% (actual pixels) on a detailed area: sharpness/noise looks like a real RAW render, not smeared or posterized; panning at 100% is smooth.
- [ ] Export the developed picture to JPEG/PNG (section 16): the exported file looks like your developed preview, at the size/quality you chose.
- [ ] Reopen the RAW file afterwards: developing settings are where you left them (or a fresh start, as the app describes), and the **original RAW file on disk is unchanged** until you deliberately save developing settings/sidecar — and then only the settings accompany it, never the RAW data overwritten.
- [ ] A RAW file from a camera/maker PhotoCraft doesn't support (if you can try one) shows a clear message, no crash, no blank canvas left behind.

### 14. Fingers, pen, mouse, touchpad, and a real keyboard

Skip any part you don't have the hardware for, and write “Not tested”.

**Fingers**

- [ ] Taps land on the visible tool/button exactly where you tap — in full screen **and** in a small/windowed mode; needing to tap slightly below an item is a problem (note which mode).
- [ ] One-finger drag on the canvas with a painting tool paints; with the Hand/Move tool it pans/moves as labeled. Two-finger pan/pinch/rotate (section 6) never paints stray dots or strokes.
- [ ] **Long-press:** holding still on the canvas with a brush tool cancels the pending dab and opens the brush/context menu; a quick tap still paints a dot. Long-pressing text selects it (section 11), without painting over it.

**Pen (stylus), if you have one**

- [ ] Pen tip draws/places exactly like a finger for painting, erasing, and selecting; hovering (if your pen/device shows a hover cursor) shows the brush outline before touchdown.
- [ ] **Stylus mode / touch-to-move** (if this version offers the setting): with it on, touching the canvas with a **finger** only moves/pans the canvas and leaves no dots, while the pen draws normally; lifting the pen after a stroke leaves no stray dots behind. With it off, finger painting works as in Quick check.
- [ ] (Extra) **Pen pressure:** with a pressure-sensitive pen (for example Samsung S Pen), a light stroke is thinner/fainter than a firm one, and tilt/rotation-affected brushes respond if your device/pen supports them. If strokes are always the same width, write beside this line that there is no pressure response, with your device model and pen — that absence is a known tracking item in some builds, so we need it recorded, not guessed.

**Mouse and touchpad, if you have them**

- [ ] Mouse works **everywhere**, wired or Bluetooth, phone or tablet: pointer moves *and clicks register* — click a menu item (Save), a tool icon, a layer row, and a brush option with the mouse only; every click must do what a finger tap does. A pointer that moves and scrolls but whose clicks do nothing in menus/dialogs is a serious problem.
- [ ] After a click-drag (for example dragging a layer), the **next click still registers**. Hover shows the correct pointer/brush outline over canvas, text, and links.
- [ ] **Right-click opens PhotoCraft's context menu** (brush/layer/canvas menus as appropriate) — it must never act like a left-click. Check on Samsung phones (especially Android 16 / One UI 8), in DeX, and in normal mode; holding the left button (long-press) with a mouse opens the same menu where supported. Right-drag with a painting tool must not paint a stroke.
- [ ] Mouse wheel: one notch = one step, no coasting after the wheel stops, no double-step. Touchpad two-finger scroll is smooth in canvas **and** in panels/menus, coasts gently, stops on touch; touchpad tap-to-click clicks without a hard press; pinch zooms.

**Real keyboard, if you have one**

- [ ] Typing, Backspace and Delete (including deleting selected text/layers as labeled), arrows, Home/End, and Page Up/Page Down all work — including Backspace on a **Bluetooth** keyboard, in both the type tool and the canvas.
- [ ] **Single-letter tool shortcuts switch tools:** **V** Move, **T** Type, **B** Brush, **M** Marquee, **L** Lasso, **I** Eyedropper, **G** Gradient, **E** Eraser, **H** Hand, **Z** Zoom (letters as shown on your tool tooltips). Each press selects that tool — tool shortcuts doing nothing while Ctrl shortcuts work is a problem to report beside this line.
- [ ] Everyday shortcuts each fire once: **Ctrl+Z / Ctrl+Shift+Z or Ctrl+Y** (undo/redo), **Ctrl+S** save, **Ctrl+O** open, **Ctrl+P** print, **Ctrl+J** duplicate layer, **Ctrl+Shift+N** new layer, **Ctrl+A** select all (canvas), **Ctrl+D** deselect, **Space+drag** temporary Hand pan, **Alt+click** set clone source where labeled, **arrow keys** nudge the active layer/selection by a small step.
- [ ] Pressing and releasing Ctrl, Shift, Alt, or Fn does not leave them stuck for the next key; the on-screen keyboard does not steal keys meant for the tools.
- [ ] **Another language on a real keyboard:** first turn that language on for physical/Bluetooth keyboards in Android settings (where this is differs by phone — look under keyboard/input settings, or the connected Bluetooth keyboard's settings). Switch to that layout and type into a text layer: characters come out in the chosen language (for example Arabic or Farsi), not Latin. The on-screen keyboard working is not enough — the real keyboard must match.
- [ ] The on-screen Shift/Ctrl/Alt and Undo/Redo/Cut/Copy/Paste/Find/Delete/Space buttons (if enabled in settings): Shift/Ctrl/Alt stay visibly pressed until used; action buttons flash briefly and **never stay lit up**; they stay pinned and reachable after turning the phone or resizing the window, and never cover the tabs or search box.

### 15. Copying and pasting

- [ ] Copy pixels/a photo from another app (gallery, browser, chat) and paste into PhotoCraft: it lands as a new layer/document at a sensible size — not a broken placeholder, not “cannot paste here”.
- [ ] **Keyboard clipboard panel:** copy a picture or text using the on-screen keyboard's clipboard (for example Gboard's clipboard panel), then paste into PhotoCraft (canvas or type tool): it pastes normally. WordCraft-style “clipboard empty” claims while the panel clearly holds a copied item are a problem.
- [ ] Pasting a picture from the Android clipboard when a **system clipboard overlay/panel** offers thumbnails: tapping the picture thumbnail inserts the picture at the cursor/on a new layer. A message saying the current app cannot paste images here is a problem.
- [ ] **Copy Merged** (all visible layers flattened to the clipboard) then **Paste in Place**: the pasted layer sits exactly over the original at the same size/position. Plain Copy/Paste of a selection pastes centered/from the clipboard as labeled.
- [ ] Copy in PhotoCraft and paste into another app (email, notes, another editor): the picture/text arrives usable where that app accepts pictures/text.
- [ ] Shortcuts, menus, and on-screen buttons copy/cut/paste identically, exactly once — pasting never duplicates the pasted content.

### 16. Exporting and printing

- [ ] **Export As:** format (JPEG/PNG/etc.), quality, scale percentage, and transparency choices update the live preview and estimated file size as you change them; the exported file opens elsewhere at that size/quality with the previewed look. Exporting a higher-depth (16-bit) document to JPEG/WebP warns about reducing to 8-bit where offered, and still looks correct.
- [ ] **Quick Export** (to PNG, where offered): one action, **one** file screen, and the file appears where you chose — not empty, not left only in a hidden staging folder you can't find in Files/Gallery. Opening it in your gallery or another viewer works, including after restarting the app.
- [ ] **Export presets:** save your export settings as a named preset, change settings, load the preset back (settings return), use it after restarting the app (preset still there and applies), and delete it. A preset loader that loses saved presets on restart is a problem.
- [ ] **Save a Copy** vs Save As: Save a Copy writes the chosen format/place without switching your working document's file or format; afterwards, plain Save still saves your working document.
- [ ] Transparency export check: export the transparent test picture to PNG/WebP (transparency kept, seen in another app) and to JPEG (transparency handled as previewed in section 5).
- [ ] **Print:** File → Print must do something real in this version — either it opens the **Android print screen** (choose printer or “Save as PDF”, paper, copies; Cancel returns you safely to your document untouched), or it offers **Print to PDF** through one file screen producing a good PDF (opens elsewhere, page looks like the canvas at print size). A Print button that does nothing, errors without explanation, or prints a blank page is a problem; write beside this line which route your version offers.
- [ ] Print settings made in PhotoCraft (copies, color/grayscale where offered, print size/position if offered) are honoured as far as the print screen allows; with no printer available the failure is reported in-app and your document is untouched.

### 17. Fonts, brushes, patterns, and other add-ons

- [ ] **File → Add Font File… / Add Font Folder…** (if this version offers them): pick a testing font (multi-select if offered) — it appears in the type tool's font list and in newly typed text, and is **still there after closing and reopening the app**. A folder with fonts in a subfolder works too; a broken/fake font file in the same folder is ignored without freezing the app.
- [ ] Fonts already on your phone (system fonts, and fonts in the phone's **Fonts** folder in internal storage, with file access allowed) appear in the type font list. A document whose font is missing shows a clear missing-font note and readable substitute text — never blank or box-only text where the words should be.
- [ ] **Brush presets:** switch among built-in presets (size/opacity/spacing differ visibly), tweak settings, save as your own preset, restart the app — your preset is still listed and loads its settings. **Define Brush from Selection** (if offered) creates a usable brush from a selected patch.
- [ ] **Patterns:** built-in patterns tile in the Pattern Stamp/overlay; **Define Pattern** from a selection adds your pattern; importing a `.pat` file (if you have one) adds its patterns without a crash.
- [ ] (Extra) **Actions and look-up files:** importing an `.atn` action or a `.cube` color-lookup (if you have sample files) adds it to the lists and it applies (section 10); a broken import file is refused politely.
- [ ] (Extra) **Plugins menu** (if shown): opening it does not crash or freeze the app. Third-party plugins themselves are not expected in current builds (“Not in this version” is fine).

### 18. Settings that should stay changed

For each one: change it, close PhotoCraft completely, reopen it, and check. The
**Quick check** doesn't cover these — they are Full check items.

- [ ] Theme: light/dark/studio choices apply immediately (toolbars, dialogs, panels — the canvas picture itself does not change) and survive restart.
- [ ] **Interface size / UI scale:** the new size applies everywhere after restarting, dialogs included, and you can still always reach the setting to change it back. On a first phone launch the size PhotoCraft picks leaves the app usable (section 1).
- [ ] App language: choosing another language actually changes the menus/dialogs, still in that language after reopening — a saved setting that doesn't apply is a problem. (Right-to-left languages mirror correctly where offered.)
- [ ] **Topbar buttons settings** (**Preferences → Workspace** in current versions): the settings page is there, enabling/disabling Shift/Ctrl/Alt and action buttons works, buttons appear/disappear accordingly, and the choice survives restarting. A missing settings page, or settings that silently do nothing, is a problem.
- [ ] **Brush and tool settings persist:** last-used brush size/opacity/preset, foreground/background colors, active tool, and canvas cursor visibility/size are still as you left them after restarting — not reset to factory defaults. (Cursor here means the on-canvas brush cursor.)
- [ ] Home screen auto-show on/off (section 1), recent-files list, workspace/panel layout (and Reset Workspace if offered), rulers/guides visibility defaults.
- [ ] Export presets (section 16), custom brushes/patterns/fonts added (section 17), shortcuts you customized if the app offers remapping.
- [ ] Also confirm after installing a new version over the old: settings above, recent files, presets, and your templates/documents are all still there.

### 19. AutoSave and crash recovery

PhotoCraft periodically autosaves open work and keeps crash-recovery copies. Both are
tested here — autosave writing to the real file, and recovery copies after a sudden close.

- [ ] **AutoSave on:** set the autosave interval to the shortest offered for this test (Preferences/File Handling), paint several strokes and move a slider, then wait *longer than that interval* without saving. The work is being kept (recovery copy and/or the real file updated in place, as the setting describes) — with no file screen interrupting you and no duplicate copies appearing.
- [ ] **Background save:** with AutoSave on, make changes to a file you opened from storage, then switch away to another app (or press Home) for a minute and come back: your changes are kept, and opening that file in Files/another viewer shows the saved changes without needing an explicit Save first, where autosave-to-file is on.
- [ ] **Recovery after a sudden close:** make real edits (paint strokes + an adjustment layer) in a **brand-new** document never saved, and in an **edited existing** file; wait past the autosave interval; then close PhotoCraft completely (handbook: Force stop — swiping it away may not be enough) and reopen it. With “Recover on launch” on, your unsaved work is offered back — or list it under File → Recover/recent recovery entries as this version describes. **Both** documents must be recoverable.
- [ ] **Restore one:** it opens with strokes, layers, and adjustment as before the kill. The original file on disk is unchanged by the restore itself. Save As then works normally.
- [ ] **Continue without restoring:** recovery copies remain available next launch. **Discard** asks for confirmation and the copy is gone for good after restart.
- [ ] Saving a document clears its recovery copy (give autosave a cycle); closing without saving also clears it; a clean quit clears copies of saved documents. With **two** dirty documents open and a force-stop, recovery offers **both**, each with its own content.
- [ ] The most recent seconds of work may legitimately lag behind the last autosave tick. Losing *everything* since you opened the document is a problem.

### 20. Turning the phone, split screen, and coming back later

- [ ] **Turn the phone sideways and back** — while painting with a selection active, while a dialog (Curves, Layer Style, Export As) is open, and mid-stroke is not required: your place, zoom, selection, panel layout, and dialog stay intact and fully on screen.
- [ ] Dialogs also fit a phone upright: Type/Character panel, Layer Style, Select and Mask, Export As, Options/Preferences — every button including OK/Cancel is reachable by tapping or scrolling; no dialog is wider than the screen.
- [ ] Leave PhotoCraft open, use other apps for several minutes (ideally filling memory with a camera/browser), lock/unlock, and come back: same document, unsaved edits intact, tool and zoom as left. Returning must not dump you on a blank/grey canvas.
- [ ] **Split screen** with Files/Gallery/browser beside PhotoCraft: resizing works live, drag-and-drop works (section 4), and leaving split screen restores the full layout with nothing stranded off-edge.
- [ ] **Small or desktop-style window** (Samsung DeX, Chromebook/Google Book if you have one, resizable window): shrink and stretch. Menus/toolbars are not cut off at the edges (a known failure on laptop-style Android screens — note your device in the test record), panels stay usable, and the app does not exit immediately when the window changes size right after launching. Computer-window decorations that don't belong on Android and the desktop-only file-browser button should not appear; title-bar space is reserved correctly.
- [ ] Closing a desktop-style window with unsaved changes shows the save question — the ✕ never just throws work away.
- [ ] Foldables (or smallest window you can fake): fold/unfold or resize mid-edit keeps document, caret/tool state, and view.
- [ ] **Phone Back button, in order:** keyboard open → closes only the keyboard; dialog/menu open → closes only that; document dirty → save prompt; clean start screen → leaves the app as designed, consistently.
- [ ] Set Android's text/display size to the **largest**: PhotoCraft stays usable — tools, panels, and dialogs remain reachable and tappable, and you can still complete a save/export.

### 21. Performance, stability, and problem files

- [ ] **Startup:** opening PhotoCraft from scratch takes about as long as the previous version (write the time beside this line if we ask you to compare), launches instead of closing immediately on tap, and doesn't sit on a loading screen forever. Note your device model and RAM class in the test record if your device is on the small side.
- [ ] Idle: leave PhotoCraft open on a document for a minute untouched — it should not keep the phone hot or busy in the background (background jobs must idle, not spin).
- [ ] **Big files:** the large-photo sample (`samples/large-photo.jpg`, 8,000 pixels wide) — and a large layered file of your own (about 20 MB) if you have one — opens in reasonable time with no “not responding” dialog; painting, zooming to 100%, and one large-radius blur complete without multi-second freezes, blank tiles that never repaint, or the canvas turning grey. Cancelling a long filter returns control promptly. (Note: `large-photo.jpg` was enlarged from a smaller picture to make a big file, so it is expected to look soft when zoomed right in — judge speed and crashes on it, not sharpness.)
- [ ] Brush performance on the large canvas (section 7) and pinch/pan fluidity (section 6) hold up after several minutes of editing, not only in the first minute.
- [ ] **Problem files** — each must show a clear message, keep your current document untouched, and leave the app working:
  - an empty file named `.jpg` or `.png`;
  - a cut-short photo or layered file (only the first part of the file present);
  - a text file renamed to end in `.png`;
  - a `.psd` copy with its contents damaged so other apps also refuse it;
  - a file that is really a zip archive with a `.jpg` name;
  - the large test file renamed with a wrong ending and sent through “Open with”.
- [ ] Repeated open → edit → save → close cycles (five times with the test photo), and repeated trips through the file screens: no slowing down, no broken canvas on return, no “window already in use” failures.
- [ ] Nothing in this checklist should ever produce Android's **“PhotoCraft isn't responding”** message. If it does, that's an automatic serious problem — take a screenshot or short video and include it in your zip (see handbook, “Sending your checklist back”).

---

## Extra checks — when you have time, or when that part changed

### Color depth, profiles, and printing color

- [ ] Convert the test document between RGB, grayscale, and CMYK (and 8-bit ↔ 16-bit where offered): tools keep working afterward, colors convert sensibly, and exporting warns where depth/color will be reduced.
- [ ] Assign/Convert to Profile with a test file that has an embedded color profile (if you have one): conversion intent choices apply, soft-proofing (**Ctrl+Y** where offered) previews colors that can't print, and the gamut warning highlights them — none of this crashes on a phone-sized dialog.
- [ ] HDR/EXR test file (if you have one): opens with a viewable tone mapping, exports without turning black/white, and zooming doesn't corrupt it.

### Batch work and recording

- [ ] **Actions:** record a three-step action (open copy → resize → add watermark text layer if you can), play it on the other test photos — each gets the same steps. Playing an action that asks for a file/color stops gracefully at that step instead of hanging.
- [ ] **Image Processor / batch convert** (if offered): point it at your folder of test photos with “resize + convert to JPEG” — every photo is processed into the output folder with the new size/format, numbered/named predictably, and a bad file in the batch is reported without stopping the rest.

### Accessibility and keyboard-only use

- [ ] Turn on TalkBack (Settings → Accessibility) and try to: open a document, pick Brush and a common adjustment from menus, and save — listening to what is announced. Tool icons and panel rows should be named; note anywhere you get stuck, and compare with the previous version if you can.
- [ ] Keyboard-only: Tab/Shift+Tab move through dialogs and panels, Escape closes them, focus is visible, and you can complete the Export As dialog without touching the screen.

### About screen, icon, and update message

- [ ] **About** (Help → About or equivalent) shows the “unofficial community port” note and a working project link, and the version numbers match your test record.
- [ ] The app icon and name (“PhotoCraft”) look right in the app drawer and recent-apps screen — no blank icon, and never another Craft app's picture (in particular, not Photoshop's).
- [ ] If a newer release exists and you are online, at most **one** unobtrusive update message appears after opening the app; dismissing or snoozing it ("remind me in 3 days") stops it nagging during that test session, tapping it opens the releases page, and offline it stays silent.
- [ ] In **Settings → Apps → PhotoCraft → Permissions**, the app asks only for things it clearly needs (files/storage, and internet for the update message). If anything new appears compared with the last version, ask us what it is for before you mark “Ready to release: Yes”.

---

## Things that have broken before — always give these a quick try

These have all reached users in earlier releases. They are covered in the sections
above, but re-check them even on a rushed Quick-check run:

- PhotoCraft **closed immediately on tap** (load screen never finished), especially on smaller-memory phones — and works that were saved **refused to open again** on Android 14 after a restart, including recent files.
- Importing a picture **crashed the app**, while a storage-permission warning kept showing even after access was granted in Android settings.
- Saved or Quick Exported pictures came out **empty** on Android 14+, or could only be found in a hidden staging folder; files saved over shorter ones kept a **tail of the old file**.
- Opening a picture showed a **blank grey canvas** while the Layers panel listed the layers (seen on some graphics chips).
- Brush size **stuck at 1 pixel** no matter the slider setting; brush/settings/canvas-cursor choices **reset after restart**; painting on a big canvas **glitched/tore**.
- The **Type tool did nothing on tap** — no text cursor, no keyboard; text already typed **couldn't be edited or deleted** with either keyboard; font chosen before typing **reset to default**.
- Single-letter **tool shortcuts (V, T, B…) did nothing** while other shortcuts worked; **Backspace on Bluetooth keyboards** didn't work in the type tool.
- **Bluetooth/third-party mouse pointers moved but clicks didn't register** on menus, buttons, and layer rows; **right-click acted like left-click** on Samsung (Android 16 / One UI 8), while long-press worked.
- The **tool panel couldn't be scrolled by touch** — only hovering exactly on its scrollbar worked; popup menus behind dialogs and top buttons pushing menus off-screen broke touch use.
- Pinch-zoom and canvas-drag **couldn't be done together** and felt stiff; lifting a stylus **left stray dots**, and finger touches painted dots while stylus-only mode was on.
- **Topbar Buttons settings were missing** from Preferences → Workspace, while the buttons themselves overlapped the menu row after rotation/resizing or stayed lit after tapping.
- A `.psd` saved by PhotoCraft **wouldn't open in Photopea/Photoshop** (“wrong signature”) even though PhotoCraft itself opened it fine.
- Files from other apps **didn't appear until the screen was tapped**; dragging **several pictures at once** only ever kept the first one.
- **Dark/light and language choices saved but didn't apply** after reopening; **extra languages/fonts** in the phone's Fonts folder were not picked up.
- On a Chromebook/Google Book, **menus were cut off** at the edges; in a **small window, taps landed below** the visible buttons until the app was maximized.
- The new version **wouldn't install over the old one on Android 11**.

When a new problem like this slips into a release, add one plain line here in the same
change that fixes it, so it can be re-checked forever.

---

## Advanced help — debugging with a computer (only if we ask you for it)

Most testers can skip this section completely. It is only for when we ask you for a
**log** (a diary the app writes to itself while it runs) to help find a problem, or
when you already use these tools. You need a computer with Android debugging tools
(`adb`, usually part of the Android SDK platform-tools) and USB debugging turned on
(**Settings → System → Developer options → USB debugging** — on many phones you first
tap **Build number** seven times in **Settings → About** to reveal Developer options).
Accept the “Allow USB debugging?” prompt on the device when you connect it.

Only do these steps when we ask, and only with made-up test files: logs can contain
file names and paths, so remove anything private before sending one to us, and never
include real document passwords or real photo contents in a log.

1. **Install or update the CI build from the computer** (instead of tapping the file):
   ```sh
   adb install -r path/to/photocraft-ci.apk
   ```
2. **Capture a log of the problem:** clear the old entries, reproduce the problem,
   note the time it happened, then stop the capture with Ctrl-C:
   ```sh
   adb logcat -c
   adb logcat > photocraft-logcat.txt
   ```
3. **Screenshot from the computer** (optional): `adb exec-out screencap -p > screen.png`
4. **Close PhotoCraft completely** (some checks use this; it keeps saved data):
   `adb shell am force-stop com.artcraft.photocraft`
5. **Start PhotoCraft's data completely fresh — only if we ask:**
   `adb shell pm clear com.artcraft.photocraft`
   *Warning: this deletes settings, recent files, presets, and recovery copies.*

**What to look for in PhotoCraft logs:** search the log file around the time you noted
for `photocraft`, `error`, `failed`, and the test file's name — especially lines about
importing/opening pictures, saving projects, exporting, the file-choosing screens, or
the moment a freeze/crash happened. When we ask for logs, put
`photocraft-logcat.txt` in the same zip as your completed checklist (see handbook) and
write beside the affected checklist line the date and time the problem happened, so we
can find it in the log.
