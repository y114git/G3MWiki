# Image menus

The image editor options bar has four drop-down menus, and the main menu bar has an **Image** menu with the same commands in groups. This page lists every command with its parameters.

Dialogs that ask for numbers have **OK** and **Cancel**. Commands work on the selection when there is one, otherwise on the whole picture. A locked or hidden layer refuses them.

## Selection

| Command | Meaning |
|---|---|
| **Select all** | Selects the whole picture. |
| **Select none** | Clears the selection. |
| **Invert selection** | Selects what is not selected. |
| **Expand or shrink selection...** | **Pixels**, default 1, range -64 to 64. A negative value shrinks. |
| **Copy**, **Cut**, **Paste** | See [Image editor](image-editor.md). |
| **Clear** | Makes the selected pixels transparent. |
| **Fill selection** | Fills the selection with the primary colour. |
| **Stroke selection...** | Outlines the selection with the primary colour. **Pixels** 1 to 64, default 1. |

## Transform

| Command | Parameters |
|---|---|
| **Flip horizontally**, **Flip vertically** | None. |
| **Rotate 90 degrees clockwise**, **Rotate 90 degrees anticlockwise** | None. |
| **Rotate by angle...** | **Angle** -360 to 360, default 45. |
| **Free transform** (`Shift+T`) | None. A box with handles appears around the selection, or around the whole layer when nothing is selected (see below). |
| **Resize image...** | The [Resize dialog](resize-and-fit.md). The plain form has **Width** and **Height**, 1 to 4096. |
| **Skew...** | **Angle** -80 to 80, default 20. A skew that would make the picture wider than 4096 pixels is refused with `The skew would make the picture wider than 4096 pixels.` |

### Free transform

**Free transform** puts a box with eight handles around the selected pixels. Without a selection it takes the whole layer, and the canvas keeps its size.

| Action | Result |
|---|---|
| Drag a corner or side handle | Resizes. `Shift` keeps the ratio, `Alt` resizes about the centre. The far side stays put. |
| Drag outside the box | Turns it about its centre in whole degrees. `Shift` turns in steps of 15 degrees. |
| Drag inside the box, or press the arrow keys | Moves it. Arrows move by 1 pixel, `Shift` by 8. |
| `Enter`, a double click inside, `Shift+T` again, or another tool | Applies it as one undoable edit. |
| `Escape` | Puts the pixels back as they were. |

The picture shows the real result while you drag, and the size and angle show next to the pointer. The pointer shape shows what a drag does at that spot. With **Smooth** on, a new size blends the pixels; otherwise they keep hard edges. Another image command (a flip, a fill) applies the box first, so it becomes its own step.

## Adjust

| Command | Parameters |
|---|---|
| **Hue, saturation, brightness, contrast...** | **Hue** -180 to 180, **Saturation**, **Brightness**, **Contrast** each -100 to 100, all default 0. |
| **Invert colours** | None. |
| **Posterize...** | **Levels** 2 to 256, default 4. |
| **Greyscale...** | **Amount** 0 to 100 percent, default 100. |
| **Dither...** | **Levels** 2 to 16, default 4. |
| **Outline with primary colour** | Draws an outline around the opaque pixels in the primary colour. |
| **Blur...** | **Radius** 1 to 8, default 1. |

## Canvas

| Command | Meaning |
|---|---|
| **Resize canvas...** | The [Resize dialog](resize-and-fit.md). The plain form has **Width**, **Height**, **Anchor X (0 to 2)** and **Anchor Y (0 to 2)**. |
| **Crop to selection** | Makes the canvas the selection bounds. |
| **Trim to content** | Cuts away transparent borders. |

## Which menu is marked

The menu whose command ran last shows that item checked. The **Selection** menu is also marked while a selection tool is in use. Choosing a tool clears the mark.

## Main menu

The **Image** menu appears while an image tab is in front. It groups the commands in submenus **Tools**, **Selection**, **Transform**, **Adjust**, **Canvas**, **Brush and colour**, **View**, **Frames** and **Layers**. Its entries are the commands in [Image tools](image-tools.md), plus **Discard Image Edits** and **Go to Original Resource**.

## See also

- [Image editor](image-editor.md)
- [Image tools](image-tools.md)
- [Resize and fit](resize-and-fit.md)
