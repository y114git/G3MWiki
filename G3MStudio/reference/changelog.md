# Changelog

Release notes for every version are on the GitHub releases page of G3MStudio: `https://github.com/y114git/G3MStudio/releases`. This page lists what each version brings and says how to read the version.

## Find your version

**Help > About G3MStudio** shows the version. **Help > Copy Diagnostics** copies the version information for a report. The version in this documentation is 1.2.2.

## Update

**Help > Check for Updates...** offers a newer release (see [Updating](../getting-started/updating.md)). Only stable releases are offered unless **Settings > Files > Also offer pre-releases when checking for updates** is on. A lower version is never offered. G3MStudio never checks on its own.

## 1.2.2

It uses G3MLib 1.1.10, .NET 10 and Avalonia 12.2.1.

### Code and Explorer

- Addition: **Settings > Code editor > Check all code after opening a file** (off by default) checks every code entry and the links of the data file in the background and fills the Problems panel. Edits check the entries they touch again, and closing the file stops the check. See [Code checks and lint rules](../code/lint-rules.md#when-checks-run).
- Addition: The **Collapse All Types** button at the top left of the Explorer folds every type, folder and collection in one click. See [Explorer](../interface/explorer.md).
- Addition: **Go to Definition** (`F12` or `Ctrl+click`) reaches every name in code: a resource opens its tab, a function, macro, enum, global or instance variable opens the code that declares it at that line, and a built-in name opens the Function Reference. **Settings > Code editor > Go to definition with** picks Ctrl+click, a plain click or F12 only. See [Go to Definition](../code/gml-intelligence.md#go-to-definition-and-peek-definition).
- Addition: The right-click menu of a number in code lists the built-in constants (colours, `vk_` keys and the rest) and the enum members with that value. A click writes the name in place of the number. See [Replace Numbers with Asset Names](../code/asset-numbers.md#replace-in-the-open-entry).
- Addition: **Export...** in the Usages panel and in the Dead Resources window saves the list as CSV or Markdown, with the kind, name, ID and place of each row. See [Find Usages](../code/find-usages.md#export-the-list).
- Addition: **Edit > Move to Top** and **Move to Bottom**, and dragging a resource onto another of its type in the Explorer (turn it on in **Settings > Explorer**). A move changes IDs, so G3MStudio asks first and refuses while code holds a number that stands for one of those IDs. Code it cannot read is named in the question. Text typed in an open code tab is applied before the check. Undo puts the old order back. See [Move up and down](../world/resources.md#move-up-and-down).
- Improvement: **Settings > Keyboard shortcuts** opens at once: the first rows show right away and the rest follow.
- Improvement: The code toolbar is aligned, the buttons of the find box sit inside its frame, and the find box expander has a larger click target.

### Sprites and pictures

- Addition: The sprite, texture, tile set, font and image views zoom below 100%, down to 10%. See [Sprite editor](../graphics/sprite-editor.md).
- Addition: **Edit > Replace Sprite Frame...** with a picture of another size asks how to place it: stretch it into the frame's spot, keep its pixels 1:1, or give the frame the picture's own size (and grow the sprite when it needs to). **Remember my choice** and **Settings > Files** keep the answer. A picture of the frame's size or of the full sprite size is placed as before, without asking. See [Pictures of another size](../graphics/sprite-frames.md#pictures-of-another-size).
- Improvement: Pictures of another size no longer break the collision of a sprite or where the game draws it. **Sprite > Replace Frames from Files**, **Import Sheet**, **Import Resources** and **Replace Sprite Frame** ask what happens when the sprite changes size: keep the current collision box (the default, so the game collides as before) or fit the new pictures, and where the old art and the origin go (bottom center by default, so the feet of a character stay on the origin). **Resize canvas** in the image editor has the same collision choice. **Settings > Files** keeps the answers.
- Improvement: When the number of frames changes, a sprite with one collision mask per frame gets one mask per frame again. The masks it had stay.
- Bugfix: Crashes from the crash reports: search matches inside the indent of a line, closing a file while room pictures are cut, Go To previews of functions inside other entries, a cleared frame size in the sheet import, and saving after resources were copied from another data file with masks of another size.
- Bugfix: G3MStudio no longer stops answering while a save holds the file and the memory check packs idle texture pages.

### G3MLib 1.1.10

- Improvement: Patches keep sounds that live in audio group files, the order of new resources, external texture pages, room effects and the local variables of code. Merges no longer lose the audio of new sounds or empty events.

## 1.2.1

It uses G3MLib 1.1.9, .NET 10 and Avalonia 12.2.1.

### Saving and memory

- Addition: **Settings > Files > Check the data file for broken links before Save and Save As** (off by default) lists problems in the Problems panel and asks before the save goes on. See [Check and repair the data file](../code/data-check-and-repair.md).
- Improvement: An open file takes much less memory. Embedded audio waits in a temporary file until it is played or exported, code takes less room, and sprite, font, tile set and sequence tabs keep only their own frames. DELTARUNE chapter 5 uses about 355 MB after opening instead of 509 MB. See [Storage and groups](../audio/storage-and-groups.md).
- Improvement: Editing code or a property updates Find Usages and the other reference lists for the changed resources only.
- Bugfix: Closing or reopening a file waits for checks and other background work. Reopening a file that was being saved opens the saved file.
- Bugfix: The journal keeps a copy and warns when replaying it drops edits.
- Bugfix: Opening a big file no longer freezes G3MStudio for seconds while the sprite preview draws.
- Bugfix: A code tab no longer crashes its live check when the file closes during the check, for example on **Save As**.
- Bugfix: A cut-off data file (an unfinished download or copy) fails to open with the usual message and is not sent as a crash report.
- Bugfix: More edits work on a data file whose resource lists have empty slots: UI layers, texture page fitting, sprites from an area, extension functions, new sprites and code entries.

### Sounds, sprites and projects

- Addition: Sound properties show the **Data Length** of the embedded audio.
- Bugfix: Deleting a sound also deletes the embedded audio only that sound plays, and the other sounds keep playing their own audio.
- Bugfix: **Sprite > Replace Frames from Files...** splits a `_stripN` picture into frames unless it is named like the sprite being replaced, keeps a picture named like another sprite as one frame, and refuses a different number of pictures for trimmed frames.
- Bugfix: In a project, resources created or deleted from the list are written to the project files.
- Bugfix: Delta projects follow the new game file when it is overwritten.
- Bugfix: Changing a sprite's size or margins in **Properties** rebuilds the collision masks that no longer fit, so the file can still be saved.
- Bugfix: The empty-data mark of a shader's PSSL and Cg data can no longer be cleared on data that has no bytes, which made the file impossible to save.
- Bugfix: A project whose texture folder is missing a page shows why it cannot be built.
- Bugfix: Plugin choices are kept while plugins are switched off.

## 1.2.0

### Sprites and import

- Addition: **Sprite > Export Frames to a Folder...** asks for **Full sprite size** (the default) or **Trimmed to the drawn part**. See [Sprite frames](../graphics/sprite-frames.md).
- Addition: The import takes strip pictures: `hero_strip8.png` becomes sprite `hero` with 8 frames. See [Import resources](../projects/import-resources.md#sprites).
- Improvement: Pictures numbered from 1 (`walk_1.png`, `walk_2.png`) still import as separate sprites, and the preview now says to number the frames from 0.
- Bugfix: Frames a game stores trimmed import again, each at its place on the sprite's canvas. A frame that does not fit is refused with the reason.
- Bugfix: Replace Frame with a picture of the whole sprite no longer stretches or moves the frame.
- Bugfix: **Edit Image...** opens a trimmed frame on the whole sprite, so paint outside the old trimmed part stays where you put it, and a new size no longer moves the frame.
- Bugfix: Resize and Stretch of a whole sprite, Add Frame and GIF export treat trimmed frames as they are drawn in the game. Paint layers come back on undo.
- Bugfix: A sprite folder whose pictures still carry an old name imports its frames by number.
- Bugfix: A broken `.json` among loose files refuses only its own resource, and a `gml_...` file for a code entry the game does not have is refused instead of becoming a script.

### Image editor and rooms

- Addition: **Free transform** (`Shift+T`) in the image editor: drag the handles to resize the selection or the layer, drag outside the box to turn it, drag inside to move it. You see the result while dragging. See [Free transform](../graphics/image-menus.md#free-transform).
- Improvement: In the room editor the pointer shows what a drag does, a drag just outside a corner turns the selection, the angle, size or move shows next to the pointer, and `Escape` cancels a drag. See [Room canvas](../world/room-canvas.md).
- Bugfix: Moving a rotated instance in the room editor shows it where it will land.

### Settings and closing

- Addition: The close prompt has **Don't save**: it closes without the edits, and they do not come back from the journal. See [Saving](../projects/saving.md#closing-with-unsaved-changes).
- Addition: Settings terms (**Onion skin**, **Density**, **Mod base**, the code checks and more) and every color in **Colors** explain themselves when the pointer rests on them.
- Improvement: **Keyboard shortcuts** shades every other row and lights up the row under the pointer, so a name is easy to follow to its keys.

### Other fixes

- Bugfix: A folder picked with a separator at the end, or a drive root, no longer counts as "outside the copy folder".
- Bugfix: A runner path in quotes, as Windows **Copy as path** gives it, is found.
- Bugfix: Dragging in the color picker no longer stalls.
- Bugfix: Failed GIF, frame and tile exports show their own messages.
- Bugfix: Import Resources and UTMT project conversion give their reasons and notes in your language.

## 1.1.0

It uses G3MLib 1.1.8, .NET 10 and Avalonia 12.

### Import and export

- Addition: **Import Resources from Another Data File...** brings resources of a data file that is not open into the file in front, with what they use, as one undo step. See [Import from another data file](../projects/copy-to.md#import-from-another-data-file).
- Addition: **Import Resources from a Folder...** in the Explorer right-click menus, next to Export. After an export, the message says where to find it.
- Addition: The import takes the folder an export wrote, one type folder such as `Rooms`, the folder of one resource or the `.json` of one resource, with a preview of what is added, replaced or refused. See [Export and import resources](../getting-started/export-and-import.md).
- Addition: Loose pictures named `name_0.png`, `name_1.png` become the frames of sprite `name`, as UndertaleModTool exports them.
- Addition: GameMaker IDE assets (`.yy`) import into the same preview, and **Export as GameMaker Asset (.yy)...** writes sprites, sounds, scripts, objects and rooms.
- Addition: **Sprite > Replace Frames from Files...** and **Sprite > Export Frames to a Folder...**.

### Tools and mods

- Addition: **Tools > Check Data File** and **Tools > Repair Data File...**.
- Addition: Replace the audio of sounds that live in audio group files.
- Addition: **Repack Texture Pages...** shows its options and a plan first, with progress, and remembers your choices.
- Addition: **Find Dead Resources...** lists whole unused chains, and the tile palette menu finds the rooms that use a tile.
- Addition: Progress, an analysis cache and reports for mods, and xdelta and BPS patches.
- Addition: Rename works for code that cannot be decompiled and for swapping the names of two resources.
- Addition: The live code check compiles against the open game. Single checks can be turned off.
- Addition: Every decompiler setting has a name and an explanation in all seven languages.
- Addition: Changes made outside G3MStudio to a project folder are taken in without a command.
- Addition: New default keys: `Ctrl+Shift+Z` for redo, `Ctrl+PageDown` and `Ctrl+PageUp` to switch tabs, numpad keys to zoom.
- Change: Rooms use much less memory. **Count uses** counts on request until the reference index is ready. The Explorer starts with its types folded.
- Change: Mod packs compare resources by their content. Packs made by older versions are marked "not checked".
- Change: Saving the same pictures twice gives the same texture pages.

### Fixes

- Fix: macOS no longer reports the app as damaged, and its default keys no longer clash with system keys.
- Fix: Rebound undo, redo, select all, save and zoom keys work in every editor and floating window.
- Fix: GameMaker 1 strings follow the game's own version.
- Fix: Removing an event or an object no longer deletes code that something else still runs.
- Fix: Undo of a collision mask recalculation restores the mask size, and undo or redo with nothing left shows no error.
- Fix: A full disk during save is told plainly. A locked settings file is retried.
- Fix: Files with empty resource slots or nameless resources, closed folders, and files that are not data files no longer cause crashes.
- Fix: A sprite created in a data file with no texture page of its own gets a new page.

## 1.0.0

First release. It uses G3MLib 1.1.7, .NET 10 and Avalonia 12.

### Platforms and updates

- Addition: Portable zips for Windows, Linux and macOS, each for x64 and arm64: `G3MStudio-<OS>-<arch>-<version>.zip`. A zip holds the program (`G3MStudio.exe`, `G3MStudio` or `G3MStudio.app`), `LICENSE` and `THIRD-PARTY-NOTICES.txt`.
- Addition: **Help > Check for Updates...** downloads the new zip, checks its SHA-256 digest and swaps the files with a script. A failed swap restores the old version and the next start says so. The update work folder `.g3mstudio-update` is removed after every update.
- Addition: Updates check only when you choose the command. Pre-releases are offered only when **Settings > Files > Also offer pre-releases when checking for updates** is on.
- Addition: Release tags are the bare version (`1.0.0`).
- Addition: The interface is available in English, Russian, Spanish, Japanese, Korean, Simplified Chinese and Traditional Chinese.
- Addition: **Help > Interface Tour...**, **Help > Getting Started...** and an optional file association with "Open with" entries, `g3mstudio://` links and, on Windows, **Run game with G3MStudio**.

### Opening and saving

- Addition: Opens `.win`, `.unx`, `.ios` and `.droid` data files, with a second data file beside the first and **New Data File**.
- Addition: Save writes and checks a new file first, keeps 1 to 100 rotating backups (default 3) and then replaces the data file. It names the program that holds a locked file on Windows.
- Addition: An edit journal brings back unsaved edits after a crash.
- Addition: A moved or renamed data file is found again and keeps its layout, tabs and sizes.
- Addition: File, save and folder dialogs open in the folder of the last pick.
- Addition: Memory limit, undo limit and cache limit, and a low-memory mode that frees caches instead of crashing.

### Editing resources

- Addition: Property editor with undo for every resource type, and create, duplicate, delete and bulk rename for resources, with warnings before a delete that breaks references.
- Addition: Code editor with GML colors, completion, folding, go to definition, find usages, rename across code, search and replace with a preview, and a bundled GML reference.
- Addition: Room editor with layers, tiles, instances, auto-tile rules, views, creation order, CSV export and import, and PNG export.
- Addition: Sprite editor and image editor with layers, frame strip, collision masks, nine-slice guides, sheet import and GIF export.
- Addition: Sound player with waveform, cut, volume and fades for WAV, and OGG and MP3 import.
- Addition: Editors for fonts (including TrueType and OpenType replacement), paths, animation curves, sequences, particle systems, timelines, shaders, strings, texture pages, texture groups, audio groups and included files.
- Addition: Hex view, chunk export and import, disassembly, debug data and chunk offset map.
- Addition: Explorer with folders, collections, tags, saved searches and filters, tabs, a list layout for tabs and an optional Open Editors panel.
- Addition: Copy resources to another open data file.
- Addition: Nicknames for resources (set in the rename dialog), a per-file **Read only** lock for any resource and **Find Dead Resources...**.
- Addition: **Generate Sound...** and **Record Sound...**, with a level meter and spectrum in the sound player.
- Addition: **Command Palette...** (`Ctrl+Shift+P`) and an option to reopen the last file, tabs and layout at start.

### Mods, projects and scripts

- Addition: Patches, mod packs, mod ZIPs, patch merge and data file compare, with a mod base cache.
- Addition: Projects that link a data file to a folder of text files, with autosave, sync, snapshots, a Git panel and conversion of UndertaleModTool projects.
- Addition: C# scripts (`.csx`) from **Tools > Run Script...**, **Tools > Run Recent Script** (the last 10, **Clear Items** empties the list) and **Tools > Run C# Command...**.
- Addition: C# plugins with commands, panels, editors, code hints, code actions and options. Plugins install from a ZIP, a folder or a GitHub address.

### Running the game

- Addition: **Run Game** with live output, restart, stop, run profiles, run links for folders outside the game folder and a GameMaker runtime picker.
- Addition: Windows games run on Linux and macOS through Wine, Proton, umu, PortProton or your own command.

### Settings and reports

- Addition: Theme colors, sizes, fonts, density, accent color and theme import and export. Every command has a rebindable shortcut, including mouse buttons.
- Addition: Optional anonymous crash reports and usage statistics. A local crash log and hang report are always written.
- Addition: **Help > Open Logs Folder**, **Help > Copy Diagnostics**, **Help > Report a Problem...** and **Help > Send Feedback...**.
