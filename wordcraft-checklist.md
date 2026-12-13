# WordCraft checklist

Use this with the [Tester handbook](tester-handbook.md) — it explains how to edit
this file, how to send it back to us, and lists the checklists for our other apps
(see [Checklists in this folder](tester-handbook.md#checklists-in-this-folder)).
This file only covers **WordCraft**: making, opening, and saving documents, typing,
formatting, pictures, tables, printing, and the phone-specific bits around them
(on-screen keyboard, file choosing screens, pen and mouse, turning the phone, and
so on).

Fill in the test record below first, then work through the checklist in a Markdown
editor — tick a box by changing `[ ]` to `[x]` (handbook:
[“Editing the checklist”](tester-handbook.md#editing-the-checklist)).
If anything goes wrong, write what happened beside that line — no separate report
is needed.

## Your test record — fill this in first

| | |
|---|---|
| Your name | |
| Date | |
| CI build tested (the name or date we gave you) | |
| WordCraft version shown in About (if shown) | |
| Device (model + Android version) | |
| Installed fresh, or over the previous version? | |
| Quick check, Full check, or Extra checks? | |
| Anything else about how you tested (pen, mouse, real keyboard, keyboard app — only if relevant) | |
| **Ready to release?** Yes / No | |

**Files to have ready** (made-up test files only — see the handbook):

- A simple Word document (`.docx`) with headings, a list, a table, a picture, a link, and page numbers in the footer.
- A very long document (100 pages or more) — only needed for the Full check.
- A Word document with a password on it — only for the Extra checks.
- A picture or photo you may use for testing.
- Files in a few of the other types listed in section 5.
- For mail merge (section 15): a letter with name/address gaps in it, and a small list of made-up names and addresses in a `.csv` file (a spreadsheet program can save one).

## Not in WordCraft — please don't report these as broken

WordCraft is still being built, and some Word features are simply not there yet. Mark
them **“Not in this version”**. They are only a problem if they worked in the last
version you tested, or if tapping where they should be crashes the app.

- Voice dictation button
- Online pictures, online video, 3D models, screenshot and add-in shop buttons
- Handwritten maths/teaching tools that turn writing into sums (“Ink Equation”)
- Translate feature and “Block Authors”

Also, page breaks and spacing can differ a little from Microsoft Word on some real
files. Note it if you see it, but it only stops a release if text, pictures, or tables
are **lost**, the file **won't open again**, or the app **closes or freezes**.

---

## Quick check — about 20 minutes, every new version

- [ ] 1. Install the new version over the old one. Open WordCraft. You land on the start screen with templates and recent documents — not inside the sample document.
- [ ] 2. Start a blank document. Type a heading, a normal paragraph, and a numbered list. Make one word **bold**.
- [ ] 3. Press Enter to start a new line, then press Backspace once. The new line should join back onto the paragraph above.
- [ ] 4. Save. You should see **one** file-choosing screen. Pick a name and a place. The document saves.
- [ ] 5. Close and reopen the saved file (ideally also open it in a different app). Everything you typed is there, in the right order. The file is not empty.
- [ ] 6. Open the built-in **Studio handbook** sample. Scroll through it. Pictures, table, headings, and page numbers look right.
- [ ] 7. Insert a picture from your phone storage. Move it and make it bigger and smaller. Save and reopen — it is still there.
- [ ] 8. Copy a sentence, open another app (notes or email), paste it there. Then copy something from there and paste it back into WordCraft.
- [ ] 9. Use Find with Replace (Ctrl+H on a real keyboard, or the menu/top buttons on screen). Undo and Redo both work.
- [ ] 10. Export as PDF (File menu). Again, **one** file-choosing screen. Open the PDF somewhere else — text can be selected, page count is right.
- [ ] 11. Open File → Print. Choose “Android print system”, then cancel in the Android print screen. You come back to your document, unharmed.
- [ ] 12. Turn the phone sideways and back while editing. Nothing important disappears off the edge, and your place in the text is kept.
- [ ] 13. Type more, wait 15 seconds, then close WordCraft completely (handbook: Force stop). Reopen it, go to **File → Recover**, and get your unsaved words back.
- [ ] 14. Try to open an empty or damaged copy of a document. WordCraft shows a clear message and stays open, with your current document untouched.

If any of these fail, that's a serious problem — see the handbook and tell us straight away.

---

## Full check

### 1. Opening WordCraft

- [ ] First ever opening on a phone is usable: buttons are big enough to tap, nothing important is cut off, and the page is not buried under toolbars. (On a first start the ribbon — the rows of buttons at the top of the screen — may begin tucked away. Expanding and tucking it away should work, and WordCraft should remember your choice next time.)
- [ ] Starting from **Blank document** gives an empty page you can type in. Starting again gives “Document2”, and so on.
- [ ] Each ready-made starting document opens and can be edited: **Studio handbook (sample)**, **Letter**, **Résumé**, **Report**.
- [ ] Pressing Back or Escape on the start screen behaves sensibly — you are never stuck on a blank screen with no way back.
- [ ] With airplane mode on, WordCraft still opens, opens files, lets you type, spell-check, and save.
- [ ] Closing and reopening the app returns you to a usable state. Note which document comes back.
- [ ] Installing a new version over the old keeps your settings and recent documents.
- [ ] On Android 11 (if you have a device on it): installing the new CI build over the previous version completes without errors, and WordCraft opens afterwards. If you don't have an Android 11 device, write “Not tested”.

### 2. New, open, save, and close documents

- [ ] **Save a brand-new document:** one file-choosing screen, the file goes exactly where and with the name you chose, and it reopens correctly.
- [ ] **Save an opened document:** it saves over the same file, right away — no file-choosing screen interrupting you, and no second copy appearing somewhere else.
- [ ] **Save As:** the copy gets a new name and place, later saves go to the copy, and the original is untouched.
- [ ] Save a **short** document over a **long** document with the same name. Reopen it (and in another app): there is no leftover tail of the old, longer document stuck at the end.
- [ ] **Recent documents** on the start screen lists what you opened, opens them again after restarting the app, and fails politely if a file was deleted or moved.
- [ ] Open two documents at once. Switch between them, edit both, and save both. Each keeps its own text and undo history.
- [ ] Closing a document **with changes you haven't saved** (File → Close, the phone Back button, and the window close button in a desktop-style window) always asks: save, don't save, or cancel. “Cancel” keeps you editing; “Don't save” really discards.
- [ ] Closing a document with **no unsaved changes** asks nothing.
- [ ] If the file you opened was deleted by another app while WordCraft had it open, trying to save fails with a clear message (or offers Save As) — never a silent “all saved” lie.

### 3. Choosing a file (the Android file screen)

Every one of these must bring you back to a working, correctly drawn document — choosing
a file, including cancelling, must never close or freeze the app.

- [ ] **Browse buttons must actually open the file screen:** in File → Open, Save As, Export, Insert Picture, and the folder-choosing buttons (templates, dictionaries, fonts), tapping must bring up the Android file screen every time. If tapping does nothing at all, or the screen flashes and cancels by itself without you pressing Cancel, that is a problem — write beside this line which button it was, and try once more to check whether it happens every time.
- [ ] **Open:** works from the phone's storage, from an SD card (if you have one), and from a cloud folder such as Google Drive (if shown). Pictures inserted into documents come from this same screen and work the same way.
- [ ] **If no folders/files show, or a permission message appears:** WordCraft must lead you to the Android permission screen, or **Settings → Apps → WordCraft → Permissions** must offer the storage/file choice there. Ending up on an unexplained empty file screen, with no permission anywhere to allow, is a problem.
- [ ] **Open several at once:** choose more than one file. Every file you picked opens (or appears in the document switcher/recent list) — none silently goes missing.
- [ ] **Save / Save As / Export:** the screen starts with the suggested file name. Names with spaces, accents (for example `Résumé final.docx`), capital letters (`REPORT.DOCX`), very long names, and brackets all save correctly. Choosing a name that's already taken asks before replacing it.
- [ ] Renaming a save to a name **without** an ending, or with a different one (saving `report.pdf` while exporting): the file that appears has the right ending and the right contents. There is never a useless empty file left at the first place you chose, and never a second surprise file screen for one save.
- [ ] **Cancel** in every kind of file screen (open, save, insert picture, add a font, choose a folder): you return to the document exactly as it was. No blank replacement document, no waiting spinner forever.
- [ ] Turn the phone, or go to the home screen and come back, **while a file screen is open**. Coming back still finishes the job you started.
- [ ] **Choosing a folder** (for your own templates, the spelling dictionary folder, or a folder of fonts): choosing works, cancelling is harmless.

### 4. Opening files from other apps

WordCraft should offer itself for Word and text files: `.docx`, `.docm`, `.dotx`, `.dotm`, `.doc`, `.dot`, `.rtf`, `.odt`, `.txt`, `.md`, `.markdown`.

- [ ] In your Files app (Google Files, Samsung My Files, …), choose **Open with → WordCraft** for a Word file, an older `.doc`, and an `.odt`. They open correctly, including names with spaces or accents and names ending in capital letters.
- [ ] Open a template file (`.dotx` or `.dot`) the same way: it starts a **new** document based on the template. Saving must ask for a new file — it must never overwrite the template.
- [ ] Share one file, and then several files at once, to WordCraft from email, chat, or Files. They open.
- [ ] Send a file to WordCraft **while it is already running in the background, without touching it**: the file opens on its own. (It must not sit hidden until you tap the screen.)
- [ ] Receiving a file while you have unsaved work open must not throw that unsaved work away.
- [ ] Drag a file from Files or a browser onto WordCraft in split screen: it opens and is editable.
- [ ] A text or Markdown (`.txt`, `.md`) file opens as editable text — not blank, not garbled — and saving it keeps a sensible name and type.
- [ ] Sending a damaged file this way shows a clear message; your current document is unharmed.

### 5. File types: open, change something, save, reopen

For each row: open the file, change a word and make one thing bold, save in the same
type, then reopen it in WordCraft **and** in another app. The change and the formatting
should survive, and the file must never be empty or refuse to open. One row failing on
fancy formatting is worth reporting; an empty or damaged file is a serious problem.

| File type | Open | Change and save again |
|---|---|---|
| **Word document (`.docx`)** — the main type | Headings, styles, lists, table, pictures, header/footer all present | Everything above survives a round trip, including comments and tracked changes if present |
| **Word template / macro types (`.dotx`, `.dotm`, `.docm`)** | Opens and is editable (nothing runs automatically) | Starts a new document (see section 4); saving in the same type works |
| **Older Word document (`.doc`)** | Text and tables intact | “Save As” a `.docx` works; the original `.doc` is unchanged unless you deliberately save over it |
| **OpenDocument (`.odt`)** | Headings, tables, lists, pictures present | Round trip keeps headings, tables, lists, pictures |
| **Rich Text (`.rtf`)** | Opens readably | Round trip keeps basic bold/italic/heading formatting |
| **Plain text (`.txt`, `.md`, `.markdown`)** | Text intact, accents and emoji not garbled | Saving keeps the text; no invented formatting |
| **Web page (`.html`) and LaTeX (`.tex`)** | Open through WordCraft's own Open (these may not appear in “Open with” — that alone is not a problem) | “Save As” a `.html` file and view it in a browser; `.tex` likewise in a text viewer |
| **PDF** | — (made by exporting) | See section 17 |
| **Picture of a page (`.png`)** | — (made by exporting) | See section 17 |

- [ ] Word files made by other people/programs (Word, LibreOffice, or Google Docs “Download as .docx”) — not only files saved by WordCraft — open with pictures and tables intact. Some files opening fine while others only show an error is a problem: write beside this line which program made the file that fails, and put a copy of that file in your zip.
- [ ] Pictures stay the same size and position after open → edit → save → reopen.
- [ ] **Same-name safety:** open `report.docx`, then export/save a copy called `report.pdf` in the same folder. `report.docx` on disk must be unchanged until you actually save it, and `report.pdf` must contain the exported version. The two must never overwrite each other by mistake.

### 6. Typing with the on-screen keyboard, and selecting text

- [ ] Tapping in the document brings up the keyboard. Tapping in a box inside a dialog (such as the Find box or the font size box) brings it up in the right place too.
- [ ] **Hide the keyboard** (Back button, swipe down, or the globe/language key), then tap the document or a search box again: the keyboard **comes back**. Switching the keyboard's language with the globe key must not make it vanish or lose your place.
- [ ] Type a paragraph quickly: no letters are lost, doubled, or swapped, the text cursor stays visible, and typing doesn't lag behind your fingers.
- [ ] The very first letters after tapping into a document appear: type immediately after the keyboard opens — the first characters are not swallowed while the keyboard is opening.
- [ ] Letters, numbers, and symbols: type digits and common symbols (such as `@ & % ?`) as well as letters — every character appears, including digits on the keyboard's number row.
- [ ] **Backspace at the start of a new line joins it to the line above.** (This was broken on phones for a long time.) Backspace at the very start of the document does nothing harmful. At the start of a list item, Backspace first removes the number/bullet or the indent, as in Word.
- [ ] Enter starts a new paragraph. In a list, Enter continues the numbers/bullets, and Enter on an empty list item ends the list. Tab moves a list item in a level, Shift+Tab moves it back out.
- [ ] Try the automatic fixes (turn them on/off in Options to see the difference): capital letter at the start of a sentence, “smart quotes”, typing `* ` for a bullet, `1. ` for a numbered list, `--` for a dash, a web address becoming a link.
- [ ] Type with suggestions and accents: composed letters (such as `é`), Chinese/Japanese/Korean if you have such a keyboard, and emoji from the keyboard's emoji panel all land once, at the cursor, and save correctly in a Word file. Voice typing from the keyboard inserts the words you say.
- [ ] **Undo/Redo:** one Undo removes a whole burst of typing as one step (not letter by letter). Redo brings it back. Undo after pasting or formatting undoes just that step.
- [ ] Selecting text with a finger: drag across a sentence; double-tap selects a word; dragging the selection edges extends it. The floating copy/cut/bold bar (where shown) works.
- [ ] Deleting a selection with the on-screen keyboard: select text with your finger, then press Backspace on the keyboard — the selected text is deleted. The keyboard must not hide first and leave Cut as the only way to remove the selection; if the top buttons are enabled, the Delete button (section 7) also removes it.
- [ ] Tap to place the cursor precisely between two letters — try it upright **and** sideways. The cursor must land where you tapped in both.

### 7. Fingers, pen, mouse, touchpad, and a real keyboard

Skip any part you don't have the hardware for, and write “Not tested”.

**Fingers**

- [ ] Two-finger slide scrolls the page in the direction you push; it coasts gently and stops the moment you touch the screen again. Sliding with two fingers never starts a text selection by accident.
- [ ] Scrolling without selecting or keyboard trouble: scroll the page by dragging the scrollbar thumb on the right edge with your finger, and by dragging starting in an empty page margin — the page moves, no text or picture ends up selected afterwards, and the keyboard does not pop up during scrolling (it still comes up when you tap text to type, section 6). A short touch-drag must not end up long-press-selecting text; long-press selection is only when you hold your finger still on a word on purpose.
- [ ] Pinch zooms in and out smoothly around your fingers, and a steady pinch doesn't make the page jump or drift.
- [ ] Flicking to scroll doesn't overshoot into blank space, and letting go with one finger doesn't cause a second phantom zoom or scroll.
- [ ] Long lists and menus (the styles gallery, the font list, right-hand menus) scroll with one finger, show a scrollbar or thumb, and taps inside them still tap the right item.

**Pen (stylus), if you have one**

- [ ] Tapping and dragging with the pen places the cursor and selects text just like a finger.
- [ ] Drawing (section 12) draws where the pen tip touches — no offset, no flip. Drawing with a finger works too, if the app offers it.

**Mouse and touchpad, if you have them**

- [ ] Moving the mouse shows the right pointer shape over text, links, and buttons. Clicking places the cursor; dragging selects text; **clicking again after a drag still works**.
- [ ] **Right-click opens WordCraft's own menu (and the small text-formatting bar) — it must never act like a left-click.** Check this on Samsung phones, in desktop-style windows, and in normal phone/tablet mode if you can. Right-drag extends the selection without scrolling the page.
- [ ] Mouse wheel: one notch moves one step, and the page **stops when the wheel stops** (no coasting, no double step). Touchpad: tapping the touchpad once clicks (places the cursor / presses a button) without needing a hard press, and pressing its click button also clicks. Two-finger touchpad scroll is smooth, coasts gently, and stops on touch — and keeps working several times in a row, including a Bluetooth touchpad on a tablet, where it must not work only sometimes. A two-finger tap right-clicks, if your touchpad supports it.
- [ ] Touchpad pinch (or Ctrl+mouse wheel) zooms, centered near the pointer.

**Real keyboard, if you have one**

- [ ] Typing, Backspace (including deleting a selection on the first press), arrows, Home/End, and Page Up/Page Down all work.
- [ ] Number row on a real keyboard: digits type numbers (top row, and numpad if your keyboard has one), and holding Shift gives symbols. Letters working but numbers doing nothing is a problem.
- [ ] Fn and arrow keys: arrow keys move the cursor as above, and Fn combinations printed on your keyboard (such as Fn+arrows for Home/End/Page Up/Page Down, if it offers them) do what they promise. Pressing Fn or Ctrl by itself types nothing and does not leave later typing stuck.
- [ ] Another language on a real keyboard: first turn that language on for physical/Bluetooth keyboards in Android settings (where this is differs by phone — look under keyboard/input settings, or the connected Bluetooth keyboard's settings). Switch to that layout while typing in WordCraft: characters come out in the chosen language (for example Arabic or Farsi letters), not Latin letters. The on-screen keyboard working is not enough — the real keyboard must match.
- [ ] Cursor keeps up on a real keyboard: the cursor moves right after every character and never stays stuck at the start of the line/sentence while letters appear elsewhere, and no oversized letter preview covers the text as you type.
- [ ] Shortcuts do what Word users expect — each once, no repeats: **Ctrl+B/I/U** (bold/italic/underline), **Ctrl+Z/Y** (undo/redo), **Ctrl+X/C/V** (cut/copy/paste), **Ctrl+A** (select all), **Ctrl+F** (find), **Ctrl+H** (find and replace), **Ctrl+S** (save), **Ctrl+O** (open), **Ctrl+P** (print), **Ctrl+N** (new), **F7** spell check, **F4** repeat last action, **F8** grow selection. Try Ctrl+A on a tablet keyboard as well as a laptop-style keyboard — it must select the whole document in both.
- [ ] No doubling on laptop-style keyboards: in Samsung DeX (if you have it), one Backspace or Delete press removes exactly one character, and Ctrl+V pastes once — not twice.
- [ ] Pressing and letting go of Ctrl, Shift, or Alt doesn't leave them “stuck” for the next key by accident.
- [ ] The on-screen Shift/Ctrl/Alt and Undo/Redo/Cut/Copy/Paste/Find/Delete/Space buttons (if enabled in settings): Shift/Ctrl/Alt stay visibly pressed until used; the action buttons work, flash briefly, and **never stay lit up**. They stay at the edge where you put them after turning the phone or making the window smaller — never pushed off-screen — and they never cover the tabs or search box. On narrow screens they may shrink to icons, but must not flicker while the window is resized.

### 8. Copying and pasting

- [ ] Copy formatted text in WordCraft, paste it into email or notes — it arrives. Copy from a browser or another app and paste into WordCraft — bold, headings, and links survive. “Paste Keep Text Only” (where offered) strips the formatting.
- [ ] Cut and paste within one document, and between two open documents.
- [ ] Copy a picture inside WordCraft and paste it back (or into another app that accepts pictures): an image arrives, not a broken placeholder.
- [ ] Keyboard shortcuts, toolbar buttons, and the on-screen buttons (section 7) all copy/cut/paste the same way, and pasting never doubles the text.
- [ ] Keyboard clipboard panel: copy text in the on-screen keyboard's clipboard panel (for example Gboard's clipboard), then paste into WordCraft — it pastes normally, and WordCraft does not claim the clipboard is empty when the panel clearly has copied text in it. Copy in WordCraft and check the text shows in the keyboard clipboard panel too.
- [ ] Pasting a picture from the clipboard panel: copy a screenshot/picture so it sits on the Android clipboard, open the keyboard's clipboard panel, and tap the picture thumbnail to paste into the document — the picture is inserted at the cursor. A message saying the current app cannot paste images here is a problem.
- [ ] Table copied from GridCraft (if GridCraft is installed): copy a small bordered table there, then paste into WordCraft with the cursor in an empty paragraph — it arrives as a table, with each cell's text in its own cell and borders kept as far as WordCraft supports, not all the text crammed into the first cell. Also paste with the cursor inside an existing WordCraft table cell, and write beside this line what happens.

### 9. Making text look right

- [ ] Character formatting sticks and survives saving: bold, italic, underline (and underline color), strikethrough, raised/lowered text (super/subscript), highlight, text color, letter spacing, small caps/capitals where offered. “Clear Formatting” resets a selection. Check Bold and Italic both ways — toolbar buttons tapped with your finger, and Ctrl+B/Ctrl+I on a real keyboard: each must visibly change the selected (or newly typed) text; a button that highlights but changes nothing is a problem.
- [ ] **Shading scope:** select one word and apply Shading — only that selected word gets the shading color, not the whole paragraph. Save and reopen to confirm it stayed on just the word.
- [ ] Font name and size: change both by tapping the lists. Accent/decimals in the size box work. Typing letters instead of a number in the size box shows a message — the app must not close.
- [ ] **Font chosen before typing:** with nothing selected, change the font and size, then type new words — the new words use your chosen font/size. Tap or move the cursor to another paragraph and type more: the choice must not reset to the default font, and the cursor must not vanish and only come back after a reset.
- [ ] **Format Painter** (copy the look of one piece of text onto another) works, and Escape cancels it.
- [ ] **Change Case** (sentence case, UPPER, lower, Title) works on a selection.
- [ ] Paragraph settings: alignment (left/center/right/justify), indents — including dragging the indent markers on the ruler — spacing before/after, and line spacing all update the page immediately and survive saving.
- [ ] **Show/Hide ¶** formatting marks toggle works.
- [ ] **Styles gallery:** Normal, Heading 1–3, Title, Subtitle apply with live previews. Applying headings updates the Navigation Pane (section 16). Create your own style, change one, and “update style to match selection” — the style is still there after saving and reopening.
- [ ] **Lists:** bullets, numbers, two-level lists; restart numbering part-way; set a starting number; Tab/Shift+Tab to move items between levels; custom bullet/number styles from the dialogs. A list continues correctly after a normal paragraph in between.

### 10. Tables

- [ ] Insert a table using the tap-the-grid picker (the cells must be big enough to tap). Type in cells; Tab moves to the next cell and makes a new row at the end.
- [ ] Table styles apply (banded rows, header row). A header row repeats on the second page of a long table.
- [ ] Merge and split cells. Drag a column edge (finger or mouse) to resize columns. A row can break across pages without losing text.
- [ ] Borders and shading on selected cells; cell text aligned top/middle/bottom.
- [ ] Sort a small table by one column. A formula cell such as `=SUM(ABOVE)` shows the right total and updates when you change a number.
- [ ] Convert selected text → table (separated by commas or tabs) and table → text. Both undo cleanly.

### 11. Pages, headers, and footers

- [ ] Page Setup: switch Letter ↔ A4, portrait ↔ landscape, and margins (preset and custom). Pages reflow sensibly, headers/footers follow, and it all survives saving.
- [ ] Columns: 1 → 2 → 3 in a section; text flows column to column.
- [ ] Breaks: page break, column break, and section breaks insert and remove cleanly. “Fit to one page” squeezes a two-page section onto one page without damaging text.
- [ ] Headers and footers: type in them, see page numbers counting correctly on every page (add pages before them — numbers must stay right). “Different first page” and “different odd/even” headers really differ. Turning “Link to Previous” off per section works.
- [ ] Page number formats (1, 2, 3… / i, ii, iii… / A, B, C…) and “start at” numbers apply.
- [ ] A watermark and a page border show on all pages, appear in print/PDF (section 17), and survive saving.
- [ ] Line numbers and a drop cap (big first letter) show correctly, and the dropout paragraph can still be edited and searched normally. Automatic hyphenation on/off visibly changes line breaks.
- [ ] “Keep with next” keeps a heading attached to its paragraph; widow/orphan control moves a stranded last line; “page break before” works.

### 12. Pictures, shapes, writing boxes, charts, sums, and drawing

- [ ] **Insert Picture:** choosing a picture works from phone storage and SD/cloud, and cancelling inserts nothing.
- [ ] Picture tools: drag to move (try wrapped text, behind text, and in front of text — behind-text pictures can still be grabbed and moved), resize from a corner, rotate, crop by dragging each side's handle with finger or mouse (cropping must actually work, not just be offered), brightness/contrast, fading (transparency), picture borders/styles. Save, reopen: size, place, and wrapping are kept.
- [ ] **Change Picture** swaps the image but keeps its size and crop.
- [ ] **Shapes:** insert, move, resize, rotate, type text inside, fill and outline colors; group/ungroup if offered. Survives saving.
- [ ] **Text box:** type inside it, wrapping behaves, and text flows between linked boxes if offered.
- [ ] Insert a link, a bookmark, a horizontal line, a cover page, a blank page, and a page-number field — each lands at the cursor and undoes in one step.
- [ ] **Chart or SmartArt** (if this version offers them): it appears, its data can be edited, and — important — **saving and reopening keeps the chart**. A chart that comes back as a blank box is a problem to report.
- [ ] **Equations:** insert one, type a sum in the shorthand way (for example `\int` followed by a space) and with the symbol buttons. It renders, can be edited, and survives saving.
- [ ] **Drawing (Draw tab / drawing canvas):** draw with a finger and a pen. Strokes appear under your hand, Undo removes the last stroke, and the drawing survives saving.
- [ ] **Symbols:** insert a special character or symbol at the cursor; it saves in a Word file.

### 13. Contents lists, footnotes, sources, and links

- [ ] **Table of contents:** insert one (links, dotted leaders, page numbers). Add more headings, update the contents — entries and page numbers refresh. Tapping an entry jumps to that heading.
- [ ] **Footnote and endnote:** add one at the cursor; the number and separator are right, the note text is editable, and both survive saving.
- [ ] **Sources and bibliography:** add a book/article source, insert citations in APA, MLA, Chicago, or IEEE style, and see the bibliography update. Switching the style re-formats them.
- [ ] **Captions** on a picture or table. A **list of figures/tables** and a **cross-reference** to a heading or caption insert correctly and jump when tapped.
- [ ] (Extra) An **index** or **table of authorities** generated from marked entries completes on a document with a few entries.
- [ ] **Links:** a web link opens in the browser; a bookmark/cross-reference jumps inside the document; removing a link leaves clean text; hovering with a mouse names the target.
- [ ] Fields in general — page numbers, total pages, date, author/document properties — show real values, not curly-brace codes, and update after reopening.

### 14. Checking spelling, comments, and suggested changes

- [ ] Misspelled words are underlined as you type, with airplane mode on too. Tapping/right-clicking a suggestion fixes the word. “Add to dictionary” stops the flag now **and after restarting the app** (more in section 18).
- [ ] A deliberately wrong sentence gets a grammar flag. The Editor pane lists spelling and grammar together and jumps to each problem.
- [ ] The thesaurus offers synonyms for a word, and picking one replaces the word.
- [ ] **Word count:** the number at the bottom of the screen and in the Word Count dialog match a hand count on your simple test file, and update as you type.
- [ ] **Comments:** add a comment balloon on selected text (it also appears in the comments pane), reply to it, mark it resolved, and delete it. Comments survive saving in a Word file and show in “Print Markup” printing (section 17).
- [ ] **Track Changes:** turn it on, then type, delete, format, and edit inside a table. Insertions, deletions (including a deleted list item showing its number as deleted), and formatting changes all display correctly.
- [ ] Accept/reject changes **one at a time** (from the toolbar tabs at the top and from the balloon), then **Accept All** and **Reject All**. Rejecting restores the original text; accepting leaves clean text.
- [ ] **Compare documents:** compare your test file with an edited copy — the differences appear, with no crash.
- [ ] **Protect the document:** make it read-only (or comments-only, if offered). Typing is refused politely, reading and commenting still work, and unprotecting with the password restores editing.
- [ ] The built-in **accessibility checker** and **document inspector** run on a document with pictures/comments, show their results, and don't hang.

### 15. Mail merge — letters filled in from a list

- [ ] Start a mail-merge letter. **Select recipients** opens the normal Android file screen; pick your `.csv` list of made-up names (section 3 rules apply, including Cancel).
- [ ] Insert merge fields (a greeting line and an address block) at the cursor. They show as neat placeholders, not raw codes.
- [ ] **Preview results:** step through every record (for example 5 of 5). Real names appear. A missing column or empty row is reported clearly.
- [ ] **Finish → new document:** one letter per record, every gap filled in. Save it, reopen it — correct.
- [ ] (Extra) Rules such as “if suburb is … then …”, and envelopes/labels pages, work and don't push buttons off a phone screen.
- [ ] (Extra) **Finish by email** (if offered): choosing email either opens your mail app with one correctly-filled letter per record, or is clearly not offered in this version — it must not just ask you to save the document and then silently stop or hang.

### 16. Seeing the page, zooming, and finding your way around

- [ ] View modes (if offered by this version): print layout, web/draft layout, reading mode, focus mode. Switching keeps your place and selection.
- [ ] **Zoom:** slider, preset percentages, “page width”, one page / two pages / many pages. Pinch zoom (section 7) sharpens afterwards — the page must not stay blurry.
- [ ] The bottom status bar is always truthful: page x of y, word count as you type, the spelling language, and the zoom percentage.
- [ ] **Navigation Pane:** the headings list matches your document (tap to jump), page thumbnails jump, and search results jump to every match. Resizing the pane by dragging its edge works with a finger.
- [ ] Rulers and gridlines toggle on/off; dragging the ruler's indent markers works (section 9).
- [ ] **Dark mode:** switch the phone to dark (and the in-app theme, if there is one). Everything stays readable — toolbars, dialogs, comment balloons — the white page stays white, and the phone's clock/battery icons stay visible against our bars. Choosing Dark in WordCraft's own theme settings (Options → General) must turn the whole WordCraft screen dark straight away — not stay light — and still be dark after closing and reopening the app. Switch back to light and check the same.
- [ ] **App language:** change WordCraft's language to a non-English one (try Arabic if offered): menus translate, and the Arabic screen layout **mirrors** right-to-left without clipping. Changing back to English is clean. Close and reopen WordCraft: the app must still open in your chosen language (menus and dialogs), not be back to English — a saved setting that does not actually apply is a problem.
- [ ] Full-screen mode, if this version offers a button for it: bars hide, swipe brings them back, and nothing hides under the bars afterwards.

### 17. Printing, and saving as PDF or picture

- [ ] **File → Print:** the print screen offers one printer, **“Android print system”**, already selected and ready. There is no long wait while it searches for printers.
- [ ] Pressing Print opens the **Android print screen**: you can pick a real printer or “Save as PDF”, paper size, single/double-sided, color or grayscale, and number of copies. Choosing **Cancel** there brings you safely back to your document.
- [ ] Settings made **inside WordCraft** — all pages / current page / selection / custom pages such as `1–3,5`, odd or even pages only, copies, collation, pages per sheet — are honoured in the final printout or PDF as far as the Android print screen allows.
- [ ] **Print Markup** on: comments appear beside shrunken pages and tracked changes are marked up, in print and in PDF. Off: clean pages.
- [ ] **Print to PDF** and **Export PDF** each show **one** file screen and produce one good PDF: it opens in another app, the text can be selected, links still work, the page count matches the document, pictures are present, and there are no empty boxes where letters or pictures should be. No empty decoy file is left behind at an earlier choice.
- [ ] **Export page as picture (PNG):** the page you picked comes out readable. Asking for a page that doesn't exist fails politely.
- [ ] Chromebook / Google Book printing (if you have one): File → Print shows a proper print preview (not blank, frozen, or stuck) on a laptop-style Android screen. Choosing a network printer sends the job, and “Save as PDF” in the Android print screen works. If the same printer is listed more than once by different print services, at least one of those routes must complete the job.
- [ ] With no printer available, or a printer off: WordCraft shows the printer's own failure message in the app, your document is untouched, and trying again after fixing the printer works.
- [ ] Printing a password-protected document you have already unlocked in this session prints the real pages — never blank pages.

### 18. Fonts, extra fonts, and words you add to the spelling check

- [ ] The font list opens without freezing and includes: WordCraft's built-in fonts, the fonts already on your phone, and any fonts you added yourself (below). Scrolling it is smooth.
- [ ] Apply a font from your phone, and type a line of another script (Arabic, Chinese, Japanese…) if you can: letters render properly joined/shaped — no empty boxes — and save correctly.
- [ ] **File → Add Font File…:** pick a font file you are allowed to use for testing. It joins the font list and is **still there after closing and reopening the app**. Use it on some text, save, then close and reopen the app and reopen the document: the text must still show your custom font — not turn back into a generic font — and reinstalling the font must not be needed to get it back.
- [ ] **File → Add Font Folder…:** pick a folder (with fonts in a subfolder). The fonts appear without restarting. A broken or fake font file in the same folder is simply ignored — the app stays responsive and the good fonts still load.
- [ ] Put a font file in the phone's **Fonts** folder (Internal storage → Fonts) *before* opening WordCraft, with file access allowed. It appears in the font list after opening. If you refuse the file-access permission, it correctly does not appear — and nothing crashes. Also, while WordCraft stays open, copy another font into that same Fonts folder, come back to WordCraft, and reopen the font list: the new font appears without restarting the app.
- [ ] A document that names a font your phone doesn't have: WordCraft **tells you the font is missing** (in the font box and/or status bar), shows the text in a substitute font that still reads sensibly, and offers a way to go and get the missing font if your version has that button.
- [ ] Calibri/Arial documents lay out neatly — their look-alike replacement fonts should not be reported as “missing”.
- [ ] The **Dictionaries folder** setting has a **Browse** button on Android. It opens the normal folder-choosing screen; picking a folder applies it; cancelling is harmless. A made-up dictionary file placed there is used after restarting.
- [ ] “Add to dictionary” (section 14) remembers the word after restarting, and you can remove it again in Options.
- [ ] Changing the spelling language at the bottom of the screen re-checks the text in the new language; changing back restores it.
- [ ] **Downloading extra languages:** if the app offers downloading an extra language (for the app language or for spelling), download one you can test with a few words. After the download finishes (restart the app if it asks), that language must really be available — screens or spelling checks work in it. A download button that does nothing, or a language that never appears after downloading, is a problem. If this version offers no download, write “Not in this version” — the Dictionaries folder Browse check above must still work.
- [ ] **Default font for new documents** (only if this version offers setting a default font): set a custom or downloaded font as the default, close and reopen the app, start a new document and type — the new text uses your default font, and the added font is still in the list, not erased.

### 19. Ready-made starting pages (templates) of your own

- [ ] **Save as Template:** save a document as your own template. It appears with the built-in templates and **New from it** creates a fresh document with your content and styles.
- [ ] A template file (`.dotx`) saved into the Templates folder appears in the list after restarting, if that folder is reachable through the file screen on your phone.
- [ ] Opening a template file from another app starts a new document and never overwrites the template (section 4).

### 20. Settings that should stay changed

For each one: change it, close WordCraft completely, reopen it, and check. The
**Quick check** doesn't cover these — they are Full check items.

- [ ] Light / dark / follow-the-phone theme (section 16).
- [ ] App language and default spelling language (sections 16, 18).
- [ ] **Interface size** (how big the app's own buttons and menus are): the new size applies everywhere, dialogs included, after restarting — and you can always still reach the setting to change it back. *(Note: the first-opening size on phones has changed between versions before; if the first screen is unusable, that's a problem to report under section 1.)*
- [ ] Zoom level, rulers on/off, Navigation Pane open/closed, formatting marks on/off, top toolbars tucked away or not.
- [ ] Automatic fixes and “check spelling as you type” on/off (section 6).
- [ ] Print Markup as the default on/off for printing and PDF.
- [ ] AutoSave on/off (section 21).
- [ ] Which on-screen buttons are shown (section 7).
- [ ] **Privacy choices** (“remove my name/dates when saving”): with them on, a saved Word file no longer carries your name and save dates (check the file's Details/Properties in another app) — while the document still open in WordCraft keeps showing the real names.
- [ ] Also confirm after installing a new version over the old: recent documents, added words, added fonts, and your own templates are all still there.

### 21. If WordCraft closes suddenly — getting work back

WordCraft quietly keeps a recovery copy of unsaved work as you go (roughly every
10 seconds after changes). Both AutoSave (saving regularly to the real file) and
recovery copies are tested here — they are not the same thing.

- [ ] **AutoSave on:** type in a document that already has a file. Wait a little. The real file is updated in place — no file screen, no extra copy appearing.
- [ ] **AutoSave off really is off:** turn AutoSave off (in settings, and in the Quick Access toolbar if it shows there too). Type new sentences, wait past a saving interval, then reopen the file from Files or the recent list: the file on disk must be unchanged, with none of the new sentences in it. The title/status bar must not claim it is saving or that AutoSave is on while it is off. Turning AutoSave back on resumes saving in place as above.
- [ ] **Recovery after a sudden close:** write several lines in a **brand-new** document (never saved), and edit an **existing** file, then wait at least 15 seconds. Close WordCraft completely (handbook: Force stop — swiping it away may not be enough). Reopen it and open **File → Recover**: **both** documents are listed.
- [ ] **Restore** one: it opens as an unsaved document next to your others, with the words you typed. The original file on disk is unchanged (check its size or open it — it must not contain the unsaved lines). Save As then works normally.
- [ ] Choose **Continue without restoring**: the copies are still listed next time you open File → Recover.
- [ ] **Discard** a recovery copy: it asks you to confirm, then the entry is gone for good.
- [ ] Saving a document clears its recovery copy (give it a few seconds). Closing a document without saving also clears its copy. A clean, normal quit clears copies of saved documents.
- [ ] With **three** unsaved documents open, force-close the app: recovery lists all three, each with its own correct text.
- [ ] A **password-protected** document: edit it, wait, force-close, reopen. **No recovery copy is offered for it**, and no readable copy of its text is left lying around. After removing the password and saving, future edits may be recovered again.
- [ ] The last few seconds of typing may legitimately be missing after a sudden close (recovery copies are made periodically). Losing *everything* since you opened the document is a problem.

### 22. Turning the phone, split screen, and coming back later

- [ ] **Turn the phone sideways and back** — while typing, while text is selected, and while a dialog is open. Your text, selection, and place on the page survive; nothing is stranded off the edge; dialogs stay fully on screen.
- [ ] Dialogs also fit a phone upright: open the Font dialog, Paragraph dialog, Page Setup, and Options. Every button, including OK and Cancel, is reachable by tapping or scrolling.
- [ ] Leave WordCraft open, use other apps for a few minutes, lock and unlock the phone, then come back: same document, same unsaved words, cursor where you left it.
- [ ] **Split screen** with a browser or Files beside WordCraft: resizing works live, choosing and dragging files works (sections 3–4), and leaving split screen restores the full layout.
- [ ] **Small or desktop-style window** (Samsung's computer-style window mode, called DeX, a resizable freeform window, or split screen — if you can): shrink and stretch the window. Narrow screens keep Export and the File screens usable (no cut-off buttons). Computer-window decorations (minimize/maximize buttons) and computer-only buttons (such as a desktop file-browser button) should **not** appear on Android. There is proper space for the window title bar.
- [ ] Closing a desktop-style window with unsaved changes shows the save question (section 2) — the ✕ never just throws work away.
- [ ] Small window must work, not only maximized: with the window small (not stretched to full screen), tap buttons, type, and scroll without maximizing first — all of that must work in the small window itself. Taps must land on the visible buttons/text exactly where you tap; needing to tap slightly below an item for it to register is a problem.
- [ ] Chromebook / Google Book (Android apps on a laptop-style screen), if you have one: menus and toolbars are not cut off at the edges in windowed or full-screen mode, and Open/Save As file screens open and save/export correctly there. Otherwise write “Not tested”.
- [ ] Foldables (or the smallest window you can fake): fold/unfold or resize mid-edit keeps the document and your place.
- [ ] **Phone Back button, in order:** keyboard open → closes only the keyboard. Dialog open → closes only the dialog. Unsaved changes → asks about saving. Saved document → leaves the document (and the app, if there's nothing else open).
- [ ] A file sent to WordCraft while you were away opens when you come back, with no tap needed (section 4).
- [ ] Set Android's text/display size to the **largest** (Settings → Display). WordCraft stays usable — you can still complete a save.
- [ ] Open lots of other heavy apps, then come back to WordCraft. It may reload, but it must not crash — and unsaved work must be recoverable by section 21.

### 23. Big documents and problem files

- [ ] Opening WordCraft from scratch (not just coming back to it) takes about as long as it did in the previous version (write the time beside this line if we ask you to compare).
- [ ] Leave WordCraft sitting open on a document for a minute without touching it: it should not keep the phone hot or busy in the background.
- [ ] In the 100+ page document: typing bursts, lists, and undo stay responsive, with no multi-second freezes.
- [ ] Big-file lag in both directions: in a large document (about 9 MB, or 100+ pages), typing new text **and** deleting text (including holding Backspace down) both keep up — the delay must not grow the longer you type or delete. Try it with AutoSave on, and again with AutoSave off. Lag that only happens one way, or lag that only happens in the large file while a small test file on the same phone stays fast, is worth writing beside this line in exactly those words — it tells us where to look.
- [ ] Scrolling the long document end to end — flick, mouse wheel, and touchpad — keeps up: no permanently blank pages, and when the scrolling stops you are on the page you expect.
- [ ] Find & Replace All with hundreds of matches finishes with the right count, and Undo restores everything.
- [ ] Insert ten pictures into one document, save, reopen: all ten are there.
- [ ] **Problem files** — each of these must show a clear message, keep your current document untouched, and leave the app working:
  - an empty file with a `.docx` name;
  - a Word file cut short (only the first few lines of the file present);
  - a plain text file renamed to end in `.docx`;
  - a Word file whose picture has been removed from inside it;
  - a file that is really a zip archive with a `.docx` name;
  - a password-protected Word file (section 14, Extra checks): wrong password refuses cleanly with no half-open blank document; the right password opens the whole document;
  - the same long document renamed with a wrong ending and sent through “Open with”.
- [ ] Open, save, close the same test document ten times in a row, and use the file screens repeatedly: no slowing down, and every return from a file screen works.
- [ ] Nothing in this checklist should ever produce Android's **“WordCraft isn't responding”** message. If it does, that's an automatic serious problem — take a screenshot or short video and include it in your zip (see handbook, “Sending your checklist back”).

---

## Extra checks — when you have time, or when that part changed

### Passwords and private information

- [ ] **File → Info → Protect → Encrypt with Password:** set a password and save as a Word file. Reopening it (here or elsewhere) asks for the password; a wrong one is refused; the right one opens everything.
- [ ] Saving an already-password-protected document keeps it protected, unless you deliberately remove the password.
- [ ] With the privacy choices on (section 20), an exported PDF with Print Markup **off** contains no comment words — search the PDF's text in another app to confirm.
- [ ] **Restricted editing** (section 14) cannot be bypassed by simply typing: protected parts refuse edits with a message.

### Screen reader and keyboard-only use

- [ ] Turn on TalkBack (Settings → Accessibility) and try to: open a document, type, open a menu, and save — listening to what is announced. Buttons that show only an icon should still be *named* out loud. Note anywhere you get stuck, and compare with the previous version if you can.
- [ ] Put the pointer/keyboard away visuals aside: using only a real keyboard, Tab and Shift+Tab move through dialogs, Escape closes them, and you can always see where the focus is.

### Less common areas

- [ ] “Save As” a **Word XML** file (`.xml`), if your version offers that choice, and reopen it: it opens, with sane formatting.
- [ ] Charts/SmartArt data editing (section 12), the index/table of authorities (section 13), and mail-merge rules/envelopes/labels (section 15) in more depth.
- [ ] **Outline view** (if offered): promote/demote headings and collapse/expand levels by touch and keyboard.
- [ ] **Developer tools** (if shown): inserting a field or bookmark by touch doesn't crash or strand the keyboard.
- [ ] **Ribbon taps and the keyboard:** tapping ribbon tabs/buttons that are not text boxes does not pop the on-screen keyboard up over the page. Tapping a real text box still brings the keyboard up in the right place (section 6).
- [ ] If Zotero (a reference manager) is set up on your device, inserting a citation from it works, and WordCraft does not refuse to talk to it with a confusing permission/system message while Zotero is running normally on the same device; if Zotero isn't installed, WordCraft should say so politely, never crash.

### About screen, icon, and update message

- [ ] **About** shows the “unofficial community port” note and a working project link, and the version numbers match your test record.
- [ ] The app icon and name (“WordCraft”) look right in the app drawer and the recent-apps screen at every size — no blank icon, and never another Craft app's picture.
- [ ] If a newer release exists and you are online, at most **one** unobtrusive update message appears after opening the app; dismissing or snoozing it ("remind me in 3 days") stops it nagging during that test session, and tapping it opens the releases page. Offline, it stays silent (section 1).
- [ ] In **Settings → Apps → WordCraft → Permissions**, the app asks only for things it clearly needs (files/storage, and internet for the update message). If anything new appears compared with the last version, ask us what it is for before you mark “Ready to release: Yes”.

---

## Things that have broken before — always give these a quick try

These have all reached users in earlier releases. They are covered in the sections
above, but re-check them even on a rushed Quick-check run:

- Choosing a save place (any file screen) closed the app when you came back.
- Exporting asked where to save **twice**, leaving an empty file at the first place.
- Saved files came out **empty**, or wouldn't open in another app — especially on newer Android versions.
- Saving a shorter document left a **tail of the old document** at the end of the file.
- **Save** suddenly asked “where?” again instead of saving over the file you opened.
- Exporting under the same basename (`report.pdf` next to `report.docx`) overwrote the document you had open.
- The **right mouse button behaved like the left** (reported on Samsung phones); after dragging, the **next click did nothing**; toolbar buttons were **dead while the phone was upright**.
- The on-screen keyboard **wouldn't come back** after hiding it, or vanished when switching its language.
- **Backspace on a new line did nothing**, so lines could never be joined again.
- Tabs disappeared off the edge of the ribbon, top buttons were stranded after turning the phone or shrinking the window, or a button **stayed lit up** after use.
- The app opened the **sample document looking like your own file**, or Escape left a dead blank screen.
- Changing **dark/light, language, or button size** in settings did nothing after reopening; a first opening on a phone was so crowded the page was unusable.
- Closing a desktop-style window **threw unsaved work away without asking**.
- The **Export screen's buttons were cut off** in a small window.
- A file sent to the app while it was running **didn't appear until you tapped the screen**.
- **AutoSave** kept asking where to save instead of quietly updating the file.
- The phone's own fonts, fonts in the **Fonts** folder, and language-pack fonts were **missing from the font list** — or opening the font list **froze** the app.
- The **Browse button for the spelling dictionary folder was missing** on Android.
- Scrolling went the **wrong way**, the mouse wheel **kept coasting**, or touchpad scrolling changed speed halfway.
- Popup menus **couldn't be scrolled with a finger**, and taps fell through to the page.
- **Long-pressing** text did nothing at all.
- File screens **never opened at all** — Browse/Open/Save/Export buttons did nothing, or silently cancelled by themselves.
- Some Word files from other programs showed an error and **wouldn't open**, while other files opened fine.
- Typing and deleting **lagged badly in large Word files**, even with AutoSave off — while the title claimed it was saving. AutoSave also **looked on** in the title after being switched off, while the file on disk hadn't actually changed.
- **Ctrl+A and other shortcuts didn't work on tablet keyboards**; in DeX, every Backspace/Delete press and every paste happened **twice**.
- Selected text **couldn't be deleted with the on-screen keyboard** — the keyboard hid and Cut was the only option left.
- One-finger scrolling **selected text/pictures instead of scrolling the page**, and the keyboard kept popping up while trying to scroll, so only the scrollbar worked.
- Trackpad **tap-to-click didn't register** (you had to hard-press it), and a Bluetooth trackpad's two-finger scroll worked **only sometimes**.
- A real keyboard **typed Latin letters despite Arabic/Farsi layout being chosen**, and **number keys typed no numbers at all**.
- **Dark theme and language choices were saved but never applied** — screens stayed light and in English after reopening. Extra spelling languages also **couldn't be downloaded in the app** and had to be fetched by hand.
- A font chosen **before typing reset to the default**, a custom font **turned back into a generic font after restart**, and the phone's **Fonts folder was ignored**.
- Shading **one selected word colored the whole paragraph**.
- Text copied in the on-screen keyboard's clipboard panel **wouldn't paste** (“clipboard empty”); pasting a picture from the clipboard panel said the app **cannot paste images here**.
- In a small/desktop window, **taps landed below the visible buttons** — things only worked after maximizing, or by tapping lower than what you see.
- On a Chromebook/Google Book, **menus were cut off** and **Save As / print preview failed** even though the printer showed as ready.
- The new version **wouldn't install over the old one on Android 11**.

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
include real document passwords or real document contents in a log.

1. **Install or update the CI build from the computer** (instead of tapping the file):
   ```sh
   adb install -r path/to/wordcraft-ci.apk
   ```
2. **Capture a log of the problem:** clear the old entries, reproduce the problem,
   note the time it happened, then stop the capture with Ctrl-C:
   ```sh
   adb logcat -c
   adb logcat > wordcraft-logcat.txt
   ```
3. **Screenshot from the computer** (optional): `adb exec-out screencap -p > screen.png`
4. **Close WordCraft completely** (some checks use this; it keeps saved data):
   `adb shell am force-stop com.artcraft.wordcraft`
5. **Start WordCraft's data completely fresh — only if we ask:**
   `adb shell pm clear com.artcraft.wordcraft`
   *Warning: this deletes settings, recent documents, and recovery copies.*

**What to look for in WordCraft logs:** search the log file around the time you noted
for `wordcraft`, `error`, `failed`, and the test file's name — especially lines about
opening/saving/exporting files, printing, missing fonts, or keyboard/typing problems
at the moment they happened. When we ask for logs, put `wordcraft-logcat.txt` in the
same zip as your completed checklist (see handbook) and write beside the affected
checklist line the date and time the problem happened, so we can find it in the log.
