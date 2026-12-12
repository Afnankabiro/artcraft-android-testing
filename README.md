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

Each checklist starts with a short Quick check (~20 minutes, every new version),
followed by the Full check and Extra checks, and a “Things that have broken
before” list distilled from real bug reports.

## Sample files

Sample files live in [`samples/`](samples/README.md) (PhotoCraft photos/layered
files/RAW/damaged files) and [`samples/filmcraft/`](samples/filmcraft/README.md)
(FilmCraft test clips in several codecs and containers, audio, captions, and
damaged media), each with a guide to what the files are for and where they came from.

## License

The handbook and checklists in this repo are MIT-licensed (see `LICENSE`).
Sample files keep their own licenses — see [`samples/README.md`](samples/README.md).
