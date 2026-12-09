# Import resources

G3MStudio reads resources back from files: an exported folder, a package ZIP, or loose pictures, sounds and GML files (from UTMT, an image editor or anywhere else). Every import works the same way:

1. G3MStudio reads what the files hold. Nothing changes yet.
2. A preview shows each resource, what it gets and whether it is added or replaced.
3. Everything you accept goes in as **one undoable step**. **Edit > Undo** takes the whole import back.

Unsaved edits do not block an import, and an import does not clear the undo history.

## Where to start

| Command | What it reads | Preview |
|---|---|---|
| **File > Transfer Resources... > Import Resources from a Folder...** (`file.import`) | An exported folder, one type folder of it (such as `Sprites`), one item folder (such as `Sprites/spr_player`), or a folder of loose files. | Always |
| **File > Transfer Resources... > Import Resources from Another Data File...** (`file.importFromData`) | Resources you tick in a data file that is not open, with what they use. See [Import from another data file](copy-to.md#import-from-another-data-file). | Always |
| **File > Transfer Resources... > Import Resources from a Package...** (`file.importPackage`) | A ZIP made by **Export as Package...** (see [Export packages](packages.md)). | Always |
| **File > Transfer Resources... > Import Pictures, Sounds and Code from Files...** (`file.importFiles`) | The picture, sound, GML, ASM and font files you pick. A font file makes a new font or redraws the font with its name. The `.json` of a resource inside an export folder imports that resource. | When something would be replaced, cannot be imported or is not used |
| **File > Transfer Resources... > Import Resources from a Folder...** with GameMaker assets | A single `.yy` file, or a GameMaker project folder with `sprites`, `sounds`, `scripts`, `objects` and `rooms` folders. See [GameMaker assets (.yy)](#gamemaker-assets-yy). | Always |
| Right-click a resource or a type heading in the Explorer > **Import Resources from a Folder...** | Same as the first row. | Always |
| Drop files or folders on the window | Same as the two rows above: dropped folders get the preview. | Same |
| **Sprite > Replace Frames from Files...** (`edit.replaceFramesFromFiles`) | Pictures for the sprite in front. | None, it replaces that sprite's frames |

All of them are also in **File > Transfer Resources...** under "Into this data file".

## Each part means only itself

A resource can come with several parts. The import changes only the parts whose files are there:

| Files | What changes |
|---|---|
| `name.json` alone, for a sprite | Only the sprite's settings (origin, margins, bounding box, playback speed and the rest). The frames stay. |
| `name.json` that matches what the resource has | Nothing. The row counts as unchanged and no undo step is made. |
| `name.png`, or `name_0.png`, `name_1.png`... alone | Only the frames. The settings stay. |
| Pictures and `name.json` | Both. |
| `name.json` alone, for a sound | Only the sound's settings (such as volume and pitch). The audio stays. |
| `name.wav`, `name.ogg` or `name.mp3` alone | Only the audio. Volume and the other settings stay. |
| Audio and `name.json` | Both. |
| `name.gml` or `name.asm` | Only that code. |
| An item folder of another type (objects, rooms, paths, timelines, fonts, shaders, tile sets, sequences, animation curves, particle systems) | The whole resource, from its folder. |

In the preview, the checkboxes **Settings and data (.json)**, **Sprite frames (pictures)**, **Sound audio** and **Code (.gml, .asm)** leave a whole kind out. Example: an exported folder holds sprites with pictures and JSON, and you only want the new pictures. Untick **Settings and data** and the settings in the data file stay as they are.

### Sprites

- Frames are ordered by the number at the end of the file name: `spr_walk_0.png`, `spr_walk_1.png`, `spr_walk_10.png`. UTMT names its exported frames this way, so a UTMT export imports as it is.
- A picture whose full name is an existing sprite (such as `spr_hp_2.png` for a sprite named `spr_hp_2`) is that sprite, not frame 2 of `spr_hp`.
- Numbered pictures are frames only when the numbers start at 0. A lone `spr_hp_2.png`, or `walk_1.png` and `walk_2.png` without a `walk_0.png`, keep their whole names as separate sprites. For a group like `walk_1.png`, `walk_2.png` the preview says to number the frames from 0.
- A picture named with `_stripN` holds N frames side by side: `hero_strip8.png` becomes sprite `hero` with 8 frames. Its width must split into N equal frames, or the row is refused.
- In the folder of one sprite (`Sprites/spr_new`), pictures that still carry another name (`spr_old_0.png`, `spr_old_1.png`, after the folder was renamed or copied) are taken as its frames in the order of the number at the end.
- Frames of different sizes are placed on the sprite's canvas. An export of resources writes each frame trimmed to its drawn part, and the sprite's `.json` keeps where each one goes (`textureFrames`), so the import puts them back in place. Without the `.json`, pictures that each have the size of a frame of the existing sprite go to that frame's place. Otherwise the row is refused; export the frames with **Full sprite size** to avoid it.
- A GIF gives one frame per GIF frame, at the full size of the GIF. It cannot be mixed with other pictures of the same sprite.
- New frames of another size also set the sprite's size. G3MStudio then asks what happens to the collision and the origin: keep the current collision box (the default, so the game collides as before) or fit the new pictures, and where the old art goes (bottom center by default, so the feet of a character stay on the origin). One answer counts for every sprite of the import, and **Remember my choice** or **Settings > Files** keep it (see [Pictures of another size](../graphics/sprite-frames.md#pictures-of-another-size)). The box, the origin and the masks follow that answer, so the origin and the masks in the JSON are used only when the frames stay as they are. Size settings in a JSON written for another size are left out. When the number of frames changes, a sprite with one mask per frame gets one mask per frame again.
- Frames that are pixel for pixel the same as the sprite's frames are left alone, and the row counts as unchanged.
- In a folder of loose files, its subfolders are read too: pick `frames` and `frames/spr_walk/spr_walk_0.png` is found.
- A loose `.json` that is not valid JSON refuses only the resource it belongs to. The other rows still import.

### Sounds

- MP3 becomes OGG, and a WAV deeper than 16 bit becomes 16 bit, as GameMaker stores them. The sound takes on the kind of the file you import (WAV or OGG).
- Audio that is byte for byte the audio the sound holds is left alone.
- A sound whose audio lives outside the data file (in an audio group file or streamed from disk) cannot get new audio here. Its settings still import, and the preview says why the audio was left out.
- A sound JSON never carries the audio slot, group or file name of the file it came from, so settings from another game cannot point at the wrong audio.

### Code

- A `.gml` or `.asm` file fills the code entry with its name (`gml_Object_obj_player_Create_0.gml`), or the script with its name (`scr_move.gml` fills `gml_Script_scr_move`).
- For a GameMaker 2.3 or later game, `scr_move.gml` also finds `gml_GlobalScript_scr_move`.
- Any other `.gml` file becomes a new script with its name. A name that starts with `gml_` is a code entry name, so a file like `gml_Object_obj_x_Step_0.gml` for an entry the game does not have is refused instead. An `.asm` file needs an existing entry.
- A `.gml` file that holds the code the entry already has is left alone and counts as unchanged.
- A child entry that shares the code of its parent is refused; import the parent entry instead.
- The code of a new object or room comes with it, even when **Code** is not ticked.
- **Import Code from a Folder...** and **Import Code from Files...** stay for code only (see [Code](../code/README.md)).

## The preview

The window "Import Resources" lists every resource that was found, with its type, its parts (such as "2 frames 32x32, settings") and an action:

| Action | Meaning |
|---|---|
| **Add** | The data file has no resource with this name. |
| **Replace** | The data file has it. Only the parts in brackets change. |
| **Add as copy** | Added under a free name: `name_copy`, then `name_copy2`. Sprites and sounds only. |
| **Skip** | Left out. |
| **Cannot import** | Shown with the reason, such as frames of mixed sizes or a name another type uses. |

Two new resources of different types cannot share a name (all resource names share one list), so only the first one found is imported and the other row says so. A new sprite or sound is skipped when its pictures or audio are not ticked, since it cannot be made without them.

A room that replaces one with the same name keeps its instance ids when they do not clash. When they clash with another room of the data file (a room from another game), it gets new ids above the ones in use, like an added room.

**When the data file has the name:** sets every row whose name exists at once (Replace, Skip, or Add as a copy). Each row can still be changed.

Below the list, a line counts what will be replaced, added and skipped, and a second line lists the files and folders that are not used, with the reason (such as `notes.txt: not a picture, sound, GML or JSON file`).

Hover any control for a short explanation. The hint line in the window follows **Settings > Appearance > Explanatory text** (see [Appearance](../settings/appearance.md)).

## After the import

The message reads "Imported {count} resources; {unchanged} already matched and stayed as they were. Edit > Undo takes the import back." One imported resource opens in a tab. Several are selected in the Explorer.

If the files hold nothing new: "Nothing changed: the files hold what the data file already has."

If a file cannot be read while the import is built (a broken picture, audio that is not WAV, OGG or MP3), nothing changes and the message names the resource.

When the resources from folders add up to more than 256 MB, you are asked first, as with a large copy.

## Export, edit, import back

1. Select resources and choose **File > Transfer Resources... > Export Selected Resources to a Folder...**, or use **Sprite > Export Frames to a Folder...** for the sprite in front (it asks for **Full sprite size** or **Trimmed to the drawn part**). Frames are written as `name_0.png`, `name_1.png`. If files with these names exist in the folder, you are asked before they are replaced.
2. Edit the pictures, audio or JSON in any tool. Keep the file names.
3. Choose **File > Transfer Resources... > Import Resources from a Folder...** and pick the same folder, or only the subfolder you changed.
4. Check the preview and choose **Import**.

## GameMaker assets (.yy)

The same import reads assets of the GameMaker IDE (LTS 2022 and LTS 2026 files): pick or drop one `.yy` file, or a project folder. Sprites, sounds, scripts, objects and rooms show in the same preview and go in as the same single undo step.

| Asset | What comes in |
|---|---|
| Sprite | The frame pictures next to the `.yy`, and the bounding box, its mode and the origin. |
| Sound | The audio file next to the `.yy`. A sound in another audio group is refused. |
| Script | The `.gml` next to the `.yy`. |
| Object | Its settings and one GML file per event. The sprite it uses must be in the data file. |
| Room | Size, views, instance, background and tile layers, and creation code. Objects, sprites and tile sets it names must be in the data file. |

Other asset kinds in a project folder (fonts, paths, shaders and so on) are listed in the preview as not imported. Nothing is skipped silently: a room layer of a kind that cannot be read shows as a note on its row in the preview, and after the import a warning lists the layers that were left out.

Objects and rooms need the sprites, objects and tile sets they name to be in the data file already, so import those first. Export the other way with [Export as GameMaker asset](export-gamemaker.md).

## What is not imported

- The `Extensions`, `GeneralInfo` and `Options` folders of an export. The preview lists them as not used. Change these settings in their own editors.
- Other files (text, archives, project files). The preview lists them as not used. To turn a text file into a script, rename it to `.gml`.

## Limits

- Undo restores every added and replaced resource. Particle emitters that an imported particle system replaced are not put back by Undo; **File > Revert to Saved...** brings them back.
- Very large sprites or sounds use memory for undo. The oldest undo steps are dropped past the **Undo memory limit** (see [History](history.md)).

## See also

- [Export packages](packages.md)
- [Copy to Other Data File](copy-to.md)
- [Sprite frames](../graphics/sprite-frames.md)
- [Audio formats](../audio/formats-import-export.md)
- [Guide: import from UTMT](guide-utmt-import.md)
