# Variable Counts

The header of the variables chunk holds three counters: instance variables, global variables and the most locals one script uses. They show above the variables in the Explorer.

Edit a box and leave it to change the counter. A box that does not hold a whole number is put back. A wrong counter breaks the game.

**Recompute** sets all three counters from the variables and code locals of the file, as one edit that **Edit > Undo** reverses. It does nothing when the counters are already right. **Tools > Repair Data File...** sets the same counters as part of its repair (see [Check and Repair the Data File](data-check-and-repair.md)).
