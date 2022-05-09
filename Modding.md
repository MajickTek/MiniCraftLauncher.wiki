This launcher aims to make modding the game easier. Before this existed, most "mods" were complete rewrites/forks of the base game, meaning you couldn't run multiple at once.

There are 2 launch options at the moment:

## Vanilla / No Mods
This is the default option.

## Fabric
Using a variation of the [Fabric](https://github.com/FabricMC) API, full mods or small tweaks can be made that are compatible between versions of the game. The coder does not need to mess with any bytecode (although they can, using mixins).

 Launcher versions `1.6` and higher have it implemented. All versions of Minicraft+ supported by the launcher are compatible with Fabric. `Standalone Mods` may or may not work depending on the version of Minicraft they are based off of.

When compiling the launcher from this repo, you won't be able to run Fabric because of a missing file (`FabricBootstrap.jar`). Just copy the jar and its library folder from the latest [release](https://github.com/MajickTek/MiniCraftLauncher/releases/latest) and put them next to your compiled jar.

More to come!