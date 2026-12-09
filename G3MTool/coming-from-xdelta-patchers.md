# Coming from xdelta patchers

This page is for you if you apply mods with DeltaPatcher, xdelta UI or another program that runs xdelta on a game file. It shows how to do the same in G3MTool, how to make an xdelta patch, and what a `.g3mpatch` adds.

An `.xdelta` file (also called `.vcdiff`) stores byte changes for one exact file. G3MTool runs xdelta for these files, and it ships a copy of xdelta, so you do not install anything. A `.g3mpatch` stores the changed GameMaker resources instead. G3MTool handles both.

## Apply an xdelta patch

You need the exact original file the patch was made for, usually the game's `data.win`. Keep it and write the result to a new file.

CLI:

```text
G3MTool xpatch apply data.win mod.xdelta patched.win
```

GUI: pick **Apply XDelta patch**, fill **Original file**, **XDelta patch** and **Output file**, and press **Apply XDelta**. See the [GUI guide](gui.md).

`patch apply` takes an `.xdelta` too and also checks that the result reads as a GameMaker data file:

```text
G3MTool patch apply data.win mod.xdelta patched.win
```

If xdelta stops with `xdelta exited with code 1`, the patch does not fit the file. The usual causes are another game release or a file that another mod already changed. See [xpatch](commands/xpatch.md#errors) and the [FAQ](faq.md).

Copy the result to the game folder yourself, or let G3M do it (see [Use it in G3M](#use-it-in-g3m)). External audio groups (`audiogroupN.dat`) belong next to the data file. G3MTool copies the ones that are missing next to a data file it writes through `patch` commands.

To look at an xdelta file, `G3MTool info mod.xdelta` prints its size and a note that it lists no resources. Apply it and run `info` on the result to see what the game holds.

## Create an xdelta patch

CLI:

```text
G3MTool xpatch create data.win modified.win mod.xdelta
```

`patch create original.win modified.win mod.xdelta --xdelta` does the same.

GUI: pick **Create XDelta patch**, fill **Original file**, **Modified file** and **XDelta output**, and press **Create XDelta**.

Both give a patch that only fits the original you used. Anyone who applies it needs that exact file.

## What a .g3mpatch changes

| | xdelta patch | `.g3mpatch` |
| --- | --- | --- |
| Holds | Byte changes of one file | Changed and new resources, and the names of deleted ones |
| Needs | The exact original bytes | A data file of the same game. It records the original's MD5 |
| Combine several mods | No. A patch made for the original does not fit a file another patch changed | Yes, with [patch merge](commands/patch.md#merge) |
| Check without applying | No | [patch validate](commands/patch.md#validate) and [info](commands/info.md) show what it changes |
| Result | The exact bytes of the modified file | The same resources. The bytes can differ from the modified file |

A `.g3mpatch` does not refuse an original with another MD5. `patch validate <patch> --data <file>` prints a warning when the MD5 differs, and the apply works on the resources it finds. Whether a mod still works after a game update depends on whether the update changed the resources the mod touches, so test the result in a separate game folder. A patch made with `--xdelta-fallback` carries an exact xdelta copy as well. It is used only when the file's MD5 matches the recorded original. See [Resource patch format](patch-format.md).

## Convert an xdelta mod to a .g3mpatch

Give the xdelta file as the modified input. G3MTool applies it to the original first, then records the resource differences:

```text
G3MTool patch create data.win mod.xdelta mod.g3mpatch
```

In the GUI use **Create a patch** and put the `.xdelta` file in **Modified input**. With **Batch mode** you can convert many xdelta files against one original in one run (one `.g3mpatch` per file). The original must be the file each xdelta was made for, as for any apply.

To check the result:

```text
G3MTool patch validate mod.g3mpatch --data data.win
G3MTool info mod.g3mpatch -v
```

`patch validate` does not take an xdelta file. It says so and stops.

G3M can do the same for installed mods: **Modding Tools** has a **Convert DATA Files** tab and a **Convert** action on the **Patch** tab. See [Modding Tools](../G3M/features/modding-tools.md).

## Combine several mods

With plain xdelta, the second patch fails on a file the first one changed. G3MTool takes every mod as a change against the same original and merges them. Put the lowest priority first (the CLI order):

```text
G3MTool patch merge data.win ui.xdelta music.g3mpatch gameplay.xdelta --apply merged.win --out merged.g3mpatch
```

The inputs can be xdelta files, `.g3mpatch` files, scripts or data files. When two mods change the same resource, the one later in the list wins unless `--code` or `--properties` can combine the changes. In the GUI use **Merge patches**. See [patch merge](commands/patch.md#merge).

## Use it in G3M

G3M installs mods, applies them when you press play, and puts your game files back when the game closes. You do not copy a patched file over the game yourself.

- A mod from GameBanana or a package with `mod_config.json` installs as it is.
- A bare `.xdelta`, `.vcdiff` or `.g3mpatch` file dropped into G3M opens **Manual Mod Installation**. G3M checks the patch against the files of the game and fills in the destination when one matches, and you choose **Apply patch** as the action. See [Manual installation](../G3M/mods/importing.md#files-without-configuration).
- Mods in the same step of **Priority & Steps** start from the same data file and G3MTool combines their changes, so xdelta mods that patch the same file belong in one step. See [Priority and steps](../G3M/mods/modpacks.md).
- If an xdelta mod fails with a message that the patch does not fit the game file, it was made for another game version, or another mod already changed the file. See [Applying and restoring mods](../G3M/advanced/patching-process.md).

## See also

- [xpatch](commands/xpatch.md)
- [patch](commands/patch.md)
- [Patching formats in G3M](../G3M/mods/patching-formats.md)
