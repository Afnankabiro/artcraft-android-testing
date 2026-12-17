# Tester handbook

Thanks for helping test our apps before they are released. You do **not** need to be
technical to do this. Each app has its own checklist in this folder. This handbook
explains the parts that are the same for every app: how much to test, how to edit and
mark the checklist, and how to send it back to us.

## Checklists in this folder

- [WordCraft checklist](wordcraft-checklist.md)
- [PhotoCraft checklist](photocraft-checklist.md)
- [FilmCraft checklist](filmcraft-checklist.md)
- [VectorCraft checklist](vectorcraft-checklist.md)
- [ArtCraft Launcher checklist](launcher-checklist.md)
- [GridCraft checklist](gridcraft-checklist.md)
- [EffectCraft checklist](effectcraft-checklist.md)
- [DeckCraft checklist](deckcraft-checklist.md)

More apps will be added to this list as their checklists are written. Each app has its
own file in this folder, in the same style.

## What you will receive

- A **CI build** of the app to test — we will provide it to you. Please test that build, not the version in the ArtCraft Launcher or an already-released version.
- The **checklist for that app** (one file per app, in this folder).
- **Sample files** for that app, where its checklist needs them: in this repo under `samples/`, and as one zip per app on the [samples-v1 release](https://github.com/Afnankabiro/artcraft-android-testing/releases/tag/samples-v1) — download the zip for your app, unzip it on your device, and copy the folder to your test folder.

The checklist begins with a short **test record** — fill that in there. There is no separate form to copy.

### Downloading your CI build from GitHub

You need a **free GitHub account** for this step: GitHub only lets you download CI builds (GitHub calls them “artifacts”) while you are signed in. If you do not have a GitHub account yet, please create one for free at github.com and sign in with it in your browser before you start. Tell us if you get stuck signing up.

1. Open the link we send you to the CI build, while signed in to GitHub.
2. **Scroll down** the page. The artifacts are near the bottom, under the heading **Artifacts** — not at the top. Keep scrolling past the summary and the list of jobs until you reach them.
3. Find the artifact named for the app you are testing (for example `wordcraft-apk`) and tap the **download icon** (the down arrow) next to its name. The other artifacts are for other apps — ignore those.
4. The download arrives as a zip file. Unzip it (your Files app can usually do this), then open the `.apk` file inside it and install it as normal.

On a phone, this looks like the two pictures below — first, scroll down:

<img src="assets/github-scroll-down-to-artifacts.png" alt="GitHub CI build page on a phone, with a big arrow showing to scroll down to the Artifacts section near the bottom of the page" width="320">

Then, in the **Artifacts** list, tap the download icon next to the artifact for your app:

<img src="assets/github-download-app-artifacts.png" alt="GitHub Artifacts list on a phone, with a red box around the list of app artifacts and an arrow pointing to the download icon next to each app" width="320">

If the link does not open, or the artifacts are gone or expired, tell us and we will send you a fresh build and link.

## Editing the checklist

The checklist is a Markdown file (its name ends in `.md`). It is a plain-text file, and
the boxes you tick look like this:

```text
- [ ] Open the document and type a sentence.
```

To fill it in, please **install and use any Markdown editor app you like** — there are
many free ones for phones and computers, and a plain-text editor works too. Open your
copy of the checklist in the editor (make a copy first, so the blank original stays
clean), and tick a box by changing `[ ]` to `[x]`:

```text
- [x] Open the document and type a sentence.
```

If something does not work, or works but looks odd or very slow, **just write what
happened beside that line in the checklist**. There is no separate problem form, email,
or report to write. Save the file with its `.md` ending when you are done.

## Before you start

- Use **made-up test files only**, and keep a spare copy. Never test on the only copy of a real document or photo — some checks overwrite files.
- If you do not have something a check needs (a printer, a pen, a real keyboard…), write “Not tested” next to it.
- If a feature is not in the build you were given, write “Not in this version” next to it.

## How much to test

- **Quick check** — at the top of each checklist. Do this on every new version (about 20 minutes).
- **Full check** — work through the whole checklist before a release. You can split it over more than one sitting.
- **Extra checks** — at the end of each checklist. Do these when you have time, or when we ask you to.

## Serious problems

Tell us straight away, and mark the build **not ready** in the test record, if the app:

- closes or freezes by itself, or Android says it “isn't responding”;
- loses text you typed, or opens the wrong document;
- saves an empty file, a file that won't open again, or saves to the wrong file;
- stops you doing basic things such as opening, saving, or printing.

## Sending your checklist back

- **No problems found:** simply send back the completed checklist.
- **Problems found:** write what happened beside the relevant lines, then put everything into **one zip file**:
  - the completed checklist;
  - screenshots or a short video of the problem, if you took any;
  - the made-up test file you used, and any file the app produced that went wrong.

  Name the zip after the app, for example `wordcraft-checklist-yourname.zip`, and send that one file.

Only put made-up test files in the zip — no real documents, real photos, or private
notifications in screenshots. **Every file in the zip must open without a password**:
never include a password-protected file. If a check made you create one, take the
password off your copy before zipping it, or leave that file out entirely and describe
beside the line what you did.

## If the app gets stuck

- Note the exact message on the screen, and take a screenshot if you can.
- Do not clear the app's data or uninstall it unless we ask you to — that can erase evidence and recovered work.
- Some checks will ask you to close the app completely. You can do that in **Settings → Apps → [app name] → Force stop**.

## Advanced help — only if we ask you for it (you can skip this)

Most testers never need this section. If we ask you for a **log** — a diary the app
writes to itself while it runs — you will need a computer. Logs can contain file names
and paths, so remove anything private before sending them to us.

```sh
# Install or update the build from the computer
adb install -r path/to/app.apk

# Empty the log, reproduce the problem, then stop the capture with Ctrl-C
adb logcat -c
adb logcat > app-logcat.txt

# Take a screenshot from the computer
adb exec-out screencap -p > screen.png

# Close the app completely (used by recovery checks; keeps its saved data).
# The example below is for WordCraft — swap in the app you are testing, e.g. com.artcraft.photocraft
adb shell am force-stop com.artcraft.wordcraft

# Start the app completely fresh. WARNING: deletes settings, recent documents and recovered work.
# Only do this if we ask you to.
adb shell pm clear com.artcraft.wordcraft
```

<!-- Maintainer note (not shown to testers): keep this handbook short and generic. -->
<!-- When a new app checklist is added to this folder, add its link to "Checklists in this folder" above, in the same change. -->
<!-- Each app checklist must start with a brief intro, the standard test-record table, then Quick check, Full check, Extra checks, and a plain-language "broken before" list. -->
<!-- App-specific instructions go only in that app's checklist. -->
