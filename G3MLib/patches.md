# Patch API

Patch services are in `G3MLib.Modding.Patching`. Their results expose `Success` and `Error`; check those values before using a generated output.

## Create

```csharp
using G3MLib.Modding.Patching;

var result = await PatchService.CreatePatchAsync(
	"original.win", "modified.win", "interface.g3mpatch");
if (!result.Success)
{
	throw new InvalidOperationException(result.Error);
}
Console.WriteLine(result.Statistics?.TotalChanged);
```

The first two arguments are readable DATA files. The output is a resource patch archive. Optional `includeXdeltaFallback: true` embeds a binary fallback and requires a configured xdelta executable. Optional `cacheOptions` controls reusable analysis.

Optional precomputed inputs (`precomputedOriginalHashes`, `precomputedOriginalInfo`, `precomputedOriginalNameCounts`, `precomputedOriginalOrderedNames`, `precomputedModifiedData`) are available for a host that already has the corresponding analysis. The four `precomputedOriginal...` inputs must describe the supplied original file. `precomputedModifiedData` must be the loaded data of the supplied modified file. Omit all of them in ordinary usage. `PatchService.GetResourceNameCountsForReuse(data)` and `GetOrderSensitiveResourceNamesForReuse(data)` produce the name inputs from a loaded model.

| PatchCreateResult | Content |
| --- | --- |
| `Success`, `Error` | Outcome. |
| `Message` | Extra text, when there is any. |
| `Statistics` | A `PatchStatistics`: `TotalChanged`, `TotalNew`, `TotalDeleted`, `TotalChangedFiles`, `TotalNewFiles`. |

### Sounds in audio groups

A sound whose audio lives in an external audio group file is saved with its settings and its entry number in the group. Create reads the audio from the group files next to the modified data file, with these rules:

- A group file that is the same as the original's, such as the copies next to an xdelta output, gives no audio. A sound the mod moved to another entry of that group is saved with its settings and entry number only. Before, the clip at the new entry in the original file was saved and overwrote the mod's clip when the patch was applied.
- A sound whose entry number changed counts as changed, also when the clip is the same. The sound then points at the new entry and plays the mod's clip with the mod's group files.
- Audio group files are compared only when sounds changed, and a file that cannot be read counts as different.
- When the group files next to the data file do not hold the audio of sounds Create saves, it logs one warning with the sound names (the first 10 and the count of the rest). The sounds keep their settings and entry numbers and play from the group files the game has.

## Validate

```csharp
using G3MLib.Modding.Patching;

var validation = await PatchService.ValidatePatchAsync(
	"interface.g3mpatch", dataPath: "original.win");
if (!validation.Success)
{
	throw new InvalidOperationException(validation.Error);
}
Console.WriteLine(validation.Manifest?.Original?.Filename);
```

The optional original adds compatibility checks. Without it, the service validates the package rather than proving compatibility with an arbitrary game file. The successful result provides the parsed Manifest.

## Apply

```csharp
using G3MLib.Modding.Patching;

var applied = await PatchService.ApplyPatchAsync(
	"original.win", "interface.g3mpatch", "output/patched.win");
if (!applied.Success)
{
	throw new InvalidOperationException(applied.Error);
}
```

`allowXdeltaFallback` defaults to false and controls trying the embedded binary alternative first. `verifyModifiedHash` defaults to true; retain normal checking unless the host has a specific, documented reason to change it. The check compares the output with the manifest's modified hash only when `allowXdeltaFallback` is also true, so with the default `false` it has no effect. Resource reconstruction and binary reproduction have different guarantees.

A resource that fails to import makes the whole apply fail, and the output is not written. `Warnings` names the resource and the reason. Deletions in the patch run together once every other resource type is imported and before code is compiled, so a resource is deleted when nothing outside the patch's own deletions still uses it. If the output hash differs and the binary fallback also fails, the reconstructed output is kept and the result carries both warnings.

The output can include external audio groups. Test it with the corresponding runner and resources rather than assuming the main `.win` file is the whole game.

What an apply does with the parts a patch may not carry:

- **Sounds.** A new sound whose audio is in an external audio group, or that plays from a separate audio file, is added and points at its entry or file, as in the mod's data file, also when the patch holds no audio for it. A new sound is placed in the audio group of the same name; the group number can differ between the patch's file and the target. A sound whose audio group does not exist in the target makes the apply fail and names the sound. When new sounds point at group entries or audio files that are not next to the data file, the apply logs one warning with their names (the first 10 and the count of the rest): they need the files that come with the mod.
- **Texture pages.** A page stored in a texture group file is carried as an external page with its size and place in the group, not as a picture. The apply keeps the page external, and an export still writes its picture when the texture group file loads. A patch made before 1.1.10 holds a placeholder picture for such a page, so the apply leaves the external pages of the target as they are and reports the item as skipped (`The target page is stored in a texture group file`).
- **Rooms.** Rooms keep the effect properties of their layers and the sequences, nine slices, particle systems and text items of their asset layers. A patched room whose asset layer the patch built anew reads back.
- **Order.** A patch that adds resources without changing code keeps their order. A resource that the patch's asset order does not name stays in place instead of moving to the end. Asset tags stay on their assets when the apply moves or deletes assets.
- **Code.** The locals and argument counts of root code entries and each code entry's own local variables are kept. Variables and functions that code still uses stay in the table when a patch's full table does not list them, unless the patch replaces that code. A complete code list does not delete code that an earlier patch added: only code the manifest lists as deleted goes, together with the code of a deleted script. Code the import itself created outside the target list is removed. Created scripts are named for top-level code of GMS1 and older data without the `gml_Script_` prefix.
- **Missing chunks.** A change the target cannot take because it has no chunk for it (for example tags or sequences in an older file) is a warning of the apply, not dropped silently.

If a progress callback is given, the percentage of a create, apply or merge does not go back between phases.

Create, validate, and apply accept an optional `cancellationToken` as their last parameter. A cancelled apply keeps an existing output as it was. See [Cancellation and threading](cancellation-and-threading.md).

| PatchApplyResult | Content |
| --- | --- |
| `Success`, `Error` | Outcome. A failure caught inside the call is returned here, not thrown. |
| `AppliedCount`, `FailedCount` | Counts of applied and failed operations. |
| `Warnings` | Non-fatal problems. |

## Apply to a loaded model

```csharp
using G3MLib.DataFile;
using G3MLib.Modding.Patching;

using var data = await GameMakerIO.ReadAsync("original.win");
var applied = await PatchService.ApplyPatchAsync(data, "interface.g3mpatch",
	new PatchApplyOptions { ValidateBeforeApply = true });
if (!applied.Success)
{
	throw new InvalidOperationException(applied.Error);
}
PatchInputService.WriteDataFile(data, "output/patched.win", "original.win");
```

`ApplyPatchAsync(GameMakerData data, string patchPath, PatchApplyOptions? options = null, IProgress<BatchProgress>? progress = null, CancellationToken cancellationToken = default)` patches the model in place and writes no data file. A second overload takes a `Stream` instead of a path: the caller keeps ownership of the stream, and seekable and non-seekable streams both work.

- With `ValidateBeforeApply` (default `true`), the manifest, every JSON file, the resource types and the required helpers are checked before the model is changed, so an invalid patch is refused cleanly.
- If the apply fails or is cancelled after the resource import has begun, the model may be partly changed. Discard it or reload it.
- Nothing is written to disk, so audio groups stored outside the data file are skipped. `PatchApplyOptions.DataFilePath` records the path of the data file and does not change that. Save the model with `PatchInputService.WriteDataFile` and keep the audio group files with it.
- A patch with code entries needs `variables_functions.json` or `code_patch_metadata.json` in its helper folder, otherwise validation fails.

## Read a patch archive

`PatchFileSystem.LoadFromZip(path or stream, loadExactPayloads = true, skipAsmBackedGml = false)` loads a patch archive into memory. The loader enforces these rules and throws `InvalidDataException` when one is broken:

- An entry name must be relative, hold no drive or stream colon, and have no `..` segment.
- The archive's entries may declare at most `PatchFileSystem.MaxTotalPayloadBytes` in total (4 GiB by default, settable, `long.MaxValue` removes the limit). One entry or the whole archive may not exceed `PatchFileSystem.MaxPayloadBytes` (2,147,483,591 bytes).
- `g3mpatch.json` may be at most `PatchFileSystem.MaxManifestBytes` (64 MiB).
- A corrupt `g3mpatch.json`, or one that is JSON `null` or empty, is refused with the patch path in the message. Apply, diff and merge turn this into an error result.

Members of a loaded `PatchFileSystem`:

| Member | Content |
| --- | --- |
| `Manifest` | The parsed `G3MPatchManifest`. |
| `HelpersPrefix` | Folder name of the helper files, `Helpers` by default. |
| `GmlEntries`, `AsmEntries`, `AsmEntryPaths`, `CodeEntryLogicalNames` | Code entries of the archive. `CodeEntryCount` and `HasCodeEntries()` summarize them. |
| `ExactPatchBytes`, `ExactPatchPath` | The embedded binary fallback, when loaded. |
| `FileCount`, `GetAllFilePaths()`, `GetAllFiles()` | All files. |
| `ReadAllBytes`, `ReadAllText`, `ReadAllLines`, `FileExists`, `DirectoryExists`, `GetDirectories`, `GetFiles`, `TryGetFile` | Read access with archive-relative paths (case insensitive). |
| `AddFile`, `AddTextFile`, `RemoveFile`, `AddGmlEntry`, `AddAsmEntry`, `RemoveGmlEntry`, `RemoveAsmEntry`, `RebuildDirectoryIndex` | Build or change an archive in memory. |
| `HasResourceType(type)`, `GetResourceTypes()` | Which resource types the archive holds. |
| `SaveToZip(outputPath, manifest = null)` | Writes the archive through a temporary file and creates the folder. |
| `ReleaseFileData()`, `ReleaseCodeEntries()` | Free memory after use. |

## Manifest

`g3mpatch.json` deserializes to `G3MPatchManifest`:

| Property | Content |
| --- | --- |
| `CreatedAt` | Creation time. |
| `Tool`, `Library` | `ToolInfo` with `Name` and `Version`. `Tool` is the application (`ModdingMetadata.ToolName`, `ToolVersion`), `Library` is G3MLib and its version. |
| `Original`, `Modified` | `DataFileInfo`: `Filename`, `Size`, `Md5`, `BytecodeVersion`, `GmsVersion`, `GeneralInfo` (a `GeneralInfoData` with the display name, name, file name, config, game id, version numbers, window size and similar fields). |
| `Resources` | Per resource type, a `ResourceTypeChanges` with `Changed` and `New` (lists of `ResourceChange` with `Name` and `Files`), `Deleted` (names) and `HasChanges`. |
| `Statistics` | The `PatchStatistics` totals. |
| `ApplyPlan` | A `PatchApplyPlan`: `Mode` and flags for the pipelines a patch needs (`RequiresCodePipeline`, `RequiresTexturePipeline`, `RequiresAssetReorder`, `RequiresHeavyFinalize`, `SupportsDirectResourceApply`) with `SimpleResourceTypes` and `HeavyResourceTypes`. |

Set `ModdingMetadata.ToolName` and `ToolVersion` once at start-up so that patches record your application. See [Host integration](hosting.md#tool-name-and-version).

## Normalize another input

`EnsureG3MPatchAsync(originalPath, inputPath, tempDir, ..., cacheOptions)` returns a resource-patch path. `PatchInputService.MaterializeDataAsync(originalPath, inputPath, tempDir)` returns derived DATA for supported DATA/resource/binary patch inputs. `PatchInputService.IsXDelta(path)` tests the file extension, `CopyExternalAudioGroups(sourceDataPath, materializedDataPath)` copies audio group files, and `WriteDataFile` and `CopyDataFile` are described in [DATA files](data-files.md#edit-and-write).

Provide a dedicated temporary directory and retain it until the returned file has been consumed. These methods do not provide the G3MTool CLI's CSX execution layer. A library host must execute scripts through its selected script environment (see [Scripts and ScriptGlobals](script-globals.md)) before passing their DATA result to ordinary patch services.

The [patch format](../G3MTool/patch-format.md) describes the archive's user-relevant contents. It is separate from a G3M mod package.
