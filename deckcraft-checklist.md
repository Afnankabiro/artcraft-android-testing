# DeckCraft checklist

Use this with the [Tester handbook](tester-handbook.md) — it explains how to edit
this file, how to download CI builds from GitHub, how to send your finished checklist
back to us, and lists the checklists for our other apps (see
[Checklists in this folder](tester-handbook.md#checklists-in-this-folder)). This file
only covers **DeckCraft**: making and editing slide decks, slide masters and layouts,
themes, shapes and connectors, text, pictures/tables/charts/media, transitions,
animations, the slide show and presenter view, opening and saving `.pptx` files, and
exporting PDF/PNG/JPEG — plus the phone-specific bits around them (swipe gestures,
Bluetooth clickers, projectors and TVs, on-screen keyboard, file-choosing screens,
turning the phone, and so on).

Fill in the test record below first, then work through the checklist in a Markdown
editor — tick a box by changing `[ ]` to `[x]` (handbook:
[“Editing the checklist”](tester-handbook.md#editing-the-checklist)). If anything
goes wrong, write what happened beside that line — no separate report is needed. For
anything involving deck files, put the sample file(s) you used in your zip (see handbook).

## Your test record — fill this in first

| | |
|---|---|
| Your name | |
| Date | |
| CI build tested (the name or date we gave you) | |
| DeckCraft version shown in About (if shown) | |
| Device (model + Android version) | |
| Installed fresh, or over the previous version? | |
| Quick check, Full check, or Extra checks? | |
| Anything else about how you tested (pen, mouse, real keyboard, keyboard app, clicker, external display — only if relevant) | |
| **Ready to release?** Yes / No | |

**Files to have ready** — this repo has no DeckCraft sample folder yet, so make your
own test files (made-up content only — see the handbook):

- A `.pptx` deck with a title slide, a bulleted list, a picture, a table, a chart and
  speaker notes — make it in PowerPoint, Google Slides, LibreOffice Impress or any
  office app on a computer.
- A bigger deck (50+ slides, pictures on most of them) — only needed for the Full check.
- A damaged `.pptx` — truncate a copy of a deck partway through, or rename a `.zip`
  file to `.pptx`.
- An old `.ppt`, `.odp` or `.key` file, if you have one — optional, see section 5.
- Pictures: any photos you may use, or the PhotoCraft samples in this repo
  (`samples/photo-great-wave.jpg`, `samples/portrait-pearl-earring.jpg`).
- A short video and audio clip for media slides — the FilmCraft samples in this repo
  work (`samples/filmcraft/clips/`, e.g. `clip-a-720p25.mp4`; `samples/filmcraft/audio/`).
- A font file (`.ttf` or `.otf`) you are allowed to use, to drop into the phone's
  `Fonts` folder — for section 7.

**Not in DeckCraft — don't report these as bugs:**

- DeckCraft is **in alpha, heading for beta**. If something the desktop app has is not
  in your Android build, check the About screen or the release notes, and write
  “Not in this version” instead of ticking a fail.
- Opening and saving `.pptx` is what this app promises; PDF, PNG and JPEG are exports.
  `.ppt`, `.odp` or `.key` files are **not guaranteed** — if your build does not offer
  them, note it rather than fail the check (section 5). If your build *does* offer one,
  test it.
- Anything that worked in the previous version you tested and now fails or is missing
  **is** a bug, even in alpha — report it.

## Quick check — about 20 minutes, every new version

The point of a new version is to catch “it worked yesterday”. Do these first; if
everything here passes, a full re-test is usually not needed.

- [ ] 1. **Install over the version you last tested, then open DeckCraft.** It should
  come up on its own start screen — the File tab's Backstage Home with your recent
  files and a way to start a new deck — not an empty deck and not someone else's file.
  The interface should be a comfortable size on a phone (canvas apps start at 85%);
  nothing should be unreadably tiny or cut off. Settings you had (interface size,
  theme, language) should still be as you left them.
- [ ] 2. **Make a new deck and add slides.** Create a blank deck (or pick a template
  if one is offered). Add a slide from a layout, and type into the title and body
  placeholders with the on-screen keyboard. The typed text should pick up the layout's
  formatting (font, size, colour) without you setting anything.
- [ ] 3. **Format text.** Select text and make it bold and italic (ribbon buttons and
  Ctrl+B / Ctrl-I on a real keyboard). Change the font family and size from the font
  list. Your changes should apply and survive Undo.
- [ ] 4. **Insert a picture.** Add one of your photos to a slide. Drag it to move it
  with a finger, resize it with a corner handle, and crop it. It should stay sharp
  enough to recognise and not disappear off the slide.
- [ ] 5. **Draw shapes and connect them.** Insert a preset shape (e.g. a rectangle)
  and another (e.g. a circle). Add a connector between them, then drag one shape away
  — the connector should stay glued to both shapes and follow.
- [ ] 6. **Slide show with a transition and a swipe.** Give a slide a transition
  (including Morph if your build offers it) and an entrance animation to some text.
  Start the full-screen slide show: the show should cover the whole screen (no system
  bars sitting on top), a swipe should advance slides, and Back or Esc should end the
  show and return to editing without losing the deck.
- [ ] 7. **Presenter view and timings.** Start the show in presenter view (if your
  build offers it on the phone): you should see your notes and the next slide. Record
  a rehearsal timing, stop, and check the timing was kept for that slide.
- [ ] 8. **Save in place.** Save a new deck through the file picker once — it should
  land with a `.pptx` extension (added for you if you did not type one). Then edit it,
  press Save again: it must **overwrite the same file** without asking Save As and
  without making a numbered copy like `deck (1).pptx`.
- [ ] 9. **Export.** Export the deck to PDF — including the notes-pages or handout
  option if your build offers it — and open the PDF in any viewer: slides (and notes,
  if you chose them) should be there, laid out like the deck. Export one slide as PNG
  and as JPEG and open both images.
- [ ] 10. **Open a deck from another app.** Use **Open with** (or Share) from your
  file manager to open one of your `.pptx` files in DeckCraft. Edit it, save, and open
  it again in the app you made it with: the content should be intact.
- [ ] 11. **Recent files.** The decks you opened and saved should be listed on the
  Backstage Home and reopen from there. Close DeckCraft completely (force stop) and
  reopen: the list should still be there.
- [ ] 12. **Autosave and recovery.** Edit a deck, then force stop DeckCraft while it
  is still open (Settings → Apps → DeckCraft → Force stop). Reopen: your recent edits
  should be restored or offered for recovery — not silently gone.
- [ ] 13. **A damaged deck.** Open your damaged `.pptx`. DeckCraft should say clearly
  that the file could not be opened (or what it could salvage), stay alive, and leave
  any deck you already had open untouched.
- [ ] 14. **Fonts.** The font list should contain your phone's system fonts, and a
  font you dropped into the phone's `Fonts` folder should appear there too. Type some
  text in a font that is not installed: it should fall back to something readable, not
  show empty boxes. (DeckCraft missed system and user fonts before — check this every
  version.)

## Full check — first test of a version, or after any change to file handling, the
## slide show, fonts, or the input stack

Do the Quick check first. Then work through each section in order. If you have a
tablet, DeX dock, pen, Bluetooth clicker or a projector/TV to hand, do the matching
“Extra checks” too.

### 1. Starting DeckCraft

- [ ] Fresh install (uninstall the old one first, if this is a first test): the first
  launch should ask for the permissions it needs (e.g. all-files access when you open
  or save a file), and the request should take you to the right Android screen — not
  fail silently or crash.
- [ ] First launch with no decks: you should land on the File tab's Backstage Home
  with a clear way to start a new deck — not an empty canvas and not a crash.
- [ ] Update over the previous version: your decks, settings, recent files and any
  recovered work should still be there afterwards.
- [ ] Open DeckCraft once more after a reboot: it should start normally and the recent
  files should still be listed.
- [ ] Put the phone in airplane mode and open a deck from local storage: nothing
  should hang waiting for the network, and offline editing/saving should work.

### 2. Decks, slides and their life cycle

- [ ] **New deck:** create one; add slides from different layouts; delete a slide;
  duplicate a slide; drag slides to reorder them (the slide sorter view, if offered,
  should agree with the order in the editor).
- [ ] **Sections:** group slides into sections (if offered); rename and reorder
  sections; the sorter and the slide list should update everywhere consistently.
- [ ] **Save in place:** edit an existing deck opened from a file, press Save — it
  must overwrite that same file, not open Save As and not create numbered copies.
- [ ] **Save As:** save a copy under a new name; both files should exist and open
  separately; the new name should keep its `.pptx` extension.
- [ ] **Extension handling:** save a deck when the name has no extension — `.pptx`
  should be added. Renaming the file outside the app (file manager) and reopening it
  should still work.
- [ ] **Renamed or moved outside:** move a deck to a different folder with the file
  manager, then open it from there; save; the change should go to the moved file.
- [ ] **Multiple decks:** open two decks (in separate windows/tabs if your build
  supports it, or one at a time) and switch between them: each should keep its own
  unsaved edits, and saving one must not touch the other.
- [ ] **Close with unsaved changes:** make an edit, then close the deck/app: DeckCraft
  should ask to save (or say recovery is on) — never discard silently.
- [ ] **Notes and comments:** add speaker notes to a slide and a comment (if offered);
  both should survive save, reopen and export to PDF notes pages.
- [ ] **Very big deck:** open your 50+ slide deck: scrolling, slide switching and
  editing should stay usable (slow is a bug worth reporting, frozen is worse).

### 3. Choosing files (the Android file screens)

DeckCraft uses Android's own file screens — the same picker you see in other apps.
Test them as part of DeckCraft, not as a separate app:

- [ ] **Open / Save As from the Backstage:** use DeckCraft's own Open and Save As.
  The picker should show your folders, let you navigate, create a folder and pick a
  file. Picking a file should return to DeckCraft with that deck loaded (or saved).
- [ ] **Recent / search tabs:** if your picker has “Recent” or a search box, opening a
  recent `.pptx` from there should work, and searching for your deck's name should find it.
- [ ] **Back / cancel:** press Back or Cancel in the picker: DeckCraft should stay
  open with your deck as it was — no crash, no lost edits.
- [ ] **Different picker apps:** if your phone offers more than one file screen (the
  system one, a manufacturer's, Files by Google…), test Open and Save in each you can
  switch to.
- [ ] **SD card / USB drive:** if your phone supports one, open a deck from and save a
  deck to it through the picker.
- [ ] **Permission denied:** if the picker asks for a permission you decline, DeckCraft
  should explain and stay usable — not crash or show an empty error.

### 4. Opening files from other apps, sharing, drag-and-drop

- [ ] **Open with:** from your file manager or email app, **Open with** a `.pptx` in
  DeckCraft (DeckCraft should appear in the list for `.pptx` files). It should open the
  right deck, not a blank one.
- [ ] **Share in:** Share a `.pptx` from another app to DeckCraft: it should arrive as
  an import/open, and you should be able to edit and save it.
- [ ] **While DeckCraft is already running:** with DeckCraft open on a deck, open a
  second `.pptx` from another app. DeckCraft receives files through its import inbox —
  the new deck should appear without losing the deck you were working on, and the
  Back button should take you back to it, not kill the app.
- [ ] **Several files at once:** share two or more `.pptx` files at once (if the share
  sheet allows): each should arrive as its own deck, or DeckCraft should say clearly
  what it can and cannot do — no silent drop.
- [ ] **Drag-and-drop (tablet/DeX/mouse):** drag a `.pptx` from the file manager onto
  DeckCraft (windowed mode): it should open the deck. Drag a picture from the file
  manager onto a slide: it should insert (or be clearly refused — both are OK, silence
  is not).

### 5. File types

DeckCraft opens and saves `.pptx` and exports PDF, PNG and JPEG. Test each format your
build actually offers; for anything it does not offer, write “Not in this version”.

- [ ] **`.pptx` round trip:** open a deck made by another program (PowerPoint, Google
  Slides, LibreOffice Impress), check slides/text/images/notes look right, save, and
  reopen in both DeckCraft and the other program.
- [ ] **Old `.ppt`:** if your build offers it, open one and save; note how faithful it is.
- [ ] **`.odp` / `.key`:** only if your build offers them (it is not promised — see
  “Not in DeckCraft” above).
- [ ] **Export PDF — slides:** export; the PDF should have one page per slide in order.
- [ ] **Export PDF — notes pages / handouts:** if offered, export both; notes should be
  readable next to/below the right slides, and handouts should show the right slides per page.
- [ ] **Export PNG / JPEG:** export a slide (all slides or the selected one, as offered);
  the image should show the slide as it looks in the editor, at a sane resolution.
- [ ] **Print (if offered):** if DeckCraft offers printing, send a deck to the Android
  print screen (PDF printer or a real one): the output should match the export, not a
  black or blank page.

### 6. Slide masters, layouts, themes

- [ ] **Masters and layouts:** open the slide master view (if offered): layouts should
  have placeholders that inherit formatting. Change something on the master (e.g. the
  title font/colour) and check existing slides that use it update, while slides with
  manual overrides keep theirs.
- [ ] **Layouts:** apply a different layout to a slide; the placeholders should change
  but the content should move into the matching placeholder, not vanish.
- [ ] **Themes:** apply a second theme to the whole deck (or one section): colours and
  fonts should follow; undo should bring the first theme back cleanly.
- [ ] **New slide from layout:** adding slides repeatedly from the same layout should
  stay consistent — same placeholder positions and formatting every time.

### 7. Text editing and formatting

- [ ] **In-place editing:** tap into a placeholder or text box and edit: the on-screen
  keyboard should appear reliably (tap the text box again if it does not), typing
  should land where the cursor is, and Backspace/delete should work at the start and
  end of lines.
- [ ] **Font and paragraph formatting:** bold/italic/underline, font family and size,
  colour, alignment, line and paragraph spacing — each should apply to the selection
  and survive Undo/Redo.
- [ ] **Bullets and numbering:** create both; change levels (indent/outdent); the
  numbers/bullets should renumber correctly when slides are reordered or inserted.
- [ ] **Columns:** split a text box into columns (if offered) and back; text should
  reflow, not overflow the box.
- [ ] **Autofit:** type more text than fits: the box should shrink text or offer the
  autofit behaviour — text should not spill silently off the slide.
- [ ] **Copy/paste text:** cut, copy, paste within a deck and between two decks; paste
  should keep or drop formatting in a predictable, documented way (whatever it does,
  it must not corrupt the deck).
- [ ] **Non-Latin and long text:** type Arabic, Hebrew, Devanagari, Chinese, Japanese,
  Thai, Cyrillic and Greek text (you can copy these): it should render, cursor and
  Backspace should behave, and it should survive save/reopen. Do the same with a very
  long paragraph in a small box.
- [ ] **Fonts you added:** with a font in the phone's `Fonts` folder (see Files to have
  ready), it should appear in the font list and render. Uninstalling it later should
  make text fall back cleanly, not show boxes.
- [ ] **Undo/Redo across edits:** undo should step back through typing, formatting,
  shape moves and slide inserts in order — including after a save.

### 8. Shapes and drawing

- [ ] **Preset shapes:** insert several presets (rectangle, ellipse, arrow, star…);
  resize, rotate, flip; adjust handles on shapes that have them should change the shape
  live (e.g. corner radius, arrow head).
- [ ] **Connectors:** add connectors between shapes and drag the shapes around — the
  connector endpoints should stay glued and follow.
- [ ] **Freeform:** draw a freeform/ink line with a finger or pen; it should follow the
  stroke and be editable (move/delete) afterwards.
- [ ] **Merged shapes:** combine/union two shapes (if offered); the result should be one
  shape with the combined outline, and Undo should separate them again.
- [ ] **Fill, line, effects:** set a gradient fill, a solid fill, an outline, a shadow
  and a glow; each should preview live and survive save/reopen.
- [ ] **Arrange:** bring to front / send to back, align and distribute several shapes;
  grouping (if offered) should move shapes as one and ungroup cleanly.
- [ ] **Selection:** tap-select, tap-and-hold or double-tap for the context menu
  (cut/copy/paste/delete), multi-select by dragging a marquee (if offered).

### 9. Adding content: pictures, tables, charts, audio, video

- [ ] **Pictures:** insert a photo; crop it; apply a correction (brightness/contrast or
  whatever your build offers); resize; the picture should stay sharp and in place after
  save/reopen. Insert a picture with transparency (e.g. `samples/transparent.png`) and
  check the slide shows through.
- [ ] **Tables:** insert a styled table; add/remove rows and columns; edit cells; apply
  a table style; text in narrow cells should wrap, not overflow.
- [ ] **Charts:** insert a chart (if offered); edit its data; the chart should redraw;
  the chart on the slide should match the data, and survive save/reopen.
- [ ] **Audio:** insert an audio clip; it should show an icon/marker; play it in the
  slide show (or edit mode, as designed) and stop; set any start/trigger options your
  build offers.
- [ ] **Video:** insert a short video clip (FilmCraft samples work); play/pause/seek in
  the slide show if offered; the video should not freeze the editor or the show.
- [ ] **Object panel/layers (if offered):** the list of objects on a slide should match
  what is on the slide; rename/hide/lock should behave; selecting from the list should
  select on the slide.

### 10. Presenting: transitions, animations, slide show, presenter view

- [ ] **Transitions:** apply each transition your build offers, including **Morph**
  between two slides that share an object: the transition should play in the show and
  look continuous, not jumpy.
- [ ] **Animations:** add an entrance/emphasis/exit animation to text and shapes; set
  the order and trigger (on click / with previous); play the show and check the order.
- [ ] **Motion paths:** draw a motion path for a shape (if offered); it should follow
  the path during the show and be editable afterwards.
- [ ] **Full-screen slide show:** start it: it should be truly full screen (immersive —
  no system bars overlapping content), swipe should advance/retreat, tap and keyboard
  arrows/Page Up-Down (real keyboard) should work too, and Esc/Back should end it and
  return to the same slide you were editing.
- [ ] **Presenter view:** on the phone (and a second screen if you have one — see Extra
  checks): current slide, next slide, notes, timer and elapsed time should show; the
  audience screen should show only the slide.
- [ ] **Rehearsed timings:** record timings for several slides; run the show with
  timings: slides should advance by themselves at the recorded times; stop rehearsing
  and the manual show should ignore them (or your build's documented behaviour).
- [ ] **Slide show settings:** loop continuously (if offered), black screen during the
  show (B or . key, if offered), custom show/range (if offered).
- [ ] **Show from any slide:** start the show from a middle slide; it should start there.

### 11. Fingers, pen, mouse, touchpad, real keyboard

- [ ] **Touch:** tap to select, tap-and-hold for the context menu, drag to move,
  two-finger pinch to zoom/pan the slide canvas, swipe in the show (section 10).
  Nothing should select or move when you only meant to scroll.
- [ ] **Pen (if you have one):** pen should draw/select more precisely than a finger;
  palm resting on the screen should not draw or erase; pen hover (if supported) should
  preview.
- [ ] **Mouse/trackpad (if you have one):** left-click selects, right-click opens the
  context menu (**check this carefully — right-click has registered as left-click on
  Android 16/One UI and DeX before**), wheel scrolls the canvas, click-and-drag moves
  shapes; the pointer should be visible over the deck.
- [ ] **Hardware keyboard:** connect one: shortcuts should work — Ctrl+S save, Ctrl+Z/Y
  undo/redo, Ctrl+B/I/U, Ctrl+C/X/V, arrow keys to move the selected slide/shape,
  Enter/F2 to edit text (whatever your build documents). Numbers, symbols and the
  minus key should type correctly.
- [ ] **Keyboard connect/disconnect:** plug and unplug a keyboard/mouse (or connect and
  disconnect Bluetooth) several times while a deck is open: DeckCraft must not crash or
  lose edits — this has broken before.
- [ ] **DeX / desktop mode (if you have one):** in a DeX window: the ribbon and panels
  should lay out correctly at desktop window sizes; resizing the window should not
  strand controls off-screen; the window close (X) with unsaved edits should ask.

### 12. Clipboard and cross-app paste

- [ ] **Copy/paste within DeckCraft:** copy a shape, text and a picture; paste them
  back; positions should be sane (offset, not exactly on top, unless that is the
  documented behaviour).
- [ ] **Paste from other apps:** copy text from the browser/notes and paste into a
  placeholder; copy an image from a gallery app and paste onto a slide.
- [ ] **Copy out:** copy a slide's text (and a shape, if supported) and paste into
  another app; it should arrive as text/image, not garbage.
- [ ] **Clipboard panel:** if your keyboard app has a clipboard history, pasting older
  entries should still work in DeckCraft.

### 13. Printing and exporting

(Quick versions are in Quick check 9; here the detail.)

- [ ] **PDF export sizes:** export slides, notes pages and handouts (as offered) and
  check page count, order and layout in a PDF viewer; zoom in — text should be vector
  (crisp), not a blurry picture, unless the slide is full-bleed imagery.
- [ ] **PNG/JPEG export quality:** export at the highest option offered; check
  resolution and that transparency (if any) becomes the documented background (JPEG
  has none).
- [ ] **Export while a show/recent edits are pending:** export right after editing
  without saving: the export should contain your latest edits (or prompt to save first)
  — not an older version of the deck.
- [ ] **Watch the screen during save/export:** in other Craft apps, saving/exporting has
  made the screen go black or bounced to the system UI before. If anything like that
  happens here, note the exact moment and include it in your report.

### 14. Settings that should stay changed

Change each of these, quit DeckCraft completely, and reopen: it should still be set.

- [ ] Interface size (File → Options → Interface size, or wherever your build keeps it).
- [ ] Theme (light/dark) and accent, if offered.
- [ ] Language (if your build offers one) — including a right-to-left language.
- [ ] Autosave/recovery settings (interval, “recover on launch”, if offered).
- [ ] Default export options (format, folder, if offered).
- [ ] Recent-files list clearing (if offered) — and that clearing does not delete decks.

### 15. Autosave and crash recovery

- [ ] **Background autosave:** edit a deck, leave it open, and wait (DeckCraft flushes
  changes on a timer and when it loses focus): after a force stop, your edits should be
  there — check by reopening the file from the file manager on a computer, if you can.
- [ ] **Force stop mid-edit:** force stop while typing/moving shapes; reopen: recovery
  should offer the latest state (see Quick check 12).
- [ ] **Two dirty decks:** if your build supports multiple decks, make edits in both,
  force stop, reopen: both should recover (or both should clearly say what was lost).
- [ ] **Clean quit:** with no unsaved changes, quit and reopen: no recovery prompt
  should appear for a deck you saved.
- [ ] **Recovery copies do not pile up:** after several crash-recovery rounds, the
  recovery store should not grow without bound or offer the same old state repeatedly.

### 16. Windows, displays, life cycle, performance, problem files

- [ ] **Turning the phone:** rotate mid-edit and mid-slide-show: the deck should reflow
  (or letterbox) correctly; the show should not drop slides; unsaved edits survive.
- [ ] **Split screen / freeform:** run DeckCraft in split screen (and next to a video
  app): edits, the show and the picker should all work; backgrounding during the show
  should pause cleanly.
- [ ] **Phone calls and other interruptions:** take a call (or start a timer/notification)
  while editing: DeckCraft should resume without losing the deck.
- [ ] **Back button:** press Back through: picker → editor → Backstage → exit. It should
  never skip a step, close with unsaved changes silently, or exit on the first press
  from the start screen.
- [ ] **Maximum text size:** set the system font/display size to maximum: the ribbon,
  panels and placeholders should remain usable (nothing critical off-screen).
- [ ] **Low storage / read-only folder:** if you can, try saving when storage is nearly
  full or to a read-only location: DeckCraft should report clearly, keep your edits in
  memory, and not corrupt the deck.
- [ ] **Problem files:** open the damaged `.pptx` (Quick check 13), a `.pptx` that is
  actually a renamed `.zip`, a zero-byte `.pptx`, and a deck with a very long slide name:
  each should be handled with a clear message, no crash, no data loss elsewhere.
- [ ] **ANR watch:** if DeckCraft says “wait or close”, note exactly what you were doing
  (which slide, which file, what action) and the time — include it in your zip.
- [ ] **Performance:** scrolling a 50+ slide deck, inserting pictures, playing the show
  with animations/media: it should stay responsive; note any freeze longer than a
  couple of seconds and what triggered it.

## Extra checks — only if you have the gear (or we ask)

- [ ] **External display (projector/TV via USB-C HDMI or Miracast):** presenter mode
  should put the slide show on the big screen and presenter view (notes, next slide,
  timer) on the phone; unplugging the cable mid-show should return the show to the
  phone cleanly. This is a headline Android feature of DeckCraft — test it if you can.
- [ ] **Bluetooth presentation clicker:** pair a clicker/presenter remote: next/previous
  slide should work in the show, and the “black screen”/start-stop key (if it has one)
  should do its job.
- [ ] **Tablet/large screen:** the slide sorter, ribbon and panels should use the extra
  width sensibly; the show should fill the tablet screen.
- [ ] **TalkBack / accessibility:** with TalkBack on, slides, placeholders and ribbon
  buttons should be focusable and readable; the slide show should not trap TalkBack.
- [ ] **Keyboard-only navigation:** with a real keyboard and no touch: move between
  placeholders, open the ribbon menus, run the show and end it — all without a pointer.
- [ ] **About screen:** the version shown should match the build we gave you; the
  credits/licences screen (if offered) should open.
- [ ] **App icon and shortcuts:** the launcher icon should be the DeckCraft icon (an
  orange presentation board); a shortcut to DeckCraft from the home screen should open
  it normally; long-press shortcuts (if any) should work.
- [ ] **Update messaging:** if your build shows an “update available” or channel message,
  it should be accurate and dismissible.

## Things that have broken before

Real problems from earlier versions and sibling Craft apps — worth an extra look on
every build, especially after changes to fonts, the file picker, the slide show or the
input stack:

- **Fonts not discovered.** DeckCraft missed Android system fonts and fonts in the
  phone's `Fonts` folder — the font list came up short and text fell back to boxes.
  Fixed in a recent release; check Quick check 14 and section 7 every time.
- **Starting in the wrong place.** Craft apps used to open into an empty document
  instead of their own start screen; DeckCraft should open on the File tab's Backstage
  Home. If you get a blank deck or someone else's file on launch, report it.
- **Tiny interface on phones.** Canvas apps used to start at a 150% interface size that
  shrank the work area; phones now start at 85%. If the slide canvas or ribbon is
  unreadably small (or huge) on first launch, check the interface-size setting.
- **Right-click acting as left-click.** On Android 16 / One UI 8 and on Samsung DeX,
  right-click registered as left-click across Craft apps, so context menus never
  opened. Re-test right-click (section 11) on those systems.
- **Crash on keyboard/mouse connect or disconnect.** Plugging in or unplugging a
  hardware keyboard or mouse crashed apps in an earlier release. Section 11 covers it —
  do it several times.
- **Soft keyboard misbehaving.** The on-screen keyboard used to appear only sometimes,
  flash, or eat typed text (fixed a while back, but it is the single most-used input
  path in a presentation app). If typing misbehaves anywhere, note the keyboard app and
  version you used.
- **Files shared in while running not arriving.** DeckCraft receives files from other
  apps through an import inbox; in the past, sharing a file while the app was open did
  not always surface it. Section 4 covers the “already running” case.
- **Slide show not truly full screen.** An immersive-mode fix landed for Craft apps;
  if system bars sit on top of the show, or the show exits on the first Back press in
  a weird way, note exactly what you see (section 10).
- **Save/export blackouts.** Saving or exporting has made the screen go black or
  bounced to system UI in sibling apps. Watch the screen during saves and exports
  (section 13) and report the exact moment.
- **Numbered copies on save.** In one sibling app the first save after opening a file
  created `file (1).ext` instead of overwriting. Quick check 8 covers in-place saving —
  if you see numbered copies, that is the bug.

## Advanced help — only if we ask you for it (you can skip this)

Most testers never need this section. If we ask you for a **log** — a diary the app
writes to itself while it runs — you will need a computer. Logs can contain file names
and paths, so remove anything private before sending them to us.

Turn on **Developer options** and **USB debugging**
(**Settings → System → Developer options → USB debugging** — on many phones you first
tap **Build number** seven times in **Settings → About** to reveal Developer options).
Accept the “Allow USB debugging?” prompt on the device when you connect it.

Only do these steps when we ask, and only with made-up test files: logs can contain
file names and paths, so remove anything private before sending one to us, and never
include real deck contents or real passwords in a log.

1. **Install or update the CI build from the computer** (instead of tapping the file):
   ```sh
   adb install -r path/to/deckcraft-ci.apk
   ```
2. **Capture a log of the problem:** clear the old entries, reproduce the problem,
   note the time it happened, then stop the capture with Ctrl-C:
   ```sh
   adb logcat -c
   adb logcat > deckcraft-logcat.txt
   ```
3. **Screenshot from the computer** (optional): `adb exec-out screencap -p > screen.png`
4. **Close DeckCraft completely** (some checks use this; it keeps saved data):
   `adb shell am force-stop com.artcraft.deckcraft`
5. **Start DeckCraft's data completely fresh — only if we ask:**
   `adb shell pm clear com.artcraft.deckcraft`
   *Warning: this deletes settings, recent files, and recovery copies.*

**What to look for in DeckCraft logs:** search the log file around the time you noted
for `deckcraft`, `error`, `failed`, and the deck's file name — especially lines about
opening/saving/exporting `.pptx` files, slide-show or presenter-mode problems, font
loading, or import-inbox arrivals at exactly the moment they happened. When we ask for
logs, put `deckcraft-logcat.txt` in the same zip as your completed checklist (see
handbook) and write beside the affected checklist line the date and time the problem
happened, so we can find it in the log.
