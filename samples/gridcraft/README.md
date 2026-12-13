# GridCraft sample files

Ready-made test workbooks for the [GridCraft checklist](../../gridcraft-checklist.md).
Copy the files you need to your test device. **Work on copies** — several checks
overwrite or deliberately damage files, and the copies in this repo should stay
pristine for the next tester.

## What's here

| File | What it is | Used for |
|---|---|---|
| `budget.xlsx` | One sheet: 6 months of income/expenses with Savings `=B-C` and savings-rate `=IF(...)` formulas, currency/percent formats, bold total row (`=SUM`), frozen header row, header filter, and a conditional-format rule (savings over $1,000 highlight green) | Editing, formulas, formats, conditional formatting, freeze panes, filters (§5–§8) |
| `data.xlsx` | `Sales` sheet (20 dated rows: region/product/units/price, Revenue `=Units*Price`, filter, frozen header) + a `PriceList` lookup sheet | Sorting/filtering, lookups (VLOOKUP/XLOOKUP-style), date handling (§5, §8–§9) |
| `workbook.xlsx` | Three sheets (`Cover`, `Data` with 4 items, `Summary` with cross-sheet `=SUM(Data!…)` / `=AVERAGE(Data!…)` formulas) | Multi-sheet workbooks and cross-sheet references (§2, §8) |
| `chart-data.xlsx` | 6 months of visits/signups with a native Excel column chart anchored on the sheet | Chart import/rendering and data-linked chart edits (§10) |
| `legacy.xls` | Old-format (97–2003) workbook: small table with line-total and total `SUM` formulas and a header style | Legacy `.xls` opening: values, formulas, number formats (§5) |
| `sample.ods` | OpenDocument spreadsheet: date/item/quantity/note rows (one accented note) | ODS import (§5) |
| `sample.csv` | UTF-8 CSV with quoted commas, embedded quotes, and accented names/cities | CSV import, quoting/encoding (§5, §6) |
| `sample.tsv` | Tab-delimited version of a small product table | TSV import (§5) |
| `semicolon.csv` | European-style CSV: semicolon delimiters, decimal commas (`12,50`) | Delimiter/decimal detection on import (§5) |
| `big-workbook.xlsx` | Sales sheet expanded to ~15,000 data rows (90k+ cells, Revenue formulas) plus a `Notes` sheet explaining it | Big-workbook scroll/edit/recalc performance (§17) |
| `corrupt/empty.xlsx` | Zero-byte file | Problem files (§17) |
| `corrupt/truncated.xlsx` | `budget.xlsx` cut short (512 bytes) | Problem files (§17) |
| `corrupt/text-as-spreadsheet.xlsx` | Plain text renamed to `.xlsx` | Problem files (§17) |
| `corrupt/zip-as-spreadsheet.xlsx` | A zip containing a text note, renamed to `.xlsx` (right container, wrong contents) | Problem files (§17) |

**Easiest way to get them:** download
[`gridcraft-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/gridcraft-samples.zip)
from the samples-v1 release, unzip on your device, and copy the
`gridcraft-samples` folder to your test folder. It contains everything above
plus a copy of this guide inside the folder.

(Remember the in-app samples too: **File → New → Sample** in GridCraft itself
offers the built-in sales/budget/grades examples — the checklist uses those for
its rendered-dashboard checks. Importing `budget.xlsx` above should calculate to
the same kind of totals, which makes it a good cross-check.)

Not bundled (use your own copies if you want to test those rows, otherwise write
“Not tested”): macro workbooks (`.xlsm` — they must open without running macros),
Excel templates (`.xltx`/`.xltm`), and `.xlsb` files.

## Where they came from (licenses)

All files in this folder were **generated locally for this repo** with Python
(openpyxl for `.xlsx`, xlwt for the legacy `.xls`, odfpy for `.ods`, and plain
text writers for the CSV/TSV files) from invented made-up data — no third-party
workbooks, no real people's data. The generation approach (sheet names, formulas,
formats) is described in the table above so any tester can recreate equivalent
files in any spreadsheet app if needed.
