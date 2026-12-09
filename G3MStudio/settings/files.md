# Files and startup settings

![The Files page of Settings with backups, startup mode and lost file options](../images/settings-files.png)

The **Files** category covers backups, the check before saving, what happens when a replacement picture has another size, closing with unsaved changes, the window position, pre-releases in the update check, what happens at start, how G3MStudio finds a data file that moved, the file type association and the projects folder.

## Controls

| Label | Control | Default | Allowed values | Saved as |
| --- | --- | --- | --- | --- |
| **Backups of the data file (1 to 100)** | Number | 3 | 1 to 100 | `backupCount` |
| **Check the data file for broken links before Save and Save As** | Checkbox | Off | On, off | `checkBeforeSave`. On: before the data file is written, G3MStudio runs the same check as **Tools** > **Check Data File** and lists the problems in the Problems panel. If it finds any, it asks before saving. A project save that does not write the data file skips the check. See [Check and repair the data file](../code/data-check-and-repair.md). |
| **When a picture is not the size of the frame it replaces** | List | **Ask me** | **Ask me**, **Stretch it to the frame**, **Keep its pixels 1:1**, **Use the picture's own size** | `replaceSize`: `Ask`, `Stretch`, `Keep`, `OwnSize`. The answer of the **Picture size differs** window when **Remember my choice** is ticked. With a saved choice the window does not open. A saved own size does not apply to a texture picture (it has no frame of its own), so **Replace PNG** still asks. See [Pictures of another size](../graphics/sprite-frames.md#pictures-of-another-size). |
| **When new pictures change the size of a sprite, its collision** | List | **Ask me** | **Ask me**, **Keep the current collision box**, **Fit the new pictures** | `sizeCollision`: `Ask`, `Keep`, `Fit`. **Ask me** asks in the window. Where no window asks (a drag of the canvas handles), it keeps the box. The **Keep the current collision box** box of the Resize canvas dialog starts ticked unless this row is **Fit the new pictures**. |
| **Where the old art and the origin go on the new size** | List | **Bottom center (the feet stay on the origin)** | **Bottom center (the feet stay on the origin)**, **Center**, **Top left (the origin keeps its numbers)** | `sizeAnchor`: `BottomCenter`, `Center`, `TopLeft`. |
| **Ask before closing with unsaved changes** | Checkbox | On | On, off | `askOnClose`. Off: closing keeps the changes in the journal without asking. |
| **Open the window where it was closed** | Checkbox | On | On, off | `rememberWindow`. A window mostly off screen is not restored. |
| **Also offer pre-releases when checking for updates** | Checkbox | Off | On, off | `updatePrereleases`. Off: **Help** > **Check for Updates...** offers stable releases only. A version lower than the running one is never offered. See [Update settings and channels](updates.md). |
| **When G3MStudio starts** | List | **Reopen the last file, tabs and layout** | **Reopen the last file, tabs and layout**, **Show Home**, **Ask me** | `startup`: `Restore`, `Home`, `Ask`. A restore that fails goes to Home. |
| **Look for a lost data file by its hash in nearby folders and the folders of recent files** | Checkbox | On | On, off | `lostFileSearch` |
| **Use the found file without asking when exactly one has the same hash** | Checkbox | On | On, off | `lostFileAutoUse` |
| **When a data file differs from the one remembered** | List | **Ask me** | **Ask me**, **Open it and keep the saved layout**, **Open it with a fresh layout**, **Do not open it** | `hashMismatch`: `Ask`, `KeepLayout`, `FreshLayout`, `Refuse` |
| **Remove the old entry from Recent when a replacement file is chosen** | Checkbox | On | On, off | `lostFileForgetOld` |
| **Open data files (.win, .unx, ...) with G3MStudio** | Button | | | Registers the file types. |
| **Stop opening data files with G3MStudio** | Button | | | Removes the registration. |
| **Projects folder** | Text and **Browse...** | the remembered folder | Any folder | Where new projects are created. Stored with the project list, not in `settings.json`. |

## Backups

Each backup is a full copy of the data file. The tip warns: 100 backups of a 500 MB file take 50 GB, and every save renames each backup once. See [Saving](../projects/saving.md).

## File association

The text under the buttons names the file types that open in G3MStudio now, or says no type opens there. Nothing changes until you press a button, and the second button gives the types back. On a system that cannot set file types it reads "File types cannot be set on this system." and both buttons are disabled. A failure shows "The links could not be registered: {reason}".

## Lost files

The three lost-file options work together when a remembered data file is gone. See [Lost file](../projects/lost-file.md).

## Restore defaults

Resets **Backups of the data file (1 to 100)**, **Check the data file for broken links before Save and Save As**, the three picture size rows, **Ask before closing with unsaved changes**, **Open the window where it was closed** and **Also offer pre-releases when checking for updates**. It leaves the start and lost-file rows and the folder alone.

## See also

- [Lost file](../projects/lost-file.md)
- [Saving](../projects/saving.md)
- [Opening files](../getting-started/opening-files.md)
- [Default values](defaults-table.md)
