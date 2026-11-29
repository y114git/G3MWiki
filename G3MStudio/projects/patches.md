# Patches

A patch (`.g3mpatch`) holds the differences between an original data file and a changed one. The **Mods** menu creates, validates, merges and applies patches. G3MTool uses the same patch format.

## Commands

| Command | Needs an open file | What it does |
|---|---|---|
| **Create Patch...** | Yes | Compares the original with the open file and writes a patch. |
| **Apply Patch...** | No | Applies a patch to the open file or to a file you pick. |
| **Merge Patches...** | No | Merges two or more patches made from the same original. |
| **Validate Patch...** | No | Checks that a patch is valid, against the open file when there is one. |
| **Apply Mod...** | No | Applies a mod ZIP (see [Mods](mods.md)). |
| **Apply XDelta Patch...** | No | Applies an `.xdelta` patch to the open file or a file you pick. |
| **Create XDelta Patch...** | No | Makes an `.xdelta` patch from an original and a changed file. |
| **Apply BPS Patch...** | No | Applies a `.bps` patch to the open file or a file you pick. |

None has a default shortcut. All work in the background with a progress bar and a Cancel button. Failures read "{what} failed: {reason}". Cancelling says "Cancelled." The bar follows the percentage of the patch library, and its log lines appear in the Output panel while a command runs.

The options of these commands (analysis cache, hash check, reports, xdelta3 path) are in [Mods settings](../settings/mods.md).

## Create Patch...

1. Save your changes first: "Save your changes first: the patch is made from the file on disk."
2. Choose **Mods > Create Patch...**
3. G3MStudio needs the original. It uses the remembered copy when it has one, otherwise it asks "Choose the original data file (before your changes)" (see [The mod base](mods.md#the-mod-base)).
4. Pick the output in "Save the patch as".

Result: "Patch saved to {path}." When the open file has no unsaved changes, its data in memory is used and the file is not read again.

## Apply Patch...

With a file open, the dialog asks "Where should the result go? Applying to the current data file cannot be undone; Revert to Saved is the way back."

| Choice | Effect |
|---|---|
| **Apply to the current data file** | Changes the open data in memory. It cannot be undone and clears the undo history. Confirmed with "Apply {name} to the current data file? It changes the data in memory and cannot be undone; Revert to Saved is the way back." Save to keep it. |
| **Save the result as a new data file** (default) | Pick the original ("Original data file (the one the patch applies to)" or the open file), the patch and "Save the patched data file as". The output must be another file: "The output must be a different file from the one it is made from." |

Save or revert your changes before applying to the open file. Results: "{name} was applied to the current file. Save to keep it." or "Patched data file saved to {path}." with an **Open** action. If it fails on the open file: "The current file may be partly changed. Use Revert to Saved."

## Merge Patches...

1. Choose **Mods > Merge Patches...** The open file is the original; without one you pick it ("Original data file (the one the patch applies to)").
2. Pick two or more patches ("Patches to merge (two or more, made from the same original)"). With fewer than two: "Choose at least two patches to merge."
3. Pick the output in "Save the patch as".

Code and property changes are merged automatically. A conflict report is written next to the output (`<name>.merge_log.md`) when something conflicts, or always with **Always write a conflict report when merging patches**. Result: "Merged patch saved to {path}: {merged} changes merged automatically, {conflicts} conflicts."

## Validate Patch...

Choose a patch ("Patch file"). Result: "{name} is a valid patch." or the error. With a file open, it is checked against that file.

## xdelta and BPS patches

All three commands write a new file that you pick. They never overwrite the open file or the patch, and a failed run leaves no output ("The output must be a different file from the one it is made from.").

- **Apply XDelta Patch...** asks for the data file (the open file is used when there is one), "xdelta patch file" and "Save the patched data file as". Result: "Patched data file saved to {path}." with an **Open** action.
- **Create XDelta Patch...** with a file open uses the open file as the changed one, saved first, and the mod base or a picked file as the original. With none open it asks for both. Then "Save the xdelta patch as". Result: "xdelta patch saved to {path}."
- **Apply BPS Patch...** asks for the data file, "BPS patch file" and "Save the patched data file as". The sizes and the CRC32 of the source, the patch and the result are checked; a wrong source or a damaged patch gives an error and no output. Result: "Patched data file saved to {path}."

The xdelta commands need the external `xdelta3` program. Set its path in **Settings > Mods > xdelta3 program**, or put it on the PATH. Without it: "xdelta3 was not found. Set its path in Settings > Mods, or put it on the PATH." A wrong path says "xdelta3 was not found at {path}. Fix the path in Settings > Mods." Cancel takes effect when the program ends. BPS needs no extra program.

## See also

- [Mods and the mod base](mods.md)
- [Mods settings](../settings/mods.md)
- [Mod packs and Compare Data Files](mod-packs.md)
- [Saving and backups](saving.md)
