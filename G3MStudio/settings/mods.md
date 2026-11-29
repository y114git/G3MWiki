# Mods settings

The **Mods** category sets how the patch, merge, compare and xdelta commands of the **Mods** menu run. It sits above [Mod base](mod-base.md) on the same page. Each setting takes effect the next time a command starts.

## Controls

| Label | Control | Default | Saved as |
| --- | --- | --- | --- |
| **Keep the analysis of data files for faster repeat runs** | Checkbox | On | `mods.useCache` |
| (text) | Label | | "The analysis cache takes {size} MB." |
| **Clear the analysis cache** | Button | | Deletes the saved analysis. |
| **Check the patched file against the hash in the patch** | Checkbox | On | `mods.verifyResult` |
| **Always write a conflict report when merging patches** | Checkbox | Off | `mods.mergeReport` |
| **Full comparison reports** | Checkbox | Off | `mods.fullDiffReport` |
| **xdelta3 program** | Text | empty | `mods.xdeltaPath` |

Every control has a tooltip with the same explanation as below.

### Keep the analysis of data files for faster repeat runs

Create Patch, Merge Patches, Validate Patch and the comparison report keep the hashes of a data file in the `g3mcache` folder of the [data folder](../getting-started/user-data.md). A second run on the same game reads them instead of hashing every resource again. A changed file gets a new entry. **Clear the analysis cache** deletes the folder; it is made again on the next run. With the checkbox off nothing is read or written.

### Check the patched file against the hash in the patch

When **Apply Patch** or **Apply Mod** writes a new data file, the result must match the hash stored in the patch. Turn it off to accept a result that differs, for example when you patch a file that is a little different from the original on purpose. Applying to the open file in memory is not affected.

### Always write a conflict report when merging patches

**Merge Patches** writes the conflict report next to the merged patch as `<name>.merge_log.md`, and the result message names the file. Without this option the report is written only when something conflicts.

### Full comparison reports

The report saved from **Compare Data Files** lists every changed property of every resource instead of the short list.

### xdelta3 program

The path of the `xdelta3` program that **Apply xdelta Patch** and **Create xdelta Patch** start. Empty looks for `xdelta3` on the PATH. See [xdelta and BPS patches](../projects/patches.md#xdelta-and-bps-patches).

## Restore defaults

Resets the options of this category. It does not clear the cache or the mod base.

## See also

- [Patches](../projects/patches.md)
- [Mod base](mod-base.md)
- [Mod packs](../projects/mod-packs.md)
