# Check and Repair the Data File

Some tools leave a data file with broken links, and the game then crashes or refuses to start. Two commands in the Tools menu find and fix the common cases.

## Check Data File

**Tools > Check Data File** looks for problems and changes nothing. It runs in the background behind the progress bar. Each problem is a row in the [Problems panel](../interface/panels.md); double-click a row to open the resource it names. A message says how many problems were found, or that there are none.

It finds:

- code entries whose parent or child links are wrong, and scripts, global init scripts, objects and rooms that point at missing code or functions
- objects, rooms, sprites, tile sets, fonts, sounds, texture page items and particle systems that point at something that does not exist
- a parent chain of objects that loops back on itself

**Settings > Files > Check the data file for broken links before Save and Save As** runs this check before each save that writes the data file. When it finds problems, it lists them in the Problems panel and asks whether to save anyway. If the check itself fails, the save goes on.

**Settings > Code editor > Check all code after opening a file** runs the same link check in the background after a file opens, together with a check of every code entry (see [Code checks and lint rules](lint-rules.md#when-checks-run)).

## Repair Data File...

**Tools > Repair Data File...** asks first. The question says what it changes: broken links between code, scripts, functions, rooms and sounds are fixed, code entries are put back in parent-before-child order, missing code locals are added, and the variable counters are set. It also restores the version branch of 2023.6 LTS files whose branch was lost.

It is one undoable step: **Edit > Undo** puts everything back. When it is done a message gives the number of fixes. Problems it cannot fix stay in the Problems panel. If there is nothing to fix, the message says so and nothing is added to the history.
