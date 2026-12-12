# VectorCraft sample files

Ready-made test files for the [VectorCraft checklist](../../vectorcraft-checklist.md).
Copy the files you need to your test device. **Work on copies** — several checks
overwrite or deliberately damage files, and the copies in this repo should stay
pristine for the next tester. The native `.vectorcraft` examples open with
interesting content already on the canvas (blends, revolves, perspective,
dimensions) so testers can inspect real documents before drawing their own.

**Easiest way to get them:** download
[`vectorcraft-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/vectorcraft-samples.zip)
(132 KB) from the samples-v1 release, unzip it on your device, and copy the
`vectorcraft-samples` folder to your test folder. It contains everything below
plus a copy of this guide inside the folder.

## What's here

| File | What it is | Used for |
|---|---|---|
| `ribbons.vectorcraft` | Native VectorCraft example drawing (small, ~50 KB) | Everyday open/edit/save/reopen, paths and shapes (§2, §7) |
| `still-life.vectorcraft` | Native example with revolved 3D-style profiles | 3D Revolve spot-check (§11 Extra) |
| `dusk-poster.vectorcraft` | Native example poster (gradient sky, glowing sun, layered mountains) | Effects, gradients, layers, export (§8–§10, §14) |
| `dusk-poster.svg` | The same poster's artwork as SVG (from the same upstream examples) | SVG import and SVG round trip (§5) |
| `dusk-poster.pdf` | PDF version converted locally from `dusk-poster.svg` | PDF import; compare with the SVG/native versions (§5) |
| `dusk-poster.eps` | EPS version converted locally from `dusk-poster.svg` | EPS import (§5) |
| `bracket-drawing.vectorcraft` | Native technical-drawing example with dimension lines | Dimension tool follow-the-art check (§11) |
| `corrupt/empty.svg` | Zero-byte file with an `.svg` name | Problem files (§17) |
| `corrupt/text-as-vector.svg` | Plain text renamed to `.svg` | Problem files (§17) |
| `corrupt/truncated.vectorcraft` | Native file cut short (400 bytes) | Problem files (§17) |
| `corrupt/truncated.pdf` | PDF cut short (512 bytes) | Problem files (§17) |

Still/raster pictures for image-trace and place checks are shared with PhotoCraft
testing — use `../photo-great-wave.jpg` and `../transparent.png` from the parent
`samples/` folder instead of duplicating them here.

Not bundled (use your own copies if you want to test those rows, otherwise write
“Not tested”): Adobe Illustrator (`.ai`) files, DXF/EMF/WMF files, Affinity
documents, large multi-artboard customer files, and font files.

## Where they came from (licenses)

- The `.vectorcraft` examples and `dusk-poster.svg` are taken **unchanged** from
  the `examples/` folder of
  [storytold/vectorcraft](https://github.com/storytold/vectorcraft), which is
  Apache-2.0 licensed. File names are retained.
- `dusk-poster.pdf` and `dusk-poster.eps` were converted locally from
  `dusk-poster.svg` (same source as above) with Cairosvg — same Apache-2.0 basis.
- The `corrupt/` files were created locally by truncating/renaming the files
  above.
- Pictures in the parent `samples/` folder are public-domain artwork — see
  [`../README.md`](../README.md).
