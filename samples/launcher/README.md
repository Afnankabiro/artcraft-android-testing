# ArtCraft Launcher test-data notes

The launcher doesn't need media files — its "sample data" is **device state**:
which apps are installed, whether the launcher may install apps, and interrupted
install prompts. This folder holds recipes for preparing each state the
[Launcher checklist](../../launcher-checklist.md) asks about, plus a link to the
live app catalog (below).

**Get the catalog:** pull it **directly from the main repo** —
[view `app-catalog.json` on GitHub](https://github.com/MostafaXS1/artcraft-android/blob/main/launcher/apps/artcraft-launcher-android/app-catalog.json)
or [download the raw file](https://raw.githubusercontent.com/MostafaXS1/artcraft-android/main/launcher/apps/artcraft-launcher-android/app-catalog.json).
We deliberately do **not** keep a copy in this repo: a copied snapshot would go
stale the next time the catalog changes upstream.

**Easiest way to get these files:** download
[`launcher-samples.zip`](https://github.com/Afnankabiro/artcraft-android-testing/releases/download/samples-v1/launcher-samples.zip)
from the samples-v1 release, unzip on your device, and keep the folder with your
test files. The zip's catalog copy was pulled directly from the main repo when
the zip was made — for anything newer, use the links above.

## The app catalog (pulled directly from the main repo)

| File | What it is | Used for |
|---|---|---|
| [`app-catalog.json`](https://github.com/MostafaXS1/artcraft-android/blob/main/launcher/apps/artcraft-launcher-android/app-catalog.json) (in the main repo, not copied here) | The live app catalog shipped in the current launcher build (recently counted at 45 apps: 17 official, 28 community — it grows as apps are added) | Comparing on-device catalog entries against the source of truth — names, sections (official/community), and source repos, including ProCraft (`bearcraft-studios/procraft`) and CapCraft (`bearcraft-studios/capcraft-android`) — checklist §2 |

The catalog on your device may legitimately be newer than a copy you downloaded
earlier (the launcher checks for updates, and the main repo's catalog changes
there first). Flag entries that are *missing, duplicated in both sections, or
pointing at the wrong place* — being newer than your download is fine.

## Device-state recipes (prepare before the Full check)

Work on a spare user/profile or a device where installing/uninstalling test apps
is OK. Uninstalling an app from the launcher can delete that app's data (Android
warns you) — only uninstall apps whose data you don't need.

1. **Nothing installed:** pick one small catalog app you have never installed on
   this device/profile (check its entry shows **Install**, not Open). Used for
   first-install and permission-off checks.
2. **Up-to-date installed:** one catalog app already installed at the latest
   version. Its entry should show Open/Launch with that version.
3. **Outdated installed (for update checks):** install a *previous* release of a
   catalog app from the [main repo's releases](https://github.com/MostafaXS1/artcraft-android/releases/)
   (for example WordCraft from the last release before the one you are testing),
   then let the launcher refresh — it should offer the update. If no update is
   offered because the installed version is already latest, write “Not tested”
   for the update rows and say the installed version beside the line.
4. **Install permission OFF:** Android **Settings → Apps → ArtCraft Launcher →
   Install unknown apps** (wording varies; also under Special app access) turned
   **off**, so tapping Install must route through the permission flow (checklist §5).
   Leave it off until the checklist tells you to allow it, then turn it back on
   afterwards so the next tester starts clean.
5. **Several updates pending:** with recipe 3, do the same for a second and third
   small app if you can, to exercise Update All / parallel downloads. Small apps
   are fine — pick the smallest entries in the catalog.
6. **Interrupted-prompt runs:** no preparation needed — the checklist interrupts
   prompts with Home/Back/rotation at the moment they appear (checklist §5).

## Where this came from (licenses)

There is no catalog copy in this repo to license: `app-catalog.json` lives in
the [`artcraft-android`](https://github.com/MostafaXS1/artcraft-android) repo
(MIT-licensed there; see that repo's `LICENSE`) and is pulled from there
directly. Downloaded copies are for test comparison only — the launcher on
your device is the authority for what it actually lists.
