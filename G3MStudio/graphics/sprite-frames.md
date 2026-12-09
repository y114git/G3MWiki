# Sprite frames and import

A sprite is a list of frames. This page covers the frame strip, playback, the frame buttons and keys, importing a sheet, strip or GIF, replacing a frame, exporting a GIF and importing or exporting collision masks.

Pictures that you import are placed on the texture pages for you when you save the data file. To see or move the page item of a frame, open it under **Texture Page Items**.

## The frame strip

The strip appears when the sprite has more than one frame. Each frame is cut out of its texture page and shown in order (up to 56 pixels on its longest side). The frame in view has an outline. Selected frames are tinted. Pictures arrive as the pages are decoded, so a large sprite opens without freezing the window.

| Action | Result |
|---|---|
| Click a frame | Selects it and shows it on the canvas. |
| `Ctrl` + click | Adds or removes the frame in the selection. |
| `Shift` + click | Selects every frame from the first click to this one. |
| Drag a frame | Moves the selected frames to the drop mark (the line between frames). They keep their order. One undoable step. |

Keys (the strip needs the focus; click it first). `Ctrl` is `Cmd` on macOS.

| Key | Action |
|---|---|
| Left, Right | Previous or next frame. |
| `Space` | Play or pause. |
| `Delete` | Delete the selected frames. |
| `Ctrl+A` | Select every frame. |
| `Ctrl+D` | Duplicate the selected frames. |

A text next to the playback controls shows `Frame {n} / {count}`.

## Playback

Nothing plays on its own. The controls above the strip:

| Control | Meaning |
|---|---|
| **Play** / **Pause** | Starts or stops playback in the editor. |
| **Loop** | On by default. Off: playback stops on the last frame. |
| **Speed** | The sprite's playback speed, 0.1 to 1000, with the unit beside it: `frames per second` or `frames per game frame`. Changing it edits the sprite (one undo step). |
| **Onion skin** | Draws the neighbouring frames faintly behind the current one on the canvas. The image editor option sets how many (see [Image settings](image-settings.md)). |
| **Lock origin** | See [Sprite editor](sprite-editor.md). |

The editor timer runs at the speed of the sprite. A speed in frames per game frame counts as 30 game frames per second. A speed below 1 plays as 1. The interval is kept between 0.25 and 240 frames per second.

## Frame buttons

All frame edits are single undoable steps.

| Button | What it does |
|---|---|
| **Add** | Adds an empty frame (the sprite's size, fully transparent) after the last selected frame and selects it. |
| **Duplicate** | Puts a copy of every selected frame after it. |
| **Delete** | Deletes every selected frame. |
| **Import...** | Opens a file picker for a sheet, strip or GIF and then the Import dialog. |
| **Edit Image...** | Opens the [image editor](image-editor.md) on the selected frame. |
| **Resize Image/Canvas...** | Opens the [Resize dialog](resize-and-fit.md). |

Deleting the last frame is a warned refusal: `Delete the last frame of {name}?` The warning says a sprite without frames draws nothing and the game can fail where it uses the sprite. You may overrule it. Undo puts the frame back.

## Import a sheet, strip or GIF

Use **Import...** (frame strip) or **Import Sheet or Strip...** in the **Sprite** menu to add frames to the open sprite. Use **New Sprite from Sheet or Strip...** (File menu import entries, and the menu of the Sprites group in the Explorer) to make a new sprite instead.

1. Pick a file (`Choose a sheet, strip or GIF`). PNG, BMP, GIF, JPEG and WebP are read. Other formats give `The picture format is not supported. Use PNG, BMP, GIF, JPEG or WebP.` A picture over 8192 pixels on a side is refused.
2. In **Import sheet or strip**, choose **Cut by frame count** or **Cut by frame size** and set the fields. A summary shows the result: `{count} frames of {width} by {height} pixels.` For a GIF it reads `Animated GIF: {count} frames of {width} by {height} pixels.`
3. Choose **Replace the current frames and take the new size** if the frames differ in size from the sprite or if you want to drop the old frames.
4. Press **OK**.

| Field | Meaning |
|---|---|
| **Columns**, **Rows** | Frames across and down (by count). 1 to 256. |
| **Frame width**, **Frame height** | Size of one frame (by size). 1 to 8192. |
| **Offset X**, **Offset Y** | Distance of the first frame from the top left. 0 to 8192. |
| **Gap X**, **Gap Y** | Space between frames. 0 to 8192. |
| **Frames (0 = all)** | Stop after this many frames. 0 to 1024. |

Frames are cut row by row from the top left. A cell that does not lie fully inside the sheet is left out. A file named `name_strip8.png` starts as 8 frames in one row, cut by count. Without a strip name the dialog uses the choice you made last (by count at first). An animated GIF is not cut: it brings its own frames, each drawn over the previous one as a viewer does. At most 1024 frames are read from a GIF. A GIF larger than 8192 pixels or with more frames is refused.

Without **Replace**, the frames must have the size of the sprite: `The sprite is {width} by {height}. Tick Replace to take the new size.` With **Replace**, the sprite takes the frame size. When that is another size than the sprite has, G3MStudio asks what happens to the collision and the origin (see [Pictures of another size](#pictures-of-another-size)). The result is one undoable step. A new sprite opens in its own tab. Messages: `Imported {count} frames into sprite {sprite}.` or `{name} is not a picture that can be read: {reason}`.

## Replace a frame

**Replace Sprite Frame...** in the Sprite menu replaces the picture of the selected frame. It asks for a picture (`Picture for the frame`). The result is one undoable step and the message `Frame {frame} of {sprite} replaced.`. A file that cannot be read is refused before it reaches the history. A picture of the frame's stored size (as **Export Frames to a Folder...** writes it with **Trimmed**) stays at the frame's place. A picture of the full sprite size becomes the whole frame from the top left corner. A picture of any other size asks how to place it (see [Pictures of another size](#pictures-of-another-size)).

## Replace all frames from files

**Replace Frames from Files...** in the Sprite menu replaces every frame of the sprite in front with the pictures you pick (`Pick the pictures for the frames`). They are ordered by the number at the end of each file name, so `walk2.png` comes before `walk10.png`. Pictures exported at full size are taken as they are. Trimmed pictures go back to their place when each one has the size of the frame it replaces, or when the sprite's `.json` from an export is next to them. Pictures of different sizes with neither are refused. A new size also sets the sprite's size, and G3MStudio asks what happens to the collision and the origin (see [Pictures of another size](#pictures-of-another-size)). The other settings of the sprite stay. When the number of frames changes, a sprite with one collision mask per frame gets one mask per frame again: the masks it had stay and the new frames get masks read from their pictures. It is one undoable step: `Replaced the frames of {sprite} with {count} pictures. Undo takes it back.` If the pictures equal the current frames, nothing changes.

## Pictures of another size

Two windows ask what to do when a new picture does not fit the sprite. Both have **Remember my choice (change it in Settings > Files)**. A saved choice makes the window stay closed (see [Files settings](../settings/files.md)).

**Replace Sprite Frame...** with a picture that has neither the size of the frame nor the full size of the sprite opens **Picture size differs**: `The picture is {pw} x {ph} pixels and the frame is {fw} x {fh}. What should happen?`

- **Stretch the picture to fit the frame's current spot.**
- **Keep the picture's pixels 1:1 in the current spot (the top left corner; what does not fit is cut off, the rest is transparent).**
- **Give the frame a spot of the picture's own size (no other picture moves).** With a picture larger than the sprite this choice also shows **Also make the sprite {w} x {h} pixels so the picture fits**. Other frames then move by the placement below, as in a canvas change.

**Replace PNG** on a font, a tile set or a texture item asks the first two choices when the picture has another size than the one it replaces.

When new pictures give a sprite another size, a second window asks what happens to its collision and origin: `The new pictures of {sprite} are {pw} x {ph} pixels and the sprite is {sw} x {sh}. What should happen to its collision and origin?` It opens for **Replace Frames from Files...**, **Import Sheet or Strip...** with **Replace** ticked, **Import Resources**, and for the own size choice above when the sprite grows. When an import changes several sprites, one answer counts for all of them (`The answer is for {count} more sprites of another size too.`).

| Row | Choices | What it does |
|---|---|---|
| **Collision** | **Keep the current collision box** (default), **Fit the new pictures** | Keep: the collision box, its mode and the mask stay where they are on the art, so the game collides as before. A box in **Full image** mode still covers the whole new picture. Fit: the box takes the whole new picture and the mask is read from the new pixels. |
| **Placement** | **Bottom center (the feet stay on the origin)** (default), **Center**, **Top left (the origin keeps its numbers)** | The old picture and the new one line up at this point, and the origin moves with the art, so the sprite stays where the game draws it. |

A sprite whose origin is locked in an open sprite tab keeps its origin numbers (see [Lock origin](sprite-editor.md#lock-origin)). The same collision choice applies to **Resize canvas** (see [Resize and fit](resize-and-fit.md)).

A picture that has the size of the frame, or the full size of the sprite, is placed without a question.

## Export frames to a folder

**Export Frames to a Folder...** first asks for the size of each picture:

- **Full sprite size** (the default): every picture has the sprite's size, with the frame at its place. Frames line up in any editor, and Import puts them back as they are.
- **Trimmed to the drawn part**: smaller files. Each picture holds only the stored part of its frame. Replace Frames from Files still puts them back in place.

Then it writes each frame as `name_0.png`, `name_1.png` into a folder you pick (`Folder for the frames`). If files with these names exist there, you are asked before they are replaced. Frames are written page by page, so exporting a sprite with many frames does not decode the same texture page again for each frame. Edit them and bring them back with **Replace Frames from Files...** or **File > Transfer Resources... > Import Resources from a Folder...** (see [Import resources](../projects/import-resources.md)).

## Export as GIF

**Export as GIF...** saves every frame as an animated GIF (`Save the sprite as a GIF`). Each GIF frame has the sprite's size, with trimmed frames at their place. Transparent pixels are kept. The frame delay comes from the playback speed in hundredths of a second, never below 2. The GIF loops forever. The message is `Sprite {sprite} was saved as an animated GIF to {path}.`

## Collision mask pictures

**Export Mask...** saves the mask of the selected frame as a black and white PNG, white for solid (`Save the mask as`). A sprite with one shared mask uses the last mask for any frame. **Import Mask...** reads a picture back (`Choose a mask picture`). The picture must have exactly the size of the mask: `The mask picture must be {w} x {h}, not {w} x {h}.` A pixel is solid when it is opaque and lighter than mid grey. A sprite with no mask says `This sprite has no collision mask.` Messages: `Mask {index} of {sprite} was imported.` and `Mask {index} of {sprite} was saved to {path}.` The index counts from 0.

## Preview player

The object editor shows a small player for a sprite with the buttons **Play** or **Pause**, **Stop**, **Loop** and a speed list (`0.5x`, `1x`, `2x`). It draws each frame at its place in the sprite's bounding box. With one frame it is disabled. The state is not saved.

Before you press **Play** it shows the still picture of the sprite, which is the first frame with a visible pixel by default. **Stop** returns to that picture. The same still picture is used for Explorer rows, hover cards, Go To, search results and pickers. The room editor, the sprite editor canvas and the exports always use the real frames. Change the rule in **Settings** > **Explorer** > **Sprite previews start at** (**First visible frame** or **First frame**). See [Explorer settings](../settings/explorer-settings.md).

## Frames from an area of a texture page

A frame does not have to come from a file. If your sprites are drawn on a sheet that is already in the game, open that page under **Embedded Textures**, hold `Shift` and drag over the picture, then press **New sprite from area** or **Add area to sprite...**. The frame points at the area you picked: no new page is made and no pixels are copied. See [Textures and texture pages](textures.md).

## Limits

| Limit | Value |
|---|---|
| Picture side | 8192 pixels |
| Frames from a sheet or GIF | 1024 |
| Frames of one import | 64 MiB of PNG in total |
| Collision box edges | 0 to 65535 |

## Troubleshooting

| Message | Cause and fix |
|---|---|
| `The frames differ in size.` | A set of frames with different sizes cannot be imported together. |
| `The frames of {sprite} differ in size (...) and nothing records where each one goes.` | Export the frames again with **Full sprite size**, or keep the sprite's `.json` from the export next to them. |
| `Frame {n} of {sprite} is ... and does not fit the ... sprite its .json records.` | A picture grew past the sprite's size. Make it smaller, or remove `textureFrames` from the `.json`. |
| `There are no frames to import.` | The cut produced no frames. Check the offset, size and gaps. |
| After a replace the character walks through walls, or stops at the wrong place | The collision was fitted to the new, bigger picture. **Undo**, repeat the replace and choose **Keep the current collision box** in the second window (or set it in **Settings > Files**). See [Troubleshooting](../reference/troubleshooting.md#sprites). |
| `The frames are {n} MB as PNG; the limit is {n} MB. Import fewer or smaller frames.` | The frames of one import hold more than 64 MiB as PNG. |
| `The picture is larger than 8192 pixels on a side.` | Reduce the picture first. |

## See also

- [Guide: import a sprite strip](guide-import-sprite-strip.md)
- [Sprite editor](sprite-editor.md)
- [Image editor](image-editor.md)
- [Textures and texture pages](textures.md)
- [Image import and export formats](image-formats.md)
