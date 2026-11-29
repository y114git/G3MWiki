# Export as GameMaker asset

**Export as GameMaker Asset (.yy)...** (`file.exportYy`) writes resources as assets of the GameMaker IDE, so you can add them to a GameMaker project. It is in the right-click menu of sprites, sounds, scripts, objects and rooms, and in **File > Transfer Resources...** under "Out of this data file". Select several resources to export them together.

1. Select the resources and choose the command.
2. Pick the GameMaker version: **LTS 2022** or **LTS 2026**. The list starts on the version you picked last time; G3MStudio remembers it.
3. Pick a folder.

Each resource gets its own folder under `sprites`, `sounds`, `scripts`, `objects` or `rooms`, with the `.yy` file and the files it needs (frame PNGs, the audio file, GML for scripts, one GML per object event, creation code for rooms). Copying the folders alone does not add them to the project, because the project file (`.yyp`) does not list them. In GameMaker, right-click in the Asset Browser, choose **Add Existing**, and pick the `.yy` file of each resource.

Other types are not written. A sound whose audio is kept outside the data file is written without its audio and reported as a warning. Failed items are listed in notifications, and the rest are still written.

To bring the files back, use [Import resources](import-resources.md#gamemaker-assets-yy).
