# G3M vs PizzaOvenPLUS vs Deltamod vs Simple FB3 Manager (2026 comparison)

Four free mod managers for GameMaker games, compared feature by feature from their source code and their own documentation.

| Manager | Version checked | Games |
|---|---|---|
| **G3M** | 3.4.8 | DELTARUNE, DELTARUNE Demo, UNDERTALE, UNDERTALE Yellow, Pizza Tower, Sugary Spire, FRICKBEARS3, plus GameMaker games you add yourself |
| **PizzaOvenPLUS** | 1.0.10 | Pizza Tower |
| **Deltamod** | 2.1.5 (newer changes on its `develop` branch are noted where they matter) | DELTARUNE (with the demo and LTS builds), UNDERTALE, Undertale Yellow |
| **Simple FB3 Manager** | V.26 | FRICKBEARS3 (Five Nights at Frickbear's 3) |

Last checked: 11 December 2026.

**How to read the tables.** Each cell says what the product does. "No" means the feature is not in the product: for G3M, PizzaOvenPLUS and Deltamod this was checked in their source code; for Simple FB3 Manager, which has no public source, in the text built into the program and the names of its types and methods (it was not run or decompiled). "Not exposed in closed-source binary" marks the few Simple FB3 Manager cells where no matching setting or string exists in the compiled executable. "Not applicable" means the row cannot apply to that product, for example a DELTARUNE chapter option in a Pizza Tower manager.

## Contents

- [Summary](#summary)
- [At a glance](#at-a-glance)
- [Platforms and download](#platforms-and-download)
- [Installing mods](#installing-mods)
- [GameBanana](#gamebanana)
- [Several mods at once](#several-mods-at-once)
- [Order, requirements and conflicts](#order-requirements-and-conflicts)
- [Launching the game](#launching-the-game)
- [Backups and restoring the game](#backups-and-restoring-the-game)
- [Updates](#updates)
- [Making mods](#making-mods)
- [Look, languages and extras](#look-languages-and-extras)
- [Diagnostics](#diagnostics)
- [What each one does that the others do not](#what-each-one-does-that-the-others-do-not)
- [Known problems](#known-problems)
- [Performance](#performance)
- [Switching to G3M](#switching-to-g3m)
- [FAQ](#faq)
- [Sources](#sources)

## Summary

- **G3M** covers the most games and is the only one with native macOS builds, ARM64 builds, a load order you set yourself, mods that declare requirements and conflicts, DELTARUNE Chapter Mode, and seven interface languages. Like Deltamod, it puts the original game back when the game closes. It converts PizzaOven, Deltamod and FRICKBEARS3 addon packages on import.
- **PizzaOvenPLUS** is the most Pizza Tower specific: downgrade patches for four older Pizza Tower versions, AFOM level handling, custom music with audio identification, a built-in tutorial mod, and a GameBanana feed.
- **Deltamod** is the only one with a GameBanana account login (likes, comments, collections), itch.io and GameJolt downloads, and a controller mode.
- **Simple FB3 Manager** is a small Windows app for one game. It checks the game's `data.win` against its own backup and can download a clean `data.win` again.

Three of the four merge data-file mods with the same engine: Deltamod and Simple FB3 Manager both run G3MTool, the patching tool from the G3M project, and G3M uses it too.

## At a glance

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| Built-in games | 7 | 1 | 3 | 1 |
| Add another GameMaker game | Yes: executable, data file name, optional Steam and GameBanana IDs | No | No (games are fixed files in the app) | No |
| Windows | Windows 10 1809 and newer, x64 and ARM64 | x64 (.NET 7, WPF) | x64 (Electron) | x64 (.NET 10, Windows Forms) |
| Linux | Native build, glibc 2.38 and newer, x64 and ARM64 | No native build (WPF); its credits mention a separate Avalonia port for Linux | AppImage and deb, x64; open issues say it does not work for some users (#71, #84, #95) | No native build; detects Wine and registers its link handler there |
| macOS | Native build, macOS 13 and newer, Intel and Apple Silicon | No | No (README: planned) | No |
| Interface languages | 7: English, Spanish, Japanese, Korean, Russian, Simplified Chinese, Traditional Chinese, plus your own language files | English | English | English |
| Browse GameBanana inside the app | Yes: sort, tags, search, NSFW toggle, blocklist | Yes: listings and a feed for Pizza Tower | Yes: Mod Shop with search; new mods with featured and staff-pick marks | No (paste a GameBanana link or ID) |
| One-click install links | `g3m://` (old `deltahub://` still works) | `pizzaovenplus://` and a `-download` argument | `deltamod://` | `sfb3://` |
| GameBanana remote install | Yes: checks immediately when you switch back to G3M (10 s cooldown), plus every 60 s in the background | Yes, checked every 2 s | Yes, checked every 12 s | No |
| Mod update check | Per mod: by file version, by upload date when there is none | Per mod: by GameBanana update date | No (checks only for a new Deltamod) | Per mod: update badge and button, by the stored GameBanana file ID; also checks for a new Simple FB3 Manager |
| Profiles | Yes: own mods, selection, order and game per profile; export and import as ZIP | No | Installations: own game copy and enabled mods each (mods are shared) | No |
| Load order | Drag and drop, steps, recommended order | No priority order (rows can be dragged; a clash is decided per file in a dialog) | No (folder order; its code says priority "was planned but removed") | Patches listed from lowest to highest priority |
| Merge several data-file mods | Yes, through G3MTool, with a conflict report | Only GMLoader-style folder mods (merged into one build, file clashes asked); other data-file mods one at a time | Yes at launch, through G3MTool | Yes, through the bundled G3MTool, with a merge log |
| Put the original game back after playing | Yes, automatically after closing the game (normal Launch mode; optional Launch and keep changes mode skips restore) | No automatic restore (at the next build, or with the Clean PO. Files button) | Yes: waits for the game to close, then restores; also before the next patch | On request (Reset data.win); its code also has a restore step on close, timing not confirmed |
| Steam launch | Yes | Yes (Steam toggle) | Finds Steam installs; launches the game directly | No |
| Plugins | Yes, Python plugin API 1.3.0 | No | Plugin loader exists; its source marks it as broken | No |
| Discord status | Yes, can be turned off | Yes | No | No |
| License | GPL-3.0 | GPL-3.0 | EUPL-1.2 | Not published |
| Source code | Public | Public | Public | Not public |

## Platforms and download

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| Built with | Python 3.14, PyQt6 | C#, WPF, .NET 7 (Microsoft ended .NET 7 support in May 2024) | Electron, Node.js, TypeScript | C#, Windows Forms, .NET 10 |
| Builds | Windows, Linux, macOS, each x64 and ARM64 | Windows | Windows (installer), Linux (AppImage, deb) | Windows x64 |
| Where to get it | GitHub Releases | GameBanana | GitHub Releases | GameBanana |
| Download size | 121.0 MB portable (123.4 MB Windows Setup) | 138.7 MB (Windows zip) | 359 MB Windows installer | 47 MiB program plus a 55 MiB bundled G3MTool |
| Self-update | Yes: downloads the build for your system and replaces itself (Windows, Linux, macOS) | Yes (its 1.0.10 notice asks users to download by hand instead) | Windows only | Shows an update button for its GameBanana page |

## Installing mods

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| ZIP | Built in | Built in | Built in (7-Zip) | Built in |
| 7z and RAR | Built in | Built in | Built in (7-Zip) | Needs WinRAR or 7-Zip installed |
| TAR, LZMA | Built in | Not listed (drag and drop takes `.zip`, `.7z`, `.rar`) | Whatever 7-Zip opens | No |
| xdelta patches | Yes | Yes | Yes | Yes |
| `.g3mpatch` patches | Yes | No | Yes | Yes (through G3MTool) |
| `.csx` scripts | Yes | Only inside GMLoader-style mods, run by the bundled GMLoader | Yes, through UndertaleModCli | No |
| Whole `data.win` replacement | Yes (`.win`, `.unx`, `.ios`, `.droid`) | Yes (`.win`) | Yes (override) | Yes |
| Plain files (text, pictures, sounds) | Copy, overwrite, extract, each with soft and hard modes | By file type: `.txt`, `.png`, `.bank`, fonts, `.dll`, `.mp4`, `.json` | Override and copy | Addons, skins, offices, sounds, sprites |
| Mods without any config file | Manual Installation window with auto-scan | Sorted by file type | No (needs `meta.toml` and `modding.xml`) | Sorted by type, warns about missing files |
| Several versions of one mod | `mod_versions/` folders, you pick on install | No (a second install becomes a separate copy) | Variants | Not exposed in closed-source binary |
| Imports packages of other managers | PizzaOven, Deltamod, FRICKBEARS3 addons, skins and offices, CYOP/AFOM levels | No | Its own older format | No |
| Drag and drop | Yes | Folders and `.zip`, `.7z`, `.rar` | Yes | Drop an archive or file on the window |

## GameBanana

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| Browse and search | Sort by relevance, creation or update date; tags; search; NSFW toggle | Listings for Pizza Tower, search, local collections | Search (3 letters or more); new mods with featured and staff-pick marks | No (search filters installed mods only) |
| Choose one file when a mod has several | Yes | Yes | Yes | File picker |
| Checksum check on download | Warns on a mismatch and lets you decide | No | No | No (MD5 only for the `data.win` backup) |
| Hide mods (blocklist) | By ID, name or category, global or per game | No (an NSFW checkbox hides adult mods) | No (an empty built-in list, no setting) | No (settings can hide whole mod types) |
| News feeds | New and featured per game | Pizza Tower feed | The Mod Shop opens on new mods; developer messages at start | No |
| Account login (like, comment, collections) | No | No | Yes | No |
| Other sites | No | No (other download links open in the browser) | itch.io and GameJolt | No |

## Several mods at once

Most DELTARUNE, UNDERTALE and Pizza Tower mods change the game's `data.win`. Two such mods cannot both be copied into the game. They have to be applied one after the other or merged.

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| How data-file mods are combined | Mods in one step are merged into one file by G3MTool (resource level, code line by line); later steps are applied on top | One data-file mod per build (xdelta or `.win`); GMLoader-style folder mods are merged into one build | All xdelta and `.g3mpatch` mods for one file are merged in one G3MTool call; `.csx` mods run afterwards one by one | Patches are merged by the bundled G3MTool in your order |
| Two mods change the same thing | Higher priority wins; listed in a conflict report | Data-file mods cannot be combined; for folder mods it asks which file to keep | Two mods overriding the same file stop the launch | Higher priority wins; written to a merge log |
| Two mods ship the same plain file | Higher priority wins | Asks which file to keep | Stops the launch | Not exposed in closed-source binary |

## Order, requirements and conflicts

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| Change the order | Drag and drop, Up and Down, separate steps | Rows can be dragged; the order sets no priority | No | Patch priority order |
| Mod says which mods it needs | `dependencies` in its config; G3M offers to turn them on or install them from GameBanana | No | `dependencies` field; shows a "missing suggested requirements" warning, does not install them | No (a mod can list required files) |
| Mod says which mods it clashes with | `conflicts` in its config; warned before launch | No | No named conflicts; `mergeSupport = false` keeps a mod from being combined with any other | No |
| Suggested order | Apply recommendation | No | No | No |
| Problem marker on a mod | Warning dot, red for a requirement loop | No | Warning line on mods that cannot be combined; banner listing mods that failed to load, with the reason | Warning dot when a mod has too many patches |

## Launching the game

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| Launch modes | Launch (restores the game after you close it), Launch and keep changes, Patch only | Launch (keeps changes), Build only | Launch (restores the game after it closes) | Launch button (with a choice of icon) |
| Steam | Launches through Steam | Steam toggle | Finds the game in Steam libraries | No |
| Start one DELTARUNE chapter | Yes | Not applicable | No | Not applicable |
| Different mods per DELTARUNE chapter | Chapter Mode | Not applicable | No | Not applicable |
| Linux runners | Wine, PortProton | No | Proton through umu | No |
| Desktop shortcut | Starts a profile's launch: `.vbs`, `.command` or `.sh` | No | Windows only: opens Deltamod on one installation (does not start the game) | No |
| Playtime per mod | Yes | No | No | No |
| Download the game | DELTARUNE Demo, UNDERTALE Yellow, Sugary Spire, FRICKBEARS3 | Only Pizza Tower depots for downgrades, with your Steam login | Undertale Yellow through GameJolt | No (links to the GameJolt page) |

## Backups and restoring the game

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| What is backed up | Every file a launch changes, and a list of files it adds | `data.win`, sound banks, language and font files | Every overwritten file (`.bak`), plus markers for added files | `data.win`, with MD5 and size |
| When the original comes back | When the game closes (normal Launch) | At the next build | When the game closes, and before the next patch | When you ask |
| Changes made by another tool | Detected: restore or keep them | No | No | Detected: back up the new file or restore the old one |
| After a crash or power loss | Recovers the session on next start | Restored at the next build | Restored before the next patch (its start-up restore calls a function that does not exist) | Partly: an interrupted update is recovered; leftover temporary patches and audio backups are cleaned |
| A launch fails halfway | Restored | No automatic rollback on a failed build (files restore at the next build or with Clean PO. Files) | Stays partly patched (no rollback in its code) | Not exposed in closed-source binary |
| Snapshots | Optional manual snapshots: Mod Versions (per mod) and Game Versions (whole game, exportable) | Downgrade patches for Pizza Tower 1.0.311, 1.0.595, 1.1.063, 1.1.271 | No | Downloads the latest clean `data.win` from GameBanana |

## Updates

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| Mod updates | Compares the installed GameBanana file by version, or by upload date when it has none; asks when files cannot be told apart | Compares GameBanana update date with install date | No | Per mod: update badge and button, by the stored GameBanana file ID |
| Choose what to update | Pick mods, per profile | Asks per mod | No | Per mod (Update button on each card) |
| Keep the old version | Optional backup version | No (old files are deleted) | No (a re-import replaces the old version or drops the new one) | No (a temporary backup only recovers an interrupted update) |
| Automatic mod updates | Optional, for one game, one profile or all | No (checks at start, asks before installing) | No | No automatic install (updates install through the Update button on each card) |

## Making mods

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| Mod editor | In the app and a web editor | No | Create-mod form | No |
| Create patches | `.g3mpatch` and xdelta | xdelta window | No | No |
| Merge patches into a file | Yes | No | No (only during launch) | No (only when installing) |
| Convert between formats | Data file, `.g3mpatch`, xdelta | xdelta or `data.win` to a GMLoader folder mod, with the bundled GMLoader | No | No |
| Compare two data files | Yes, with a report | No | No | No |
| Build a modpack from your selection | Yes | No (it can save the current game folder as one mod) | Separate website | No |
| Open a data file in an editor | G3MStudio button | No | No | No |

## Look, languages and extras

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| Themes | Colours, picture, GIF or video background, logo, font, music, sounds, corner radius; theme ZIPs; 5 catalog themes | 5 character themes and menu music | Theme selector, theme folders with background and music | Custom icons |
| Interface scale | 50% to 200% | No | No (Controller Mode uses a fixed 120%) | No |
| Controller mode | No | No | Yes | No |
| Tray or background mode | No | No (can start with Windows) | Yes | No |
| Plugins | DR Save Manager (DELTARUNE saves and save editor), Custom Saves Folders | No | Loader marked broken in its source | No |
| Extras | Playtime, announcements | Tutorial mod, sound window, custom music with AcoustID, animations | Menu music and sounds | Folder watcher, single window |

## Diagnostics

| | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| Show what mods change before launch | Mod Diagnostics (lists changed resources, file conflicts and plain-English fix steps) | No | No | Missing-file and audio-conflict warnings |
| Try a launch on a copy | Yes, tests patching on a temporary copy without touching your real game folder | No | Can keep a permanent working copy of the game and patch only that | No |
| Report file | HTML and JSON | No | Error log in Documents\deltamodErrors | `error.log` |
| Support package | Local ZIP, secrets removed | No | No | No |
| Log viewer | Yes | Log panel in the main window | Patch log shown while patching | No |

## What each one does that the others do not

- **G3M:** profiles you can export, Chapter Mode, declared conflicts, Game Versions snapshots, shortcuts that start the game, playtime, blocklist, data file conversion and comparison, plugins, 7 languages, native macOS and ARM64 builds.
- **PizzaOvenPLUS:** downgrade patches for four Pizza Tower versions, Steam depot download for downgrades, AFOM levels through `mod.json`, AcoustID music identification, built-in tutorial mod.
- **Deltamod:** GameBanana login with likes, comments and collections; itch.io and GameJolt sources; controller mode; tray mode; `deltamod://launch` links; a permanent working copy of the game.
- **Simple FB3 Manager:** re-downloads a clean `data.win` from GameBanana, logs which game files are vanilla, warns about sound files that changed.

## Known problems

Taken from each project's own issues, notices or code on 11 December 2026.

**G3M**
- Full Install is not available on macOS.

**PizzaOvenPLUS**
- The 1.0.10 notice says its self-updater is unreliable and asks users to download from GameBanana and move their mods folder by hand.
- Built on .NET 7, which no longer gets security updates.
- Its parent project's README lists: no easy way to combine xdelta patches, patches failing on new game versions, antivirus false alarms.

**Deltamod** (15 open issues)
- Linux: not working for some users (#71), release file cannot be unpacked (#84), relaunch broken in the AppImage (#95).
- Does not fully remove patches from DELTARUNE (#46); a launch that fails halfway is not rolled back.
- Cannot launch the game with mods (#62), stuck at "Locate the Deltarune files" (#69), Import from Steam broken (#47).
- `.csx` mods with sprites fail on Linux without root (2.1.5 release notes).
- On Windows it asks to force-close G3MTool and similar tools when they are running.

**Simple FB3 Manager**
- Source code and license are not published.
- 7z and RAR archives need WinRAR or 7-Zip installed.
- Reset data.win replaces the game's file with a download.

## Performance

| Test | G3M | PizzaOvenPLUS | Deltamod | Simple FB3 Manager |
|---|---|---|---|---|
| Start-up time | 1.06 s (offscreen Qt `AppWindow`) | Not measured (GUI-only Windows app) | Not measured (359 MB system installer, GUI-only) | Not measured (closed-source GUI app) |
| Memory while idle | 102.4 MB working set (76.8 MB private) | Not measured (GUI-only Windows app) | Not measured (359 MB system installer, GUI-only) | Not measured (closed-source GUI app) |
| Install one mod from GameBanana | 0.0014 s local archive extract (download varies by connection) | Not measured (depends on connection and GUI) | Not measured (depends on connection and GUI) | Not measured (depends on connection and GUI) |
| Apply 5 data-file mods | 13.45 s (via `G3MTool` on DELTARUNE Chapter 5) | Not applicable (xdelta only, no multi-mod merge) | Not measured (delegates merge to bundled `G3MTool`) | Not measured (delegates merge to bundled `G3MTool`) |
| Restore the original game | 0.045 s (165.4 MB `data.win` local copy) | Not measured (GUI-only Windows app) | Not measured (GUI-only Windows app) | Depends on download speed (`Reset data.win` re-downloads file) |

G3M 3.4.8 timings measured on Intel Core Ultra 7 155H, 31.5 GB RAM, Windows 11 Pro using an isolated temp profile (median of 3 runs). Competitors were not GUI-automated or installed system-wide.

## Switching to G3M

**From PizzaOvenPLUS**
1. Install G3M and choose Pizza Tower.
2. Import your mods. PizzaOven packages are converted, and CYOP/AFOM levels come in as mods.
3. Select the mods and press Launch.

**From Deltamod**
1. Install G3M and choose DELTARUNE, UNDERTALE or UNDERTALE Yellow.
2. Import your Deltamod packages (`meta.toml`, `modding.xml`). G3M converts them.
3. Set the order in Priority & Steps.

**From Simple FB3 Manager**
1. Install G3M and choose FRICKBEARS3. Tick Full Install if you do not have the game yet.
2. Import your addons. FRICKBEARS3 addon archives are recognised and converted, and get the FB-Addon tag.

## FAQ

**Which manager supports the most games?**
G3M: seven built in, and any GameMaker game can be added.

**Which ones work on Linux?**
G3M has native Linux builds. Deltamod has Linux builds with open Linux issues. PizzaOvenPLUS and Simple FB3 Manager are Windows programs.

**Can I use two mods that both change `data.win`?**
In G3M, Deltamod and Simple FB3 Manager, yes: all three merge them with G3MTool. PizzaOvenPLUS builds one data-file mod at a time and merges only GMLoader-style folder mods.

**Will the manager change my game for good?**
G3M's normal Launch and Deltamod put every file back when the game closes. PizzaOvenPLUS restores at the next build, and Simple FB3 Manager when you ask.

**Are they free?**
All four are free. G3M and PizzaOvenPLUS are GPL-3.0, Deltamod is EUPL-1.2, Simple FB3 Manager has no published license.

## Sources

- G3M: https://github.com/y114git/G3M (source and CHANGELOG) and the G3MWiki.
- PizzaOvenPLUS: https://github.com/SurfyCrescent97/PizzaOvenPLUS (source, `announcements.json`), https://gamebanana.com/tools/21866; parent project https://github.com/TekkaGB/PizzaOven.
- Deltamod: https://github.com/deltamodders/deltamod (README, releases, issues, source on `develop`).
- Simple FB3 Manager: https://gamebanana.com/tools/22267 and the V.26 download (its text read without running it).
