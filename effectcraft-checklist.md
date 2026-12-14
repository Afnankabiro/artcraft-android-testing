# EffectCraft checklist

Use this with the [Tester handbook](tester-handbook.md) — it explains how to edit
this file, how to download CI builds from GitHub, how to send your finished checklist
back to us, and lists the checklists for our other apps (see
[Checklists in this folder](tester-handbook.md#checklists-in-this-folder)). This file
only covers **EffectCraft**: building compositions from layers, animating them with
keyframes, stacking effects, masks and 3D layers, previewing smoothly, and rendering
finished videos — plus the phone-specific bits around them (touch, pen, mouse, real
keyboard, turning the phone, and so on).

Fill in the test record below first, then work through the checklist in a Markdown
editor — tick a box by changing `[ ]` to `[x]` (handbook:
[“Editing the checklist”](tester-handbook.md#editing-the-checklist)). If anything
goes wrong, write what happened beside that line — no separate report is needed. For
anything involving media or project files, put the sample file(s) you used in your zip (see handbook).

## Your test record — fill this in first

| | |
|---|---|
| Your name | |
| Date | |
| CI build tested (the name or date we gave you) | |
| EffectCraft version shown in About (if shown) | |
| Device (model + Android version) | |
| Installed fresh, or over the previous version? | |
| Quick check, Full check, or Extra checks? | |
| Anything else about how you tested (pen, mouse, real keyboard, keyboard app — only if relevant) | |
| **Ready to release?** Yes / No | |

**Files to have ready** — EffectCraft mostly reuses the FilmCraft and PhotoCraft
samples in this repo (see [`samples/effectcraft/README.md`](samples/effectcraft/README.md)):

- Footage: `../filmcraft/clips/` — `clip-a-720p25.mp4` (main clip), `clip-b-1080p30.mp4`, `clip-hevc.mp4`, `clip.webm`, `clip.mov`, `clip.avi`, `clip-60fps.mp4`, `clip-vertical.mp4`, `real-motion.mp4`, `animated.gif`.
- EffectCraft's own folder: `samples/effectcraft/frames/` (transparent PNG sequence), `samples/effectcraft/sample.lottie.json`, and `samples/effectcraft/corrupt/` (damaged project files).
- Audio: `../filmcraft/audio/music.wav` and `tone.mp3`; captions/identity LUT: `../filmcraft/captions.srt`, `../filmcraft/audio/identity.cube`.
- Stills/vector: `../photo-great-wave.jpg`, `../portrait-pearl-earring.jpg`, `../transparent.png`, `../vectorcraft/dusk-poster.svg`.
- The app's own built-in demo project (Help/start screen, as offered) — used in the Quick check.
- Useful extras if you have them (otherwise write “Not tested”): a VP9/AV1 **alpha-video** file, a ProRes file, and a font file you are allowed to use for testing.

## Not in EffectCraft — please don't report these as broken

EffectCraft is in alpha (about 45% ready for full professional production work by its
own estimate), so rendering fidelity and edge cases are still being refined. Mark these
**“Not in this version”**. They are only a problem if they worked in the last version
you tested, or if tapping where they should be crashes the app.

- Opening After Effects projects (`.aep`) or using After Effects SDK plug-ins — projects are EffectCraft's own `.ecproj` JSON (plus Lottie import/export).
- Writing Affinity files back (Affinity documents open/place read-only where supported).
- The full 3D/Materials extras (extra materials beyond the base set, shadows from later lights, ray-traced rendering, turntable) and production-perfect rendering on large/complex compositions.

Also, playback smoothness and render speed depend heavily on your device and clip/codec.
Note it if you see it, but it only stops a release if the app **won't open (black screen
or instant exit)**, preview **freezes**, work is **lost**, a saved project **won't reopen**,
or a render produces an **empty/corrupt file** presented as finished.

---

## Quick check — about 20 minutes, every new version

- [ ] 1. Install the new version over the old one. Open EffectCraft: it opens **fully usable** (not stuck black, not crashed on launch, not minimized into unusability), with Composition viewer, Timeline, and panel areas visible at a tappable size on your screen.
- [ ] 2. Open the built-in demo project (if offered on the start screen/Help menu; otherwise make a new composition 1280×720, 25 fps, a few seconds). The viewer shows the demo/content picture — not black — and the timeline shows its layers.
- [ ] 3. Import `clip-a-720p25.mp4`, `clip-b-1080p30.mp4`, and `../photo-great-wave.jpg`: all three appear in the **Project** panel with thumbnails/names. (Importing must work at all in this build — “media import is not available” style errors are a serious problem.)
- [ ] 4. Drag clip-a from Project onto the Composition viewer (or timeline V/Layer 1): it lands as a footage layer. Drag the photo in on top of it (second layer), then drag clip-b in a third layer. Each lands where you dropped it and is selectable in the timeline.
- [ ] 5. Press Play (Space): preview plays picture and clip-a's tone together, playhead/current-time moves smoothly, and the top layers composite correctly (photo over clip-a). Pause stops picture and sound together.
- [ ] 6. Scrub the timeline playhead back and forth: the viewer always shows the frame under the playhead (no black frames, no frozen leftovers), including backwards into the first frame.
- [ ] 7. Add a Solid layer (bright blue) above the photo, set its opacity to 50%: the photo shows tinted through it. Open the layer's Transform, keyframe **Position** at time 0 (stopwatch/keyframe button), move playhead +2 seconds, move/keyframe the solid to a new position, then play — it glides between the two positions.
- [ ] 8. Select the photo layer and apply an effect from the **Effects & Presets** panel by touch/mouse: tap the effect row once (it selects), tap it again (or drag it onto the layer/viewer) — the effect must actually apply and appear in Effect Controls. Remove it from Effect Controls — picture returns to normal.
- [ ] 9. Type tool: tap the viewer, type a word (keyboard opens on tap), delete characters with Backspace (on-screen keyboard), then tap the word again and edit it.
- [ ] 10. Draw a mask with the pen tool around part of the photo layer, feather it slightly: only the masked area shows from that layer, edges blend feathered (soft under the comp below).
- [ ] 11. Save the project (one file screen, right name/place, `.ecproj`). Close and reopen it, including after a full app restart: layers, keyframes, effect, mask, and text are all still there and still editable.
- [ ] 12. **Render** the composition to MP4 (Render Queue, H.264 defaults): one destination file screen, progress completes, and the finished file found **outside the app** in Files opens in another player with the right order of layers/effects/text and audible sound. It is not empty.
- [ ] 13. Make unsaved edits (move a layer), wait 10 seconds, then close EffectCraft completely (handbook: Force stop). Reopen the project: your edits are present or offered back through recovery.
- [ ] 14. Try to import/open the damaged copies (`../filmcraft/corrupt/` media and `samples/effectcraft/corrupt/` projects): clear messages, app stays open, current project untouched.

If any of these fail, that's a serious problem — see the handbook and tell us straight away.

---

## Full check

### 1. Opening EffectCraft

- [ ] First opening on this device lands on a usable workspace: Composition viewer shows a picture (not permanently black), Timeline and Project panels are present and tappable in portrait and landscape. A black screen that never clears, an instant exit on tap, or a window that opens minimized/unusable with no way to expand it are serious problems — note your device model (especially if it has Mali/PowerVR-style graphics) beside the line.
- [ ] Interface size is usable on your screen (phone-class sizing applied where appropriate); panels can be docked/undocked/moved by drag and **reset to the default layout** from the workspace/menu control, where offered. Switching workspaces/panel layouts (as offered) keeps the comp, playhead, and selection.
- [ ] Installing the new CI build over the previous version completes without errors and keeps projects, settings, and recent files. On Android 11 (if you have a device on it): installing over the previous version completes and EffectCraft opens. Otherwise write “Not tested” for Android 11.
- [ ] With airplane mode on, EffectCraft still opens projects, imports local footage, previews, edits, and renders locally (core work must not need the internet; optional model downloads in section 12 are the exception and must say so).

### 2. Projects and compositions

- [ ] **New composition:** size (including portrait), frame rate (including 29.97 drop-frame if offered), duration, and background color presets are honored — check the created comp's settings afterwards and confirm they match what you picked. The work-area bar spans the full duration on a new comp.
- [ ] **Save project:** one file-choosing screen; the file (.ecproj) lands exactly where and with the name you chose and reopens with everything editable. **Save** on an opened project overwrites it in place; **Save As** writes a copy and leaves the original untouched; saving templates (`.ectemplate`, if offered) starts new projects from your template and never overwrites the template file via Save.
- [ ] **Recent projects** (start screen / File → Open Recent): projects you opened and saved appear, newest first where shown, survive a full app restart, and reopen the right project. Clearing recents works without deleting real files.
- [ ] **Multiple compositions:** create a second comp, nest it as a layer inside the first (pre-comp pattern): editing the inner comp (move/resize its layer inside it) reflects in the outer comp's preview/render, and switching comps keeps playheads/selections separate. Duplicate a composition: edits in the copy don't change the original (including linked properties/expressions you set up in section 10, where offered).
- [ ] **Closing:** closing a project **with unsaved changes** — File → Close, phone **Back button**, and window ✕ in desktop-style windows — asks about saving first (“Cancel” keeps editing). Closing a **saved** project asks nothing.
- [ ] If the project file you opened was deleted/moved by another app while EffectCraft had it open, saving fails clearly (or offers Save As itself) — never a silent success or a numbered-copy surprise.

### 3. Choosing files and importing media (Project panel)

Every one of these must bring you back to a working app — choosing a file, including
cancelling, must never close or freeze EffectCraft.

- [ ] **Import actually works for every kind:** File → Import (and Project panel import buttons) successfully imports (a) video (`clip-a-720p25.mp4`), (b) a still (`photo-great-wave.jpg`), (c) audio (`music.wav`), and (d) the transparent PNG sequence (section 4/5 below). “Media import is not available” or imports that silently do nothing are a serious problem — write beside this line exactly which kind failed.
- [ ] **Browse buttons must actually open the file screen:** in Import, Open Project, Save/Save As, Render output destination, Add Font, Lottie import, preset/action import, and folder-choosing buttons, tapping must bring up the Android file screen every time. If tapping does nothing at all, or the screen flashes and cancels by itself without you pressing Cancel, that is a problem — write beside this line which button it was, and try once more.
- [ ] **Import several at once:** choose multiple clips/photos — every file appears in Project with the right thumbnail/name; none silently missing, none imported twice.
- [ ] **Interpret Footage** (if an import dialog appears): frame rate, alpha/premultiplied, and dimensions shown for `clip-a` match the file (720p, 25 fps); cancelling the dialog aborts that import cleanly with no half-added item; accepting adds it normally.
- [ ] **Cancel** in every kind of file screen returns you to the project exactly as it was. No blank replacement composition, no waiting spinner forever.
- [ ] Turn the phone, or go to the home screen and come back, **while a file screen is open**. Coming back still finishes the job you started.
- [ ] **If no folders/files show, or a permission message appears:** EffectCraft must lead you to the Android permission screen, or **Settings → Apps → EffectCraft → Permissions** must offer the storage/media choice there. An unexplained empty file screen with no permission anywhere to allow is a problem.
- [ ] Importing from internal storage, an SD card (if you have one), and a cloud folder (if shown) each work, and imported media stays reachable after restarting the app and reopening the project.

### 4. Opening files from other apps, sharing, and drag and drop

EffectCraft is offered for native projects (`.ecproj`, `.ecprojx`, `.ectemplate`) from other apps; **video/picture/audio files are imported from inside EffectCraft** (sections 3 and 5) — their absence from “Open with” lists is not a problem.

- [ ] In Files, choose **Open with → EffectCraft** for a saved `.ecproj` project: it opens with all layers/keyframes/effects editable. Sharing a project file to a running EffectCraft (in background, untouched) opens/imports it without needing a tap first, and never discards unsaved edits in the open project.
- [ ] **Drag from another app** (split screen, from Files/Gallery/browser) onto: the **Project panel** (imports), the **Composition viewer** (lands as a layer under the pointer), and the **Timeline** (lands between the layers/at the time you point to). Dropping **several files at once** keeps **every one** — only the first arriving is a problem. Dragging onto the start screen behaves as labeled (placed as layers in a new comp, for example).
- [ ] **Drag inside EffectCraft:** dragging footage/comps from Project to viewer/timeline, and dragging effects/presets from Effects & Presets onto a layer in the viewer or timeline, land as previewed at the drop point. A drag that vanishes on drop (nothing added, no message) is a problem — write beside this line from where to where you dragged.
- [ ] A damaged or unsupported file delivered any of these ways shows a clear in-app message; the current project is unharmed (section 18).

### 5. Media and project formats: import, use, save, reopen elsewhere

For each row: import/open the sample, place it in a composition, play/scrub it, then save the project and reopen (and, for render formats, export and open the result elsewhere). Anything empty, black, wrong-duration, or crash-inducing is a serious problem; honestly-unsupported rows must say so in-app.

| File | Import / use | Notes |
|---|---|---|
| Native project (`.ecproj`) | Your saved project reopens with layers, keyframes, effects, masks, text all editable | The everyday save path (§2) |
| `clip-a-720p25.mp4`, `clip-b-1080p30.mp4`, `clip-hevc.mp4`, `clip.webm`, `clip.mov`, `clip.avi` (parent FilmCraft samples) | Each imports and plays in a comp with correct duration (clips show 6 s / 5 s / 4 s / 4 s / 4 s / 3 s) and sound where present | Mixed-format timeline: place clip-b over clip-a on the next layer and play through the switch — no black flash at the change |
| `real-motion.mp4` | Real footage plays/scrubs smoothly (no test-pattern shortcuts) | Long-GOP smoothness is checked again in §18 |
| `clip-vertical.mp4` | Portrait footage in a portrait comp fills the frame correctly; in a landscape comp it is pillarboxed (not stretched/squeezed) | §18 also exports it |
| `clip-60fps.mp4` | 60 fps timing is honored (playhead timecode advances in 1/60 steps; a 1-second move advances 60 frames in the counter where shown) | Playback smoothness judged in §8/§18 by device |
| `frames/frame_0001.png`…`0006.png` (transparent sequence, this folder) | Imports as **one image-sequence clip** (6 frames, box moving right) when imported as a sequence; as single files they are individual stills | Over a bright solid layer, the see-through corners show the solid through — alpha really is there, edges not fringed black/white |
| `../transparent.png` (parent samples) | Still places with working transparency over a solid | Same alpha check, still form |
| `../filmcraft/audio/music.wav`, `tone.mp3` | Import as audio layers with waveforms (§13) | — |
| `sample.lottie.json` (this folder) | Imports as a new composition: a blue box easing left→right over 2 s, layers/keyframes editable like native content | Re-export it as Lottie (§15) and re-import your export — the motion survives |
| `animated.gif` (parent FilmCraft samples) | Imports as an animated clip with motion (not one frozen frame) | — |
| `../photo-great-wave.jpg`, `../portrait-pearl-earring.jpg` | Stills import at correct orientation/colors | Portrait orientation (EXIF sideways photos)-upright check if you have such a photo |
| `../vectorcraft/dusk-poster.svg` | Places as vector/shape layers; zoomed way in, edges stay crisp | — |
| `../layered-2layers.psd` (parent PhotoCraft samples) | Opens/places with its layers (or merged as labeled) | See also PhotoCraft checklist format table |
| VP9/AV1 **alpha video** (your own file, if you have one) | Transparency composites over a solid below it (no black rectangle) | Otherwise write “Not tested” — do not fail the build for lacking a sample |

- [ ] **Same-name safety:** with `clip-a-720p25.mp4` placed, render/export a copy named `clip-a.mp4` (or save the project as `clip-a.ecproj`) in the same folder: the original media file on disk is unchanged until you deliberately overwrite it, and the export contains only your render. The two must never cross-write.
- [ ] A media file from someone else's camera/phone (your own short recording, if you have one) imports and plays in sync — report anything that imports black, silently, or at the wrong frame rate, with the file in your zip.

### 6. Composition viewer, preview, and time controls

- [ ] **Transport:** Play/Pause (Space), stop at end/start as labeled, loop the **work area** (drag the work-area bar to a 2-second stretch: playback loops exactly there, no black flash or audio gap at the loop point), and go to In/Out points (Home/End or buttons where offered) land on the claimed frames.
- [ ] **Smooth preview:** play the Quick-check comp (photo + solid + clip-a) and `real-motion.mp4` — the viewer plays smoothly with playhead/timecode in step. A slideshow-jumpy viewer while the playhead moves smoothly is a problem: write beside this line which clip, your device model, and whether scrubbing (next item) is smooth.
- [ ] **Scrubbing is frame-accurate:** drag the current-time indicator back and forth, including backwards and to the first/last frame: the viewer always shows that exact frame (no black frames, no frame from another layer/time left behind). Frame-stepping (arrow keys/buttons) advances exactly one frame per press — on `clip-60fps.mp4` the timecode moves by 1/60 s steps.
- [ ] **Preview renders in progress:** while a preview/render is building (progress shown), switching comps, pausing playback, and closing the project/panel all respond (no frozen app, no spinner that never ends). **Closing the app or project mid-preview** (Back/Home/Force-stop-free normal close) must not hang or crash on the next launch — reopening works and the project is intact.
- [ ] **Preview quality settings** (if offered — resolution/full-vs-half preview, RAM preview/cache controls): lowering preview quality makes playback of the heavy comp smoother without changing the final render settings; raising it back restores full quality. Rendered-preview caches (green/yellow/red render bars where shown): playing a stretch turns its bar rendered; editing a layer invalidates only the affected stretch, and Undo brings the rendered state back.
- [ ] **Audio preview:** with `music.wav` on a layer, playback sound and meters/waveform playhead stay in sync through a pause/resume; muting the preview (speaker/mute button if offered) silences preview audio without pausing picture movement.
- [ ] View controls: zoom to fit / 100% / actual pixels render correctly (vector shapes stay crisp, footage stays sharp as source allows, no permanently blank tiles), rulers/guides/grid and title/action-safe overlays (where offered) toggle as labeled.

### 7. Layers, parenting, mattes, and timeline panel

- [ ] **Layer kinds:** create a Solid, a Shape layer, a Text layer, a Null Object, an Adjustment layer, and a Camera + Light if offered — each appears in the timeline with its correct controls, and the viewer reflects it (solid fills, adjustment affects only layers below it).
- [ ] **Reorder & visibility:** drag layers to reorder by touch and mouse — stacking in the viewer follows instantly; eye (visibility), solo, shy, and lock switches each do exactly what their icon promises (soloed audio/visual layers behave as labeled). Renaming a layer (Enter/double-click as labeled) works by touch/keyboard and survives reopening — expressions referencing a renamed layer by name (section 10) update or warn as labeled.
- [ ] **Parenting:** parent a photo layer to a Null; keyframe/move the Null — the child follows exactly. Clear/unparent: the child stays put and moves independently again. Pick-whip parenting (if offered) links the same way by dragging.
- [ ] **Track mattes:** place a shape layer above the photo layer, set the photo's track matte to use the shape's alpha (or luma if offered): the photo is visible only inside the shape; moving/resizing the matte shape moves the visible window; turning the matte off restores the full photo.
- [ ] **Blend modes & opacity:** set a top layer (the bright solid) to Multiply, then Screen (spot-check two of the offered modes): the composite changes per mode as labeled over the photo below. Opacity/keyframed opacity (section 8) fades it smoothly.
- [ ] **Motion blur** (if offered/toggled per layer or comp): a fast-moving keyframed layer shows directional blur in preview/render when on, sharp edges when off (judge at a fast move — a slow drift won't show it).
- [ ] **Twirl & property groups:** twirling a layer open exposes Transform/masks/effects rows; **Ctrl+`** (where offered) twirls selected layers; double-pressing a property shortcut letter (AA/PP/SS/RR/TT) shows only that property group as documented in section 14.

### 8. Keyframes, graphs, and time remapping

- [ ] **Basic keyframes:** keyframe Position at t=0 and t=2 s with different values — playback interpolates smoothly; the timeline diamonds sit at the keyframed times; deleting one key leaves the other and the motion re-interpolates across the gap; Undo restores the deleted key exactly.
- [ ] **Hold vs linear vs Easy Ease:** set three separate properties (or repeat the move three times): one with **hold** keys (stays still, then jumps), one **linear** (constant speed), one **Easy Ease (F9**) (slow ends, fast middle). Playing all three makes the three behaviors visibly distinct as labeled.
- [ ] **Graph Editor** (if offered): open the value graph for the moving solid — dragging a curve point/handle reshapes the speed profile and playback follows the new curve; the speed graph mirrors the change. Switching back to the timeline layer view loses nothing.
- [ ] **Roving keyframes / spatial path** (if offered): three position keys in a row produce a visible curved motion path in the viewer; dragging a path point in the viewer bends the trajectory and playback follows the new path.
- [ ] **Copy/paste keyframes:** copy the Position keys and paste them onto the photo layer at a later time (paste at current time behavior as labeled) — the photo repeats the move; pasting at the same time doesn't duplicate keys on top of themselves.
- [ ] **Freeze frame & reverse:** freeze a footage layer on one frame (time-remap freeze as offered): the layer holds that still while layers above keep moving. Reverse/time-stretch a copy of clip-a (if offered): it plays backwards/at the stated speed, audio following the app's labeled behavior (muted/pitch-shifted/normal — note which beside the line).
- [ ] **Time stretch/rate:** stretch a clip layer to 200%: its duration doubles and playback is half speed (frame-stepping shows source frames advancing at half rate); back to 100% restores original timing exactly.

### 9. Shapes, masks, and text

- [ ] **Shape layers:** rectangle/ellipse/polygon/star tools draw shapes with fill and stroke; editing fill/stroke colors and stroke width/dash updates live; a dashed stroke's dash offset can be animated with a keyframe on the offset so dashes march along the path.
- [ ] **Trim Paths** (if offered): with trim start/end keyframed 0→100, a stroked open path draws itself on progressively in playback; reverse direction option draws back-to-front as labeled.
- [ ] **Repeaters** (if offered): a shape with a radial repeater (for example 12 copies) distributes copies evenly; changing copy count/rotation updates all copies live and survives save/reopen.
- [ ] **Pen masks:** draw a mask path on the photo layer with the pen in the viewer — points/handles drag precisely by touch/mouse at normal zoom (zoom in if you need to). Mask modes (Add/Subtract/Intersect as offered) combine correctly with a second mask; feather slider softens the edge visibly; mask expansion (if offered) grows/shrinks the masked area without redrawing. Moving the layer moves its mask with it.
- [ ] **Text tool by touch:** tapping the viewer with the Type tool creates a cursor and opens the keyboard; typing, selecting words by long-press/double-tap, and **deleting with Backspace on both on-screen and real keyboards** all work. Editing already-typed title text (tap back in, change words) works — you never have to cover a mistake with a new text layer.
- [ ] **Character/Paragraph:** font list opens without freezing (device fonts; Fonts-folder fonts where the device exposes them), size/weight/tracking/leading/alignment/color apply live; paragraph text wraps in its box and grows it as labeled. A missing font is flagged and substituted readably.
- [ ] **Text animators** (if offered): a range-selector animator (position/opacity per character) sweeps letters in one-by-one as its percentage is keyframed 0→100 — first letter moves first, last letter last, as labeled.

### 10. Effects, presets, expressions, and layer styles

- [ ] **Effects actually apply — by every route:** from Effects & Presets, (a) **drag** an effect onto a layer/viewer — it lands on that layer; (b) **tap/click the effect row once to select it, then tap/click it again** (or use it while a layer is selected, as your build labels) — it applies to the selected layer by touch and by mouse; (c) apply from a layer's menu/panel if offered. In every route the effect appears in **Effect Controls** for that layer and changes the preview. An effect that selects/highlights but never applies by touch is the exact earlier bug — report the effect name and route beside this line.
- [ ] **Spot-check four different kinds** (one per row): a blur (Gaussian — radius slider previews live), a color correction (Curves/Levels/Hue — picture follows), a distort (Turbulent Displace/Warp — slider amount visibly warps, zero returns to clean), and a generate effect (Fractal Noise or Gradient Ramp filling a solid). Each previews live, toggles off cleanly via its effect eye/switch, and renders identically in export.
- [ ] **Effect stack order & removal:** stack two effects (for example Glow then Blur) — reordering their rows changes the result as labeled; deleting the top one reveals the lower one's effect alone; Undo walks the stack back step by step.
- [ ] **Adjustment-layer effects:** put a glow/blur effect on an Adjustment layer above the photo — it affects the photo below (and not layers above the adjustment layer, if you add one).
- [ ] **Animation Presets:** browse the presets list (scroll by touch), apply a movement/fade preset to the solid layer by the tap-again/drag route — keyframes appear on its properties and playback performs the preset's move; Undo removes the whole preset application in one step.
- [ ] **Layer Styles:** add Drop Shadow and Stroke (and one glow) to the text layer — they render on the text in preview and export, Global Light direction (if offered) moves shadows consistently across layers, and disabling all styles via the layer-style eye restores plain text.
- [ ] **Expressions** (if your build offers an expression editor): put a simple `wiggle` expression on the solid's Position — it wiggles continuously in preview/loop without new keyframes; break the expression on purpose (`wiggle(` unclosed) — the app flags the broken expression and keeps working (other layers still play), fixing it restores motion; pick-whip linking Position to another layer's Position (if offered) makes the follower mirror the leader. (This needs a real keyboard for comfortable typing — write “Not tested — no keyboard” if you only have touch.)

### 11. 3D layers, cameras, and lights (if offered in this build)

Skip rows your build doesn't offer (write “Not in this version” beside them).

- [ ] **3D switch:** enabling a layer's 3D option shows orientation controls; rotating it on X/Y/Z tips the layer in perspective in the viewer (not a flat 2D skew). Orbit tool rotates the camera view around the scene without moving layers.
- [ ] **Camera:** add a camera layer; orbit/pan/dolly tools (and zoom lens control where offered) move the viewpoint — nearer objects parallax faster than far ones; switching Front/Top/Custom views shows the scene from those angles and back.
- [ ] **Lights & shadows:** add a point/spot light (ambient where offered) — a 3D layer's lit side follows the light position; a card/layer between light and subject casts a soft shadow when shadow-casting is on, and none when off. Intersecting 3D layers occlude/pass through each other correctly as you orbit (no flat painter's-order glitches at the intersection).

### 12. Puppet, simulations, Roto Brush, and face tracking (if offered)

Skip rows your build doesn't offer (write “Not in this version” beside them), and do **not**
download optional models (tens of MB) unless we ask you to in this test run — the checks
below are about the buttons/flows responding correctly, not about downloading models.

- [ ] **Puppet pins:** place Position pins on the portrait photo layer (or a shape), drag a pin — the mesh/image bends locally around the pins while areas far from pins stay put; animate a pin with keyframes — playback follows smoothly (follow-through of loose parts where the tool offers it is a bonus to note).
- [ ] **Simulation effects** (if offered — Particle Emitter, Rainfall, Shatter, Card Dance or similar): apply one to a solid/photo layer — particles/debris emit and evolve over time in preview (not a single frozen frame), parameters (emission amount/speed) visibly change the simulation, and pausing/scrubbing behaves (simulations may restart from the playhead state as labeled — note what you see beside the line).
- [ ] **Roto Brush / Face Tracking model buttons:** open the relevant settings (Settings ▸ Roto Brush / Face Tracking as labeled). The download-model button must either download successfully (only if we asked you to test with network/data you can spare), open your browser to the right place, or explain itself clearly — a “missing dependency” style error (for example about a command-line downloader not existing on Android) is a problem: quote the exact message beside this line.
- [ ] **Roto Brush strokes** (only if the model is already present): paint a stroke over the portrait's subject — a matte outline follows the subject's edge in preview; refining strokes add/remove areas as labeled; the matte used as a mask reveals the subject over a solid background cleanly.

### 13. Audio layers and effects

- [ ] Import `music.wav` as an audio layer: waveform shows in the timeline, playback is in sync with the picture (meters move, no echo/doubling), and trimming/nudging the audio affects waveform and sound identically.
- [ ] **Volume/keyframes:** keyframe the audio layer's volume (or use its level control as labeled) — playback follows the ramp; an audio crossfade/overlap between music and clip-a tone (if offered) blends without a hole or doubling spike in the middle.
- [ ] **Audio effects** (if offered): add an EQ cut or a reverb to the music layer — the change is audible in preview and in the export; bypass removes it. An **Audio Spectrum** visualizer effect (generate category, if offered) on a solid turns the music into moving bars that match loud/quiet moments.
- [ ] Muting layers/preview audio (section 6) never pauses picture playback; soloing the music layer silences clip tone only.

### 14. Fingers, pen, mouse, touchpad, and a real keyboard

Skip any part you don't have the hardware for, and write “Not tested”.

**Fingers (touch)**

- [ ] **Combined canvas gestures:** pinch-zoom *while* sliding/panning in the same motion, and two-finger rotate *while* panning, both work fluidly — you never have to finish zooming before you can slide. Zoom centers near your fingers; releasing one finger doesn't jump the view or paint/move layers.
- [ ] Timeline: pinch zooms time scale, one-finger drag scrubs with the playhead under your finger, flicks coast and stop on touch. Dragging layer rows reorders them without also scrubbing the playhead; dragging a keyframe diamond moves it to the neighbor frame cleanly.
- [ ] Long-press a layer/clip opens its context menu (rename, effects, time controls as offered) without also starting a drag. Panels (Project, Effects & Presets, Effect Controls) scroll by one finger with scrollbar/thumb where shown, and taps in panels hit the right row — including **applying effects/presets by the tap-again route** (section 10).
- [ ] Shape/mask handles are grabbable by finger at sensible zoom (zoom in if needed — it must be achievable, not pixel-luck).

**Pen (stylus), if you have one**

- [ ] Pen draws masks/paths and drags keyframes/handles precisely, with no offset at any zoom; lifting the pen leaves no stray points/dots. Hover cursor (if your device shows one) previews the point before touchdown.
- [ ] (Extra) Pen pressure/tilt affecting pressure-sensitive tools (for example Write-on stroke width where offered): light vs firm strokes differ on a pressure pen. If there is no pressure response, write beside this line your device, pen, and build — pressure support is tracked separately in some builds, so record it, don't guess.

**Mouse and touchpad, if you have them**

- [ ] Mouse works **everywhere**, wired or Bluetooth, phone or tablet or DeX: clicks register on menus, panels, timeline layers/keyframes, viewer handles, and dialog buttons — a pointer that moves/scrolls but whose clicks do nothing (while finger taps work) is a serious problem. The next click after a drag still registers.
- [ ] **Right-click opens the correct context menu** (layer, footage, comp viewer, effect row as appropriate) and never acts as a left-click — check on Samsung devices (especially Android 16 / One UI 8), in DeX/desktop windows, and in normal mode. Hover shows the right cursor (hand over draggable layers, resize over transform handles, pen over masks); the cursor shape must update as you move between targets, never stuck in the wrong shape.
- [ ] Mouse wheel: over the viewer zooms (Ctrl+wheel) or scrolls as labeled; over the timeline scrolls time horizontally — one notch at a time, no coasting double-step, and it stops when the wheel stops. Touchpad two-finger scroll pans viewer/panels smoothly, pinch zooms, tap-to-click clicks, two-finger tap right-clicks where supported.

**Real keyboard, if you have one**

- [ ] **Transport & time:** Space plays/pauses preview; J/K/L shuttle/stop (repeated presses faster as labeled); Left/Right step one frame; Home/End jump to comp start/end; I/O set work-area in/out at the playhead (work area loops/previews what you marked).
- [ ] **Property shortcuts** from the timeline (letters shown in tooltips): single **A/P/S/R/T** reveal Anchor/Position/Scale/Rotation/Opacity for the selected layer; double-pressing (**AA/PP/SS/RR/TT**) reveals only properties with keyframes/modified values; **F**/**E**/etc. reveal-type shortcuts where listed; **U** shows animated properties, **UU** modified ones; **Shift+Tab-era combos** (Shift adds properties when showing, Alt+Shift+A/P/S/R/T keys the current property at the playhead, where offered) behave as documented on screen.
- [ ] **Editing shortcuts:** Ctrl+Z/Ctrl+Shift+Z (or Ctrl+Y) undo/redo whole steps (keyframe creation, effect application, layer drags); Ctrl+C/X/V copy/paste layers and keyframes (section 8); Ctrl+D duplicate layer; Ctrl+S save project; Ctrl+O open; **F9** Easy Ease on selected keyframes; **Ctrl+`** twirls selected layers open/closed where offered. Each key fires once — holding a key never double-applies steps (check specially in DeX: one Backspace/Delete = one step/character, one Ctrl+V = one paste).
- [ ] **Text editing keys:** Backspace/Delete work in text layers on soft **and** Bluetooth/USB keyboards (characters delete, selections delete whole); Ctrl+A in a text box selects its text, in the timeline selects all layers as labeled — in both places it must do something visible, never nothing.
- [ ] **Another language on a real keyboard:** first turn that language on for physical/Bluetooth keyboards in Android settings (where this is differs by phone — look under keyboard/input settings, or the connected Bluetooth keyboard's settings). Switch layout and type into a text layer: characters come out in the chosen language (Arabic/Hebrew shaping right-to-left where offered), not Latin. The on-screen keyboard working is not enough — the real keyboard must match.
- [ ] Pressing and releasing Ctrl, Shift, Alt, or Fn leaves nothing stuck; the on-screen keyboard does not steal hardware keys mid-edit.

### 15. Render Queue, exporting, and Lottie

- [ ] **Add to Render Queue:** queue the Quick-check comp with default H.264 MP4 settings — the queue shows the item with its settings/output name; opening Render Settings and Output Module (as labeled) lets you change format (MP4/MOV/WebM/PNG sequence/GIF/WAV where offered), resolution scale, and frame-rate handling, and the queue item reflects the change.
- [ ] **Render completes honestly:** starting the render shows progress that keeps advancing to completion; the finished file (found **outside the app** in Files at the chosen destination) opens in another player with correct duration, dimensions, layer order, effects, text, keyframed motion, and audio. An **empty, black, or truncated file presented as finished is an automatic blocker**, as is a render that vanishes with no file and no error.
- [ ] **Queue behavior:** queue two comps (or the same comp twice with different settings): items render in queue order, each progress independent; **Pause** holds progress, **Resume** continues it; **Cancel** stops that item promptly, leaves no “finished-looking” partial file (any partial is removed or clearly partial), and the next queued item still renders when started. Closing/reopening the app mid-queue leaves items in a sane state (not phantom-rendering forever; resume/restart-render is clear).
- [ ] **No hangs on shutdown/export:** start a preview render or export, then close the app/project or press Home and return — the app must not hang, crash-loop, or lose the project; finishing or cancelling the interrupted render recovers cleanly on next launch (the project reopens and exports normally).
- [ ] **Alpha export** (where offered — ProRes 4444/WebM with alpha, or PNG sequence): render the transparent-frames sequence over a solid and confirm the export carries transparency (in a player/viewer that can show alpha, or re-import the export over a bright solid here: corners show the solid, box edges are not fringed black/white).
- [ ] **PNG sequence export:** frames land in the chosen folder with predictable names/count (one file per frame at comp frame rate for the rendered range); opening a middle frame shows the animation at that time, not frame 1 repeated.
- [ ] **Lottie export/import round trip:** export the `sample.lottie.json` comp (imported in section 5) — or any simple shape/text comp — as Lottie JSON/`.lottie`: the exported file opens as valid JSON in a text viewer (starts with `{`, has layers), re-importing it into EffectCraft recreates a playing composition with the same motion. Anything Lottie cannot express (per the app's own export report, where shown) is listed, not silently dropped — note any unlisted loss beside this line.
- [ ] **HEVC/AV1 export** (only if offered on Android): completing one produces a file that plays in another app/player; if the option is offered but always fails on your device, write your device model beside this line (hardware encoders differ) instead of failing the whole export section.
- [ ] **Share** the finished render via Android share (where offered): the receiving app gets a working file (correct duration/content), not an empty placeholder.

### 16. Settings that should stay changed

For each one: change it, close EffectCraft completely, reopen it, and check. The
**Quick check** doesn't cover these — they are Full check items.

- [ ] Theme (light/dark/studio choices as offered): applies everywhere including viewer surround, timeline, and dialogs, follows the phone's light/dark when set to system, and survives restart — artwork colors themselves don't shift with theme.
- [ ] **Interface size:** grid/panel text and controls scale as chosen and survive restart, in portrait and landscape; first-launch phone sizing leaves viewer + timeline simultaneously usable (section 1).
- [ ] App language: choosing another language actually translates menus/panels, still applied after reopening (right-to-left mirrors where offered); a saved setting that doesn't apply is a problem.
- [ ] **Preview/render preferences:** preview resolution/quality, RAM/cache or rendered-preview settings (as offered) persist and take effect (section 6); hardware-acceleration toggles (where offered) persist and switching them doesn't black-screen the viewer — the preview keeps playing on the other path.
- [ ] **AutoSave/recovery & “recover on launch”** preferences (section 17): intervals and on/off choices persist and are honored.
- [ ] Workspace/panel layout you arranged (docked panels, hidden panels) comes back as left after restart, and the reset-layout control (where offered) restores defaults; recent projects list (and clearing it) persists.
- [ ] Roto Brush / Face Tracking model settings (downloaded models present/absent, enable toggles as offered) persist across restart without forcing re-downloads.
- [ ] Also confirm after installing a new version over the old: settings above, recent projects, presets/custom effects you saved, and project files are all still there.

### 17. AutoSave and crash recovery

EffectCraft keeps autosave versions and a crash-recovery journal (edits are journaled
about a second after they happen, per the app family design).

- [ ] **AutoSave while editing:** make several edits over a minute (move layers, add keyframes, adjust an effect) without pressing Save — work is kept recoverable (autosave versions/recovery as this version describes) with no file screen interrupting and no duplicate project files appearing in your folder.
- [ ] **Recovery after a sudden close:** make edits to a **saved** project and separately in a **brand-new never-saved** project, wait at least 10 seconds after the last edit, then close EffectCraft completely (handbook: Force stop — swiping it away may not be enough) and reopen. Edits are present on reopening the saved project or offered back through recovery/the recovery flow for the new project — for both cases, as this version describes. Losing only the last second or two is acceptable to note; losing everything since the last manual save in the never-saved project is a problem.
- [ ] **After recovery:** continue editing the recovered project and save it normally — the saved project contains the recovered layers/keyframes/effects end-to-end. Discarding a recovery copy (where offered) asks for confirmation and it stays gone after restart.
- [ ] **Clean quit:** closing the app normally and reopening the saved project shows exactly the saved state; recovery does not resurrect edits you intentionally undid/deleted before quitting, and saved projects don't prompt recovery on every launch. Two dirty projects + force-stop: recovery offers/restores **both**, each with its own correct contents.

### 18. Window, display, lifecycle, performance, and problem media

- [ ] **Launch window states:** EffectCraft opens fully usable in normal phone/tablet mode **and** when launched straight into a small/desktop-style window (DeX, Chromebook/Google Book, resizable window — if you have one): it must not open stuck minimized/unusable, exit immediately during startup window changes, or show a permanently black viewer. Menus/toolbars are not cut off at edges in small windows.
- [ ] **Rotation / resize mid-work:** turn the phone sideways and back, and resize a desktop-style window, while playing preview and with dialogs (Render Settings, Effect Controls, Export) open: playhead/comp position, selection, panel layout, and dialogs survive fully on screen; playback position isn't lost.
- [ ] **Split screen / drag between apps:** with EffectCraft beside Files/a browser, resizing works live, drag-and-drop imports work (section 4), and leaving split screen restores the layout with nothing stranded.
- [ ] Leave EffectCraft open, use other apps for several minutes (ideally filling memory), lock/unlock, and come back: same project, playhead where you left it, preview still renders the same frame — returning must not dump you on a black viewer or lose unsaved edits (section 17 covers the hard-kill case).
- [ ] **Phone Back button, in order:** keyboard open → closes keyboard; dialog/menu open → closes only that; project dirty → save prompt/in-app back behavior as designed; clean start screen → leaves the app as designed, consistently (never a silent close on a dirty project).
- [ ] Set Android's text/display size to the **largest**: EffectCraft stays usable — viewer controls, timeline, and dialogs remain reachable, and a render can be started and completed.
- [ ] **Playback performance, by clip** (write device + clip beside each line):
  - `clip-a-720p25.mp4` and `real-motion.mp4`: smooth preview per section 6.
  - `clip-60fps.mp4` and `clip-b-1080p30.mp4`: even if frames drop on your device, the preview must not **freeze on one frame for seconds**, repeat the same stutter at the same timestamps every play (long-GOP footage should reuse its decoder between frames — a stall at the same spots each loop is a problem to note with timestamps), or lose audio sync. Scrubbing the same clips stays frame-accurate even where playback drops frames.
  - A composition with several stacked effects (section 10) previewing at your chosen preview quality: playback remains responsive; lowering preview quality (section 16) visibly helps rather than doing nothing.
- [ ] **Problem media and projects** — each must show a clear message, keep your current project untouched, and leave the app working:
  - `../filmcraft/corrupt/empty.mp4`, `truncated-video.mp4`, `text-as-video.mp4`, `zip-as-video.mp4`;
  - `samples/effectcraft/corrupt/empty.ecproj` and `text-as-project.ecproj`;
  - a media file renamed with a wrong ending and sent through “Open with”/import;
  - a project file you deliberately damaged a **copy** of (for example copy your saved `.ecproj` in Files, then rename the copy to `.txt` and back — the copy must fail politely, your original project must still open untouched).
- [ ] Repeated open → edit → save → render cycles (three rounds): no slowing down, no broken viewer on return, no leftover partial renders presented as finished, and no black-screen/system-UI-restart behavior during saves or exports.
- [ ] Nothing in this checklist should ever produce Android's **“EffectCraft isn't responding”** message. If it does, that's an automatic serious problem — take a screenshot or short video and include it in your zip (see handbook, “Sending your checklist back”), noting the clip/comp and exact action involved.

---

## Extra checks — when you have time, or when that part changed

### Scripting and automation-adjacent checks (for testers with a keyboard)

- [ ] **Expressions at depth** (if offered, beyond section 10's wiggle): link one property to another with an expression (for example Scale driven by Position time), play it, then change the leader — the follower tracks it. **Pick-whip** (if offered) creates that link by dragging and updates the expression text.
- [ ] **Keyboard Shortcuts editor** (if offered): open it, find a harmless command (for example a preview shortcut), remap it, use the new key, restart the app — the remap persists and the old key no longer triggers it; resetting shortcuts restores defaults.

### Accessibility and keyboard-only use

- [ ] Turn on TalkBack (Settings → Accessibility) and try to: open a project, play/pause preview, select a layer, and start a render — listening to what is announced. Transport controls, layer rows, and dialog buttons should be named; note anywhere you get stuck (a drawn viewer may announce little — record device/Android version beside your notes), and compare with the previous version if you can.
- [ ] Keyboard-only: complete create-comp → add layer → keyframe Position → save project → queue render (stopping before the system dialogs) with the keyboard alone; focus must be visible at every step and Escape must back out predictably.

### About screen, icon, and update message

- [ ] **About** shows the “unofficial community port” note and a working project link, and the version numbers match your test record.
- [ ] The app icon and name (“EffectCraft”) look right in the app drawer and recent-apps screen — no blank icon, never another Craft app's picture.
- [ ] If a newer release exists and you are online, at most **one** unobtrusive update message appears after opening the app; dismissing or snoozing it ("remind me in 3 days") stops it nagging during that test session, tapping it opens the releases page, and offline it stays silent (optional model downloads in section 12 are separate and only start when you confirm them).
- [ ] In **Settings → Apps → EffectCraft → Permissions**, the app asks only for things it clearly needs (files/media/storage, audio/microphone only if a feature you use needs it, and internet only for update checks and the optional model downloads you confirm). If anything new appears compared with the last version, ask us what it is for before you mark “Ready to release: Yes”.

---

## Things that have broken before — always give these a quick try

These have reached users in earlier releases. They are covered in the sections above,
but re-check them even on a rushed Quick-check run:

- EffectCraft **crashed on opening on Android 16**, or opened to a **permanent black screen** on some devices/graphics chips while every other Craft app launched fine.
- The app **opened automatically minimized/unusable**, so nothing could be clicked until it was expanded.
- **Importing media did nothing** — no footage could be added at all (every import refused/unavailable in one build), and image import specifically failed in another.
- **Effects and Animation Presets did nothing when tapped** on touchscreens — the row highlighted, nothing was ever applied (tapping the already-selected row is the case to re-try).
- **Drag and drop** from other apps, from the media browser, or multiple files at once silently failed or kept only the first file.
- Footage playback **stuttered on long-GOP clips** (same stall spots every loop) while scrubbing was smooth; heavy clips **froze on single frames** during preview.
- Starting a preview/render and then **closing the app or project hung the shutdown/export cleanup**, leaving the next launch compromised.
- Optional model downloads (Roto Brush/Face Tracking) failed with a **missing downloader dependency error** instead of downloading or explaining themselves.
- Buggy **Bluetooth/wired mouse clicks that didn't register** on menus, buttons, and timeline objects; **right-click acting as left-click** on Samsung (Android 16 / One UI 8).
- Combining **pinch-zoom and pan** in one gesture felt stiff/separate; touch-dragging selections and keyframes landed imprecisely.
- The **new/open screens were scaled too big or menus cut off** in small/desktop windows (Chromebook/Google Book, DeX), and **taps landed below** visible buttons in windowed mode until maximized.
- **Dark/light and language choices saved but didn't apply** after reopening; interface sizing was missing or tiny on some devices.
- The new version **wouldn't install over the old one on Android 11**, or was refused by third-party installers over signing problems.
- A **saved project reopened with black/missing layers** even though its media files were untouched on the device.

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
include real document passwords or real video contents in a log.

1. **Install or update the CI build from the computer** (instead of tapping the file):
   ```sh
   adb install -r path/to/effectcraft-ci.apk
   ```
2. **Capture a log of the problem:** clear the old entries, reproduce the problem,
   note the time it happened, then stop the capture with Ctrl-C:
   ```sh
   adb logcat -c
   adb logcat > effectcraft-logcat.txt
   ```
3. **Screenshot from the computer** (optional): `adb exec-out screencap -p > screen.png`
4. **Close EffectCraft completely** (some checks use this; it keeps saved data):
   `adb shell am force-stop com.artcraft.effectcraft`
5. **Start EffectCraft's data completely fresh — only if we ask:**
   `adb shell pm clear com.artcraft.effectcraft`
   *Warning: this deletes settings, recent projects, presets, and recovery copies.*

**What to look for in EffectCraft logs:** search the log file around the time you noted
for `effectcraft`, `error`, `failed`, and the test file's name — especially lines about
importing media, preview playback freezes, project saving, or render/export errors at
exactly the moment they happened. When we ask for logs, put `effectcraft-logcat.txt` in
the same zip as your completed checklist (see handbook) and write beside the affected
checklist line the date and time the problem happened, so we can find it in the log.
