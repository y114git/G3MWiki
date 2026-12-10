# Coming from UTMT

This page is for you if you used UndertaleModTool (UTMT). It shows where the things you know are in G3MStudio, which keys work the same, how to run your UTMT scripts, which command replaces each importer and exporter script, and how to bring over projects and mods.

## The big differences

- **No script needed for import and export.** In UTMT you ran **Scripts > Resource Exporters > ExportAllSprites.csx** or **Scripts > Resource Importers > ImportGraphics.csx**. In G3MStudio these are commands in the menus and in the right-click menu of the Explorer. Most of them work on what you selected, and every import shows a preview first.
- **Undo works for edits and imports.** An import, a rename or a delete is one step that **Edit > Undo** (`Ctrl+Z`) takes back. A script run is the exception: see [Run your UTMT scripts](#run-your-utmt-scripts). Unsaved edits also survive a crash (see [History, journal and crash recovery](../projects/history.md)).
- **Save checks the file first.** G3MStudio writes the new data file, reads it back to check it, and only then replaces the old one. It keeps backups (see [Saving and backups](../projects/saving.md)).
- **Your old scripts still run.** **Tools > Run Script...** runs `.csx` scripts. Scripts written for UTMT are translated before they run, so most work as they are. You can also drop a `.csx` file on the window. Many of them are not needed in G3MStudio, because the command is built in.
- **UTMT projects convert.** **Project > Open Project...** reads a UTMT project folder. See [Guide: import from UTMT](../projects/guide-utmt-import.md).

## Where things are

| In UTMT | In G3MStudio |
|---|---|
| The resource tree on the left | The **Explorer** panel. Type in the filter box at its top to find anything by name. See [Explorer](../interface/explorer.md). |
| Double click an item to edit it | The same: it opens in a tab. The properties are in the list under the editor and in the **Inspector** panel. |
| **File > Open**, **File > Save** | The same. |
| **Scripts** menu | **Tools > Run Script...**, **Tools > Run Recent Script** and **Tools > Run C# Command...**. Put your scripts in the `Scripts` folder next to the program to pick them from a list (see [Data folder](user-data.md#what-the-program-folder-holds)). |
| Search in code | **Edit > Find in Code...** (`Ctrl+Shift+F`) |
| Right-click > **Find all references** | Right-click > **Find Usages**. **Export...** in the Usages panel saves the list as CSV or Markdown. |
| Drag items in the resource tree to change their order | **Edit > Move Up**, **Move Down**, **Move to Top**, **Move to Bottom**, or drag after you turn on **Settings > Explorer > Reorder resources by dragging them**. |
| Code in the GML or ASM tab | The code editor. **Switch to assembly** in its button bar shows the bytecode. See [Code Editor](../code/code-editor.md). |
| Run the game (Temp run game) | **Run > Run Game** (`F5`). See [Run the game](../projects/run-game.md). |
| Run game with other runner | **Run > Run with Runtime...** |
| Generate offset map | **Tools > Write Chunk Offset Map** |
| Find unreferenced assets | **Edit > Find Unreferenced Assets** |
| Settings | **File > Settings** (`Ctrl+,`) |
| Anything else | **View > Command Palette...** (`Ctrl+Shift+P`) lists every command by name, with its shortcut. |

## Keys

| Habit from UTMT | In G3MStudio |
|---|---|
| `Ctrl+N` new, `Ctrl+O` open, `Ctrl+S` save | The same. `Ctrl+N` is **New Data File...**. `Ctrl+Shift+S` is **Save As...** |
| `Ctrl+Shift+F` search in code | The same: **Find in Code...** |
| `Ctrl+W` close tab, `Ctrl+Shift+W` close all tabs, `Ctrl+Shift+T` reopen the closed tab | The same. See [Tabs](../interface/tabs.md) |
| `Ctrl+Tab`, `Ctrl+Shift+Tab` | The same: next and previous tab |
| `F5` temp run game | The same: **Run Game** |
| `Ctrl+Q` closes the data file | `Ctrl+Q` is **Exit**. **Close** (the data file) is `Ctrl+Alt+W` |
| `Shift+F5` runs under the GameMaker debugger | `Shift+F5` is **Stop Game**. There is no debugger command |
| `Alt+F5` run with another runner | **Run with Runtime...** has no key. Give it one in the [shortcuts editor](../settings/shortcuts-editor.md) |

`Ctrl+Shift+P` lists every command with its key. Any key can be changed.

## Words that differ

| UTMT | G3MStudio | Meaning |
|---|---|---|
| Data file, `data.win` | Data file | The same file. |
| Backgrounds | Tile Sets | One type: the Explorer shows backgrounds and tile sets together. The export folders are still called `Backgrounds` and `Tilesets`. |
| Game objects | Objects | The export folder is `GameObjects`. |
| Code entries | Code | Each entry is named as in UTMT, such as `gml_Object_obj_player_Create_0`. |
| Embedded textures | Texture pages | The big pictures that hold the sprite frames. See [Textures and texture pages](../graphics/textures.md). |
| Texture page items | The picture of a frame, tile set or font | Edited through the sprite, tile set or font that uses it. |
| Project | Project | Not the same thing. A G3MStudio project keeps your changes as files beside the data file. See [Projects and Project mode](../projects/overview.md). |

Every other term is in the [Glossary](../reference/glossary.md).

## Run your UTMT scripts

1. Open the data file. A script needs one, and it needs a file without unsaved edits. With unsaved edits G3MStudio warns that the undo history is cleared and asks before it goes on.
2. Choose **Tools > Run Script...**, or drop the `.csx` file on the window. When the `Scripts` folder next to the program holds scripts, you can pick one from it.
3. Read the question that appears and confirm. Only run scripts you trust: a script can change anything in the data file and read and write any file on the computer.
4. While it runs, the window shows the progress overlay. **Cancel** (or `Escape`) stops the script at its next call into the library. What it changed so far stays.

A script run is one bulk change. **Edit > Undo** does not take it back. Use **File > Revert to Saved...**, or save a copy first. **Tools > Run C# Command...** runs a few lines of C# the same way, with the same globals.

What happens to the parts of a script that talk to you:

| In the script | In G3MStudio |
|---|---|
| `ScriptMessage`, `SetUMTConsoleText` | A notification |
| `ScriptWarning` | A warning notification |
| `ScriptError` | Stops the script. The error is a notification, the title in front of the text |
| `ScriptQuestion` | A yes or no dialog |
| `ScriptInputDialog`, `SimpleTextInput` | A text box dialog |
| `PromptLoadFile`, `PromptSaveFile`, `PromptChooseDirectory` | A file or folder picker |
| `ChangeSelection` | After the script ends, the last resource it selected opens in a tab |
| Progress bar calls | The progress overlay |
| `ExePath` | The folder above the nearest `Scripts` folder over the script, as in UTMT. A script in `Scripts` next to the program gets the program folder. Another script gets its own folder |

Names are translated before the script compiles: `UndertaleModLib` becomes `G3MLib.DataFile`, `Underanalyzer` becomes `G3MLib.Analyzer`, `undertaleData` becomes `gameMakerData`, and other names that start with `Undertale` start with `GameMaker`. The same holds for files a script pulls in with `#load`, and `using UndertaleModTool;` keeps working. Newtonsoft.Json is available, as in UTMT. In the data of a game from before GameMaker Studio 2, a room has an empty `Layers` list, as in UTMT.

What does not work:

- A script that builds its own window with Windows Forms, WPF or `System.Drawing` cannot run. The error says so before the compiler lines. Look for the built-in command instead (tables below).
- Of the 110 stock scripts of UTMT, 100 compile as they are. Eight more run after a small edit: seven of them do not compile in UTMT 0.9.2.0 either, and `ImportGraphicsAdvanced` needs its options dialog replaced by questions. The changes are listed in [Stock scripts that need an edit](../../G3MTool/csx-scripting.md#stock-scripts-that-need-an-edit). For unused resources see also [Find dead resources](../code/dead-resources.md).
- Two build UTMT's own Windows window and cannot run: `ExportAllRoomsToPNG` (use **Room > Save Room as PNG...**) and `FontEditor` (use **Font > Edit Image...** and **Font > Replace Font File...**).
- A compile error that names a missing member means the script uses something UTMT had and G3MLib does not. Change that call, or send the script in a bug report.

The same scripts also run in [G3MTool](../../G3MTool/csx-scripting.md#scripts-from-utmt), on the command line, where there is no dialog: pass the folders with `--input` and `--output`.

Other stock scripts that have a command here:

| UTMT script | In G3MStudio |
|---|---|
| FindAndReplace | **Edit > Replace in Code...** (`Ctrl+Shift+H`) |
| RestoreMissingCodeLocals | **Tools > Repair Data File...** |
| LintAllScripts | **Tools > Check Data File**, or **Settings > Code editor > Check all code after opening a file**. Problems go to the Problems panel |
| CopySpriteBgFont, CopySound, GameObjectCopy | Right-click > **Copy to Other Data File...** |

## Projects and exports

- **UTMT project folders** convert into a G3MStudio project with **Project > Open Project...**. See [Guide: import from UTMT](../projects/guide-utmt-import.md) for the steps and [Import a UTMT project](../projects/utmt-import.md) for what is carried over. Only UTMT 0.9 project files are read, and the UTMT folder is not changed.
- **UTMT export folders** (from the exporter scripts) import as they are: pick the folder in **Import Resources from a Folder...** and read the preview.
- A **G3MStudio project** is a folder of one file per resource plus a history, with an optional Git repository. It is not a UTMT project. See [Projects and Project mode](../projects/overview.md).
- To share your changes, make a `.g3mpatch` or a mod ZIP instead of handing out a changed `data.win`. See [Guide: share a mod](../projects/guide-share-mod.md).

## Importer and exporter scripts

Each row names the UTMT script and what to use instead. "Right-click" means the right-click menu of the resource in the Explorer; "type heading" means the right-click menu of a heading such as **Sprites**. Select several resources first to export them all at once.

### Exporters

| UTMT script | In G3MStudio |
|---|---|
| ExportAllSprites, ExportSpecificSprites, ExportAllTextures | Type heading > **Export All {type} to a Folder...**, or right-click > **Export Selected Resources to a Folder...**. One sprite's frames: **Sprite > Export Frames to a Folder...** |
| ExportSpritesAsGIF | **Sprite > Export as GIF...** |
| ExportAllCode, ExportSpecificCode | Right-click the code entries or scripts > **Export Selected Resources to a Folder...**, or the **Code** heading in the **Data** group > **Export All Code to a Folder...** |
| ExportAllAssembly | **Tools > Disassembly of Code Entry...**, one entry at a time |
| ExportAllSounds | **Sound > Export All Audio...** |
| ExportAllFonts | **Fonts** heading > **Export All Fonts to a Folder...** |
| ExportAllMasks | **Sprite > Export Mask...**, one sprite at a time |
| ExportAllShaders | **Shaders** heading > **Export All Shaders to a Folder...** |
| ExportAllTilesets | **Tile Sets** heading > **Export All Tile Sets to a Folder...** |
| ExportAllEmbeddedTextures, ExportAllTexturesGrouped, ExportTextureGroups | **Tools > Export Texture Page...**, one page at a time |
| ExportAllRoomsToPNG | **Room > Save Room as PNG...**, one room at a time |
| ExportAllStrings, ExportAllStringsJSON | **Tools > Strings... > Export CSV...** |

### Importers

| UTMT script | In G3MStudio |
|---|---|
| ImportGraphics, ImportGraphicsAdvanced, ApplyBasicGraphicsMod | Right-click > **Import Resources from a Folder...** and pick the folder of pictures. Frames named `spr_walk_0.png`, `spr_walk_1.png` go into sprite `spr_walk`, as UTMT exports them. A picture with a new name makes a new sprite. |
| ImportGML | **File > Transfer Resources... > Import Code from a Folder...**, or a folder import with `.gml` files |
| ImportAssembly | **File > Transfer Resources... > Import Code from Files...** with `.asm` files |
| ImportSounds, ImportSingleSound | Right-click > **Import Resources from a Folder...** for many; **Sound > Replace Audio...** for one |
| ImportMasks | **Sprite > Import Mask...** |
| ImportShaders | Right-click > **Import Resources from a Folder...** and pick the exported shader folders |
| ImportFonts, ImportGMS2FontData | **Font > Replace Font File...** draws a font again from a `.ttf`, `.otf` or `.ttc` file. A font folder from an export goes in with **Import Resources from a Folder...** |
| ImportAllTilesets | Right-click > **Import Resources from a Folder...** |
| ImportAllEmbeddedTextures | **Tools > Replace Texture Page...**, one page at a time |
| ImportAllStrings, ImportAllStringsJSON | **Tools > Strings... > Import CSV...** |
| NewTextureRepacker, ReduceEmbeddedTexturePages | **Tools > Repack Texture Pages...** |

A UTMT export folder imports as it is: pick it in **Import Resources from a Folder...**. The preview shows each resource it found and whether it is added or replaced.

## Common tasks

| I want to | Do this |
|---|---|
| Change a sprite's picture | Double click the sprite, then **Sprite > Edit Image...** to draw in G3MStudio, or **Sprite > Replace Frames from Files...** to use pictures from another program. See [Guide: draw on a sprite](../graphics/guide-edit-sprite-image.md). |
| Change some code | Double click the script or code entry, edit, press `Ctrl+S`. See [Guide: Edit a Script](../code/guide-edit-script.md). |
| Replace a sound | Select the sound, **Sound > Replace Audio...**. See [Guide: replace a sound](../audio/guide-replace-sound.md). |
| Translate the game | **Tools > Strings...**, then **Export CSV...**, translate, **Import CSV...**. See [Strings Editor](../code/strings-editor.md). |
| Move a room to another game | In the game that gets the room: **Import Resources from Another Data File...**, pick the other data file and tick the room. From the other side: right-click the room > **Copy to Other Data File...**. See [Copy to Other Data File](../projects/copy-to.md). |
| Share my changes | See [Guide: share a mod](../projects/guide-share-mod.md). |

## Moving a UMP mod

UMP is a framework for modding games with UTMT (project page: https://github.com/nhaar/ump). A UMP mod is a folder of `.gml` and `.asm` files plus a `.csx` script. The script holds a loader class that tells UMP which code entry each file belongs to, and you run that script in UTMT. The first line of each file names its type: `/// IMPORT` replaces or creates a whole code entry, `/// PATCH` changes part of an existing entry, and `/// FUNCTIONS` adds functions. G3MStudio does not read these header lines.

The way over that does not depend on UMP:

1. In UTMT, run the UMP script on the original `data.win` and save the result under another name.
2. Make a patch from the two files. In G3MStudio open the modified file and use **Mods > Create Patch...** (see [Patches](../projects/patches.md#create-patch)), or run `G3MTool patch create original.win modified.win mod.g3mpatch` (see [G3MTool patch](../../G3MTool/commands/patch.md#create)).
3. Share the `.g3mpatch` or a mod ZIP. Other mods can be [merged](../../G3MTool/commands/patch.md#merge) with it, which a changed `data.win` does not allow.

Importing the `.gml` files of a UMP mod directly with **Import Code from a Folder...** works only for files that hold a whole entry. A file with `/// PATCH` holds only the lines to change, so it is not a complete entry. I could not confirm that the UMP loader itself runs in G3MStudio, so run it in UTMT.

## Change how it looks and works

- Shortcuts: [Keyboard shortcuts and mouse gestures](../settings/shortcuts-editor.md)
- Colors, font size and theme: [Appearance settings](../settings/appearance.md) and [Colors and themes](../settings/colors-and-themes.md)
- Panels and tabs where you want them: [Docking and layouts](../interface/docking-and-layouts.md)
- Every setting: [Settings page](../settings/settings-overview.md)

## See also

- [Export and import resources](export-and-import.md)
- [Import resources](../projects/import-resources.md)
- [Menus](../interface/menus.md)
- [Command reference](../interface/command-reference.md)
