# ArtCraft Launcher checklist

Use this with the [Tester handbook](tester-handbook.md) — it explains how to edit
this file, how to download CI builds from GitHub, how to send your finished checklist
back to us, and lists the checklists for our other apps (see
[Checklists in this folder](tester-handbook.md#checklists-in-this-folder)). This file
only covers the **ArtCraft Launcher** itself: finding apps in the catalog, installing
and updating them (including the Android install prompts — recently reworked, see
section 5), opening and uninstalling them, and the phone-specific bits around all of
that (rotating, splitting the screen, desktop-style windows, going away and coming back).

Fill in the test record below first, then work through the checklist in a Markdown
editor — tick a box by changing `[ ]` to `[x]` (handbook:
[“Editing the checklist”](tester-handbook.md#editing-the-checklist)). If anything
goes wrong, write what happened beside that line — no separate report is needed. For
anything involving installs, note the app name and the Android version beside the line,
and include a screenshot or short video in your zip (see handbook) when one is relevant.

## Your test record — fill this in first

| | |
|---|---|
| Your name | |
| Date | |
| CI build tested (the name or date we gave you) | |
| Launcher version shown in About (if shown) | |
| Device (model + Android version) | |
| Installed fresh, or over the previous version? | |
| Quick check, Full check, or Extra checks? | |
| Anything else about how you tested (pen, mouse, real keyboard, keyboard app — only if relevant) | |
| **Ready to release?** Yes / No | |

**Before you start — prepare these device states** (recipes in
[`samples/launcher/README.md`](samples/launcher/README.md), which links the live
app catalog in the main repo for comparing catalog entries):

- One small catalog app that is **not installed** on this device/profile.
- One catalog app **installed and up to date**, and (if you can) one **installed from an older release** so an update is pending.
- Access to Android Settings to turn the launcher's “install unknown apps” permission **off and back on** (sections 5–6 need both states).
- Optional, or write “Not tested”: a second device or Android user/profile, an Android 7 device (section 5), a Chromebook/Google Book or DeX-style window (section 17).

## Not in the Android Launcher — please don't report these as broken

- Desktop-only extras of the upstream launcher: the tray/menu-bar presence, the **Fonts** library page, and the **Extensions** browsing page. If your Android build doesn't show them, that's “Not in this version”. If it *does* show one, opening it must not crash (Extra checks).
- Installing arbitrary `.apk` files that are not in the catalog — the launcher installs catalog apps from their release pages. (Sideloading an `.apk` with Android's own installer is a separate path; section 1 only checks that the launcher itself installs that way.)
- Editing app content (documents, photos, projects) — the launcher only installs, updates, opens, and uninstalls apps. App data preservation is checked in section 6 by reopening the updated app, not by editing inside the launcher.
- Updating a differently-signed build **in place** — Android forbids it. The expected path is the launcher's clear “clean replacement” offer (section 5).

---

## Quick check — about 20 minutes, every new version

- [ ] 1. Install the new launcher CI build over the previous one (Android's own installer). It completes, opens, and the catalog loads with real app icons and names — tools/buttons are recognizable and tappable, **not** tiny dots, and nothing is unresponsive.
- [ ] 2. Browse the catalog: official and community sections expand/collapse correctly, scrolling is smooth through the whole list, and search finds an app by name (try the app you are about to test).
- [ ] 3. Installed-state sanity: an app you know is installed shows **Open** (and its version, where shown, matches the app's own About screen); an app you know is *not* installed shows **Install**. Note any app whose state looks wrong.
- [ ] 4. Tap **Install** on a small not-installed app. The download starts and progresses, and then the **Android install prompt appears promptly** (within seconds of the download finishing) — every time, not never. Confirm it: the app installs and its entry changes to Open/Launch.
- [ ] 5. Install a second small app right after the first: its prompt also appears promptly. (The prompt-missing bug this guards against was intermittent — two clean installs in a row is the minimum evidence it stays fixed.)
- [ ] 6. Double-tap **Install** on a third app rapidly: only **one** download starts, and you get at most **one** Android install prompt for it.
- [ ] 7. Start installs for two apps: both downloads make progress **in parallel** (one doesn't freeze while the other downloads), but Android install prompts appear **one at a time** — answer the first, then the second prompt appears. Both end up installed.
- [ ] 8. Cancel one downloading app (while another is also downloading): the cancelled entry returns to Install, the other download/install completes normally.
- [ ] 9. **Permission-off flow:** turn off “install unknown apps” for the launcher (Settings → Apps → ArtCraft Launcher), then tap Install on a not-installed app. You get the launcher's message and the Android settings screen opens. Turn the permission **on**, come back — the pending install should **resume by itself** and bring up the Android install prompt **without you tapping Install again**. Confirm and install.
- [ ] 10. **Interrupted prompt:** start another install; when the Android prompt appears, press **Home**, then return to the launcher from Recents. The entry must reflect reality (installed if you completed it while away, ready to retry if you didn't) — never stuck on “Installing…”. Then tap Install on a different app: it works immediately, with no force-close needed.
- [ ] 11. **Cancelled prompt:** start an install and press **Back** on the Android prompt (don’t install). The app is not installed, the entry is back to Install, and the launcher is fully responsive for the next install.
- [ ] 12. If an update is pending for an installed app: tap Update — the Android prompt appears, confirming updates the app and its data/documents survive (open the updated app and check). The entry no longer offers that update afterwards.
- [ ] 13. Turn **airplane mode on** and tap Install (or Update) on any app: a clear error appears, the entry returns to a retryable state (not stuck), and the launcher stays responsive. Turn airplane mode off, tap again — the install proceeds normally, prompt included.
- [ ] 14. Rotate the phone sideways and back while the catalog is on screen, then open a split-screen window if your device allows it: layout, scroll/search state, and any running download progress all survive.

If any of these fail, that's a serious problem — see the handbook and tell us straight away. Steps 4–11 are the reworked install-prompt area: if in doubt, screenshot/video it and include it in your zip.

---

## Full check

### 1. Opening the launcher

- [ ] First opening is usable: catalog, buttons, and search are tappable at a sensible size in portrait and landscape (a full computer layout shrunk unreadably onto a phone is a problem). Tool/app icons render as real icons — not dots, not blank boxes, not another app's picture — including in the Android app drawer, where the launcher's own icon adapts to the device's icon shapes instead of sitting in a white box.
- [ ] Launching the launcher while it is already running (tapping its drawer icon again, or opening it from an app's “back to launcher” path if offered) brings the **same** launcher window/task to the front — you don't end up with stacked duplicate launcher windows where Back walks through repeated copies.
- [ ] Installing the new CI build over the previous version keeps your settings, catalog cache, and search/scroll state as appropriate, and installed-app detection still matches reality (section 3). A fresh install (only if asked to test fresh) lands on a clean catalog with nothing falsely marked installed.
- [ ] On Android 11 (if you have a device on it): installing over the previous version completes and the launcher opens. If you don't have an Android 11 device, write “Not tested”.
- [ ] With airplane mode on at first launch: the launcher opens, shows whatever catalog it already has (or a clear “no connection” state), and lets you open already-installed apps. No endless spinner, no crash.

### 2. Browsing the catalog, search, and app details

- [ ] **Sections:** Official and Community sections show their apps; collapsing/expanding a section works and the list reflows correctly; a narrow window (split screen, small DeX window) switches to the compact/mobile layout without clipping buttons off the right edge.
- [ ] **Every entry has its real icon, name, and tagline** — spot-check five entries across both sections, including **ProCraft** and **CapCraft** (their source projects were renamed recently: both entries must install successfully in section 5, and their detail links must not point at dead pages). Compare against the live catalog in the main repo ([`app-catalog.json`](https://github.com/MostafaXS1/artcraft-android/blob/main/launcher/apps/artcraft-launcher-android/app-catalog.json)): no catalog app missing entirely, none duplicated in both sections.
- [ ] **Search:** typing a name fragment finds the app; searching by tagline words (for example “video” or “photo”) finds matching apps with their details visible; a nonsense search shows a clear empty-result state (not a blank screen or crash); clearing the search restores the full list. Search works with the on-screen keyboard **and** a real keyboard, including accented/CJK characters where your keyboard offers them.
- [ ] **Categories/filters** (if this build shows them): each category filters to its apps correctly, “all” restores everything, and the active filter is obvious.
- [ ] **App details:** opening an app's entry shows the correct description, latest version/size where shown, and working links (source project page, releases page) that open the right place in the browser. **NoteCraft** must appear in the Official section (it moved there recently), not missing or duplicated as community.
- [ ] Scrolling the full catalog (40+ apps) stays smooth while icons load; returning from an app detail or a browser link restores your scroll position and search text.

### 3. Installed detection, versions, and “update available”

- [ ] An up-to-date installed app shows Open/Launch and **no** update offer; its shown version (where the launcher shows one) matches the version inside that app's own About screen.
- [ ] An outdated installed app (recipe 3 in `samples/launcher/README.md`) is marked as having an update, with the available version shown where the launcher displays versions.
- [ ] An app installed **manually** (sideloaded APK, not via the launcher) is detected as installed after a refresh/reopen — the launcher must not offer to “install” it fresh over itself or claim it's missing.
- [ ] After an app is uninstalled outside the launcher (Android Settings), the launcher stops claiming it's installed (on refresh/reopen) and offers Install again.
- [ ] **Refresh/checking:** the launcher's update check (automatic on launch and/or its refresh control, as offered) completes with the network on, and with airplane mode on it fails quietly to the last known state — no error spam, no catalog emptied by a failed check.
- [ ] No app shows a phantom update loop: immediately after a successful update (section 6), reopening the launcher does **not** offer the same update again.

### 4. Downloads and app jobs (install/update/uninstall runs)

- [ ] **Single download:** progress (percent/size/speed where shown) advances steadily, the entry shows it is busy (Install button occupied/disabled as designed), and other parts of the launcher (scrolling, search, opening details) stay responsive while it downloads.
- [ ] **Parallel downloads:** start three installs — all three progress bars advance in parallel (roughly together, accounting for size differences). Finishing the smallest first does not disturb the others.
- [ ] **No duplicate jobs per app:** double-tapping Install, tapping Install then Update, or mashing the button during any job state starts exactly **one** job for that app — one download, at most one Android prompt for it. After the job ends (success, cancel, or error), the same app can be started again immediately.
- [ ] **Pause (if offered):** pausing freezes that app's progress (others keep going); resuming continues the same download to completion. Pausing an app that is **waiting for its turn at the Android install prompt** (section 5) removes/skips its turn when the queue reaches it, as labeled.
- [ ] **Cancel:** cancelling a downloading app stops its progress promptly, frees its entry back to Install, leaves no half-installed app (the app entry in Android remains uninstalled), and does not affect other running downloads. Cancelling an app that is queued behind the installer cancels it before any prompt for it appears.
- [ ] **Network drop mid-download:** turn airplane mode on mid-download — that job ends with a clear error and a retry path, other downloads either fail cleanly the same way or continue if the network returns, and no entry is left spinning forever. Turning the network back on and tapping Install/Retry completes the job, prompt included.
- [ ] **Checking does not block jobs:** run a catalog refresh/update check while downloads are running — downloads keep progressing, and tapping Install on another app during the check still starts its job (or queues it visibly), instead of hanging with no response.

### 5. Installing apps — the Android prompts (recently reworked; test extra carefully)

This section covers the install-prompt fixes from the most recent launcher changes. The failure these guard against: tapping Install started a download, but the Android confirmation prompt **never appeared** (silently lost), the entry sat busy until a long timeout, and sometimes every later install was blocked until the launcher was force-closed. Every bullet here must pass on the CI build you were given.

- [ ] **The prompt appears, every time:** for **three different apps in a row** (fresh installs), the Android “Install app?” confirmation prompt appears within seconds of each download finishing — no missing prompt, no long silent “Installing…” with nothing on screen, no timeout-then-error. Repeat with an **update** prompt (section 6) — prompts must appear there too.
- [ ] **The launcher's own update prompt** (if an update is offered during your test, section 6): tapping the launcher update brings up the same Android confirmation prompt promptly. If no launcher update is offered on your build, write “Not tested — no update offered” beside this line.
- [ ] **Permission needed** (unknown-apps permission **off**, recipe 4): tapping Install shows the launcher's “allow installs, then come back” message and opens Android's **Install unknown apps** screen for the launcher.
  - Return **without** allowing (Back): the entry is cleanly back to Install (not stuck busy), and later installs can be started normally.
  - Allow it, return: the **pending install resumes by itself** — the Android install prompt appears without tapping Install again — and confirming installs the app.
  - This resume works for the app-install, app-update, and (if offered) launcher-update entry points; test at least the app-install path fully and note the others as tested/not offered.
- [ ] **Interrupted prompts never wedge the launcher:** repeat each of these and afterwards immediately perform a fresh successful install of another app (this proves later installs aren't blocked):
  - press **Home** while the Android prompt is showing, then return via Recents and deal with the prompt;
  - **rotate** the device while the prompt is showing;
  - **lock and unlock** the phone while the prompt is showing;
  - press **Back** on the prompt (cancel): the app is not installed, the entry shows Install and is tappable again right away.
- [ ] **Uninstall prompt interrupted** (if uninstall is offered from the launcher, section 7): start an uninstall, press Home before answering the Android prompt, return via Recents. The launcher's entry must match reality (still installed if you cancelled/walked away without confirming; gone if you completed the uninstall), never stuck on a pending state — and a following install works immediately.
- [ ] **File-screen prompt interrupted:** open any file-choosing screen the launcher offers (for example any import/open/export destination flow your build shows), press Home, return via Recents: the launcher is responsive and a subsequent install works without force-closing the app first.
- [ ] **Queued prompts stay serialized:** with two or more apps downloaded and waiting to install, only **one** Android prompt is ever on screen; answering it brings up the next app's prompt; cancelling one queued app (section 4) means no prompt ever appears for it later. Prompts never stack two-deep or vanish silently.
- [ ] **Old Android (Android 7.x)** — only if you have a device on it, otherwise write “Not tested”: installing an app reaches the Android prompt and completes **without** being sent into the unknown-apps permission settings loop and without crashing (on those versions there is no per-app install permission to grant). Note the Android version beside this line either way.
- [ ] **Signature mismatch (clean replacement):** if an update fails because the installed app was signed with a different key (this happens between release builds and CI builds — ask us if you need a differently-signed older copy to try): the launcher must explain the conflict and offer a **clean replacement** (uninstall old, install new) with a clear warning that the old app's data will be removed. Declining leaves the old app installed and working; accepting completes the replacement and the new version launches (its old data gone, exactly as warned). A bare error with no way forward — or a silent replacement with no warning — is a problem.
- [ ] **Error honesty:** if an install fails for any reason (network, cancelled prompt, storage), the entry ends in a clear, tappable state (Install/Retry) within a reasonable time — never an endless “Installing…” that only force-closing the launcher clears. Note how long any stall lasted beside the line.

### 6. Updating apps and the launcher

- [ ] **Update one app:** with an update pending (recipe 3), tap Update — download, then Android prompt (section 5), confirm — the app updates, its entry clears the update offer, and opening the updated app shows its previous data intact (a document/project/photo you made in it before the update is still there). The updated app's own version matches what the launcher advertised.
- [ ] **Update All:** with two or more updates pending, Update All downloads them in parallel and installs them with prompts strictly one at a time (section 5). All end updated; cancelling one mid-queue doesn't strand the others.
- [ ] **Already-current apps are left alone:** Update All with everything current is a quick no-op (“up to date” state), not a round of pointless reinstalls or prompts.
- [ ] **Launcher self-update** (only if offered during your test): the update downloads, the Android prompt appears (section 5), confirming updates the launcher and it reopens on the new version with catalog, settings, and installed-detection intact. If no launcher update is offered on your build, write “Not tested — no update offered”.
- [ ] **Renamed-source apps:** install (or update) **ProCraft** and **CapCraft** specifically — both must download and install successfully from their current source projects (no “release not found”/404-style errors), with correct names/icons. (If a previous version of either is installed from its old source, updating it here is exactly the test that matters.)
- [ ] **Update while the app is running:** if the app-to-update is currently open in the background, updating it either completes safely or clearly tells you to close it first — it must never corrupt the running app's work or leave it half-updated. Close the app and retry: the update then completes.

### 7. Opening and uninstalling apps from the launcher

- [ ] **Open/Launch** starts exactly the app whose entry you tapped (right app, right account/profile), brings an already-running instance to the front instead of launching a second copy, and returning to the launcher preserves your catalog scroll/search state.
- [ ] **Uninstall** (where offered from the entry/detail view): the Android uninstall confirmation appears; confirming removes the app and its entry flips to Install; cancelling leaves the app installed and launchable. (Remember: uninstalling can delete the app's data — Android's own prompt wording governs, and this line is about the launcher's state matching reality afterwards, including after the interrupted-prompt cases in section 5.)
- [ ] Reinstalling a just-uninstalled app (download + prompt again) works end-to-end.

### 8. Settings, appearance, and update checking

- [ ] **Theme:** light/dark (and follow-system, where offered) changes the whole launcher — catalog, details, dialogs — immediately, including when the phone's own light/dark mode flips while the launcher is open; the choice survives restarting the app and updating the launcher.
- [ ] **Language** (if this Android build offers a language choice): switching actually translates the launcher's menus/buttons, still applied after restarting; switching back to English is clean. If no language choice is offered on Android, write “Not in this version”.
- [ ] **Interface size** (if offered): sizes apply after restart without pushing search/buttons off-screen in portrait or landscape; you can always reach the setting again to change it back.
- [ ] **Update checking preferences** (if offered — check on launch / automatic checks): turning automatic checks off stops update badges appearing until a manual refresh, and manual refresh still finds updates when turned back on. If no such setting is offered, note that beside this line.
- [ ] **Metered-connection / Wi-Fi-only downloads** (if offered): with downloads restricted to Wi-Fi and mobile data tried instead, downloads wait/refuse as labeled with a clear path to proceed; on Wi-Fi they proceed normally.
- [ ] **Cache/downloads housekeeping** (if offered — clear cache, download folder display): using it frees what it claims, doesn't uninstall any apps, and doesn't break installed detection afterwards.

### 9. Window, display, lifecycle, performance, and problem states

- [ ] **Rotation:** turn the phone sideways and back while browsing (scroll position and search text survive), while a download runs (progress survives), and with a dialog open (dialog stays fully on screen and usable).
- [ ] **Split screen / small windows:** with the launcher in split screen or a small desktop-style window (DeX, Chromebook/Google Book, resizable window — if you have one), the compact layout keeps search, Install/Open buttons, and progress visible and tappable; taps land exactly on the visible buttons (not below them); starting the launcher already in a small window works without it exiting during the window settling.
- [ ] **Going away and coming back:** switch to another app for several minutes (ideally filling memory with heavy apps), lock/unlock, and return: downloads either kept running or resume/are clearly resumable — never silently forgotten with entries stuck mid-progress. Force-stopping the launcher mid-download, then reopening: entries reflect reality (not stuck “downloading”), and the same app can be installed immediately.
- [ ] **Back button, in order:** keyboard open → closes keyboard; search active/dialog open → closes/clears only that; otherwise leaves the launcher as designed, consistently, without losing a running download's true state on return.
- [ ] Set Android's text/display size to the **largest**: the launcher stays usable — catalog rows, Install/Open buttons, and dialogs remain reachable, and an install can be completed.
- [ ] **Performance:** cold start time noted if we ask you to compare; scrolling the full catalog and typing in search stay smooth while several downloads run in parallel; opening every app detail in turn doesn't leak into sluggishness by the tenth tap.
- [ ] **No-network edges:** with airplane mode on from a cold start, the launcher opens to its last known catalog (or a clear offline message), installed apps can still be opened, and no screen spins forever waiting for a connection that can't come.
- [ ] Nothing in this checklist should ever produce Android's **“ArtCraft Launcher isn't responding”** message. If it does, that's an automatic serious problem — take a screenshot or short video and include it in your zip (see handbook, “Sending your checklist back”), and note exactly which button you had just tapped.

---

## Extra checks — when you have time, or when that part changed

### Desktop-shared pages, if your Android build shows them

- [ ] **Fonts page** (if shown on Android): it opens without crashing; browsing/previewing fonts doesn't freeze the catalog; downloading/installing a font (only after confirming, as the page describes) places it where the other Craft apps can use it (spot-check in PhotoCraft/WordCraft type tools if installed). If the page isn't shown on Android, write “Not in this version”.
- [ ] **Extensions page** (if shown on Android): opening it and a listing works without crashing and links land in the browser on the right project page. If not shown on Android, write “Not in this version”.

### Install-path logs (only if we ask you for them)

- [ ] If we asked you to capture logs for an install problem (handbook, “Advanced help”): the log around your install attempt shows the install steps being recorded (download finished → install session started → prompt/status received), and attaching that log excerpt in your zip lets us see where your attempt got stuck. This is only relevant when we ask — normal testing doesn't need logs.

### Accessibility and keyboard-only use

- [ ] Turn on TalkBack (Settings → Accessibility) and try to: browse the catalog, search for an app, open its detail, and start an install — listening to what is announced. Install/Open/Update buttons and progress states should be named; note anywhere you get stuck, and compare with the previous version if you can.
- [ ] Keyboard-only (real keyboard or D-pad): Tab/arrow navigation reaches search, entries, and Install/Open buttons with a visible focus; Enter activates; Escape/Back closes dialogs and search.

### About screen, icon, and update message

- [ ] **About** shows the “unofficial community port” note and a working project link, and the version numbers match your test record.
- [ ] The launcher's own icon in the Android app drawer adapts to the device's icon shapes (circle/squircle/rounded square, themed icons where supported) instead of a plain white-background box, and never shows another app's picture.
- [ ] The per-app icons inside the catalog are each app's real icon (spot-check against the installed apps themselves) — no blank tiles, no wrong-app pictures, no generic placeholders left after scrolling to the bottom of the list.
- [ ] If a newer launcher release exists and you are online, at most **one** unobtrusive update message appears after opening the launcher; dismissing/snoozing it ("remind me in 3 days") stops it nagging during that test session, tapping it opens the releases page (or starts the launcher update, section 6), and offline it stays silent.
- [ ] In **Settings → Apps → ArtCraft Launcher**, the permissions/special access look sane: files/media as needed for downloads, internet for the catalog/update checks, and “Install unknown apps” reflecting exactly what you toggled in section 5 (allowed after you allowed it, off after you turned it off — for the launcher only, no other apps affected). If anything new appears compared with the last version, ask us what it is for before you mark “Ready to release: Yes”.

---

## Things that have broken before — always give these a quick try

These have reached users in earlier releases (the first rows are the most recent
install-prompt fixes). They are covered in the sections above, but re-check them even
on a rushed Quick-check run:

- Tapping Install/Update downloaded the app but the **Android install prompt never appeared** — the entry sat busy until it timed out, and sometimes **every later install was blocked** until the launcher was force-closed.
- After granting the “install unknown apps” permission in Android Settings and coming back, the pending install **didn't resume** — you had to start over, or it sat “waiting” forever.
- Interrupting a prompt (**Home button, rotation, or locking the phone** while it was up) wedged the entry — or the next install — permanently.
- **Several apps installed at once** produced stacked/conflicting Android prompts, duplicate downloads of the same app from double-taps, or installs that failed because they tried to run at the same time.
- **ProCraft and CapCraft** pointed at their old source projects, so their downloads failed while everything else worked.
- Updates failed with “**signatures do not match**” and no way forward — no clean-replacement offer, or a replacement that happened without warning.
- Installed apps **wouldn't install at all** through the launcher (refused at install time), including on Android 11 after an update.
- The catalog claimed apps were installed when they weren't (or vice versa), **update offers looped** after a successful update, and manually installed apps weren't detected.
- App **icons were missing, wrong, or tiny dots**; buttons/tools were **unresponsive** after an update; menus were **cut off on laptop-style screens** (Chromebook/Google Book, DeX) and in small windows.
- In a **small/desktop window, taps landed below** the visible buttons until the app was maximized; launching straight into a desktop-style window could **exit immediately** before finishing starting up.
- Downloads **froze the whole launcher UI** (scrolling/search dead while downloading), or one cancelled download stranded all the others.
- The launcher **wouldn't install over the old version**, or was refused by third-party installers over signing problems.
- **Dark/light and language choices saved but didn't apply** after reopening the launcher.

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
include passwords in a log.

1. **Install or update the CI build from the computer** (instead of tapping the file):
   ```sh
   adb install -r path/to/artcraft-launcher-ci.apk
   ```
2. **Capture a log of the problem:** clear the old entries, reproduce the problem,
   note the time it happened, then stop the capture with Ctrl-C:
   ```sh
   adb logcat -c
   adb logcat > launcher-logcat.txt
   ```
3. **Screenshot from the computer** (optional): `adb exec-out screencap -p > screen.png`
4. **Close the ArtCraft Launcher completely** (some checks use this; it keeps saved data):
   `adb shell am force-stop com.artcraft.launcher`
5. **Start the launcher's data completely fresh — only if we ask:**
   `adb shell pm clear com.artcraft.launcher`
   *Warning: this deletes settings and the catalog cache; installed apps themselves are not removed.*

**What to look for in launcher logs — especially for install problems:** the launcher
now logs each step of an install/update attempt. Search the log file around the time
you noted for `Updater`, `install`, `permission`, and the name of the app you were
installing — the sequence should show the download finishing, the install session
starting, and the prompt/status being received. Where that sequence stops (for example
permission missing, session never starting, or no status received after committing)
tells us where your attempt got stuck. When we ask for logs, put `launcher-logcat.txt`
in the same zip as your completed checklist (see handbook) and write beside the affected
checklist line the date and time, the app you were installing/updating, and every step
you took (including leaving and returning to the launcher), so we can find it in the log.
