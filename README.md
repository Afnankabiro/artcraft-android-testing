# ArtCraft Android — Tester Docs

Manual testing checklists for ArtCraft Android apps, plus the sample files they
use. This repo exists so tester documentation and sample files don't bloat the
main [`artcraft-android`](https://github.com/MostafaXS1/artcraft-android) repo,
where they previously lived under `docs/testing/`.

## Start here

1. Read the [**Tester handbook**](tester-handbook.md) — it explains how to download
   the CI build we give you from GitHub (you need a free GitHub account), how to
   edit and tick the checklists in a Markdown editor, and how to send your
   finished checklist back to us (in a zip with any attachments, only if you
   found problems).
2. Open the checklist for the app you are testing:

   | App | Checklist |
   |---|---|
   | WordCraft | [wordcraft-checklist.md](wordcraft-checklist.md) |
   | PhotoCraft | [photocraft-checklist.md](photocraft-checklist.md) |
   | FilmCraft | [filmcraft-checklist.md](filmcraft-checklist.md) |
   | VectorCraft | [vectorcraft-checklist.md](vectorcraft-checklist.md) |
   | ArtCraft Launcher | [launcher-checklist.md](launcher-checklist.md) |
   | GridCraft | [gridcraft-checklist.md](gridcraft-checklist.md) |
   | EffectCraft | [effectcraft-checklist.md](effectcraft-checklist.md) |
   | DeckCraft | [deckcraft-checklist.md](deckcraft-checklist.md) |

Each checklist starts with a short Quick check (~20 minutes, every new version),
followed by the Full check and Extra checks, and a “Things that have broken
before” list distilled from real bug reports.

## Sample files

Sample files and test-state recipes live in [`samples/`](samples/README.md) (PhotoCraft photos/layered
files/RAW/damaged files), [`samples/filmcraft/`](samples/filmcraft/README.md)
(FilmCraft test clips in several codecs and containers, audio, captions, and
damaged media), [`samples/vectorcraft/`](samples/vectorcraft/README.md)
(VectorCraft native example drawings, SVG/PDF/EPS versions, and damaged files),
and [`samples/launcher/`](samples/launcher/README.md) (Launcher device-state recipes, with the app catalog pulled directly from the main repo — the launcher's "samples" are app install states, not media files),
plus [`samples/gridcraft/`](samples/gridcraft/README.md) (GridCraft workbooks in XLSX/XLS/ODS/CSV/TSV, a chart workbook, a big-workbook performance sample, and damaged files)
and [`samples/effectcraft/`](samples/effectcraft/README.md) (EffectCraft-specific samples — transparent PNG sequence, Lottie sample, damaged projects — reusing the FilmCraft/PhotoCraft media),
each with a guide to what the files are for and where they came from.

**Easiest way to get them onto a phone or tablet:** download
[`photocraft-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/photocraft-samples.zip)
(26 MB),
[`filmcraft-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/filmcraft-samples.zip)
(15 MB), and/or
[`vectorcraft-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/vectorcraft-samples.zip)
(132 KB), and
[`launcher-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/launcher-samples.zip)
(5 KB), and
[`gridcraft-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/gridcraft-samples.zip)
(167 KB), and
[`effectcraft-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/effectcraft-samples.zip)
(8 KB, plus the FilmCraft/PhotoCraft zips above for footage) from the [samples-v1 release](https://github.com/Afnankabiro/artcraft-android-testing/releases/tag/samples-v1),
unzip on the device, and copy the folder to your test folder. The zips contain
the same files as `samples/` in this repo, with each app's sample guide inside
the unzipped folder.

## License

The handbook and checklists in this repo are MIT-licensed (see `LICENSE`).
Sample files keep their own licenses — see [`samples/README.md`](samples/README.md).
