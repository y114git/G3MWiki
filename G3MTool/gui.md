# Graphical application

The graphical application (`G3MToolGUI.exe` on Windows, `G3MToolGUI` on Linux and macOS, version 1.0.10) is one window. You choose an operation, fill in file paths, press the run button, and read the result in the Activity panel. It runs the same G3MLib operations as the [command-line application](commands/README.md), with its own file naming rules (see [Differences from the CLI](#differences-from-the-cli)).

The window starts at 850 x 680 pixels and cannot be made smaller than 760 x 560. It has no menu bar, no keyboard shortcuts of its own, and no drag and drop: paths are typed, pasted, or chosen with **Browse** and **Add files**. Inside dialogs, `Enter` presses the default button and `Esc` the cancel button.

## Window areas

![The G3MTool window at start: Create a patch with empty fields](images/gui-main-window.png)

1. Top bar.
2. Page header: title, description, **Clear** and the run button (**Create patch**).
3. Operation card: **Operation** list, path fields, **Cache folder**, **Options**, **Advanced**.
4. Activity: progress, log, **Expand**, **Save**, **Clear**.

| Area | Where | Contents |
| --- | --- | --- |
| Top bar | top | Version, credit line, logo, social buttons |
| Page header | below the top bar | Operation title, description, **Clear**, **Cancel**, run button |
| Operation card | middle | **Operation** list, path fields, **Cache folder**, **Options**, **Advanced** |
| Activity | bottom | Progress, message, log, **Expand**, **Save**, **Clear** |

### Top bar

| Control | Behavior |
| --- | --- |
| `G3MTool (GUI) - 1.0.10` | Application version (top left) |
| **Y114** link (the line `Made by Y114 with` and a heart symbol) | Opens https://y114.space in the default browser |
| Boosty, Telegram, Discord icon buttons (top right, tooltips `Boosty`, `Telegram`, `Discord`) | Open https://boosty.to/y114, https://t.me/y_maintg, https://discord.gg/2MFdvFfD9a. If the browser cannot be started, Activity shows `Could not open link: <reason>` |

### Page header

| Control | Behavior |
| --- | --- |
| Title and description | Name and one-line description of the chosen operation (not of the batch variant) |
| **Clear** | Empties every path field, the **Cache folder**, and all options, and switches **Batch mode** off. It does nothing while an operation runs. It does not delete files and does not clear Activity |
| **Cancel** | Visible only while an operation runs. Stops it (see [Progress and cancel](#progress-and-cancel)) |
| Run button | Label depends on the operation (table below). Disabled while an operation runs |

## Operations

Pick one in the **Operation** list. Changing the operation, or switching **Batch mode**, empties the path fields and options (the **Cache folder** and the **XDelta program** are kept). Only the fields that the operation uses are shown.

| Operation (title) | Run button | Original field | Main field | Additional field | Output field |
| --- | --- | --- | --- | --- | --- |
| **Create a patch** | **Create patch** | **Original data** | **Modified input** | none | **Output patch** (file) |
| **Apply a patch** | **Apply patch** | **Original data** | **Patch input** | none | **Patched data** (file) |
| **Validate a patch** | **Validate patch** | **Original data (optional)** | **Patch** | none | none |
| **Merge patches** | **Merge patches** | **Original data** | **Data output (optional)** | **Patches, low → high priority** | **Merged patch (optional)** (file) |
| **Compare files** | **Create report** | **First file** | **Second file** | none | **Markdown report** (file) |
| **Inspect a file** | **Inspect file** | none | **Data file or patch** | none | none |
| **Create XDelta patch** | **Create XDelta** | **Original file** | **Modified file** | none | **XDelta output** (file) |
| **Apply XDelta patch** | **Apply XDelta** | **Original file** | **XDelta patch** | none | **Output file** (file) |
| **Run XDelta arguments** | **Run XDelta** | none | none | **XDelta arguments** | none |
| **Run a script** | **Run script** | **Data file (optional)** | **C# script** | **Script arguments** | **Output data** (file) |
| **Run a program** | **Run program** | none | **Program** | **Program arguments** | none |

With **Batch mode** on (Create a patch, Apply a patch, Merge patches only):

| Operation | Run button | Original field | Main field | Additional field | Output field |
| --- | --- | --- | --- | --- | --- |
| Create a patch | **Create batch** | **Original data** | none | **Modified inputs** | **Output directory** |
| Apply a patch | **Apply batch** | **Original data** | none | **Patch inputs** | **Output directory** |
| Merge patches | **Merge batches** | **Original data** | **Data output directory** | **Merge sets** | **Patch output directory (optional)** |

Field rules:

- Additional fields hold one item per line, empty lines are ignored. For **Merge patches** the lines are the patches, lowest priority first, at least two. For **Merge sets**, each line is one comma-separated set, lowest priority first, at least two paths, with no comma inside a path.
- **Run a program** and **Run XDelta arguments** pass each line as one argument, with no shell interpretation and no quoting.
- **Run a script**: **Output data** takes a folder or a file. A path that is an existing folder, ends with a slash, or has no extension is a folder: the script's `OutputDir` is that folder and the data file is not saved. Any other path is the data file to save, and `OutputDir` is its folder. With a data file chosen and no file in **Output data**, the script still runs and Activity warns `The data file will not be saved. Set an output file to save it.` `InputDir` is the first line of **Script arguments**.
- The **Output** of **Create XDelta patch** and **Apply XDelta patch** is a file. Existing files are replaced for patch outputs; batch outputs never replace files (a `_2`, `_3`, ... suffix is added).
- Batches run on the same batch service as the CLI ([patch batch](commands/patch.md#batch-operations)), so the names and the reuse rule are the same. **Create a patch** batch writes `<input name>.g3mpatch` (`.xdelta` with **Create XDelta output**). **Apply a patch** batch writes `<original name>_<patch name><original extension>`. **Merge patches** batch writes `merge_001_<first five input names joined by _>` with the original's extension in the data output directory, and the same name as `.g3mpatch` in the patch output directory. With **Write detailed report** it also writes `<name>.merge_log.md` next to the last output.
- A batch job whose inputs are all `.g3mpatch` files and that repeats an earlier identical job is not run again. Its outputs are copied from the first run and the summary counts it as reused.
- A `.csx` file in **Modified input**, **Patch input**, or a merge patch line runs as a script first, against the original data file. The script's output file is used as the input.
- **Inspect a file** reads a `.g3mpatch` or `.zip` file as a patch. A file that starts with the xdelta header is read as an xdelta patch, whatever its extension. Any other file is read as a data file.

![Merge patches with three patches in the additional field and the merge options](images/gui-merge-patches.png)

1. **Patches, low → high priority**: one patch per line, lowest priority first.
2. **Add files** appends chosen files to this field.
3. Merge options: **Merge GML code**, **Merge JSON properties**, **Low-memory merge**, **Write detailed report**.

![Merge patches with Batch mode on: Merge sets and the Merge batches button](images/gui-merge-batch.png)

1. **Batch mode** is checked.
2. **Merge sets**: one comma-separated set per line.
3. The run button now reads **Merge batches**.

![Run a script with data file, script, arguments and output filled in](images/gui-run-script.png)

1. **Data file (optional)**.
2. **C# script**.
3. **Script arguments**: the first line becomes `InputDir`.
4. **Output data**.

Placeholders in the empty fields are fixed hints: `Original data.win`, `Modified data.win or patch input`, `One file per line; lower priority first`, `Choose a destination`, `Optional reusable analysis cache`.

### Options

Checkboxes appear only where they apply.

| Option | Shown for | Effect |
| --- | --- | --- |
| **Batch mode** | Create a patch, Apply a patch, Merge patches | Switches to the batch variant. Turned off again when the operation has no batch variant |
| **Use XDelta fallback** | Create a patch, Apply a patch, and their batch variants | Embeds an xdelta copy (create) or tries it (apply). Same rules as `--xdelta-fallback` in [patch apply](commands/patch.md#apply) |
| **Create XDelta output** | Create patch batch | Writes `.xdelta` files instead of `.g3mpatch`. With **Use XDelta fallback** it fails: `XDelta output cannot include an XDelta fallback.` |
| **Continue after errors** | Batch variants | Runs the remaining items after a failure. Otherwise the batch stops at the first failed item |
| **Merge GML code** | Merge patches, Merge patch batches | 3-way merge of GML code |
| **Merge JSON properties** | Merge patches, Merge patch batches | Deep merge of JSON property files |
| **Low-memory merge** | Merge patches | Sequential pipeline. Fails with `Sequential merge does not support code or property merging.` if combined with the two options above |
| **Write detailed report** | Merge patches, Merge patch batches, Compare files | Merge: writes a Markdown report next to the merged patch, named `<patch name>.merge.md` (`merged.g3mpatch` gives `merged.merge.md`), or at the **Merge report** path of **Advanced**. Without a patch output it goes next to the data output. Merge batches: `<name>.merge_log.md` (see above). Compare: full mode (text, GML, JSON differences) |
| **Full resource listing** | Inspect a file | Writes one line per resource of a data file, or the resources by type of a patch, to `<file>.info.txt` in the `g3mtool-gui` folder of the system temporary folder (with a number added when the name is taken). Activity shows the summary and the path. Same listing as `info -v`. A data file is then always read, not taken from the cache |

**Cache folder** (every operation): optional folder for `.g3mcache` analysis files.

### Advanced

The **Advanced** area under the options is collapsed at first. Each row appears only where it applies.

| Row | Shown for | Effect |
| --- | --- | --- |
| **XDelta program** | Every operation except Validate a patch, Compare files, Inspect a file and Run a program | Optional path of an xdelta program. It replaces the bundled xdelta while the field has a path. The page **Clear** button empties it |
| **Script time limit** | Run a script | Seconds. Empty means no limit. A script that runs longer ends with an error. Zero, negative or non-numeric text fails with `The time limit must be a positive number of seconds.` |
| **Merge report** | Merge patches | Where **Write detailed report** writes the report. Empty means next to the output (see above). Used only when that option is on |

### Browse buttons

All file dialogs show all files. Titles are exact.

| Field | Dialog |
| --- | --- |
| **XDelta program** | Open file, `Choose xdelta program` |
| **Merge report** | Save dialog `Choose merge report`, suggested name `merge.md` |
| Original field | Open file, `Choose original data file` |
| Main field | Open file `Choose input file`. In **Merge patches**: save dialog `Choose merged data output`, suggested name `merged` plus the original's extension (`.win` when none). In **Merge patch batches**: folder dialog `Choose data output directory` |
| **Add files** | Open files (several), `Choose input files`. Selected paths are appended, one per line. In **Merge sets** all selected files are appended as one comma-separated line; paths with a comma or line break are refused with `Merge-set paths cannot contain commas or line breaks.`. In **Run XDelta arguments** it only logs `Enter one XDelta argument per line.` |
| Output field | Folder dialog `Choose output directory` for directory outputs. Otherwise save dialog `Choose output path` with the suggested name `output.md` (Compare), `output.xdelta` (Create XDelta), `output.win` (Apply a patch, Apply XDelta, Run a script), or `output.g3mpatch` |
| **Cache folder** | Folder dialog `Choose cache directory` |

If you cancel a dialog, the field keeps its text.

Every file, folder and save dialog opens in the folder where you picked last, also after a restart. The folder is kept in `last-folder.txt` inside a `G3MTool` folder in your user app data folder. A folder that no longer exists is ignored and the dialog starts in its usual place.

### Open in G3MStudio

Next to **Browse**, an **Open in G3MStudio** button (tooltip `Open this data file in G3MStudio`) appears on the original and main fields once the path points to an existing `.win`, `.ios`, `.droid`, or `.unx` file. It opens the file in [G3MStudio](../G3MStudio/README.md) through a `g3mstudio://` link. If the link cannot be opened, Activity shows an Error line with the reason and a hint: start G3MStudio once so it registers the link, or download it from https://github.com/y114git/G3MStudio.

## Progress and cancel

When you press the run button, the operation card and run button are disabled, **Cancel** appears, and the bar is indeterminate with the text `Starting…` until the first progress report arrives. Then the bar shows the percentage and the text shows the current step, or `Working…` when no step name is known. At the end, the text shows the result summary, the bar shows `100%` on success, and an empty bar with a dash as the percentage on failure, and Activity gets the summary and one `Output: <path>` line per written file.

**Cancel** requests cancellation and disables itself. It stops patch create, apply, validate, inspect, merge, compare, batch jobs, scripts (including a script waiting in a dialog or picker), XDelta runs, and external programs (killed together with their child processes). A half-written XDelta output is removed. Activity reports `Cancelled.` as a warning; a cancelled batch reports `Cancelled; <done>/<total> completed.` (with `; <n> failed` when some failed) and lists the files made so far.

Closing the window while an operation runs cancels it first (the text shows `Cancelling the current operation before closing…`), then the window closes.

![A finished Merge patches run: summary text, full progress bar, 100 percent and the Activity log](images/gui-progress-finished.png)

1. Progress message: the result summary.
2. Progress bar.
3. Percentage, `100%` after a success.
4. Activity log with the summary and the `Output:` line.

### Result messages

| Operation | Summary |
| --- | --- |
| Create a patch | `Patch created: <n> changed, <n> new, <n> deleted.` |
| Apply a patch | `Patch applied.` |
| Validate a patch | `Patch is valid: <n> changed, <n> new, <n> deleted.` |
| Merge patches | `Patches merged without conflicts.` or `Patches merged with <n> conflict(s); <m> resolved automatically.` |
| Compare files | `Report created: <n> difference(s).` |
| Inspect a file | The summary below, and Activity prints the same report as [info](commands/info.md). DATA: `<game> · bytecode <n> · <total> resources.` Patch: `Patch: <n> changed, <n> new, <n> deleted.` XDelta patch: `XDelta patch.` |
| XDelta create or apply | `XDelta patch created.` or `XDelta patch applied.` |
| XDelta create or apply, failure | `XDelta creation failed.` or `XDelta application failed.`, followed by the xdelta error text |
| Run XDelta arguments | `XDelta completed.` |
| Run XDelta arguments, failure | `XDelta failed.`, followed by the xdelta error text |
| Run a script | `Script completed.` |
| Run a script, failure | The script's error text, or `Script execution failed: <message>` when the script throws |
| Run a program | `Program completed.`, or `Program exited with code <n>.` |
| Batches | `<done>/<total> completed; <failed> failed.`, with `; <n> reused` before the period when identical jobs were copied |

On a build without a bundled xdelta, the operations that can use xdelta log a warning, and the XDelta operations fail with `No xdelta is bundled for <runtime id>. Use the Run a program operation with your own xdelta.`

**Run a program** writes standard output to Activity as information lines and standard error as error lines. When the program cannot start, Activity shows `Unable to start program: <reason>` and the result is `Program exited with code -1.`

Validate a patch with an original data file:

![Validate a patch with Original data (optional) and Patch filled in, after a successful run](images/gui-validate-patch.png)

1. **Original data (optional)**.
2. **Patch**.
3. **Validate patch** run button.
4. Result summary in the progress message.

Inspect a file:

![Inspect a file after a run, with the summary and one line per resource type in Activity](images/gui-inspect-file.png)

1. **Data file or patch**.
2. Result summary.
3. Activity log with the report of the file.

### Input checks

Shown as an error in Activity and in the progress text before anything runs:

`Original data file was not found.`, `Input file was not found.`, `Patch was not found.`, `File was not found.` (Inspect), `Script was not found.`, `Data file was not found.`, `Original data file was not found.` (Validate with a path that does not exist), `Choose an output path.`, `Choose an output directory.`, `Choose at least 2 patches.`, `Choose at least 1 inputs.`, `Choose at least 1 patches.`, `File was not found: <path>`, `Enter at least one merge set.`, `Enter one XDelta argument per line.`, `Enter a program path or command name.`, `The time limit must be a positive number of seconds.`

Validate a patch on an xdelta file fails with `<file> is an XDelta patch. Validate checks .g3mpatch files only.`

## Activity

| Control | Behavior |
| --- | --- |
| Progress message, bar, percentage | Initially `Waiting for an operation.` and `0%` |
| **Expand** / **Collapse** | **Expand** hides the top bar, page header, and operation card and enlarges the log (at least 220 pixels, 85% of the window height minus 80 pixels). **Collapse** restores them. The log is 110 pixels high when collapsed |
| **Save** | Save dialog `Save activity log`, suggested name `g3mtool.log`. Writes the whole log text. A file that cannot be written (a read-only folder, for example) adds an Error line to the log |
| **Clear** (Activity) | Empties the log only |
| Log panel | Selectable text (copy with the system shortcut). One line per message: `[HH:mm:ss] <Level>: <message>`. Information is green, Warning amber, Error red, other levels gray |

![Activity log with an Error, a Warning and an Information line in colour](images/gui-activity-log.png)

1. Error line (red): a validation of a patch that does not exist.
2. Warning line (amber): the patch does not match the chosen original data.
3. Information line (green): the patch itself is valid.

![Activity expanded: only the Activity card is shown, with the Collapse button](images/gui-activity-expanded.png)

1. **Collapse** restores the top bar, page header, and operation card (the button reads **Expand** in the normal view).
2. The log fills the window.
3. Progress message and bar stay visible.

The log keeps up to 1,000,000 characters. When it grows past that, the oldest lines are removed until it is at 80% of the limit. The GUI logs in verbose mode, so it shows more library messages than the CLI does by default.

## Scripts and dialogs

**Run a script** runs the script on a background thread, so the window stays responsive. Without a **Script time limit** (see [Advanced](#advanced)) it has no timeout; use **Cancel**. `ScriptMessage` and `SetUMTConsoleText` output appears in Activity as `[Script] <text>`, `ScriptWarning` output as a warning with the same prefix. `ScriptOpenURL` is not available in the GUI and fails the script. `ExePath` is the folder above the nearest `Scripts` folder over the script, as in UTMT, else the script's folder. Script dialogs open over the main window:

| Script call | Dialog |
| --- | --- |
| `ScriptQuestion` | Title `Script question`, the message, buttons **No** (Esc) and **Yes** (Enter). Yes returns true, No returns false |
| `ScriptInputDialog`, `SimpleTextInput` | Title and label from the script, a text box with the default value, buttons **Cancel** and **OK** (the button texts the script passes are not used). Cancel returns null. Multi-line input gives a resizable dialog with a taller box |
| `PromptLoadFile` | Open dialog `Open script file`, one file, with the script's filter |
| `PromptSaveFile` | Save dialog `Save script file`, with the script's filter |
| `PromptChooseDirectory` | Folder dialog `Choose script directory` |

![The Script question dialog with No and Yes buttons](images/gui-script-question.png)

1. **No** (`Esc`), the script gets false.
2. **Yes** (`Enter`), the script gets true.

![A script text input dialog with a label, a text box and Cancel and OK buttons](images/gui-script-input.png)

1. Text box with the default value from the script.
2. **Cancel**, the script gets null.
3. **OK**, the script gets the text.

`SimpleTextInput` with `showDialog` set to false returns the default value without a dialog. A cancelled picker or dialog returns null to the script. The script's file filter uses the pairs `Name|*.ext;*.ext2|Name2|*.ext3`; without a usable filter all files are shown. Scripts that call `ScriptInputDialog` in the GUI therefore behave differently from the CLI, where the default is returned. See [CSX scripting](csx-scripting.md).

## Differences from the CLI

| Topic | GUI | CLI |
| --- | --- | --- |
| Compare output | A report file path you choose | A folder; the file is named `diff_<timestamp>.md` |
| Merge report | `<patch name>.merge.md` or the **Merge report** path, only with **Write detailed report** | `<output>.merge_log.md`, also written when conflicts exist, or any path with `--report` |
| Batch merge names | `merge_<nnn>_<input names>` | `merge_<nnn>_<input names>` |
| Merge without any output | Merged patch next to the original DATA file, named `merged_<yyyyMMdd_HHmmss>.g3mpatch` | The same |
| Script timeout | **Script time limit** in Advanced | `--timeout` |
| Script questions and inputs | Dialogs | Answered yes or default |
| Logging | Verbose, shown in Activity | Quiet unless `--verbose` |

## Which operation to choose

| I want to | Choose |
| --- | --- |
| Make a patch from two DATA files | **Create a patch** |
| Make one patch per modified file | **Create a patch** with **Batch mode** |
| Check that a patch matches my DATA | **Validate a patch** with **Original data (optional)** filled |
| See what is inside a DATA file or patch | **Inspect a file** |
| Combine several mods | **Merge patches** (lowest priority first) |
| Export or import resources with a script | **Run a script** |
