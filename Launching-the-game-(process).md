After double-clicking a version to download it, you can double-click to launch the jar.

All games are assumed to be based off of MiniCraft+ ([revived](https://github.com/MinicraftPlus/minicraft-plus-revived)), so the default launch options are assumed available. It is also assumed that the user/player has a Java Runtime Environment installed. The [README](https://github.com/MajickTek/MiniCraftLauncher/blob/main/README.md) will show the latest recommended version.

Currently, what happens when you launch a version?

Here's the process:

* Check if the version is downloaded
* If it is, pass it to the current `LaunchWrapper`
  - This determines how the game is launched: Mods or no mods.
* If it isn't, download it.

Right now, the `LauncherWrapper` is set globally (`Options | Set LauncherWrapper`), meaning the change affects every version. In the future per-version settings will be available (so modpack instances can be created).

Additional options are presented when right-clicking a version.