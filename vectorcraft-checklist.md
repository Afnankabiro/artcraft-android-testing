# VectorCraft checklist

Use this with the [Tester handbook](tester-handbook.md) — it explains how to edit
this file, how to download CI builds from GitHub, how to send your finished checklist
back to us, and lists the checklists for our other apps (see
[Checklists in this folder](tester-handbook.md#checklists-in-this-folder)). This file
only covers **VectorCraft**: opening vector artwork, drawing paths and shapes,
layers/appearance/paint, type and text on a path, effects and 3D-style features,
image tracing, exporting and printing, and the phone-specific bits around them
(touch, pen, mouse, real keyboard, turning the phone, and so on).

Fill in the test record below first, then work through the checklist in a Markdown
editor — tick a box by changing `[ ]` to `[x]` (handbook:
[“Editing the checklist”](tester-handbook.md#editing-the-checklist)). If anything
goes wrong, write what happened beside that line — no separate report is needed. For
anything involving artwork files, put the sample file(s) you used in your zip (see handbook).

## Your test record — fill this in first

| | |
|---|---|
| Your name | |
| Date | |
| CI build tested (the name or date we gave you) | |
| VectorCraft version shown in About (if shown) | |
| Device (model + Android version) | |
| Installed fresh, or over the previous version? | |
| Quick check, Full check, or Extra checks? | |
| Anything else about how you tested (pen, mouse, real keyboard, keyboard app — only if relevant) | |
| **Ready to release?** Yes / No | |

**Files to have ready** — most are already in **`samples/vectorcraft/` in this repo**
(see [`samples/vectorcraft/README.md`](samples/vectorcraft/README.md)):

- Native examples: `ribbons.vectorcraft`, `still-life.vectorcraft`, `dusk-poster.vectorcraft`, `bracket-drawing.vectorcraft`, plus the same poster as `dusk-poster.svg`, `dusk-poster.pdf`, and `dusk-poster.eps`.
- Pictures from the parent `samples/` folder for placing/tracing: `../photo-great-wave.jpg` and `../transparent.png`.
- Damaged copies in `corrupt/` (empty, text-renamed, cut-short native file and PDF) — copy one to your device before using it.
- Useful extras if you have them (otherwise write “Not tested”): an Adobe Illustrator (`.ai`) file, a DXF file, and a font file you are allowed to use for testing.

## Not in VectorCraft — please don't report these as broken

VectorCraft is still being built. Mark these **“Not in this version”**. They are only a
problem if they worked in the last version you tested, or if tapping where they should
be crashes the app.

- Saving back to Affinity formats (`.afphoto` and friends open read-only; saving an Affinity file must say so clearly, never corrupt the original).
- Perfect `.ai` layer exchange in every case (see section 5: some live effects may flatten on `.ai` export — judge by whether the file opens correctly elsewhere, not by effect editability).
- The full 3D/Materials set (extra materials, later-light shadows, ray-traced rendering, turntable) and vertical CJK type composition.
- Third-party plugins (opening a plug-ins/libraries area must not crash; the plug-ins themselves are not expected yet).

Also, re-rendered results can differ a little from Illustrator on some real-world files.
Note it if you see it, but it only stops a release if shapes, text, or layers are
**lost**, a saved/exported file **won't open again** — here **or in another app** — or the
app **closes or freezes**.

---

## Quick check — about 20 minutes, every new version

- [ ] 1. Install the new version over the old one. Open VectorCraft: it opens without closing straight away, the tool icons are proper recognizable icons (**not** tiny dots), panels are tappable, and the canvas is visible — not blank. If icons render as dots or nothing responds to touch/mouse/keyboard, stop and report that first (screenshot in your zip).
- [ ] 2. Open `ribbons.vectorcraft`: the drawing displays correctly and completely (paths, fills, strokes — nothing missing or grey), at a sensible zoom.
- [ ] 3. With the Pen tool, draw a new path: tap to place anchor points, drag one point's handle to bend a curve. With Direct Selection, drag an anchor point — only that part of the path moves.
- [ ] 4. Draw a rectangle and an ellipse (shape tools). Fill one with a swatch color, give the other a thick stroke. Zoom right in: edges stay crisp.
- [ ] 5. Select two overlapping shapes and run a Pathfinder operation (Unite or Subtract). The result is one combined shape with the expected outline. Undo it in one step.
- [ ] 6. Type tool: tap the canvas — a text cursor appears and the keyboard opens. Type a word, delete characters with Backspace on the on-screen keyboard, then change the word by tapping back into it.
- [ ] 7. **Text on a path:** draw a circle path, put text on it with the Type on a Path tool — the text follows the circle. Change its alignment along the path (start/center/end) — the text visibly moves along the path.
- [ ] 8. Layers panel: add a layer, hide/show it with the eye, drag a layer to reorder it, and confirm the canvas follows.
- [ ] 9. Save the document (one file-choosing screen, right name/place). Close and reopen it: shapes, text, and layers are intact.
- [ ] 10. Export as SVG (one file screen), then open the exported SVG in a browser or another app — shapes and colors are intact. Export a PNG too and open it in your gallery — not empty, correct size.
- [ ] 11. Pinch-zoom and slide/pan the canvas **in the same gesture** — both happen in one fluid motion. Two-finger rotate the view, then reset the view straight.
- [ ] 12. Undo/Redo a few steps (path point, shape, text) — each step undoes exactly one action.
- [ ] 13. Make unsaved shape edits, wait 10 seconds, then close VectorCraft completely (handbook: Force stop). Reopen: your unsaved work is still there or offered back through recovery.
- [ ] 14. Try to open the damaged copies in `corrupt/`: clear messages, app stays open, current document untouched.

If any of these fail, that's a serious problem — see the handbook and tell us straight away.

---

## Full check

### 1. Opening VectorCraft

- [ ] First opening on this device is usable: tools, panels, and dialogs are big enough to tap, and the canvas gets a sensible share of the screen. In particular, the **new-document screen fits the device in both portrait and landscape** — presets and OK/Cancel reachable without scrolling sideways or zooming the whole app.
- [ ] The app **opens and stays open** on your device and the canvas renders (not exits immediately on tap, not a blank canvas with panels working). Note your device model in the test record — especially worth confirming on devices with PowerVR graphics, if yours has one.
- [ ] Installing the new CI build over the previous version completes without errors (including through Android's built-in installer) and keeps your documents, settings, recent files, brushes/presets, and swatches. Icons and tools remain normal (see Quick check step 1).
- [ ] On Android 11 (if you have a device on it): installing over the previous version completes and VectorCraft opens. If you don't have an Android 11 device, write “Not tested”.
- [ ] Airplane mode: VectorCraft still opens, opens files, draws, and saves/exports locally.
- [ ] Closing and reopening returns you to a usable state. Note which document comes back.

### 2. New, open, save, and close documents

- [ ] **New document:** preset sizes and custom width/height work; multiple artboards can be created (add artboards, they appear as separate pages on the canvas); color mode and artboard count/size choices match the created document afterwards.
- [ ] **Open the bundled examples:** `ribbons.vectorcraft`, `still-life.vectorcraft`, `dusk-poster.vectorcraft`, and `bracket-drawing.vectorcraft` each display completely and correctly — glows, gradients, meshes, dimension lines, and text all present (compare the SVG version of the poster in section 5). Reopening after a full app restart works from Recent and from Files.
- [ ] **Save:** a brand-new document shows **one** file-choosing screen; the file lands exactly where and with the name you chose (`.vectorcraft`) and reopens correctly. Saving an opened file overwrites it in place; Save As leaves the original untouched; Save a Copy (if offered) writes a copy without switching your working document.
- [ ] **Document setup afterwards:** changing an existing document's artboard size/count or page setup applies as labeled without losing artwork (shapes keep position/scale as described).
- [ ] **Recent files** lists what you opened; tapping reopens after restart; a deleted/moved file fails politely. Clearing recents works and doesn't delete real files.
- [ ] Open two documents at once (tabs/documents as this version shows them). Switch between them, edit both, save both — neither steals the other's file or undo history. (Extra: drag artwork from one open document's canvas onto the other document's tab/canvas — it arrives as editable shapes, not a flat picture, if your build supports tab-dragging.)
- [ ] Closing a document **with unsaved changes** (File → Close, phone Back button, window ✕ in a desktop-style window) always asks about saving first; “Cancel” keeps editing. Closing a **saved** document asks nothing.
- [ ] If the file you opened was deleted by another app while VectorCraft had it open, saving fails clearly (or offers Save As) — never a silent success.

### 3. Choosing a file (the Android file screen)

Every one of these must bring you back to a working, correctly drawn canvas — choosing a
file, including cancelling, must never close or freeze the app.

- [ ] **Browse buttons must actually open the file screen:** in File → Open, Place, Import, Save/Save As, Export, Add Font, pattern/brush import, and every folder-choosing button, tapping must bring up the Android file screen every time. If tapping does nothing at all, or the screen flashes and cancels by itself without you pressing Cancel, that is a problem — write beside this line which button it was, and try once more.
- [ ] **There must be a working way in:** Open/Place/Import entries exist in the menus and actually import (a missing import option, or a file screen that never asks for storage permission while showing nothing, is a problem). **Several files at once:** every picked file opens or is placed — none silently goes missing, none placed twice.
- [ ] **Save / Save As / Export:** the screen starts with a sensible suggested name (and last-used folder where shown). Names with spaces, accents (for example `Résumé poster.svg`), capitals, very long names, and brackets save correctly. Choosing a taken name asks before replacing it.
- [ ] Renaming an export to a name **without** an ending, or with a different one (exporting `poster.png` while the suggestion was `poster.svg`): the file that appears has the right ending and contents. There is never a useless empty file left at the first place you chose, and never a second surprise file screen for one save.
- [ ] **Cancel** in every kind of file screen returns you to the document exactly as it was. No blank replacement document, no waiting spinner forever.
- [ ] Turn the phone, or go to the home screen and come back, **while a file screen is open**. Coming back still finishes the job you started.
- [ ] **If no folders/files show, or a permission message appears:** VectorCraft must lead you to the Android permission screen, or **Settings → Apps → VectorCraft → Permissions** must offer the storage/file choice there. An unexplained empty file screen with no permission anywhere to allow is a problem.

### 4. Opening files from other apps, sharing, and drag and drop

VectorCraft should offer itself for vector and picture files: `.svg`, `.pdf`, `.ai`, `.eps`, `.dxf`, `.emf`/`.wmf`, native `.vectorcraft`, and raster pictures (`.jpg`, `.png`, `.webp`, `.tif`, …).

- [ ] In Files or a browser, choose **Open with → VectorCraft** for `dusk-poster.svg`, `dusk-poster.pdf`, and a photo. Each arrives as an editable document/placed artwork — not lost, not a flat preview only (unless the format row in section 5 says it places merged).
- [ ] Share one file, then **several files at once**, to VectorCraft from Files/chat/mail: all arrive. Sending files **while VectorCraft is already running** opens/imports them without needing a tap first, and never discards unsaved edits in the open document.
- [ ] **Drag and drop** (split screen, from Files or a browser): dropping a picture/SVG onto the canvas places it as editable artwork at the drop point; dropping **several files at once** places/opens **every one** — only the first arriving is a problem. Dragging a selected object between two open documents (if your build shows them side by side) moves/copies it as labeled.
- [ ] A damaged or unsupported file delivered any of these ways shows a clear in-app message; the current document is unharmed (section 17).

### 5. File types: open, edit, save, reopen elsewhere

For each row: open the file, make a small visible change (move a shape or recolor it), save/export in the same type where offered, then reopen in VectorCraft **and** in another app/viewer if you have one. Layers/shapes/text must survive where the format supports them, and no saved file may be empty or refuse to open elsewhere. “Read-only” rows must say so clearly in the app when you try to save back.

| File type | Open in VectorCraft | Save / export + reopen elsewhere |
|---|---|---|
| **Native (`.vectorcraft`)** | Examples open with all objects/styles intact | Round trip keeps everything editable |
| **SVG / SVGZ** | `dusk-poster.svg` opens as editable shapes/text/gradients | Exported SVG opened in a browser/another vector app looks the same; text may become outlines only if the app warns you it will |
| **PDF** | `dusk-poster.pdf` opens (pages/artboards as offered) | Exported PDF opens in PdfCraft/a browser viewer with shapes and text intact — not blank, not a single flattened picture unless you chose raster export |
| **Adobe Illustrator (`.ai`)** | Opens without error if you have a sample (PDF-compatible and older layered files keep layers/groups/type as offered) | Exported `.ai` opens in Illustrator/Photopea/a viewer if you can test it — correct-looking is the bar; some live effects may legitimately flatten (see “Not in VectorCraft”), but a file other apps call corrupt is a serious problem |
| **EPS** | `dusk-poster.eps` opens as editable shapes | Exported EPS reopens here correctly shaped (external EPS viewers are rare on Android — write “Not tested” for the external half if you have no viewer) |
| **DXF** | Opens your sample (if you have one) at the right scale/units | Exported DXF reopens here at the same size |
| **EMF/WMF** | Opens your sample (if you have one) as shapes | Write-back is not expected; a clear message is fine, a crash/blank import is not |
| **Raster pictures (`.jpg`, `.png`, `.webp`, `.tif`, `.gif`, `.bmp`)** | Place/open correctly, transparency kept for PNG/WebP | Export PNG/JPEG/WebP at chosen size opens in gallery/other app, not empty or wrong-sized |
| **Photoshop (`.psd`/`.psb`)** | Opens merged/placed picture (layers as offered) | Exported PSD (if offered) opens elsewhere correctly |
| **Affinity (`.afphoto` etc.)** | Opens read-only with a clear note of anything it couldn't carry over (effects/adjustments may be listed) | Saving back to Affinity is not offered — the app must say so clearly, never corrupt the original |

- [ ] **Same-name safety:** open `poster.svg`, then export `poster.png`, `poster.pdf`, or `poster.eps` in the same folder. `poster.svg` on disk must be unchanged until you actually save it, and each export must contain its own format's contents. The files must never overwrite each other by mistake.
- [ ] **Text in other formats:** a text object exported to SVG/PDF either stays as real text (selectable/searchable in the viewer) or the export warns it will be outlined — silently turning text into fuzzy pictures with no warning is a problem.
- [ ] A file made by someone else (Illustrator/Inkscape/Affinity exports) opens with shapes, gradients, and text intact — report anything that vanishes, turns into a single flat picture unexpectedly, or imports at the wrong size.

### 6. Canvas, artboards, view, and finding your way around

- [ ] **Artboards:** navigate between artboards (artboard panel/thumbnails, Page Down/Up where offered); adding/removing/renaming an artboard works; exporting “all artboards” later creates one file per artboard (section 14).
- [ ] Zoom: fit-to-artboard, actual size (100%), and deep zoom all render correctly — vector edges stay crisp at any zoom, no blank/grey tiles that never repaint.
- [ ] **Pinch zoom and pan together:** pinch-zoom while sliding in the **same gesture** works fluidly on canvases and panels — one motion does both; they are not stiff separate steps. Zoom centers near your fingers.
- [ ] **Two-finger rotate + pan the view:** rotating the view with two fingers and panning with two fingers work (with the app's rotate-view setting on, as labeled); resetting the view (double-tap/zoom tool/menu as offered) returns to upright fit. Test this in particular with a trackpad, where two-finger gestures must scroll/pan the canvas and panels correctly.
- [ ] Rulers, guides (drag from rulers, move/delete guides), grid, and **smart guides/snapping** (alignment snapping shows guides when shapes line up) toggle and help as labeled. A “pixel preview” mode, if offered, shows honest screen rendering.
- [ ] Hand tool and temporary hand (Space+drag, where offered) pan without moving artwork. Scrollbar thumbs on the canvas (if shown) drag by finger.
- [ ] **Panels work by touch:** tool strip, Layers, Appearance, Swatches, brushes/patterns lists, and popup menus scroll smoothly with one finger — scrolling must not require hovering exactly on a scrollbar — and panel divider resizing by finger works. **Dropdown menus appear in front of dialogs**, never hidden behind them.

### 7. Drawing paths, pens, and shapes

- [ ] **Pen tool basics:** click/tap to place straight anchor points; click-and-drag to pull curve handles; click the first point (or Enter/Escape as labeled) to close/finish cleanly — no stray open path, no crash. A path's fill/stroke preview updates live as you draw.
- [ ] **Direct Selection:** drag a single anchor point — only that corner moves and the curves through it bend sensibly; drag a handle to retune a curve; segments can be clicked as labeled. Points are big enough to grab by touch when zoomed appropriately (no need for pixel-perfect taps).
- [ ] **Curvature/Freeform pen** (if offered): dragging through points lays a smooth curve that follows your hand; converting a smooth point to a corner (Alt-click/OpenType-style controls as labeled) keeps the rest of the path unchanged.
- [ ] **Anchor editing tools:** Add Anchor Point splits a segment where clicked; Delete Anchor Point removes a point and the path re-curves through its neighbors; Convert Point toggles smooth/corner at that point. Each is one undoable step.
- [ ] **Shape tools:** rectangle, ellipse, polygon/star, and line tools create shapes with size readouts as you drag; holding Shift (real keyboard/mouse) constrains proportions as labeled; shapes arrive with the current fill/stroke for the next shape.
- [ ] **Pathfinder booleans:** Unite, Intersect, Subtract, and Exclude on overlapping shapes produce exactly the combined outline previewed — no “cannot perform operation” failures on ordinary overlapping circles/rectangles. Reopening the saved file keeps the boolean result editable as one path.
- [ ] **Shape Builder** (if offered): clicking regions of overlapping shapes builds merged sub-shapes; dragging across two shapes merges them; the preview highlights regions before you release.

### 8. Layers, appearance, and paint

- [ ] **Layers panel:** rows are the objects on the page — select by tapping a row (Shift/multi-select where offered), rename, color-label, hide/show (eye), lock/unlock, and delete. Dragging a layer **by touch** reorders it and the canvas stacking follows instantly. Groups contain sublayers that expand/collapse; group eye/lock affect children as labeled.
- [ ] **Appearance:** a shape can carry **multiple fills/strokes stacked** — reorder them in the Appearance panel and the canvas obeys the new top fill; opacity per fill works. Turning a fill/stroke row off reveals what's underneath.
- [ ] **Swatches and color:** picking a swatch applies it as fill (or stroke, per the active target); custom color entry (hex/RGB sliders as offered) lands on the exact color; the eyedropper samples a color from the canvas accurately (zoom/loupe if offered helps — sampled color should match the pixel you tapped, verified by filling a shape).
- [ ] **Gradients:** linear and radial gradient fills with draggable gradient-annotator stops on the canvas (add/move/delete stops, reverse) — preview is live and precise by touch/mouse. Gradient Mesh (if offered): mesh points can be added/moved and corner colors set, shading smoothly (see the feature-sheet style examples in the Full check spirit — a simple sphere-ish mesh is enough).
- [ ] **Transparency/blend modes:** object opacity fades a shape over the background; Multiply and Screen (as labeled) composite correctly over a photo placed beneath.
- [ ] **Effects on objects:** add a Drop Shadow and an Outer Glow to a shape — both render live, sliders (distance/blur/opacity) behave smoothly, the eye/disable toggle removes them cleanly, and they survive save/reopen and appear in SVG/PDF/PNG exports as previewed. (Text-specific effects are covered in section 9.)
- [ ] **Symbols** (if offered): place a symbol instance, edit the symbol's original — every instance updates; deleting the original warns about instances instead of silently breaking them.

### 9. Type and text on a path

- [ ] **Type tool by touch:** selecting the Type tool and tapping/dragging on the canvas creates a text cursor and brings up the on-screen keyboard. (A highlighted Type button that does literally nothing on tap is a serious problem.)
- [ ] Type text, then **delete with Backspace on both the on-screen keyboard and a real (Bluetooth/USB) keyboard** — characters delete normally, including deleting a whole selected word/phrase. Select text with finger long-press/drag and with keyboard (Ctrl+A in a text box) and replace it.
- [ ] **Editing existing text:** tap back into typed words and change them; double-click/tap selects a word. Text stays editable after save/reopen (`.vectorcraft`, and `.ai`/PDF per section 5 rules) — it must not rasterize or freeze into an uneditable picture on a normal save.
- [ ] **Character/Paragraph controls:** font (list opens without freezing; see section 17 for system/user fonts), size, weight/style if the font has it, tracking (letter spacing), leading (line spacing), alignment, and color all apply visibly and survive reopening. A missing font is flagged and substituted readably, not turned into boxes.
- [ ] **Paragraph text:** dragged text boxes wrap text inside the box; overflowing text shows the overflow indicator as labeled; linked/threaded frames (if offered) flow text from frame to frame when the first fills.
- [ ] **Text on a path:** put text on a circle path and on a straight path. Text follows the path upright on top of the circle, and along the line without rotating away from the baseline. **Align along path** (start/center/end options as offered) visibly moves the text to that position on the path. Editing the path (moving/resizing the circle) carries the text with it. Deleting the path deletes/handles the text as the app describes — no orphaned floating letters with no path.
- [ ] **Effects on text-on-path:** apply a drop shadow/glow to text sitting on a path — it renders on the curved text in preview and in PNG/SVG/PDF export, matching the preview (an effect that silently does nothing on path text is a problem).

### 10. Transforming and arranging

- [ ] **Free transform:** scale, rotate, and shear handles by touch and mouse; rotation by dragging outside the corners is smooth; typing an exact rotation/scale/position where fields are offered lands exactly; Enter/✓ commits, Esc cancels the whole transform (object back to original).
- [ ] **Exact transforms:** Rotate 90° clockwise/counter-clockwise and Flip Horizontal/Vertical from menus are exact (a labeled test shape ends up precisely flipped around the labeled anchor — center vs edge as offered).
- [ ] **Nudge and arrange:** arrow keys nudge a selection by small steps (Shift for bigger steps where offered); Align (left/center/right/top/middle/bottom) to the selection or artboard lines objects up exactly; Distribute evens spacing between three or more objects.
- [ ] **Duplicate:** Ctrl+D / Duplicate creates a copy offset as labeled; pressing it repeatedly repeats the same offset/transform. Copy/paste within the document keeps colors/strokes, pasting at front/center/in place as the menu promises.
- [ ] **Group/ungroup/lock/hide selection:** grouped objects move/transform as one unit (children still editable individually as labeled); locked objects can't be selected/moved accidentally but unlock cleanly.
- [ ] **Envelope distort / warp** (if offered): warp a shape or word of text into a flag/arch — mesh/edge points drag smoothly, preview is live, and reset returns the object to undistorted.
- [ ] **Live repeat** (if offered — radial/linear Repeat): set count/spacing/radius — copies distribute as previewed, and editing the original object (recolor/reshape) updates every repeat.

### 11. Effects, 3D-style features, dimensions, and image tracing

- [ ] **Effect Gallery / effects:** apply one effect (blur, distort, or texture as offered) to a shape with the in-dialog live preview — sliders update the canvas, Cancel leaves the object untouched, Apply keeps the effect editable from Appearance (toggle off/on).
- [ ] **3D Revolve:** open `still-life.vectorcraft` — the revolved profiles render shaded; draw your own closed profile path and revolve it (if offered): the preview turns into a smooth solid, dragging its rotation control changes the view without breaking the profile, and basic material sliders (roughness/metallic where offered) change the sheen. (Full 3D/Materials extras are “Not in this version” — see the intro list.)
- [ ] **Perspective grid:** open `perspective-city.vectorcraft` (if the grid is shown) — drawing/moving a shape snaps it to the active plane and it stays attached in perspective; moving it to another plane re-attaches sensibly rather than floating flat.
- [ ] **Dimension tool:** open `bracket-drawing.vectorcraft` — dimension lines/arrows/text are attached to the drawing: stretch the measured edge and the dimension's number/line follows with the new length; measure a custom shape's length, angle, and radius and compare against the rulers — readouts agree.
- [ ] **Image Trace:** place `../photo-great-wave.jpg` (parent samples folder), trace it (black-and-white and color presets where offered): the preview builds without freezing the app, threshold/detail sliders visibly change path count/result, and the traced result is real editable paths (zoom in — anchors appear, fills/strokes editable). Hiding/deleting the original photo layer leaves clean traced artwork. Cancelling a trace leaves the document untouched. On the large photo this may take a while — progress/cancel must stay responsive, never an endless frozen spinner.
- [ ] **Live blends** (if offered): blend between two shapes — step count and spine path edits update smoothly (the upstream “Live Blends” example style), and the blend stays editable after save/reopen.

### 12. Fingers, pen, mouse, touchpad, and a real keyboard

Skip any part you don't have the hardware for, and write “Not tested”.

**Fingers (touch)**

- [ ] **Combined gestures:** pinch-zoom *while* sliding/panning in the same motion, and two-finger rotate *while* panning, both work fluidly (section 6) — gestures must not force you to finish one before starting the other.
- [ ] Anchor points, handles, transform corners, and slider thumbs are grabbable by finger at sensible zoom (you can succeed by zooming in, without needing pixel-perfect taps). Long-press opens context menus without also moving the object.
- [ ] Panels/menus scroll by touch (section 6) and taps in panels hit the intended row — no tap-through to the canvas underneath.

**Pen (stylus), if you have one**

- [ ] Pen draws paths and drags anchors/objects precisely; pen-up leaves no stray dots/points. Hover cursor (if your pen/device shows one) previews the anchor/brush position before touchdown.
- [ ] (Extra) **Pen pressure/tilt:** if this build offers pressure-sensitive pen behavior on your device (for example S Pen), pressure changes stroke width/opacity in brush-like strokes where the tool supports it. If there is no pressure response, write beside this line your device, pen, and build — pressure support is a tracked item in some builds, so we need it recorded, not guessed.

**Mouse and touchpad, if you have them**

- [ ] Mouse works **everywhere**, wired or Bluetooth, phone or tablet: pointer moves *and clicks register* — click menus, tool icons, layer rows, anchor points, and dialog buttons with the mouse only. A pointer that moves/scrolls but whose clicks do nothing (while finger taps work) is a serious problem. Singular/precise clicks after a drag must still register (no dead second click).
- [ ] The pointer is **visible and changes appropriately** over the canvas/menus/tools (existing mouse-cursor behavior is expected — at minimum the pointer must be findable and the hovered control highlighted).
- [ ] **Right-click opens the correct context menu** (canvas, path, layer, text as appropriate) and never acts as a left-click — check on Samsung devices (especially Android 16 / One UI 8), in DeX/desktop windows, and in normal mode. Right-drag must not draw/move objects unintentionally.
- [ ] Mouse wheel: one notch = one step with no coasting double-step (Ctrl+wheel zooms where offered). Touchpad: two-finger scroll pans canvas and panels smoothly and stops on touch, pinch zooms, tap-to-click clicks without a hard press, two-finger tap right-clicks where supported.

**Real keyboard, if you have one**

- [ ] **Single-letter tool shortcuts actually switch tools:** **V** Selection, **A** Direct Selection, **P** Pen, **T** Type, **L** Line, **M** Marquee/Rectangle-area tools as labeled on your tooltips, **H** Hand, **Z** Zoom (letters as shown in this build). Tool letters doing nothing while Ctrl shortcuts work is a problem — note which letters fail.
- [ ] **Backspace/Delete work everywhere they should:** deleting characters in text with soft **and** Bluetooth keyboards (section 9), and deleting selected shapes/paths on the canvas with either key — exactly the selection, one press = one deletion (no doubling, no silence).
- [ ] Everyday shortcuts each fire once: **Ctrl+Z / Ctrl+Shift+Z or Ctrl+Y** undo/redo, **Ctrl+C/X/V** copy/cut/paste (section 13), **Ctrl+D** duplicate, **Ctrl+S** save, **Ctrl+O** open, **Ctrl+P** print, **Ctrl+A** select all on the artboard, **Ctrl+Shift+A** deselect (where offered), **arrows** nudge (section 10), **Esc** cancels transform/path/text editing in progress, **Enter** commits a transform.
- [ ] Pressing and releasing Ctrl, Shift, Alt, or Fn leaves nothing stuck; the on-screen keyboard does not steal hardware keys; a hardware keyboard appearing mid-session hides irrelevant on-screen modifier buttons if the app does that by design (note either way beside this line).
- [ ] **Another language on a real keyboard:** first turn that language on for physical/Bluetooth keyboards in Android settings (where this is differs by phone — look under keyboard/input settings, or the connected Bluetooth keyboard's settings). Switch layout and type into a text object: characters come out in the chosen language (for example Arabic — including right-to-left text layout where offered), not Latin. The on-screen keyboard working is not enough — the real keyboard must match.
- [ ] The on-screen Shift/Ctrl/Alt and Undo/Redo/Cut/Copy/Paste/Find/Delete/Space buttons (if enabled in settings): modifiers latch visibly until used, actions flash briefly and **never stay lit up**, and they stay pinned/reachable after rotation or window resize without covering tabs or search.

### 13. Copying and pasting (including between our apps)

- [ ] Copy a shape/path/text object and paste it: it arrives with identical fill/stroke/effects, at front/center/original-place as the menu promised. Cut/paste between two open documents keeps the object editable.
- [ ] **Paste a picture:** copy a photo/screenshot to the clipboard (including via the on-screen keyboard's clipboard panel) and paste into VectorCraft — it lands as a placed picture object at a sensible size, not a broken placeholder or “cannot paste here” message.
- [ ] Copy text from another app (notes/browser/keyboard clipboard) and paste into a text object — text arrives with its characters intact (including accented/CJK text); pasting into a path-text object keeps it on the path.
- [ ] (Extra cross-app) If PhotoCraft is installed: copy a path copied from a PhotoCraft selection/work path and paste here — it arrives as an editable vector path (this is the bitmap-to-vector workflow users ask for). Copy a VectorCraft shape and paste into PhotoCraft — note beside this line whether it arrives as a shape or a flattened picture.
- [ ] Shortcuts, menus, and on-screen buttons copy/cut/paste identically, exactly once.

### 14. Exporting and printing

- [ ] **Export As:** format (SVG/PDF/PNG/JPEG/WebP as offered), artboard choice (current/all/selected), scale (for example PNG at 2× doubles pixel dimensions exactly), and background transparency options behave as labeled, with preview/size estimate where offered updating as you change them.
- [ ] Every export shows **one** file-choosing screen and produces a findable file **outside the app**: open each exported file in Files/a browser/gallery/PdfCraft — correct contents, not empty, not a stray file only VectorCraft can find. A **zero-byte export** or an export that only reopens inside VectorCraft while other apps refuse it (especially PDF/SVG) is a serious problem.
- [ ] **Export for Screens / multiple artboards:** exporting all artboards at two sizes creates all expected files with predictable names in the chosen folder — none missing, none overwriting each other.
- [ ] **Transparency:** transparent-background PNG/WebP keeps see-through areas (checked in another app over a bright background); exporting to JPEG handles transparency as previewed (white/solid matte as labeled), not black boxes.
- [ ] **Print:** File → Print must do something real in this version — either it opens the **Android print screen** (printer or “Save as PDF”, paper/copies; Cancel returns untouched), or it offers **Print to PDF** through one file screen producing a correct PDF (opens elsewhere, vector-sharp when zoomed). Print at 100% scale (where controllable) measures true size. A Print button that does nothing, errors silently, or prints blank is a problem — write beside this line which route your version offers.
- [ ] (Extra) **Print tiling:** if your version offers printing a large poster across multiple pages, the tile preview shows the split with overlap/alignment marks as labeled, and the tiled pages assemble at the stated scale.
- [ ] (Extra) **Package** (if offered): packaging a document with placed pictures/fonts collects the linked files into the chosen folder and reports any missing ones by name; reopening the packaged copy resolves its media/fonts.

### 15. Settings that should stay changed

For each one: change it, close VectorCraft completely, reopen it, and check. The
**Quick check** doesn't cover these — they are Full check items.

- [ ] **Theme:** light/dark choice (and any studio themes offered) applies to the whole app — toolbars, panels, dialogs, canvas surround — immediately and after restart; the artwork's own colors don't change with theme.
- [ ] **Interface size / UI scale:** the new size applies after restart without pushing essential tools off-screen, in portrait and landscape; the first-launch-on-phone size leaves the app usable (sections 1, 6).
- [ ] **App language:** choosing another language actually translates menus/dialogs, still applied after reopening (right-to-left languages mirror where offered); a saved setting that doesn't apply is a problem.
- [ ] **Brightness and tool defaults:** brightness-related settings/effects you set, last-used fill/stroke colors and styles, foreground/background color, and tool defaults are as you left them after restarting — not reset to factory defaults.
- [ ] **Topbar on-screen buttons** (Shift/Ctrl/Alt and actions, where configurable): enabling/disabling works and persists after restart (section 12).
- [ ] **Autosave/recovery preferences:** autosave interval/on-off and recover-on-launch choices (section 16) persist and are honored.
- [ ] **Recent files**, panel/workspace layout (and Reset Workspace/Layout if offered), ruler/guide/snapping defaults, and export presets (section 14) survive restart.
- [ ] Also confirm after installing a new version over the old: settings above, recent files, custom swatches/brushes, and documents are all still there.

### 16. AutoSave and crash recovery

VectorCraft auto-saves open work in the background and keeps data-recovery copies.

- [ ] **AutoSave while editing:** make several edits (draw a path, recolor a shape, move a layer) over a minute without pressing Save. The work is being kept (autosave/recovery copies where the app stores them), with no file screen interrupting you and no duplicate project files appearing in your chosen folder.
- [ ] **Recovery after a sudden close:** make edits to a **saved** document and separately in a **brand-new never-saved** document, wait at least 10 seconds after the last edit, then close VectorCraft completely (handbook: Force stop — swiping it away may not be enough) and reopen it. Your unsaved edits are either already present when you reopen, or offered back through recovery/the recovery folder flow this version describes — for both cases. Losing only the last few seconds is acceptable to note; losing everything since the last manual save in the never-saved document is a problem.
- [ ] **After recovery:** continue editing the recovered document and save it normally — the saved file contains the recovered shapes/text/layers end-to-end. Discarding a recovery copy (where offered) asks for confirmation and it stays gone after restart.
- [ ] **Clean quit:** closing the app normally and reopening the saved document shows exactly the saved state — recovery does not resurrect edits you intentionally undid/deleted before quitting, and saved documents don't accumulate stale recovery prompts every launch.
- [ ] Two dirty documents open + force-stop: recovery offers/restores **both**, each with its own correct content (no cross-contamination between documents).

### 17. Window, display, lifecycle, performance, and problem files

- [ ] **Turn the phone sideways and back** — while drawing/editing, with a dialog (Pathfinder, Export, Type panel) open, and mid-transform is not required: artwork, selection, panels, and dialogs survive fully on screen; rotating back restores the portrait layout without stranded panels.
- [ ] **Split screen** with Files/browser beside VectorCraft: resizing works live, drag-and-drop works (section 4), and leaving split screen restores the layout.
- [ ] **Small or desktop-style window** (Samsung DeX, Chromebook/Google Book, resizable window — if you have one): shrink and stretch. Menus/toolbars are not cut off at edges (note your device in the test record), the app does not exit immediately when the window changes right after launching, and taps land exactly on visible buttons/anchors (not below them) in windowed mode too.
- [ ] Leave VectorCraft open, use other apps for several minutes (ideally filling memory), lock/unlock, and come back: same document, unsaved edits intact, active tool and zoom as left; returning must not dump you on a blank canvas.
- [ ] **Phone Back button, in order:** keyboard open → closes only the keyboard; dialog/menu open → closes only that; document dirty → save prompt; clean start screen → leaves the app as designed, consistently.
- [ ] Set Android's text/display size to the **largest**: VectorCraft stays usable — tools, panels, and dialogs remain reachable and tappable, and you can still complete a save/export.
- [ ] **Complex examples stay smooth:** `feature-sheet`-style content (many objects, meshes, blends) and `neon-drive.vectorcraft`-style glow effects — open, zoom to 100% and pan across, and drag one object: rendering must not turn to blank/grey tiles or freeze input. Note your device beside this line if complex files are sluggish but usable (judge by smoothness, not by desktop speeds).
- [ ] **Problem files** — each must show a clear message, keep your current document untouched, and leave the app working:
  - `corrupt/empty.svg`; `corrupt/text-as-vector.svg`; `corrupt/truncated.vectorcraft`; `corrupt/truncated.pdf` (from `samples/vectorcraft/corrupt/`);
  - a native file with its contents damaged so other viewers also refuse it (copy one before breaking it);
  - the complex example renamed with a wrong ending and sent through “Open with”.
- [ ] Repeated open → edit → save → export cycles (three rounds): no slowing down, no broken canvas on return, no leftover half-written export files presented as finished.
- [ ] Nothing in this checklist should ever produce Android's **“VectorCraft isn't responding”** message. If it does, that's an automatic serious problem — take a screenshot or short video and include it in your zip (see handbook, “Sending your checklist back”).

---

## Extra checks — when you have time, or when that part changed

### Accessibility and keyboard-only use

- [ ] Turn on TalkBack (Settings → Accessibility) and try to: open a document, select a layer/object, open a menu, and save — listening to what is announced. Tool icons, layer rows, and dialog buttons should be named; note anywhere you get stuck, and compare with the previous version if you can.
- [ ] Keyboard-only: complete a draw-select-transform-save loop with the keyboard alone (tool letters, arrows, Tab through dialogs, Escape closes them); focus must be visible at every step.

### About screen, icon, install, and update message

- [ ] **About** shows the “unofficial community port” note and a working project link, and the version numbers match your test record.
- [ ] The app icon and name (“VectorCraft”) look right in the app drawer and recent-apps screen — no blank icon, never another Craft app's picture.
- [ ] Installing the CI build through Android's built-in installer completes (no “app not installed”/signing errors). If you install through a third-party installer app, note which one beside this line — and tell us straight away if installation fails there, with your Android version.
- [ ] If a newer release exists and you are online, at most **one** unobtrusive update message appears after opening the app; dismissing/snoozing it ("remind me in 3 days") stops it nagging during that test session, tapping it opens the releases page, and offline it stays silent.
- [ ] In **Settings → Apps → VectorCraft → Permissions**, the app asks only for things it clearly needs (files/storage, and internet for the update message). If anything new appears compared with the last version, ask us what it is for before you mark “Ready to release: Yes”.

---

## Things that have broken before — always give these a quick try

These have reached users in earlier releases. They are covered in the sections above,
but re-check them even on a rushed Quick-check run:

- VectorCraft **exited immediately on launch** on some devices (seen on PowerVR graphics), or **would not open at all** after an update on others.
- After updating, **every button/tool became a tiny dot** and the whole interface was unresponsive to touch, mouse, and keyboard.
- **Mouse clicks didn't register** with Bluetooth (and some wired) mice — pointer moved, taps by finger worked, clicks on menus/tools/layers did nothing.
- **Backspace did nothing** in text with both the on-screen and Bluetooth keyboards — and as a knock-on, selected shapes/text couldn't be deleted from the keyboard.
- **Single-letter tool shortcuts (V, T, L…) were ignored** on Bluetooth keyboards while Ctrl shortcuts worked.
- **Text on a path** didn't follow the path properly, and **align-to-path / effects on that text** did nothing visible.
- Pinch-zoom and canvas pan **couldn't be combined** — gestures felt stiff and separate; two-finger rotate/pan also initially did nothing.
- The **tool panel couldn't be scrolled by touch** (scrolling only worked hovering the scrollbar), and **dropdown menus hid behind dialogs**.
- Exports came out **empty (0 size)**, and saved works **refused to reopen** after restarting the app on newer Android versions.
- There was **no working import path at all** — no file screen, no permission ever asked — and fonts in user-accessible folders were never picked up.
- The **new-document screen was scaled too big** to use in either orientation on tall phones.
- **Dark/light and language choices saved but didn't apply** after reopening; brightness/tool settings **reset after restart**.
- In a **small/desktop window, taps landed below** the visible buttons; on laptop-style Android screens (Chromebook/Google Book) **menus were cut off**.
- The new version **wouldn't install over the old one on Android 11**, or was refused by third-party installers over signing problems.
- **Non-Latin typing was dropped** — accented, Arabic, CJK, and Cyrillic characters typed with the on-screen keyboard never arrived (and physical-keyboard layouts in those languages typed Latin instead).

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
include real document passwords or real document contents in a log.

1. **Install or update the CI build from the computer** (instead of tapping the file):
   ```sh
   adb install -r path/to/vectorcraft-ci.apk
   ```
2. **Capture a log of the problem:** clear the old entries, reproduce the problem,
   note the time it happened, then stop the capture with Ctrl-C:
   ```sh
   adb logcat -c
   adb logcat > vectorcraft-logcat.txt
   ```
3. **Screenshot from the computer** (optional): `adb exec-out screencap -p > screen.png`
4. **Close VectorCraft completely** (some checks use this; it keeps saved data):
   `adb shell am force-stop com.artcraft.vectorcraft`
5. **Start VectorCraft's data completely fresh — only if we ask:**
   `adb shell pm clear com.artcraft.vectorcraft`
   *Warning: this deletes settings, recent files, and recovery copies.*

**What to look for in VectorCraft logs:** search the log file around the time you noted
for `vectorcraft`, `error`, `failed`, and the test file's name — especially lines about
the app exiting on startup, a blank canvas, opening/saving/exporting files, or font/type
problems at the moment they happened. When we ask for logs, put `vectorcraft-logcat.txt`
in the same zip as your completed checklist (see handbook) and write beside the affected
checklist line the date and time the problem happened, so we can find it in the log.
