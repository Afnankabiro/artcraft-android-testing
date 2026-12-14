# EffectCraft sample files

Ready-made test media for the [EffectCraft checklist](../../effectcraft-checklist.md).
Most EffectCraft checks reuse the **FilmCraft samples** in the parent folder
(video clips in several codecs, audio, and the damaged-media set) and the
**PhotoCraft still pictures** — this folder only adds the EffectCraft-specific
pieces, so nothing is duplicated. Copy the files you need to your test device.
**Work on copies** — several checks trim, damage, or overwrite files, and the
copies in this repo should stay pristine for the next tester.

## What's here (EffectCraft-specific)

| File | What it is | Used for |
|---|---|---|
| `frames/frame_0001.png` … `frame_0006.png` | 6-frame **transparent PNG sequence** (640×360): a blue box moving right across a see-through background, orange circle top-right | Image-sequence import as a clip, Interpret Footage frame rate, and transparency/alpha compositing over a solid (§5) |
| `sample.lottie.json` | Minimal hand-written Lottie animation: a blue rounded box easing from left to right over 2 seconds (640×360, 25 fps) | Lottie import as an editable composition, and comparing with Lottie export (§5, §15) |
| `corrupt/empty.ecproj` | Zero-byte file with a project (`.ecproj`) name | Problem files (§18) |
| `corrupt/text-as-project.ecproj` | Plain text renamed to `.ecproj` (real projects are JSON; this isn't valid project JSON) | Problem files (§18) |

## Shared samples used by the checklist (in the parent folders)

| File | Used for |
|---|---|
| `../filmcraft/clips/clip-a-720p25.mp4`, `clip-b-1080p30.mp4`, `clip-60fps.mp4`, `clip-hevc.mp4`, `clip.webm`, `clip.mov`, `clip.avi`, `animated.gif`, `real-motion.mp4`, `clip-vertical.mp4` | Footage import, layering, preview playback, render/export comparisons (§5–§8, §15) — see [`../filmcraft/README.md`](../filmcraft/README.md) |
| `../filmcraft/audio/music.wav`, `audio/tone.mp3` | Audio layers, meters, audio effects/spectrum (§13) |
| `../filmcraft/corrupt/` (empty / truncated / text / zip-as-video) | Problem media (§18) |
| `../photo-great-wave.jpg`, `../portrait-pearl-earring.jpg`, `../transparent.png` | Stills, solids-from-pictures, masks, puppet pins, roto-brush candidates (§5, §9, §12) |
| `../vectorcraft/dusk-poster.svg` | Vector artwork to place as shape layers (§5) |
| `../filmcraft/audio/identity.cube` | Color Lookup import (identity = no color change) (§10) |

Not bundled (use your own copies if you want to test those rows, otherwise write
“Not tested”): VP9/AV1 **alpha-video** files (the transparent PNG sequence covers
alpha compositing), ProRes files, Photoshop files beyond the parent samples,
Roto Brush / face-tracking model downloads (Settings offers these as optional
downloads — checklist §12/Extra covers testing the download buttons themselves),
and font files.

## Where they came from (licenses)

Everything in this folder was **generated locally for this repo**: the PNG frames
were drawn with Pillow (moving box on transparency), `sample.lottie.json` was
hand-written as a minimal Lottie shape animation, and the `corrupt/` files are
empty/text files created locally. No third-party footage.

Shared files keep their own licenses — see
[`../README.md`](../README.md) (pictures), [`../filmcraft/README.md`](../filmcraft/README.md)
(clips/audio, including the CC BY *Big Buck Bunny* real-motion clip), and
[`../vectorcraft/README.md`](../vectorcraft/README.md) (SVG).
