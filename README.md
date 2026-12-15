# inkOS-Patcher

Builds [inkOS](https://github.com/gezimos/inkOS) releases with ten extra patches. Settings they add end with **✦** and sit indented under the stock setting they belong to:

- **Settings backup: backups that work in both apps.** Settings → Backup & Restore files from the patched app also restore cleanly in stock inkOS:

  | Restore a backup from… | …into patched inkOS | …into stock inkOS |
  | --- | --- | --- |
  | Patched (this version or later) | Everything, including patcher settings | Stock settings. Patcher settings are skipped. Home keeps your apps, in order, on the non-empty pages, split evenly (no empty pages) |
  | Patched (older) | Everything, as before | Stock settings (patcher settings are stored but unused) |
  | Stock | Stock settings, patcher settings at defaults | Everything |

  Home folders don't exist in stock inkOS, so in a backup each folder slot holds the folder's first app and its other apps fill the empty slots after it (as many as fit). Restoring the same file into the patched app brings the folders back exactly.

  Theme exports work the same way for the patcher's look/layout settings (page indicator, page layout, Show Apps). Full backups also carry the app drawer lock and every launcher profile; a running timed wait is not saved.

- **Edit Favorites on one screen, with your own page sizes.** Edit Favorites (pinch Home → Edit Favorites, or the setup guide) opens one full-screen page instead of stock's list:

  | Part | How it works |
  | --- | --- |
  | **Selected** tab | Every home slot in order, with a page divider between pages. A slot with nothing in it shows as a dim **Empty slot**: it is where Home's "Select App" spot will be. Drag a row or a divider by its ≡, or tap its ▲ ▼. Untick a row to empty its slot. A folder shows **Edit folder ›**. |
  | **Unselected** tab | Folders (**New Folder ✦**, folders not on Home) and the stock dividers first, then every other app A–Z. A tap puts it in the first free slot (stock's "max favorites" message when full). |
  | Page breaks | Tap a row to select it, then **+ Page break** starts a new page after it (up to stock's page limit). Two dividers together make an empty page. |
  | Split Pages Evenly | Asks first, then shares the slots out evenly over the same pages. |
  | Preview | Shows Home's labels page by page, before saving. |
  | Save / Cancel | Nothing changes until **Save**: it writes the slots, the page count and the page sizes. |

  Changing **Apps on Home Screen** later keeps your split: the last page takes the difference (12 apps as 4/2/6 → 14 apps gives 4/2/8, 10 apps gives 4/2/4). Changing **Pages on Home Screen** goes back to the stock even split; the slider says so while a split of your own is set. The older **Arrange pages ✦** (tap the **x/y apps** title in the home apps sheet) still works.

  Also fixes dragging in stock Edit Favorites: a long drag no longer makes the screen jump to another page when you let go, and the app lands where you drop it.

- **App drawer toggle: turn the app drawer off.** A new switch, Settings → App Drawer → **Enable App Drawer ✦** (default On). When Off, everything that opens the drawer to browse apps does nothing: the "App Drawer" action on any gesture or shortcut, the Menu key and Backspace on Home, the "App Drawer" home shortcut, and the open-drawer intent. The **Search** action and typing on Home still open search (what it lists follows Show Apps below). Settings and the home-app, favorites and hidden-app pickers still work.

  Turning it Off asks first. **Lock App Drawer Setting ✦**, under the switch, makes turning it back On harder. Tick one or more unlocks (none ticked = no lock, the default). With several ticked, any one of them unlocks (you pick which), so the lock is only as strong as the easiest one; the picker warns about this.

  | Unlock | Setup | To turn the drawer back on |
  | --- | --- | --- |
  | Password | type it twice (4+ characters, stored hashed), or keep the current one | type it |
  | Timed wait | 10 min, 1 h, 4 h, 12 h, 1 day, 2 days, or **Custom** (days / hours / minutes, up to 30 days) | start the wait; the drawer turns on by itself when it ends (the row shows the time left; you can cancel) |
  | Type a sentence | your own sentence, or the default one | type it exactly |
  | Math | 1-10 questions, Easy / Medium / Hard | solve them; a wrong answer waits 5 s and gives a new question |
  | QR/Barcode | scan any code (a QR code, a product barcode), or keep the current one | scan the same code |

  While the drawer is Off and locked, the same unlock is needed to change the lock, **Restore Data**, **Clear All Data**, open **Hidden Apps**, switch **Search Hidden Apps**, or change launcher profiles. Not covered: clearing inkOS's data from Android's own settings, or changing the phone's clock.

- **Launcher profiles: a different launcher for different times.** **Launcher Profiles ✦** is its own page, the first row in Settings (also linked from Settings → Advanced). A profile saves **every** inkOS setting: look, layout, Home apps, hidden apps, gestures, App Drawer on/off, and which locks it needs. Only device state is shared: setup progress, caches, the Android widget you added, and how each unlock is set up (one password, one QR code, ... for all profiles). The first time you open it, your current setup becomes **Default**.

  | Part | How it works |
  | --- | --- |
  | Schedule | Each profile gets times: days of the week plus a start and end. An end at or before the start runs past midnight (Fri 22:00–06:00 lasts until Saturday 06:00). |
  | Default | Used whenever no time of any profile applies. When times of two profiles overlap, the one higher in the list wins. |
  | Schedules switch | Off: profiles never switch by themselves. |
  | Switch by hand | Lasts until the schedule next changes. |
  | Your edits | Leaving a profile saves all its current settings into it, App Drawer on/off included. |
  | Locks | Each profile ticks which unlocks its App Drawer lock needs (Password, Timed wait, Type a sentence, Math, QR/Barcode; none = no lock). The list shows each profile's locks. A newly ticked unlock is set up (or kept) first; the setup itself is shared. |
  | While locked | While the drawer is off and locked, switching by hand and every change in Launcher Profiles need the unlock. Scheduled switches never do. |

  The schedule is checked while Home is showing (when you return Home, every minute, and when the clock changes). A switch that changes more than the Home apps and hidden apps restarts Home once, like a theme import. Profiles from older versions keep working: switching to one leaves the settings it never saved as they are, and leaving it saves everything.

- **Hide until search: the app drawer stays empty until you search.** A new setting, Settings → App Drawer → Search → **Show Apps ✦** (under Show Search Bar), picks when the drawer lists apps:

  | Mode | The drawer shows apps… |
  | --- | --- |
  | Always | right away (stock inkOS) |
  | While typing | once the search box has text, filtering as you type |
  | **After Search key** (default) | only after you type and press Search on the keyboard |

- **Page indicator options: more control over the home page dots.** Settings → Home → under **Enable Page Indicator** → **Indicator Options ✦** (collapsed; tap to show these six rows):

  | Setting | Choices |
  | --- | --- |
  | Side ✦ | **Auto** (stock: opposite the apps), Left, Right. Left and Right sit in the side margin, so they never cover an app name. |
  | Auto-hide ✦ | **Off**, 1s, 2s, 5s, 10s. That long after the page changes, the dots fade out; they fade back in on the next swipe. |
  | &nbsp;&nbsp;Fades To ✦ | **Nothing** (0%), 10–90% in steps of 10, or **Custom…** (type any 0–100%): how visible the dots stay after auto-hide |
  | &nbsp;&nbsp;Fade ✦ | **Smooth** (fades) or Instant (switches on/off at once) |
  | Opacity ✦ | 10–**100%** in steps of 10, or **Custom…** (type any 1–100%), for the whole indicator |
  | Style ✦ | **Classic** (stock), Pill (small dimmed dots, the current page as a long pill, on a light backing) |

  Returning Home (from an app, the app drawer or Settings) never lights the dots up by itself. The auto-hide time keeps running while you are away: come back before it runs out and they are still lit for the rest of it; come back after and they stay faded.

  Bold = default, which looks exactly like stock inkOS. **On e-ink:** set Fades To = Nothing and Fade = Instant, so the dots switch on and off in one screen refresh instead of flickering through greys.

- **Widget fade: the Android widget stays faded until you tap it.** When the bottom widget is an Android widget, Settings → Home → (under the widget's height and margins) → **Fade When Idle ✦**. Its options (indented rows below) fold under **Fade Options ✦**, collapsed until tapped:

  | Setting | Choices |
  | --- | --- |
  | Swipes On Widget ✦ | **Widget**: a swipe that starts on the widget belongs to it, so scrolling a list widget never changes Home pages or runs a swipe action. Home: stock (Home sees every swipe). Works with any fade mode, even Off. |
  | Fade When Idle ✦ | **Off** (stock), Timed, Toggle |
  | &nbsp;&nbsp;Fades To ✦ | Nothing, 10–90% in steps of 10 (**40%**), or **Custom…** (type any 0–100%): how visible it is while faded |
  | &nbsp;&nbsp;Blur ✦ | **Off**, Light (4 dp), Medium (8 dp), Strong (16 dp): blurs as it fades, sharp again as it lights up. The blur moves in half the fade's time, so it settles first. Android 12 and newer; older phones just fade. |
  | &nbsp;&nbsp;Stays Lit ✦ | 3s, 5s, 10s, **30s**, 1 min, 5 min, 10 min, 30 min: how long it stays lit after a tap or use (Toggle: how long until it fades by itself) |
  | &nbsp;&nbsp;Touch Area ✦ | Widget only, or +8 to +48 dp (**+16 dp**): room left, right and below the widget that also counts as a tap. Never above it, where the apps are. |
  | &nbsp;&nbsp;Fade ✦ | **Smooth** (0.25 s each way) or Instant (for e-ink) |

  | Mode | How it works |
  | --- | --- |
  | Timed | Touch the faded widget (or its Touch Area), even just starting a swipe, and it lights up for the Stays Lit time. Using the lit widget restarts that time. The time keeps counting while you are in an app: come back in time and it is still lit, come back later and it is faded. |
  | Toggle | Touch the faded widget (or its Touch Area), even just starting a swipe, to light it. Tap the Touch Area to fade it again (taps on the lit widget go to the widget). If you forget, it fades by itself once unused for the Stays Lit time. Toggle always has at least +8 dp of Touch Area. |

  The touch that wakes a faded widget also goes to the widget: a swipe scrolls it right away, a tap presses what is under your finger. A swipe near a lit widget never turns Toggle off. Edit mode always shows it fully.

- **Home apps higher: move the home apps above the middle.** Stock inkOS centers the home apps and only lets you move them down. Now the edit-mode drag handle (and Settings → Home → Home Apps Y Offset) also moves them up, until their middle is 64 dp below the top of the screen, which leaves room to raise a bottom widget. No new setting.
- **Tools: your set-aside apps, one gesture away, in named pills.** Apps you want within reach (calculator, calendar, clock, ...) that take no Home slot and never open the app drawer, sorted into **pills** (named groups like "Essentials" and "Sometimes"):

  | Part | How it works |
  | --- | --- |
  | Open it | Assign the new **Tools** action to any gesture (Settings → Gestures), or pinch Home and pick **Tools ✦** at the top of the quick menu. |
  | Use it | A card at the bottom of Home with plain labels in your Home font, size and alignment (no icons), lined up with your home apps' left (or right) edge. Tap a tool to launch it. It appears and closes in one frame (e-ink friendly): tap outside, press Back, or pick a tool. |
  | Pills | With two or more pills, a row on top: the current pill filled, the others faint outlines; plain ◀ ▶ step through them, or tap one. It always opens on the first pill that is neither hidden nor locked. Swipe left/right to change pill. |
  | Pages | Swipe up or down: the page flips as your swipe passes Home's swipe distance, a long swipe turns several pages, no animation. Plain ▲ ▼ on the right (**Page Arrows ✦**) and dots at the top right, left of ▲, on a pill of your background colour so they never mix with a label (**Page Dots ✦**, with Auto-hide, Fades To, Fade, Opacity and Style folded under **Dot Options ✦**; tap them for the next page). |
  | Edit Tools ✦ | Settings → App Drawer → **Tool Drawer ✦** → **Edit Tools ✦**, one full-screen page. **PILLS** box: the pills and **+**; **Move:** ◀ Move / Move ▶; **Actions:** Rename, Delete, Hide, Lock (for the selected pill). **Checked** tab: the pill's tools and page dividers; drag by ≡ or tap ▲ ▼; tap a tool, then **+ Page break** starts a page after it; tap a page's order chip for **A–Z**, **Custom** or **Random** (moving a tool out of A–Z turns its page Custom). **Unchecked** tab: every other app, tick to add. **Split Pages Evenly** (asks, current pill only), **Preview** (the real card with your unsaved changes). A dashed **Card full · next page** line shows where a page too long for the card goes on. Nothing is kept until **Save**. |
  | Lock or hide a pill | **Lock** (or Settings → App Drawer → Tool Drawer → **Pill Locks ✦**): tick any of the App Drawer lock's unlocks (Password, Timed wait, Type a sentence, Math, QR/Barcode); any one opens the pill, and only those are offered. Their setup is shared with the drawer lock (a missing one is set up when you save). A locked pill shows a lock mark and asks when tapped; it stays open until the card closes. Arrows and swipes skip it. **Hide** takes a pill off the card. Changing a locked pill's unlocks or showing a hidden pill asks for its unlock first, and so does setting up again (in Lock App Drawer Setting or a profile) an unlock a pill uses, so a new password can't open it. |
  | Essentials | The first time you use Tools it already has an **Essentials** pill: your phone, messages, contacts, camera, clock, calendar, calculator, Settings, maps and gallery apps, found by what they are (the default dialer, the default SMS app, ...), so it works on any phone; ones your phone doesn't have are skipped. In Edit Tools, the Unchecked tab's **+ Essentials (n)** adds the ones the selected pill is missing. |
  | With the drawer off | Tools still opens. Tools has its own locks: Edit Tools and Pill Locks never ask for the App Drawer's unlock, so lock the pills you want kept closed. |

  Lists from older versions load as one pill named "Tools". Pills, their locks and hidden flags are saved in backups and per launcher profile.

- **Folders: several apps in one home slot.** Hold an empty home slot and pick **New Folder ✦** (the first item of the picker, with a line under the folder items), name it, tick its apps. A folder sits in a normal slot, so it drags in edit mode and counts toward page sizes like any app:

  | Part | How it works |
  | --- | --- |
  | Open it | **Tap** it: it stays open. Or **hold** it, keep your finger down, slide onto an app and lift to launch it; lift anywhere else to close. Lifting on the folder's own name without leaving it keeps it open, like a tap; slide away and back onto the name to close it. **Folder Hold ✦**: Normal (0.3 s) or Fast (0.15 s). |
  | How it looks | A layer over Home. Home never moves: it fades behind the folder, the folder name stays sharp in its own place, and its apps take the rows right under it (or right above it, near the bottom of the screen), drawn exactly like your home apps (font, size, caps, text islands, icons, badges), on a plain strip of your background colour so the faded apps never show through. **Folder Indent ✦**: 1 level (default) or Off. A long folder has pages: swipe, tap the dots, or rest on the dots while dragging. |
  | Picking an app | The apps sit in a **lane**: Home's app column. A very faint outline marks it while the folder is open; it turns stronger while you drag inside it. The row under your finger lights up across the whole lane, not just its name, so you can see it past your thumb, and the app's name also shows in a chip on the folder name's line. **Thumb Rail ✦**: Right (default), Left or Off, a dashed track with a dot per row to slide your thumb down without covering the names. Mid-drag, a finger outside the lane picks nothing (lift there to cancel). **Swipe Edge ✦**: 32 dp (stock, default) or 48 dp, the strip on the side away from the names that stays Home's. |
  | Swipes | While a folder is open, any swipe (on an edge, on a row, anywhere) goes to your Home swipe gestures and closes the folder. Taps work as before. A folder with pages keeps vertical swipes on its rows for turning pages. |
  | Background | **Folder Background ✦**: Auto (toward your theme background, cleanest on e-ink; default), Lighten, Darken or None. **Amount ✦**: 10–90% or Custom 0–100 (default 80%). **Blur ✦**: Off (default), Light, Medium, Strong (Android 12+; smooth on normal screens, grainy and slow on e-ink). |
  | Close | Tap outside, Back, tap the folder name, launch an app, or leave Home. **Folder Fade ✦**: Instant (default, one redraw on e-ink) or Smooth (0.2 s). |
  | Edit it | The folder editor, one full-screen page: tap the name to rename, **Order** A–Z or Custom, the folder's apps on top (drag by the handle or tap ▲ ▼; untick to take one out), every other app below (tick to add). **Save** or Cancel. Open it by tapping a folder in Edit Favorites (it also has **Remove from Home**), or hold the folder name in an open folder (or tap the folder in edit mode) for Edit Folder, Change Slot, Delete Folder (the apps stay installed). While the drawer is off and locked this menu needs your unlock, so a folder can't be used to get around the lock. |
  | In Edit Favorites | A folder shows its marker. Tap a ticked folder to open the folder editor. |
  | On Home | **Folder Marker ✦**: "Name ›" (default), "Name/", "Name (count)" or none. Stock inkOS shows a folder as a plain label that does nothing. |

  The settings sit at the bottom of Settings → Home (after **Extend Clickable Area**), folded under **Folders ✦** (collapsed until tapped). Folders are saved in backups and per launcher profile.


Unofficial build, not made by the inkOS developer. Supports inkOS **v0.6 and later**.

## Download

| Where | Link |
| --- | --- |
| App hub (always the newest build) | [inkOS.apk](https://github.com/fabiantorrestech/android-apps/releases/download/inkos/inkOS.apk), also listed on [fabiantorrestech.github.io/android-apps](https://fabiantorrestech.github.io/android-apps/) |
| Debug build (`app.inkos.debug`, "inkOS Debug", installs next to the real one) | [inkOS-debug.apk](https://github.com/fabiantorrestech/android-apps/releases/download/inkos/inkOS-debug.apk) |
| Every build, by version | [Releases](https://github.com/fabiantorrestech/inkOS-Patcher/releases) (`<version>-patched`) |
| Automatic updates | In [Obtainium](https://github.com/ImranR98/Obtainium), add `https://github.com/fabiantorrestech/inkOS-Patcher` |

## How it works

```
Daily at 09:00 UTC, or when you press "Run workflow"
        |
        v
1. Find the inkOS release to build ("latest" asks GitHub for the newest one)
2. Already built "<version>-patched"?  yes -> stop (unless "force" is ticked)
3. Download the official inkOS source code for that release
4. Apply every patches/*.patch, in name order
5. Build the release and debug APKs, both signed with the PERSONAL key
6. Check both signers match PERSONAL in android-apps/apps.json (stops if not)
7. Publish release "<version>-patched" here (release APK only)
8. If it is the newest inkOS release, also replace inkOS.apk and inkOS-debug.apk on the app hub
```

A patch is a list of edits, like "in this file, replace this line with that one." Each new inkOS release gets a fresh copy of the official code, and the edits are applied on top. Applying only fails when inkOS itself changed the same lines the patch edits.

### What the settings-backup patch changes

- **New file `data/PatcherBackup.kt`.** Which settings belong to the patcher, the vanilla-safe fallbacks, and packing / unpacking the `"inkos_patcher"` section:

  ```json
  "HOME_PAGES_NUM": 2,
  "inkos_patcher": {
    "format": 1,
    "prefs": { "APP_DRAWER_ENABLED": false, "HOME_PAGE_SIZES": "3,0,5", "PAGE_INDICATOR_STYLE": 1 },
    "overrides": { "HOME_PAGES_NUM": 3 }
  }
  ```

  Stock inkOS's importer skips nested values, so it never sees the patcher settings. It reads the top-level `HOME_PAGES_NUM` (2 non-empty pages). The patched importer runs the stock import, then applies `prefs` and `overrides` (known keys only).

  Folder slots are unpacked for stock: the top-level `APP_PACKAGE_n` / `APP_NAME_n` / `APP_ACTIVITY_n` / `APP_USER_n` of a folder slot and of the empty slots after it hold the folder's apps; their real values go in `overrides` (`HOME_FOLDERS` is read as text, no dependency on home-folders).
- **`Prefs.kt`.** Four one-line hooks: full backup, full restore, theme export, theme import.

### What the page-layout patch changes

- **New file `ui/HomePageLayout.kt`.** Reading, checking and saving the page sizes, and splitting the home apps by them.
- **New file `ui/PageLayoutEditor.kt`.** The Arrange Pages screen and its button.
- **New file `ui/FavoritesEditor.kt`.** The one-screen Edit Favorites (its own view over the current screen). Folder calls (`pickerItems`, `picked`, `openEditor`) go to home-folders through reflection, so the patch builds alone.
- **New file `res/values/strings_page_layout.xml`.** Its strings.
- **`HomeFragment.kt`, `HomeUI.kt`.** `chunked(appsPerPage)` becomes `HomePageLayout.rememberPages(...)` (one line each), plus the D-pad "previous page" index.
- **`AppsUI.kt`, `AppsFragment.kt`.** Edit Favorites' dashed lines follow the layout; Arrange Pages sees your unsaved picks. Also fixes two stock Edit Favorites drag bugs: lifting after a long drag no longer turns the page (the screen jump), and the drop row uses the real row spacing.
- **`Prefs.kt`, `EditModeHelper.kt`.** One stored setting (`HOME_PAGE_SIZES`) and the Arrange pages button in the home apps / pages sheet.
- **`HomeFragment.kt`, `OnboardingScreen.kt`, `SettingsFragment.kt`.** One line each: open the new editor (stock's list if it can't), and the Pages slider's note.

### What the app-drawer-toggle patch changes

- **New file `ui/AppDrawerToggle.kt`.** The setting key, its default (On) and the one `isEnabled` check, which also ends a timed wait that has run out.
- **New folder `ui/lock/`.** `PatcherLock.kt` (the lock rules, `isLocked`, `guard`, the method list other patches add to, and `challengeAny` / `setUp` for locks that pick their own methods, like a Tools pill), `LockMethods.kt` (password, timed wait, typing, math), `LockSheets.kt` (the sheets), `AppDrawerToggleRows.kt` (the two settings rows).
- **New file `res/values/strings_app_drawer_toggle.xml`.** The strings.
- **`GestureHelper.kt`, `MainActivity.kt`, `AppsRepository.kt`.** One-line guards on each path that opens the drawer.
- **`Prefs.kt`, `SettingsFragment.kt`, `ComposeDialogManager.kt`.** One stored setting (`APP_DRAWER_ENABLED`), one call that draws both rows at the top of Settings → App Drawer, and the lock check on Restore Data and Clear All Data.
- **Stored settings:** `APP_DRAWER_LOCK_METHOD` (comma-separated method ids), `_PASSWORD` (salted SHA-256), `_WAIT_MINUTES`, `_WAIT_UNTIL` (running wait, not backed up), `_SENTENCE`, `_MATH_COUNT`, `_MATH_LEVEL`.

### What the drawer-lock-qr patch changes

Sits on app-drawer-toggle (doc/adr/0002).

- **`app/build.gradle.kts`.** Adds `com.journeyapps:zxing-android-embedded:4.3.0`, the scanner Curbox uses (doc/adr/0003).
- **New file `ui/lock/QrLock.kt`.** The QR/Barcode method: scan once to set it up (only a hash of the code is stored, `APP_DRAWER_LOCK_QR`), scan the same code to unlock. One line adds it to `PatcherLock.METHODS`.
- **`AndroidManifest.xml`.** The portrait scanner screen.

### What the launcher-profiles patch changes

Sits on app-drawer-toggle (doc/adr/0002).

- **New folder `ui/profiles/`.** `LauncherProfile.kt` (profiles, rules and their storage in the separate prefs file `inkos_patcher_profiles`), `ProfileSchedule.kt` (which profile a moment belongs to, no Android code), `LauncherProfiles.kt` (save, load, switch, the Home schedule check), `LauncherProfilesScreens.kt` (the page and its sheets).
- **New file `res/values/strings_launcher_profiles.xml`.** The strings.
- **`HomeFragment.kt`.** One line starts the schedule check while Home is showing.
- **`SettingsFragment.kt`, `EditModeHelper.kt`.** The Launcher Profiles page (one route, its title, the first row on the main page, the Advanced row), and the lock check on Hidden Apps and Search Hidden Apps.
- **`ComposeDialogManager.kt`.** Clear All Data also clears the profiles.

### What the hide-until-search patch changes

- **New file `ui/DrawerReveal.kt`.** The three modes and their rules, with no Android code.
- **New file `res/values/strings_drawer_reveal.xml`.** The setting's 5 strings, kept out of `strings.xml` so upstream text changes never conflict.
- **`AppsFragment.kt` (inkOS's drawer).** About 25 added lines: one extra branch in the list filter, a "submitted text" value, and the Search key handler.
- **`Prefs.kt` and `SettingsFragment.kt`.** One stored setting (`APP_DRAWER_REVEAL_MODE`) and one row in the Search settings.

Behavior details:

- **After Search key:** results show only for the text you pressed Search on. Change the text and the drawer empties until you press Search again. Pressing Search a second time opens the top result, as in stock inkOS. inkOS's "Auto-launch result" still works, but only fires after Search.
- **Only the normal drawer is affected.** Hidden apps, picking a home app, editing favorites and private space show their full lists. Tapping a letter in the A-Z filter still lists that letter's apps.
- **Search bar switched off:** the drawer acts like stock inkOS, since there would be no way to reveal anything.
- **Settings export and import:** the mode is saved in the inkOS settings file. Stock inkOS ignores it.

### What the page-indicator-options patch changes

- **New file `ui/PageIndicatorOptions.kt`.** The six settings, the placement and auto-hide fade logic, `PageIndicatorReveal` (when the page last changed, on the clock, for the whole app), the settings-row indent helper, and the Pill dots.
- **New file `res/values/strings_page_indicator.xml`.** The settings' strings.
- **`HomeUI.kt`.** The page indicator call now goes through `PatchedPageIndicator` (one import, one call).
- **`Prefs.kt` and `SettingsFragment.kt`.** Six stored settings (`PAGE_INDICATOR_SIDE`, `_AUTO_HIDE`, `_FADED_OPACITY`, `_FADE_STYLE`, `_OPACITY`, `_STYLE`) and six rows under Enable Page Indicator, greyed out while it's off.
- **`MainViewModel.kt`.** One line each in next/previous page: a page change shows the dots.

Only the page indicator beside the home apps changes. The bottom "Page Dots" widget keeps the stock look.

### What the widget-fade patch changes

- **New file `ui/WidgetFade.kt`.** The seven settings (read straight from the settings file, so `Prefs.kt` is untouched), the lit/faded state (`WidgetFade`, on the clock, for the whole app), `WidgetFadeBox` (the fade, the touch watcher and the Touch Area around the widget) and `WidgetFadeRows` (the settings rows).
- **New file `res/values/strings_widget_fade.xml`.** Its strings.
- **`HomeUI.kt`.** The Android widget call is wrapped in `WidgetFadeBox { ... }`.
- **`SettingsFragment.kt`.** One call draws the rows under the Android widget settings.
- **`GestureHelper.kt`.** A few lines: a touch that starts on the widget is skipped by Home's gestures (Swipes On Widget = Widget).
- **Stored settings:** `ANDROID_WIDGET_FADE_MODE`, `_FADED_OPACITY`, `_LIT_SECONDS`, `_TOUCH_AREA`, `_FADE_STYLE`, `_BLUR` (backed up, in theme exports and per launcher profile), `ANDROID_WIDGET_SWIPES` (backed up).

### What the tools-list patch changes

Sits on app-drawer-toggle (doc/adr/0002), for the lock.

- **New folder `ui/tools/`.** `ToolsList.kt`: the stored pills (`TOOLS_LIST`: per pill `#pill <name>`, an optional `#pillflags hidden lock=password,math`, an optional `#first custom|shuffle`, then one line per item, a tool as `package|activity|user serial`, a page break as `#page`, `#page custom` or `#page shuffle`; a list with no `#pill` line is one pill), the card (its own instant view over Home), the swipe handling, the quick menu item and the settings section. `ToolsEditor.kt`: Edit Tools. `ToolsPillLocks.kt`: the pill lock sheet and the Pill Locks rows (unlock through `PatcherLock.challengeAny`, each pill with its own timed-wait key). `ToolsDots.kt`: the card's page dots.
- **New file `res/values/strings_tools_list.xml`.** Its strings.
- **`Constants.kt`.** The `OpenTools` action and its label (stock inkOS falls back to a gesture's default for an action name it doesn't know, so backups stay safe).
- **`GestureHelper.kt`, `HomeUI.kt`, `SettingsFragment.kt`.** One line each: run the action, the quick menu item, the Tool Drawer section (Settings → App Drawer, under the drawer switch and its lock).

### What the home-folders patch changes

Sits on app-drawer-toggle (doc/adr/0002), for the lock.

- **New file `ui/folders/HomeFolders.kt`.** The stored folders (`HOME_FOLDERS`: per folder `#folder <id> <alpha|custom> <name>`, then one line per app, `package|activity|user serial`), the picker items, the open-folder layer (its own view over Home, placed from Home's measured rows; the lane, outline, hover band, thumb rail and readout), hold-and-drag (hit test limited to the lane), handing swipes on an open folder to Home's view, the blur and fade, and the edit menu.
- **New file `ui/folders/HomeFolderRows.kt`.** The settings rows.
- **New file `res/values/strings_home_folders.xml`.** Its strings.
- **`HomeUI.kt`.** A few lines: hands the folder layer Home's own row drawing, records where the rows are, and adds the folder marker to a folder's label.
- **`HomeFragment.kt`, `MainActivity.kt`, `AppsFragment.kt`, `MainViewModel.kt`, `SettingsFragment.kt`.** One line each: tap and hold on a folder slot, the rest of a hold-and-drag touch, the picker items, a picked "New Folder", the settings rows.
- **Stored in a home slot as** package `com.inkos.separator.folder` with the folder id as its activity: stock inkOS treats it as a divider showing the folder's name.
- **Stored settings:** `HOME_FOLDERS`, `HOME_FOLDER_HOLD` (backed up, per launcher profile), `HOME_FOLDER_MARKER`, `_INDENT`, `_BACKDROP`, `_BACKDROP_AMOUNT`, `_BLUR`, `_FADE` (also in theme exports).

### What the home-apps-higher patch changes

- **New file `ui/HomeAppsHigher.kt`.** The highest the apps may go: half the screen height minus 64 dp, as a negative Y offset.
- **`Constants.kt`.** `MIN_HOME_APPS_Y_OFFSET` (stock: 0) reads that value. Every place stock moves the apps already uses it: the edit-mode drag handle, the edit-mode and Settings sliders, `MainViewModel` and `Prefs`.
- A negative offset in a backup restored into stock inkOS keeps the apps higher there too, until moved.

## Installing

The app keeps inkOS's ID (`app.inkos`), so it replaces stock inkOS. Android can't install it over a copy signed with a different key, so the first time:

1. In inkOS, open Settings → **Backup/Restore** → **Backup All Data** and save the `.json` file.
2. Set another launcher as default, then uninstall inkOS.
3. Install `inkOS.apk` and set it as the default launcher.
4. Settings → **Backup/Restore** → **Restore Data** with that file, then re-grant notification access and any other permissions.

## Patching it yourself

### Usually: nothing

A new inkOS release is built the next morning. Obtainium notifies you, and the hub link updates on its own.

### Build a specific version now

1. On github.com, open this repo → **Actions** → **Build patched inkOS** → **Run workflow**.
2. In **release**, type the version (for example `v0.7`), or leave `latest`.
3. Tick **force** only to rebuild a version that already exists.
4. Press **Run workflow**. The APK appears under **Releases** after about 5 minutes.

### A new inkOS release won't patch

GitHub emails you that the run failed. Its summary lists the conflicting files. On the PC, using Git Bash:

```bash
cd ~/Documents/Developer/repos/inkOS-Patcher
scripts/refresh-patch.sh ../inkOS v0.7      # v0.7 = the new inkOS release
scripts/refresh-patch.sh ../inkOS v0.7 page-indicator-options   # then the other patch
```

The script:
1. downloads inkOS v0.7
2. moves the patch (one commit on branch `patch/hide-until-search` in `../inkOS`) on top of it
3. builds the debug APK
4. rewrites `patches/hide-until-search.patch`

`launcher-profiles` and `drawer-lock-qr` sit on `app-drawer-toggle` instead of on the release. For them the script refreshes `app-drawer-toggle` first, then moves the patch onto `patch/app-drawer-toggle`. Testing one of them alone means applying `app-drawer-toggle.patch` first.

If it stops on a conflict:
1. Open each listed file in `../inkOS`.
2. Keep inkOS's new code and put the patch's lines back. Every added line in an inkOS file sits next to an `inkOS-Patcher` comment.
3. Run `git add <file>`, then `git rebase --continue`.
4. Run the script again with the same arguments.

Then commit and push `patches/hide-until-search.patch` and run the workflow with the new release.

No local clone yet? `git clone https://github.com/gezimos/inkOS ../inkOS`, then `git -C ../inkOS switch -c patch/hide-until-search v0.6` and `git -C ../inkOS am -3 patches/hide-until-search.patch`.

### Change what the patch does

1. In `../inkOS`, run `git switch patch/hide-until-search`.
2. Edit the files and run `./gradlew assembleDebug`. The debug build is `app.inkos.debug` ("inkOS Debug") and installs next to the real one, so you can test without uninstalling anything.
3. Run `git commit -a --amend`. The patch must stay **one** commit.
4. Run `scripts/refresh-patch.sh ../inkOS <current version>`.
5. Commit and push the patch, then run the workflow with **force** ticked.

## Signing

- APKs are signed with the **PERSONAL** key, the same key as SleepyGuy, Shortcut Hub, GrayScaler+ and patched Curbox (android-apps ADR 2 and 8). The key and its password live in 1Password, vault "Android Signing", item `PERSONAL` (android-apps ADR 5).
- inkOS's own `build.gradle.kts` signs from the env vars `KEYSTORE_FILE`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`; the workflow fills them from these Actions secrets (names only; values never go in any file):

  | Secret | Holds |
  | --- | --- |
  | `SIGNING_KEY` | the PERSONAL keystore, base64 |
  | `ALIAS` | its key alias |
  | `KEY_STORE_PASSWORD`, `KEY_PASSWORD` | its password |
  | `APP_HUB_TOKEN` | fine-grained token with contents read/write on `android-apps` only; without it the hub step is skipped with a warning |

- To set them from 1Password without printing anything:

  ```bash
  R=fabiantorrestech/inkOS-Patcher; V="Android Signing"
  base64 -w0 ~/.android-signing/PERSONAL.keystore | gh secret set SIGNING_KEY -R $R
  op read "op://$V/PERSONAL/alias"    | tr -d '\r\n' | gh secret set ALIAS -R $R
  op read "op://$V/PERSONAL/password" | tr -d '\r\n' | gh secret set KEY_STORE_PASSWORD -R $R
  op read "op://$V/PERSONAL/password" | tr -d '\r\n' | gh secret set KEY_PASSWORD -R $R
  gh secret set APP_HUB_TOKEN -R $R     # paste the token at the prompt
  ```

## Cost

- GitHub Actions is free for public repositories.
- A daily check takes about 20 seconds; a build takes about 5 minutes.
- GitHub pauses scheduled workflows after 60 days without repository activity. It emails first; turn it back on with **Enable workflow** on the Actions tab.

## License

GPL-3.0, the same as inkOS. The patch source is in `patches/`.
