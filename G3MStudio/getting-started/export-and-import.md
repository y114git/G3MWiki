# Export and import resources

This page tells you where to find each export and import command. Each row says how to get a resource out of the data file as files you can edit, and how to bring those files back in. The details of each command are on the pages linked at the end.

## The short way

1. In the Explorer, right-click a resource (or select several) and choose **Export Selected Resources to a Folder...**. Pick an empty folder.
2. Edit the files: pictures in an image editor, `.gml` in a text editor, sounds in an audio editor.
3. Right-click any resource in the Explorer and choose **Import Resources from a Folder...**. Pick the same folder, or any folder inside it.
4. The window **Import Resources** shows what changes. Press **Import**.

Result: the changes go in as one step. **Edit > Undo** takes the whole import back.

The same commands are in **File > Transfer Resources...**. That window lists every way in and out of the data file, grouped under "Into this data file", "Out of this data file" and "Mods".

## What to pick when you import

| You have | Pick |
|---|---|
| The folder **Export Selected Resources to a Folder...** wrote | That folder. |
| One type folder of an export, such as `Rooms` or `Sprites` | That folder. |
| One resource folder, such as `Rooms/room_intro` | That folder. |
| A folder of loose pictures, sounds and `.gml` files (from UTMT, an image editor or anywhere else) | That folder. |
| A ZIP made by **Export as Package...** | **Import Resources from a Package...** |
| The `.json` of one resource, such as `Rooms/room_intro/room_intro.json` | Its folder, or pick the `.json` itself in **Import Pictures, Sounds and Code from Files...**. |
| A few single files | **Import Pictures, Sounds and Code from Files...**, or drop them on the window. |
| A data file of another game or another version | **Import Resources from Another Data File...** Pick the file, tick the resources, and the next step adds what they use. See [Import from another data file](../projects/copy-to.md#import-from-another-data-file). |

You can always pick a folder that holds more than you need. The preview lists every resource it found, and you untick the ones to leave out.

## By resource type

"Right-click" means the right-click menu of the resource in the Explorer. "Type heading" means the right-click menu of a heading such as **Sprites**.

| Resource | Export | Import |
|---|---|---|
| Any resource | Right-click > **Export Selected Resources to a Folder...** | Right-click > **Import Resources from a Folder...** |
| Every resource of one type | Type heading > **Export All {type} to a Folder...** | Type heading > **Import Resources from a Folder...** |
| Everything | **File > Transfer Resources... > Export All Resources to a Folder...** | **File > Transfer Resources... > Import Resources from a Folder...** |
| Sprite frames | **Sprite > Export Frames to a Folder...** | **Sprite > Replace Frames from Files...**, or a folder import |
| Sprite as an animation | **Sprite > Export as GIF...** | Import the GIF as a file: each GIF frame becomes a sprite frame. |
| Sprite sheet or strip | No export. | **Sprite > Import Sheet or Strip...**, or type heading > **New Sprite from Sheet or Strip...** |
| One sprite frame | No export. | **Sprite > Replace Sprite Frame...** |
| Collision mask | **Sprite > Export Mask...** | **Sprite > Import Mask...** |
| Sound | **Sound > Export Audio...**; all sounds: **Sound > Export All Audio...** | **Sound > Replace Audio...**, or a file or folder import |
| Font | Right-click > **Export Selected Resources to a Folder...** | **Font > Replace Font File...** (from `.ttf`, `.otf`, `.ttc`), type heading > **New Font from Font File...**, or a folder import |
| Code | Right-click a code entry or script > **Export Selected Resources to a Folder...** | **Import Code from a Folder...**, **Import Code from Files...**, or a `.gml` file in any import |
| Room | Right-click > **Export Selected Resources to a Folder...** | Right-click > **Import Resources from a Folder...** and pick the room folder |
| Room picture | **Room > Save Room as PNG...** | No import. |
| Room tiles | **Room > Export Tiles as CSV...** | **Room > Import Tiles from CSV...**, or **Room > Convert Image to Tile Layer...** |
| Texture page | **Tools > Export Texture Page...** | **Tools > Replace Texture Page...** |
| Strings (for a translation) | **Tools > Strings... > Export CSV...** | **Tools > Strings... > Import CSV...** |
| GameMaker asset (`.yy`) | Right-click > **Export as GameMaker Asset (.yy)...** (sprites, sounds, scripts, objects and rooms) | **Import Resources from a Folder...** and pick a GameMaker project folder, or drop the `.yy` file on the window |
| A set of resources to share | Right-click > **Export as Package...** | **Import Resources from a Package...** |
| Resources of another data file | Right-click > **Copy to Other Data File...** | Right-click or type heading > **Import Resources from Another Data File...** |
| Your changes as a mod | **File > Transfer Resources... > Export as Mod ZIP...** or **Export Mod Pack...** | See [Mods and the mod base](../projects/mods.md). |
| Raw chunk bytes | **Tools > Export Raw Chunk...** | **Tools > Replace Chunk from File...** |

The **Sprite**, **Sound**, **Font**, **Room** and **Image** menus show only while a resource of that kind is in front.

## What an export folder looks like

An export writes one folder per type, named as G3MLib names it, with one folder per resource inside:

```
export/
  Rooms/
    room_intro/
  Sprites/
    spr_player/
  GameObjects/
    obj_player/
  CodeEntries/
```

Type folders: `Sprites`, `Backgrounds`, `Tilesets`, `Sounds`, `Paths`, `Scripts`, `Shaders`, `Fonts`, `Timelines`, `GameObjects`, `Rooms`, `Extensions`, `Sequences`, `AnimationCurves`, `ParticleSystems`, `ParticleSystemEmitters`, `CodeEntries`, `GeneralInfo` and `Options`.

You can move a resource folder elsewhere and import it from there. Rename a resource only in G3MStudio (**Rename...**), not by renaming its folder: the import goes by the names inside the files.

## Questions

**I exported a room. How do I put it back?** Right-click any room, choose **Import Resources from a Folder...** and pick the room's folder (or the `Rooms` folder above it). The preview shows **Replace** when the data file has a room with that name, and **Add** when it does not.

**Can I import a room into another game?** Yes. Open the game that gets the room and choose **Import Resources from Another Data File...** Pick the other data file and tick the room. The next step adds every sprite, object and tile set the room uses. An exported room folder works too when the game already has everything the room uses.

**The import says "Cannot import".** The preview gives the reason in the same row. Common ones are frames of different sizes, or a name another type already uses.

**Version 1.0.0 says "holds no resource folders such as Sprites or GameObjects".** In 1.0.0 the import reads only the folder that holds the type folders. Pick the folder above `Rooms`, not `Rooms` itself. Version 1.1.0 and later take any of these folders, and the `.json` of one resource.

## See also

- [Import resources](../projects/import-resources.md): the preview, each part of a resource, sprites, sounds and code in detail.
- [Export packages](../projects/packages.md)
- [Export as GameMaker asset](../projects/export-gamemaker.md)
- [Coming from UTMT](coming-from-utmt.md)
- [Explorer context menus](../interface/explorer-context-menus.md)
