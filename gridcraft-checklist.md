# GridCraft checklist

Use this with the [Tester handbook](tester-handbook.md) — it explains how to edit
this file, how to download CI builds from GitHub, how to send your finished checklist
back to us, and lists the checklists for our other apps (see
[Checklists in this folder](tester-handbook.md#checklists-in-this-folder)). This file
only covers **GridCraft**: opening and saving workbooks, entering and formatting cells,
formulas, sorting/filtering, tables/pivots/charts, sound-free grid editing by touch,
pen, mouse, and keyboard, printing and exporting, and the phone-specific bits around
them (file-choosing screens, turning the phone, desktop-style windows, and so on).

Fill in the test record below first, then work through the checklist in a Markdown
editor — tick a box by changing `[ ]` to `[x]` (handbook:
[“Editing the checklist”](tester-handbook.md#editing-the-checklist)). If anything
goes wrong, write what happened beside that line — no separate report is needed. For
anything involving workbook files, put the sample file(s) you used in your zip (see handbook).

## Your test record — fill this in first

| | |
|---|---|
| Your name | |
| Date | |
| CI build tested (the name or date we gave you) | |
| GridCraft version shown in About (if shown) | |
| Device (model + Android version) | |
| Installed fresh, or over the previous version? | |
| Quick check, Full check, or Extra checks? | |
| Anything else about how you tested (pen, mouse, real keyboard, keyboard app — only if relevant) | |
| **Ready to release?** Yes / No | |

**Files to have ready** — most are already in **`samples/gridcraft/` in this repo**
(see [`samples/gridcraft/README.md`](samples/gridcraft/README.md)):

- `budget.xlsx` (formulas, formats, frozen header, filter, conditional formatting), `data.xlsx` (sales rows + PriceList lookup sheet), `workbook.xlsx` (three sheets, cross-sheet formulas), `chart-data.xlsx` (native Excel chart), and `big-workbook.xlsx` (~15,000 rows for the performance section).
- `legacy.xls` (old-format workbook), `sample.ods`, `sample.csv` (quoted/UTF-8), `sample.tsv`, and `semicolon.csv` (European delimiters/decimals).
- Damaged copies in `corrupt/` (empty, cut-short, text-renamed, zip-renamed) — copy one to your device before using it.
- Useful extras if you have them (otherwise write “Not tested”): a macro workbook (`.xlsm`), an Excel template (`.xltx`), an `.xlsb` file, and a font file you are allowed to use for testing.

## Not in GridCraft — please don't report these as broken

GridCraft is still being built. Mark these **“Not in this version”**. They are only a
problem if they worked in the last version you tested, or if tapping where they should
be crashes the app.

- Opening Apple Numbers files (`.numbers`) — that is the separate Values app in the launcher catalog.
- Running Excel macros (`.xlsm` files open their sheets/data; macros themselves must **not** execute — see section 5).
- Adding/importing font files from inside GridCraft (use fonts already on the device / in the phone's Fonts folder instead — section 7). Changing a cell's font absolutely must work.
- Editing a pivot table's **source range after creation**, and a dedicated PivotTable tab appearing when a pivot is selected (known limitations — section 10, Extra checks).

Also, calculation/rendering can be slower on very large or formula-heavy workbooks.
Note it if you see it, but it only stops a release if the app **freezes**, work is **lost**,
a saved/exported file is **empty or won't open elsewhere**, or saving makes the screen go
**black and restarts Android's home-screen UI** (seen in earlier versions — section 14).

---

## Quick check — about 20 minutes, every new version

- [ ] 1. Install the new version over the old one. Open GridCraft: it opens without closing straight away, on its Home/start screen, usable — grid text and buttons are tappable/readable at a sensible size, not shrunk so small you'd need to zoom the whole app. (If text is tiny on your device, check section 16's interface-size setting and write where you found it.)
- [ ] 2. Open `samples/gridcraft/budget.xlsx`. Headers are frozen, the filter arrows show, Savings and Savings-rate values are calculated, the conditional highlight shows on savings over $1,000, and the totals row reads $26,200 / $19,200 / $7,000 (check your arithmetic if your build shows different cached values — then edit a number in step 3 to prove live calculation).
- [ ] 3. Change January Expenses from 3100 to 3000. Savings for January and the totals update immediately. Undo (Ctrl+Z or menu) restores 3100 and the totals.
- [ ] 4. Type into empty cells: a number, a date (`2026-02-01`), a percentage (`12%`), and a word. All display as typed/entering as the app describes, using both the on-screen keyboard's letter **and number** rows.
- [ ] 5. Select a cell with text and tap **Bold**, then **Italic** (also try Ctrl+B/Ctrl+I on a real keyboard): both visibly change the cell. Tap again to remove each.
- [ ] 6. Type a formula in an empty cell: `=SUM(B4:B9)` on the budget sheet (or your equivalent) — the correct total appears, and editing a source number updates it.
- [ ] 7. Open `data.xlsx`, sort the Sales sheet by Revenue descending, then filter Region to just **North**. Rows stay intact (each row's date/product/units/price/revenue travel together), and clearing the filter brings everything back.
- [ ] 8. Open `chart-data.xlsx`: the column chart renders with its title and month categories, linked to the cells. Change a Visits value — the chart updates.
- [ ] 9. Save `budget.xlsx` **in place** (File → Save, first save after opening): it must overwrite the same file with **no** file-choosing screen and **no** renamed copy like `budget (1).xlsx`. The screen must never go black during saving.
- [ ] 10. Save As a copy named without an ending (for example `mybudget`): the file that appears in Files is `mybudget.xlsx` — extension added for you. Reopen the saved copy in another spreadsheet app/viewer if you have one: values and formulas intact.
- [ ] 11. Close the document and return to Home: the file you opened/saved appears in **Recent** (it must not stay permanently empty). Close and reopen the app: Recent still lists it and tapping it reopens the right workbook.
- [ ] 12. Export/Print to PDF (section 14): one file screen, progress completes, and the PDF found in Files opens elsewhere showing the sheet values — not formulas, not blank pages.
- [ ] 13. Make unsaved cell edits, wait 10 seconds, then close GridCraft completely (handbook: Force stop). Reopen the workbook/recovery offer: your edits are there (or offered back), and the on-disk file is exactly your last saved version.
- [ ] 14. Try to open the copies in `samples/gridcraft/corrupt/`: clear messages, app stays open, current workbook untouched.

If any of these fail, that's a serious problem — see the handbook and tell us straight away.

---

## Full check

### 1. Opening GridCraft

- [ ] First opening on this device lands on the Home/Backstage start screen (recent files, templates/samples, new/open) — not inside someone else's sample workbook — with the grid text and toolbars at a usable size.
- [ ] **Interface size:** find the setting (**File → Options → Interface size** in current versions) — on phones, tablets, **and Chromebooks/laptop-style Android screens** if you can test one. Setting a larger size makes sheet text and controls readable without magnifying the whole screen; smaller sizes fit more cells. The choice survives restarting the app. If you cannot find any interface-size setting on your device, write beside this line your device model and exactly where you looked — “no scaling option anywhere” is a problem to report, especially on Chromebooks.
- [ ] **Built-in samples:** File → New → Sample (or the start screen's samples) opens the sales dashboard, budget, and grades examples without errors — charts, sparklines, conditional formatting, and frozen headers render as intended in each, and they behave like ordinary editable workbooks (type in a cell, undo it).
- [ ] Installing the new CI build over the previous version completes without errors and keeps documents, settings, and recent files. On Android 11 (if you have a device on it): installing over the previous version completes and GridCraft opens. Otherwise write “Not tested” for Android 11.
- [ ] With airplane mode on, GridCraft still opens local workbooks, edits, calculates, saves, and exports locally.

### 2. Workbooks, sheets, and document lifecycle

- [ ] **Save a brand-new workbook:** one file-choosing screen; typing a name **without** an ending (`book1`) with the default type selected produces `book1.xlsx` in Files — extension added for you, never a nameless-extension file by surprise. The file reopens correctly.
- [ ] **First Save after opening overwrites in place:** open `budget.xlsx`, edit a cell, press Save (title-bar button and File → Save both): the **same file** is overwritten with **no** file-choosing screen, **no** Save As tab detour, and **no** renamed copy (`budget (1).xlsx`). Later saves in the same session behave the same. (This exact behavior broke in earlier versions — check it every release.)
- [ ] **Renamed-externally files:** rename a saved workbook in a file manager (for example add/remove the `.xlsx` ending), open it in GridCraft, edit, and Save repeatedly: GridCraft keeps overwriting **that** file — it must not mint `book1 (1).xlsx`, `book1 (2).xlsx`, … copies on each save.
- [ ] **Save As** writes a new file at the new name/place/format; subsequent saves go to the new file; the original is untouched. **Save a Copy** (if offered) writes a copy without switching your working workbook to it.
- [ ] During every Save/Save As below, watch the screen: it must **never go black and restart Android's home-screen UI** (all apps closing, widgets reloading). Saving completes in-app and the edited file reopens with the edits present (section 14 repeats this for export).
- [ ] **Recent files:** files you open *and* files you save appear on the Home recent list, newest first where shown; they survive a full app restart; tapping one reopens the right workbook; clearing recents works without deleting real files. A permanently empty Recent list is a problem (§Quick check step 11).
- [ ] **Multiple workbooks:** open two workbooks, switch between them (tabs/windows as this version shows), edit both, and save both — neither steals the other's file, active cell, or undo history. In DeX/desktop windows, opening a second file must not silently replace a dirty first workbook: switch back and its unsaved edits are exactly as left.
- [ ] **Closing:** closing a workbook **with unsaved changes** — by File → Close, the phone **Back button**, and the window ✕ in desktop-style windows — always asks about saving first (“Cancel” keeps editing). Back must never just vanish the app with unsaved work and no prompt. Closing a **saved** workbook asks nothing.
- [ ] **Sheets:** add, rename, duplicate, delete, reorder (drag sheet tabs by touch and mouse), color-tab, and hide/unhide sheets. Deleting the sheet you're standing on is guarded/undoable as labeled, and formulas referencing a deleted sheet fail gracefully (error values), not corrupt the workbook.
- [ ] If the file you opened was deleted/moved by another app while GridCraft had it open, saving fails clearly (or offers Save As itself) — never a silent success, and never numbered copies instead.

### 3. Choosing files (the Android file screen)

Every one of these must bring you back to a working grid — choosing a file, including
cancelling, must never close or freeze the app or black out the screen.

- [ ] **Browse buttons must actually open the file screen:** in File → Open, Save/Save As (including its **Browse** button), Export destinations, and every folder-choosing button (fonts folder, import actions), tapping must bring up the Android file screen every time. A Browse button that does nothing, or an Export format you tap that then does nothing at all, is a problem — write beside this line which button/format it was and try once more.
- [ ] **Open:** works from internal storage, SD card (if you have one), and a cloud folder (if shown). **Several files at once:** every picked workbook/CSV opens (as its own workbook/tab as designed) — none silently missing, none opened twice.
- [ ] **Save / Save As / Export:** the screen starts with a sensible suggested name; names with spaces, accents (for example `Résumé budget.xlsx`), brackets, and very long names save correctly; choosing a name without an ending gets the selected format's ending added (`book1` → `book1.xlsx`, `data` → `data.csv`) — and typing a *different* ending than the selected type either follows your ending as labeled or warns, never silently writes wrong-format content under a trusted name. Choosing a taken name asks before replacing it.
- [ ] **Cancel** in every kind of file screen returns you to the workbook exactly as it was. No blank replacement workbook, no half-imported sheets, no waiting spinner forever.
- [ ] Turn the phone, or go to the home screen and come back, **while a file screen is open**. Coming back still finishes the job you started.
- [ ] **If no folders/files show, or a permission message appears:** GridCraft must lead you to the Android permission screen, or **Settings → Apps → GridCraft → Permissions** must offer the storage choice there. An unexplained empty file screen with no permission anywhere to allow is a problem.
- [ ] **Folders:** choosing an export/import folder works; reopening a file screen starts in a sensible folder (last-used where shown); cancelling is harmless.

### 4. Opening files from other apps, sharing, and drag and drop

GridCraft should offer itself for `.xlsx`, `.xlsm`, `.xltx`, `.xltm`, `.xls`, `.xlt`, `.xlsb`, `.ods`, `.csv`, and `.tsv`.

- [ ] In Files or another spreadsheet app, choose **Open with → GridCraft** for `budget.xlsx`, `legacy.xls`, `sample.ods`, and `sample.csv`. Each opens in GridCraft with values/formats as section 5 describes — not blank, not garbled.
- [ ] Share one workbook, then **several files at once**, to GridCraft (chat, mail, Files): all arrive. Sending files **while GridCraft is already running** opens/imports them without needing a tap first, and never discards unsaved edits in the open workbook.
- [ ] **Drag and drop** (split screen, from Files or a browser): dropping a workbook/CSV onto the start screen or an open workbook imports/opens it as labeled; dropping **several files at once** keeps **every one** — only the first arriving is a problem. Dragging a selected **range of cells** between two open GridCraft documents (if your build shows them side by side) copies/moves it as labeled.
- [ ] Opening a file this way and then saving it back to its original place works (sections 2–3) — including reopening it later from Recent or Files after a full app restart.
- [ ] A damaged/unsupported file delivered any of these ways shows a clear in-app message; the current workbook is unharmed (section 17).

### 5. File types: open, edit, save, reopen elsewhere

For each row: open the sample, confirm values (and formulas where the row says so), make a small edit, save/export, then reopen in GridCraft **and** in another spreadsheet app/viewer (Excel, LibreOffice, Google Sheets, or a viewer if you have one). An empty, damaged, or won't-open-elsewhere file is a serious problem; a row that is honestly “Not in this version” should say so in the app, not crash.

| File | Open in GridCraft | Edit / save / reopen elsewhere |
|---|---|---|
| `budget.xlsx` / `workbook.xlsx` (`.xlsx`) | Values, formulas, formats, freeze panes, filters, conditional formatting, and multi-sheet/cross-sheet references all as generated (§6–§10) | Saved `.xlsx` reopens elsewhere with same values, formulas, and formatting; cached results are present even before the other app recalculates |
| `data.xlsx` | 20 sales rows + PriceList sheet readable; Revenue formulas calculate | Same, plus your sort/filter results if you saved them |
| `chart-data.xlsx` | Native Excel chart renders from its cells (§10) | After editing a value and saving, the chart in the other app shows updated data |
| `legacy.xls` (97–2003) | Opens with values, formulas (line totals and SUM), and number formats (some styling/objects may not carry — those losses should be a note, not corruption) | Save As `.xlsx` here, then open elsewhere: same numbers/totals |
| `sample.ods` | Opens with saved values (dates as dates, quantities as numbers, accented note intact). Formulas may arrive as values — that import mode is acceptable if the app says so; wrong values are not | Save As `.xlsx`, reopen elsewhere: values correct |
| `sample.csv` (UTF-8, quoted commas/quotes) | Columns split correctly, quoted commas stay inside fields, `Anaïs/Zürich/München` render correctly (not `Ã¼` mojibake) | Export CSV (§14) and compare contents |
| `sample.tsv` | Tab-separated values land in separate columns | — |
| `semicolon.csv` | Semicolon delimiters are detected (or a clear import choice is offered): Amount values arrive as **numbers** (12.5, 18, 7.25), not text `12,50` glued into one column | Saving as `.xlsx` keeps them numeric |
| `.xlsm` / `.xltx` workbook or template (your own copy, if you have one) | Opens its sheets/data **without running any macros**; a template starts a new workbook based on it and Save As never overwrites the template file | Saved copies open elsewhere with data intact |

- [ ] **Same-name safety:** open `budget.csv`-style twins deliberately — with `data.xlsx` open, export/save a copy as `data.csv` (or `.ods`) in the same folder: `data.xlsx` on disk is unchanged until you actually save it, and the export contains only its own format's contents. The files must never overwrite or cross-write each other.
- [ ] **Shorter-overwrite:** save a small workbook over a previously large one at the same path (via Save As to the same chosen file): reopening it in another app shows no leftover trailing data from the bigger old file.
- [ ] A workbook from Excel/LibreOffice/Google Sheets (export any small file from another app if you have one) opens here with values/formulas/formatting intact — report anything that vanishes, turns into values-only unexpectedly without a note, or imports at the wrong size.

### 6. Entering and editing cell data

- [ ] Tapping a cell and typing reaches the **formula bar / in-cell editor** with the text cursor in the right place; the on-screen keyboard opens on tap. Dismiss the keyboard, tap a cell or the formula bar again: it **comes back** and focus returns to the cell you tapped.
- [ ] **Numbers type as numbers everywhere:** digits on the on-screen keyboard's number row, the hardware keyboard's number row (and numpad if present), and symbols (`@ & % ?` etc.) all land in cells and in formulas. Letters working but digits doing nothing is a problem — note which keyboard (soft/hardware, device model) beside the line.
- [ ] Values are interpreted as labeled: `12%` shows 12% (0.12 stored — verify via a `=cell*100` probe or format display), dates typed as `2026-02-01` become dates (right-aligned/sortable as dates), `TRUE` shows as a boolean value, and long account-style numbers keep their full precision as entered (no silent rounding to scientific gibberish unless the format says so).
- [ ] **Leading zeros:** type `00123` into a General cell (becomes 123 — normal), then format a cell as **Text** first and type `00123` again: it stays `00123` on screen, on reopen, and in a CSV export.
- [ ] Enter commits and moves down; Tab commits and moves right; typing over a selected cell replaces its contents; editing with F2 (or double-tap) puts the cursor inside the existing text/formula. **Esc** during an edit **cancels** and restores the cell's original content (test this specifically — Esc must work in-cell, not just close dialogs).
- [ ] A literal formula-looking entry can be forced as text (leading apostrophe where your build supports it): `' =SUM(A1:A2` displays as text, not a calc error.
- [ ] Text overflowing into empty neighbor cells displays across; entering anything in the neighbor truncates the overflow display honestly (no clipped half-rendered text left over).
- [ ] **Non-Latin scripts in cells:** type or paste Arabic (and Hebrew/CJK if your keyboard offers them) into cells — letters render connected/shaped and in the right order (never a row of empty boxes `□□□□` or reversed disconnected letters), right-aligned text aligns right as labeled, and it survives save/reopen and CSV export (UTF-8). Digits inside Arabic text stay in the right places.
- [ ] Undo/redo of typing: one Undo removes a whole typing burst in a cell (not letter-by-letter); Redo restores it; Undo after a paste/format/fill step undoes just that step.

### 7. Cell formatting

- [ ] **Bold and Italic work — both ways:** toolbar buttons tapped by finger/mouse **and** Ctrl+B/Ctrl+I on a real keyboard visibly bold/italicize the selected cell(s) (buttons highlight, cells change, saving/reopening keeps it). Underline works too; double-underline (if offered) also actually applies. A button that highlights but changes nothing is a problem.
- [ ] **Font changing works:** select cells, change the font family and size from the Home/font controls — the cells' rendered text changes to the chosen font (compare `budget.xlsx` before/after). The font list opens without freezing and includes the device's system fonts; fonts you placed in the phone's **Fonts** folder (internal storage → Fonts, with file access allowed) also appear in the list. (GridCraft has no in-app “add font file” menu — fonts arrive via the device folder; don't report the missing menu as a bug, but a font that *is* in the list must apply.)
- [ ] Font color, fill color, borders (styles/edges as offered), alignment (left/center/right, vertical, wrap text, indent), and text rotation (if offered) apply live by touch and mouse and survive save/reopen in `.xlsx`.
- [ ] **Number formats:** apply Currency, Accounting-style, Percent, Date, Time, Fraction/Scientific and custom decimal places where offered — displayed values change as labeled without altering the stored value (probe with a formula referencing the cell). Negative numbers show as labeled (minus or red parentheses per format).
- [ ] **Clear Formatting** resets a formatted cell to General while keeping its contents; clearing contents (Delete key/button) leaves formatting as labeled in your build — verify by retyping.
- [ ] **Edit-mode contrast:** entering a cell to edit (double-tap/F2) must not flip the text to an unreadable contrast (washed-out or invisible against its fill); exiting edit mode restores the normal display. Check a white-on-dark filled cell both ways.
- [ ] **Freeze panes:** freeze the header row on `data.xlsx`, scroll down hundreds of rows — headers stay; unfreeze restores normal scrolling; freeze state survives save/reopen.
- [ ] Column widths and row heights: drag boundaries by touch and mouse (pointer must show the resize shape over a boundary — section 12), double-tap/double-click a boundary to auto-fit where offered, and set exact widths where fields are offered. Resized dimensions survive reopening.

### 8. Formulas and calculation

- [ ] **Recalculation is live:** on `budget.xlsx`, change any Income/Expenses figure — Savings, savings-rate, and totals update before you move away. On `data.xlsx`, change a Units value — that row's Revenue updates, and a `=SUM(F2:F21)` probe you add updates too.
- [ ] **Fill handle copies formulas correctly:** fill `=B4-C4` down the budget column (drag the small corner handle by touch, pen, and mouse): each filled cell references its own row (relative references move). Fill a formula containing an absolute reference (`$B$3` style, typed exactly) across/down: the locked reference stays put in every copy (inspect a filled cell's formula bar to confirm).
- [ ] **Cross-sheet references:** on `workbook.xlsx`, change a Qty on Data — Summary totals/`AVERAGE` update. Rename the Data sheet — Summary formulas still resolve (or update as labeled), never `#REF!` silently without explanation on a simple rename.
- [ ] **Common functions spot-check** (type them fresh, don't only trust the samples): `SUM`, `AVERAGE`, `COUNT`/`COUNTA`, `MIN`/`MAX`, `ROUND` (to 0 and 2 decimals), `IF` (both branches), `IFERROR` (fallback on a deliberate `/0`), and a lookup — try `VLOOKUP` for a product's price from `PriceList`, and `XLOOKUP`/`INDEX+MATCH` if your build's function list offers them instead/as well. Results must match hand calculation; a function in the list that errors on valid input is a problem.
- [ ] **Dynamic arrays / modern functions** (only as far as your build's function list offers them): a spill formula (for example `=UNIQUE(...)` or `=FILTER(...)` over the Sales regions if available) spills into neighboring empty cells and updates when source data changes; typing into a spill cell shows the spill-blocked message as labeled rather than overwriting silently.
- [ ] **Formula entry help:** typing `=` and a few letters shows function suggestions/help (where offered) that insert the correct name with parentheses/arguments cursor placement; pressing F4 or the toggle-ref key (where offered) cycles relative/absolute references on the reference under the cursor.
- [ ] **Errors are values, not crashes:** `=1/0` shows a divide-by-zero error value; `=NOSUCHFUNC(1)` shows a name error; `="a"+1` shows a value error — in each case the app keeps working, other cells calculate, the error cell shows the error (not blank, not 0), and saving/reopening preserves the behavior. Deliberate circular references (`A1` pointing at `B1` pointing back at `A1`) produce a clear circular-reference warning and a usable app (your edit can be undone) — never an endless recalculation freeze.
- [ ] **Calculation mode** (Auto/Manual toggle, if offered): in Manual, edits don't recalc until you invoke recalculate (key/button as labeled), then all pending results update at once; back in Auto, live recalc resumes. The mode persists per workbook/app as labeled.

### 9. Sorting, filtering, Find & Replace

- [ ] **Single-column sort:** sort `data.xlsx` Sales by Revenue, largest first — each row stays intact (date/region/product/units/price/revenue travel together; verify three spot rows against the originals and via a checksum-style SUM of Units before/after). Sort by Date ascending restores chronological order.
- [ ] **Multi-level sort:** sort by Region A→Z, then Revenue within region (two/three-level dialog as offered) — groups are internally ordered correctly. Sorting treats numbers numerically (9 before 20 before 100 — never text order) and dates chronologically.
- [ ] **Header-row choice:** sorting with “my data has headers” on never sorts the header text into the data; turning it off sorts row 1 as data — first/last rows verified both ways.
- [ ] **AutoFilter:** open the Region filter on `data.xlsx`, uncheck everything except **North** — only North rows show, row numbers reflect filtered state, and a SUBTOTAL-style probe (if you add `=SUBTOTAL(109,F2:F21)`) sums only visible rows. Clear the filter: all rows return with values intact. Filtering by a text value containing accents (`Anaïs` in the CSV sample, after importing) works.
- [ ] **Find:** find all cells containing `Widget` (count matches shown), jump to next/previous wraps correctly; Find with “whole cell” finds only exact matches.
- [ ] **Replace:** Replace All `Widget` → `Gadget Pro` in a *copy* of the sample — count reported matches the preview, formulas referencing the old text (if any of yours do) update or are reported as labeled, and one Undo restores every replaced cell. Replace inside formulas only with the formulas option explicitly on (where offered).

### 10. Tables, pivot tables, charts, sparklines, and pictures

- [ ] **Structured table:** convert the `data.xlsx` Sales range into a table (Insert Table) — header/filter buttons appear, banded styling applies, and adding a row at the bottom extends the table with formulas (base one Revenue formula in the table and check new rows compute it). Removing/duplicating the table styling changes look without damaging data.
- [ ] **Pivot table (create/refresh):** create a pivot from Sales by Region with SUM of Revenue — totals match hand sums from the sheet. Edit a source Units value: the pivot updates on refresh/presently as labeled. Group dates by month (if date grouping is offered) and show values as % of total (if offered) — percentages sum to ~100.
- [ ] (Extra, known limitations) **Pivot source range & contextual tab:** with a pivot selected, look for (a) a PivotTable contextual tab/menu appearing, and (b) any way to change the pivot's source range after adding a new source row. Current builds are known to lack both — record exactly what you find beside this line (what exists, what's missing) rather than marking the whole section failed for it.
- [ ] **Charts (imported):** `chart-data.xlsx`'s chart renders with both series, month categories, title, and axes; selecting the chart outlines its source cells; changing a Visits number updates the chart bar.
- [ ] **Charts (created):** select months + both series on `chart-data.xlsx` (or Sales data), insert a column chart, then switch its type to Line (and Pie for a single series if offered) — data labels/legend/axis titles as offered update live; drag the chart to a new position, resize it, and move it to another sheet — it stays linked. Deleting a source row removes/adjusts its category cleanly (no crash, no phantom series I).
- [ ] **Sparklines:** in the built-in sales **Sample** (section 1), sparklines render next to their data; change a source value and the sparkline follows. Inserting a sparkline on `budget.xlsx` (if offered) tracks its source range the same way.
- [ ] **Pictures:** insert `../photo-great-wave.jpg` (Insert → Picture) — it lands at a sane size anchored as labeled; move/resize it by touch and mouse; it saves in `.xlsx` and reopens in Excel/other apps in the same place/size. A transparent PNG keeps its transparency. (Extra: static in-cell pictures — a picture set **into** a cell should fit the cell and move/sort with its row if your build offers in-cell pictures.)

### 11. Conditional formatting, validation, and outlining

- [ ] **Conditional formatting is live:** on `budget.xlsx`, lower a month's Expenses until Savings drops to/below $1,000 — the green highlight disappears; raise it back — highlight returns, all without touching the rule. Add your own rule on a copy (for example: Revenue over 200 gets bold/red text): it applies immediately and after reopening.
- [ ] **Data validation** (if offered): set a dropdown list (North/South/East/West) on a spare Region cell — the dropdown opens by touch/mouse/keyboard and choices enter correctly; set a whole-number-between rule and type an out-of-range value — it is rejected/warned as labeled, in-range values pass.
- [ ] **Outlining/grouping** (if offered): group the monthly budget rows, collapse the group (totals still sum correctly via SUBTOTAL-style formulas where present), expand again — no data loss either way.
- [ ] (Extra) **Flash Fill / Text to Columns / Remove Duplicates** (each only if your build's Data tab offers it): Text to Columns splits `Anaïs-12` style combined text (make one in a spare column) at the chosen delimiter; Remove Duplicates on a duplicated copy of the Region/Product columns leaves exactly the unique rows and reports how many were removed; Flash Fill completing a patterned column (for example extracting first names from full names you type two examples of) fills the rest as previewed and stops at the pattern you taught it.

### 12. Fingers, pen, mouse, touchpad, and a real keyboard

Skip any part you don't have the hardware for, and write “Not tested”.

**Fingers (touch)**

- [ ] Tap selects exactly the tapped cell; **dragging across cells selects that range** — the drag must *not* trigger fill/copy behavior (autofill belongs only to the small fill handle at the corner). Undoing after an accidental fill works in one step if it happens.
- [ ] **Fill handle by touch:** dragging the selected range's corner handle down copies values/formulas with relative references shifting (section 8), and a number series (1,2,3 → fill) increments if your build supports series fill.
- [ ] Double-tap a cell edits it (keyboard opens in the cell); long-press a cell/range opens its context menu (copy, paste, clear, format as offered) without changing the selection unexpectedly. Pinch zooms the **sheet** (cells grow/shrink, grid text stays crisp, zoom % shows) without zooming the whole app UI; two-finger drag pans a zoomed sheet; flick scrolling coasts and stops on touch.
- [ ] Sheet tabs scroll sideways by touch when many sheets exist; the “add sheet” control stays reachable; long lists (function suggestions, filter value lists, font list) scroll by finger with scrollbar/thumb where shown.

**Pen (stylus), if you have one**

- [ ] Pen taps/drags behave like touch for selection and filling, with tip accuracy on cells and handles (no offset at any zoom). Finger touch still works normally alongside the pen (pen mode, if offered, must not make finger taps paint/fill unexpectedly — note beside the line which mode you were in).

**Mouse and touchpad, if you have them**

- [ ] Mouse works **everywhere**, wired or Bluetooth, phone or tablet or DeX: clicks register on cells, ribbon buttons, menus, dialogs, sheet tabs, and chart/table objects — a pointer that moves/scrolls but whose clicks do nothing (while finger taps work) is a serious problem. Click-drag after a click still works; the second click is never dead.
- [ ] **Right-click opens the cell/context menu** (copy, paste, insert/delete rows/columns, format as offered) and never behaves as a left-click — test in **Samsung DeX with an external monitor specifically** (right-click-on-a-cell doing *nothing* in DeX is a known earlier report), in normal phone/tablet mode, and on a Chromebook if you have one. Right-click-drag in DeX must also be able to extend a selection.
- [ ] **Click-drag cell selection in DeX:** pressing on a cell and dragging across cells (in DeX with a mouse) selects the swept range — it must not do nothing while only handle-dragging works, and must match non-DeX behavior. Verify the Name Box/range readout agrees with the highlighted cells.
- [ ] **Pointer shapes follow the pointer:** normal arrow over cells; **horizontal resize arrows over column/row boundaries and while drag-resizing** them; move/precision cursors over the fill handle; text cursor in edit mode — and the shape **updates when you move away** (never stuck showing resize arrows over ordinary cells).
- [ ] Mouse wheel scrolls the sheet one notch per step with no coasting double-step (Ctrl+wheel zooms the sheet where offered); touchpad two-finger scroll pans sheet and panels smoothly, pinch zooms, tap-to-click clicks, two-finger tap right-clicks where supported.

**Real keyboard, if you have one**

- [ ] Navigation: arrows move cell by cell; Tab moves right (and wraps as labeled), Enter commits and moves down (Shift+Enter up where offered), **F2** edits the current cell, **Esc** cancels the edit restoring original content *and* closes dialogs/menus (test Esc in all three places), Home/Ctrl+Home goes to A1, Ctrl+End goes to the used range edge, Page Up/Down scrolls by screen.
- [ ] Shortcuts each fire once: **Ctrl+Z/Y** undo/redo, **Ctrl+C/X/V** copy/cut/paste (section 13), **Ctrl+S** save, **Ctrl+O** open, **Ctrl+P** print, **Ctrl+F** find, **Ctrl+H** replace, **Ctrl+B/I/U** formatting (section 7), **Ctrl+Home** above, **Delete** clears the selected cell/range contents (Clear Contents vs Formats only as labeled — verify which you got by retyping). Alt keytip sequences for ribbon tabs (press-and-release Alt/F10, then letters, where your build shows keytips) activate the shown commands.
- [ ] **Numbers and symbols** type into cells and the formula bar from the number row and numpad (same check as section 6 — on some devices/keyboards digits previously failed while letters worked; note device + keyboard beside the line).
- [ ] **Another language on a real keyboard:** first turn that language on for physical/Bluetooth keyboards in Android settings (where this is differs by phone — look under keyboard/input settings, or the connected Bluetooth keyboard's settings). Switch layout and type into cells: Arabic/Hebrew/CJK characters land correctly-shaped (not Latin, not boxes); formula entry still accepts `=` formulas with English function names unless your build's locale mode says otherwise (note what you find).
- [ ] In **Samsung DeX** with a hardware keyboard: one Backspace/Delete press deletes exactly one character/content once, and one Ctrl+V pastes exactly once — no doubling (earlier builds doubled every special key in DeX).
- [ ] The on-screen keyboard never steals hardware keys, and hardware modifiers (Ctrl/Shift/Alt/Fn) never stick after release.

### 13. Clipboard and cross-app pasting

- [ ] Copy a range and paste it elsewhere on the sheet: values, formulas (with references shifting as labeled), and formatting arrive at the anchored top-left cell of the target; pasting over content warns/overwrites as labeled and undoes in one step.
- [ ] **Paste Special** (if offered): pasting values-only (no formulas), formats-only, and with **Transpose** each do exactly that (transposed paste swaps rows/columns), including the keyboard sequence your build documents (for example Alt+F10 keytips) where shown.
- [ ] **From WordCraft (if installed):** copy a small bordered table in a WordCraft document and paste it into GridCraft — cells distribute into the grid (each cell's text in its own cell, table borders/formatting as far as supported), not everything crammed into the first cell. Copy a range here and paste it into a WordCraft table — same expectation in reverse. If WordCraft isn't installed, write “Not tested”.
- [ ] **From a browser/other spreadsheet app:** copy a small table from a web page (or another spreadsheet app if you have one) and paste into GridCraft — it lands as cells, not one giant block of tabbed text in a single cell (unless your build clearly offers an import/text choice first).
- [ ] **From the clipboard panel:** copy text/picture via the on-screen keyboard's clipboard (for example Gboard's panel) and paste — text pastes into the cell/editor, a copied picture pastes as a picture object (a “current app cannot paste images here” message is a problem).
- [ ] Shortcuts, ribbon buttons, context menus, and on-screen buttons copy/cut/paste identically, exactly once.

### 14. Printing and exporting

- [ ] **Page Setup exists and works:** paper size (Letter/A4 as offered), orientation, margins, and print area (if offered) are settable in Page Layout/Page Setup and are honored by the print preview and PDF — “no place to set paper size” is a problem to report beside this line with your device.
- [ ] **Fit and scaling:** Fit Sheet/Page (where offered) scales the sheet into the preview pages as labeled; headers/footers (page numbers/title if offered) print where placed; repeating title rows (Print Titles, if offered) repeat on page 2 of `data.xlsx` printed long.
- [ ] **Print:** File → Print must do something real — either it opens the **Android print screen** (choose a printer or “Save as PDF”, copies/pages; Cancel returns untouched) or it prints to PDF through one file screen. The preview shows calculated values (never raw formulas unless you explicitly chose “print formulas” if offered), correct page breaks, and frozen-header repeats. A Print button that does nothing or errors silently is a problem.
- [ ] **Export to PDF from File → Export** (where offered): one file screen, progress completes, and the PDF found in Files opens in PdfCraft/a viewer with values, formatting, and charts as on screen. Watch the whole export: the screen must never go black or restart Android's home-screen UI (earlier builds black-screened on Save/Export — section 2).
- [ ] **Export CSV:** exports the **current sheet only** as UTF-8 CSV — accents (`Anaïs`), quoted commas/quotes, and numbers survive a re-import into GridCraft or another app; formulas export as their calculated values.
- [ ] **Export/share elsewhere** (where offered): saving as `.xlsx` (or sharing the file via Android share) produces a file other spreadsheet apps open with formulas intact (section 5 cross-check), at the exact name/place you chose — findable in Files, never only inside GridCraft.

### 15. Settings that should stay changed

For each one: change it, close GridCraft completely, reopen it, and check. The
**Quick check** doesn't cover these — they are Full check items.

- [ ] **Interface size** (File → Options → Interface size, section 1): the chosen size applies to grid text, ribbon, and dialogs (not just one panel), persists after restart, and remains changeable on every device type you test (phone, tablet, Chromebook).
- [ ] Theme (light/dark and any studio themes offered): applies everywhere including the grid surround and dialogs, follows the phone's light/dark switching when set to system, and survives restart — calculated cell colors themselves don't shift with theme.
- [ ] App language: choosing another language actually translates menus/dialogs **and still applies after restarting** (a saved setting that doesn't apply is a problem); workbook contents/formulas remain canonical underneath (saved `.xlsx` formulas stay English-named for other apps, as the app describes).
- [ ] Calculation mode (Auto/Manual, section 8) and any default-font/default-number-format for new workbooks (if offered): new workbooks inherit them and they persist.
- [ ] Gridlines/row-column headers visibility defaults, recent-files list (and clearing it), autosave/recovery preferences (section 16), and any custom keyboard shortcuts (section 12) persist after restart.
- [ ] Also confirm after installing a new version over the old: settings above, recent files, and workbook files are all still there.

### 16. AutoSave and crash recovery

GridCraft auto-saves work in the background (including writing opened files back to
where they came from when the app loses focus) and keeps recovery copies of unsaved work.

- [ ] **AutoSave while editing:** with autosave on, make several edits over a minute without pressing Save — the work is kept recoverable (autosave/recovery, and for an opened file its on-disk contents updated as the setting describes), with no file screen interrupting and no numbered duplicate copies appearing in your folder.
- [ ] **Background flush:** edit an opened workbook, switch to another app for a minute (or press Home), then open that file in Files/another spreadsheet app: where autosave-to-file is on, your latest edits are already in the file without an explicit Save. Turn autosave off where the app allows it and confirm this no longer happens (file holds only manual saves).
- [ ] **Recovery after a sudden close:** make edits to a **saved** workbook and separately in a **brand-new never-saved** workbook, wait at least 10 seconds after the last edit, then close GridCraft completely (handbook: Force stop — swiping it away may not be enough) and reopen. Edits are present on reopening the saved file or offered back through recovery for the new workbook (including via File → Recover where offered) — for both cases, as this version describes. Losing only the last few seconds is acceptable to note; losing everything since the last manual save is a problem.
- [ ] **File → Recover page opens properly:** the recovery page/screen loads (list of recoverable workbooks or a clear “nothing to recover” state) — it must never sit black with a stuck “unavailable or still loading” message forever. Discarding a recovery copy asks for confirmation and it stays gone after restart.
- [ ] **After recovery:** continue editing the recovered workbook and save it normally — the saved file contains the recovered edits end-to-end (settings/files from disk before recovery are untouched until you save).
- [ ] **Clean quit:** closing normally and reopening the saved workbook shows exactly the saved state; recovery does not resurrect edits you intentionally undid/deleted before quitting, and saved workbooks don't prompt recovery on every launch. Two dirty workbooks + force-stop: recovery offers/restores **both**, each with its own correct contents.

### 17. Window, display, lifecycle, performance, and problem files

- [ ] **Rotation:** turn the phone sideways and back — while editing a cell, with a dialog (Format Cells, Page Setup, Export) open, and mid-fill-drag is not required: active cell, selection, freeze panes, sheet tabs, and dialogs survive fully on screen.
- [ ] **Split screen / small windows:** with GridCraft beside Files/a browser, resizing works live, drag-and-drop works (section 4), and leaving split screen restores the layout. In a small desktop-style window (DeX, Chromebook/Google Book, resizable window — if you have one): menus/toolbars are not cut off, taps land exactly on visible cells/buttons (not below them), and launching the app **already in a small window** does not exit during startup.
- [ ] Leave GridCraft open, use other apps for several minutes (ideally filling memory), lock/unlock, and come back: same workbook, active cell and any in-progress edit intact as labeled (committed or cleanly cancelled — never half-typed text merged/duplicated into the cell). Returning must not dump you on a blank grid.
- [ ] **Phone Back button, in order:** keyboard open → closes keyboard; cell edit in progress → cancels/commits as labeled (never loses the workbook silently); dialog/menu open → closes only that; dirty workbook → save prompt (section 2); clean start screen → leaves the app as designed.
- [ ] Set Android's text/display size to the **largest**: GridCraft stays usable — ribbon, formula bar, sheet tabs, and dialogs remain reachable, and a save/export can be completed.
- [ ] **Big workbook performance:** open `samples/gridcraft/big-workbook.xlsx` (~15,000 rows): scrolling to the bottom and back, editing one Units value (watch how long the Revenue column takes to settle), Find & Replace All on a common word, and sorting by Revenue all complete without multi-second freezes or “not responding” dialogs. If your device struggles for more than a few seconds on editing/sorting this file, write beside this line your device model, what you did, and roughly how long it took — that report is the point of this check.
- [ ] **Problem files** — each must show a clear message, keep your current workbook untouched, and leave the app working:
  - `corrupt/empty.xlsx`; `corrupt/truncated.xlsx`; `corrupt/text-as-spreadsheet.xlsx`; `corrupt/zip-as-spreadsheet.xlsx` (from `samples/gridcraft/corrupt/`);
  - a macro workbook (`.xlsm`, your own copy if you have one): opens its data **without running macros** (no macro prompts/execution), and warns clearly if anything is dropped;
  - the big workbook renamed with a wrong ending and sent through “Open with”.
- [ ] Repeated open → edit → save cycles (three rounds with `budget.xlsx`), including saves in DeX and normal modes: no black screen, no system-UI restart, no slowing renderer, and every save lands in the file you think you're saving.
- [ ] Nothing in this checklist should ever produce Android's **“GridCraft isn't responding”** message. If it does, that's an automatic serious problem — take a screenshot or short video and include it in your zip (see handbook, “Sending your checklist back”), noting the file and action involved.

---

## Extra checks — when you have time, or when that part changed

### Pivot-table limitations (record, don't just fail)

- [ ] With a pivot table selected, check whether a contextual **PivotTable tab/menu** appears (a normal table shows its Table tab — a pivot should offer its own commands as labeled). Whether or not it appears, write beside this line exactly what the ribbon shows while a pivot cell is selected.
- [ ] After adding a new row to a pivot's source data, look for any way to **change the pivot's source range** (dialog, tab/menu, or right-click). Current builds are known to lack this — record whether you found a way (and whether refresh then includes the new row) or confirmed there is none, so the limitation stays tracked rather than rediscovered.

### Modern functions and automation extras

- [ ] **Dynamic-array/modern functions** (only if your build's function list offers them): a `FILTER`/`UNIQUE`-style spill over Sales data updates live when source rows change; `LET` names a subtotal once and reuses it; a `LAMBDA` you define (for example doubling a value) callable from a cell returns correct results. Any “not supported” answer the app itself gives for a function it lists is a problem; quiet wrong answers are worse — hand-check the math.
- [ ] **Flash Fill details** (if offered): after two taught examples it fills the rest correctly and doesn't overreach past the pattern's end into unrelated rows.

### Accessibility and keyboard-only use

- [ ] Turn on TalkBack (Settings → Accessibility) and try to: open a workbook, move between cells, hear the active cell's address/contents announced, and save — listening to what is announced. Note anywhere you get stuck (a canvas-drawn grid may announce little; record device/Android version beside your notes), and compare with the previous version if you can.
- [ ] Keyboard-only: complete edit → format → sort → save → export-to-PDF-prep (stopping before the system print screen) with the keyboard alone; focus must be visible at every step and Escape must back out of dialogs predictably.

### About screen, icon, and update message

- [ ] **About** shows the “unofficial community port” note and a working project link, and the version numbers match your test record.
- [ ] The app icon and name (“GridCraft”) look right in the app drawer and recent-apps screen — no blank icon, never another Craft app's picture.
- [ ] If a newer release exists and you are online, at most **one** unobtrusive update message appears after opening the app; dismissing or snoozing it ("remind me in 3 days") stops it nagging during that test session, tapping it opens the releases page, and offline it stays silent.
- [ ] In **Settings → Apps → GridCraft → Permissions**, the app asks only for things it clearly needs (files/storage, and internet for the update message). If anything new appears compared with the last version, ask us what it is for before you mark “Ready to release: Yes”.

---

## Things that have broken before — always give these a quick try

These have reached users in earlier releases. They are covered in the sections above,
but re-check them even on a rushed Quick-check run:

- The **first Save after opening a file** opened Save As (with a `(1)` name) instead of overwriting the opened file — and saving a file that had been **renamed externally** minted numbered copies on every save.
- Saving didn't **append `.xlsx`** to a typed name, leaving extension-less files that other apps wouldn't open by double-tap.
- Save/Save As/Export made the screen go **black and restarted all of Android's home screen**, closing every running app (the file itself survived — the session didn't).
- The **Recent files list on Home stayed permanently empty**, and closing via the **Back button discarded unsaved work with no save prompt**; File → Recover could sit on a **black “unavailable” page**.
- **Bold and Italic did nothing** — by toolbar button *and* by Ctrl+B/Ctrl+I (underline worked; double-underline didn't) — and the **font couldn't be changed at all** on some builds.
- **Numbers wouldn't type** (letters and symbols were fine) on some devices/keyboards, in both cells and grids generally.
- **Dragging cells** in DeX selected nothing, **right-clicking a cell in DeX** did nothing, touch-dragging a selection **triggered autofill** instead of selecting, and mouse **clicks from Bluetooth mice didn't register** on menus/buttons.
- The mouse pointer got **stuck in the wrong shape** (resize arrows over ordinary cells) and showed **no resize shape** over column boundaries while resizing.
- **No interface-size setting could be found** (notably on Chromebooks), leaving grid text tiny with no in-app way to enlarge it; the app could also **exit immediately on launch in desktop-mode windows** and menus were cut off on laptop-style screens.
- In a **small/desktop window, taps landed below** the visible buttons until the app was maximized.
- **Backspace/Delete and Ctrl+V fired twice** in DeX with hardware keyboards; single-key tool shortcuts were **ignored** while Ctrl shortcuts worked.
- Cell text contrast **flipped unreadably** between edit and non-edit display; Arabic text rendered as **empty boxes** instead of shaped letters.
- **Dark/light and language choices saved but didn't apply** after reopening; a workbook could reopen with **black/offline-looking clips** (cells) even though the file on disk was untouched.
- The new version **wouldn't install over the old one on Android 11**, or updates failed with “**signatures do not match**” and no clean-replacement path.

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
include real document passwords or real workbook contents in a log.

1. **Install or update the CI build from the computer** (instead of tapping the file):
   ```sh
   adb install -r path/to/gridcraft-ci.apk
   ```
2. **Capture a log of the problem:** clear the old entries, reproduce the problem,
   note the time it happened, then stop the capture with Ctrl-C:
   ```sh
   adb logcat -c
   adb logcat > gridcraft-logcat.txt
   ```
3. **Screenshot from the computer** (optional): `adb exec-out screencap -p > screen.png`
4. **Close GridCraft completely** (some checks use this; it keeps saved data):
   `adb shell am force-stop com.artcraft.gridcraft`
5. **Start GridCraft's data completely fresh — only if we ask:**
   `adb shell pm clear com.artcraft.gridcraft`
   *Warning: this deletes settings, recent files, and recovery copies.*

**What to look for in GridCraft logs:** search the log file around the time you noted
for `gridcraft`, `error`, `failed`, and the workbook's file name — especially lines about
opening/saving/exporting files, recalculation freezes, or the screen/setup problems at
exactly the moment they happened. When we ask for logs, put `gridcraft-logcat.txt` in the
same zip as your completed checklist (see handbook) and write beside the affected
checklist line the date and time the problem happened, so we can find it in the log.
