# G3MTool vs Delta Patcher vs UndertaleModCli (2026 comparison)

Three free tools for patching GameMaker games. They work at different levels:

- **Delta Patcher** creates and applies xdelta patches. An xdelta patch is a list of byte changes between two exact files; Delta Patcher does not look inside the game.
- **UndertaleModCli** is the command-line part of UndertaleModTool. It loads a data file, runs C# scripts, dumps and replaces code and textures, and builds UndertaleModTool projects.
- **G3MTool** reads GameMaker data files. It creates patches that store changes per resource (`.g3mpatch`), applies and merges them, compares files, runs UndertaleModTool scripts, and creates and applies xdelta patches. It comes as a command-line tool and as a window.

Versions compared: **G3MTool CLI 1.3.10 and GUI 1.0.10**, **Delta Patcher 3.1.6** (August 2025; the latest commit is from October 2026), **UndertaleModCli from UndertaleModTool 0.9.2.0** (August 2026). Last checked: 11 December 2026.

**How to read the tables.** Each cell says what the tool does. "No" means the tool does not have it (checked in its source code). "Not applicable" means the row cannot apply to that tool.

## Contents

- [Summary](#summary)
- [At a glance](#at-a-glance)
- [xdelta patches and .g3mpatch patches](#xdelta-patches-and-g3mpatch-patches)
- [Creating and applying patches](#creating-and-applying-patches)
- [Merging several mods](#merging-several-mods)
- [Inspecting and comparing](#inspecting-and-comparing)
- [Scripts and other programs](#scripts-and-other-programs)
- [Automation](#automation)
- [Window](#window)
- [Platforms](#platforms)
- [Safety and messages](#safety-and-messages)
- [Performance](#performance)
- [Switching from Delta Patcher](#switching-from-delta-patcher)
- [Switching from UndertaleModCli](#switching-from-undertalemodcli)
- [FAQ](#faq)
- [Sources](#sources)

## Summary

- **For one xdelta patch on one exact file,** Delta Patcher and G3MTool both do the job. Delta Patcher offers more xdelta settings (compression level, secondary compressor, window size, a patch description); G3MTool uses xdelta defaults unless you pass your own arguments with `execute xdelta`.
- **For several mods at once, or a patch that should survive other mods,** only G3MTool can do it: it merges xdelta, `.g3mpatch`, script and whole-file mods into one result and reports conflicts.
- **For scripting,** G3MTool and UndertaleModCli both run UndertaleModTool `.csx` scripts. UndertaleModCli also has `dump`, `replace`, `new` and an interactive console; G3MTool adds time limits, cancel, JSON output and patch commands.

## At a glance

| | G3MTool | Delta Patcher | UndertaleModCli |
|---|---|---|---|
| Reads GameMaker data | Yes | No (bytes only) | Yes |
| Create xdelta patches | `xpatch create` (xdelta defaults) | Yes, with level, secondary compressor, window size, checksum and description options | No |
| Apply xdelta patches | `xpatch apply` or `patch apply` | Yes | No |
| Resource-level patches | Create, apply, validate `.g3mpatch` | No | No patch file; `project build` applies per-resource project folders |
| BPS patches | No | No | Applied during `project build` |
| Merge several mods | 2 to 100 inputs, with conflict report | No | No merge with conflicts; a project can chain sub-projects |
| Run UndertaleModTool `.csx` scripts | `execute`: 100 of 110 stock scripts unchanged, 8 more after a small edit | No | `load --scripts` |
| Compare two files | `diff`, Markdown report | No | No |
| Command line | Full | One optional argument: a patch path to open | Full |
| Window | Yes (G3MToolGUI) | Yes | No |
| JSON output | `--json` | No | No |
| Windows | x64, ARM64 | x86, x64 (Windows 7 and newer) | Windows build |
| Linux | x64, ARM64 | x64, needs GTK 3; Flathub | Ubuntu build |
| macOS | Intel and Apple Silicon | macOS 11 and newer, universal | Apple Silicon and Intel builds |
| Download size | CLI 49.5 MB, GUI 60.8 MB (Windows x64) | 1.5 to 4.3 MB | 59.7 MB (Windows x64) |
| License | GPL-3.0 | GPL-2.0 | GPL-3.0 |

## xdelta patches and .g3mpatch patches

An xdelta patch says "at this byte offset write these bytes". It applies only to the exact file it was made from:

- A second xdelta mod made for the original game fails, or breaks the file, once the first mod has changed the bytes.
- A game update makes every old patch fail.
- Nothing shows what the patch changes until it is applied.

A `.g3mpatch` is a ZIP with a manifest (`g3mpatch.json`) and one entry per changed resource: the new code of one script, the new frames of one sprite, one room. G3MTool applies the changes by resource name, so two mods that change different resources apply together, and edits to the same code are merged line by line.

`patch create --xdelta-fallback` also stores an xdelta copy inside the `.g3mpatch`, used only when the resource-level apply is not possible.

## Creating and applying patches

| | G3MTool | Delta Patcher | UndertaleModCli |
|---|---|---|---|
| Create from original and modified file | `.g3mpatch` or xdelta | xdelta | No |
| Apply | `.g3mpatch`, `.zip`, xdelta, VCDIFF, `.csx`, or a whole modified data file | xdelta | BPS, only inside `project build` |
| Turn an xdelta mod into a `.g3mpatch` | `patch create original.win mod.xdelta` | No | No |
| xdelta settings | Defaults; any xdelta arguments through `execute xdelta -- ...` | Compression level 0 to 9, secondary compressor (lzma, djw, fgk, none), source window size, checksum on or off | Not applicable |
| Patch description | Manifest with tool, version, source and target MD5, statistics | Free text stored in the xdelta header, shown when applying | Not applicable |
| Check before applying | `patch validate`, also checks the patch was made for your file (MD5) | Adler-32 checksum while applying (can be turned off) | Not applicable |
| Statistics | Changed, new and deleted resources and files | No | Not applicable |
| Where the output goes | A new file; the original is never touched | By default the original is replaced by the patched file; with "Backup original file" the original stays and the patched copy is saved next to it | Not applicable |
| Many inputs at once | `patch batch apply` and `patch batch create`, up to 1000 inputs, identical jobs reused | No | No (several scripts per `load` are allowed) |
| Cache for big files | `--cache` (`.g3mcache`) | No | No |

## Merging several mods

```
G3MTool patch merge data.win modA.g3mpatch modB.xdelta modC.g3mpatch --code --properties --apply data_merged.win --report merge.md
```

| | G3MTool | Delta Patcher | UndertaleModCli |
|---|---|---|---|
| Merge | 2 to 100 inputs, lowest priority first: `.g3mpatch`, xdelta, `.csx`, whole data files | No | No merge command; `project build` can chain sub-projects |
| Two mods edit the same code | `--code`: three-way GML merge | No | No |
| Two mods edit the same properties | `--properties`: deep merge | No | No |
| Conflicts | Counted and written to a Markdown report | No | No |
| Low memory mode | `--sequential` (applies mods one by one instead of holding all in RAM) | No | No |
| Many merge sets | `patch batch merge` | No | No |

Other programs use this command: Deltamod 2 and Simple FB3 Manager run G3MTool to combine the mods a player has turned on.

## Inspecting and comparing

| | G3MTool | Delta Patcher | UndertaleModCli |
|---|---|---|---|
| Data file summary | `info`: file name and size, game name, bytecode version, version, resource counts, general info, first rooms of the room order | No | `info`: name, GameMaker Studio 2 flag, YYC flag, bytecode version, configuration |
| Full listing | `info -v`: one line per resource | No | `dump` writes code, strings, textures and sprites to files |
| What a patch changes | `info patch.g3mpatch`: manifest summary, counts by type with `-v` | Shows the stored description | No |
| Wrong file picked | Names the file type (ZIP or `.g3mpatch`, 7z or RAR, xdelta, program, empty, cut short) and says which file to pick | Says the original does not match when xdelta reports it; otherwise "See log" | Library read error |
| Compare two data files or two patches | `diff`, standard or `--full` with code and JSON diffs | No | No |

## Scripts and other programs

| | G3MTool | UndertaleModCli |
|---|---|---|
| Run a script on a data file | `execute script.csx --data data.win --output out.win` | `load data.win --scripts script.csx --output out.win` |
| UndertaleModTool scripts | Names translated to G3MLib before compiling; 100 of 110 stock scripts compile unchanged, 8 more after a small edit (7 of them fail in UndertaleModTool 0.9.2.0 as well); 2 need UndertaleModTool's own window | Native; 7 stock scripts fail to compile |
| `#load` helpers and Newtonsoft.Json | Yes | Yes |
| Script questions and inputs | CLI auto-answers defaults for unattended runs; GUI opens dialogs | Console prompts |
| Time limit | `--timeout <seconds>` | No |
| Stop with Ctrl+C | Yes, exit code 130, temporary files removed | No handler: Ctrl+C ends the process at once, without cleanup |
| Export to a folder without saving the data file | `--output <folder>` | `dump` |
| One line of C# or an interactive console | Interactive prompt for G3MTool commands | `load -l "<C#>"` and `load -i` (run script, run C#, save, info) |
| New empty data file | Through a script (`MakeNewDataFile`) | `new` |
| Replace code or textures from files | Through a script or a `.g3mpatch` | `replace --code`, `replace --textures` |
| Build an UndertaleModTool project | No | `project build` |
| Run another program or raw xdelta | `execute program`, `execute xdelta -- ...` | No command (a C# script can start a program) |

## Automation

| | G3MTool | Delta Patcher | UndertaleModCli |
|---|---|---|---|
| JSON output | `--json` on patch, xpatch, execute and diff: `success`, outputs, statistics, warnings | No | No |
| Exit codes | 0 success, 1 failure, 130 cancelled; `execute` passes the program's own code | Not applicable (window program) | 0 and non-zero |
| Output encoding when redirected | UTF-8 | Not applicable | System default |
| Log file | `-l <path>`, or `-l default` for `logs/` next to the program | Log panel in the window | No |
| Config files or environment variables | None: same arguments, same result | Not applicable | None |

## Window

| | G3MTool | Delta Patcher | UndertaleModCli |
|---|---|---|---|
| Operations | 11: create, apply, validate, merge patches, compare, inspect, create and apply xdelta, xdelta arguments, run a script, run a program; batch mode for create, apply and merge | 2: apply and create xdelta | Not applicable |
| Progress and cancel | Progress bar and Cancel for every operation | No progress bar or cancel; window is disabled while working | Not applicable |
| Drag and drop | No | One file per field | Not applicable |
| Log | Colour-coded Activity panel, save to file | Log panel, hidden until opened | Not applicable |
| Dark mode | Follows the system | Yes | Not applicable |
| Languages | English | English (Italian and Portuguese translation files exist but are not loaded) | Not applicable |

## Platforms

| | G3MTool | Delta Patcher | UndertaleModCli |
|---|---|---|---|
| Builds | Windows, Linux, macOS, each x64 and ARM64 | Windows x86 and x64, Linux x64, macOS universal | Windows, Ubuntu, macOS (Apple Silicon and Intel) |
| Install | One self-contained file, no runtime needed | Unzip; Linux needs GTK 3 | Unzip |
| xdelta | Bundled per platform | Built in (xdelta 3.1.0) | Not applicable |
| Files over 4 GB | Yes | Yes | Yes |
| Latest release | December 2026 | August 2025 | August 2026 |

## Safety and messages

| | G3MTool | Delta Patcher | UndertaleModCli |
|---|---|---|---|
| Original file | Never changed; output is a new file | Replaced by default | Saved only where `--output` points |
| Broken or hostile patch files | Safe path checks + built-in zip-bomb caps (64 MiB manifest, 2 GiB/entry, 4 GiB total, 500,000 entries) | Not applicable | Not applicable |
| Patch made for another game version | `patch validate --data` warns; apply skips the stored xdelta copy when the MD5 does not match | Checksum error while applying | Not applicable |
| Failed apply | Nothing written | Patched file not created | Not applicable |
| Example wrong-file message | "This is a zip archive or a .g3mpatch, not a GameMaker data file. Pick the game's data.win (or game.unx, game.ios, data.droid)." | "See log" or a checksum message | Parser error |

## Performance

| Test | G3MTool | Delta Patcher | UndertaleModCli |
|---|---|---|---|
| Apply a 0.94 MB xdelta to DELTARUNE Chapter 5 | 0.72 s | GUI-only (uses xdelta3 3.1.0; no CLI batch mode) | Not applicable |
| Create a patch from two Chapter 5 files | 1.83 s (xdelta) / 8.94 s (`.g3mpatch`) | GUI-only (uses xdelta3 3.1.0; no CLI batch mode) | Not applicable |
| Merge 5 mods | 13.45 s | Not applicable | Not applicable |
| Run one export script (`Data.Strings`) | 2.98 s | Not applicable | 3.63 s |

Measured on Intel Core Ultra 7 155H, 31.5 GB RAM, Windows 11 Pro using DELTARUNE Chapter 5 `data.win` (165,423,612 bytes), median of 3 runs with non-interactive `Data.Strings` export. Delta Patcher wraps `xdelta3` in a GUI without a CLI batch mode.

## Switching from Delta Patcher

| Delta Patcher | G3MTool command line | G3MTool window |
|---|---|---|
| Apply patch | `G3MTool xpatch apply data.win mod.xdelta data_patched.win` | Apply XDelta patch |
| Create patch | `G3MTool xpatch create original.win modded.win mod.xdelta` | Create XDelta patch |
| Compression level, secondary compressor | `G3MTool execute xdelta -- -e -9 -S lzma -s original.win modded.win mod.xdelta` | Run XDelta arguments |
| (no equivalent) Make a patch that works next to other mods | `G3MTool patch create original.win mod.xdelta mod.g3mpatch` | Create a patch |
| (no equivalent) Install three mods at once | `G3MTool patch merge data.win a.xdelta b.xdelta c.xdelta -a data_merged.win` | Merge patches |

Existing `.xdelta` files keep working.

## Switching from UndertaleModCli

| UndertaleModCli | G3MTool |
|---|---|
| `info data.win` | `G3MTool info data.win` |
| `load data.win --scripts script.csx --output out.win` | `G3MTool execute script.csx --data data.win --output out.win` |
| `dump data.win -o folder` | An export script with `--output folder/` (G3MTool ships `Export*` scripts) |
| `replace`, `new`, `project build`, `load -i` | No direct equivalent; use a script, or G3MStudio for projects |
| (no equivalent) | `patch create`, `patch apply`, `patch merge`, `diff` |

## FAQ

**Can G3MTool apply my old xdelta patches?**
Yes, with `xpatch apply` or `patch apply`.

**Does G3MTool need .NET or xdelta installed?**
No. It is one self-contained file with xdelta inside.

**Can Delta Patcher install two mods at once?**
Only when the second patch was made for the result of the first. It has no merge.

**Which games does it work with?**
GameMaker games with a `data.win`, `game.unx`, `game.ios` or `data.droid`.

## Sources

- G3MTool: https://github.com/y114git/G3MTool and the G3MWiki.
- Delta Patcher: https://github.com/marco-calautti/DeltaPatcher (source at master, release 3.1.6).
- UndertaleModCli: https://github.com/UnderminersTeam/UndertaleModTool (UndertaleModCli source, release 0.9.2.0).
- Deltamod's use of G3MTool: https://github.com/deltamodders/deltamod (`node/GamePatching.js`).
