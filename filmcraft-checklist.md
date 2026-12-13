# FilmCraft checklist

Use this with the [Tester handbook](tester-handbook.md) — it explains how to edit
this file, how to download CI builds from GitHub, how to send your finished checklist
back to us, and lists the checklists for our other apps (see
[Checklists in this folder](tester-handbook.md#checklists-in-this-folder)). This file
only covers **FilmCraft**: importing clips, cutting them together on a timeline,
playing and scrubbing smoothly, effects and color, sound mixing, titles and captions,
exporting finished videos, and the phone-specific bits around them (touch, pen, mouse,
real keyboard, turning the phone, and so on).

Fill in the test record below first, then work through the checklist in a Markdown
editor — tick a box by changing `[ ]` to `[x]` (handbook:
[“Editing the checklist”](tester-handbook.md#editing-the-checklist)). If anything
goes wrong, write what happened beside that line — no separate report is needed. For
anything involving media files, put the sample file(s) you used in your zip (see handbook).

## Your test record — fill this in first

| | |
|---|---|
| Your name | |
| Date | |
| CI build tested (the name or date we gave you) | |
| FilmCraft version shown in About (if shown) | |
| Device (model + Android version) | |
| Installed fresh, or over the previous version? | |
| Quick check, Full check, or Extra checks? | |
| Anything else about how you tested (pen, mouse, real keyboard, keyboard app — only if relevant) | |
| **Ready to release?** Yes / No | |

**Files to have ready** — most are already in **`samples/filmcraft/` in this repo**
(copy that folder, plus the still pictures in the parent `samples/` folder, to your
test device; see [`samples/filmcraft/README.md`](samples/filmcraft/README.md)):

- `clips/clip-a-720p25.mp4` (main test clip), `clip-b-1080p30.mp4`, `clip-vertical.mp4`, `clip-60fps.mp4`, `clip-hevc.mp4`, `clip.webm`, `clip.mov`, `clip.avi`, `animated.gif`, and `real-motion.mp4`.
- `audio/music.wav`, `audio/tone.mp3`, `audio/identity.cube`, and `captions.srt`.
- Still pictures from the parent folder: `../photo-great-wave.jpg`, `../portrait-pearl-earring.jpg`, `../transparent.png`.
- Damaged copies in `corrupt/` (empty, cut-short, text-renamed, zip-renamed) — copy one to your device before using it.
- Useful extras if you have them: a short clip you recorded on your own phone, and a 4K clip. Otherwise write “Not tested” for those rows.

## Not in FilmCraft — please don't report these as broken

FilmCraft is still being built. Mark these **“Not in this version”**. They are only a
problem if they worked in the last version you tested, or if tapping where they should
be crashes the app.

- Opening Premiere projects (`.prproj`) — bring timelines over as FCP7 XML, AAF, or OTIO instead (section 15).
- Face-slimming/beauty face tools, and third-party plugins (no VST/OpenFX-style plugin hosting yet — opening an effects/audio-effects browser must not crash).
- Exporting HEVC/AV1 with the *software* encoder (HEVC export may only appear through a hardware encoder on some devices; if no HEVC export is offered, that is “Not in this version”, but an HEVC option that always fails is a problem).
- Camera RAW stills/video raw formats, and E-AC-3 audio.

Also, playback smoothness depends heavily on your device and clip size — a heavy clip
dropping frames on a modest tablet is expected to be *noted*, not automatically a
failure. It only stops a release if playback **freezes**, the picture goes **black while
the playhead moves**, sound and picture **drift apart**, or work is **lost** or an export
**produces an empty/corrupt file**.

---

## Quick check — about 20 minutes, every new version

- [ ] 1. Install the new version over the old one. Open FilmCraft: it opens without closing straight away, usable, with the Program monitor showing a picture (not black) and the timeline visible — at a size you can tap on this screen.
- [ ] 2. Import `clip-a-720p25.mp4` and `clip-b-1080p30.mp4`. Both appear in the Project/media bin with thumbnails and correct durations. (Importing alone does **not** put them on the timeline — that is normal, see step 3.)
- [ ] 3. Open (or create) a sequence. Drag clip-a onto track **V1**, then drag clip-b onto **V1 right after it** — both clips now play one after the other on the same timeline. Then drag a copy of clip-b onto **V2** above clip-a — the top clip covers what's below it.
- [ ] 4. Press Play. Picture and sound play together, the playhead and timecode move, and the Program monitor updates smoothly (not ~12 frames a second with jumps, and not frozen). Pause/Stop: picture and sound stop together.
- [ ] 5. Scrub: drag the playhead along the timeline. The Program monitor shows the frame under the playhead everywhere you drag — no black frames, no frozen picture left behind.
- [ ] 6. Tap the **mute button** (program/sound monitor): sound stops. Unmute: sound returns. (Headphones or speaker, whichever you are using — note which beside this line.)
- [ ] 7. Split clip-a with the razor/blade tool at the playhead, then Undo — the clip is whole again in one step.
- [ ] 8. Drag the edit point between clip-a and clip-b: the cut moves, the total timeline length changes sensibly (ripple), and Undo restores it.
- [ ] 9. Put a dissolve transition between clip-a and clip-b. Play across it — it crossfades smoothly, no black flash or jump.
- [ ] 10. Add a title: use the Type tool on the Program monitor, type a word (keyboard opens on tap), move/resize it, play — the title shows at the right place and time.
- [ ] 11. Put `music.wav` on an audio track under V1. Play: meters move, music is audible under the clip tone. Mute that track: music stops, clip tone continues.
- [ ] 12. Add a brightness/effects change to a clip (Effect Controls slider by touch or mouse): the Program monitor preview updates live as you drag.
- [ ] 13. Export as H.264 MP4: **one** file-choosing screen, progress bar that keeps moving to the end. Then find the exported file **outside the app** in Files/Downloads, open it in another player — correct clips in the right order, sound present, file is not empty.
- [ ] 14. Make an edit without saving (move a clip), wait 10 seconds, then close FilmCraft completely (handbook: Force stop). Reopen the project: your edit is still there (autosave/recovery) — or is offered back to you.

If any of these fail, that's a serious problem — see the handbook and tell us straight away.

---

## Full check

### 1. Opening FilmCraft

- [ ] First opening on this device is usable: panels, timeline tracks, and monitor controls are big enough to tap, nothing essential is squeezed off-screen, and the timeline height is workable. (A full computer layout shrunk unreadably onto a phone is a problem to report.)
- [ ] Installing the new CI build over the previous version completes without errors (including through Android's own installer) and keeps your projects, settings, and recent files. Note beside this line if you install through a third-party installer app instead.
- [ ] On Android 11 (if you have a device on it): installing over the previous version completes and FilmCraft opens. If you don't have an Android 11 device, write “Not tested”.
- [ ] Switch workspaces — Assembly, Editing, Color, Effects, Audio, Export (names where offered): each shows its panels without black/blank monitors, and switching back keeps your place, selection, and playhead position.
- [ ] With airplane mode on, FilmCraft still opens projects, imports local files, plays, edits, grades, mixes, and exports locally (nothing in this checklist needs the internet).
- [ ] Closing and reopening the app returns you to a usable state. Note which project/sequence comes back.

### 2. Projects, sequences, and the media bin (Project panel)

- [ ] **New project:** the settings you pick are honored — frame size (for example 1920×1080 or portrait 1080×1920), frame rate (25, 30, 60), and audio sample rate where offered. The empty timeline and monitors match those settings.
- [ ] **Import ≠ place (learn this flow):** imported clips land in the Project/media bin (with thumbnail, duration, and audio waveform where applicable) and **do not** jump onto the timeline by themselves. Opening a sequence and dragging a bin clip onto **V1** places it on that timeline (snapped, at the drop point); dragging a second clip to **V2** puts it on the second track **in the same sequence** — importing a second file must never silently create/open a different timeline instead. If a clip shows in the bin but cannot be dragged onto any track, or placement only shows a warning at the bottom with nothing happening, that is a problem: write beside this line the exact warning words.
- [ ] **Sequences:** create a second sequence, switch between sequences, and confirm each keeps its own clips/playhead. Nested sequences (a sequence used as a clip inside another) work if offered: editing the inner sequence reflects in the outer one.
- [ ] **Bin organization:** rename clips, sort bin by name/duration, search/filter the bin, and delete an unused clip from the bin (timeline clips using it are handled as the app describes — warned or unlinked clearly, never silently black).
- [ ] **Relink/offline media:** rename or delete a copy of a sample clip outside the app, then open the project — the clip is shown offline/missing clearly (red/offline appearance or message), and relinking it to the file restores picture and sound. A project that silently plays black where media went missing is a problem.
- [ ] **Save project:** one file screen, file lands where and named as you chose (`.fcproj`), and reopens after a full app restart with sequences, edits, effects, and markers intact. Saving an opened project overwrites it in place; Save As leaves the original untouched; automatic saves don't interrupt editing.
- [ ] **Recent projects** reopen after restart; a project whose file was moved/deleted fails politely.

### 3. Choosing files (the Android file screen)

Every one of these must bring you back to a working app — choosing a file, including
cancelling, must never close or freeze FilmCraft.

- [ ] **Browse buttons must actually open the file screen:** in Import Media, Open Project, Save/Save As, Export destination, Add Music/Sound, Import Captions/Subtitle, Import LUT, and folder-choosing buttons, tapping must bring up the Android file screen every time. If tapping does nothing at all, or the screen flashes and cancels by itself without you pressing Cancel, that is a problem — write beside this line which button it was, and try once more to check whether it happens every time.
- [ ] **Import several at once:** choose more than one clip (then, separately, a clip + an audio file + a still). Every file appears in the bin with correct thumbnail/duration — none silently goes missing, none imported twice.
- [ ] **Save / Save As / Export:** the screen starts with a sensible suggested name (and last-used folder where shown). Names with spaces, accents (for example `Résumé cut.mp4`), capitals, very long names, and brackets save correctly. Choosing a taken name asks before replacing it.
- [ ] **Cancel** in every kind of file screen returns you to the project exactly as it was — no half-imported clip, no altered sequence, no spinner forever.
- [ ] Turn the phone, or go to the home screen and come back, **while a file screen is open**. Coming back still finishes the job you started.
- [ ] **If no folders/files show, or a permission message appears:** FilmCraft must lead you to the Android permission screen, or **Settings → Apps → FilmCraft → Permissions** must offer the storage/media choice there. An unexplained empty file screen with no permission anywhere to allow is a problem.
- [ ] Importing from internal storage, an SD card (if you have one), and a cloud folder (if shown) each work; the imported media stays reachable after restarting the app and reopening the project.

### 4. Opening files from other apps, sharing, and drag and drop

FilmCraft should offer itself for video/audio/picture files: `.mp4`, `.mov`, `.mkv`, `.webm`, `.avi` and friends (full list in section 5).

- [ ] In your Files or gallery app, choose **Open with → FilmCraft** for `clip-a-720p25.mp4`, `clip.webm`, and a still picture. Each arrives in the Project bin (or opens as the app describes) ready to place on a sequence — not lost, not blank.
- [ ] Share one clip, then **several clips at once**, from gallery/chat/email to FilmCraft: all arrive in the bin. Sending files **while FilmCraft is already running** adds/imports them without needing a tap first, and never discards unsaved edits in the open project.
- [ ] **Drag and drop from another app** (split screen, from Files/Gallery/Chrome): dropping a clip onto the media bin imports it; dropping onto a timeline track places it there at the drop position. Dropping **several clips at once** imports/places **every one** — only the first arriving or only one file surviving a multi-drop is a problem. A visible “you can drop here” highlight/guide during the drag is a bonus; no highlight plus nothing happening on drop is a problem.
- [ ] **Drag and drop inside FilmCraft:** dragging a bin clip to the **Source monitor** loads it there for three-point editing (section 6); dragging from the **media browser** to the timeline works the same as dragging from the bin. A drag that vanishes (clip disappears on drop with no place/no message) is a problem — write beside this line from where to where you dragged.
- [ ] A damaged or unsupported file delivered any of these ways shows a clear in-app message; the current project is unharmed (section 18).

### 5. Media formats: import, play, edit, export, reopen elsewhere

For each row: import the sample, confirm bin thumbnail/duration look right, place it on a timeline, play several seconds (picture **and** sound where it has sound), then export a few seconds and reopen the export in another player/app. “Not in this version” is acceptable only where the format row says it may be absent; silent blanks, wrong durations, or crashes are problems anywhere.

| File | Import + play | Notes |
|---|---|---|
| `clip-a-720p25.mp4` (H.264 + AAC) | Plays with tone; 6 s | The everyday case — must be flawless |
| `clip-b-1080p30.mp4` (H.264 + AAC) | Plays; 1080p30 identified correctly (different size/rate/tone from clip-a) | Mixed-size timeline with clip-a (section 6) |
| `clip-vertical.mp4` (portrait 720×1280) | Plays upright, not rotated/squeezed | Portrait sequence + portrait export (§14) |
| `clip-60fps.mp4` (60 fps) | Plays; playhead/timecode advance at 60 fps timing | Smoothness separated from frame drops (§8, §18) |
| `clip-hevc.mp4` (HEVC + AAC) | Plays picture and sound (hardware decode on Android where available) | If it plays frozen/black, write device model beside this line |
| `clip.webm` (VP9 + Opus) | Plays picture and sound | WebM row |
| `clip.mov` (H.264 + PCM in QuickTime) | Plays picture and sound | MOV container row |
| `clip.avi` (MJPEG + MP3 in AVI) | Plays picture and sound | AVI row |
| `animated.gif` | Imports as an animated clip with motion, not a single frozen frame | GIF row |
| `real-motion.mp4` (real footage, H.264 + AAC) | Plays smooth real motion; scrubbing shows real frames | The “not a test pattern” playback check |
| `audio/music.wav` + `audio/tone.mp3` | Both import as audio usable on audio tracks | Audio-only row (§11) |
| Stills (`photo-great-wave.jpg`, `transparent.png` from parent `samples/`) | Import as still clips; transparency kept for the PNG | Still-clip default duration is as described in the app |

- [ ] **Your own phone recording** (if you have one): record a short clip on this device (including any “cinematic/high-frame-rate” mode you normally use), import and play it — picture/sound stay in sync, and scrubbing lands on the frame the timecode claims. Variable-frame-rate phone clips are a classic source of drift: leave the phone's built-in screen recorder out of this — use a camera clip.
- [ ] A clip with **no sound track** and a clip with **no picture track** (audio-only samples above) import without errors or phantom black video clips (audio-only on audio tracks, as labeled).
- [ ] Very short clip (trim a copy of clip-a to about half a second in any editor, or use the first frames via trim): imports, places, and plays its half second correctly.

### 6. Timeline basics: tracks, placing, moving, and linking

- [ ] **Tracks:** V2 sits above V1 (top video wins where they overlap — set V2 clip opacity to 50% and the clip below shows through); audio tracks A1/A2 below. Locking a track prevents editing it; targeting/patching (if your workspace shows track controls) routes insert/overwrite edits to the intended tracks.
- [ ] **Three-point editing:** open clip-b in the Source monitor, mark In/Out points, then **Insert** (`,` key or menu/button) pushes timeline clips right to make room, and **Overwrite** (`.`) lays the marked range over existing clips — at the playhead, on the patched/target tracks, exactly the marked source range.
- [ ] **Lift vs Extract:** Lift (menu/`;`) removes a marked range leaving a gap; Extract (`'`/Shift-; where shown) removes it and closes the gap. Both undo in one step.
- [ ] **Moving clips:** drag a clip along its track (snapping to neighbors/playhead if snapping is on), to another track, and to an empty area — it lands where dropped, with no unintended ripple/gap changes. Dragging a clip so it overlaps a clip on the same track either prevents the overlap clearly or overwrites as labeled — never leaves both half-visible/corrupt.
- [ ] **Linked selection & sync locks:** a video clip's linked audio moves/trims together when linked selection is on; turning it off lets you move picture alone. With a track's sync lock on, ripple operations don't shift that track's clips out of sync.
- [ ] **Copy/paste:** copy a clip (with its linked audio) and paste it later in the timeline / into another sequence — it lands at the playhead as a whole, pasted as expected; **Paste Insert** pushes existing clips instead of overwriting. Copy/paste **between projects** (two projects open over time) keeps the clip usable if its media is reachable.
- [ ] **Ripple delete & close gap:** deleting a clip with ripple closes the hole and shifts later clips left; choosing “close gap” on an empty space pulls later clips back. Durations/readouts agree with the timecodes.
- [ ] **Markers:** add a marker at the playhead (name/color/duration as offered), jump to it from the markers list, and confirm named markers travel with the sequence after save/reopen. (Extra: export markers as CSV — section 15.)
- [ ] **Add edit (cut) points:** split at the playhead on the selected track, and on all tracks if offered — linked audio splits at the same frame. Each split is one undoable step.
- [ ] **History panel:** every edit above appears as a named step; clicking an earlier step returns the timeline to that state, and Undo/Redo buttons walk it step by step.

### 7. Trimming tools

- [ ] **Razor/blade:** click a clip to cut it exactly there; the two halves trim independently afterwards; Undo rejoins conceptually (one step back).
- [ ] **Ripple trim:** dragging a clip's head/tail with ripple moves the edit and shifts everything after it — total duration readout changes by the trim amount, later clips stay in order with no gaps/overlaps.
- [ ] **Roll trim:** dragging the edit point between two clips moves the cut — one clip grows, the next shrinks by the same amount, total duration unchanged.
- [ ] **Slip:** dragging a clip's picture (slip mode/tool) changes its source In/Out while its timeline position/duration stay fixed — the **Slip Monitor** (where shown) previews previous-clip-out / new-in / new-out / next-clip-in as you drag. Slip a clip to its very start/end of source media: it stops at the media edge instead of showing black or wrapping.
- [ ] **Slide:** dragging with slide moves a clip and its neighbors together — the gap before/after trade places, total duration unchanged.
- [ ] **Rate stretch** (if offered): stretching a clip longer plays it slower. (Audio pitch behavior — chipmunk/normal — is as the app labels it; note what you hear beside this line.)
- [ ] **Keyboard trimming:** step the playhead to an edit point and nudge it a frame at a time (Alt+Left/Right, ×5 with Shift, where offered); **Q/W** ripple-trim the clip start/end to the playhead; **E** extends the nearest edit to the playhead. Each nudge moves the edit by exactly the stated frames — watch the timecode, not just the picture.
- [ ] **Dynamic trimming while playing:** press **L** (play forward) / **J** (back) / **K** (stop) style live trim if your version offers it — trimming during playback commits as one undo step and picture/sound stay together after.

### 8. Playback, monitors, and scrubbing

- [ ] **Play/pause/stop and loop:** Play starts picture+sound together; Pause freezes both on the same frame; Stop returns playhead as described; looping a marked region (in/out) repeats seamlessly without a black flash or audio click/gap at the loop point.
- [ ] **Smooth playback (the headline check):** play `clip-a-720p25.mp4` and `real-motion.mp4` on a timeline end-to-end (6–8 s). The Program monitor must play **smoothly** — motion continuous, playhead/timecode and picture in step. A monitor updating in visible jumps (like a slideshow) while the playhead moves smoothly underneath is a problem: write beside this line the clip, your device model, and roughly how jumpy (very jumpy / slightly uneven). Repeat paused/scrubbing checks below to separate the two.
- [ ] **Dropped-frame indicator:** during that same playback, note if/when the dropped-frames warning lights up. On the 720p25 sample it should not light up immediately on a mid-range device; on the 60 fps/1080p samples some drops may be acceptable — record device + clip + whether playback froze or merely dropped frames.
- [ ] **Scrubbing:** drag the playhead back and forth, including fast scrubs across many edits, backwards, and into the first/last frame of the timeline. The Program monitor always shows the frame under the playhead (no black frames, no frame from a different clip, no picture stuck behind while timecode moves). Scrubbing **sound** (audio scrub, if offered) pitches with direction/speed and stops when you stop scrubbing.
- [ ] **Frame stepping:** step one frame forwards/backwards (arrow keys/buttons): the picture advances by exactly one frame each press — use `clip-60fps.mp4`, where one frame is a small motion; the timecode changes by 1/60 s per step.
- [ ] **Source vs Program monitors:** the same clip in the Source monitor plays/scrubs its own timeline (with its own in/out marks intact), while the Program monitor plays the sequence — switching monitors doesn't lose marks, volume, or position.
- [ ] **Sound starts and stops with the picture:** press Play — tone/music starts in sync (no half-second of silence first, no leftover sound after Pause); press Pause mid-note — sound stops on the same frame. Mute (program mute button) silences without pausing picture movement.
- [ ] **Long-play drift:** play the 12-second `music.wav` timeline (or loop a 30-second stretch by repeating the clip) and watch the end: waveform playhead and music stay together to the end — no gradual picture-lagging-behind-sound drift, no clicks/pops at buffer boundaries every second or so.
- [ ] **Playback quality settings** (if offered — hardware acceleration on/off, preview resolution): changing them takes effect (note if playback improves/worsens), and turning hardware acceleration **off** still plays the samples (software fallback) instead of black/frozen.

### 9. Effects, transitions, and motion

- [ ] **Transitions:** apply a cross-dissolve between clip-a and clip-b, set its duration short/long — the preview/playback crossfades over exactly that stretch, centered on the cut as labeled, with no black gap, flash of un-blended frames, or audio hole. Try a dip-to-black and a wipe the same way. Deleting a transition (or setting duration to zero/clearing it) restores a hard cut.
- [ ] **Effect Controls:** select a clip, open Effect Controls, and move Position (X/Y), Scale, and Opacity sliders by touch and by mouse — the Program monitor updates live and precisely (no laggy jumping between slider and picture); typing exact numbers where fields allow them lands exactly.
- [ ] **A video effect:** apply a blur/sharpen or transform effect from the Effects browser to a clip — preview shows it live, the eye/disable toggle removes it cleanly, and removing the effect restores the original clip. Applying an effect to a **selection/range** only affects that range.
- [ ] **Keyframes:** at playhead start, set a Scale keyframe (for example 100%); move playhead 2 seconds later, set Scale to 150% — playback shows a smooth zoom between them. Step to previous/next keyframe with the navigator buttons (◀ ◆ ▶ if shown); edit the later value to 50% — interpolation follows. Add an Opacity hold keyframe (stays, then jumps) vs a linear one (ramps) and confirm they differ as labeled.
- [ ] **Blend modes & opacity on V2:** set the top clip's blend mode to Screen/Multiply (as labeled) — the composite changes accordingly over the clip below; opacity 50% shows both layers.
- [ ] (Extra) Warp Stabilizer / Corner Pin / Ultra Key effects (if offered on your build): apply to a moving sample clip — preview responds and can be toggled off; a monitor that freezes while adjusting the effect is a problem.

### 10. Color workspace

- [ ] **Scopes are live:** waveform/vectorscope/histogram (where shown) move as you play and update the moment you drag a grading slider. A frozen scope while the picture changes is a problem.
- [ ] **Basic Correction:** each slider visibly does its job on `real-motion.mp4` — Temperature (warmer/cooler), Exposure, Contrast, Highlights/Shadows detail, Saturation (to black-and-white at zero without going inverted/garbled). Dragging sliders by touch is smooth and precise.
- [ ] **Creative look + intensity:** pick a built-in look, raise Intensity to maximum — the grade strengthens smoothly; back to zero returns the original look. **Bypass/before-after toggle** (if offered) flips between graded and original instantly without changing any settings.
- [ ] **Curves:** drag a point on the RGB curve — the picture responds monotonically (dragging up never wraps colors inverted); per-channel (red/green/blue) edits tint only that channel's range.
- [ ] **Color Wheels:** dragging the Midtones wheel casts the midtones toward the wheel direction; its lightness slider raises/lowers only midtones. Reset restores neutral.
- [ ] **HSL Secondary:** key a color range (for example the blue wash in `layered.ora`'s family of colors — or the blue in Great Wave) — the matte view shows only the keyed area; adjusting saturation there changes only the keyed area in the Program monitor.
- [ ] **Vignette:** amount increases darkened edges; midpoint/roundness/feather change the falloff as labeled, previewed live.
- [ ] **Color Lookup:** import `audio/identity.cube` from the sample files and apply it — with an identity LUT the picture must look **unchanged** (that's the point of the file). Removing it also leaves the picture unchanged. (Do not judge color fidelity from this file beyond “no change”; it tests import/application.)
- [ ] Grades survive save/reopen and appear identically in an export (§14) — a grade that looks right on screen but exports flat/wrong is a serious problem.

### 11. Audio workspace

- [ ] **Waveforms:** audio clips show waveforms matching what you hear (tone/music samples visibly differ); zooming the timeline redraws waveforms cleanly without flatlining to silence.
- [ ] **Track/clip gain:** the Audio Gain dialog (Set / Adjust / Normalize as offered) changes clip volume by the stated dB; a fader drag on the Audio Track Mixer changes playback volume smoothly in both directions with no zipper noise/clicks.
- [ ] **Pan:** pan a tone fully left, then fully right while playing — the sound moves to that side (headphones make this obvious; otherwise note “speaker only” beside this line).
- [ ] **Mute/Solo everywhere they exist:** clip mute, track mute, track solo, and the program mute button (§8) each silence only what they should — soloing A2 keeps music while clip tone (A1) goes silent, and unmuting restores all.
- [ ] **Crossfades:** overlap two music clips with a constant-power crossfade — volume stays smooth through the overlap (no dip to near-silence in the middle, no doubling spike), in playback **and** in the export.
- [ ] **Audio effects spot-check:** add an EQ cut (for example low-cut/high-pass) or a limiter to the music track — playback changes audibly as labeled and loudness peaks stay controlled; bypassing the effect restores the dry sound. Continuous playback across an effect's start (scrubbing still sounding correct) is a bonus to note.
- [ ] **Meters:** peak meters and loudness meters (momentary/short-term if shown) move with the sound and fall silent when paused/muted; after playing the full music clip, integrated loudness shows a plausible finished reading (not stuck at silence or ∞ while music played).
- [ ] (Extra) **Mixer automation:** while playing, move a fader in Touch/Write-style automation (as offered) — playback follows your hand, and keyframes appear on the track afterward; playing back reproduces the fader moves.

### 12. Titles, shapes, and captions

- [ ] **Type tool works by touch:** picking the Type tool and tapping/dragging on the Program monitor creates a text cursor and opens the on-screen keyboard; the typed title appears where you tapped, at the size you dragged/entered.
- [ ] **Editing title text:** select all typed text and delete it with Backspace (on-screen and real keyboard); tap back into existing title words and retype them — editing the original text, not stacking a new title over it. Changing font/size, alignment, tracking/leading (where offered), and color updates the rendered title.
- [ ] **Graphic clips:** a shape graphic (rectangle/ellipse) with fill, stroke, and (where offered) background/shadow — changing fill/stroke in Properties updates the monitor live; shape edges stay crisp when the graphic is scaled large.
- [ ] **Pen/path graphic:** place anchor points and drag one into a curve — the path renders smoothly; the graphic can be keyframed (section 9 style: fade/slide a title in over 1 second and play it back).
- [ ] **Captions:** import `captions.srt` onto a caption track while clip-a is on V1 — cue 1 appears on screen at ~0.5–2.5 s and cue 2 at ~3–5.5 s (within a frame or two), with the sample text. Edit a cue's text and timing in the Text/caption panel — the monitor updates; deleting a cue removes only that cue.
- [ ] **Burn captions into export:** export with captions burned in as offered — the exported file shows the caption text at the right times in another player. (Exporting captions as a sidecar `.srt` is covered in section 15 if offered.)

### 13. Fingers, pen, mouse, touchpad, and a real keyboard

Skip any part you don't have the hardware for, and write “Not tested”.

**Fingers (touch)**

- [ ] **Timeline gestures:** pinch zooms the timeline in/out (zoom centered near your fingers, clips/playhead stay readable — track headers stay usable by touch at minimum zoom); one-finger drag scrubs the ruler/playhead; flicking the timeline scrolls it with momentum that stops on touch. Dragging a clip by touch lands within a frame of the intended edit point (snapping helps — it must be achievable, not luck).
- [ ] Trim handles and effect sliders are draggable by finger accurately — a small trim of a few frames is achievable by touch without overshooting wildly every time.
- [ ] **Long-press** a clip opens its context menu (rename, properties, remove effects as offered) without also starting a drag/move; a normal tap selects the clip (and its linked audio when linked selection is on).
- [ ] Panels and browsers scroll by touch: media bin, effects browser (90+ effects list), markers list, and every popup menu — smooth scrolling, scrollbar/thumb where shown, and taps still hit the right row (no tap-through to the timeline underneath).

**Pen (stylus), if you have one**

- [ ] Pen drags clips, trims, and scrubs with the same precision as touch, and pen-up does not leave stray edits/dots on the timeline or canvas. Drawing a shape/path graphic with the pen follows the tip accurately, including while zoomed in.

**Mouse and touchpad, if you have them**

- [ ] Mouse works everywhere, wired or Bluetooth: clicks register on menus, bins, timeline clips, monitors (play button), and dialogs — a pointer that moves but whose clicks do nothing (while finger taps work) is a serious problem. After a click-drag, the next click still registers.
- [ ] **Right-click opens the right context menu** (clip, track header, monitor, bin item as appropriate) and never acts as a left-click — check on Samsung devices (especially Android 16 / One UI 8), in DeX/desktop windows, and in normal mode. Hover shows the correct drag/trim cursor at clip edges.
- [ ] Mouse wheel over the timeline scrolls/zooms as the app labels it (wheel = scroll, Ctrl+wheel = zoom where offered), one notch at a time with no coasting double-step; touchpad two-finger scroll moves the timeline/panels smoothly and stops on touch, pinch zooms timeline or monitor, and tap-to-click clicks without a hard press.

**Real keyboard, if you have one**

- [ ] **Transport:** Space toggles play/pause; **J/L** shuttle backwards/forwards (repeated presses speed up as labeled), **K** stops; Left/Right step one frame; Home/End jump to start/end; **I/O** mark In/Out at the playhead. Each key fires once — holding a key never double-triggers edits.
- [ ] **Editing shortcuts:** **,** (comma) inserts the source range, **.** overwrites; **;** lifts a marked range, **'** extracts it; **Q/W** ripple-trim to the playhead; **E** extends an edit to the playhead; **Alt+Left/Right** nudges the selected edit point by a frame (×5 with Shift). A shortcut that types into a text field instead of trimming while a clip is selected/focused (and vice versa) is a problem — note which focus it happened in.
- [ ] **Blade/add-edit keys** (as labeled in your build's menus/shortcuts editor): cutting at the playhead and add-edit on all tracks each work from the keyboard.
- [ ] Pressing and releasing Ctrl, Shift, Alt, or Fn leaves nothing stuck; the on-screen keyboard never steals hardware keys. If a **Keyboard Shortcuts** editor is offered (Extra-worthy): open it, view the drawn keyboard/list, change one harmless shortcut, restart the app — the change persists and the old key no longer triggers that action.
- [ ] **Another language on a real keyboard:** first turn that language on for physical/Bluetooth keyboards in Android settings (where this is differs by phone — look under keyboard/input settings, or the connected Bluetooth keyboard's settings). Switch layout and type a title: characters come out in the chosen language (for example Arabic), not Latin. The on-screen keyboard working is not enough — the real keyboard must match.

### 14. Exporting and sharing

- [ ] **Export As (H.264 MP4):** choose MP4/H.264 with AAC audio, a resolution (match sequence or 1080p), and quality/bitrate — the export dialog's choices are honored in the result (check duration, size, and contents afterward). File screen shown **once**; suggested name/place sensible; destination folder screens work as in section 3.
- [ ] **Progress and cancel:** the progress bar/percentage advances steadily to completion (no long freeze at one percentage while the phone is busy). Start a second export and **Cancel** it mid-way: the job stops promptly, FilmCraft stays responsive, and any partial file left behind is obviously partial/deleted — never silently presented as a finished video in Files.
- [ ] **Stall behavior:** if an export ever stalls (progress frozen for well over 10 seconds despite the app otherwise responding), note the percentage and clip settings beside this line. Either it finishes, or it fails with a clear in-app message you can retry from — hanging forever with no message and no cancel response is a serious problem.
- [ ] **Find the finished file outside the app:** after export, open Files/Downloads (or wherever you chose) — the exact file you named is there, opens in another player, and shows your clips in order with titles/transitions/effects and mixed audio as edited. “Rendered but only visible inside FilmCraft's media browser, nowhere in Files” is a serious problem. A **zero-byte or won't-play export is an automatic blocker**, whatever the progress bar said.
- [ ] **Portrait export:** a 720×1280 sequence exports as a portrait video (file dimensions portrait, picture not squeezed or cropped sideways) that plays correctly in a gallery/other player.
- [ ] **Other export types** (try each only if offered in this build's export menu): MOV/ProRes or DNxHR, MXF, PNG image sequence (frames count = frames at sequence rate, open a middle frame), animated GIF (plays animated, not a still), and WAV (audio-only export matches the mix you hear). An offered format that always errors is a problem; a format that isn't offered is “Not in this version”.
- [ ] **HEVC export** (only if offered): completing an HEVC export produces a file that plays in another player/app; if HEVC export is offered but every attempt fails on your device, write your device model beside this line (hardware-encoders differ by device) instead of marking the whole export section failed.
- [ ] **Background export** (if offered): while rendering, keep editing (trim a clip, play the timeline) — the app stays responsive, the edit is not lost, and the finished export reflects the timeline as it was when export started (as labeled), not half-updated mid-render garbage.
- [ ] **Share/export to another app** (if offered): sharing the finished video hands gallery/chat/mail a working file (correct size/duration), not an empty placeholder or a link-only stub.

### 15. Interchange, markers files, and captions files (Extra-heavy section)

These formats matter when they appear in menus; absence is “Not in this version”, broken output is a problem.

- [ ] **Markers CSV:** add named markers at known timecodes, export markers as CSV, open the CSV in a spreadsheet app — names, timecodes (and colors/durations if exported) match the timeline.
- [ ] **Caption sidecar export:** export captions as `.srt` (and WebVTT if offered) — the file's cues/timings match section 12's cues; importing that exported file into a fresh sequence reproduces the cues.
- [ ] **FCP7 XML / OTIO / EDL round trip:** export the test sequence as FCP7 XML (or OTIO/EDL if that's what's offered), start a new project, import the file back — clips, order, transitions, and audio levels come back recognizably the same (minor losses are reportable notes, a blank/garbled timeline is a problem).
- [ ] **`.prproj` attempt:** try opening a `.prproj` file if you can get one — a clear “can't open this yet” message is correct for current versions; a crash or a silently empty project is a problem.
- [ ] (Extra) **AAF/OMF** export/import if offered: the round trip preserves audio tracks/levels (and embedded media where claimed) without hanging. (Extra) **Multicam** (if offered): place two angles (clip-a and clip-b are different subjects, so just confirm the mechanics — build a multicam clip, switch angles during playback by keyboard/click, and confirm the Program monitor cuts to the chosen angle in sync.)

### 16. Settings that should stay changed

For each one: change it, close FilmCraft completely, reopen it, and check. The
**Quick check** doesn't cover these — they are Full check items.

- [ ] Theme (light/dark/studio choices as offered): applies everywhere including dialogs and scopes, and survives restart.
- [ ] **Interface size / UI scale:** new size applies after restart without pushing essential monitor/timeline controls off-screen; on a first phone launch the chosen size leaves the app usable (see section 1).
- [ ] App language: choosing another language actually changes menus/dialogs, still applied after reopening (right-to-left mirrors where offered) — a saved setting that doesn't apply is a problem.
- [ ] Workspace/panel layout: dock a panel somewhere new, switch workspaces, restart — layout/workspace choices come back as left (and Reset Layout, if offered, restores defaults).
- [ ] AutoSave/versions and “recover on launch” preferences (section 17): intervals and on/off choices are honored and persist.
- [ ] Playback quality settings (hardware acceleration/preview resolution/render previews if offered): persist, and take effect (see section 8).
- [ ] Custom keyboard shortcuts (section 13, if offered) persist after restart.
- [ ] Also confirm after installing a new version over the old: settings above, recent projects, and project files are all still there.

### 17. AutoSave and crash recovery

FilmCraft auto-saves a rolling set of versions and keeps a crash-recovery journal
(written about a second after each edit, per the app's own description).

- [ ] **Autosave while editing:** make several edits (trim, add title, move fader) over a minute without pressing Save. The work is kept somewhere recoverable (autosave versions/recovery), with no file screen interrupting you and no duplicate project files appearing in your chosen folder.
- [ ] **Recovery after a sudden close:** make edits to a **saved** project and separately in a **brand-new never-saved** project, wait at least 10 seconds after the last edit, then close FilmCraft completely (handbook: Force stop — swiping it away may not be enough) and reopen. Your edits are either already present when you reopen the project, or offered back through recovery — for both cases, as this version describes. Losing everything since the last manual save in the never-saved project is a problem; losing only the last second or two of edits in either case is acceptable to note.
- [ ] **After recovery:** continue editing the recovered project and save it normally — the saved file contains the recovered edits end-to-end.
- [ ] **Clean quit:** closing the app normally, then reopening the saved project, shows exactly the saved state (recovery does not resurrect edits you intentionally undid/deleted before quitting).
- [ ] (Extra) Look for older autosave versions where the app offers them (version history/file menu): opening a previous version shows that earlier state without overwriting the latest save by accident.

### 18. Window, display, lifecycle, performance, and problem media

- [ ] **Turn the phone sideways and back** — while playing, while a clip is selected, and with a dialog (Export, Effect Controls) open. Playhead position, selection, panel layout, and dialog survive fully on-screen. Rotating back restores the portrait layout without stranded panels.
- [ ] **Split screen** with Files/Gallery beside FilmCraft: resizing works live, drag-and-drop/import works (section 4), playback continues, and leaving split screen restores the layout.
- [ ] **Small or desktop-style window** (Samsung DeX, Chromebook/Google Book, resizable window — if you have one): shrink and stretch. Timeline track heights, monitor controls, and menus remain usable and not cut off at edges; the app does not exit immediately when the window changes right after launching; taps land exactly on visible buttons (not below them), in windowed mode too.
- [ ] Leave FilmCraft open, use other apps for several minutes (ideally filling memory), lock/unlock, and come back: same project, playhead where you left it, unsaved edits intact; returning does not dump you on a black monitor.
- [ ] **Phone Back button, in order:** keyboard/dialog/menu open → closes only that; project dirty → save prompt/in-app back behavior as designed; clean state → leaves as designed, consistently.
- [ ] Set Android's text/display size to the **largest**: FilmCraft stays usable — monitors, timeline, and dialogs remain reachable, and an export can still be completed.
- [ ] **Playback performance matrix** (write device + clip beside each line):
  - `clip-a-720p25.mp4` and `real-motion.mp4`: smooth playback per section 8.
  - `clip-60fps.mp4` (60 fps): even if frames drop on your device, playback must not freeze on one frame for seconds at a time or stop updating timecode — note dropped-frame indicator state and whether it felt like steady playback at lower smoothness or stop-start freezing.
  - `clip-b-1080p30.mp4` + `clip-hevc.mp4` together on one timeline (mixed formats): plays without black flashes at format switches.
  - Scrubbing the same clips stays frame-accurate even where playback drops frames (section 8).
- [ ] **Long timeline:** duplicate clips to build a 50+-clip timeline (copy/paste of whole sequences is fine): scrolling, trimming, undo, save/reopen, and starting an export all stay responsive; no “not responding” dialogs.
- [ ] **Problem media** — each must show a clear in-app message, keep the current project untouched, and leave the app working:
  - `corrupt/empty.mp4`; `corrupt/truncated-video.mp4`; `corrupt/text-as-video.mp4`; `corrupt/zip-as-video.mp4` (from `samples/filmcraft/corrupt/`);
  - a clip renamed to a wrong ending and sent through “Open with” (section 4);
  - your own phone clip with an exotic codec/mode if you have one (section 5) that the app refuses — refusal must be explained, not silent.
- [ ] Repeated open → edit → save → export cycles (three rounds with clip-a): no slowing down, no broken canvas on return, no leftover half-finished export files presented as finished.
- [ ] Nothing in this checklist should ever produce Android's **“FilmCraft isn't responding”** message. If it does, that's an automatic serious problem — take a screenshot or short video and include it in your zip (see handbook, “Sending your checklist back”).

---

## Extra checks — when you have time, or when that part changed

### Speech-to-text and AI extras

- [ ] If speech-to-text captioning is offered (it is optional/off by default in this version): enable it on `real-motion.mp4`, generate captions, and check the text against what is actually said on the soundtrack (the sample is mostly music/effects, so “few or no words found, gracefully” is a correct outcome; invented sentences or a hang are problems). Generated captions must be editable like typed captions (section 12).

### Accessibility and keyboard-only use

- [ ] Turn on TalkBack (Settings → Accessibility) and try to: open a project, play/pause, select a clip, and start an export — listening to what is announced. Monitor buttons, transport controls, and timeline clips should be named; note anywhere you get stuck, and compare with the previous version if you can.
- [ ] Keyboard-only: complete a trim (section 7 shortcuts), add a marker, and open Export with the keyboard alone; focus must be visible at every step and Escape must close dialogs.

### About screen, icon, install, and update message

- [ ] **About** shows the “unofficial community port” note and a working project link, and the version numbers match your test record.
- [ ] The app icon and name (“FilmCraft”) look right in the app drawer and recent-apps screen — no blank icon, and never another Craft app's picture.
- [ ] Installing the CI build through Android's built-in installer completes (no “app not installed”/signing errors). If you install through a third-party installer app, note which one beside this line — and tell us straight away if installation fails there, with your Android version.
- [ ] If a newer release exists and you are online, at most **one** unobtrusive update message appears after opening the app; dismissing/snoozing it ("remind me in 3 days") stops it nagging during that test session, tapping it opens the releases page, and offline it stays silent.
- [ ] In **Settings → Apps → FilmCraft → Permissions**, the app asks only for things it clearly needs (files/media/storage, audio/microphone only if a feature you use needs it, and internet for the update message). If anything new appears compared with the last version, ask us what it is for before you mark “Ready to release: Yes”.

---

## Things that have broken before — always give these a quick try

These have reached users in earlier releases. They are covered in the sections above,
but re-check them even on a rushed Quick-check run:

- Imported clips appeared in the media library but **couldn't be put on a sequence** — dragging them to the timeline did nothing but show a warning.
- Adding a **second video opened a new timeline** instead of going onto V2 (or after the first clip) in the same sequence; drops in some workspaces silently vanished.
- **Drag and drop from other apps** (and from FilmCraft's own media browser) **didn't work at all** on Android, even though it worked elsewhere.
- Program monitor **stuttered during playback while scrubbing was smooth** — picture updated in jumps, playhead smooth, dropped-frame warning lit immediately; playback also **froze on single frames** with heavy clips.
- The **mute button did nothing** on a test build — picture muted-or-not disagreed with the sound you actually heard.
- Exported videos **couldn't be found afterwards** in Downloads/Files — rendered, visible only inside the app's media browser, and the chosen output folder seemed to be ignored.
- An export's progress **froze and then failed** (“encoder took no frame for 10 seconds”) — and other times left the app hanging with no clear failure message.
- On some devices the picture **stayed black while sound played**, or the canvas was grey while the timeline worked — especially after importing, or on certain graphics chips.
- Opening the app in a **small/desktop window made taps land below** the visible buttons until maximized; menus were **cut off** on laptop-style Android screens (Chromebook/Google Book, DeX).
- Timeline/monitor gestures felt **stiff**: pinch-zoom and pan couldn't be combined, two-finger scroll fought system gestures on foldables.
- **Dark theme and language choices saved but didn't apply** after reopening; interface was **shrunk to a full computer layout** on phone/tablet screens.
- The new version **wouldn't install over the old one on Android 11**, or was refused by third-party installers over signing problems.
- A **saved project reopened with black/offline clips** even though the media files were still on the device untouched.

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
   adb install -r path/to/filmcraft-ci.apk
   ```
2. **Capture a log of the problem:** clear the old entries, reproduce the problem,
   note the time it happened, then stop the capture with Ctrl-C:
   ```sh
   adb logcat -c
   adb logcat > filmcraft-logcat.txt
   ```
3. **Screenshot from the computer** (optional): `adb exec-out screencap -p > screen.png`
4. **Close FilmCraft completely** (some checks use this; it keeps saved data):
   `adb shell am force-stop com.artcraft.filmcraft`
5. **Start FilmCraft's data completely fresh — only if we ask:**
   `adb shell pm clear com.artcraft.filmcraft`
   *Warning: this deletes settings, recent projects, and recovery copies.*

**What to look for in FilmCraft logs:** search the log file around the time you noted
for `filmcraft`, `error`, `failed`, and the test clip's file name — especially lines
about importing media, playback freezes/stutters, the missing install prompt, or
export progress/errors at the moment they happened. When we ask for logs, put
`filmcraft-logcat.txt` in the same zip as your completed checklist (see handbook) and
write beside the affected checklist line the date and time the problem happened (and
which clip you were playing/exporting), so we can find it in the log.
