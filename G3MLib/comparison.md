# G3MLib vs UndertaleModLib (2026 comparison)

Both are .NET libraries that read and write the data files of GameMaker games (`data.win`, `game.unx`, `game.ios`, `data.droid`). A mod tool, mod manager, converter or build pipeline for GameMaker games is usually built on one of them.

- **UndertaleModLib** is the library inside UndertaleModTool. It reads and writes data files, holds the resource models, compiles GML and runs the project system. Decompiling goes through Underanalyzer.
- **G3MLib** covers the same ground and adds patches, merging, diffs, a reference index, asset export and import, GameMaker `.yy` files and a script runner for UndertaleModTool scripts, with async calls, progress and cancellation. It is the library under G3MStudio, G3MTool and G3M.

Versions compared: **G3MLib 1.1.10** and **UndertaleModLib from UndertaleModTool 0.9.2.0**. Last checked: 11 December 2026.

**How to read the tables.** Each cell says what the library does. "No" means it is not in the library (checked in its source code). "Not applicable" means the row cannot apply to that library.

## Contents

- [Summary](#summary)
- [At a glance](#at-a-glance)
- [Getting the library](#getting-the-library)
- [Reading and writing data files](#reading-and-writing-data-files)
- [Patches, merging and diffs](#patches-merging-and-diffs)
- [GML](#gml)
- [Assets and projects](#assets-and-projects)
- [References](#references)
- [Scripting](#scripting)
- [Async, cancellation and threading](#async-cancellation-and-threading)
- [Errors and data safety](#errors-and-data-safety)
- [Performance](#performance)
- [Tests and documentation](#tests-and-documentation)
- [Switching from UndertaleModLib](#switching-from-undertalemodlib)
- [FAQ](#faq)
- [Sources](#sources)

## Summary

- Both read and write the same files, from GameMaker Studio 1 games to GameMaker 2026.1, decompile and compile GML, and run UndertaleModTool's C# scripts.
- **G3MLib** is published on NuGet, has async calls with progress and `CancellationToken` everywhere, a patch format with merging and conflict reports, diffs, a reference index, `.yy` export, and messages written for end users.
- **UndertaleModLib** is not on NuGet and has no async API or cancellation. It applies BPS patches in its project system, which G3MLib does not.

## At a glance

| | G3MLib 1.1.10 | UndertaleModLib (UTMT 0.9.2.0) |
|---|---|---|
| Get it | NuGet package `G3MLib`, with symbols and Source Link | Clone UndertaleModTool and reference the project (builds a local package; not on nuget.org) |
| Target | .NET 10 | .NET 10 (project lists Windows runtime identifiers) |
| Read and write | Stream (sync or async) or path (async) | Stream, sync |
| Progress | Per chunk (`GameMakerProgress`) and per batch item | Message callback |
| Cancellation | `CancellationToken` on every long operation | No |
| GML | Decompile and compile, diagnostic codes | Compile; decompile through Underanalyzer |
| Patches | Create, validate, apply and merge `.g3mpatch`; optional xdelta fallback inside | Applies BPS patches during a project import |
| Diff two files | Standard and full reports | No (only a byte-for-byte equality check) |
| Reference index | Find usages, unreferenced assets, rename and clone with undo | No (UndertaleModTool's window has its own reference search) |
| GameMaker `.yy` files | Read and write | No (one stock UndertaleModTool script imports font data from a `.yy`) |
| UndertaleModTool `.csx` scripts | Translated on the fly (no UTMT scripts bundled): 100 of 110 stock scripts unchanged, 8 more after a small edit | Native; 7 stock scripts fail to compile |
| License | GPL-3.0-only | GPL-3.0 |

## Getting the library

**G3MLib**

```
dotnet add package G3MLib
```

The package holds the library, XML docs, symbols with Source Link, license files and the game-specific definitions. Versions follow a changelog.

**UndertaleModLib** has no package on nuget.org. Clone UndertaleModTool with its Underanalyzer submodule, add the project to your solution and follow its master branch. Building it also produces a local `.nupkg` without package metadata.

## Reading and writing data files

| | G3MLib | UndertaleModLib |
|---|---|---|
| Read | `GameMakerIO.Read` from a stream; `ReadAsync` from a stream or a path | `UndertaleIO.Read`, from a stream |
| Write | `GameMakerIO.Write` to a stream; `WriteAsync` to a stream or a path | `UndertaleIO.Write`, to a stream |
| Read only the general info | `onlyGeneralInfo` | `onlyGeneralInfo` |
| New empty file | `CreateNew()`, `CreateNew2026LTS()` | `CreateNew()` |
| Version checks | `IsGameMaker2`, `IsVersionAtLeast`, `IsNonLTSVersionAtLeast`, `IsLTSBranch`, `IsYYC` | `IsGameMaker2`, `IsVersionAtLeast`, `IsYYC` |
| GameMaker Studio 1 files | Yes (rooms read with empty layer lists, like UTMT) | Yes |
| GameMaker 2024.x and 2026.1 | Yes | Yes |
| Audio groups (`audiogroupN.dat`) | Read and write | Read and write |
| Large embedded audio | Spilled to a temp file until played or exported (cuts RAM usage, cleaned up on close) | Kept in memory |
| Load warnings | `LoadWarnings`; `MayLoseDataOnSave` when something cannot be written back exactly | Warning and message callbacks |
| Repair and validate | `RepairAndValidate` | No |

## Patches, merging and diffs

| | G3MLib | UndertaleModLib |
|---|---|---|
| Create a patch from two files | `PatchService.CreatePatchAsync`, with statistics | No |
| Validate a patch | Manifest, resource types, helpers, source MD5 | No validate call; BPS apply checks CRC32, and a project can list strings that must exist in the data file |
| Apply a patch | To a new file, with staged output and rollback; or to a loaded model | BPS files listed in a project, during import |
| Merge two or more patches | Three-way GML merge, property merge, conflict count and report | No (a project can list sub-projects that import in order, without a conflict report) |
| Diff two data files or patches | Standard and full reports | No |
| xdelta | Optional fallback copy inside a patch; host supplies the xdelta program | No |
| Patch file safety limits | Safe path checks + built-in zip-bomb caps (64 MiB manifest, 2 GiB/entry, 4 GiB total, 500,000 entries) | Not applicable |

## GML

| | G3MLib | UndertaleModLib |
|---|---|---|
| Decompile | Yes | Through Underanalyzer |
| Compile into the data file | Grouped imports, one result per operation | Grouped imports (`CodeImportGroup`) |
| Compile errors | Codes: GML1001 lexer, GML2001 syntax, GML3001 unknown symbol, GML3002 semantic, GML4001 not supported in this version, GML9001 internal | Error messages |
| Macros | `AddMacros`, external macros, self-reference reported | Handled by Underanalyzer |
| Debugger data | Yes | `.yydebug` for GameMaker 1.4 |
| Version-specific code | 2024.2 to 2024.14.4 and 2026.1 | Version checks |

## Assets and projects

| | G3MLib | UndertaleModLib |
|---|---|---|
| Export assets by type and name | Batch, with progress and cancel | No batch export by type and name; project export writes the assets marked as changed, one file each |
| Import sprites, rebuild texture pages | `TexturePageRepacker` and page editor | Project import packs sprite, background and font pictures into new texture pages; no page editor |
| Export frames | `FrameExporter` | Partly: texture page items export as PNG, and sprite project export writes frames |
| GameMaker `.yy` | Read and write | No (one stock UndertaleModTool script imports font data from a `.yy`) |
| Project format | `.g3mproj` folder, one file per resource | Project JSON, one file per resource |
| Project export | Written to a staging folder, then moved into place; cancel leaves the old folder | Backs up the output folder first |
| Build | Skips resources that did not change when the base file matches | No (import reads every asset file) |
| Update only some resources | Yes | Export writes only the assets marked for export; import reads every asset file |

## References

| | G3MLib | UndertaleModLib |
|---|---|---|
| Find usages of a resource | Reference index | No |
| Unreferenced assets | Yes | No |
| Rename with all references, with undo | Yes | No |
| Clone with undo | Yes | No |

UndertaleModTool's window has "Find all references" and "Find unreferenced assets", built on its own reference map outside the library.

## Scripting

| | G3MLib | UndertaleModLib |
|---|---|---|
| Run `.csx` scripts on a data file | `ScriptRunner`, shared by every host | `IScriptInterface`, implemented by UndertaleModTool's window and by UndertaleModCli |
| UndertaleModTool scripts | Names translated before compile (for example `UndertaleModLib` to `G3MLib.DataFile`, `UndertaleData` to `GameMakerData`); 100 of 110 stock scripts compile unchanged, 8 more after a small edit | Native; 7 stock scripts fail to compile against the current library |
| `#load`, Newtonsoft.Json, `RunUMTScript` | Yes | Yes |
| Dialogs | Host plugs in its own through `IScriptInterface`; without a host, safe defaults or a clear `ScriptException` | Window: WPF dialogs. CLI: console prompts |
| Time limit | Yes | No |
| Cancel | `CancellationToken`; result `ScriptRunResult.Cancelled` | Only when a script dialog is cancelled |
| Script that needs a Windows window | Refused with a message naming Windows Forms, WPF or System.Drawing | Runs in UndertaleModTool's window on Windows |

## Async, cancellation and threading

| | G3MLib | UndertaleModLib |
|---|---|---|
| Async calls | Read, write, patch create, validate, apply, merge, diff, export, import, hashing, project export, scripts | No async read or write (the script interface has a few task-returning members) |
| `CancellationToken` | All of the above | No |
| Read and write gate | `BeginRead` and `BeginWrite`; a reader cannot deadlock by becoming a writer | No |
| Lock for shared models | `ModelLock` | No (a few private locks inside texture loading) |
| Logging per operation | `LogService.BeginScope` | Global message callback |

## Errors and data safety

| | G3MLib | UndertaleModLib |
|---|---|---|
| Wrong file opened | Says what the file is (ZIP or `.g3mpatch`, 7z or RAR, xdelta, program, empty, cut short) and which file to pick | Parser error |
| Writing to a path | Temp file `<target>.<id>.g3mtmp`, replaced when complete | Writes to the stream it gets (UndertaleModTool's window saves to a temp file first) |
| Patch output | Validated before it replaces anything | Not applicable |

## Performance

Benchmark from the G3MLib repository: one Windows x64 machine, one run, DELTARUNE Chapter 5 `data.win` (165,423,612 bytes), compared with UndertaleModLib and Underanalyzer at the commits named in the G3MLib README. Full write and full-read memory rows were measured separately in Release builds on Intel Core Ultra 7 155H, 31.5 GB RAM, Windows 11 Pro (median of 3 runs).

| Operation | G3MLib | UndertaleModLib |
|---|---|---|
| Full read | 782 ms | 1,236 ms |
| General info read | 0.332 ms | 2.683 ms |
| Decompile the largest code entry | 17.2 ms | 24.2 ms (Underanalyzer) |
| Write the full file | 1.13 s (3-run Release median) | 3.35 s (3-run Release median) |
| Parse and compile GML | No clear difference | No clear difference |
| Memory after a full read | 296.8 MB working set (139.5 MB managed) | 463.6 MB working set (263.5 MB managed) |

## Tests and documentation

| | G3MLib | UndertaleModLib |
|---|---|---|
| Automated tests | 2,156 passing, without game files | Test projects that need local game files at fixed Steam paths |
| Documentation | XML docs and a wiki: API index, hosting, data files, patches, merge and diff, GML, resources, references, projects, scripting, threading, limits and defaults, FAQ | XML docs; GitHub wiki about file formats |
| Change history | Changelog per version | GitHub release notes |
| Releases | NuGet versions | Stable releases and nightly builds |

## Switching from UndertaleModLib

1. `dotnet add package G3MLib` and remove the UndertaleModLib project reference.
2. Rename namespaces and types:

| UndertaleModLib | G3MLib |
|---|---|
| `UndertaleModLib` | `G3MLib.DataFile` |
| `UndertaleModLib.Models` | `G3MLib.DataFile.Models` |
| `Underanalyzer` | `G3MLib.Analyzer` |
| `UndertaleData` | `GameMakerData` |
| `UndertaleIO.Read` / `Write` | `GameMakerIO.Read` / `Write`, or `ReadAsync` / `WriteAsync` |
| `UndertaleSprite`, `UndertaleCode`, ... | `GameMakerSprite`, `GameMakerCode`, ... |

3. In UI code, use the async calls and pass your `CancellationToken`.
4. Replace file-copy mod logic with `PatchService` and `MergeService`.

## FAQ

**Is G3MLib a fork of UndertaleModLib?**
G3MLib contains code derived from UndertaleModLib (GPL-3.0) and Underanalyzer (MPL-2.0), credited in its notices. Patches, merging, diffs, references, `.yy` files, async and cancellation are its own.

**Can I use G3MLib in a closed-source program?**
No. It is GPL-3.0-only, like UndertaleModLib.

**Does it run on Linux and macOS?**
Yes. G3MTool and G3MStudio use it on Windows, Linux and macOS, on x64 and ARM64.

## Sources

- G3MLib: https://github.com/y114git/G3MLib, NuGet package `G3MLib`, the G3MWiki, and the benchmark in the G3MLib README.
- UndertaleModLib: https://github.com/UnderminersTeam/UndertaleModTool (UndertaleModLib source at release 0.9.2.0; no package found on nuget.org).
