# FilmCraft sample files

Ready-made test media for the [FilmCraft checklist](../../filmcraft-checklist.md).
Copy the files you need to your test device. **Work on copies** — some checks
trim, damage, or overwrite files, and the copies in this repo should stay pristine
for the next tester.

**Easiest way to get them:** download
[`filmcraft-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/filmcraft-samples.zip)
(15 MB) from the samples-v1 release, unzip it on your device, and copy the
`filmcraft-samples` folder to your test folder. It contains everything below
plus a copy of this guide inside the folder.

## What's here

Pattern clips (generated locally with FFmpeg's `testsrc2` video + sine-wave tones —
reliable, deterministic, and each clip is identifiable by its resolution, frame
rate, and tone pitch):

| File | Contents | Used for |
|---|---|---|
| `clips/clip-a-720p25.mp4` | H.264 + AAC, 1280×720, 25 fps, 6 s, 440 Hz tone | Main workhorse clip: import, edit, trim, export (§2–§9, §14) |
| `clips/clip-b-1080p30.mp4` | H.264 + AAC, 1920×1080, 30 fps, 5 s, 880 Hz tone | Second clip with different size/rate/identify-by-tone (§2) |
| `clips/clip-vertical.mp4` | H.264 + AAC, 720×1280 portrait, 24 fps, 4 s | Portrait/vertical sequences and exports (§2, §14) |
| `clips/clip-60fps.mp4` | H.264 + AAC, 1280×720, 60 fps, 4 s | Playback smoothness vs dropped frames (§8, §18) |
| `clips/clip-hevc.mp4` | HEVC (H.265) + AAC, 1280×720, 25 fps, 4 s | HEVC decode (hardware on Android) (§5, §18) |
| `clips/clip.webm` | VP9 + Opus, 1280×720, 25 fps, 4 s | WebM decode (§5) |
| `clips/clip.mov` | H.264 + PCM audio in QuickTime, 1280×720, 25 fps, 4 s | MOV container (§5) |
| `clips/clip.avi` | MJPEG + MP3 in AVI, 640×360, 25 fps, 3 s | AVI container (§5) |
| `clips/animated.gif` | Animated GIF, 480×270, ~8 fps, 3 s (from clip-a) | Animated GIF import (§5) |
| `clips/real-motion.mp4` | Real animated-film footage, H.264 + AAC, 1280×714, 8 s | Real-footage playback/editing that isn't a test pattern (§5, §8) |
| `audio/music.wav` | Stereo music bed: sine arpeggio melody, 12 s, 44.1 kHz | Audio tracks, mixing, crossfades, loudness (§11) |
| `audio/tone.mp3` | MP3 tone, 5 s, mono | Audio-only import (§5) |
| `audio/identity.cube` | Identity color look-up table (17³, changes nothing) | Color Lookup import/apply (§10) |
| `captions.srt` | Two caption cues timed for clip-a (≈0.5 s and ≈3 s) | Caption import/edit/burn-in (§12) |
| `corrupt/empty.mp4` | Zero-byte file | Problem files (§18) |
| `corrupt/truncated-video.mp4` | clip-a cut off after 64 KB (header intact, data missing) | Problem files (§18) |
| `corrupt/text-as-video.mp4` | Plain text renamed to `.mp4` | Problem files (§18) |
| `corrupt/zip-as-video.mp4` | Zip archive renamed to `.mp4` | Problem files (§18) |

Still pictures for titles/backgrounds are shared with PhotoCraft testing — use
`../photo-great-wave.jpg`, `../portrait-pearl-earring.jpg`, and
`../transparent.png` from the parent `samples/` folder instead of duplicating them.

Not bundled (use your own copies if you want to test those rows, otherwise write
“Not tested”): ProRes and DNx files, MXF broadcast files, AV1 files, 4K/phone
camera originals (a short clip recorded on your own phone is a useful extra for
variable-frame-rate checks), and `.prproj` projects (FilmCraft can't open those
yet by design — see the checklist's “Not in FilmCraft” list).

## Where they came from (licenses)

- All pattern clips, `music.wav`, `tone.mp3`, `captions.srt`, `identity.cube`,
  and the `corrupt/` files were **generated locally for this repo** with FFmpeg
  (`testsrc2` + sine tones, x264/x265/VP9/MJPEG encoders) and small locally-written
  generators (WAV arpeggio, caption text, identity LUT). No third-party footage.
- `clips/real-motion.mp4` is trimmed and transcoded from the *Big Buck Bunny*
  trailer, © 2008 Blender Foundation (bigbuckbunny.org), downloaded from
  Wikimedia Commons under **CC BY 3.0** — trimmed to 8 seconds, scaled to
  1280×714, transcoded to H.264/AAC locally. Credit: Blender Foundation.
- Stills in the parent `samples/` folder are public-domain artwork — see
  [`../README.md`](../README.md) for their sources.
