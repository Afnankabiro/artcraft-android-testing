# PhotoCraft sample files

Ready-made test files for the [PhotoCraft checklist](../photocraft-checklist.md).
Copy the files you need to your test device. **Work on copies** — several checks
overwrite or deliberately damage files, and the copies in this repo should stay
pristine for the next tester.

**Easiest way to get them:** download
[`photocraft-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/photocraft-samples.zip)
(26 MB) from the samples-v1 release, unzip it on your device, and copy the
`photocraft-samples` folder to your test folder. It contains everything below
plus a copy of this guide inside the folder.

## What's here

| File | What it is | Used for |
|---|---|---|
| `photo-great-wave.jpg` | Landscape picture, 1920px wide | Opening, painting, selections, adjustments, export (most sections) |
| `photo-sunrise.jpg` | Landscape picture, 1920px wide | Second photo for comparisons, lists, and round trips |
| `portrait-pearl-earring.jpg` | Portrait picture, 1400px wide | Selections (Select Subject), retouching, type over a face |
| `transparent.png` | Portrait picture with see-through corners (oval crop, feathered edge) | Transparency/alpha checks |
| `photo.webp` | Lossy WebP version of the Great Wave picture | WebP row of the format table (checklist §5) |
| `photo.tiff` | TIFF version of the Sunrise picture | TIFF row (§5) |
| `layered-2layers.psd` | Tiny 2-layer PSD (101×55) | Layered PSD open/save basics |
| `layered-adjustment-mask.psd` | PSD with an adjustment layer + mask (512×512) | Adjustment layers and masks from another program (§5, §8) |
| `layered-clipping-mask.psd` | PSD with a clipping mask (360×200) | Clipping masks (§8) |
| `layered-text.psd` | PSD with a text layer (400×400) | Type layers from another program (§11) |
| `layered.ora` | OpenRaster: Great Wave base photo + a blue/orange color-wash layer with a gradient mask | Layered OpenRaster open/mask checks (§5, §8) |
| `drawing.svg` | Simple shapes, lines, and text drawn for this repo | Vector/shape checks (§11) |
| `raw/leica-m8-sample.dng` | Camera RAW photo (Leica M8, DNG) | RAW developing (§13) |
| `large-photo.jpg` | Sunrise picture enlarged to 8000px wide (~6 MB) | Big-file performance (§21) — enlarged, so soft when zoomed in; judge speed/crashes, not sharpness |
| `multi/photo-a.jpg`, `photo-b.jpg`, `photo-c.jpg` | Three small crops/photos | Opening/dragging several files at once, batch checks (§4, Extra) |
| `corrupt/empty.jpg` | Zero-byte file with a `.jpg` name | Problem files (§21) |
| `corrupt/truncated-photo.png` | Transparent PNG cut short (300 bytes) | Problem files (§21) |
| `corrupt/text-as-photo.png` | Plain text renamed to `.png` | Problem files (§21) |
| `corrupt/truncated-layered.psd` | Layered PSD cut short (512 bytes) | Problem files (§21) |
| `corrupt/zip-as-photo.jpg` | A zip archive (containing a PNG) renamed to `.jpg` | Problem files (§21) |

Not bundled (use your own copies if you want to test those rows, otherwise write
“Not tested”): HEIC photos, AVIF/JPEG XL files, Affinity documents, `.cr2` RAW
files, EXR/HDR/FITS samples, and font files.

## Where they came from (licenses)

Public-domain artwork, downloaded from Wikimedia Commons and resized/recompressed
locally — public domain (PD-Art):

- *The Great Wave off Kanagawa* by Katsushika Hokusai — <https://commons.wikimedia.org/wiki/File:Tsunami_by_hokusai_19th_century.jpg>
- *Impression, Sunrise* by Claude Monet — <https://commons.wikimedia.org/wiki/File:Monet_-_Impression,_Sunrise.jpg>
- *Girl with a Pearl Earring* by Johannes Vermeer — <https://commons.wikimedia.org/wiki/File:1665_Girl_with_a_Pearl_Earring.jpg>

Derived locally from those public-domain files (resized, converted, cropped —
`transparent.png`, `photo.webp`, `photo.tiff`, `multi/*`, `large-photo.jpg`,
`corrupt/*` truncations/renames): same public-domain basis.

Layered PSD test files (`layered-2layers.psd`, `layered-adjustment-mask.psd`,
`layered-clipping-mask.psd`, `layered-text.psd`) come from the
[psd-tools](https://github.com/psd-tools/psd-tools) test suite
(`tests/psd_files/` in that repo), which is MIT-licensed. They are tiny synthetic
test documents, so they look simple — that is expected.

`layered.ora` and `drawing.svg` were created locally for this repo (from the
Great Wave picture above, plus drawn shapes) following the
[OpenRaster specification](https://www.openraster.org/).

`raw/leica-m8-sample.dng` is the sample `L1030132.DNG` from
[raw.pixls.us](https://raw.pixls.us/), whose contributors release their samples
under CC0 (public domain dedication). Renamed only; contents unmodified.
