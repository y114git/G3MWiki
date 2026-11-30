# Coming from UTMT

This page is for you if you used UndertaleModTool (UTMT). It shows where the things you know are in G3MStudio, what the names mean here, and which command replaces each importer and exporter script.

## The big differences

- **No script needed for import and export.** In UTMT you ran **Scripts > Resource Exporters > ExportAllSprites.csx** or **Scripts > Resource Importers > ImportGraphics.csx**. In G3MStudio these are commands in the menus and in the right-click menu of the Explorer. Most of them work on what you selected, and every import shows a preview first.
- **Undo works for everything.** An import, a rename or a delete is one step that **Edit > Undo** (`Ctrl+Z`) takes back. Unsaved edits also survive a crash (see [History, journal and crash recovery](../projects/history.md)).
- **Save checks the file first.** G3MStudio writes the new data file, reads it back to check it, and only then replaces the old one. It keeps backups (see [Saving and backups](../projects/saving.md)).
- **Your old scripts still run.** **Tools > Run Script...** runs `.csx` scripts. Scripts written for UTMT are translated before they run, so most work as they are. You can also drop a `.csx` file on the window.
- **UTMT projects convert.** **Project > Open Project...** reads a UTMT project folder. See [Guide: import from UTMT](../projects/guide-utmt-import.md).

## Where things are

| In UTMT | In G3MStudio |
|---|---|
| The resource tree on the left | The **Explorer** panel. Type in the filter box at its top to find anything by name. See [Explorer](../interface/explorer.md). |
| Double click an item to edit it | The same: it opens in a tab. The properties are in the list under the editor and in the **Inspector** panel. |
| **File > Open**, **File > Save** | The same. |
| **Scripts** menu | **Tools > Run Script...** and **Tools > Run Recent Script**. Put your scripts in the `Scripts` folder of the data folder to pick them from a list (see [Data folder](user-data.md)). |
| Search in code | **Edit > Find in Code...** (`Ctrl+Shift+F`) |
| Right-click > **Find all references** | Right-click > **Find Usages** |
| Code in the GML or ASM tab | The code editor. **Switch to assembly** in its button bar shows the bytecode. See [Code Editor](../code/code-editor.md). |
| Run the game | **Run > Run Game** (`F5`). See [Run the game](../projects/run-game.md). |
| Anything else | **View > Command Palette...** (`Ctrl+Shift+P`) lists every command by name, with its shortcut. |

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
