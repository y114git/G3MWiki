# Application and mod updates

G3M checks online update information during startup and offers an available application update. It repeats the check when the **Refresh** button loads fresh server settings, and when it receives updated settings while it is open, so an update published after you started G3M is offered without a restart. While the game is running, the prompt waits so G3M can still restore the game's files. The package is chosen for the current operating system and architecture: Windows, Linux, or macOS, with x64 or ARM64 variants.

## Application update

G3M asks **Want to download and install it now?** in a dialog titled **Update available**. It shows the new version, the **Current version**, and **What's new:**. Answer Yes to update (the application restarts) or No, which shows **Update declined.** Review the offered version and release information before starting the update. G3M downloads the package and hands over to the platform's installation or replacement process. Allow the application to close when required, and avoid updating during an active game or file operation.

On Windows, the update can start the supplied installer. On Linux and macOS, it stages the release contents for replacement and restart. Write permission to the installation is required.

**Settings > General > Beta Updates** selects the beta update channel. Enable it only if you want packages from that channel. A package unavailable for your platform or a failed download is reported rather than substituted with another architecture.

If automatic update fails, download the appropriate release package from [GitHub](https://github.com/y114git/G3M/releases). Keep the separate G3M data directory when replacing application files.

## Mod updates

The **Update mods (N)** button in the Library opens **Update Mods**. Choose the **Profile:**; G3M checks GameBanana and lists **Available updates**. Tick the mods to update and press **Update selected**. **Update the current version directly** skips saving the old files to Mod Versions. Mods that download but need manual setup are reported for Downloads. **Close** shuts the dialog.

G3M knows which GameBanana file a mod was installed from and compares the files of its page with that one:

- When both files have a version, the higher version is the update. The same version is never an update, whichever file it is, and an older file is never offered.
- A file without a version counts as an update when it was uploaded after the installed file. **Update Mods** then shows the upload date in place of a version.
- A page with several files is compared by file name without the version, so `Mod_v1.2_Linux.zip` is updated by `Mod_v1.3_Linux.zip` and not by the Windows file.
- A mod installed by an older G3M, or one whose files you switched in **Mod Versions**, has no known file. It is offered only the files uploaded after its files were put in place.
- When G3M cannot tell which file of a page is the right one, a list of the files opens when you press **Update selected**. Pick the file and press **OK**.

GameBanana-backed mods can be checked for available updates. **Settings > Library > Update Mods** controls automatic checks, their scope, and whether the update control is visible.

The scope can cover the selected game, active profile, or all profiles. **Update current versions directly** installs updates without creating the usual saved fallback version. Export or save a version first if you need a copy of the current mod.

An updated mod may target a different game release. Read its requirements and recheck dependent addons before launching a combined selection.
