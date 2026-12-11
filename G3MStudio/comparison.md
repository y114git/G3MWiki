# G3MStudio vs UndertaleModTool (2026 comparison)

G3MStudio and UndertaleModTool (UTMT) both open the compiled data file of a GameMaker game (`data.win`, `game.unx`, `game.ios`, `data.droid`) and edit what is inside: sprites, code, rooms, sounds, fonts and the rest. Neither needs the game's source project.

Versions compared: **G3MStudio 1.2.2** and **UndertaleModTool 0.9.2.0** (latest stable release, August 2026; later commits up to December 2026 add no new editor features). Last checked: 11 December 2026.

**How to read the tables.** Each cell says what the program does. "No" means the feature is not in the program; for UndertaleModTool this was checked in its source code. "Not applicable" means the row cannot apply to that program.

## Contents

- [Summary](#summary)
- [At a glance](#at-a-glance)
- [Platforms and installation](#platforms-and-installation)
- [Interface](#interface)
- [Code (GML)](#code-gml)
- [Sprites, textures and fonts](#sprites-textures-and-fonts)
- [Rooms](#rooms)
- [Objects and other resources](#objects-and-other-resources)
- [Sounds](#sounds)
- [Saving, history and projects](#saving-history-and-projects)
- [Patches and mods](#patches-and-mods)
- [Running the game](#running-the-game)
- [Scripts](#scripts)
- [Settings, languages and updates](#settings-languages-and-updates)
- [What UndertaleModTool has that this page does not list for G3MStudio](#what-undertalemodtool-has-that-this-page-does-not-list-for-g3mstudio)
- [Performance](#performance)
- [Switching from UndertaleModTool](#switching-from-undertalemodtool)
- [FAQ](#faq)
- [Sources](#sources)

## Summary

- Both programs open the same files, decompile and compile GML, run UndertaleModTool's C# scripts, run the game, find references and unreferenced assets, and work with project folders.
- **G3MStudio** adds native Linux and macOS builds, seven interface languages, a code editor with completion, live checks and renaming, built-in picture and sound editors, undo for every edit, autosave and Git in projects, and its own patch format with merging. It can also apply xdelta and BPS patches.
- **UndertaleModTool** is Windows-only and English-only. It has no code completion, picture editor or global undo, and no patch file of its own: changes travel as project folders, which can also carry BPS patches. It keeps a few things G3MStudio does not list, such as Spine sprite export and running the game under the GameMaker 1.4 debugger (see [the list below](#what-undertalemodtool-has-that-this-page-does-not-list-for-g3mstudio)).

## At a glance

| | G3MStudio 1.2.2 | UndertaleModTool 0.9.2.0 |
|---|---|---|
| Windows | x64 and ARM64 | x64 and x86 |
| Linux | Native, x64 and ARM64 | No editor (README points to Wine, or the command-line tool) |
| macOS | Native, Intel and Apple Silicon | No editor (command-line tool only) |
| Interface languages | 7: English, Spanish, Japanese, Korean, Russian, Simplified Chinese, Traditional Chinese | English |
| GML completion, hover help, go to definition | Yes | No completion or hover help; click a resource or function name in decompiled code to open it |
| Error check while typing | Yes, plus 17 lint rules | No (compile with Ctrl+K) |
| Picture editor | Built in, with layers | No (export PNG, edit elsewhere, import PNG) |
| Sound tools | Player with waveform, editor, recorder, sound generator | Play and stop; import and export WAV and OGG |
| Undo | Every edit, through a journal | Code text, room editor and tile editor |
| Projects | Project folders with autosave, snapshots and a Git panel | Project folders (no autosave, snapshots or Git) |
| Patches | Creates, applies and merges `.g3mpatch`; creates and applies xdelta; applies BPS | No patch file; project folders carry changed assets, BPS patches and scripts, applied with Project > Open project |
| Scripts | Runs UTMT `.csx` scripts: 100 of the 110 stock scripts unchanged, 8 more after a small edit | Runs its own `.csx` scripts (110 stock; 7 of them do not compile against its current library) |
| Run the game | Windows, and Windows games on Linux and macOS through Wine, Proton, umu or PortProton | Windows |
| Plugins | Yes | No (scripts only) |
| Updates | Built-in updater with SHA-256 check and rollback | Only in debug builds: downloads the latest build, without a checksum |
| License and price | GPL-3.0, free | GPL-3.0, free |

## Platforms and installation

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Built with | .NET 10, Avalonia 12 | .NET 10, WPF |
| Downloads | 6 portable zips: Windows, Linux, macOS, each x64 and ARM64 | Windows zip, Windows single-file zip (its README warns it can be unstable) |
| Install | Unzip and run | Unzip and run |
| First start on Windows | SmartScreen once (unsigned) | Same |
| Open data files from Explorer | Optional "Open with" and `g3mstudio://` link registration | Automatic file association (can be turned off) |
| Other platforms in progress | Not applicable | Avalonia port as an unfinished draft (pull request #2126) |

## Interface

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Layout | Dockable panels: Explorer, Inspector, Problems, Output, Usages, Search, Function Reference, Open Editors, History, Git | Fixed resource tree on the left, tabs on the right, C# command box at the bottom |
| Layout presets | 5 built in plus your own | No |
| Tabs | Pin, preview tab, split right, reopen closed tab, back and forward, tab groups | Close, close others, close all, restore closed tab, back and forward, open in new tab |
| Command palette | Ctrl+Shift+P | No |
| Go to a resource | Ctrl+P and Ctrl+T | Name filter over the tree |
| Resource tree filter | Type prefixes (`spr:`), sort, folders, favourites, tags, collections, saved searches | Name filter |
| Resource tree actions | Rename with pattern or regex, move to folder or group, move up, down, to top or bottom, drag to reorder (setting), copy to another data file, export, import, find usages, tags, colours, delete | Find all references, copy name, open in new tab, delete with reference warning, drag to reorder (setting) |
| Hover preview of resources | Picture and ID | No |
| Change keyboard shortcuts | Every command, with aliases | No |
| Confirmation dialogs | Each one: Ask, Always yes or Always no | Two warnings can be turned off |

## Code (GML)

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Decompile and compile GML | Yes, compile on save | Yes, compile with Ctrl+K |
| Assembly | Switch between GML and assembly | Separate Disassembly tab |
| Syntax colours | Yes, with bracket pair colours | Yes |
| Completion and parameter hints | Yes | No |
| Hover help, Function Reference panel | Yes | No |
| Go to Definition, Peek Definition | Yes: F12, Ctrl+click or a plain click (setting), for resources, functions, macros, enums, globals, instance variables and built-in names | Click a resource or function name to open it; no peek |
| Outline and breadcrumb | Yes | No |
| Check while typing | About 400 ms after the last key, against the open game | No |
| Lint rules | 17 (G3M101 to G3M117), each can be turned off | No (a stock script checks `.csx` scripts, not GML) |
| Check all code after opening | Optional (off by default), checks all entries in the background and fills the Problems panel | Through a stock script (CheckDecompiler): recompiles all code and writes lists of failures; not run on open |
| Search all code | Case, whole word, regex, preview, search while typing | Case, regex, multiline regex, search in assembly, filter by code entry name |
| Replace in all code | Yes, with preview | Through a stock script (FindAndReplace: case, multiline, regex); no preview |
| Find references | Find Usages, Find What It Uses, Find Child Objects; export of results as CSV or Markdown | Find all references, with a type filter and export of results |
| Unreferenced assets | Find Unreferenced Assets, Find Dead Resources (splits into safe to delete and possibly referenced); export as CSV or Markdown | Find unreferenced assets |
| Rename across all code | Yes, also with pattern and regex | No rename command; the FindAndReplace stock script replaces text or regex in all code |
| Asset numbers to names (`draw_sprite(5)`) | Yes; right-click a number to pick a matching asset, built-in constant or enum member | Per number: click it and pick the matching asset or constant; the decompiler also writes names for known asset arguments |
| Compare with the original | Side by side or unified | No |
| Folding, bookmarks, snippets, quick fixes | Yes | No |
| Decompiler settings | About 30, explained in all 7 languages | About 25, in one window |
| Hex view of raw chunks | Go to offset, find bytes, patch bytes, export or replace a chunk | No (Generate offset map only) |
| Strings | Strings editor with CSV import and export | String editor; text and JSON export through scripts |
| Check and repair the data file | Yes | No command; stock scripts check code (CheckDecompiler) and repair missing code locals (RestoreMissingCodeLocals) |

## Sprites, textures and fonts

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Frames | Add, duplicate, delete, import, replace | View; remove; replace a frame by importing a PNG over its texture page item |
| Import frames from a sheet, strip or GIF | Yes | Through scripts (PNG folder; GIF through a script that needs Windows) |
| Export | Frames (full or trimmed), GIF, mask | All frames as PNG, mask as PNG, Spine sprites as `spine.json` and atlas; GIF through a script |
| Picture editor | Pencil, eraser, fill, shapes, text, selections, lasso, magic wand, free transform | No |
| Layers | Opacity and 5 blend modes | No |
| Adjustments | Hue, saturation, brightness, contrast, posterize, dither, outline, blur, greyscale | No |
| Animation preview | Speed, loop, onion skin | Playback speed fields |
| Picture of another size | Asks: stretch, keep 1:1 or grow the sprite; keeps or fits the collision box (choice can be remembered in Settings) | Replaces the texture page picture |
| Collision masks | 9 modes, including precise per frame and rotated rectangle; tolerance | 3 modes (rectangle, precise, rotated rectangle) and a box mode number |
| Zoom | From 10% | No zoom in the sprite editor (the texture page editor zooms with the mouse wheel) |
| Texture pages | Export, replace, edit, move to group, resize, repack all | Export and replace a page item or page as PNG |
| Tile sets | Edit, find rooms using a tile, animated tiles | Background and tile set editor |
| Auto tiles | Rule sets with 47, 16 or 256 layouts | No |
| Fonts | Edit glyphs, add ranges (Latin, Cyrillic, Greek, Japanese, CJK, Hangul and more), kerning, replace from `.ttf`, `.otf` or `.ttc` | Edit glyphs and rectangles, add empty glyph, sort, update range, kerning |

## Rooms

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Room canvas | Grid, snap, align, multi-select, duplicate, views, zoom | Grid snap, views, mouse-wheel zoom, copy and paste of instances, tiles, sprites and particles |
| Tile editing | Paint, erase, fill, rectangle, line, pick, auto-tile brush | Tile editor with mirror, flip, rotate, tiling mode, undo and redo |
| Tile layer CSV | Export and import | Export and import |
| Add layers | Instances, tiles, background, assets, effect, UI | Instances, tiles, background, assets |
| Save a room as PNG | Yes | Yes |
| Play only this room | Ctrl+Shift+F5 | Not in the window; stock scripts add an in-game go-to-room menu |
| Room order | Up, down, remove | Room order list in the general info editor |

## Objects and other resources

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Objects and events | Yes, with physics shape | Yes |
| Paths | Canvas with reverse, mirror, flip, snap | Table of X, Y and speed |
| Timelines | Moments: duplicate, copy, move, shift | Table of steps and code |
| Sequences | Timeline, graph mode, tracks, preview | No editor |
| Animation curves | Curve editor with presets | No editor |
| Particle systems | Preview and emitters | System and emitter editors |
| Shaders | Edit with a check step | Edit the six source blocks |
| Extensions | Files, functions, arguments | Extension, file and function editors |
| Texture and audio groups | Move resources between groups, new and rename group | Group editors |
| General info, global init, game end, variables, functions, code locals | Properties grid and dedicated views | Dedicated editors |
| Copy resources to another data file | With dependencies | Through stock scripts: sprites, backgrounds, fonts, sounds, objects |
| Export as GameMaker asset (`.yy`) | Sprites, sounds, scripts, objects, rooms | No (one stock script imports font data from a `.yy`) |

## Sounds

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Play | Waveform, region play, loop, level meter, spectrum, volume | Play and stop |
| Import | WAV, OGG, MP3 (MP3 is stored as OGG) | WAV and OGG |
| Export | One sound, or all sounds to a folder | One embedded sound; all sounds through a script |
| Sounds in `audiogroupN.dat` | Replaced and written on save | Played and replaced in the loaded group |
| Edit audio | Regions, zoom, apply | No |
| Record from a microphone | Yes | No |
| Sound generator | Yes, with presets | No |

## Saving, history and projects

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Save | Writes a new file, reads it back to check it, optionally keeps 1 to 100 backups (configurable in Settings), then replaces | Writes a temporary file, then moves it over the original |
| Undo | Every edit, with a memory limit you set | Code text, room editor, tile editor |
| Crash recovery | Restores unsaved edits after a crash (local only, configurable) | No |
| Lost data file | Finds the moved file by hash | No |
| Project folders | Full or Delta projects, one file per resource | One file per resource |
| Autosave and snapshots | Optional autosave (interval configurable); keeps up to 500 project snapshots (older ones pruned automatically) | No built-in autosave; the AutoBackup stock script copies the data file on a timer (5 minutes or more) |
| Outside changes to the file | Three-way merge, replace, keep both, decide later | No |
| Git | Panel: init, branches, fetch, pull, push, stage, commit | No |
| Open UTMT projects | Yes | Yes |

## Patches and mods

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Create a patch others can apply | `.g3mpatch` (resource level) or xdelta | No patch file; project folders hold the changed assets, and others apply them with Project > Open project |
| Apply a patch | `.g3mpatch`, xdelta, BPS | Project folders, including BPS patches listed in them |
| Merge several patches | Yes, with a conflict report | No merge tool or conflict report; a project can list sub-projects that import in order |
| Validate a patch | Yes | No validate command; a project can list strings that must exist, otherwise the import stops |
| Compare two data files | Side by side, picture overlay, swipe, difference | No |
| Mod packs | Export and apply, with a status per change | Project folders (assets, scripts, file copies, BPS patches, sub-projects), applied with backup and restore; no status per change |
| Keep the original game file | Optional clean copy on first open (used for diffs and creating patches; can be turned off in Settings) | Only for project imports: changed files are copied to `.modbackup` and restored before the next import |

## Running the game

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Run | F5, restart Ctrl+F5, stop Shift+F5 | F5 runs a temporary copy |
| Runtime choice | Run with Runtime | Run with another runner (Alt+F5) |
| GameMaker 1.4 debugger | No | Shift+F5 runs under the debugger and writes `.yydebug` |
| Game output | Output panel with filter and times | Written to a log file |
| Run settings | Profiles, arguments, working folder, environment variables, linked files | Runtime search folders |
| Restart after each edit | Optional | No |
| Linux and macOS | Wine, Proton, umu, PortProton or your own command | No |
| Steam games | Waits for the Steam relaunch | No wait for the Steam relaunch; a temporary run clears the Steam app ID in the copy |

## Scripts

| | G3MStudio | UndertaleModTool |
|---|---|---|
| UTMT `.csx` scripts | Translated to G3MLib names and run; 100 of the 110 stock scripts compile unchanged, 8 more after a small edit listed in the wiki | Native |
| Scripts that need changes | 7 use members UTMT 0.9.2.0 does not have either (a one- to ten-line edit each); `ImportGraphicsAdvanced` needs its options dialog replaced by questions; `ExportAllRoomsToPNG` and `FontEditor` build UTMT's own window and cannot run | 7 of its own stock scripts fail to compile against its current library |
| Script dialogs | Questions, text input, file and folder pickers open as G3MStudio dialogs | WPF dialogs |
| C# one-liners | Tools > Run C# Command | Command box at the bottom of the window |
| Stop a running script | Escape or Cancel | No |
| Undo a script | No (one bulk change; use Revert to Saved) | No |

## Settings, languages and updates

| | G3MStudio | UndertaleModTool |
|---|---|---|
| Interface languages | 7 | 1 |
| Themes | About 50 colour keys, import and export | Dark mode switch |
| Interface scale | Auto and 50% to 200%, three densities | No setting |
| Settings | 20 pages | One window with about 15 options |
| Plugins | Install from ZIP, folder or GitHub; update; hot reload | No |
| Updates | Downloads the zip for your system, checks its SHA-256, rolls back on failure | Debug builds only: "Update app to latest commit", no checksum |
| Crash and hang reports | Opt-in and anonymous (off unless enabled; hang reports trigger after a 10 s freeze) | No reports sent; crashes are written to text files next to the program |

## What UndertaleModTool has that this page does not list for G3MStudio

- Project folders as a mod format: sub-projects, file copies and deletes, BPS patches and scripts, with a backup of changed game files.
- Stock scripts for jobs G3MStudio does in its window, such as FindAndReplace, AutoBackup, CheckDecompiler and an in-game go-to-room menu.
- Spine sprite export (`spine.json` and atlas).
- Running the game under the GameMaker 1.4 debugger with `.yydebug` output.

## Performance

| Test | G3MStudio | UndertaleModTool |
|---|---|---|
| Open DELTARUNE Chapter 5 `data.win` | 1.34 s | 1.79 s |
| Save the same file | 1.13 s | 3.35 s |
| Decompile all code | 0.89 s | 0.70 s |
| Memory after opening | 296.8 MB working set (139.5 MB managed) | 463.6 MB working set (263.5 MB managed) |
| Search all code for one word (`"global"`, 2,019 hits) | 2.9 ms | 2.5 ms |

Measured in Release builds of each editor's underlying library (`G3MLib` 1.1.10 vs `UndertaleModLib` 0.9.2.0) on Intel Core Ultra 7 155H, 31.5 GB RAM, Windows 11 Pro, using DELTARUNE Chapter 5 `data.win` (165,423,612 bytes, 11,853 code entries), median of 3 runs. Window UI rendering adds minor overhead on top of library I/O.

## Switching from UndertaleModTool

1. Download the zip for your system from the G3MStudio releases page and unzip it.
2. Open your `data.win` with File > Open or by dragging it on the window.
3. For an UndertaleModTool project, use Project > Open Project.
4. For scripts, use Tools > Run Script, or drop the `.csx` on the window.
5. To share your changes, use Mods > Create Patch.

| UndertaleModTool | G3MStudio |
|---|---|
| Resource tree | Explorer |
| Search in code (Ctrl+Shift+F) | Find in Code (Ctrl+Shift+F) |
| Find all references | Find Usages (Shift+F12) |
| Find unreferenced assets | Find Unreferenced Assets, Find Dead Resources |
| Scripts menu | Tools > Run Script |
| Command box | Tools > Run C# Command |
| Compile (Ctrl+K) | Save changes (Ctrl+S) in the code tab |
| Run game (F5) | Run Game (F5) |

## FAQ

**Is G3MStudio a fork of UndertaleModTool?**
No. It is a separate program. Its library, G3MLib, contains code derived from UndertaleModLib and Underanalyzer, credited in its notices.

**Does G3MStudio run on Linux and macOS?**
Yes, natively. UndertaleModTool's editor is Windows-only.

**Can G3MStudio run my UndertaleModTool scripts?**
Yes. 100 of the 110 stock scripts compile unchanged and 8 more after a small edit. Seven of those eight do not compile in UndertaleModTool 0.9.2.0 either. The last two, `ExportAllRoomsToPNG` and `FontEditor`, build UndertaleModTool's own Windows window; G3MStudio has Save Room as PNG and a font editor instead.

**Can I share my changes without the whole data file?**
In G3MStudio, yes: create a `.g3mpatch` or an xdelta patch. In UndertaleModTool, share a project folder with the changed assets.

## Sources

- G3MStudio: https://github.com/y114git/G3MStudio and the G3MWiki.
- UndertaleModTool: https://github.com/UnderminersTeam/UndertaleModTool (source at release 0.9.2.0, commits to December 2026, README, SCRIPTS.md, pull request #2126).
