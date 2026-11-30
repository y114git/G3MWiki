# Export packages

An export package is a ZIP that holds selected resources in the G3MLib export layout. You can send it to someone and import it into another data file. This page covers **Export as Package...** and **Import Resources from a Package...**.

## Export as Package...

Command: **Export as Package...** (`organize.exportPackage`). Reach it from the Explorer context menu, from **File > Transfer Resources...** (group "Out of this data file": "Save the selected resources as one package.") or from the command palette. It has no default shortcut.

What is packed:

- The selected Explorer entries. If nothing is selected but a virtual folder, collection or tag is, all its entries.
- The code that the entries own.
- Only types that can be exported as files. If none of the entries can be: "Nothing to pack: these entries cannot be exported as files."

Steps:

1. Select resources in the Explorer, or a folder, collection or tag.
2. Choose **Export as Package...** as above.
3. In the save dialog "Save {name} as a package", enter a file name. If you leave out the extension, `.zip` is added.
4. If `{file}` exists after `.zip` was added: the dialog "Replace the existing file?" asks "{file} exists already. Replace it with the package?"

Result: the ZIP is written under a temporary name and moved into place, so a failure leaves no half file. A notification reports the result.

## Import Resources from a Package...

Command: **Import Resources from a Package...** (`file.importPackage`), in **File > Transfer Resources...** (group "Into this data file": "A ZIP made by Export as Package. Shows what changes before anything does.").

1. Choose **Import Resources from a Package...** and pick the ZIP ("Package to import (ZIP)").
2. The ZIP is unpacked to a temporary folder and checked. A ZIP with an unknown folder, an unusable item name or no resources is refused before anything changes.
3. The import preview shows every resource and whether it is added or replaced. Choose **Import**.

The import is one undoable step: **Edit > Undo** takes it back. Unsaved edits do not need a save first. The preview, the actions and what each file changes are described in [Import resources](import-resources.md).

## Related commands

These are reached the same way, through **File > Transfer Resources...**.

| Command | Purpose |
|---|---|
| **Import Resources from a Folder...** | Imports an exported folder or loose files, with the same preview (see [Import resources](import-resources.md)). |
| **Export Selected Resources to a Folder...** and **Export All Resources to a Folder...** | Writes the library layout to a folder instead of a ZIP. Prompt "Folder to export to". |
| **Import Pictures, Sounds and Code from Files...** | Adds or replaces sprites, sounds and code from the files you pick (see [Import resources](import-resources.md)). |
| **Import Code from a Folder...** and **Import Code from Files...** | Replaces code of existing entries from files. |
| **Copy to Other Data File...** | Copies into a second data file directly (see [Copy to Other Data File](copy-to.md)). |
| **Import Resources from Another Data File...** | Copies from a second data file into this one (see [Import from another data file](copy-to.md#import-from-another-data-file)). |

Exports can be cancelled ("Export cancelled. Nothing was kept."). After an export: "Exported to {folder}."

## See also

- [Import resources](import-resources.md)
- [Copy to Other Data File](copy-to.md)
- [Mods and mod packs](mods.md)
- [Saving and backups](saving.md)
