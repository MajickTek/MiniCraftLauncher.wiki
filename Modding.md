This launcher aims to make modding the game easier. Before this existed, most "mods" were complete rewrites/forks of the base game, meaning you couldn't run multiple at once.

There are 2 launch options at the moment:

## Vanilla / No Mods
This is the default option.

## Fabric
Using a variation of the [Fabric](https://github.com/FabricMC) API, full mods or small tweaks can be made that are compatible between versions of the game. The coder does not need to mess with any bytecode (although they can, using mixins).

 Launcher versions `1.6` and higher have it implemented. All versions of Minicraft+ supported by the launcher are compatible with Fabric. `Standalone Mods` may or may not work depending on the version of Minicraft they are based off of.

When compiling the launcher from this repo in Eclipse, make sure to export a runnable jar into the `out` folder so that `MiniCraftLauncher.jar` is next to `FabricBootstrap.jar`, otherwise Fabric won't work!

More to come!